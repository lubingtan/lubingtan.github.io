# RESEARCH: exo（exo-explore/exo）

调研日期：2026-11-30
本地 clone：`.repos/exo`，`main@a60b956`（2026-11-06，"Serve requests without the master"），`git describe` = `v1.0.71-217-g a60b956`
上游：<https://github.com/exo-explore/exo>（2024-06-24 创建；48,655 stars / 3,636 forks / 474 open issues+PRs；Apache-2.0；Python 3.13）
源码版本 `0.3.70`（`pyproject.toml:3`） vs App 版本 `1.0.71`（GitHub Releases）

> 用途：`src/docs/Machine_Learning/Inference/exo.md` 的来源笔记，保存一手证据与"文档 vs 代码"差异。

## 1. 元数据（GitHub API）

| 字段 | 值 |
|---|---|
| created_at | 2024-06-24 |
| pushed_at | 2026-11-06T22:00:57Z |
| stars / forks | 48,655 / 3,636 |
| open issues（含 PR） | 474（209 issues + 265 PRs） |
| contributors / commits | 33 / 401 |
| latest release | v1.0.71（2026-04-23），仅 1 个 DMG 资产 |
| 主语言 | Python（Rust 6.2k 行、Swift App 72 文件） |

提交节奏（最近 400 commit，按月）：2026-02 52、03 73、04 69、05 29、06 4、07 0、08 1、09 0、10 108、11 64。
→ 6–9 月几乎停摆，10 月起大重构（wire v7、membership、无 master 数据面）。

## 2. 结构与组件

- `src/exo/main.py:78-235`：Node 装配 Router / EventRouter / Membership / ServingReachability / DownloadCoordinator / Worker / API / Master / Election / DeploymentKeeper。
- 端口：API + dashboard `52415`；集群内部 `/_exo/*` 同端口、仅成员可调（`api/cluster_routes.py:52-70`）。
- 发现：自建 UDP 组播 `ff12::e0a1:de89`（`rust/networking/src/discovery.rs:24`），TCP 52414 / UDP 52413；不是 mDNS、不是 libp2p。
- Runner 子进程：`worker/runner/supervisor.py:317-345`；`exit_with_parent` 在 `runner/bootstrap.py:60-87`。

## 3. 事件溯源

| 事实 | 证据 |
|---|---|
| State frozen + model_copy | `shared/types/state.py:31-46`、`shared/apply.py:175-183` |
| 两层编号（origin_idx / 全局 idx） | `routing/event_router.py:138-158`、`master/main.py:638-669` |
| at-least-once（5s 未见回播即重发）+ NACK | `routing/event_router.py:92-99,206-214` |
| 回放窗口 10,000 / 批量 1,000 | `master/main.py:95-97` |
| 快照 = 整个 State | `shared/types/events.py:263-271` |
| 无 WAL（DiskEventLog 仅测试引用） | `utils/disk_event_log.py`；`main.py:253` |
| 请求不在事件里（v7 后） | `shared/types/events.py:45-212` |

## 4. 选主与成员

| 事实 | 证据 |
|---|---|
| rank = (seniority, commands_seen, node_id)，取 max | `shared/election.py:62-91` |
| 一轮 3s，静默 30s 触发 | `election.py:20,27,422-478` |
| 退避 15s→300s | `election.py:28-32,329-343` |
| member 状态 Alive/Suspect/Gone/Resuming + 原因 | `rust/networking/src/membership.rs:167-190` |
| LEASE 10s、PROBE 2s、GRACE 30s、WEDGE 30s、SPLIT_HOLD 5min | `membership.rs:64-161` |
| quorum Majority/Half/Minority | `membership.rs:806-811`、`master/main.py:102-128` |
| 命令超时 46s | `api/main.py:283-290` |

## 5. 无 Master 数据面（wire v7）

- `POST /_exo/serve`（NDJSON）到 output node；output node 向每个 rank `POST /_exo/deliver`；全部收齐才 `Accepted`；关流取消；30s 收不下 cancel 则 fail runner。
- 实测：4 路并发两设备实例，pipeline +18–20%，TP over RDMA +2–8%，TP over TCP −10%。
- 实例内设备暂停 > lease+probe 约 10–12s 结束（旧 15–16s）。
- 代价：请求不进日志（无审计/重放）、图像实例串行、所有设备必须同 `--api-port`。

## 6. 放置与并行

| 事实 | 证据 |
|---|---|
| 候选 = 简单环（rustworkx simple_cycles + 单节点环） | `shared/topology.py:214-224` |
| 过滤顺序：nodes → 内存 → 分片 → 最短环 → 后端 → RDMA → 叶子 | `master/placement.py:298-491` |
| 打分 = (Σ download_fraction, Σ ram_available) | `placement.py:467-478,113-149` |
| 单节点强制 Ring+Pipeline | `placement.py:480-487` |
| Tensor 约束 hidden/KV 头整除 + 每节点均分 | `placement.py:353-395` |
| JACCL 要求任意两点 RDMA | `placement_utils.py:296-325` |
| 内存只算权重，可用 = min(ram, gpu_working_set≈75%) | `placement.py:223-236` |
| 2700 行放置测试 | `master/tests/test_placement.py` |

## 7. 推理执行

| 事实 | 证据 |
|---|---|
| 连续批处理（并发上限 8） | `engines/mlx/generator/batch_generate.py`、`shared/constants.py:114` |
| Prefix cache 64 条 / RAM 10% / 70–85% 阈值 | `engines/mlx/cache.py:35-56,389-439` |
| Prefill chunk 4096；pipeline 重叠 1.98× | `generator/generate.py:165-280` |
| P/D 分离（实验） | `generator/remote_prefill.py`、`ENABLE_DISAGGREGATION` |
| 17 家族 / 158 推理卡 / 18 图像卡 | `worker/engines/mlx/models/`、`resources/` |

## 8. 文档 vs 代码差异（写文章必须避开）

1. README 宣称 placement "takes into account network latency/bandwidth"：代码只有接口类型优先级（`placement_utils.py:339-378`），打分无延迟项。
2. README 说默认 cluster name 是版本号：代码是常量 `"exo"`（`routing/wire.py:36-39`）。
3. `--bootstrap-peers` 已移除（`main.py:490-491`），README/TODO 仍提。
4. `docs/api.md` 缺 10+ 端点；previews 写成数组，实际 `{previews:[...]}`（`api/types/api.py:302-303`）。
5. `choose_master` docstring 仍说换 master 会停所有实例/请求，与 carry-over 实现矛盾。
6. `RULES.md` 的 commit 前缀规范与实际句子式提交不符。
7. `trust_remote_code` 三处口径不一致（card 默认 True、HF 抓取 False、tokenizer True；文档说默认 false）。
8. `MAX_KV_SIZE/KEEP_KV_SIZE` 是死常量（`engines/mlx/constants.py:8-9`）。

## 9. 待追更

- GitHub Releases 是否会恢复（当前停在 4 月，App 走 assets.exolabs.net）。
- 无 master 数据面在真实多机上的稳定性与 503 语义。
- Linux CUDA 是否落地（PLATFORMS.md 仍 Planned）。
- 少数派自选 master 的 fencing 是否补齐。
- 快照广播 O(N²) 是否改为按需单播。
