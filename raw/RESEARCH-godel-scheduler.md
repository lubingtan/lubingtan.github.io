# RESEARCH: kubewharf/godel-scheduler

调研时间：2026-12-04。代码基线：`main@90de2d0dd7e8e4dc99ef36b34b91a30fc171b368`
（2026-03-02，`git log -1`），本地 clone `.repos/godel-scheduler`。仓库无 tag/release。
本文是证据笔记：记录读了哪些文件、得到哪些结论、外部说法与代码的差异，供 wiki 页面
`src/docs/Cloud_Native/Kubernetes/Scheduling/godel-scheduler.md` 引用。

## 0. 仓库元数据（GitHub API，2026-12-04）

| 项 | 值 |
| --- | --- |
| stars / forks / watchers | 691 / 90 / 13 |
| created_at | 2023-11-07 |
| pushed_at | 2026-03-02T03:38:45Z |
| open issues | 12 |
| releases | 0（API 返回空数组） |
| contributors | 12（NickrenREN 44、lzlaa 12、yuey002 11、binacs 7、sxy390 6…） |
| commits since 2025-01-01 | 9（2025-01 2、2025-03 5、2026-02 1、2026-03 1） |
| license | Apache-2.0 |
| 依赖 | k8s.io/api|apiserver|client-go **v0.24.6**（go.mod L25-L29） |

README 宣称支持 Kubernetes 1.21.4–1.24.6。但 `docs/performance/best-practice.md` 的
评测环境写的是 **Kubernetes 1.29.14**，两者矛盾；代码基于 1.24 的 client-go，
对 1.25+ 的新 API（DRA、PodSchedulingContext 等）没有实现。

外部背景（不是代码证据）：
- SoCC 2023 论文 *Gödel: Unified Large-Scale Resource Management and Scheduling at ByteDance*，
  pp.308-323，作者含 Wu Xiang、Yakun Li、Xinyi Song 等；摘要称管理数万台机器、
  资源利用率 >60%、调度吞吐最高 5000 pods/s。
- 官方发布文章称单分片 2000+ pods/s、多分片 5000+ pods/s，最大单集群 2 万+ 节点、100 万+ Pods。
- 属于 KubeWharf（字节跳动开源项目集），不是 CNCF 托管项目；同门的 Katalyst/KubeAdmiral
  进入的是 CNCF Landscape。

## 1. 组件与入口

`cmd/` 下四个二进制：`scheduler`、`dispatcher`、`binder`、`controller`。

- dispatcher：单活（支持选主，manifest 显式 `--leader-elect=false`）。`pkg/dispatcher/dispatcher.go:159` `Run`；四段队列：
  `UnitInfos`（按 unit 聚合未排序 Pod）→ `FIFOPendingPodsQueue`（`pendingLoop` L206）→
  `SortedPodsQueue`（`sortedLoop` L304，实际是 `SortedFIFO`，见
  `pkg/dispatcher/internal/queue/sorted_queue.go:44`）→ `dispatchingPod`（L235）。
- scheduler：多实例（分片），每个实例用 `--godel-scheduler-name` 标识，用
  `--scheduler-name` 过滤它负责的高层 schedulerName（默认都是 `godel-scheduler`，
  `pkg/scheduler/apis/config/types.go:105-L111`）。
- binder：单活（支持选主，manifest 显式 `--leader-elect=false`）。`pkg/binder/godel_binder.go:68-L70` 注释明确写：
  “Binder watches for assumed pods from multiple schedulers, and binds pods if no
  conflicts, otherwise, rejects the pods.”
- controller-manager：只注册了一个控制器 `reservation`
  （`cmd/controller/app/controller_manager.go:440`）。没有 PodGroup 控制器，
  PodGroup 由外部平台创建；binder 内部有 PodGroup 状态机
  （`pkg/binder/controller/pod_group_state_machine.md`）。

