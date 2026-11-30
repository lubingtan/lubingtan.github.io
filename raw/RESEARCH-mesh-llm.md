# RESEARCH: Mesh LLM（Mesh-LLM/mesh-llm）

调研日期：2026-11-30
本地 clone：`.repos/mesh-llm`，`main@d182370`，workspace version **0.80.0**
上游：<https://github.com/Mesh-LLM/mesh-llm>（2026-02-11 创建；4,252 stars / 541 forks / 168 open issues；Apache-2.0；Rust 2024）
姊妹仓：<https://github.com/Mesh-LLM/skippy>（2026-11-17 创建，推理引擎/native runtime）

> 用途：本文件是 `src/docs/Machine_Learning/Inference/mesh-llm.md` 的来源笔记，保存一手证据（文件:行号）与"文档 vs 代码"差异，便于下次追更时对照。

## 1. 项目元数据（GitHub API，2026-11-30）

| 字段 | 值 |
|---|---|
| created_at | 2026-02-11T03:18:27Z |
| pushed_at | 2026-11-29T23:03:07Z |
| stargazers / forks / open issues | 4252 / 541 / 168 |
| license | Apache-2.0 |
| language | Rust |
| homepage | meshllm.cloud |
| latest release | v0.80.0（2026-11-16T06:09:50Z） |

贡献者（前五）：i386 1193、michaelneale 859、ndizazzo 477、Virgile-pct 193、IvGolovach 98。

外部口径：Block 工程博客《Buzz: Sharing compute powered by MeshLLM》（2026-07-27，作者 Mic Neale，spiral.xyz Principal Engineer）称已跑 500B–1T 参数级模型（Qwen/Inkling），并承认分布式推理吞吐取决于网络与流水线填充；公共网格 best-effort。

## 2. 仓库结构

- 产品树 `mesh/`：`crates/`（41 crate）、`docs/`、`sdk/`、`deploy/`、`evals/`、`website/`
- host 禁链 GPU：`scripts/check-host-imports.sh`（不得链接 CUDA/ROCm/Vulkan/Metal/ggml/llama）
- 构建：`just build`（下载 pinned Skippy release 的 native runtime 或源码构建）；`cargo build` 不算完整构建

关键 crate：`mesh-llm-host-runtime`（宿主单体）、`mesh-client`、`mesh-llm-membership`、`mesh-llm-protocol`、`mesh-llm-routing`、`mesh-llm-identity`、`mesh-llm-plugin`、`mesh-llm-moa-plugin`、`mesh-mixture-of-agents`、`mesh-llm-sdk/-ffi/-nodejs`。

## 3. 请求链路证据（`HR/` = `mesh/crates/mesh-llm-host-runtime/src/`）

| 事实 | 证据 |
|---|---|
| 推理端口默认 9337，仅绑 127.0.0.1 | `HR/network/openai/accept.rs:78` |
| 入口连接上限 1024，超限裸写 503 | `accept.rs:97-105` |
| body 8 MiB、64 header、header 5s、body 10s 且 ≥64 KiB/s | `HR/network/openai/request_parse.rs:43-75` |
| 统一编排顺序 | `HR/network/openai/ingress/buffered_exchange.rs:46-198` |
| peer 入口剥掉所有 Remote 候选（不可二次转发） | `HR/network/openai/ingress/execution.rs:10-13` |
| peer 入口 `x-mesh-target` → 409；`mesh/auto` → 400；本机无模型 → 503 | `execution.rs:17-89`、`ingress.rs:997-1006` |
| 模型选择：工具能力过滤、10B 分层、tok/s 权重 [5,100]、15% 探索 | `HR/network/router.rs:73-305` |
| 主机排序键 ThroughputRankKey | `HR/network/openai/routing_rank.rs:84-107` |
| 上下文估算 body_len/4 + max_tokens 截断 + margin clamp(16,256) | `routing_rank.rs:43-66` |
| two-choice 权重 = capacity × locality_factor（50ms→1.0，300ms→0.5） | `HR/network/reservations.rs:179-278`、`router.rs:151-181` |
| rendezvous 排序 `hash(origin||peer)` | `HR/mesh/peer_state.rs:641-655` |
| 重试仅在响应未提交时；同 peer 最多 1 次 | `HR/network/openai/transport.rs:52,1622-1725` |
| Delivered 即终态（4xx/5xx 不换 target） | `transport.rs:1110-1136` |
| 全失败映射 429/503/422 | `transport.rs:814-857` |
| 健康冷却 base 30s→5min、reputation TTL 20min | `HR/network/target_health.rs:13-17` |
| prefix hash 来源（prompt_cache_key / 脚手架 / 首条 user） | `RT/affinity.rs:191-292` |
| 最小可获益前缀 256 token | `HR/network/affinity.rs:20,619`、`request_cost.rs:175` |
| cache lease TTL 2s | `HR/network/affinity.rs:29` |
| 强制 `Connection: close`（单请求单连接） | `request_parse.rs:913-917`、`relay.rs:63,93` |
| 非流式 ≤1 MiB 才能做质量重试 | `HR/network/openai/response/relay.rs:211-256` |

