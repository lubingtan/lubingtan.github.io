# vLLM Production Stack：把 vLLM 从单机引擎变成 K8s 集群服务

> **页面基线（2026-12-02 调研）**：上游 `vllm-project/production-stack`，本地 clone `.repos/production-stack`，`main@405a2fa`（2026-11-06）；最新 Helm chart **0.1.14**（2026-11-07 发布）。Router 的 LMCache extra 钉在 `vllm==0.32.0`、`lmcache==0.5.6`。项目按月发版，本文的数字、文件名和结论都以此基线为准。

## TL;DR：十条结论

1. **它是"参考实现"，不是推理引擎，也不是完整平台。** 官方定义是 *vLLM's reference system for K8S-native cluster-wide deployment*：在 vLLM 引擎之上补路由、KV cache 复用、可观测性、扩缩容和部署编排。技术上它是 a thin stack，不是 KServe/Dynamo 那种控制面。
2. **核心价值是"不改业务代码，从 1 个 vLLM 副本扩到多模型/多副本集群"**，并用 prefix/KV 感知路由把缓存命中率变成调度目标。vLLM 负责单机吞吐，Production Stack 负责"请求去哪个副本"。
3. **三条部署路径并存**：Helm（主线，绝大多数教程走它）、Operator/CRD（4 个 `v1alpha1` CRD，文档称"生产推荐"，但代码成熟度落后）、Gateway Inference Extension（agentgateway + InferencePool + llm-d EPP，**替代** vllm-router 的另一条路）。
4. **Router 是 FastAPI/uvicorn 单进程，所有路由状态在进程内**：hash ring、prefix trie、KV instance 映射、请求统计都不跨副本共享。默认 `replicaCount: 1`；在缺少共享状态的前提下，这基本是唯一安全值。扩到多副本会拆散 prefix/KV 亲和（roundrobin 计数也各自独立）。
5. **路由有 8 种**：`roundrobin`、`session`、`prefixaware`、`kvaware`、`loadaware`、`priority`、`disaggregated_prefill`、`disaggregated_prefill_orchestrated`。KV-aware 依赖 LMCache controller；prefix-aware 是 128 字符分块的近似 trie；两者都不感知缓存淘汰。
6. **它把"代理"做得很薄**：aiohttp 字节级透传 SSE，不解析流；默认失败重试次数是 **0**（`--max-instance-failover-reroute-attempts=0`）；只在拿到响应头之前能换后端，流开始后断流不会恢复。
7. **可观测性是"够用的基线"**：抓 vLLM 的 `/metrics`、自己暴露 `/metrics`、可选 `kube-prometheus-stack` 子 chart + Grafana dashboard + OTel。不是完整 SRE 平台：没有内置告警策略、SLO、审计。
8. **Operator 是并行的实验线，不是已确立的唯一未来**：`spec.enableRouter` 从未被读取、`status.activeRuntimes` 从未写入、LoRA `algorithm` 未生效、s3/http adapter 源未实现；文档口径与代码缺口要分开看。
9. **真正的生产短板不在功能列表里**：没有多租户/配额/限流、没有请求迁移、没有跨副本协调、没有官方可复现 benchmark、默认镜像 tag 是 `latest`。这些需要平台团队自己补。
10. **选型一句话**：要"最贴近 upstream vLLM 的轻量 K8s serving stack"选它；要集群级路由、KV locality、PD 编排和平台治理，看 llm-d / KServe（+llm-d）/ Dynamo；要开箱即用的多模型 serving，KServe/ModelMesh 更成熟。

## 1. 项目画像

| 项 | 事实（2026-12-02） |
|---|---|
| 组织/仓库 | `vllm-project/production-stack`，2025-01-21 创建 |
| 热度 | 2,748 stars、576 forks、325 open issues/PRs |
| 许可/语言 | Apache-2.0；Python（router）+ Go（operator）+ Helm/YAML |
| 最新版本 | chart `0.1.14`（2026-11-07）；release 节奏约 1–2 个月 |
| 核心贡献者 | `ApostaC`(110)、`YuhanLiu11`(67)、`Shaoting-Feng`(54)、`ruizhang0101`(51)、`Hanchenli`(32)、`gaocegege`(16) 等 |
| 文档 | <https://docs.vllm.ai/projects/production-stack>（Sphinx） |
| 依赖基线 | LMCache extra 钉 `vllm==0.32.0`、`lmcache==0.5.6`；Python ≥3.12 |
| 运营节奏 | 双周社区会议；2026 roadmap 在 issue #855 |

**出身决定气质**：核心维护者来自 LMCache 团队（UChicago 体系），所以这条栈的差异化能力几乎都围绕 **KV cache**——offload、共享、prefix/KV-aware 路由、PD 分离。它不是 vLLM 官方"产品部门"做的商业发行版，而是研究团队维护的 upstream 参考实现；这解释了它"功能很多、文档很全、但边界和不一致也不少"的特点。

### 三个容易混淆的概念

| 概念 | 是什么 | 与本文的关系 |
|---|---|---|
| **vLLM** | 单机推理引擎：PagedAttention、continuous batching、OpenAI API | Production Stack 的下层依赖，不是替代 |
| **vLLM Production Stack** | 在 vLLM 之上组织集群 serving 的参考栈 | 本文主角 |
| **llm-d / KServe / Dynamo** | 更上层的 serving stack / 平台 / 性能系统 | 竞争或组合关系，见 §11 |

一个常见误解是"装了 Production Stack 就有一个生产平台"。准确说法是：**它给你一套可运行的参考拓扑和一组可复用的组件，治理、SLA、多租户、成本这些平台能力仍然缺位**。

## 2. 定位：薄参考栈

### 2.1 它补了什么

vLLM 单机引擎已经解决了"一张/几张 GPU 上如何高吞吐推理"。一旦副本数 > 1，就会出现新问题：

