# exo：把多台 Mac 拼成一台 AI 集群（事件溯源 + MLX 分布式）

> **页面基线（2026-11-30 调研）**：本地 clone 在 `.repos/exo`，`main@a60b956`（2026-11-06，"Serve requests without the master"），`git describe` = `v1.0.71-217`，即 v1.0.71 之后还有 217 个提交；源码版本 `0.3.70`（`pyproject.toml`），App 版本 `1.0.71`。正文提到"文档说 X、代码是 Y"的地方都单独标注——这个仓库的 README 与 `docs/api.md` 落后于主干（详见 §11）。

## TL;DR：十条结论

1. **定位**：把同一局域网内的多台 Apple Silicon Mac 自动组成集群，跑单台放不下的模型；对外暴露一个兼容 OpenAI / Claude / Responses / Ollama 的 API（`http://localhost:52415`），并自带拓扑视图与聊天面板。
2. **它不是"分布式训练框架"，而是"推理集群 + 设备管理 + 桌面产品"**：macOS 菜单栏 App、Sparkle 自动更新、签名公证 DMG、Homebrew cask、系统级 Thunderbolt 网络配置，构成了相当完整的交付链。
3. **技术栈**：Python 3.13 + FastAPI + **MLX / MLX distributed**；Rust（pyo3）负责 zenoh 传输与成员状态机；真正的推理跑在**独立 runner 子进程**里。
4. **控制面是单 Master + 事件溯源**：Worker/API 产生本地事件，Master 排全局序号并广播，所有节点对同一条事件流做纯函数 `apply()`。没有 WAL，只有 **10,000 条内存回放窗口 + 全量 `StateSnapshot`**。
5. **选主不是经典 Bully**，而是"广播资历 → 各自取 max"：rank = `(seniority, commands_seen, node_id)`，一轮 3s；Master 静默 30s 触发重选。
6. **成员三态 Alive/Suspect/Gone**（外加本地 Resuming）：丢失节点约 **40–42s** 判 Gone；多数派/半数/少数派三种 quorum 读决定 Master"能不能移除它"，两节点分裂要等 **5 分钟**才放弃。
7. **最新架构变动（2026-11-06，wire v7）：请求不再进事件日志**。API 节点把请求直接 HTTP 流式发给"运行该模型的输出设备"，输出设备再分发给每个 rank；Master **只负责放置**。动机是"Master 冻结/死亡/换主/追赶快照不再中断聊天"。
8. **放置引擎在"设备拓扑环"上做**：候选 = 简单环，过滤内存/分片/后端/RDMA，取最短环，按"已下载进度 + 空闲内存"打分。**代码里没有延迟/带宽度量**——这与 README 宣称的 "topology-aware, takes latency/bandwidth into account" 不符。
9. **并行方式**：Pipeline（按层切）、Tensor（层内切，要求 `hidden_size`/KV 头整除，官方口径 2 机 1.8×、4 机 3.2×）、CFG（图像正负提示）；通信后端 Ring（TCP）或 JACCL（RDMA over Thunderbolt 5，要求**任意两台都有 RDMA**）。
10. **成熟度分层明显**：macOS App、四套 API 兼容层、下载器、testkit 故障注入是生产级；Linux GPU、图像生成、P/D 分离、RDMA 属实验或"专家可用"；三重版本闸门（namespace + wire version + build）让混版集群**完全不可用**。

## 1. 项目画像