## 4. 放置与拆分证据（`HR/`）

| 事实 | 证据 |
|---|---|
| 本地自足判定 `local_vram >= ceil(model_bytes*11/10)` | `HR/runtime/capacity.rs:5-6,202-210` |
| 是否拆：显式 `--split` 或上式为 false | `HR/runtime/local_split.rs:155-172` |
| coordinator = max vram，同值取最小 node_id | `local_split.rs:691-701` |
| 参与者按 node_id 排序去重 | `HR/runtime/local_package.rs:723-726` |
| 租约 quorum + 4 小时 | `HR/runtime/local_split/loading.rs:1341-1390`、`local_split.rs:47` |
| 下游先起 `skip(1).rev()` | `loading.rs:695` |
| 激活边界必须完全相等 | `HR/runtime/local_split/activation_edge.rs:14-36` |
| 总量校验 `sum(vram) >= source_model_bytes`（无 1.1） | `HR/runtime/split_planning.rs:1073-1090` |
| 逐 stage 校验 vs vram - headroom | `split_planning.rs:1104-1130` |
| settle：500ms 轮询 + 8s + 8s，最少 2 参与者 | `HR/runtime/split_participant_settle.rs:12-19`、`local_package.rs:14` |
| auto-balance 参数（60s/0.20/3 窗口/300s 冷却/0.10 回滚） | `HR/runtime/local_split/auto_balance.rs:52-68,128-132` |
| stage 传输独立流类型 | `HR/network/tunnel.rs:60-105` |

历史基准（`mesh/docs/BENCHMARKS.md`，自述"historical / 可能不再可复现"）：GLM-4.7-Flash-Q4_K_M 17GB，M4 Max + Mac mini M4 Wi-Fi：单机 68 tok/s、2 节点 85/15 为 21、3 节点 62/31/8 为 12–13；跨城 20ms RTT 10–25 tok/s。

## 5. 网络证据

| 事实 | 证据 |
|---|---|
| iroh 1.4.1 | `HR/Cargo.toml:74` |
| 服务端 ALPN `mesh-llm/1` + `skippy-stage/2`；bidi 上限 1024 | `HR/mesh/node/startup.rs:88-96,49-51` |
| 1 字节流类型（5s 超时）+ 4B LE 帧 + 8 MiB | `HR/mesh/connections/inbound.rs:148-165`、`protocol/mod.rs:22-45` |
| gossip 60s；peer>5 随机 K=5 | `HR/mesh/heartbeat.rs:485-498,80-90` |
| gossip 全表往返、无增量 | `HR/mesh/gossip.rs:804-841` |
| 全表回复限流 15s/3 次 | `HR/mesh/gossip/reply_limit.rs:20-24` |
| 准入 gen==1 + sender_id==QUIC 身份 | `protocol/mod.rs:214-229` |
| 准入前允许流随 trust policy 变化 | `HR/mesh/peer_state.rs:292-324` |
| 失效：重拨 10s + gossip 10s；心跳 2/5 次；stale 180/360s | `HR/mesh/connections.rs:776-826,994-1006`；`membership/src/peer_health.rs:15-30`；`peer_state.rs:195-197` |
| `kill -9` 实测 ~41s | `mesh/docs/design/DESIGN.md:288` |
| PEER_DOWN 验证：reporter 600s 冷却、180s 守护、5s/8s 探活 | `HR/mesh/peer_state.rs:1016-1071`、`peer_health.rs:306-320` |
| client 角色也跑 heartbeat | `HR/runtime/run_auto.rs:1080` |
| STREAM_ROUTE_REQUEST 无发送方 | 全仓仅常量/校验/handler |

## 6. 发现与身份证据