CRD（来自 `vendor/github.com/kubewharf/godel-scheduler-api/pkg/apis/scheduling/v1alpha1/types.go`）：
`Scheduler`（L17）、`PodGroup`（L102）、`Movement`（L361）、`Reservation`（L484）；
node 组还有 `NMNode`（`pkg/apis/node/v1alpha1/types.go:19`）。另有 Katalyst 的
`CustomNodeResource`（CRD 清单在 `manifests/base/crds/`）。

## 2. Pod 状态机（注解即控制面）

`pkg/util/pod/podstate.go`：

- `PodStateAnnotationKey = godel.bytedance.com/pod-state`，取值 pending/dispatched/assumed
  （L33-L50、L127-L137）。
- `SchedulerAnnotationKey = godel.bytedance.com/selected-scheduler`（L34）。
- `AssumedNodeAnnotationKey = godel.bytedance.com/assumed-node`（L46）；
  `NominatedNodeAnnotationKey`（L62-L67，抢占时写）。
- 判定函数：`PendingPod` L155、`DispatchedPod` L169、`AssumedPod` L237、`BoundPod` L246、
  `AbnormalPodState` L252。
- 状态迁移的写入方：
  1. dispatcher：`sendPodToScheduler`（`dispatcher.go:460`）PATCH Pod，写
     `pod-state=dispatched` + `selected-scheduler=<shard>` + `initial-handled-timestamp` +
     trace context。
  2. scheduler：成功后 `PersistSuccessfulPods`（`unit_scheduler.go:775`）逐 Pod PATCH，
     写 `pod-state=assumed` + `assumed-node`/`nominated-node`；并行执行
     （`parallelize.Until`，同函数 L857）。
  3. binder：Bind API 写 `spec.nodeName`；绑定后 Pod 变成 bound（`BoundPod`）。
- 异常/陈旧状态回收：
  - dispatcher `PodStateReconciler`（`pkg/dispatcher/reconciler/podstatesyncer.go`）扫描
    abnormal pods 与 stale dispatched pods，重置为 pending。
  - scheduler 的 `FailedTaskReconciler` 处理“PATCH 失败但 cache 已 assume”的 Pod
    （`unit_scheduler.go:775-L872` 的注释与 `AddFailedTask`）。
  - binder 的 `BinderTasksReconciler` 处理超时/失败任务。

关键含义：每个 Pod 至少 2 次 apiserver 写（dispatched PATCH、assumed PATCH）+ 1 次 bind
（+ 抢占时删 victim）。这套设计的吞吐上限不只取决于选点，还取决于 apiserver 的写带宽。

## 3. Dispatcher 细节

- 选 scheduler（`dispatcher.go:408`）：
  - 属于 PodGroup 的 Pod → `selectSchedulerForUnit`（L378）：unit 已绑定 scheduler 则粘住；
    scheduler 不活跃/不存在则重新选。
  - 普通 Pod → `pickScheduler`（L426）→ `SupportRescheduling` 开启时按 owner 粘住
    （L433），否则 `loadBalancing`（L452）。
  - `loadBalancing` 调 `DispatchInfo.GetMostIdleSchedulerAndAddPodInAdvance`
    （`pkg/dispatcher/internal/store/dispatch.go:230`）：按“已分发未绑定 Pod 数”最少选择，
    并列时 reservoir sampling 随机。
- 队列排序：`FIFOPendingPodsQueue` 和 `SortedPodsQueue` 都是 FIFO；没有按优先级排序。
  `pkg/dispatcher/policy/manager.go` 整个文件只有 TODO，注释说将来由 PolicyManager 管
  配额队列/application/DRF/FairShare。`pkg/dispatcher/util/resource.go` 里有 DRFResource
  类型，但没有被调度路径使用。**开源版 dispatcher 的“排序策略”并没有实现。**
- unit 就绪（gang 准入的第一道闸）：`pkg/dispatcher/internal/queue/unit.go:358`
  `readyToBeDispatched`：
  - PodGroup phase 不是 Pending/Unknown（例如已 PreScheduling/Scheduled）→ 直接放行；
  - 否则要求已创建 Pod 数 ≥ `spec.minMember`，才把 unit 内所有未排序 Pod 放入 ready 队列。
  - 这解释了 quickstart 里“第一个 Pod 一直 Pending，第二个创建后两个一起 Running”。
