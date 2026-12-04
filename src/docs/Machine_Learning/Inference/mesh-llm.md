# Mesh LLM：把多台机器的 GPU 池化成 OpenAI 端点的 P2P 推理网格

> **页面基线（2026-11-30 调研）**：本地 clone 在 `.repos/mesh-llm`，`main@d182370`，版本 **v0.80.0**（2026-11-16 发布），41 个 workspace crate。推理引擎已拆到独立仓库 [Mesh-LLM/skippy](https://github.com/Mesh-LLM/skippy)（2026-11-17 建仓）。文中 `HR/` 是 `mesh/crates/mesh-llm-host-runtime/src/` 的缩写，`RT/` 是 `mesh/crates/mesh-llm-routing/src/`。文中"文档说 X、代码是 Y"的地方都单独标注——这个仓库的 design 文档里有相当多过期或不曾实现的描述。

## TL;DR：十条结论

1. **定位是"产品化的 exo/Petals"**：把多台设备（macOS/Linux/Windows，CUDA/ROCm/Vulkan/Metal/CPU）的 GPU 与内存池化，对外暴露一个 OpenAI 兼容端点 `http://localhost:9337/v1`；请求按 `model` 字段路由到能服务它的节点，放不下就按层切到多台机器做流水线推理。
2. **它不是推理引擎**：模型管理、原生推理、层切分、OpenAI serving 归 **Skippy**（llama.cpp 系，独立仓库）；本仓是 **Mesh**——发现、准入、加密传输、路由、插件、控制台、SDK。二者靠 `Cargo.toml` 里钉死的版本 + 运行时加载的 native runtime 解耦。
3. **控制面完全去中心化**：iroh/QUIC 每 peer 一条连接，连接上按首字节复用十余种流；60s 全量 gossip 反熵，没有 master、没有事件日志（这正是不选 exo 的 event sourcing 的地方）。
4. **默认本地优先**：`local_vram ≥ ceil(model_bytes × 1.1)` 就在本机跑；命名模型只在本地不可用时才把远端 peer 纳入候选；只有 `model: "mesh"`（`auto` 是弃用别名）才在全局展开排序。
5. **没有 per-model leader 选举**：`DESIGN.md` 里"每个模型独立选举 host"的设计在当前代码里已不存在，`inference/election.rs` 只剩一行 re-export；实际是"成员广播 + 各自本地排序 + 二选一负载抽签"。唯一被选出来的角色是 **split coordinator**。
6. **拆分是流水线并行**（连续层区间），不是张量并行：每个 stage 只下载自己那段层包 GGUF 分片，激活在 stage 之间 **B2B 直连**（不经 coordinator），stage-0 独占对外 API。
7. **拆分的代价是数量级的**：仓库自带的历史基准（M4 Max + Mac mini M4，Wi-Fi）里 GLM-4.7-Flash 单机 68 tok/s，2 节点 85/15 拆到 21 tok/s，3 节点 12–13 tok/s；20ms RTT 跨城 10–25 tok/s。拆分解决"跑得起来"，不解决"跑得快"。
8. **发现靠 Nostr，加入靠 token，但 token 不是授权凭证**：NIP-89 kind `31990` 的 listing 60s 重发、TTL 120s；invite token 只是 endpoint 连接材料，"私有"必须靠 admission control 实现。
9. **信任模型"传输强、授权弱"**：QUIC 端到端加密，但默认 `trust-policy=off`；release attestation 只证明"这份二进制字节被签名过"，不证明远端正在跑它；应用层 envelope 加密代码存在但**没有运行时调用点**。
10. **平台层比推理层更工程化**：插件协议 v3、供应链 sha256 pin、SQLite 请求账本、五语言 SDK parity 都有硬约束与测试；而 MoA、虚拟模型、Lightning 计费仍是 opt-in 实验，支付实现根本不在本仓。

## 1. 项目画像

| 项 | 事实（2026-11-30） |
|---|---|
| 组织/仓库 | `Mesh-LLM/mesh-llm`，2026-02-11 创建 |
| 热度 | 4,252 stars、541 forks、168 open issues |
| 许可/语言 | Apache-2.0；Rust 2024（`edition = "2024"`），React/TS 控制台 |
| 版本 | v0.80.0（2026-11-16）；9 个月约 80 个 minor，节奏极快 |
| 核心贡献者 | `i386`(1193)、`michaelneale`(859)、`ndizazzo`(477)、`Virgile-pct`(193) |
| 姊妹仓 | `Mesh-LLM/skippy`（2026-11-17 建仓，推理引擎/native runtime） |
| 背书 | Block 工程博客《Buzz: Sharing compute powered by MeshLLM》由 spiral.xyz 的 Mic Neale 撰写；README 致谢 spiral.xyz |

**对外叙事**有三层，读文档时不要混为一谈：

- **个人/家庭**：把闲置的 Mac mini、游戏本、工作站拼成一台"虚拟大机器"，跑单机跑不动的开源模型。
- **社区**：Buzz 这类社区应用把成员的闲置算力共享出来（共享的是**推理算力**，不是 agent 本身）。
- **公开网格**：`meshllm.cloud` 上的公共网格，README 明确"严格 best-effort、无任何保证"。

Block 博客给出的规模口径是"已跑过 500B–1T 参数级模型（Qwen、Inkling）"，同时承认"分布式推理仍然很难，吞吐取决于网络与流水线填充程度"。这两个说法并不矛盾：**能跑起来**和**跑得好**是两件事。

### Mesh 与 Skippy 的分工

| | Mesh（本仓） | Skippy（独立仓） |
|---|---|---|
| 拥有 | 发现、准入、成员、传输、路由、插件、控制台、SDK、支付宿主原语 | 模型管理、原生推理、stage 切分执行、OpenAI serving |
| 依赖方向 | 依赖 Skippy 的 crate（钉版本）+ 运行时加载 native runtime | **不依赖** Mesh 的任何 crate |
| 构建产物 | backend-neutral host（禁止链接 CUDA/ROCm/ggml/llama，`scripts/check-host-imports.sh` 强制） | 按平台/后端的 native runtime 包 |

这个切分的工程含义：host 是"纯 Rust 控制面"，GPU 相关的一切都在运行期被当成外部产物加载。好处是 host 能跨平台统一发布、崩溃隔离；代价是**大量核心逻辑（层切分规划器）落在本仓之外**——见 §12 的风险 2。

## 2. 进程形态与 crate 版图

### 端口与角色

| 端口 | 用途 | 备注 |
|---|---|---|
| `9337` | OpenAI 兼容推理 API（`/v1/models`、`/v1/chat/completions`、`/v1/completions`、`/v1/responses`、`/v1/cancel`） | 默认只绑 `127.0.0.1`；`--listen-all` 才对外 |
| `3131` | 管理 API + 内嵌 Web 控制台（`--console` 可改） | `/v1/*` 在这里一律 404，避免两套 API 混用 |

节点角色（gossip 交换）只有三种：`Worker`（提供 staged 算力）、`Host{http_port}`（跑本地 serving、服务 HTTP）、`Client`（纯消费，经隧道访问）。live-state 徽章另算：`Client / Standby / Loading / Serving`。Worker 被选为 coordinator 后转 Host。

```mermaid
flowchart LR
  C["OpenAI client"] -->|"HTTP :9337"| P["本地 ingress/proxy"]
  P -->|"命名模型且本地有 placement"| L["本机 Skippy 运行时 (stage-0)"]
  P -->|"本地没有 → TUNNEL_HTTP"| Q["peer 的 ingress"]
  Q --> L2["peer 的 stage-0"]
  L -->|"激活"| S1["stage-1"]
  S1 -->|"激活 (B2B 直连)"| S2["stage-2"]
  P -.->|"STREAM_ROUTE_REQUEST"| RT["路由表"]
```

### crate 分组（41 个，挑重点）

| 层 | crate | 职责 |
|---|---|---|
| 入口 | `mesh-llm` / `mesh-llm-cli` / `mesh-llm-commands` | 二进制只做 CLI 解析与派发，零领域逻辑 |
| 宿主 | `mesh-llm-host-runtime` | 单体核心：runtime、mesh、inference、network、api、plugin、logging |
| 客户端 | `mesh-client` | 更轻的并行客户端面 |
| 嵌入 | `mesh-llm-node` / `mesh-llm-embedded-runtime` | 进程内全节点嵌入 API |
| 共享 | `mesh-llm-types` / `-protocol` / `-routing` / `-identity` / `-membership` / `-system` | 类型、protobuf、路由原语、身份、成员、本机系统 |
| SDK | `mesh-llm-sdk` / `-ffi` / `-nodejs` / `-api-server` / `-api-client` | Rust 门面、UniFFI、Node addon |
| 插件 | `mesh-llm-plugin` / `-plugin-manager` / `mesh-native-serving-plugin-api` | 插件运行时、包管理、解码期原生 ABI |
| 其他 | `-ui` / `-console-server` / `-tui` / `-log-store` / `-moa-plugin` / `mesh-mixture-of-agents` | 控制台、TUI、日志存储、MoA |

> 注意：`inference/election.rs`、`network/proxy.rs` 现在是**空壳 re-export**；`inference/pipeline.rs` 已不存在。按文档目录找代码会扑空，按 `network/openai/`、`runtime/local_split/` 找才对。

## 3. 一次请求的完整链路

### 3.1 入口与限额

| 环节 | 实现 | 硬约束 |
|---|---|---|
| accept | `network/openai/accept.rs` | 每连接一个 task，`MAX_INGRESS_CONNECTIONS = 1024`，超限直接裸写 `503 + Retry-After: 1` |
| 请求解析 | `network/openai/request_parse.rs` | body 8 MiB、64 个 header、header 5s、body 10s 宽限且 ≥64 KiB/s |
| 统一编排 | `network/openai/ingress/buffered_exchange.rs` | 顺序固定：begin_exchange → 控制面路由 → 404 非 OpenAI 路径 → 别名改写 → 准入 → peer 分流 → auto 决策 → `x-mesh-*` 校验 → 虚拟模型拦截 → 路由 |
| 模型选择 | `network/router.rs` | 见 §4.1 |
| 主机选择 | `network/openai/transport_route_model.rs`、`routing_rank.rs` | 见 §4.2 |
| 投递 | `network/openai/transport.rs` | `Local(port)` 走 loopback HTTP；`Remote(EndpointId)` 走 QUIC `TUNNEL_HTTP` |

### 3.2 本地执行与远端执行

- **本地**：`InferenceTarget::Local(port)` 指向真实推理进程的 OpenAI 端口（split 时就是 **stage-0 前端端口**）。`runtime/local.rs` 把它插到候选表**首位**，同时写 `hosted_models` 并 `regossip()`。
- **远端**：QUIC 双向流 → `network/tunnel/inbound_http.rs` → 复用同一套 ingress，但走 `execution::execute_peer_request`。
- **peer 入口是"残废网关"**：候选表里的 `Remote` 全部被剥掉 → 不能二次转发；`x-mesh-target/exclude` 指向别处返回 **409**；`model: mesh/auto` 返回 **400**；本机没有该模型返回 **503**。这条边界有专门的回归测试（`mesh/AGENTS.md` 明令保留）。

实现理由是安全：QUIC 入站请求头**不是**本地来源证明，允许转发就会把 mesh 变成开放代理。代价是客户端体验突变——上游以为"网关会帮我找模型"，一跳之后发现不会，且排错要认三个不同错误码。

### 3.3 重试矩阵

跨 target 的"继续下一个"只发生在**响应尚未提交**时；`REMOTE_UNCOMMITTED_RETRIES = 1` 只用于**同一个 peer** 的新开隧道重试。

| 结果 | 行为 | 证据 |
|---|---|---|
| `RetryableShedding`（健康但忙） | 下一个 target，无信誉惩罚 | `transport.rs:1143` |
| `RetryableContextOverflow` | 下一个，并清 cache lease | `transport.rs:1257` |
| `RetryableGateUnsatisfied`（402） | 下一个，`(model,target)` 冷却 5 min | `transport.rs:1269` |
| `RetryableResponseQuality` | 仅当还有下一个 target 时才换 | `transport_route_model.rs:400` |
| `RetryableTimeout` / `Unavailable` | 下一个 + 触发一次 `gossip_one_peer()` | `transport.rs:1300-1324` |
| `Delivered(任意 status)` | **终态**，4xx/5xx 也不换 | `transport.rs:1110` |
| `CommittedStreamFailure` | 终态（字节已流出） | `transport.rs:1154` |
| `ClientDisconnected` | 终态 | `transport.rs:1162` |

全失败映射：`ModelUnavailable → 429`、`NoHostsAvailable → 503`、workload/媒体不支持 `→ 422`。健康冷却 base 30s、指数退到 5 min、reputation TTL 20 min、2 次成功即恢复（`network/target_health.rs`）——这份状态是**进程内**的，重启清零，不 gossip。

### 3.4 HTTP/1.1 连接契约

代理**只缓冲并路由一个请求**，转发时强制 `Connection: close`，后续字节丢弃；所有自造响应也带 `Connection: close`。因此：

- 不支持 keep-alive 复用，也不支持 pipelining；每个请求都要新建 TCP + QUIC 流。
- 流式请求一旦提交响应头就不可换 target；非流式也只有 **Content-Length ≤ 1 MiB** 的响应能在回写前做质量判定并重试。
- 1024 连接上限 + 8 MiB body 是硬墙，agent 类客户端高并发时容易撞 503。

这是**有意为之的安全取舍**，不是待修的 bug（`DESIGN.md` 明写）；但对"每个 token 一个请求"的老式客户端不友好。

## 4. 路由：两层独立决策

### 4.1 先选模型（只在 `mesh`/`auto`/无 model 时）

`router.rs::pick_model_classified`：

1. **能力过滤**：`tools[]` 非空或出现 `tool_use`/`tool_result` → 只要 `caps.tool_use != None`；过滤后为空则回退全集（宁可路由错也不 503）。
2. **分层**：`parameter_count_b < 10`（或名字里单个 `<digit>B`）归"小模型层"，大模型层非空就只在大模型层抽。
3. **权重 = tok/s**：采样数 `< 3` 记中性 `25.0`；否则 tok/s 截断到 `[5.0, 100.0]`。即"快模型多接单"，但极端值被夹住。
4. **15% 探索**：`EXPLORATION_PROBABILITY = 0.15` 按副本数均匀抽（给冷 placement 保底流量），其余按容量加权。PRNG 是自带的 `SplitMix64`（可复现）。

所以 `model: "mesh"` 默认**不是** MoA、也不是"多模型投票"，而是"选一个能力兼容的模型跑单模型推理"。这一点 README 与代码一致，容易被误解。

### 4.2 再选主机

`routing_rank.rs` 的排序键 `ThroughputRankKey = (has_throughput, my_own_measurement, tps_milli, min(samples,32))`：**tok/s 优先，本机实测优先于 gossip 值**（`LOCAL_THROUGHPUT_PRECEDENCE_SAMPLES = 3`）。

- **上下文分档**：用 `body_len/4` 估 prompt token + `max_tokens`（截到 `DECODE_BATCH_HEADROOM_TOKENS`）+ margin `clamp(16,256)`，够用的进 `adequate` 档、未知的进 `unknown` 档，`adequate` 全排在 `unknown` 前。对 CJK/代码会系统性低估，表现为"偶发多跳延迟"而非明确报错。
- **二选一抽签（two-choice）**：权重 `capacity × locality_factor(rtt)`，`locality_factor` 是 50 ms→×1.0、300 ms→×0.5 的**有界** tiebreak（不是硬门槛）；抽两个，比 `(in-flight / capacity, is_far)`，低 rank 档不会被压力或近因提升。容量全等时退化为 round-robin。
- **rendezvous**：同一模型多个健康 placement 内部按 `hash(origin||peer)` 排序，保证同一来源粘同一副本，利于 KV 复用。

> **文档/代码脱节**：`DESIGN.md` 的"Latency-Aware Tensor Split"写的是 `rtt_ms < 80ms` 过滤 + 按 RTT 升序 + 贪心累加到 `≥ model_size × 1.1`。当前实现里**参与者过滤没有 RTT 条件**，聚合校验是 `sum(vram) ≥ source_model_bytes`（无 1.1 系数），1.1 只用于"单机是否自足"。`ROUTER_V2.md` 整篇（三档分类器、embedding 相似度、小模型分类）是未实现的提案。

### 4.3 亲和性（prefix cache / KV 复用）

| 维度 | 实现 |
|---|---|
| prefix hash 来源 | 显式 `prompt_cache_key` 优先；否则用"稳定脚手架"——`tools/functions/response_format/tool_choice/parallel_tool_calls` + **第一条 user 消息之前**的 system/developer 文本；再退回首条 user 文本 |
| sticky | 只认显式 `user` / `session_id`，`prompt_cache_key` 不做隐式粘性 |
| 代价模型 | 默认 prompt 4 B/token、共享前缀 8 B/token（故意高估→少算 credit），按模型从回复里学 bytes/token |
| 生效门槛 | 只有 `CacheHitWins` / `ColdWins` 才落地；最小可获益前缀 **256 token**，不足完全不参与 |
| lease | cache lease TTL 仅 **2 s**——基本只覆盖同一瞬间的突发 |
| 依赖 | 证据来自对端 gossip 的 `cache_affinity` 与 per-model prefill 速率；对端不支持就退化成普通排序 |

设计意图是"跨用户/跨会话可复用的前缀"（system prompt + 工具定义），不是"这段对话"。这在 agent 场景很有价值（同一套脚手架反复用），但对一次性对话无感。

### 4.4 `mesh` / `auto` 与 MoA 的关系

- 指令常量是 `mesh`；`auto` 是弃用别名，仅 warn 不拒。
- `serving_mode` 两级判定：缺 `model`、非 `/v1/chat/completions`、带媒体、`stream == true` → **单模型**；否则 `PluginOverride`。
- 只有装了 `mesh-moa` 插件且请求是"非流式纯文本 chat"时，虚拟模型层才拦截 `mesh` 交给委员会；流式/媒体/非 chat 一律走核心单模型。
- `HR/inference/virtual_llm.rs` + `consult.rs` 是**另一套**：推理中的 hook（图像降级 caption、熵高/复读时向 peer 求 second opinion），同步阻塞 slot，不参与主机选择。

## 5. 放置：solo-first 与层切分

### 5.1 两个判定

```text
是否本地跑：local_vram >= ceil(model_bytes * 11 / 10)     // runtime/capacity.rs
是否要拆  ：显式 --split，或上面的判定为 false
```

注意 `--local-model-only` 是另一条路：直连一个本地完整模型，绕过 mesh 网络、发现、插件、控制台，模型装不下就**启动失败**，绝不退回分布式。

### 5.2 split coordinator

- 选举规则：`vram_bytes` **最大**者；等 VRAM 时取 `node_id` **字符串最小**者；参与者按 `node_id` 排序去重，保证各节点独立算出同一结果。
- 当选后必须拿租约：逐 stage 发 claim，需 `quorum_requirement(stage_count)` 个 accept，租约 **4 小时**；stage-0 会拒绝过期/旧 term 的 claim。
- **已知坑**：后加入的更大 VRAM 节点会自选为 coordinator 并顶掉现役；代码注释自己承认旧 coordinator 的 stage-0 会"同时持有两套 topology 的权重"。

### 5.3 拆分执行顺序

1. 预检身份/架构 → 等成员（30s）→ 等参与者 settle（500 ms 轮询 + 首达 quorum 后 8 s + 成员签名稳定 8 s，最少 2 个参与者）。
2. 非 coordinator → 直接进 `Standby`，**不加载任何层**。
3. coordinator 规划 → 断言 `stage0.node_id == canonical_coordinator`（stage-0 必须是自己）。
4. **下游先起**：`stages.iter().skip(1).rev()`，从最后一层往前加载；每加载一个就把 `bind_addr` 记成前一个 stage 的 `downstream`。
5. 相邻边做激活边界校验：`validate_activation_edge(producer.output, consumer.input)` 要求 `ActivationBoundaryDesc` **完全相等**——量化/微调版本不一致直接拒绝整条 topology。
6. 最后加载 stage-0，`downstream = stage1` 的 stage-transport 端点。
7. 租约 quorum → 逐 stage claim。
8. **整链 ready + ack 之后**才把 `Local(stage0_port)` 插表并 gossip 广播；此前本机不宣称服务该模型。

激活链路是 **B2B 直连**：stage i 的出边指向 stage i+1 的 stage-transport 端点，不回 coordinator，逐 token 没有 host 中转。这与 `DESIGN.md` 的 "B2B Direct Transfer" 一致。

### 5.4 容量校验

- 总量：`sum(vram) >= package.source_model_bytes`（原始权重，无 1.1 系数）。
- 逐 stage：`required_stage_bytes(layer_weights, recurrent, kv_per_layer, ctx, lanes)` 对比该节点 VRAM 减 headroom（headroom 由 Skippy 的 `default_runtime_headroom_bytes` 给）。
- `MESH_LLM_AUTO_BALANCE_INITIAL_CUT` 可覆盖初始切点，但边界数必须匹配 stage 数且末边界 < layer_count，否则忽略并 warn。

### 5.5 性能与再平衡

仓库自带的历史基准（旧引擎，自述"可能不再可复现"，但仍是唯一公开数字）：

| 配置 | tok/s |
|---|---|
| 单机（M4 Max） | 68 |
| 2 节点 85/15 | 21 |
| 3 节点 62/31/8 | 12–13 |
| 跨城 ~20ms RTT | 10–25 |

自动再平衡（仅 `--auto-balance` 且非锁定）：60 s 窗口、繁忙度差阈值 0.20、连续 3 个窗口、冷却 300 s、回滚阈值 0.10、低于 1 tok/s 视为空闲、试验窗口需达基线 50% 才判定、最多推迟 3 个窗口。

**结论**：层切分是"容量扩展"手段，不是"延迟优化"手段。想要快，应该在单机放得下时坚决不拆（这正是 solo-first 的意义）。

## 6. 网络层：iroh/QUIC + gossip

### 6.1 传输

- iroh 1.4.1（QUIC + TLS 1.3）；服务端 ALPN 仅 `mesh-llm/1` 与 `skippy-stage/2`；并发 bidi 上限 1024。
- 多路复用：`accept_bi()` 后读 **1 字节** type（5s 超时），之后 `[1B type][4B LE len][N protobuf]`，帧上限 8 MiB；0x02/0x04 是裸 TCP relay，不做 protobuf 分帧。
- 混合版本：`mesh-llm/0` 与 `mesh-llm-control/1|2` 常量还在，但当前 decode **只走 protobuf**，`v0.rs` 只剩 legacy `TunnelMap` JSON。文档宣称"新旧节点共存"，代码上是"新连旧"的单向路径。

| byte | 流 | 语义 |
|---|---|---|
| 0x01 | GOSSIP | 双向 protobuf `GossipFrame`，唯一准入前必需流 |
| 0x02 | TUNNEL | 裸 TCP relay（compute） |
| 0x03 | TUNNEL_MAP | `TunnelMap`，B2B 端口表 |
| 0x04 | TUNNEL_HTTP | 裸 TCP relay 到对端 HTTP API |
| 0x05 | ROUTE_REQUEST | `RouteTableRequest`/`RouteTable` |
| 0x06 / 0x07 | PEER_DOWN / PEER_LEAVING | 死亡/干净退出广播 |
| 0x08–0x0a | PLUGIN_* | 插件通道/批量/插件 mesh |
| 0x0b / 0x0c | CONFIG_* | 保留（已迁 control/2，禁止复用） |
| 0x0d | SUBPROTOCOL | `MeshSubprotocolOpen` + 子协议自有分帧（如 skippy-stage/2） |
| 0x0e | DIRECT_PATH_REQUEST | 代码有，协议文档表里缺 |
| 0x0f | NATIVE_CHAT | 长度前缀 `NativeChatFrame` |

### 6.2 gossip 语义

- 每 60s 一轮；peer ≤5 全发，>5 随机挑 `K=5`。每次交换是**完整往返**：先写自己全表，再读对端；入站 gossip 立刻回包。
- **没有增量 delta**：每轮发本地全表 + 可转发的 signed records；超 8 MiB 或 4096 条时按 origin 切分，并给每个目的端维护轮转游标。
- 反放大：同一 endpoint 每 15s 最多 3 次全表回复，之后只回自己。作者注释自认"按 endpoint id 计，不是 DoS 上界"（换密钥即重置）。
- 校验：`gen == 1`，`sender_id.len == 32` 且**必须等于 QUIC 对端身份**。

### 6.3 准入：quarantine-until-gossip

新连接只进 `connections`，**不进 `peers`**；只有收到合法 `GossipFrame`（`gen=1` + 身份匹配 + 要求校验）才 `admitted`。准入前允许的流取决于信任策略：

| 策略 | 准入前允许 |
|---|---|
| `off` / `prefer-owned` | 0x01 GOSSIP、0x05 ROUTE_REQUEST、0x04 TUNNEL_HTTP |
| `require-owned` / `allowlist` | **只允许 0x01** |

准入前还有资源上限：每连接 8 个 gossip/route handler、32 个 plugin handler。

### 6.4 失效检测

| 路径 | 时延 | 机制 |
|---|---|---|
| 最快 | ~41s（`kill -9` 实测） | 连接 `closed()` → 重拨（10s）+ 重拨成功后 gossip（10s）失败即删；隧道打开失败（5s）直接判死并广播 |
| 兜底 | 名义 120s / 300s | 60s 心跳探针，失败阈值：直连 2 次、relay-only 5 次 |
| 清扫 | 360s | `PEER_STALE_SECS=180`，2× 无接触则 prune |

`PEER_DOWN` **不会被直接采信**，接收端要走：reporter 冷却 600s → 目标 180s 内见过则拒 → 未知目标忽略 → 否则主动探活（已有连接 `open_bi` 5s，或重连 8s）；同时拒绝自我驱逐。`dead_peers` 300s 内阻止 gossip 重新加入，成功 gossip 可立即复活。

### 6.5 被动节点：文档与代码不一致

`DESIGN.md` 说 `--client` "不 gossip、只拿路由表、可扩到数百 client 避免 O(N²)"。代码事实：

- client **确实跑完整 gossip**（所有角色都 `start_heartbeat()`），只是不服务模型、不 dial 其它 client、公告被剥离模型清单。
- `STREAM_ROUTE_REQUEST` 的 handler 要求对端已 admitted，且**本快照内没有发送方**（只剩常量/校验/handler）。所以"只拿路由表"已退化为"照常 gossip 成为普通成员"。
- `max_clients` 只影响 Nostr 上架/下架与打分，不是准入配额。

## 7. 发现与加入

### 7.1 Nostr 发现（NIP-89，kind 31990）

- listing 字段：`invite_token`、`serving`、`wanted`、`on_disk`、`total_vram_bytes`、`node_count`、`client_count`、`max_clients`、`name`、`region`、`mesh_id`、`publisher_serves`。
- 发布：每 60s 重发，TTL = 2× 间隔 = 120s；到 `max_clients` 主动 delist。
- 查询：kind 31990 + `k=mesh-llm`，每 relay 限 100 条、单 relay 最多 500 事件、整轮 5s 截止，逐事件验签。
- `score_mesh`：基线 100，无名/`mesh-llm` +300，上次所在 mesh +500，满员 −1000（否则 +min(headroom,20)），`min(node_count,10)*5`，`serving*10`，`wanted*15`。
- `smart_auto`：按 mesh_id 聚合取最高分，同分取更小 mesh_id；无候选则 `StartNew{models: default_models_for_vram(vram)}`。
- 重新发现：每 30s 检查，连续 90s 零 peer 才重新 discover/join。

### 7.2 invite token 的三层语义（很关键）

| 层 | 内容 | 是否等于授权 |
|---|---|---|
| 默认 token | `base64url(JSON)` 包一个 `EndpointAddr` | **否**，纯连接材料 |
| 签名 bootstrap token | `SignedBootstrapToken`，绑定 genesis policy、24h 过期、Ed25519 签名 | 证明"来自该 mesh 的创建者"，**不**证明持有者被 allowlist |
| mDNS | TXT 只放 token **指纹**、challenge、mesh_id/name/region/serving、`ep_addr` | 同 LAN 可枚举 |

`--join` / `--join-file` / `MESH_LLM_JOIN` / `invite.token` 是同一种输入的不同投递方式；读文件不开启准入。**私有 mesh = admission policy，不是保密 token**。

### 7.3 mesh_id 派生

1. 需求感知 mesh：`mesh_id = canonical_hash_hex(signed genesis policy)`。
2. 命名非受限：`sha256("mesh-llm:" + name + ":" + nostr_pubkey)`。
3. 匿名非受限：随机 128-bit hex，持久化到 `~/.mesh-llm/mesh-id`。

改 requirements（节点版本区间、协议代区间、release attestation、`require_signed_gossip`）就得到新 mesh id——**旧节点会被 `MeshPolicyMismatch` 拒绝**。本地 owner-trust 策略不进哈希，因此可以热改。这个设计很干净：把"网格身份"定义成"准入策略的哈希"，避免了"同一名字下策略悄悄变化"的坑。

## 8. 身份、准入与信任边界

### 8.1 两套身份

| | owner 身份 | 节点身份 |
|---|---|---|
| 密钥 | Ed25519 签名 + X25519 加密 | QUIC/iroh 端点密钥（`~/.mesh-llm/key`） |
| ID | `sha256(ed25519_pubkey)` 的 hex | endpoint id |
| 存储 | keystore JSON：Argon2id(19MiB,t=2,p=1) + ChaCha20Poly1305，0600；口令可进 OS keychain | 文件 |
| 生命周期 | 长期 | Client 角色默认**临时随机密钥** |
| 绑定 | owner 签 `NodeOwnershipClaim{owner_id, node_endpoint_id, expires_at}`，默认 7 天、剩 36h 续期，心跳每轮续签 | — |

信任策略四档：`off`（默认）/ `prefer-owned` / `require-owned`（只验签名）/ `allowlist`（查本地 trusted-owner 集合）。**没有交互式审批 RPC**："审批"是带外的 `mesh-llm auth trust add <owner-id>` + 每台节点各自配置。吊销只有本地 trust store，没有在线分发。

### 8.2 release attestation 能证明什么

- 二进制尾部附加 `MLATTEST` footer（24B）+ JSON claims（signer key、node_version、commit、target_triple、协议代区间、`artifact_digest`）+ Ed25519 签名。
- 校验：`artifact_digest` 必须等于"去掉 footer 后整个二进制"的 SHA-256。
- **能证明**：这份字节确实被某个密钥签过，且打包后未被改动（`valid`/`missing`/`invalid`）。
- **不能证明**：远端进程正在跑这份字节（可内存补丁/替换二进制）；也不能证明 OS/硬件可信。gossip 里的 `release_attestation` 是对端自报字段，信任锚只来自 mesh policy 的 `allowed_signer_keys` 白名单。
- 默认启动**不强制**：`invalid` 的二进制照常跑，除非 mesh 要求 certified build。

### 8.3 真正薄弱的地方

1. **attestation 与"正在运行的进程"无绑定**：自建二进制转发一段官方 attestation 字节即可通过白名单。
2. **授权粒度是 owner 不是 node**：owner 可无限签发节点证书；吊销靠本地文件，传播慢（证书 7 天）。
3. **默认不设防**：`off` 下 0x04/0x05 准入前就放行；公开/泄漏的 invite token 在无策略时近似"推理 bearer 凭证"，且 tunnel 流上没有 per-request 认证。
4. **hop 认证 ≠ 端到端声明**：`sender_id` 只认证这一跳；`peers` 里关于第三方的条目是发送者的声明，只有 `signed_records` 能补，而 `require_signed_gossip` 是逐 mesh opt-in。
5. **relay 可见元数据**：payload 加密，但 iroh relay（默认 4 个受管地址）必然看到端点 ID、IP、上下线时间、流量大小、通信对象。Nostr 侧更直接：`--publish` 把 invite token、模型名、节点数、VRAM、region 全部公开。
6. **应用层加密代码闲置**：`SignedEncryptedEnvelope` 有实现无调用点，所以当前**没有**消息级签名/加密，机密性完全依赖 QUIC 会话。

## 9. 插件与平台能力

### 9.1 插件是什么

**"由 mesh-llm 拉起的本地服务进程"**——不是 wasm，不是通用动态库。宿主 `Command::new` 起子进程，注入 `MESH_LLM_PLUGIN_ENDPOINT/TRANSPORT/NAME`，`kill_on_drop(true)`；protobuf `Envelope`，`PROTOCOL_VERSION = 3`；一条长生命控制连接 + 若干协商出来的短命 stream（Unix socket / named pipe）+ 声明式 manifest。另有进程内 built-in（`blobstore`、`mesh-moa`）与解码期原生 C-ABI（speculative proposal / tokenizer）两种形态。

| Hook 点 | 能力 |
|---|---|
| MCP | 合成 `tools/list`、`tools/call`，`/mcp` 暴露 tool/resource/prompt/completion |
| HTTP | 声明式 binding，默认挂 `/api/plugins/<name>/...`，可声明 SSE |
| 模型后端 | `openai_http` 挂外部 OpenAI 兼容端点，或插件自托管 provider（数据面尽量直连） |
| 请求改写 | `request_transform.v1`：归一化后、路由前改 body；按插件名顺序、失败即 400 fail-closed、8 MiB 上限 |
| 观测/准入 | `openai_exchange.v1` 三相位（request_received / backend_selected / exchange_finished） |
| 虚拟模型 | 接管一个 model id，`context.infer()` 反调宿主跑具体模型 |
| 侧信道 | mesh channel、mesh events 白名单、`plugin_status`、`inference_observation`、`peer_evidence` |
| UI | 声明 pages/config/contributions，升一级 tab 需 manifest + 运维双开关 |

**权限边界：无沙箱。** 官方明说插件是 "trusted native code, not sandboxed extensions"；manifest 字段注释是 "Declarations are not grants"。安装时授予 `grant_requests`，敏感能力逐项 opt-in 默认关（`allow_peer_blocks`、`allow_inference_observation`、`web_ui_primary_tab`…）。exchange 生命周期还要求 OS 层 PID 校验（Unix socket peer PID / named pipe），不匹配 fail closed。

**供应链**：catalog 条目 pin `version` + 每 target `sha256`，拒绝 tag 漂移和重打包；归档拒绝绝对路径/穿越/符号链接。健康检查 15s、endpoint 启动宽限 30s、连续 2 次失败下线；损坏插件只报 inactive，不阻断节点。

### 9.2 代表插件

| 插件 | 解决什么 | 成熟度 |
|---|---|---|
| `blackboard` | mesh 内共享 agent 状态/发现/问题，可搜索，`/mcp` 暴露三个 tool | 端到端验证样板 |
| `openai-endpoint` | 把 vLLM/TGI/Ollama/LM Studio 挂进 mesh，只需 `[plugin.settings] url` | 实用，但 0.1.2（protocol 2）装不上 protocol 3 宿主 |
| `flash-moe` | 单节点 SSD expert streaming 后端 | 明确**不做** mesh 分布式 |
| `ds4-plugin`（DwarfStar） | Apple Silicon 上用 antirez/ds4 作替代引擎 | early access，单平台 |
| `ln-payments` + wallet | Lightning 计费与结算 | 实验性，见 §10 |
| `mesh-moa` | 虚拟模型 `mesh` 的 MoA 委员会 | opt-in，默认关 |

### 9.3 Mixture-of-Agents（MoA）

- **Fan-out**：worker 数 = 可调用 placement 数；tier 由 gossip 的 GGUF tensor 参数计数决定（10B 为界），**不靠模型名解析**。
- **社团整形**：verified-small 只在还剩 ≥2 个 verified-big 时才丢弃；**全 small 池不组委**、由最强单体回答（实测 2×8B 的 0 wins/37 losses，p=0.0009）；委员会上限 6（全 small）/ 4（含 big），因为质量在 ~4 之后走平。
- **成本**：`~2N+1` calls/turn；正常 fan-out 后一致即返回，最坏 2 个串行往返；reducer 有 5s hedge 并发第二候选。
- **仲裁**：先 early-exit（2+ 一致且置信 ≥0.5 / 2+ 同一 tool 提议 / 单幸存者），否则确定性 arbiter：一致→最高置信胜；tool 一致→最佳参数；冲突或全不确定→升级 reducer。脏输出三层归一化（JSON→行式 KV→启发式）。
- **为什么默认关**：代码注释直说 "Keep the shared mesh from being consumed by one turn"；且只覆盖非流式纯文本 chat，收益有条件（全 small 更差），split-vs-MoA 的对照实验仍标 "research plan, not yet run"。

### 9.4 运维面

| 面 | 内容 |
|---|---|
| 管理 API | `/api/status`、`/api/models`、`/api/events`(SSE)、`/api/runtime/*`、`/api/control/*`、`/api/discover`、`/api/diagnostics{,/network,/split-readiness}`、`/api/logs/**`、`/api/plugins`、`/mcp` |
| 请求日志 | SQLite ledger；`active → completed/failed/rejected/cancelled/dropped` 唯一终态；默认 `metadata_only`，`redacted_artifacts` 显式开；retention 默认 **36h**；独立 SSE + replay cursor，gap 时回退 REST 权威刷新 |
| 指标 | OTLP/HTTP **metrics-only**，必须显式配端点；属性白名单 + 伪名化哈希（model selector、GPU id、peer id）；导出失败限流（首条 + 每 5 min） |
| 控制台 | React（shadcn/ui），`/v1/*` 在 3131 上一律 404；Browser Chat 只走 `/api/chat`、`/api/responses` |
| TUI | 直接写 `/dev/tty`（不用 fd1/fd2），把 stray stdout/stderr/llama.cpp 输出纳入事件流；`R` 键物理清屏修复 backend 失步 |
| SDK | Rust 门面、Node（napi-rs 3）、Python/Swift/Kotlin（UniFFI 0.32.0）；统一 `MeshNode` 三形态（client / serve-only / combined），**parity 是硬性不变量**（含测试、文档、网站示例） |
| CLI | `serve/client/setup/uninstall/doctor/status/stop`、`models *`、`gpus`、`runtime *`、`plugins *`、`discover`、`auth`、`release-attestation inspect`、`goose/claude/pi/opencode` 启动器 |

## 10. 经济模型：把闲置算力卖给网格

`earnings.md` 的闭环（**支付代码不在本仓**，本仓 `mesh-llm-payments`、`mesh-llm-wallet` 是 1 行 retired placeholder）：

```text
provider: 装 ln-payments + wallet 插件 → 在 payment.json 定价（msat/百万 token）→ serve
consumer: 装插件 → 充值（BOLT11）→ policy=automatic + daily_budget_msat → client --auto
结算    : admission deposit 计入首单且不退 → 后端 usage 定终账 → 余额异步开票
惩罚    : 3 张未付终票 → provider 拒绝该 buyer 后续付费推理
```

| 事实 | 含义 |
|---|---|
| 定价单位是 `msat`/百万 token（input/output/cache 折扣） | 极细粒度，但依赖 buyer 自报/后端 usage |
| 押金 + 发票，**没有 escrow、没有流式支付** | 信任方向是"buyer 先付、trust provider 的 usage 报告" |
| 本仓只有两个通用原语：`requires[].channel="pay.ln.v1"`（terms 对宿主不透明）+ peer evidence verifier | 宿主不解释支付语义，只做"门槛转播 + 证据校验" |
| 审计与模型校验仍是 draft；**split 收益分成未支持** | 多节点拆分时，非 stage-0 的 worker 拿不到钱 |

**判断**：链路能跑通，小额试点可行；但"信任买方用量、无托管、无审计、无分成"意味着它现在更像**社区互助 + 打赏**，不是可依赖的收入来源。想靠它变现要先解决"如何证明推理真的发生了"——这也是 ROADMAP 里 "Inference proof" 的第一条。

## 11. 横向对比

| 维度 | Mesh LLM | [exo](./exo.md) | Petals | [vLLM Production Stack](./vllm-production-stack.md) / llm-d | Model Mesh Serving |
|---|---|---|---|---|---|
| 核心问题 | 跨机器池化 + 公网/私网网格 | 本地多设备（Apple Silicon 优先） | 公网流水线推理 | 单集群高吞吐 serving | K8s 多模型 serving |
| 协调模型 | gossip，无 master | Master 单写 + 事件溯源 + 选举 | BitTorrent 式 DHT | K8s 控制器 + 网关 | K8s + 内置路由 |
| 切分方式 | **仅流水线**（连续层 + 层包 GGUF） | 张量并行 + 流水线 + RDMA(TB5) | 流水线 | 张量并行（单机/单 Pod） | 不切分 |
| 传输 | iroh/QUIC，NAT 穿透 + relay | libp2p / mDNS / TB5 RDMA | gRPC over 公网 | 集群内网络 | 集群内网络 |
| 平台 | macOS/Linux/Windows × CUDA/ROCm/Vulkan/Metal/CPU | macOS 一等公民 | Linux GPU | Linux GPU | K8s |
| API | OpenAI `/v1`（chat/completions/responses/cancel） | OpenAI + Claude + Ollama + 图像 | 自定义 | OpenAI | KServe v2 |
| 发现/市场化 | Nostr + invite + Lightning 计费 | 局域网自动发现 | 公开 swarm | 无 | 无 |
| 成熟度 | 控制面工程化，推理/支付早期 | 活跃，1.0 系 | 研究项目 | 生产级 | 生产级 |

一句话选型：

- **想在机房/云上把吞吐做到极致** → vLLM / llm-d，别用 P2P。
- **想在 K8s 上按模型多租** → Model Mesh Serving / KServe。
- **想把家里几台 Mac/PC 拼起来、且用 OpenAI SDK** → Mesh LLM 或 exo；Apple Silicon + Thunderbolt 5 RDMA 选 exo，跨平台 + 公网网格 + 插件/计费选 Mesh LLM。
- **想研究"去中心化推理网络"这一课题** → Mesh LLM 是目前最完整的工程样本（发现、准入、身份、支付原语都有）。

## 12. 成熟度评估与风险

### 已经工程化的部分

- **控制面协议**：流类型/ALPN/protobuf 有版本与代际校验，节点身份绑定、gossip 反放大、PEER_DOWN 三重验证都写进了代码而不是文档。
- **插件宿主**：协议 v3、manifest 投影（MCP/HTTP/UI）、capability 协商、健康检查与重启、供应链 sha256 pin、归档安全校验；验收文档记录 5,311 个测试通过。
- **本地可观测性**：SQLite ledger + 独立 SSE + replay/gap 恢复 + retention/cleanup 审批 + trusted-local 边界。
- **SDK parity**：五语言同形态 + 硬性不变量 + 固定 UniFFI 版本。

### 风险与坑（按严重度）

1. **文档与代码系统性脱节**：`DESIGN.md` 的"每模型选举 host"、"RTT<80ms 过滤 + 1.1× 贪心"都不存在于当前代码；`ROUTER_V2.md`、`MODEL_ROUTER.md` 是历史/提案。**照文档写架构文章必错**。
2. **核心规划算法不可审**：`plan_topology`/`rebalance_topology`/`quorum_requirement` 在 crates.io 的 `skippy-coordinator` 里，本仓只 pin 版本。任何"层怎么切、边界怎么定价"的细节都是不可验证的断言。
3. **coordinator 会抖**：更大 VRAM 节点加入会顶掉现役，旧 coordinator 可能同时持有两套 topology 权重；代码注释自认。
4. **没有 per-model leader**：多副本纯统计分摊，`deprioritized` peer 仍留作溢出容量，只有 admission state 能完全摘掉。
5. **单请求单连接**：每请求一次 TCP accept + 新 QUIC 流，1024 连接/8 MiB body 硬墙；agent 高并发易 503。
6. **重试窗口极窄**：流式提交即不可换 target；非流式只有 ≤1 MiB 响应能做事后质量判定。
7. **亲和性脆弱**：cache lease 2s、门槛 256 token、依赖对端广播 `cache_affinity`；"命中"是尽力而为。
8. **peer 入口能力裁剪**：不能转发（409）、不能 auto（400）、本机没有就 503；上游需要理解这是"执行节点"而非"网关"。
9. **状态是进程内的**：健康冷却、reputation、亲和性都不跨节点共享，重启清零，多节点可能同时把唯一可用 peer 判死。
10. **支付不可信**：buyer 信任 provider usage 报告、无 escrow、无审计、无 split 分成。
11. **插件无沙箱**：安装即授权，生态上限取决于人工审查。
12. **版本节奏极快**：9 个月 80 个 minor，0.x 无兼容承诺，接口与配置仍在动；生产使用要锁版本。

### 适合 / 不适合

| 场景 | 判断 |
|---|---|
| 团队内几台异构机器跑开源大模型，想统一成 OpenAI 端点 | ✅ 合适，solo-first + 命名模型路由开箱可用 |
| 家里 Mac + Linux 混编，模型比单机显存大 | ✅ 可试，但要接受拆分后 tok/s 掉一个量级 |
| 给 agent 集群供推理，需要工具调用/多模型 | ✅ 合适，`mesh` 自动选模型 + MCP/blackboard |
| 生产级 SLA、多租户、按 token 计费 | ❌ 现阶段不合适（0.x + 支付实验性 + 公网 best-effort） |
| 追求单请求最低延迟 | ❌ 单连接契约 + 每跳网络开销，不如单机 vLLM |
| 不可信节点上跑敏感数据 | ❌ 插件无沙箱、attestation 非运行时证明、prompt 对 provider 可见 |

## 13. 上手与源码阅读路线

```bash
# 1) 只看本机推理（不组网），最快建立体感
mesh-llm serve --local-model-only --gguf /abs/path/model.gguf --port 9337

# 2) 加入公共网格（会下载模型、起控制台）
mesh-llm serve --auto            # 推理 :9337，控制台 :3131

# 3) 只做 API 客户端
mesh-llm client --auto
curl -s localhost:9337/v1/models | jq '.data[].id'

# 4) 观察控制面
curl -s localhost:3131/api/status | jq '.peers | length, .[0]'
curl -s localhost:3131/api/discover | jq
```

从源码构建：`just build`（需要 just/cmake/Rust/sccache/mold 或 lld/Node 24）；**不要**用 `cargo build` 代替——它会跳过控制台，且不产出可运行的组合产物。

阅读顺序（按"一次请求"走）：

| 顺序 | 文件 | 看什么 |
|---|---|---|
| 1 | `mesh/docs/design/DESIGN.md` | 全局心智模型（注意 §12 风险 1） |
| 2 | `crates/mesh-llm-host-runtime/src/network/openai/ingress/buffered_exchange.rs` | 请求编排的唯一入口 |
| 3 | `.../network/router.rs`、`.../network/openai/routing_rank.rs` | 模型/主机两层选择 |
| 4 | `.../network/openai/transport.rs`、`.../reservations.rs` | 投递、two-choice、重试矩阵 |
| 5 | `.../runtime/local_split.rs`、`.../local_split/loading.rs` | coordinator、下游先起、租约 |
| 6 | `.../mesh/node/startup.rs`、`.../mesh/gossip.rs`、`.../mesh/heartbeat.rs` | QUIC、gossip、失效检测 |
| 7 | `crates/mesh-llm-protocol/proto/node.proto` | 线上字段的权威定义 |
| 8 | `crates/mesh-llm-plugin/proto/plugin.proto` | 插件能力面 |
| 9 | `crates/mesh-llm-identity/src/ownership.rs` | 信任策略的真实语义 |

## 参考资料

- 仓库：<https://github.com/Mesh-LLM/mesh-llm>（`main@d182370`，v0.80.0）
- 同期对比项目：[exo](./exo.md)（Apple Silicon 集群，单 Master 事件溯源 + 张量并行）
- 推理引擎：<https://github.com/Mesh-LLM/skippy>；切分 CLI 契约：<https://github.com/Mesh-LLM/skippy/blob/main/docs/SKIPPY_SPLITS.md>
- 架构与协议：`mesh/docs/design/DESIGN.md`、`message_protocol.md`、`NODE_OWNER_IDENTITY.md`
- 网格运维：`mesh/docs/MESHES.md`、`USAGE.md`、`CLI.md`、`EXO_COMPARISON.md`
- 插件：`mesh/docs/plugins/README.md`、`virtual-models.md`、`MOA_GATEWAY.md`
- Block 工程博客：<https://engineering.block.xyz/blog/buzz-sharing-compute-powered-by-meshllm>（2026-07-27）
- iroh：<https://iroh.computer>；Nostr NIP-89：<https://github.com/nostr-protocol/nips/blob/master/89.md>
- 相邻主题：[GPU 算力/显存池化](../High_Performance_Computing/gpu-cluster-pooling.md)、[vLLM Production Stack](./vllm-production-stack.md)、[实战记录](./vLLM%20Production%20Stack实战.md)、[Model Mesh Serving](./Model%20Mesh%20Serving:%20一种可以大规模部署ML模型的解决方案.md)、[沙箱与虚拟化技术全景](../../Cloud_Native/Virtualization/沙箱与虚拟化技术全景.md)
