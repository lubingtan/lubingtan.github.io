# Gödel Scheduler：多分片、乐观并发的在离线统一调度器

Gödel 是字节跳动 [KubeWharf](https://github.com/kubewharf) 开源的 Kubernetes 兼容调度器，目标是在同一个资源池里同时调度在线任务（guaranteed）和离线任务（best-effort），并把大规模集群的调度吞吐做上去。它最反直觉的地方不是算法，而是**进程拆分**：把 kube-scheduler 的一个进程拆成 dispatcher（单活）、scheduler（多分片）、binder（单活）三个组件，组件之间用 **Pod 注解**串成一条状态机，用“先乐观 assume、后由 binder 收敛冲突”的方式换取吞吐。

本页回答三个问题：

1. 三个组件各管什么，为什么必须拆成三个；
2. “乐观并发”到底在哪里收敛冲突，失败时怎么回滚；
3. unit/gang、节点分区、在离线分流这些设计，对实际落地意味着什么。

> 版本基线：`main@90de2d0dd7e8e4dc99ef36b34b91a30fc171b368`（2026-03-02，仓库 `.repos/godel-scheduler`）。依赖 `k8s.io/api|apiserver|client-go v0.24.6`，README 标称支持 Kubernetes **1.21.4–1.24.6**；仓库**没有 tag/release**，下文所有默认值、行为都以该 commit 为准。外部背景来自 SoCC 2023 论文与官方发布文章，会单独标注。

## 先说结论

1. **它优化的是吞吐和规模，不是调度质量。** 默认 profile 只配了 8 个 Filter，**一个 Score 插件都没有**；可行节点里同分随机挑一个（[`factory.go`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/factory.go#L52-L107)、[`pod_scheduler.go`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/core/pod_scheduler/pod_scheduler.go#L778-L835)）。装箱、打分、拓扑亲和都要自己显式配置。
2. **“乐观并发”的收敛点是 binder，不是分布式锁。** 多个 scheduler 各自 assume，binder 单活串行做冲突/拓扑/PDB 检查，再统一 Bind。代价是 binder 成为全局吞吐的串行点（也是故障切换点）（[`godel_binder.go`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/binder/godel_binder.go#L68-L70)）。
3. **gang 不是 filter 插件。** 它由三处共同保证：dispatcher 等 `minMember` 个 Pod 到齐才分发、scheduler 在 unit 级判定成功数、binder 整组检查失败则整组拒绝。`Coscheduling` 插件的 `Filter` 是空实现（[`coscheduling.go`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/framework/plugins/coscheduling/coscheduling.go#L98-L100)）。
4. **节点分区是“逻辑分区”。** scheduler 先扫自己的分区，找不到再扫全集群；`NodePartitionType=Physical/Logical` 只赋值、没有消费点。节点自动分区（`DispatcherNodeShuffle`）默认关闭。
5. **开源版不等于论文里的 Gödel。** 论文/README 提到的 quota management、DRF/fair share 在仓库里只有 `policy/manager.go` 的 TODO；也没有 PodGroup 控制器，PodGroup 需要外部平台创建；在离线混部的资源隔离依赖 Katalyst，不在本仓。
6. **成熟度要打折看。** dispatcher/binder 都是单活组件、无 release、12 位贡献者、2025 年后仅 9 个提交；它更像一套“可参考、可 fork 的大规模调度架构”，不是开箱即用的社区发行版。

## 一、项目画像：它到底在解决什么

Gödel 的出发点是字节跳动内部的两个现实问题：

- **集群大、Pod 多**：单集群到 2 万+ 节点、100 万+ Pod 后，kube-scheduler 的串行过滤/打分成为瓶颈；
- **在线/离线混部**：在线任务要低延迟、离线任务要吞吐，两类负载共享资源池才能把利用率做高（官方口径 >60%，行业平均 <30%）。

围绕这两个问题，它做了三件事：把选点过程并行化、把一个调度器拆成可水平扩展的多个分片、把“在线/离线”做成两条独立的调度 workflow。SoCC 2023 的论文标题就是 *Gödel: Unified Large-Scale Resource Management and Scheduling at ByteDance*（pp.308–323，[DOI](https://doi.org/10.1145/3620678.3624663)），官方发布文章给出的数字是：单分片 2000+ Pods/s、多分片 5000+ Pods/s、最大单集群 2 万+ 节点 / 100 万+ Pods（[InfoQ 报道](https://www.infoq.cn/article/zio3yh3irgucfkir2bqx)）。

但**开源仓库的边界**需要说清楚：

| 能力 | 仓库里有什么 | 仓库里没有什么 |
| --- | --- | --- |
| 调度核心 | dispatcher/scheduler/binder 三组件、unit 双层模型、抢占、预留、拓扑亲和 | DRA、1.25+ 新特性 |
| 配额/公平 | `DRFResource` 类型、`policy/manager.go` 的 TODO | 配额队列、DRF/FairShare 实现、Queue CRD |
| 工作负载接入 | PodGroup/Reservation/Movement CRD、binder 的 PodGroup 状态机 | PodGroup 控制器（自动创建/补建） |
| 混部隔离 | 依赖 Katalyst 的 QoS 注解与 NMNode/CustomNodeResource | Katalyst 本身（独立仓库） |
| 版本/发布 | 可按 commit 构建 | tag、release、兼容性矩阵、升级路径 |

## 二、架构：一条 Pod 要经过四个组件

```mermaid
flowchart LR
    U["用户 / 平台"] -->|"创建 Pod + PodGroup"| API["kube-apiserver"]
    API -->|"watch pending"| D["dispatcher（单活）<br/>排队 / 选分片 / 节点分区"]
    D -->|"PATCH pod-state=dispatched<br/>selected-scheduler=shard"| API
    API -->|"watch dispatched"| S["scheduler × N（分片）<br/>unit 级调度 + 并行过滤/打分"]
    S -->|"PATCH pod-state=assumed<br/>assumed-node / nominated-node"| API
    API -->|"watch assumed"| B["binder（单活）<br/>冲突 / 拓扑 / PDB 检查"]
    B -->|"删除 victim + Bind"| API
    API --> K["kubelet 启动 Pod"]
    CM["controller-manager<br/>Reservation 控制器"] --> API
```

四个常驻组件的分工：

| 组件 | 实例数 | 负责 | 不负责 |
| --- | --- | --- | --- |
| `dispatcher` | 1（单活） | 应用排队、按 unit 聚合、给 Pod 选 scheduler 分片、节点分区维护、异常 Pod 状态修复 | 不做选点、不 Bind |
| `scheduler` | N（分片） | 按自己的节点分区做过滤/打分、unit/gang 判定、抢占选 victim、把结果写成 assumed 注解 | 不 Bind、不删 victim |
| `binder` | 1（单活） | 对多个 scheduler 的 assume 结果做冲突收敛、跨节点拓扑/PDB 复核、删 victim、Bind、推进 PodGroup 状态 | 不做常规选点 |
| `controller-manager` | 1（选主） | 目前只注册了 `reservation` 控制器（[`controller_manager.go`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/cmd/controller/app/controller_manager.go#L428-L441)） | 不创建 PodGroup |

这条链路里有一次 **Pod 状态机的完整闭环**，值得按顺序看一遍：

1. 平台创建 Pod，`schedulerName` 指向 `godel-scheduler`（高层名字）；如果属于某个 gang，还要先创建 `PodGroup`（`scheduling.godel.kubewharf.io/v1alpha1`），Pod 上同时打 label 和 annotation `godel.bytedance.com/pod-group-name`。
2. dispatcher watch 到 pending Pod。属于 PodGroup 的，先攒在 unit 里，等 Pod 数 ≥ `minMember` 才放行；普通 Pod 直接进 FIFO。
3. dispatcher 为 Pod 选一个 scheduler 分片，PATCH 写 `pod-state=dispatched`、`selected-scheduler=<shard>`、`initial-handled-timestamp`（[`dispatcher.go#L460-L484`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/dispatcher/dispatcher.go#L460-L484)）。
4. 被选中的 scheduler 通过 `selected-scheduler` 过滤事件，把 Pod 归入对应的 unit，放进 `(subCluster, GT/BE)` 矩阵里的某条队列。
5. scheduler 取 unit（不是单个 Pod），更新 snapshot，跑 unit 级 Locating/Grouping 插件，再对每个 node group 逐 Pod 选点。
6. 选点先扫本分区（in-partition）、再扫全集群（out-of-partition）；过滤并行、找到足够可行节点就提前停。
7. 选中的 Pod 在 cache 里 assume，然后 **并行 PATCH** 写 `pod-state=assumed` + `assumed-node`（或抢占时的 `nominated-node`）（[`unit_scheduler.go#L775-L857`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/core/unit_scheduler/unit_scheduler.go#L775-L857)）。
8. binder watch 到 assumed Pod，按 unit 做六个 stage 的检查（见 §六）。
9. 检查通过：binder 删 victim（如有）、并行 `Bind` 写 `spec.nodeName`；失败：整组打回 pending，scheduler 重新调度。
10. kubelet 看到 `spec.nodeName` 后启动容器；binder 的 PodGroup 控制器把 PodGroup phase 推进到 `Scheduled`。

> 这条链路也解释了吞吐优化从哪里来：dispatcher 和 binder 把“排队/冲突处理”从选点路径上剥离，scheduler 只做纯计算 + 一次注解写；多分片把节点扫描切小；unit 把 Pod 批量处理。代价是组件多、状态多、排障链路长。

## 三、Pod 状态机：注解就是控制面

组件之间没有 RPC，状态全部落在 Pod 注解上。核心键（[`podstate.go`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/util/pod/podstate.go#L30-L98)）：

| 注解 | 含义 | 写入方 |
| --- | --- | --- |
| `godel.bytedance.com/pod-state` | `pending` / `dispatched` / `assumed`（bound 用 `spec.nodeName` 表示） | dispatcher / scheduler |
| `godel.bytedance.com/selected-scheduler` | 负责这个 Pod 的分片名 | dispatcher |
| `godel.bytedance.com/assumed-node` | scheduler 选中的节点（尚未 Bind） | scheduler |
| `godel.bytedance.com/nominated-node` | 抢占时提名的节点 + victim 列表 | scheduler |
| `godel.bytedance.com/pod-group-name` | 所属 PodGroup（label + annotation 都要） | 平台/控制器 |
| `godel.bytedance.com/pod-resource-type` | `guaranteed` / `best-effort`，决定进 GT 还是 BE workflow | 平台 |
| `godel.bytedance.com/pod-launcher` | `kubelet` / `node-manager`，决定走哪套 base plugins | 平台 |

状态判定是“注解 + `spec.nodeName`”的组合，不是单一字段：

- `PendingPod`：state 为空或 pending、没有 selected-scheduler、没有 assumed/nominated node、`spec.nodeName` 为空；
- `DispatchedPod`：state=dispatched、selected-scheduler 非空、没有 assumed/nominated node；
- `AssumedPod`：state=assumed、有 selected-scheduler、assumed-node 或 nominated-node 恰好一个；
- `BoundPod`：`spec.nodeName` 非空。

任何不满足上述组合的 Pod 都被视为 `AbnormalPodState`，由 dispatcher 的 `PodStateReconciler` 捞出来重置。这个设计的好处是**组件无状态、重启后靠 watch 重建**；坏处是：

- 每个 Pod 至少 2 次 PATCH + 1 次 Bind，抢占还要删 victim，apiserver 写放大明显；
- 注解是“事实来源”，任何第三方改了注解都可能被判定为 abnormal；
- 排障必须先看注解，不能只看 Pod phase（`kubectl get pod` 显示 Pending 时，可能已经 dispatched/assumed）。

## 四、Dispatcher：排队、分发与分区

### 4.1 四段队列，实际是 FIFO

`Dispatcher.Run`（[`dispatcher.go#L159`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/dispatcher/dispatcher.go#L159-L184)）起了几条循环：

```text
Add event ──► UnitInfos（按 PodGroup 聚合，等 minMember）
                 │  ready
                 ▼
          FIFOPendingPodsQueue ──► SortedPodsQueue ──► dispatchingPod（并发 goroutine）
```

- `UnitInfos`：按 unit 聚合未排序 Pod；`readyToBeDispatched` 决定 gang 能否放行（[`unit.go#L358-L384`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/dispatcher/internal/queue/unit.go#L358-L384)）。
- `FIFOPendingPodsQueue`：FIFO。
- `SortedPodsQueue`：名字叫 sorted，实现是 `SortedFIFO`（[`sorted_queue.go#L44-L60`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/dispatcher/internal/queue/sorted_queue.go#L44-L60)），**没有优先级排序**。

官方博客说 dispatcher 有 “Sorting Policy Manager”，代码里对应的是 `pkg/dispatcher/policy/manager.go`——整个文件只有 TODO，注释说将来要管 quota queue、application、DRF/FairShare。`DRFResource` 类型存在但没被调度路径使用。**开源版的 dispatcher 是 FIFO 分发，不是按优先级/份额分发。**

### 4.2 选哪个 scheduler 分片

三条路径（[`dispatcher.go#L408-L459`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/dispatcher/dispatcher.go#L408-L459)）：

| 场景 | 策略 | 目的 |
| --- | --- | --- |
| Pod 属于 PodGroup | unit 第一次分发时选一个 scheduler，之后整个 unit 粘住；scheduler 失效才重选 | gang 的成员必须落在同一个分片，否则 unit 语义失效 |
| 普通 Pod + `SupportRescheduling` 开启 | 按 owner（Deployment/RS 等）粘住同一个 scheduler | 同一 workload 的 Pod 集中，便于复用 owner 级缓存 |
| 普通 Pod（默认） | 选“已分发未绑定 Pod 数”最少的分片；并列时 reservoir sampling 随机 | 分片间负载均衡 |

“已分发未绑定 Pod 数”来自 dispatcher 内存里的 `DispatchInfo`，选完会先 `AddPodInAdvance` 记账，避免多个 dispatcher goroutine 同时选中同一个分片（[`dispatch.go#L230-L258`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/dispatcher/internal/store/dispatch.go#L230-L258)）。这是**进程内计数**，dispatcher 重启后靠已 dispatched 的 Pod 重建。

### 4.3 节点分区：逻辑分区 + 心跳

节点用注解 `godel.bytedance.com/scheduler-name` 声明归属（[`node_util.go#L20-L30`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/util/node/node_util.go#L20-L30)）。scheduler 的 cache 只把注解等于自己的节点放进 in-partition，其余放 out-of-partition（[`node_store.go#L127`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/cache/commonstores/node_store/node_store.go#L127-L142)、[`snapshot.go#L108-L120`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/cache/snapshot.go#L108-L120)）。

分区维护有两套机制：

- **Scheduler CRD 心跳**：scheduler 每 30s 更新 `Scheduler.Status.LastUpdateTime`；dispatcher 超过 **2 分钟**没看到更新就判定 inactive（[`maintainer_util.go#L94-L112`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/dispatcher/scheduler-maintainer/maintainer_util.go#L94-L112)）。
- **NodeShuffler**：把新节点分给“当前节点数最少”的活跃 scheduler；每分钟检查一次，当最多分片节点数 > 2×最少分片节点数时迁移节点（[`node_shuffler.go#L211-L296`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/dispatcher/node-shuffler/node_shuffler.go#L211-L296)）。

三个坑：

1. `DispatcherNodeShuffle` **默认 false**（[`godel_features.go#L102-L113`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/features/godel_features.go#L102-L113)）。不开的话，节点不会自动打注解，所有节点都是 out-of-partition，分区优化退化成“扫全集群”。
2. `NodePartitionType`（Physical/Logical）只被赋值，从未被读取。`pod_scheduler.go:443` 的注释说“Logical 才允许扫分区外”，实际代码无条件 fallback 到 out-of-partition（[`pod_scheduler.go#L428-L461`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/core/pod_scheduler/pod_scheduler.go#L428-L461)）。所以这不是“严格分区”，只是“优先本分区”。
3. dispatcher 是单活组件：代码支持选主（默认 `LeaderElect=true`），但同一时刻只有一个活跃实例，manifest 里也显式写了 `--leader-elect=false`；它挂了之后，新 Pod 不会被分发，已 dispatched 的 Pod 仍可能被 scheduler 处理，恢复依赖重启（或选主切换）和 reconciler 重建内存状态。

## 五、Scheduler：unit 与 Pod 双层

### 5.1 workflow 矩阵：GT/BE × subCluster

`SwitchType` 是一个 int64 位图：低 31 位表示 GT（guaranteed），高 31 位表示 BE（best-effort），每一位对应一个 subCluster（[`switch.go#L26-L34`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/framework/api/switch.go#L26-L74)）。启动时：

- `SchedulerConcurrentScheduling` 默认 true：至少创建 default subcluster 的 GT + BE 两条 workflow；
- `SchedulerSubClusterConcurrentScheduling` 默认 true：再为配置里的每个 subcluster 各建 GT + BE；
- 每条 workflow 有自己的 queue、snapshot、unit scheduler、reconciler、debugger，共享底层 cache（[`scheduler.go#L176-L195`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/scheduler.go#L176-L195)）。

这意味着**在线/离线在调度链路上是隔离的**：两类 Pod 走不同的队列、不同的 snapshot、不同的并发度，不会互相排队；但它们仍然共享同一个节点池和同一个 cache，真正的资源隔离（cgroup、QoS、压制）要靠 Katalyst，不在本仓。换句话说，这里隔离的是“排队与选点”，不是“运行时资源”。

Pod 进哪条 workflow 由 `pod-resource-type` 和 `nodeSelector[subClusterKey]` 决定（[`switch.go#L394-L406`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/switch.go#L394-L406)）。这里有一个**单向隔离**的细节：节点的 switch type 总是包含 default 位（`DefaultSubClusterSwitchType`），而 Pod 的 switch type 只由自己的 nodeSelector 决定（[`switch.go#L367-L406`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/switch.go#L367-L406)）。因此：带 nodeSelector 的 Pod 只落在本 subcluster 的节点上；**不带 nodeSelector 的 Pod 仍在 default workflow，而 default workflow 能看到所有节点**，包括 subcluster 专属节点。想让 subcluster 真正隔离，要么保证 default 负载不进入这些节点（taint/nodeSelector），要么要求所有 Pod 都显式写 nodeSelector。

### 5.2 unit 队列：优先级 + 大 Pod 优先

scheduler 的队列按 **unit** 而不是 Pod 排序（[`priority_queue.go`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/queue/priority_queue.go#L77-L96)）：

| 子队列 | 作用 |
| --- | --- |
| `readyQ` / `priorityHeap` | 可立即调度 |
| `backoffQ` | 失败后退避，到期回 readyQ |
| `unschedulableQ` | 尝试过且判定不可调度，定期 flush |
| `waitingQ` | 等待某些条件（如被抢占者清理） |

默认排序（[`default_priority_sort.go#L46-L79`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/plugins/unitqueuesort/default_priority_sort.go#L46-L79)）：priority 降序 → `QueuePriorityScore` 降序 → **单 Pod unit 按 CPU/memory request 降序** → 入队时间。大 Pod 优先通常是为了减少碎片，但也意味着小 Pod 可能被持续插队。

退避默认 10s 起、最大 300s（[`types.go#L85-L102`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/apis/config/types.go#L85-L102)）。`DynamicSchedulingPriority` 默认 false，所以“重试越多优先级越低”的衰减逻辑默认不生效（[`queue_scorer.go#L42-L50`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/queue/queue_scorer.go#L42-L50)）。

### 5.3 unit 调度与 gang 判定

`unitScheduler.Schedule`（[`unit_scheduler.go#L303-L468`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/core/unit_scheduler/unit_scheduler.go#L303-L468)）的主线：

```text
nextUnit()
  → constructSchedulingUnitInfo()           // MinMember / AllMember / EverScheduled
  → UpdateSnapshot()
  → RunLocatingPlugins()                    // DaemonSet / JobLevelAffinity / Reservation / Rescheduling / VirtualKubelet
  → RunGroupingPlugin()                     // 按拓扑域拆 node group
  → for each nodeGroup:
        scheduleUnitInNodeGroup()
        success = (EverScheduled && successful>0) || successful >= MinMember
        if success: applyToCache() + PersistSuccessfulPods(); break
        else: reset + unreserve
```

两个容易忽略的语义：

- **首次调度**要求成功数 ≥ `minMember`；**已经调度过的 unit**（扩缩容、滚动更新）只要求“至少成功一个”，避免每次扩容都等整个 gang 重新凑齐。这是 gang 与“成员组生命周期”的折中。
- unit 的成员是“这次一起进队的 Pod”，`AllMember` 可能大于 `minMember`。如果集群资源只够 minMember，多出来的成员会被留在 `NotScheduledDispatchedPodsKey` 里，不会阻塞整组。

unit 级插件只有 6 个（[`unitregistry.go`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/framework/unitregistry.go#L40-L70)）：`DaemonSet`（每个节点一个）、`JobLevelAffinity`（按拓扑分组/排序）、`Reservation`（预留匹配）、`Rescheduling`（配合 Movement）、`Noop`、`VirtualKubelet`。它们只负责“把候选节点缩小到某个 node group / node circle”，不做最终选点。

### 5.4 选点：先本分区、再全集群、并行过滤、默认不打分

这是 Gödel 吞吐的核心，也是“调度质量”最容易被误解的地方。

**过滤**（[`pod_scheduler.go#L428-L590`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/core/pod_scheduler/pod_scheduler.go#L428-L590)）：

1. 先 `InPartitionList()`；没有可行节点，再 `OutOfPartitionList()`。**无条件 fallback**。
2. 随机起点 `rand.Intn(size)`，避免每次都从同一批节点开始。
3. `numNodesToFind` 默认不是“全扫”：首次调度多成员或 long-running 任务 = `AllMember + 50`，其他 = `AllMember + 10`；显式配了 `PercentageOfNodesToScore` 才按百分比。
4. `parallelize.Until` 用 GOMAXPROCS 个 worker 并发跑 filter；用 adaptive attenuation 预测“已经够用了”就 `cancel()`，提前结束。

**打分**：`prioritizeNodes` 汇总 score 插件；`selectHostAndCacheResults` 取最高分，同分 reservoir sampling 随机。**默认 base plugins 没有 Score 插件**（`factory.go` 的 Filters/Searchings/Sortings 都在，但没有 Scores），所以所有节点同分 → 在可行节点中均匀随机。这解释了为什么它快：不需要对 3 万个节点算分、排序。

**owner 级缓存**：同一个 workload 的后续 Pod 会先查 isolated cache 里上次的可行节点（`GetCachedNodesAndSchedule`，[L118-L166](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/core/pod_scheduler/pod_scheduler.go#L118-L166)），命中就只验证一个节点。这是“滚动更新时新 Pod 快速落位”的关键；副作用是 **placement 会沿袭旧 Pod**，节点不均衡时不会自动纠正。

**默认插件清单**（kubelet launcher，[`factory.go#L52-L107`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/factory.go#L52-L107)）：

| 阶段 | 插件 |
| --- | --- |
| Filter | PodLauncher、Coscheduling、NodeUnschedulable、NodeResourcesFit、NodePorts、VolumeBinding、NodeAffinity、TaintToleration |
| Victim Searching | PodLauncherChecker、PreemptibilityChecker、NewlyStartedProtectionChecker、PriorityValueChecker、PDBChecker |
| Victim Sorting | MinHighestPriority、MinPrioritySum、LeastVictims、LatestEarliestStartTime |
| Score | **（空）** |

仓库里根本没有 `InterPodAffinity` 和 `PodTopologySpread` 插件；`NodeVolumeLimits` 有实现但默认未启用。要这些能力，得在 `GodelSchedulerConfiguration` 的 profile 里显式加插件和参数（能加的前提是仓库里有对应实现）。

### 5.5 抢占：注解准入 + 多级检查

Gödel 的抢占不是“优先级低就能抢”，而是三道闸：

1. **被抢占者必须可抢占**：Pod 必须有 PriorityClass（没有就永远不能被抢，代码 TODO 承认这是历史策略）；Pod 注解 `godel.bytedance.com/can-be-preempted=true` 直接通过；Pod 注解未设置时才回退看 PriorityClass 上的同名注解；Pod 注解为 `false` 直接拒绝（[`util.go#L746-L768`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/util/pod/util.go#L746-L768)、[`preemptibilitychecker.go#L51-L75`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/framework/preemption-plugins/searching/preemptibilitychecker/preemptibilitychecker.go#L51-L75)）。
2. **保护期**：`godel.bytedance.com/protection-duration-from-preemption`（秒）内不抢，避免刚启动的 Pod 被反复踢。
3. **PDB + 优先级价值**：`PDBChecker` 在 searching 阶段检查 `disruptionsAllowed`；`PriorityValueChecker` 在不确定时直接拒绝（`rejectNotSure=true`），宁可不错抢。

victim 选择在 scheduler 内存里完成，但**真正删除 victim 是在 binder**。binder 会重新检查 victim 是否还是同一个 Pod、是否已被别的 preemptor 选中、PDB 是否仍然允许（[`CheckPreemptionPhase`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/binder/godel_binder_algorithm.go#L30-L87)）。这是“乐观并发”最典型的体现：scheduler 的抢占决策只是提名，binder 才是执行者。

## 六、Binder：乐观并发的收敛点

binder 的注释一句话说清了它的存在理由：

> Binder watches for assumed pods from multiple schedulers, and binds pods if no conflicts, otherwise, rejects the pods.

如果没有 binder，多个 scheduler 可能同时把两个 Pod assume 到同一个节点的最后一核 CPU 上；kube-scheduler 的单进程模型天然避免了这个问题，而多分片模型必须有一个串行点来收敛。binder 就是这个串行点。

`CheckAndBindUnit` 的六个 stage（[`godel_binder.go#L233-L301`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/binder/godel_binder.go#L233-L301)）：

| stage | 名称 | 检查/动作 | 失败后果 |
| --- | --- | --- | --- |
| 0 | initialization | 聚合 unit 的新任务/已 assume 任务，取 framework，解析 victims、reservation placeholder | 单任务失败，unit 继续 |
| 1 | checkPreemption | victim 是否仍是原 Pod、是否被别的 preemptor 选走、PDB 是否仍允许 | 整组拒绝 |
| 2 | checkCrossNodeTopology | 跨节点拓扑约束（如 gang 的拓扑域） | 整组拒绝 |
| 3 | checkSameNodeConflicts | 同节点资源/端口/卷/设备冲突，多个任务并行检查 | 整组拒绝 |
| 4 | assumeTask | 在 binder cache 标记 victim、assume 新任务 | 整组拒绝 |
| 5 | apiCall | 删 victim、并行 Bind（`bindTasks`） | 任务级失败，重试/打回 |

几个工程细节：

- **重试**：`MaxRetryAttempts=3`（[`godel_binder.go#L64-L65`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/binder/godel_binder.go#L64-L65)），unit 超过 `scheduleTimeoutSeconds` 整组拒绝。
- **并发**：取 unit 是单 goroutine 循环，但同节点冲突检查、Bind API 调用是并行的；victim 删除也是并行的（`DeleteVictimsAndBindTasks`）。
- **失败回滚**：`RejectFailedTasks` 把 Pod 的 assumed 状态清掉、写事件，让 dispatcher/scheduler 重新来一遍。因为 Pod 还没 Bind，回滚不需要动 kubelet。
- **单活**：binder 支持选主（默认开启），但同一时刻只有一个活跃实例；进程挂了所有 assume 都停在半路，选主切换后新实例从 informer 重建状态。dispatcher 的 reconciler 会把 stale dispatched/assumed 的 Pod 重置，恢复时间取决于超时配置。

> 为什么不让 scheduler 直接 Bind？因为 Bind 是 apiserver 写、可能失败、可能和别的 scheduler 冲突；把它集中到一个组件，scheduler 就可以“纯内存计算 + 一次注解写”，吞吐更高。这是 Gödel 与 kube-scheduler 最大的架构差异。

## 七、资源预留与重调度

**Reservation**（`ResourceReservation` 默认 false）：

- 用户在 Pod/Deployment 上打 `godel.bytedance.com/reservation=true` 和 `reservation-index`；
- Pod 删除时，controller-manager 创建 `Reservation` CRD，记录节点和资源；
- 带相同 `reservation-index` 的“回填 Pod”优先匹配这个预留；预留以“placeholder 假 Pod”的形式占住节点资源；
- 默认 TTL 60s，可由 Pod/Deployment 的 `reservation-ttl` 注解覆盖；超时未匹配则删除 Reservation。

它的实际用途是**缩容/重建时的资源保位**（例如 Deployment 滚动更新、训练任务重启），避免“刚释放的资源被别的负载抢走”。注意：预留是“尽力匹配”，不是强制绑定；预留资源不可用时，回填 Pod 仍会去别处。

**重调度**（`SupportRescheduling` 默认 false）：

- scheduler/binder 消费 `Movement` CRD；
- 推荐由独立的 `godel-rescheduler` 计算（全局最优、按 PDB 分批），本仓只负责执行；
- `godel-rescheduler` 仓库 2025-04-14 创建后再无更新（93 stars），联调文档缺失。

## 八、性能：数字、机制与成立条件

| 数字 | 来源 | 成立条件 |
| --- | --- | --- |
| 单分片 2000+ Pods/s、多分片 5000+ Pods/s | 官方发布文章 / SoCC 论文 | 内部优化过的 K8s、特定硬件、关闭/降低日志、直接创建 Pod |
| 2 万+ 节点、100 万+ Pods | 官方发布文章 | 字节内部生产集群，不是开源版 benchmark |
| 30k 节点下 ~1000 Pods/s（峰值 1300+），kube-scheduler ~300（峰值 430） | 仓库 [`best-practice.md`](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/docs/performance/best-practice.md) | KWOK 模拟 30k 节点、Pod 创建 2000/s、共 80 万 Pod、3 分片、kube-scheduler QPS/Burst=10000、日志级别 4、events 独立 etcd |

机制上，快的原因可以逐条对上代码：

1. **分区缩小扫描范围**：每个 scheduler 只扫自己的节点，找不到才扫全集群。
2. **并发过滤 + 提前停止**：`parallelize.Until` + adaptive attenuation，只找 `AllMember+10/50` 个可行节点。
3. **默认不打分**：省掉 3 万节点的 score + 排序；同分随机选。
4. **owner 级缓存**：同一 workload 的后续 Pod 只验证一个缓存节点。
5. **unit 批量**：gang 成员一次处理，减少队列操作。
6. **异步 Bind**：scheduler 只写注解，binder 批量 Bind。

但同一套设计也决定了瓶颈：

- **binder 单活**：所有 unit 串行经过同一个 binder 进程（同 unit 内的冲突检查和 Bind API 调用才是并行的），吞吐上限与 unit 复杂度、victim 数量相关；
- **apiserver 写放大**：每 Pod 2 次 PATCH + 1 次 Bind + 事件，比 kube-scheduler 多；
- **dispatcher 单活**：FIFO + 单进程，突发流量下排队延迟会上升；
- **不排序/不打分**：吞吐高，但放置质量依赖显式配置；默认行为在异构资源、拓扑敏感场景下不可接受。

## 九、和原生 / Volcano / Kueue 的对比

| 维度 | kube-scheduler v1.37 | Volcano v1.16 | Kueue | Gödel |
| --- | --- | --- | --- | --- |
| 调度单元 | Pod（+ workload 级 gang Beta） | Job → PodGroup → Pod | Workload（作业级准入） | Unit（SinglePod / PodGroup） |
| gang | 原生 `GangScheduling`（Permit，默认关） | 默认 gang 插件，Session 内原子 | 不负责 gang，交给下层 | unit 就绪 + minMember 判定 + binder 整组拒绝 |
| 队列/配额 | 无配额，仅优先级 | Queue（capacity/proportion/DRF） | ClusterQueue/LocalQueue + 借用 | 开源版无配额；论文里有，代码未实现 |
| 抢占 | 默认抢占，PDB 插件 | preempt/reclaim（需配置 action） | 抢占由配额策略控制 | 注解准入 + 保护期 + PDB + 多级 victim 检查 |
| 拓扑 | TopologySpread/InterPodAffinity | HyperNode/网络拓扑 | 不负责 | JobLevelAffinity（node group + node circle） |
| 绑定 | scheduler 自己 Bind | scheduler 自己 Bind | 不绑定 | 独立 binder，冲突收敛 |
| 扩展方式 | Framework 插件 | Action + Plugin | 控制器 + AdmissionCheck | 四套框架：Pod / Unit / Preemption / Binder |
| HA | 多副本选主 | 多副本选主 | 多副本选主 | scheduler 多分片；dispatcher/binder 单活（支持选主） |
| K8s 兼容 | 同版本 | 跟进上游（v1.16 依赖 k8s 1.36） | 1.29+ | 1.21.4–1.24.6（client-go 0.24） |
| 适用场景 | 通用 | 批处理/HPC/AI | 多租户作业队列 | 超大规模、在离线混部、可 fork |

一句话选型：

- 要**通用、社区活跃、跟版本**：原生 scheduler。
- 要**批作业 gang、队列配额、生态成熟**：Volcano。
- 要**多租户作业准入 + 配额借用**：Kueue（可与 Volcano/HAMi 组合）。
- 要**参考“万级节点、百万 Pod”的架构**，或已有平台能承接 PodGroup/配额/混部：读 Gödel，按需 fork；不要指望开箱即用。

## 十、落地评估：适合谁，怎么试

### 适合

- 单集群节点数 ≥ 数千，kube-scheduler 的吞吐/延迟已经成为瓶颈；
- 有在线 + 离线两类负载，愿意用 `pod-resource-type` 和 subCluster 做调度链路隔离；
- 平台层已经能创建 PodGroup、维护节点注解、接入 Katalyst 做 QoS 隔离；
- 团队有能力 fork 并维护一个调度器（读得懂 framework、能改插件、能排障）。

### 不适合

- 中小集群（< 1000 节点）：三组件的运维成本和排障复杂度不划算；
- 需要 DRA、动态资源分配、最新 K8s 特性：代码基线停在 1.24；
- 需要开箱即用的配额/公平共享：开源版没有；
- 不能接受单活组件：dispatcher/binder 同一时刻只有一个活跃实例，选主切换有秒级空窗、内存状态需要重建。

### 试用清单

1. **锁版本**：按 commit 构建镜像（无 tag），记录 client-go 1.24 的兼容边界；先在 1.24 集群验证，再评估 1.25+。
2. **开 feature gate**：`DispatcherNodeShuffle=true`（否则节点不会自动分区，只能外部打注解）、`ResourceReservation`/`SupportRescheduling` 按需；确认 `SchedulerConcurrentScheduling`/`SchedulerSubClusterConcurrentScheduling` 的默认值符合预期。
3. **打注解**：所有 Pod 显式设置 `pod-resource-type`、`pod-launcher`；需要 gang 的先建 PodGroup；需要 subcluster 的给节点打 label、Pod 写 nodeSelector。
4. **配插件**：如果在意放置质量，在 profile 里显式加 Score 插件（LeastAllocated/MostAllocated/BalancedAllocation/TopologySpread 等）和 `PercentageOfNodesToScore`；不要用默认的“随机可行节点”跑生产。
5. **调 QPS**：scheduler 的 `--kube-api-qps/burst`、apiserver 的 inflight 限制、binder 的并发，都要按“每 Pod 2-3 次写”估算。
6. **监控**：dispatcher 分发延迟/失败、scheduler unit 调度延迟/attempts、binder reject 原因、Pod 在 dispatched/assumed 状态停留时间、PodGroup 超时数。
7. **演练**：杀 scheduler（dispatcher 2 分钟判 inactive，`DispatchedPodsPopulator` 每 5 分钟扫一次 stale dispatched Pod，最坏约 7 分钟才把卡住的 Pod 重置）、杀 binder（观察 assumed 堆积与选主切换）、杀 dispatcher（观察新 Pod 停止分发与选主切换）、apiserver 限流（观察 PATCH 失败后的 reconciler）。
8. **明确边界**：配额/公平、PodGroup 创建、混部隔离分别由谁负责；不要把论文里的能力当成仓库能力。

## 十一、证据索引

以下链接都 pin 到 `90de2d0`，行号按该 commit 核对。

**组件与流程**

- [dispatcher.Run 与四段队列](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/dispatcher/dispatcher.go#L159-L304)
- [dispatcher 选分片：unit 粘性 / owner 粘性 / 最空闲](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/dispatcher/dispatcher.go#L378-L484)
- [DispatchInfo 的最空闲选择（reservoir sampling）](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/dispatcher/internal/store/dispatch.go#L230-L258)
- [unit 就绪判定（gang 第一道闸）](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/dispatcher/internal/queue/unit.go#L358-L384)
- [节点分区与 NodeShuffler](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/dispatcher/node-shuffler/node_shuffler.go#L211-L296)
- [scheduler 失效判定（2 分钟）](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/dispatcher/scheduler-maintainer/maintainer_util.go#L94-L112)

**状态机与调度核心**

- [Pod 状态注解与判定](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/util/pod/podstate.go#L30-L300)
- [unitScheduler.Schedule](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/core/unit_scheduler/unit_scheduler.go#L303-L468)
- [unit 成功判定与 DispatchToAnotherScheduler](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/core/unit_scheduler/unit_scheduler.go#L470-L500)
- [PersistSuccessfulPods（assumed 注解）](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/core/unit_scheduler/unit_scheduler.go#L775-L872)
- [分区优先 + 并行过滤](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/core/pod_scheduler/pod_scheduler.go#L428-L590)
- [可行节点数量公式](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/core/pod_scheduler/pod_scheduler.go#L606-L631)
- [选主与 owner 级节点缓存](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/core/pod_scheduler/pod_scheduler.go#L778-L835)
- [默认插件（无 Score）](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/factory.go#L52-L107)
- [GT/BE 位图与 subCluster 分配](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/framework/api/switch.go#L26-L74)
- [Pod 的 switch type 解析](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/switch.go#L394-L406)
- [unit 队列排序](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/plugins/unitqueuesort/default_priority_sort.go#L46-L79)
- [Coscheduling 插件（空 Filter）](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/framework/plugins/coscheduling/coscheduling.go#L69-L100)

**抢占与 Binder**

- [抢占 searching 默认集合](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/factory.go#L65-L100)
- [可被抢占的判定](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/framework/preemption-plugins/searching/preemptibilitychecker/preemptibilitychecker.go#L51-L75)
- [新启动保护期](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/framework/preemption-plugins/searching/newlystartedprotectionchecker/newlystartedprotectionchecker.go#L60-L75)
- [binder 六阶段](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/binder/godel_binder.go#L233-L301)
- [binder 冲突检查与 Bind](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/binder/godel_binder_algorithm.go#L121-L210)
- [binder 失败拒绝](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/binder/godel_binder.go#L948-L1008)
- [PodGroup 状态机文档](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/binder/controller/pod_group_state_machine.md)

**配置、特性与文档**

- [feature gates 默认值](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/features/godel_features.go#L102-L113)
- [调度器默认常量](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/pkg/scheduler/apis/config/types.go#L60-L130)
- [性能评测方法](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/docs/performance/best-practice.md)
- [Gang Scheduling quickstart](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/docs/features/gang-scheduling.md)
- [资源预留 quickstart](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/docs/features/resource-reservation.md)
- [Job Level Affinity 设计](https://github.com/kubewharf/godel-scheduler/blob/90de2d0dd7e8e4dc99ef36b34b91a30fc171b368/docs/functionality/job-level-affinity/job-level-affinity-overview.md)

**外部资料**

- [SoCC 2023 论文（DOI）](https://doi.org/10.1145/3620678.3624663)
- [InfoQ：Gödel 在离线混部统一调度系统](https://www.infoq.cn/article/zio3yh3irgucfkir2bqx)
- [KubeWharf 组织](https://github.com/kubewharf)
- [godel-rescheduler](https://github.com/kubewharf/godel-rescheduler)

## 本 wiki 相关页面

- [调度器源码与策略：专题导读](./scheduling-overview.md)：把 Gödel 放回“实体/周期/暂记/权益/可行性”五个模型里对照。
- [kube-scheduler：对象、队列与调度主流程](./native-scheduler.md)：单进程 assume/confirm/rollback 是 Gödel 拆分的起点。
- [Volcano 调度器：Session、Action 与队列模型](./volcano-scheduler.md)：另一种 gang 与事务模型，和 Gödel 的 unit/binder 对照。
- [Kueue](./kueue.md)：作业级准入与配额，正好补 Gödel 开源版缺失的那一层。
- [Scheduling Framework：扩展点、状态与并发语义](./scheduling-framework.md)：理解 Gödel 四套框架（Pod/Unit/Preemption/Binder）与上游 Framework 的差异。
- [调度策略与约束：配额、Gang、拓扑与 DRA](./scheduling-strategy.md)：Gödel 的 gang/拓扑/分区在统一策略框架里的位置。
- [调度正确性与优化证据](./scheduling-evidence.md)：如何验证 Gödel 的 assume/绑定/回滚不变式。
- [HAMi](../../AI_Infrastructure/Accelerators/hami.md)：Gödel 的混部隔离依赖 Katalyst，HAMi 是另一条设备虚拟化路线。
- [训推混部与协同放置](../../AI_Infrastructure/Heterogeneous_Resources/training-inference-mix.md)：在离线混部的容量与干扰模型。
- [Apache Mesos](../../../Distributed_Systems/mesos.md)：两级调度与 offer 模型，和 dispatcher/scheduler 的分层对照。