- 节点分区：
  - 节点注解 `godel.bytedance.com/scheduler-name`
    （`pkg/util/node/node_util.go:24`）；调度器只把该注解等于自己的节点算作
    in-partition（`pkg/scheduler/cache/commonstores/node_store/node_store.go:127`、
    `snapshot.go:108-L120`）。
  - `NodeShuffler`（`pkg/dispatcher/node-shuffler/node_shuffler.go:211`）把节点分给
    “当前节点数最少的活跃 scheduler”；`ReBalanceSchedulerNodes`（L272）每分钟检查，
    当最多节点数 > 2×最少节点数时迁移节点。**但 feature gate `DispatcherNodeShuffle`
    默认 false**（`pkg/features/godel_features.go:103`），所以默认不会自动分区，
    需要外部 NodeManager 打注解或显式开启。
  - Scheduler CRD 心跳：`renewInterval=30s`；dispatcher 认为
    `LastUpdateTime` 超过 **2 分钟**未更新即 inactive
    （`pkg/dispatcher/scheduler-maintainer/maintainer_util.go:97-L112`）。
    失效后其分区内节点会被重新分配（若开 shuffle），Pod 仍由 dispatcher reconciler 修复。
- `SchedulerMaintainer.NodePartitionType` 默认 `Logical`（`scheduler_maintainer.go:62`），
  但全仓库没有任何地方读取它做决策（grep 只有赋值/注释；`NodePartitionTypeStateKey`
  也没有消费点）。`pod_scheduler.go:443` 的注释说“若为 Logical 才在找不到时扫分区外”，
  实际代码无条件扫 out-of-partition（L455-L461）。**Physical/Logical 分区是未实现的设计。**

## 4. Scheduler 细节

### 4.1 workflow 矩阵

`pkg/framework/api/switch.go:26-L34`：SwitchType 是 int64 位图，低 31 位 GT
（guaranteed），高 31 位 BE（best-effort）。每个 subCluster 分配一个 bit index
（`GetOrCreateClusterIndex`）。默认启动时创建 default subcluster 的 GT+BE 两条 workflow；
`SchedulerSubClusterConcurrentScheduling` 开启后每个配置的 subCluster 各两条
（`pkg/scheduler/scheduler.go:176-L195`）。每条 workflow 有自己的 queue、snapshot、
unitScheduler、reconciler、debugger（`pkg/scheduler/switch.go:74-L130`），共享同一个
底层 cache。最多 30+1 个 subcluster，超出会 panic（`switch.go:131`）。

Pod 的 switch type：`ParseSwitchTypeForPod`（`pkg/scheduler/switch.go:394`）读
`pod.Spec.NodeSelector[subClusterKey]`；节点读 label（L367）。因此 subcluster 并发调度
要求 Pod 用 nodeSelector 选择 subcluster，否则落到 default workflow（index 0）。

### 4.2 unit 队列

`pkg/scheduler/queue/priority_queue.go`：readyQ / backoffQ / unschedulableQ /
waitingQ（L77-L96）。默认 unit 初始 backoff 10s、最大 300s
（`pkg/scheduler/apis/config/types.go:88-L92`），`UseBlockQueue=false`（L102）。
unit 排序插件默认 `DefaultUnitQueueSort`（`pkg/plugins/unitqueuesort/default_priority_sort.go:46`）：
priority 降序 → `QueuePriorityScore` 降序 → 单 Pod unit 按 CPU/memory request 降序 →
入队时间。`DynamicSchedulingPriority` 默认 false（`features:105`），所以
`attemptImpactFactorOnPriority` 的“重试降权”默认不生效（`queue_scorer.go:42-L50`）。

### 4.3 unit 调度与 gang