| 项 | 事实（2026-11-30） |
|---|---|
| 仓库 | `exo-explore/exo`，2024-06-24 创建，"Run frontier AI locally" |
| 热度 | **48,655 stars、3,636 forks**、474 open issues+PRs（209 issues + 265 PRs） |
| 规模 | 401 commits、33 位贡献者、Python ~10.8 万行、Rust ~6.2k 行、Swift App 72 个文件 |
| 许可 | Apache-2.0 |
| 主语言 | Python 3.13（`requires-python = "==3.13.*"`） |
| 团队 | exo labs（X [@exolabs](https://x.com/exolabs)），主要作者 Alex Cheema |
| 分发 | macOS App（`assets.exolabs.net/EXO-latest.dmg`）、Homebrew cask、源码（uv + node + rust + nix） |
| 支撑硬件 | macOS Tier 1：M3 Ultra / M4 Pro / M4 Max / M5；Linux 仅 CPU |

**版本时间线**（GitHub Releases，均为 App 版本）：

| 版本 | 日期 | 主题 |
|---|---|---|
| v1.0.64 | 2026-01-23 | GLM-4.7-Flash、无 IP 的 RDMA 发现、OpenAI tool calling |
| v1.0.65 | 2026-01-24 | RDMA/长跑集群稳定性 |
| v1.0.66 | 2026-01-26 | RDMA+TP 卡 LOADING 回归修复、逐层加载 |
| v1.0.67 | 2026-01-28 | Kimi-K2.5、MiniMax M2.1 张量切分 |
| v1.0.68 | 2026-02-25 | 自定义 HF 模型、Claude Messages API、多个新模型 |
| v1.0.69 | 2026-03-27 | **连续批处理默认开启**、Qwen3.5、M5 Pro/Max、`/v1/cancel` |
| v1.0.70 | 2026-04-17 | **多模态**、Gemma4/Qwen3.6、Flash Attention（峰值内存降 3-6×） |
| v1.0.71 | 2026-04-23 | Kimi K2.6、采样默认值、JACCL `all_sum` 修复 |

**一个值得注意的节奏问题**：GitHub Releases 停在 **2026-04-23**，但 `main` 上此后仍有 **217 个提交**（到 2026-11-06），包括 deployments/reconciler、membership 重构、wire v7、无 Master 数据面。按提交时间统计最近 400 个提交：2026-02 52、03 73、04 69、05 29、**06–09 几乎停摆（4+0+1+0）**、10 月 108、11 月 64。也就是说：**发版与主干开发脱节，且中间有过一个明显的停顿期，随后是一轮大重构**。写文章时若引用 README 的 `1.0.71`，那是 4 月的包。

## 2. 节点结构与进程模型

一个进程 = 一个节点，`Node.create()` 装配以下组件（`src/exo/main.py:78-235`）：

```mermaid
flowchart TD
  API["API (FastAPI :52415)"] -->|"POST /_exo/serve (NDJSON)"| OUT["输出设备 rank0"]
  OUT -->|"本地通道"| R0["runner rank0"]
  OUT -->|"/_exo/deliver"| R1["runner rank1"]
  API -->|"集群命令"| M["Master（选主产生）"]
  M -->|"全局序号事件"| EV["事件流 (zenoh pub/sub)"]
  EV --> W["Worker"]
  EV --> API
  W -->|"拉起/监控"| R0
```

| 组件 | 职责 | 实现位置 |
|---|---|---|
| `Router` | zenoh 传输，Rust 绑定 | `rust/networking/`、`routing/router.py` |
| `EventRouter` | 事件排序、缺口 NACK、快照替换 | `routing/event_router.py` |
| `Membership` | 最近一次报告的缓存（**不是**复制状态） | `routing/membership.py` + `rust/networking/src/membership.rs` |
| `ServingReachability` | 数据面可达性判断 | `routing/membership.py`、`shared/serving.py` |
| `Worker` | 下载模型、拉 runner、执行 plan | `worker/main.py`、`worker/plan.py` |
| `Master` | 校验命令、排全局事件、放置实例 | `master/main.py` |
| `Election` | 每节点都参与选主 | `shared/election.py` |
| `API` | 四套兼容 API + 控制台 + 集群内部路由 | `api/main.py`、`api/cluster_routes.py` |
| Runner | 子进程，一进程一个 rank，跑 MLX | `worker/runner/` |

**端口**：API 与 Dashboard 同在 `52415`（`--api-port` 可改），集群内部路由 `/_exo/*` 也在同一端口但**只允许成员调用**（按来源 IP 判断，否则 403）。发现用 UDP：组播 `ff12::e0a1:de89`，TCP 52414 / UDP 52413。

**Runner 为什么必须是独立进程**（`worker/runner/supervisor.py:317-345`）：① MLX distributed 的 `init` 在原生代码里持 GIL 阻塞等其它 rank，放线程会把 ack 和状态一起卡死；② `MLX_RANK`/`MLX_HOSTFILE`/`MLX_IBV_DEVICES` 是**进程级**环境变量，一个进程只能是一个 rank；③ 崩溃/OOM 隔离；④ `exit_with_parent` 保证节点被 `kill -9` 后 runner 不会变成孤儿继续占显存。

## 3. 事件溯源：单 Master 的全序日志

### 3.1 语义

- `State` 是 `frozen=True` 的 Pydantic 模型；`apply()` 先断言序号连续，再 `model_copy(update={last_event_applied_idx})`；`event_apply` 是纯 `match` 分发（`shared/apply.py:94-183`）。
- **两层编号**：每个发送方（Worker/API/DownloadCoordinator）在 `EventRouter` 注册时拿一个 `SystemId`，本地事件按 origin 从 0 编号 `origin_idx`；Master 用 `MultiSourceBuffer` 按 origin 收齐连续段后，赋**全局 idx** = `state.last_event_applied_idx + 1`（`master/main.py:638-669`）。
- **Master 编号即广播**：对每个事件 apply 到本地 state，**全部成功才一次性提交**并逐条发送（发送不 await 是硬要求，否则会阻塞事件循环）。
- **at-least-once**：发送方 5s 内没看到自己的事件被 Master 播回就重发；接收方按 idx/event_id 去重。缺口用 `RequestEventLog(since_idx)` NACK 补，乱序进 `OrderedBuffer`。
- 节点只认**当前 Master 的 session** 发的事件，其余直接丢弃。

### 3.2 追赶：10k 窗口 + 全量快照

| 参数 | 值 | 含义 |
|---|---|---|
| `REPLAYABLE_EVENTS` | 10,000 | Master 内存 deque 只留最近这么多条 |
| `REPLAY_BATCH_SIZE` | 1,000 | 单次回放上限 |
| `StateSnapshot` | 整个 State | instances/runners/tasks/downloads/topology/画像/deployments/`last_event_applied_idx` |

请求的 `since_idx` 早于窗口起点，或显式要快照 → 直接发全量快照。接收端先 `skip_to(snapshot_idx+1)`，再 drain 缓冲事件。

**没有 WAL**：`DiskEventLog` 只被测试引用，生产代码会删除旧事件日志目录；唯一持久化是每节点的 `deployments.json` + 墓碑，新 Master 靠 `AnnounceDeployments` 合并。

### 3.3 "索引"到底解决什么

`IndexedEvent(idx, event)` 给事件一个**全局稠密序号**，用于：apply 顺序断言、缺口检测/NACK、快照切断点、回放边界。`EventId` 本身是随机 UUID，不能排序。

> **关键事实（也是 v7 改动的核心）**：推理请求**不在**事件里。当前 `events.py` 只剩节点/实例/任务/部署/拓扑类事件；`TaskCreated` 只承载 worker 自己 plan 出的 `CreateRunner/LoadModel/Shutdown`；token/chunk 只走 runner→supervisor 的进程内通道。

## 4. 选主与成员管理

### 4.1 选主：资历广播 + 取 max

- 每轮：`_campaign` 广播自己的 `ElectionMessage`，等 `DEFAULT_ELECTION_TIMEOUT = 3s`，然后 `choose_master(candidates)` 取最大 rank。
- rank = `(seniority, commands_seen, node_id)`：`seniority` 当选后变为"本轮候选人数"，`--force-master` 直接给 `1e6`；`commands_seen` 是"跟得多近"的代理。
- 触发：成员 `became_alive/left_alive`、Master 静默 > `MASTER_SILENCE_TIMEOUT = 30s`、收到别的 Master 心跳且 rank 不低于自己、启动时初始 campaign。
- 防抖：若本轮多数候选仍在 follow 一个在场的 Master，则它留任（避免睡醒的高资历老 Master 再翻一次）；心跳类触发有 15s→300s 指数退避。
- **选主期间推理不受影响**（请求已不走 Master），但**集群变更命令会被暂停**；新 Master 的 state 可能落后，期间新请求可能 503。

> 代码注释腐化：`choose_master` 的 docstring 仍写"换 master 会停掉所有实例、所有请求失败"，与现在 carry-over 的实现矛盾。

### 4.2 成员三态与 quorum

状态：`Alive / Suspect / Gone`，以及只属于本节点的 `Resuming`（大休眠醒来时用）。非 Alive 的原因：`Disconnected`（连接断/探活无应答）、`Left`（主动退出）、`Wedged`（传输在、exo 不汇报）。

| 定时器 | 值 | 作用 |
|---|---|---|
| `TICK` | 1s | 成员检查周期 |
| `LEASE` | 10s | 存活租约 |
| `PROBE_TIMEOUT` | 2s | 主动探活 |
| `GRACE` | 30s（12+6+12） | Suspect → Gone |
| `WEDGE_TIMEOUT` | 30s | 传输在但不汇报 → Wedged |
| `SPLIT_HOLD` / `FORGET_AFTER` | 5 min | Gone 后何时不再计入 quorum |

丢失节点约 **40–42s** 判 Gone。Master **只在 Majority 读时移除 Gone 节点**：

| quorum 读 | Master 行为 |
|---|---|
| Majority | 移除节点 + 删除其实例 |
| Half（两节点走一个 / 偶数分裂） | 删实例但保留节点，等 `SPLIT_HOLD` 后不再计数 |
| Minority | 什么都不做（"被切断的多半是自己"），`FORGET_AFTER` 后对方不再计数 |

这套设计明显是被真实故障打磨出来的（提交里有大量"Mac 睡 40s 后模型被抢走""偶数分裂自封 majority""Wedged 节点反复被移除"的修复），细节质量很高。

## 5. 数据面：请求绕过 Master

### 5.1 新路径（wire v7，2026-11-06）

1. **API 节点在自己的 state 上选实例**：ready、非 prefill-only、本节点可达全部节点、有 output node 地址。
2. API 向 **output node**（文本 = rank0，图像 = 最后一级 pipeline / CFG 组 0）发 `POST /_exo/serve`，响应是 **NDJSON 帧流**；同机则进程内直调 `ServingHost.serve`。
3. output node 把 task 分发给**每个 rank**：本地 runner 直接 `start_task`，远端 `POST /_exo/deliver`；**全部收齐才回 `Accepted`**，之后逐行回 chunk（无输出就发空行心跳）。
4. **取消 = 关流**：`finally` 给每个 rank 发"task + cancelled"，直到每个 rank 收下或回 `409 x-exo-no-ready-runner`；30s 收不下就 fail 本地 runner，重启该实例所有 runner。
5. `/_exo/*` 只允许集群成员调用（来源 IP 属于 state 节点或 loopback），否则 403。

### 5.2 为什么改

提交说明写得很直白：*"master 只做 placement；请求、token、输入都不进日志，所以 master 冻结、死亡、换主、或从快照追赶，都不再终止聊天。"* 这是对"把请求塞进全序日志"这一经典错误的反省——事件溯源适合集群元数据，不适合每 token 的数据面。

### 5.3 代价与实测

| 项 | 结果 |
|---|---|
| 4 路并发、两设备实例 | pipeline **快 18–20%**；TP over RDMA **快 2–8%**；TP over TCP **慢约 10%** |
| Master 冻结/杀死/退出 | 聊天继续（旧架构会断） |
| API 与 output 之间断链 | 聊天结束（旧架构经 Master，能绕） |
| 实例内某设备暂停 | 超过 lease+probe 约 **10–12s** 结束（旧架构 15–16s） |
| 兼容性 | 所有设备必须同一 `--api-port`；跑模型的设备即使 `--no-api` 也要绑 API 端口 |
| 代价 | 请求不进日志 ⇒ **没有审计、没有重放**；`GET /events` 只有 10k 条内存事件 |
| 图像 | rank 之间不保证顺序，**同一实例的图像请求串行** |

## 6. 放置：拓扑环上的"最短可行 + 已下载优先"

### 6.1 算法

`GET /instance/previews` 会把 `sharding ∈ {Pipeline, Tensor}` × `instance_meta ∈ {MlxRing, MlxJaccl}` × `min_nodes = 1..N` 全试一遍，失败的组合也作为带 `error` 的候选返回。`place_instance` 的过滤顺序（`master/placement.py:298-491`）：

1. `allowed_nodes` / `min_nodes` / `required_nodes`（pinned 节点集合）。
2. **内存**：`Σ ram_available ≥ resident_size`（`resident_size = memory_size or storage_size`）。
3. **分片合法性**：Tensor 见下；Pipeline 家族禁用规则。
4. **取最短环**：`get_smallest_cycles`。
5. **后端**：`INSTANCE_META_BACKENDS[meta] ∩ model.backends`，且环上每个节点都支持。
6. **RDMA**：环内每条邻接边都有 RDMA，且所有节点 `rdma_ctl.enabled`。
7. **叶子偏好**：存在含叶子节点的环时只在这些环里选，把内部节点留给后续放置。
8. **打分（字典序最大）**：

```text
score(cycle) = ( Σ download_fraction(node, model),   Σ ram_available(node) )
download_fraction: Completed=1.0; Ongoing/Pending=downloaded/total; Failed=0.0
```

即"模型在这组机器上已经下得越多越好，其次空闲内存越多越好"。**下载进度不是硬过滤**（只有 reconciler 重建时用"已有文件"排除会触发新下载的节点）。

两个必须知道的语义：

- 候选只来自**简单环**（`topology.get_cycles()`），不是路径；双向链路会产生大量 2 环。树/菊花链因此只能形成 1–2 节点实例。
- 单节点会被强制改成 `MlxRing + Pipeline`——**一台机器永远不用 Tensor/JACCL**。

### 6.2 三种并行

| | 切什么 | 硬约束 |
|---|---|---|
| Pipeline | 连续层区间，按各节点内存比例分配（最大余数法） | 每节点 ≥1 层；`n_layers ≥ 节点数`；部分家族禁用多机（Gemma 4、DeepSeek V3.1-8bit） |
| Tensor | 层内矩阵：q/k/v/gate/up 按列，o/down 按行 | `hidden_size % N == 0`；KV 头 `% N == 0`（家族可声明不切）；家族 `tensor_parallel_divides`；**每节点**都要装下 `resident // N`；卡片 `supports_tensor` |
| CFG | 两条完整 pipeline：正/负提示各一条 | `uses_cfg`；`world_size ≥ 2` 且为偶数；仅图像 |

Tensor 的整除条件被家族进一步收紧（如 DeepSeek V4 要求节点数整除 8）；代码自己注释"这个条件不够正确，只是够用"。

### 6.3 通信后端

- **MlxRing（TCP）**：放置时选随机端口，每 rank 写一个 host 列表（自己 `0.0.0.0:port`，左右邻居真实 IP，非邻居填 `198.51.100.1:0` 占位），runner 写临时 JSON 并 `init(backend="ring", strict=True)`。接口优先级 `thunderbolt > maybe_ethernet > ethernet > wifi`。
- **MlxJaccl（RDMA over TB5）**：`matrix[i][j]` 存 i→j 的 RDMA 接口名，**任意 i≠j 都必须有 RDMA 连接**，否则直接抛 "requires all-to-all RDMA"；rank0 兼 coordinator。RDMA 实例默认开 `MLX_METAL_FAST_SYNCH`。
- **集合通信**：Pipeline 在层边界 `send` 隐藏状态（可带 top-k），decode 每步 `all_gather` logits 后各 rank 用相同 logits 采样；控制面用 `all_sum` 做 barrier、取消协商、任务顺序对齐（避免各 rank 入队顺序不同导致 TP 死锁）；Tensor 由 `shard_linear` 内部做 all-reduce/all-gather。
- **默认是 Ring，不是 RDMA**：`instance_meta` 默认 `MlxRing`，要显式选 JACCL；只有部署重建时 RDMA 不可用才自动回退 Ring。

### 6.4 内存模型：只算权重

- 每节点 shard：Pipeline `resident × 层数比例`；Tensor `resident // world_size`。
- 可用内存 = `min(ram_available, gpu_working_set)`，后者约 75% RAM——这是事实上的 headroom，**没有额外系数**。
- 未加载完的 runner 按"尚未加载的层"预占内存，避免两个并发 launch 挤进同一块。
- **没有 KV cache / 激活 / 临时 buffer 的建模**；长上下文、大 batch 仍可能 OOM。

## 7. 推理执行

- **权重加载**：每台参与节点都下载**完整 checkpoint**（不按层裁剪），Pipeline 各节点只物化自己的层（`layers[start:end]`），首/末层套通信 wrapper，逐层 `mx.eval` + `clear_cache` 并上报进度；Tensor 在每层替换线性层（`shard_linear`）并改 `n_heads/n_kv_heads`。embed/lm_head/norm **不切**，每个 rank 都保留。
- **Continuous batching（v1.0.69 起默认）**：包 mlx-lm `BatchGenerator`，但 prefill 自己先整段做完，再把最后 2 个 token 连同 cache 插进 batch；新请求在 decode 步之间插入，单实例并发上限 `EXO_MAX_CONCURRENT_REQUESTS = 8`。取消不是移除，而是置 `max_tokens=0` 让它当步正常结束（避免 pipeline 死锁）。
- **Prefix cache**：每 rank 独立 `KVPrefixCache`，按最长公共前缀匹配；SSM 模型回退到最近 snapshot；LRU 上限 **64 条 / 总 RAM 10% / 实际占用超 70–85%**（阈值随机器内存选）；只有前缀 ≥1000 token 且命中率 ≥0.5 才更新原 entry。27B hybrid 一条 entry ≈150MB，历史上 300 条后速度掉到 1/3。
- **Prefill chunking / pipeline 重叠**：普通 prefill 以 4096 token 为 chunk；pipeline 且 prompt ≥4096 时用 `pipeline_parallel_prefill`（前导/尾部 dummy 迭代填流水，chunk 缩小到 `4096/min(4,W)`），PR 口径 **最高 1.98× prefill 加速**（2 节点）。
- **没有投机解码**（无 draft model / MTP 路径）。
- **P/D 分离是实验特性**：`ENABLE_DISAGGREGATION=true` + 请求带 `prefill_endpoint` 时把 prefill 发到远端，KV 按 chunk 流回；Dashboard 的 `/advanced` 页面就是给这个用的。
- **模型面**：17 个家族目录、158 张推理模型卡 + 18 张图像卡；自定义 HuggingFace 模型走 `POST /models/add`（读 config/index 推层数/hidden/KV 头），`trust_remote_code` 默认关闭。

## 8. 对外 API 与产品形态

| 组 | 端点（节选） |
|---|---|
| OpenAI 兼容 | `POST /v1/chat/completions`、`GET /v1/models` |
| Claude | `POST /v1/messages` |
| OpenAI Responses | `POST /v1/responses` |
| Ollama | `/ollama/api/chat`、`/generate`、`/tags`、`/show`、`/ps` |
| 实例生命周期 | `GET /instance/previews`、`POST /instance`、`POST /place_instance`、`GET /instance/await`（SSE）、`DELETE /instance/{id}`、`POST /deployments/{id}/resume` |
| 模型 | `GET /models`、`POST /models/add`、`GET /models/search` |
| 集群 | `/state`、`/membership`、`/events`、`/v1/devices-on-other-versions`、`/node_id` |
| 下载/图像/bench | `/download/*`、`/v1/images/*`、`/bench/chat/completions` |

- **四套 API 共用一套内部类型** `TextGenerationTaskParams`：除 `input`（给引擎的角色+文本）外还保留 `chat_template_messages`，让四套协议共用同一份 chat template 渲染路径。tool calling 统一折成 OpenAI `tools` 形状；Claude `tool_use/tool_result`、Responses `function_call/function_call_output`、Ollama 字段各自映射。reasoning 用 `ReasoningDialect` 决定多轮是否回传历史思考。
- **实例生命周期**：previews → 选一个 → `POST /instance` → `GET /instance/await`（SSE，每 0.1s 轮询本节点 state，直到该 model 出现实例，**不保证模型已加载完**）→ 推理 → `DELETE`。请求本身会等到实例出现在 state（命令超时 46s = 30+5+2×3+5），模型 readiness 另等最多 30s。
- **下载器**是代码里最扎实的部分之一：pin 到具体 commit、写 `manifest.json`、每文件 `.partial` **边写边算 hash**（sha256 或 git blob sha1）、并发 8 个文件、小文件优先、断点续传、429 遵守 `Retry-After`、60s 无数据断连重试、30min 无进展放弃、多目录按剩余空间选、只读目录永不写删、离线模式只认完整下载。
- **前端**：SvelteKit 2 + Svelte 5 runes + Tailwind 4，hash 路由；页面为拓扑视图/聊天、下载、集成（Claude Code/opencode/codex/OpenClaw/Pi/Open WebUI 配置片段）、traces、advanced（P/D）；`/state` 每 1s 轮询。
- **macOS App**：菜单栏常驻，内嵌运行时子进程，注入 `EXO_BUILD_ID`/`HF_TOKEN`(Keychain)/`EXO_*`；发布走 Sparkle（`assets.exolabs.net/appcast.xml`，每小时检查）。**为什么要系统级网络配置**：多台 Mac 用 Thunderbolt 直连时 macOS 默认桥成 `bridge0`，3 台以上环形接线会广播风暴，且 RDMA 需要每个 TB 口独立链路；所以 App 安装 root LaunchDaemon `io.exo.networksetup`，拆桥、建 `exo` 网络位置、给每个口独立 DHCP，并每约 30 分钟保活。代价是**这个网络位置下用户自定义的固定 IP/DNS/代理会失效**。
- **版本闸门**：发现报文里带 8 字节 = `blake3(namespace)[0:3] + wire_version + blake3(build_id)[0:3]`，三者全等才连接。`build_id` = `EXO_BUILD_ID`（App）或 `exo 0.3.70, mlx X, mlx-lm Y`（源码）。所以 App 与同版本源码也不互连；Mac 与 Linux 因 MLX 构建不同永久不互连；**滚动升级不可能**，必须整集群一起换。`GET /v1/devices-on-other-versions` 专门告诉你"看得见但连不上的设备是哪种原因"。

## 9. 与 Mesh LLM 对比

| 维度 | exo | Mesh LLM |
|---|---|---|
| 语言/栈 | Python 3.13 + FastAPI + MLX；Rust 做传输 | Rust（host）+ Skippy/llama.cpp 推理 |
| 控制面 | **单 Master + 事件溯源**（请求已移出日志） | **gossip，无 master** |
| 协调风格 | 全局全序、选主、quorum 读 | 最终一致、成员广播、本地排序 |
| 切分 | **Tensor + Pipeline + CFG** | **仅 Pipeline**（连续层 + 层包 GGUF） |
| 通信 | zenoh pub/sub + MLX Ring/JACCL(RDMA TB5) | iroh/QUIC + 自定义 stage transport |
| 平台 | macOS Apple Silicon 一等；Linux 仅 CPU | macOS/Linux/Windows × CUDA/ROCm/Vulkan/Metal/CPU |
| 模型产物 | 每节点完整 MLX 权重（按层物化） | 层包 GGUF 分片（每节点只下自己那段） |
| 发现 | 自建 UDP 组播（同网段） | Nostr 公网 + invite token + mDNS |
| 身份/信任 | 局域网内互信，无准入 | 节点身份 + admission policy + release attestation |
| 计费 | 无 | Lightning 插件（实验） |
| 对外形态 | macOS App + Dashboard | CLI + Web 控制台 + 插件 + SDK |
| 网络范围 | 局域网（TB5 优先） | 局域网到公网网格 |
| 性能叙事 | 加机器**变快**（TP 1.8×/3.2×，RDMA 降延迟） | 加机器**跑得起来**（拆分后 tok/s 降一个量级） |

**一句话**：exo 把"多台 Mac"当成一台 NUMA 机器来优化（张量并行 + RDMA + 连续批处理），Mesh LLM 把"多台机器"当成一张 P2P 网络来编排（发现、准入、路由、计费）。前者赢在单集群延迟与产品体验，后者赢在跨网络、异构与开放性。

## 10. 工程与测试

- **严格类型**：basedpyright `strict` + `failOnWarnings`，禁止 `reportAny/reportUnknown*`；`RULES.md` 要求纯函数、pydantic `frozen+strict`、UUID 幂等标签、禁止三字母缩写。`RULES.md` 的 commit 前缀规范与实际历史不符（实际是句子式提交）。
- **测试**：208 个测试文件；`exo.testkit` 可在单机起 N 个真实 exo 进程 + stub 引擎 + **模拟网络**，支持 `kill -9`/`SIGSTOP`/断网/重启，`tests/test_dataplane.py` 覆盖"master 冻结/杀死/退出、rank 被杀、rank 拒绝投递、取消、并发"等场景——这是仓库最被低估的部分。
- **CI**：nix flake（crane + fenix + uv2nix + dream2nix）在 aarch64-darwin / x86_64-linux / aarch64-linux 上 `nix build` + `nix flake check`；macOS 跑快速 pytest，Linux 跑 testkit 快集；`cluster-nightly.yml` 每晚全量场景。
- **发布**：`v*` tag → 校验 tag 在 main → 必须有带 release notes 的 draft → 签名+公证 DMG → 生成 Sparkle appcast 上传 S3 → GitHub Release。

## 11. 风险与坑（基于代码事实）

1. **单 Master 串行、无 WAL**：所有事件过一个 Python 循环和一个 deque，每次 apply 复制整份 frozen State（Topology 还深拷贝）；master 崩溃只能靠"新 master 用自己的 state + 各节点重报"，最近事件丢失。
2. **快照是全量单消息且按订阅广播**：State 含 tasks/downloads/画像，可能数 MB；`>1 MiB` 只告警，zenoh 队列满即 Drop；换 master 时 N 个节点各请求一次，形成 O(N²) 放大。
3. **选主无 quorum 门槛、无租约/fencing**：被切开的少数派可以自选 master，两边都处理命令；`Master._command_processor` 不检查 session，只有事件处理过滤旧 session。
4. **跨 master 冲突解决很薄**：`command_id` 去重只保留 10 万条且每个 master 自己记；deployment 有 revision/墓碑合并，实例、instance-link、model card 没有。
5. **成员视图是局部的**，两节点可短暂不一致；API 用自己视图选实例，master 用自己视图放置/移除，滞后会造成 503 或"谁 Gone"判断不同。
6. **两节点/偶数分裂要等 5 分钟**：Half 不移除 Gone，模型可能 5 分钟内不迁走；这是"宁可慢也不要脑裂"的取舍。
7. **版本闸门使滚动升级不可能**：wire v7 + build_id 全等才连；同一 package version 的不同源码构建仍可能互连，而 rank 之间的 MLX 协议不在 schema 校验内（代码自己承认）。
8. **README 与代码漂移**：宣称"拓扑感知考虑延迟/带宽"，实际只有接口类型优先级；宣称"默认 cluster name 是版本号"，代码是常量 `"exo"`；`--bootstrap-peers` 已被移除（README/TODO 仍提）；`docs/api.md` 缺 10+ 端点且把 previews 写成数组（实际是 `{previews:[...]}`）。
9. **放置模型只算权重**：KV/激活未建模，长上下文/大 batch 可能 OOM；图像模型更明显（text encoder/VAE 每节点全量复制，却按 transformer 比例摊）。
10. **最小环裁剪早于后端/RDMA 过滤**：最小环不支持所选后端时直接报错，即使更大的环可用；8 节点全互联约 1.6 万个环，枚举组合爆炸。
11. **JACCL 校验不一致**：`is_rdma_cycle` 只查环内邻接边，设备矩阵却要求任意两点都有 RDMA——4 节点 RDMA 环能过放置、在建矩阵时失败。
12. **默认 Ring 而非 RDMA**，且连续批处理的 prefill 是阻塞的（长 prompt 会卡住同实例所有 decode）；prefix cache 每条 deepcopy 整份 cache，代价高。
13. **无审计/重放**：请求不进日志后，排障只能靠各节点 `/_exo/serving` 诊断端点和 10k 条内存事件。

## 12. 适用 / 不适用

| 场景 | 判断 |
|---|---|
| 几台 Apple Silicon Mac（尤其 M3 Ultra/M4 Max）想跑 235B–671B 级模型 | ✅ 首选；TP+RDMA 是同类里最成熟的 |
| 家里 Mac 集群 + 现成 OpenAI/Claude 客户端 | ✅ macOS App 体验完整 |
| 需要单机放不下、但希望**加机器变快** | ✅ 张量并行是 exo 的核心差异化 |
| 跨公网、跨机房组集群 | ❌ 局域网产品；没有公网发现/穿透/准入 |
| Linux/NVIDIA 生产环境 | ❌ 目前仅 CPU；CUDA 在 Planned |
| 需要多租户、鉴权、计费 | ❌ 集群内互信，没有身份/计费层 |
| 需要滚动升级、混版共存 | ❌ 三重版本闸门，必须整集群同步升级 |
| 需要请求审计/回放 | ❌ 请求已移出事件日志 |

## 13. 上手与源码阅读路线

```bash
# macOS App（推荐）
brew install --cask exo

# 源码（macOS，需 Xcode + brew + uv + node + rust）
git clone https://github.com/exo-explore/exo
cd exo/dashboard && npm install && npm run build && cd ..
uv sync --extra mlx          # Linux: --extra mlx-cpu
uv run exo                  # dashboard + API on http://localhost:52415

# 最小 API 流程：预览 → 创建 → 等待 → 推理 → 删除
curl "http://localhost:52415/instance/previews?model_id=mlx-community/Llama-3.2-1B-Instruct-4bit"
curl -X POST http://localhost:52415/instance -H 'Content-Type: application/json' -d '{"instance":{...}}'
curl -N "http://localhost:52415/instance/await?model_id=mlx-community/Llama-3.2-1B-Instruct-4bit"
curl -N -X POST http://localhost:52415/v1/chat/completions -d '{"model":"...","messages":[...],"stream":true}'
```

| 顺序 | 文件 | 看什么 |
|---|---|---|
| 1 | `src/exo/main.py` | Node 如何装配所有组件、启动顺序 |
| 2 | `src/exo/shared/apply.py`、`shared/types/state.py` | 事件溯源的核心语义 |
| 3 | `src/exo/master/main.py` | 命令校验、全局编号、回放/快照、节点移除 |
| 4 | `src/exo/shared/election.py`、`routing/event_router.py` | 选主与事件排序/NACK |
| 5 | `rust/networking/src/membership.rs` | 成员状态机与所有定时器（权威） |
| 6 | `src/exo/master/placement.py` | 环枚举、过滤、打分、内存模型 |
| 7 | `src/exo/worker/plan.py`、`worker/runner/supervisor.py` | runner 生命周期与故障处理 |
| 8 | `src/exo/worker/engines/mlx/`（`sharding/`、`generator/`、`cache.py`） | 切分、批处理、prefix cache |
| 9 | `src/exo/api/cluster_routes.py`、`worker/serving.py` | 无 Master 数据面 |
| 10 | `src/exo/testkit/` | 故障注入与模拟网络（读测试最快理解不变量） |

## 参考资料

- 仓库：<https://github.com/exo-explore/exo>（`main@a60b956`）
- 关键提交：`a60b956` "Serve requests without the master"（wire v7）、`f338f05`（membership/quorum 重构）、`1d72c2a`（NodeLeft）
- 文档：`README.md`、`docs/api.md`、`PLATFORMS.md`、`RULES.md`、`AGENTS.md`
- 外部评测：Jeff Geerling《15 TB VRAM on Mac Studio – RDMA over Thunderbolt 5》（<https://www.jeffgeerling.com/blog/2025/15-tb-vram-on-mac-studio-rdma-over-thunderbolt-5>）
- 相邻主题：[Mesh LLM](./mesh-llm.md)（P2P 推理网格）、[GPU 算力/显存池化](../High_Performance_Computing/gpu-cluster-pooling.md)、[沙箱与虚拟化技术全景](../../Cloud_Native/Virtualization/沙箱与虚拟化技术全景.md)