- 请求应该发到哪个副本？——**路由**
- 相同前缀/多轮对话能否复用 KV？——**prefix/KV-aware routing + LMCache**
- 副本挂了/扩缩容了，路由表怎么更新？——**K8s service discovery**
- 每个副本的 TTFT、queue、KV 使用率怎么看？——**Prometheus/Grafana**
- 流量涨了怎么扩？——**HPA/KEDA**
- 多模型、LoRA、PD 分离、Ray 多节点怎么编排？——**Helm chart / CRD**

Production Stack 把这些做成"能跑起来的默认组合"，而不是发明新引擎。

### 2.2 它不做什么

- **不做推理优化**：continuous batching、CUDA graph、量化、attention kernel 都归 vLLM。
- **不做模型生命周期平台**：没有模型版本、灰度、回滚、数据血缘（KServe 的领域）。
- **不做多租户治理**：没有 tenant、quota、rate limit、计费、审计。
- **不做跨集群调度**：单 K8s 集群内的 serving stack；多集群/多地域不在范围。
- **不保证请求不丢**：没有请求迁移、没有持久化队列、没有 exactly-once。

> **判断**：把它当成"vLLM 的集群化参考实现 + 一组可抄的运维模式"最准确；当成"生产平台"会失望。

### 2.3 三条部署路径

| 路径 | 入口 | 适用 | 成熟度 |
|---|---|---|---|
| **Helm** | `helm install vllm vllm/vllm-stack -f values.yaml` | 默认；单集群、多模型、快速验证 | 主线，教程/CI 最完整 |
| **Operator/CRD** | `kubectl create -f operator/config/default.yaml` | 想要 K8s 原生声明式管理 | `v1alpha1`，功能缺口多 |
| **Gateway Inference Extension** | agentgateway + InferencePool + llm-d EPP | 已有 Gateway API/llm-d 体系 | 示例级，版本全 pin 死 |

三条路径不是叠加关系：GIE 路径**不部署 vllm-router**，它用 llm-d 的 EPP 做 endpoint picker；Helm 与 Operator 则是"同一套组件的两种编排方式"，但 values/CRD 字段并不完全对齐。

## 3. 架构总览

```mermaid
flowchart TB
  C["OpenAI 客户端<br/>/v1/chat/completions"] --> R["vllm-router<br/>FastAPI 单进程 :8000"]
  R -->|"model=llama-8b"| E1["vLLM engine A"]
  R -->|"model=llama-8b"| E2["vLLM engine B"]
  R -->|"model=qwen-32b"| E3["vLLM engine C"]
  E1 <--> L["LMCache / cache server"]
  E2 <--> L
  R -.->|"kvaware: Lookup / QueryInst"| LC["LMCache controller<br/>ZMQ"]
  LC --- E1
  LC --- E2
  P["Prometheus"] -->|"scrape /metrics"| R
  P --> E1
  P --> E3
  G["Grafana"] --> P
```

### 3.1 Helm chart 装了什么

`vllm-stack` chart 的 values 顶层就是组件清单：

| values 段 | 渲染出的对象 |
|---|---|
| `servingEngineSpec` | 每个 `modelSpec` 一个 Deployment + Service + PVC；可注入 LoRA sidecar、RayCluster |
| `routerSpec` | router Deployment + Service（+ 可选 HPA、Ingress、HTTPRoute、PDB、ServiceMonitor） |
| `cacheserverSpec` | LMCache cache server Deployment + Service |
| `loraAdapters` / `loraController` | LoRA adapter CR + controller Deployment（默认关闭） |
| `sharedPvcStorage` | 多模型共享 PVC/PV |
| `kube-prometheus-stack` / `prometheus-adapter` / `k8s-aibom` | 可选子 chart |
| `grafanaDashboards` | vLLM、router、LMCache 三套 dashboard ConfigMap |
| `extraObjects` | 任意额外 K8s 对象逃生口 |

chart 还带 RBAC、Secret（`vllmApiKey`/`hf_token`）、PDB、KEDA `ScaledObject`、RayCluster、Ingress/HTTPRoute 等模板。**它不是一个简单 Deployment chart，而是一个"小平台"的编排包**——这也是 values 有 1,100+ 行的原因。

### 3.2 默认值里的坑

- 默认引擎镜像 `lmcache/vllm-openai:latest`、router 镜像 `lmcache/lmstack-router:latest`，且 `imagePullPolicy: Always`：**不可复现**，生产必须 pin tag/digest。
- `modelSpec` 示例里 `requestGPUType: "nvidia.com/mig-4g.71gb"`：在没有 MIG 的集群上会 Pending；普通整卡要显式改成 `nvidia.com/gpu`。
- `runtimeClassName` 默认 `nvidia`：集群没装 NVIDIA runtime class 时会创建失败。
- `routerSpec.routingLogic` 的 `values.schema.json` enum 只有 6 种，**不含 `loadaware` 和 `priority`**；而教程 17/26 用 `--set routerSpec.routingLogic=loadaware` 切换。`helm lint` 会直接报错；教程 17/26 的 `--set` 与 schema 不一致（本机 Helm v4 的 template/install --dry-run 未触发校验，见 §9）。
- chart version 与 app 版本没有强绑定；`0.1.14` 是 chart 版本，不等于 vLLM 版本。

## 4. 一次请求的完整链路

以 `/v1/chat/completions` 为例，router 内部（`src/vllm_router/`）大致是：