`pkg/scheduler/core/unit_scheduler/unit_scheduler.go:303` `Schedule`：
1. `nextUnit()`（unit 粒度出队，不是 Pod）；
2. `constructSchedulingUnitInfo`（L470）算 MinMember/AllMember、EverScheduled；
3. `UpdateSnapshot`；
4. unit 插件：`RunLocatingPlugins`（选址：DaemonSet、JobLevelAffinity、Reservation、
   Rescheduling、VirtualKubelet）→ `RunGroupingPlugin`（按拓扑域拆 node group）；
5. 对每个 node group 调 `scheduleUnitInNodeGroup`（L533）；
6. 成功判定（L340 附近）：`(EverScheduled && len(SuccessfulPods)>0) || len(SuccessfulPods) >= MinMember`
   —— 已经调度过的 unit 只要求部分成功（扩缩容场景），首次调度要求 ≥ minMember；
7. `applyToCache` 后 `PersistSuccessfulPods` 写 assumed 注解；失败则
   `resetRunningUnitInfo`/`unReservePods` 回滚。

注意：`constructSchedulingUnitInfo` 末尾（L494-L499）只要 `gs.disablePreemption` 为 true
就设 `unitInfo.DispatchToAnotherScheduler = true`，注释却说“仅 Physical 分区且关闭抢占时”，
条件与注释不符，是一个代码/注释不一致点。

### 4.4 选点：分区优先 + 并行过滤 + 默认不打分

`pkg/scheduler/core/pod_scheduler/pod_scheduler.go`：

- `ScheduleInSpecificNodeGroup`（L167）：先 preferred nodes（job-level affinity 的
  NodeCircle/NodeGroup 里排好序的节点），再 NodeCircles。
- `ScheduleInNodeCircles`（L262）：先按 pod owner 查 isolated cache（`GetCachedNodesAndSchedule`
  L118，同一 workload 后续 Pod 复用上次可行节点），命中就 O(1)；否则走全量。
- `findNodesThatPassFilters`（L428）：先 `InPartitionList()`；没有可行节点再
  `OutOfPartitionList()`。**无条件 fallback**。
- `findFeasibleNodes`（L471）：
  - 随机起点 `rand.Intn(size)`，避免总扫同一批节点；
  - `numNodesToFind`：未配置百分比时，首次调度多成员/long-running = AllMember+50，
    其他 = AllMember+10（L606-L631）；配了 `PercentageOfNodesToScore` 则按百分比；
  - `parallelize.Until` 并发过滤（L578，worker 数=GOMAXPROCS）；
  - adaptive attenuation 提前 cancel，找到足够可行节点就停；
  - `SkipFilteringUnchangedNodes`（默认 false，`features:113`）会跳过 generation 未变的节点。
- 打分：`prioritizeNodes`（L655）汇总 score 插件；`selectHostAndCacheResults`（L778）
  取最高分，同分 reservoir sampling 随机。**默认 base plugins 没有 Score 插件**
  （`pkg/scheduler/factory.go:52-L107`：Filters 8 个、Searchings 5 组、Sortings 4 个，
  没有 Scores），所以默认行为是“在可行节点中随机选一个”，不打分、不装箱。
  需要 LeastAllocated/MostAllocated/BalancedAllocation/RequestedToCapacityRatio/
  NodeResourcesAffinity 等必须在 profile 的 `plugins.score` 里显式配置。
- 默认 Filters（kubelet launcher）：PodLauncher、Coscheduling、NodeUnschedulable、
  NodeResourcesFit、NodePorts、VolumeBinding、NodeAffinity、TaintToleration。
  注意没有 NodeVolumeLimits、没有 InterPodAffinity。
- `Coscheduling` 插件的 `Filter` 是空实现（`plugins/coscheduling/coscheduling.go:98-L100`），
  `PreFilter` 只拒绝已超时的 PodGroup（L69-L91）。**gang 不是靠 filter 实现的**，
  而是 unit 调度 + binder 的 minMember 检查。

### 4.5 抢占