| 事实 | 证据 |
|---|---|
| Nostr kind 31990，tag `d=mesh-llm`/`k=mesh-llm`/`expiration` | `HR/network/nostr/contracts.rs:5-6`、`publish.rs:66-82` |
| listing 字段（含 invite_token） | `contracts.rs:17-64` |
| 60s 重发，TTL 120s | `runtime/serving_surface.rs:1090`、`publish.rs:381` |
| 查询 100 条/relay、5s 截止 | `discovery.rs:238-380` |
| score_mesh 公式 | `auto.rs:31-79` |
| invite token = base64url JSON / SignedBootstrapToken（24h） | `mesh/connections.rs:569-586`、`requirements.rs:996-1038` |
| mDNS `_mesh-llm._tcp.local.` TXT 只放 token 指纹 | `network/discovery.rs:13,129-150` |
| mesh_id 三派生 | `membership/src/requirements.rs:395-397`、`identity_persistence.rs:4-50` |
| owner_id = sha256(ed25519_pubkey) | `identity/src/keys.rs:87-91` |
| keystore Argon2id(19MiB,t=2,p=1)+ChaCha20Poly1305 | `identity/src/keystore.rs:14-18,58-80` |
| 节点证书 7 天、剩 36h 续期 | `identity/src/ownership.rs:10-11` |
| trust policy 四档 | `ownership.rs:14-22` |
| attestation footer MLATTEST + artifact_digest | `release-footer/src/lib.rs:15-18,221-236` |
| attestation 信任锚只在 policy 白名单 | `membership/src/requirements.rs:562-580` |

## 7. 插件/平台证据

| 事实 | 证据 |
|---|---|
| 插件 = 宿主拉起的本地进程，stdout=null、kill_on_drop | `HR/plugin/runtime.rs:272-287` |
| 插件协议 v3 | `mesh-llm-plugin/src/lib.rs:105` |
| Manifest 字段（operations/virtual_models/http_bindings/…） | `mesh-llm-plugin/proto/plugin.proto:216-246` |
| 健康 15s、连续 2 次失败下线 | `HR/plugin/health.rs:12-14` |
| request_transform：路由前、顺序、8 MiB、fail-closed | `mesh/docs/plugins/request-transform.md:13-85` |
| 虚拟模型注册与冲突策略 | `HR/plugin/mod.rs:178-206,1072-1145` |
| MoA 社团 10B 分层、上限 6/4、2N+1 calls | `mesh/docs/design/MOA_GATEWAY.md:95-160` |
| MoA 默认关 | `HR/plugin/config.rs:389-397` |
| 支付占位 crate（1 行） | `mesh-llm-payments/src/lib.rs:1`、`mesh-llm-wallet/src/lib.rs:1` |
| 日志 SQLite、retention 36h | `mesh/docs/LOGGING.md:5-60`、`HR/logging/limits.rs:84` |
| 指标 OTLP metrics-only + 伪名化 | `mesh/docs/plugins/telemetry.md:1-170` |
| SDK UniFFI 0.32.0 / napi-rs 3 | `mesh-llm-ffi/README.md:1-8`、`mesh-llm-nodejs/Cargo.toml:20-21` |

## 8. 文档 vs 代码的已知差异（写文章必须避开）

1. `DESIGN.md` "Per-model election groups" / "Worker → Host when elected"：当前无 per-model leader 选举，`inference/election.rs` 只剩 `pub use mesh_llm_routing::{InferenceTarget, ModelTargets}`。
2. `DESIGN.md` "Latency-Aware Tensor Split"（`rtt < 80ms` 过滤、按 RTT 排序、贪心累加到 `≥ model_size × 1.1`）：当前代码无 RTT 过滤；聚合校验无 1.1 系数；1.1 仅用于单机自足判定。且它实际是层切分而非张量并行。
3. `DESIGN.md` "Passive Mode：client 不 gossip、只拿路由表、可扩数百"：代码里 client 照常 heartbeat/gossip；`STREAM_ROUTE_REQUEST` 无发送方。
4. `ROUTER_V2.md` / `MODEL_ROUTER.md`：未实现的提案（三档分类器、embedding 相似度等）；现网 `classify` 只有 `needs_tools` 与 `has_media_inputs` 两个布尔。
5. `mesh/docs/BENCHMARKS.md`：自述 historical，旧引擎数字。
6. `AGENTS.md` 说 `mesh-llm/0` 与 `/1` 共存：decode 只剩 protobuf，v0 仅 legacy TunnelMap。
7. 注释与实现不一致：`local_split` 注释说"smallest eligible node"，实现主键是 VRAM 最大。

## 9. 待追更的观察点

- Skippy 仓独立后，`skippy-coordinator` 的规划算法是否会开源进仓（当前不可审）。
- coordinator 抢占（更大 VRAM 节点加入）是否修复。
- MoA 的 split-vs-MoA 对照实验是否跑出结论。
- 支付审计/模型校验（PR #2981）落地情况；split 收益分成。
- 是否有 per-model leader 回归，或彻底删除该文档描述。