1. **入口**：`main_router.py` 注册路由；`check_semantic_cache()` 先看语义缓存（实验特性，默认关），命中直接返回。
2. **解析**：取 `X-Request-Id` 或生成 uuid；body 非合法 JSON → 400；缺 `model` → 400。
3. **模型解析**：`--static-aliases` 做别名替换并重写 body；若命中外部 provider（OpenAI/Anthropic 等），直接走 provider adapter，不经过本地引擎。
4. **端点筛选**：从 service discovery 拿全部端点，过滤 `requested_model in endpoint.model_names and not endpoint.sleep`；`?id=<engine-id>` 可强制指定引擎。
5. **路由**：按 8 种 `routing-logic` 选 URL（见 §5）。
6. **代理**：aiohttp 请求后端，`ClientTimeout(total=None)`；`iter_any()` **字节级透传**，不解析 SSE；剔除 hop-by-hop、`content-length`、`content-encoding` 等头；以 `StreamingResponse` 返回。
7. **统计**：首 token 时更新 TTFT；非流式响应会缓冲完整 body 解析 `usage`；语义缓存写入；`post_request` callback 以 BackgroundTask 执行。
8. **失败**：默认 `max_attempts = 0 + 1`，只试一次；只有"还没拿到响应头"的异常才会把该 URL 加入 `error_urls` 并对剩余端点重路由；流开始后断流不会切换；无退避。
9. **取消**：没有显式 `is_disconnected()` 检查；客户端断开时 Starlette 关闭生成器，`finally` 里释放 in-flight 计数。
10. **鉴权**：router **没有鉴权中间件**；它把客户端请求头（含 `Authorization`）原样转发给引擎，由 vLLM 的 `--api-key` 校验。`VLLM_API_KEY` 环境变量只用于 router 自己探活、`/sleep`、`/wake_up`。

### 4.1 端点与健康

router 自己暴露：

| 端点 | 用途 |
|---|---|
| `/v1/models` | 聚合所有后端的模型列表（含别名） |
| `/engines` | 引擎 id、serving models、创建时间 |
| `/health` | discovery/scraper 任一 down → 503；动态配置时附带当前配置 |
| `/metrics` | 自己的 Prometheus 指标（含 `vllm:*` 兼容名） |
| `/version` | router 版本 |
| `/sleep` `/wake_up` `/is_sleeping` | 代理到指定引擎的 vLLM sleep API |

转发端点远不止 chat/completions：embeddings、pooling、tokenize/detokenize、rerank、score、audio/transcriptions、images、responses、messages、files/batches（实验）都在 `main_router.py` 里。

### 4.2 服务发现

| 模式 | 端点 URL | 机制 | 备注 |
|---|---|---|---|
| `static` | `http://host:port` | 逗号列表；可开启真实请求健康检查 | 适合外部/裸机引擎 |
| `k8s` + `pod-ip` | `http://pod_ip:port` | watch pods（label selector），检查所有容器 ready、非 terminating | **KV-aware/PD 首选**，能映射 instance→IP |
| `k8s` + `service-name` | `http://svc:port` | watch services + Endpoints 就绪子集 | 无法做 KV/PD 精细路由 |
| `external-only` | 无本地端点 | 仅外部 provider | 纯网关模式 |

sleep 的处理很细：只有容器命令含 `--enable-sleep-mode` 时才查 `/is_sleeping`；`/sleep` 成功后给 pod/service 打 `sleeping=true` 标签；路由时过滤掉 sleeping 端点。这是"按需缩容到 0 但保留进程"的基础。

## 5. 路由算法矩阵

| 算法 | 决策信号 | 状态 | 关键参数 | 回退行为 |
|---|---|---|---|---|
| `roundrobin` | 计数器 | 进程内 | 无 | 空端点抛错 |
| `session` | 一致性哈希环 | 进程内 | `--session-key`（必填） | 无 session → 最低 QPS |
| `prefixaware` | HashTrie 最长前缀 | 进程内 | `--prefix-min-match-length` | 低于阈值 → 最少 in-flight + 随机 |
| `kvaware` | LMCache controller 的 matched_tokens | controller | `--kv-aware-threshold`(2000)、controller 端口 | 未命中/不达阈值 → session 或最低 QPS |
| `loadaware` | cache 收益 − β×相对负载 | controller + 实时请求统计 | `--loadaware-beta` / `LOADAWARE_BETA`(1.0) | lookup 异常回退 |
| `priority` | 请求头/body 的优先级 | 进程内 | `--priority-*` 四个参数 | 高优先 → 最少 in-flight；其余 roundrobin |
| `disaggregated_prefill` | model label 分 P/D，`max_tokens==1` 猜阶段 | 进程内 | `--prefill/decode-model-labels` | 直接取第一个 |
| `disaggregated_prefill_orchestrated` | label 分 P/D，router 串 P→D | 进程内 | 同上 | 缺角色 → 503 |

### 5.1 roundrobin / session

最简单也最稳的两种。roundrobin 以"排序后的端点元组"为 key 维护计数器；session 用 `uhashring`，session id 从 header 或 body 的 `--session-key` 取。没有 session id 时退化为最低 QPS（优先没有统计的 URL）。

> 注意：`session` 的哈希环是确定性的，多 router 副本在端点集合一致时**可能**得到相同映射；但 prefix trie/KV 映射/请求计数是进程内的，多副本一定分叉。

### 5.2 prefixaware：近似前缀树

- `HashTrie`：xxhash64 按 **128 字符**分块，不是 token 级；块边界与 tokenizer 不对齐。
- 只记录"这个前缀曾路由到哪些端点"，不感知 eviction；代码注释明确"假设没有 prefix cache 淘汰"。
- 匹配长度低于 `--prefix-min-match-length`（默认 0，即关闭）时，回退到最少 in-flight + 随机，但仍把 prompt 插入 trie，让后续轮次能命中。
- 适合多轮对话/system prompt 高度重复的 workload；对"缓存已满被淘汰"或"前缀相似但 token 不同"会误判。

### 5.3 kvaware：问 LMCache"谁有这段 KV"

这是整条栈最有辨识度的算法：