`pkg/scheduler/factory.go:65-L100` 默认 victim searching 插件集合：
PodLauncherChecker → PreemptibilityChecker → NewlyStartedProtectionChecker →
PriorityValueChecker（rejectNotSure=true）→ PDBChecker。排序插件：
MinHighestPriority、MinPrioritySum、LeastVictims、LatestEarliestStartTime。

- 可被抢占条件：Pod 必须有 PriorityClass；Pod 注解
  `godel.bytedance.com/can-be-preempted=true` 直接通过；未设置则看 PriorityClass
  上的同名注解（`pkg/util/pod/util.go:746-L768`、
  `preemptibilitychecker.go:51-L75`）。没有 PriorityClass 的 Pod 永不可被抢占
  （代码 TODO 承认这是历史策略）。
- `protection-duration-from-preemption` 注解（秒）保护新启动 Pod
  （`newlystartedprotectionchecker.go:60-L75`）。
- PDB 在 searching 阶段检查，在 `binder` 的 `VictimChecking` 阶段复核
  （`manifests/base/deployment/binder-config-demo.yaml` 配了 PDBChecker）。
- 抢占的“跨节点”部分（多个 preemptor 的 victim 清理、拓扑）被推迟到 binder。

## 5. Binder 细节

`godel_binder.go:233-L301` 的 6 个 stage：

| stage | 名称 | 做什么 |
| --- | --- | --- |
| 0 | initialization | 按 unit 聚合新任务/已 assume 任务，取 framework，解析 victims 和 reservation placeholder |
| 1 | checkPreemption | 跨节点检查 victim 是否仍是原 Pod、是否已被别的 preemptor 选走、PDB 是否仍允许 |
| 2 | checkCrossNodeTopology | 跨节点拓扑约束（CheckTopology 插件） |
| 3 | checkSameNodeConflicts | 同节点冲突检测，多个任务并行；插件 NodeResourcesCheck/NodePorts/VolumeBinding/NodeVolumeLimits/NonNativeTopology |
| 4 | assumeTask | 在 binder cache 中标记 victims、assume 新任务 |
| 5 | apiCall | `DeleteVictimsAndBindTasks`：删 victim Pod、Bind 新 Pod（并行 `bindTasks` L1079） |

- 重试：`MaxRetryAttempts = 3`（`godel_binder.go:65`）；unit 超时（`scheduleTimeoutSeconds`）整组拒绝。
- 失败：`RejectFailedTasks`（L956）把 Pod 重置为 pending 并写事件；scheduler 会重新调度。
- 单活、单 goroutine 取 unit（`Run` L209-L226 的 `resolveConflicts` 循环），
  但同节点冲突检测与 bind API 调用是并行的。**binder 是整个系统的串行瓶颈和单活点（选主切换需要重建状态）。**
- binder 也做 reservation placeholder 替换（L326 附近）和 PodGroup 状态机推进。

## 6. 资源预留 / 重调度

- Reservation CRD（vendor types.go:484-L600），phase：PendingForReserve/Reserved/Matched。
  controller-manager 在 Pod 删除时创建 Reservation（`pkg/controller/reservation/reservation_controller.go:118`
  `createReservationCrdOnPodDeletion`），scheduler/binder 用“placeholder 假 Pod”占位；
  默认 TTL 60s（`--reservation-ttl`），可被 Pod/Deployment 注解覆盖。
  feature gate `ResourceReservation` 默认 false（`features:112`）。
- 重调度：`SupportRescheduling` 默认 false（`features:111`）；`Movement` CRD +
  `movementController` 消费外部 `godel-rescheduler` 的推荐。`godel-rescheduler`
  仓库 created 2025-04-14、pushed 2025-04-14（一次性代码投放），93 stars，之后无更新。

## 7. 性能数据与成立条件

`docs/performance/best-practice.md`：

- 测试：30,000 节点（KWOK 模拟）、Pod 创建速率 2000/s、总共 800,000 Pod、
  3 分片、kube-scheduler QPS/Burst=10000、日志级别 4、独立 etcd 存 events。