1. router 在进程内起 `LMCacheControllerManager`，绑定 ZMQ 的 pull/reply/heartbeat 三类 socket，独立线程 + event loop 跑 `start_all()`。
2. 请求到来时，本地 `AutoTokenizer.from_pretrained(model).encode(prompt)`；失败则同步 POST 后端 `/tokenize`（阻塞，10s 超时）。
3. 发 `LookupMsg(tokens)` → controller 返回 `layout_info = {instance_id: (backend_type, matched_tokens)}`。
4. 对未映射的端点发 `QueryInstMsg(ip)`，建立 `instance_id → url` 桥。
5. 取 `matched_tokens` 最大的 holder；若 `matched_tokens < max(len(tokens) - threshold, 0)` 则回退到 session/QPS。

**硬前提与坑**：

- 需要 `lmcache` 包；缺包时启动不报错，首个请求才 `NameError`（import 被 `except ImportError: pass` 吞掉）。
- 依赖 LMCache controller 和 workers 正常注册；controller 挂了会持续回退。
- **chat completions 未处理**：Kvaware 分支只读 `request_json["prompt"]`，`messages` 请求得到空串 → 必然 miss 并回退（代码里有 TODO）。`loadaware` 的 `tokenize_prompt` 已支持 messages，这是两套实现的一个真实差异。
- 阈值 2000 的语义是"未命中部分 < 2000 token 就接受"，不是"至少命中 2000"。

### 5.4 loadaware：cache 收益 vs 实时负载

公式（文档与代码一致）：

```text
score(i) = matched_tokens(i) / prompt_tokens - beta * relative_load(i)
relative_load(i) = (load(i) - mean_load) / max(1, mean_load)
load(i) = in_prefill_requests(i) + in_decoding_requests(i)
```

设计上两个归一化很关键：cache 收益按 prompt 比例归一（0–1），负载按全 fleet 均值归一（0 = 平均，+1 = 两倍均值）。`beta=0` 退化为 cache-only，`beta` 很大接近 least-loaded，默认 1.0。它解决的是"热门前缀把一台打满、其他闲着"的问题；代价是要额外维护实时 in-flight 计数（router 本地，非抓取，无 30s 窗口）。

### 5.5 priority：把 SLO 带进路由

- `priority` 是整数，**越小越高**（沿用 vLLM 约定）。
- 取值顺序：`--priority-header`(默认 `x-request-priority`) → `--priority-field`(默认 body `priority`) → `--priority-default`(0)。
- `priority < --priority-threshold` 的请求走**最少 in-flight 引擎**；其余 roundrobin 覆盖所有引擎（包括最闲的，不预留）。
- router 把 priority 注入 body；只有引擎启动时加了 `--scheduling-policy priority`，vLLM 才会在引擎内抢占，否则该字段是安全 no-op。

这不是完整的租户配额/公平调度，只是"两个优先级档 + 引擎内抢占"的轻量方案。

### 5.6 两种 PD 分离

| | LMCache 版 | Router-orchestrated 版 |
|---|---|---|
| KV 传输 | LMCache + NIXL | 任意 vLLM `kv_connector`（NIXL/NCCL） |
| router 角色 | 透明转发；客户端发两次请求 | router 串 P→D，转发 `kv_transfer_params` |
| 阶段判断 | `max_tokens == 1` 认为是 prefill | 显式 prefill/decode 调用 |
| 额外开销 | 客户端两次调用 | 多一次 router→prefill HTTP RTT |
| 适用 | 已用 LMCache 的 GPU 集群 | 想复用任意 kv_connector 的后端 |

两条路都要求 prefill/decode 分别打 label（`--prefill-model-labels` / `--decode-model-labels`），且 PD 的收益强依赖 prompt 长度、并发形状、KV 传输带宽（NVLink/RDMA）。短上下文、低并发、同构硬件上 PD 往往是负收益。

## 6. 部署路径 A：Helm（主线）

### 6.1 最小部署

```bash
helm repo add vllm https://vllm-project.github.io/production-stack
helm install vllm vllm/vllm-stack -f tutorials/assets/values-01-minimal-example.yaml
kubectl port-forward svc/vllm-router-service 30080:80
curl http://localhost:30080/v1/models
```

本地 chart 开发则：

```bash
git clone https://github.com/vllm-project/production-stack
cd production-stack
helm dependency build helm
helm install vllm helm -f tutorials/assets/values-01-minimal-example.yaml
```

### 6.2 values 的组织方式

一个 modelSpec 就是一个模型的 Deployment 组：

```yaml
servingEngineSpec:
  modelSpec:
    - name: llama3
      repository: lmcache/vllm-openai
      tag: <pin-a-tag>
      modelURL: meta-llama/Llama-3.1-8B-Instruct
      replicaCount: 2
      requestCPU: 10
      requestMemory: 32Gi
      requestGPU: 1
      requestGPUType: nvidia.com/gpu
      pvcStorage: 50Gi
      vllmConfig:
        tensorParallelSize: 1
        gpuMemoryUtilization: 0.9
        maxModelLen: 16384
        enablePrefixCaching: true
        extraArgs: ["--trust-remote-code"]
      lmcacheConfig:
        enabled: true
        cpuOffloadingBufferSize: "30"
        instanceId: "llama3-0"
```

router 侧：

```yaml
routerSpec:
  enableRouter: true
  replicaCount: 1          # 不要轻易 >1，见 §5
  serviceDiscovery: k8s
  k8sServiceDiscoveryType: pod-ip
  routingLogic: kvaware
  engineScrapeInterval: 15
  requestStatsWindow: 60
  lmcacheControllerPort: 9000
  serviceMonitor:
    enabled: true
  resources:
    requests: {cpu: 1, memory: 2Gi}
    limits: {memory: 4Gi}
```

### 6.3 多模型与 LoRA

- 多模型：`modelSpec[]` 每项独立 Deployment/Service/PVC；router 按请求 `model` 字段路由。每个引擎仍是一个基础模型（可挂多个 LoRA adapter），不要指望一个 vLLM 进程同时服务多个全量模型。
- LoRA：`enableLoRA: true` + `maxLoras`；chart 可注入 sidecar（负责从 HuggingFace 下载 adapter 到 PVC）和 `lora-controller`（监听 `LoraAdapter` CR，调用 vLLM `/v1/load_lora_adapter`）。`loraAdapters[]` 是声明式入口；默认 `loraController.enableLoraController=false`，要显式打开。
- 注意 `maxLoras`（vLLM 单 batch 上限）与 `adapterSource.maxAdapters`（单次批量加载上限）不是一回事。

### 6.4 Ray 多节点 / 张量并行

- 单 Pod 多卡：`vllmConfig.tensorParallelSize: N` + `requestGPU: N` + `shmSize`（chart 会挂 `/dev/shm`）。
- 多节点：`raySpec.enabled: true` 渲染 KubeRay `RayCluster`，head/worker 资源分别配置；适合单机放不下的大模型 pipeline parallel。
- 教程 15 有 pipeline parallel 示例；但 Ray 路径的运维复杂度明显高于单 Pod。

### 6.5 自动扩缩容

两条线：

- **router HPA**：`routerSpec.autoscaling.enabled`，按 CPU 扩；但 router 多副本会拆散亲和（§5），一般不建议扩。
- **engine KEDA**：`modelSpec[].keda.enabled` + Prometheus trigger（`vllm:num_requests_waiting` 等），chart 渲染 `ScaledObject`；支持 `minReplicaCount: 0`（scale-to-zero）+ `idleReplicaCount`。CRD 路径的 `VLLMRuntime.autoscalingConfig` 也生成 KEDA ScaledObject，支持 scaleUp/scaleDown policy 和 `scaleToZeroDelaySeconds`。

KEDA 的坑：GPU 节点扩容慢（分钟级），scale-to-zero 后冷启动要重新加载模型；把 `cooldownPeriod` 设得太短会导致抖动。生产上通常配合 warm pool 或 minReplicas≥1。

### 6.6 可观测性

- `servingEngineSpec.serviceMonitor.enabled: true` + `routerSpec.serviceMonitor.enabled: true` 让 Prometheus 抓指标。
- `kube-prometheus-stack.enabled: true` 一键装 Prometheus/Grafana；已有 Prometheus 时只开 ServiceMonitor。
- dashboard：vLLM 总览、单模型、LMCache 三套；指标包括可用实例数、请求延迟、TTFT、running/pending 请求、GPU KV 使用率、KV 命中率。
- OTel：`routerSpec.otel.endpoint` 打开 OTLP gRPC tracing，span 覆盖 router 入口和后端调用，W3C 上下文向下游注入。
- 缺口：没有内置告警规则/SLO/审计；`healthy_pods_total` 恒为 1（字段从未置 False），不能当真实健康度用。

### 6.7 升级与回滚

- `helm upgrade vllm vllm/vllm-stack -f values.yaml`；chart 版本与镜像 tag 要一起 pin。
- 升级前确认 vLLM 参数兼容（router 依赖 `vllm==0.32.0` 的 metrics 名和 API；vLLM 改名/改语义会破坏 dashboard 和统计）。
- 回滚用 `helm rollback`；但 PVC/模型缓存不会自动回滚，模型格式/权重变更要单独验证。

## 7. 部署路径 B：Operator/CRD

### 7.1 四个 CRD

组 `production-stack.vllm.ai`，版本仅 `v1alpha1`，全部 namespaced：

| CRD | 作用 | 创建的对象 | 状态 |
|---|---|---|---|
| `VLLMRuntime` | 一个 vLLM 模型运行时 | Service、PVC、ConfigMap、Deployment、KEDA ScaledObject | 有 scale subresource |
| `VLLMRouter` | 一个 router 实例 | SA、Role、RoleBinding、Service、Deployment | `status.activeRuntimes` 未写 |
| `CacheServer` | LMCache server | Deployment、Service | 简单 |
| `LoraAdapter` | 一个 LoRA adapter 的加载/卸载 | 不建 K8s 对象，直接调 vLLM API | 有 finalizer |

`VLLMRuntime` 的 spec 基本是 Helm `modelSpec` 的镜像：`model`（modelURL、HF token、LoRA/tool、maxModelLen、dtype）、`vllmConfig`（TP、GPU 利用率、maxLoras、extraArgs、v1、env）、`lmCacheConfig`、`storageConfig`、`deploymentConfig`（副本、资源、镜像、sidecar、shmSize）、`autoscalingConfig`。

### 7.2 协调方式与边界

- controller-runtime 标准 `For(CR) + Owns(...)`；Get→Create→Requeue，或 `xxxNeedsUpdate`→Update。
- **没有 webhook**：只构造了 `webhook.NewServer`，没有任何 `SetupWebhookWithManager`；defaulting/validation 靠 CRD schema，不靠 admission。
- **VLLMRouter 不读 VLLMRuntime**：它只用 `k8sLabelSelector` + Pod label 做服务发现，两侧通过 label 耦合，无 ownerReference/状态联动。sample 里 router 的 selector 是 `app=vllmruntime-sample`，需要和 Runtime 创建的 Pod label 对上。
- `enableRouter` 字段从未被读取；controller 总是创建 router。`status.activeRuntimes` 从未写入。LoRA 的 `algorithm` 字段（default/ordered/equalized）实际未生效；s3/http adapter 源返回 "not implemented yet"。
- `VLLMRouter.routingLogic` 的 CRD enum 只有 `roundrobin;session;prefixaware;kvaware`，不支持 loadaware/priority/disagg。

### 7.3 为什么文档说"生产推荐"

`docs/source/deployment/crd.rst` 明确写 *"This deployment method is recommended for production environments"*。理由成立的部分：CRD 更符合 GitOps、生命周期由 controller 管、scale subresource 可接 HPA、资源关系显式。

但代码现状不支持"唯一生产控制面"的说法：