- 结果：Gödel 平均 ~1000 pods/s、峰值 1300+；kube-scheduler 平均 ~300、峰值 ~430。
- 生产声明：≤20K 节点、100 万 Pod、创建速率 1000/s。
- 单分片 2000+/s、多分片 5000+/s 来自官方发布文章 / SoCC 论文，不在仓库 benchmark 里。

机制解释（可验证的部分）：分区扫描 + 并发过滤 + 只找少量可行节点 + 默认不打分 +
dispatcher/binder 异步化 + unit 批量；但 binder 单活、每 Pod 2-3 次写、dispatcher 单活
都会在更高吞吐时成为瓶颈。

## 8. 外部说法 vs 代码（差异清单）

1. README/论文强调“integrated quota management / DRF / fair share”；开源仓库只有
   `pkg/dispatcher/policy/manager.go` 的 TODO 和未使用的 `DRFResource`，没有配额实现。
2. 博客说 Dispatcher 有 Sorting Policy Manager；代码是 `SortedFIFO`，没有优先级排序。
3. README 说支持 K8s 1.21.4–1.24.6；性能文档用 1.29.14 测；client-go 是 0.24.6。
4. `NodePartitionType`（Physical/Logical）未实现，实际分区只靠节点注解 + 先本分区后全域。
5. `DispatcherNodeShuffle` 默认关闭，开箱不会自动分区。
6. 默认 profile 没有 Score 插件，选点是“可行节点随机”，不是“打分最优”。
7. `constructSchedulingUnitInfo` 中 `DispatchToAnotherScheduler` 的条件与注释不符。
8. 仓库没有 PodGroup 控制器/自动创建逻辑；quickstart 需要手工建 PodGroup。
9. `job-level-affinity.md` 的设计文档链接仍是 `<TODO>`。
10. 无 release/tag，版本只能按 commit 锁定；12 位贡献者、2025 年后 9 个提交，维护活跃度低。

## 9. 未验证 / 待确认

- 在 1.25+ 集群上实际运行的兼容性（尤其 PodDisruptionBudget、EndpointSlice、CRI 变更）；
  未做集群实验。
- `Movement` 与 `godel-rescheduler` 的端到端联调未验证；两个仓库都缺少联调文档。
- 大规模下 dispatcher 单活实例的内存/延迟表现没有独立数据；官方 benchmark 未给 dispatcher
  资源占用。
- `IgnorePodsLimitAnnotationKey`、`request-template`、NonNativeResource 等特性的实际用法
  未展开，留给后续调研。

## 10. 证据链接（pinned SHA）

写入 wiki 页时使用 `https://github.com/kubewharf/godel-scheduler/blob/90de2d0.../<path>#Lx-Ly`。
主要文件：

- `pkg/dispatcher/dispatcher.go`
- `pkg/dispatcher/internal/store/dispatch.go`
- `pkg/dispatcher/internal/queue/{unit.go,sorted_queue.go}`
- `pkg/dispatcher/node-shuffler/node_shuffler.go`
- `pkg/dispatcher/scheduler-maintainer/{scheduler_maintainer.go,maintainer_util.go}`
- `pkg/util/pod/{podstate.go,util.go}`
- `pkg/scheduler/core/unit_scheduler/unit_scheduler.go`
- `pkg/scheduler/core/pod_scheduler/pod_scheduler.go`
- `pkg/scheduler/factory.go`
- `pkg/scheduler/queue/{priority_queue.go,queue_scorer.go}`
- `pkg/scheduler/framework/plugins/coscheduling/coscheduling.go`
- `pkg/scheduler/framework/preemption-plugins/searching/*`
- `pkg/binder/godel_binder.go`
- `pkg/binder/godel_binder_algorithm.go`
- `pkg/binder/controller/pod_group_state_machine.md`
- `pkg/features/godel_features.go`
- `pkg/scheduler/apis/config/types.go`
- `vendor/github.com/kubewharf/godel-scheduler-api/pkg/apis/scheduling/v1alpha1/types.go`
- `docs/performance/best-practice.md`
- `docs/features/*.md`