- 只有 `v1alpha1`，无 webhook，无 conversion；
- 关键字段未实现/未生效（上面列的）；
- 官方 README、quickstart、绝大多数教程仍以 Helm 为主；
- operator 镜像 `lmcache/production-stack-operator:latest` 浮动 tag。

> **判断**：把 Operator 当成"可用的声明式封装（alpha）"，适合已经深度使用 CRD/GitOps 且能接受字段缺口的团队；不要把"文档推荐"当成"功能完备"。

## 8. 部署路径 C：Gateway Inference Extension

这条路径的请求链是：

```text
Client -> agentgateway -> HTTPRoute -> InferencePool
                                      -> llm-d Router EPP -> vLLM Pod
```

- **Gateway API** 提供 Gateway/HTTPRoute；**Inference Extension** 定义 `InferencePool` 契约与 EPP（Endpoint Picker）扩展点；**agentgateway** 是数据面；**llm-d Router** chart 生成 InferencePool、EPP Deployment/Service、RBAC 和 HTTPRoute。
- 版本全部 pin 死：Gateway API `v1.6.0`、Inference Extension `v1.5.0`、agentgateway `v1.4.1`、llm-d Router `v0.9.0`。
- 它**不部署 vllm-router**，也不使用 vllm-router 的 KV/prefix 逻辑；EPP 自己的 picker 决定后端。两者是替代关系。
- 如果你只是想在 vllm-router 前面加 Gateway API Ingress，那是教程 22 的事，与这条路径不同。

适合：已经有 Gateway API/llm-d 体系、想要标准 `InferencePool` 契约、愿意跟随上游版本矩阵的团队。不适合：想一条 `helm install` 就完事的小集群。

## 9. 能力、前提与成熟度

| 能力 | 前提 | 成熟度 | 备注 |
|---|---|---|---|
| 多模型路由 | `modelSpec[]` + router | 稳定 | 最常用 |
| 副本级负载均衡 | 无需额外组件 | 稳定 | roundrobin/session |
| KV offload（CPU/disk） | LMCache | 可用 | 需调 buffer 大小 |
| 共享 KV cache | cache server + remote URL | 可用 | 跨节点依赖网络 |
| prefix-aware routing | 无 | 可用 | 近似，128 字符块 |
| KV-aware routing | LMCache controller + instanceId | 可用 | chat 未覆盖，见 §5.3 |
| load-aware routing | 同上 + beta | 新 | 文档最完整 |
| priority routing | 引擎 `--scheduling-policy priority` | 新 | 仅两档 |
| PD 分离（LMCache） | NIXL/NVLink、P/D 角色 | 可用 | 教程完整 |
| PD 分离（orchestrated） | 任意 kv_connector | 新 | 多一次 RTT |
| HPA/KEDA | Prometheus + KEDA | 可用 | GPU 扩容慢 |
| sleep/wake | vLLM v1 sleep mode | 可用 | 需 `--enable-sleep-mode` |
| LoRA 动态加载 | sidecar + controller/operator | 可用 | 两套实现，s3/http 未实现 |
| 可观测 | ServiceMonitor + kube-prometheus-stack | 可用 | 无告警/SLO |
| 认证 | vLLM `--api-key` | 基础 | router 自身无鉴权 |
| 多租户/配额/限流 | 无 | 缺失 | 需自建 |
| 请求迁移 | 无 | 缺失 | 流中断不恢复 |
| 官方 benchmark | 无 | 缺失 | 只有脚本 |

### 9.1 已确认的文档/代码不一致

这些不是"吹毛求疵"，而是落地时会踩的坑：

1. 根 README 与 `src/vllm_router/README.md` 仍写 prefix-aware "WIP"、`--routing-logic` 只有 roundrobin/session；实际 8 种。
2. `helm/values.yaml` 注释、`helm/README.md`、`values.schema.json` 都缺 `loadaware`/`priority`；教程 17/26 的 `--set routingLogic=loadaware` 与 schema 不一致；`helm lint` 会报 `value must be one of ...`（Helm v4 实测）。
3. `helm/README.md` 说 prefix 低于阈值回退 QPS；代码是最少 in-flight + 随机。
4. `crd.rst` 的 VLLMRuntime 示例字段 `hfTokenSecret.name`/`hfTokenName` 与实际 `hfTokenSecretName`/`hfTokenKeyName` 不符。
5. 教程 09 的 LoraAdapter 用 `deploymentConfig.algorithm`，实际字段是 `loraAdapterDeploymentConfig`。
6. `LoraAdapter.status.phase` 从不赋值，`kubectl get loraadapter` 的 Phase 列恒空。
7. `healthy_pods_total` 恒为 1；`avg_itl`、`avg_decoding_length` 恒为 -1；`num_swapped_requests` 恒 0。
8. `--request-rewriter` 只有 `noop`，但每条请求都会过一遍并打 "was rewritten" 日志。
9. 动态配置字段不含 lmcache 端口/KV 阈值/loadaware beta/prefix 阈值；运行中切到 kvaware 会用 `None` 端口新建控制器。
10. GIE 的 `configs/vllm/vllm-runtime.yaml` 字段层级与 v1alpha1 CRD 不匹配，实际 install 用 `gpu-deployment.yaml`。

## 10. 生产评估

### 10.1 成熟度记分卡

| 维度 | 评分 | 理由 |
|---|---|---|
| 功能覆盖 | ★★★★☆ | 路由/缓存/PD/LoRA/扩缩容/可观测都有 |
| 稳定性 | ★★★☆☆ | 核心 Helm 路径可用；边缘功能（semantic cache、batch、GIE）实验性 |
| 运维性 | ★★★☆☆ | 指标齐全，但无告警/SLO/审计；默认 tag 浮动 |
| 扩展性 | ★★★☆☆ | 单 router 进程；多副本亲和失效；无请求队列 |
| 安全性 | ★★☆☆☆ | router 无鉴权；无租户/限流；依赖集群网络策略 |
| 文档一致性 | ★★☆☆☆ | 教程多，但版本漂移和字段错误不少 |
| 社区/维护 | ★★★★☆ | vLLM 官方仓库、双周会议、月度 release；核心团队活跃 |

### 10.2 失败模式

| 场景 | 行为 | 影响 |
|---|---|---|
| 后端进程崩溃 | 默认不重试（attempts=0），客户端收到 5xx/连接错误 | 需要客户端重试或调大 attempts |
| 后端在流中途挂掉 | 不切换，流截断 | 长回答可能被截断 |
| router 重启 | 所有进程内状态丢失（trie、计数、instance 映射） | 冷启动后短期路由退化 |
| router 多副本 | 亲和/计数分叉 | prefix/KV 命中率下降 |
| LMCache controller 挂 | KV-aware 持续回退到 session/QPS | 退化为普通负载均衡 |
| LMCache 包缺失 | 启动不报错，首个请求 NameError | 生产启动检查必须覆盖 |
| 引擎 metrics 抖动 | 该 URL 的统计被删除 | 瞬间判为"无数据"，可能影响 QPS 回退 |
| 模型冷启动 | 路由已把请求发过去，引擎仍在加载 | 请求超时；需要 readiness/startup probe |
| KEDA 缩到 0 | 请求到达时无端点 | 503/404；需要 wake-up 或 minReplicas≥1 |

### 10.3 容量与性能

- **官方叙事**：2025-01 发布博客声称 prefix routing + KV sharing 带来 3–10x 更低延迟、2–5x 更高吞吐（对比 vLLM+KServe 和商业端点）；benchmark 是 multi-round QA。
- **仓库现状**：`docs/source/use_cases/benchmarking.rst` 只有 "coming soon"；`benchmarks/multi-round-qa/` 是可运行脚本，但没有随仓库维护的基线结果。
- **结论**：官方数字只能作为"厂商声明/上限估计"；实际收益取决于 prompt 共享度、KV cache 容量、路由命中率、网络。上线前必须用自己的 workload 做 A/B。

容量估算的粗略方法：

```text
所需副本数 ≈ peak_QPS × avg_output_tokens / (单副本吞吐_tokens_per_s × 目标利用率)
KV cache 需求 ≈ concurrent_requests × (prompt_len + output_len) × KV_bytes_per_token
```

后者决定 `--gpu-memory-utilization` 和 `maxModelLen` 是否够；前者决定副本数。PD 分离时 prefill 和 decode 要分别算。

### 10.4 安全边界

- **router 无鉴权**：`/v1/models`、`/health`、`/metrics`、`/engines` 匿名可访问；推理端点是否受保护取决于引擎是否配了 `--api-key`，且客户端必须带同一个 key。
- **API key 透传**：router 不校验、不改写客户端 `Authorization`；这既是灵活性也是风险（上游 key 泄露即全部暴露）。
- **无租户隔离**：所有模型共享一个 router/Service；多团队场景需要额外网关做认证、配额、审计。
- **镜像供应链**：默认 `latest` + `Always`；生产必须 pin digest、开 imagePullSecret、扫描漏洞。
- **网络策略**：chart 不默认创建 NetworkPolicy；router→engine、engine→LMCache 的流量需要自己限制。
- **Secret 管理**：`vllmApiKey`/`hf_token` 可引用已有 Secret；不要把 key 写进 values 提交到 git。

### 10.5 升级与版本矩阵

- **三套版本要一起看**：chart 版本（0.1.14）、router 的 vLLM 依赖（0.32.0）、引擎镜像 tag（`lmcache/vllm-openai:*`）。三者不匹配会出现 metrics 名变化、API 不兼容、LMCache 协议不一致。
- **vLLM 大版本升级**：先看 router 的 `pyproject.toml` 钉的版本；不要单独升级引擎镜像。
- **K8s 版本**：operator 用 K8s 0.33 客户端；CRD 的 `RequiredWhen` 等 marker 需要较新的 API server。
- **回滚**：`helm rollback` 只回滚 K8s 对象；模型权重/PVC 内容不会回滚。

### 10.6 成本

- GPU 是主要成本；router 本身很轻（默认 400m CPU / 1000Mi 内存）。
- 可优化项：sleep/wake、KEDA scale-to-zero、prefix/KV 复用减少重复 prefill、PD 分离让 prefill/decode 用不同规格 GPU。
- 隐藏成本：LMCache 的 CPU/disk buffer、cache server 的存储/网络、Prometheus 的保留数据、多副本 router 的冗余。

## 11. 横向对比

| 维度 | vLLM Production Stack | llm-d | KServe | NVIDIA Dynamo | 裸 vLLM Deployment |
|---|---|---|---|---|---|
| 层次 | serving stack（薄） | serving stack（分布式） | platform | platform/performance | engine |
| 路由 | Python router，8 种逻辑 | Gateway API + EPP，KV locality/PD | 依赖 llm-d/knative | Rust KV-aware router | K8s Service 随机/轮询 |
| KV cache | LMCache offload/共享 | KV locality + PD | 通过 llm-d | 自研 KV 管理 | 进程内 prefix cache |
| PD 分离 | 两种（LMCache/orchestrated） | 一等公民 | 通过 llm-d | 一等公民 | 无 |
| 多租户/治理 | 无 | 弱（K8s/Gateway） | 强 | 中 | 无 |
| 部署复杂度 | 低（Helm） | 中高 | 高 | 高 | 最低 |
| 适合 | 轻量、贴 upstream、单集群 | 大规模分布式推理 | 企业平台 | NVIDIA 生态/性能极限 | 小规模/验证 |

**与 llm-d 的关系**：两者都定位 serving stack，但 llm-d 更强调 cluster-wide routing、KV locality、PD orchestration 和 Gateway API/EPP 标准化；Production Stack 更薄、更贴 upstream vLLM、更容易改。二者不是互斥的：GIE 路径本身就是"Production Stack 借用 llm-d EPP"的混搭。

**与 KServe 的关系**：KServe 是平台层（模型生命周期、治理、多框架），Generative AI 路线明确建在 llm-d 之上；Production Stack 没有平台治理面。要"平台"选 KServe，要"轻栈"选 Production Stack。

**与 Dynamo 的关系**：Dynamo 是 NVIDIA 的性能系统（profiler/planner、Rust router、DGDR/DGD），更重、更绑定 NVIDIA 生态；Production Stack 是开源参考实现，硬件/后端更中立。

### 11.1 选型决策树

```text
需要多租户/配额/审计/模型生命周期？
├─ 是 → KServe（+llm-d）或自建平台
└─ 否 → 需要跨集群/大规模分布式推理/标准 InferencePool？
        ├─ 是 → llm-d
        └─ 否 → 需要极致性能/NVIDIA 全家桶？
                ├─ 是 → Dynamo
                └─ 否 → 想要最贴 upstream vLLM 的轻量栈？
                        ├─ 是 → vLLM Production Stack
                        └─ 否 → 裸 vLLM + 自建网关
```

## 12. 落地清单

如果你准备在生产用这条栈，按顺序确认：

1. **版本 pin**：chart、router、引擎镜像、LMCache 四者版本写入 git；禁止 `latest`。
2. **资源与调度**：`requestGPUType` 改成集群真实资源名；`runtimeClassName`、nodeSelector/tolerations、MIG/HAMi 按需。
3. **探针**：startupProbe 给足模型加载时间（默认 60×10s）；readiness 接 `/health`；不要用 liveness 杀正在加载的引擎。
4. **router 副本数 = 1**：除非你能接受亲和失效；要 HA 就在前面做主动-被动。按 session 粘滞只能保住 session 路由，保不住 prefix/KV 亲和。
5. **路由选型**：多轮/RAG 先试 `prefixaware`；有 LMCache 再上 `kvaware`/`loadaware`；chat 流量注意 kvaware 的 prompt 限制。
6. **KV cache 容量**：CPU offload buffer、disk buffer、cache server 存储/网络都要压测；不要把 offload 当无限缓存。
7. **失败语义**：明确客户端重试策略；必要时调大 `--max-instance-failover-reroute-attempts`，但要知道流中断仍不恢复。
8. **可观测**：ServiceMonitor + dashboard + 告警（queue 深度、TTFT p99、5xx、KV 命中率、GPU 利用率）；补 `healthy_pods_total` 的坑。
9. **安全**：引擎 `--api-key` + 前置网关认证；NetworkPolicy 限制 router→engine/LMCache；Secret 不进 git。
10. **扩缩容**：KEDA 指标选 `num_requests_waiting` 或自定义；GPU 扩容慢，保留 minReplicas 或 warm pool；scale-to-zero 要配合 wake-up。
11. **压测**：用 `benchmarks/multi-round-qa` 或自己的 workload，对比"单副本 vs 多副本 vs 路由算法"的 TTFT/吞吐/命中率。
12. **升级演练**：chart/vLLM/LMCache 三者升级顺序、回滚边界、PVC 兼容性都要预演。

## 13. 与本站实战页的关系

[《vLLM Production Stack 实战》](./vLLM%20Production%20Stack实战.md) 记录的是 **WSL2 + kind + RTX 5060** 的本地踩坑过程，重点在 GPU 检测（WSL2 的 GPU-PV 导致 `lspci` 看不到 NVIDIA 设备、NFD 的 pci source 失效）。该页的 GPU 检测排障没有闭环：NFD 检测失败后只给出 workaround，后续 `helm install`/请求步骤没有对应的成功输出；本文补的是**项目全貌、架构、路由算法、部署路径和生产边界**。

两页的定位差异：

| | 实战页 | 本文 |
|---|---|---|
| 视角 | 单机开发环境 | 项目/架构/生产 |
| 内容 | 安装、GPU 检测、curl 验证 | 组件、路由、CRD、GIE、对比、清单 |
| 时效 | 基于 2026-01 的 vLLM 0.13 | 基于 2026-11 的 chart 0.1.14 / vLLM 0.32 |

> 实战页里"NFD custom source"方案是针对 WSL2 的 workaround，不是官方推荐路径；真实裸机节点上 `lspci` 能看到 NVIDIA 设备，NFD 的 pci source 可直接用。该页部分 Helm 命令/路径按当时版本写成，升级后请以 chart 0.1.14 的 `values.yaml` 为准。

## 14. 参考资料

- 仓库：<https://github.com/vllm-project/production-stack>
- 官方文档：<https://docs.vllm.ai/projects/production-stack>
- 2026 roadmap：<https://github.com/vllm-project/production-stack/issues/855>
- 发布博客（10x 声明）：<https://blog.lmcache.ai/en/2025/01/21/high-performance-and-easy-deployment-of-vllm-in-k8s-with-vllm-production-stack/>
- AI-Infra 推理编排分层对比：<https://github.com/pacoxu/AI-Infra/blob/main/docs/blog/2026-05-13/2026-05-13-how-to-choose-inference-orchestration-stacks_zh.md>
- llm-d：<https://github.com/llm-d/llm-d>
- Gateway API Inference Extension：<https://github.com/kubernetes-sigs/gateway-api-inference-extension>
- 相邻主题：[GPU 算力/显存池化](../High_Performance_Computing/gpu-cluster-pooling.md)、[训推混部与协同放置](../../Cloud_Native/AI_Infrastructure/Heterogeneous_Resources/training-inference-mix.md)、[Mesh LLM](./mesh-llm.md)、[exo](./exo.md)、[HAMi](../../Cloud_Native/AI_Infrastructure/Accelerators/hami.md)
