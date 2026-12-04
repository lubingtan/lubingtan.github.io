# RESEARCH: vLLM Production Stack

- 调研日期：2026-12-02
- 上游：<https://github.com/vllm-project/production-stack>
- 本地 clone：`.repos/production-stack`，`main@405a2fa79992754d31f754c31b1eabb7183a540e`（2026-11-06）
- 最新 release：`vllm-stack-0.1.14`（2026-11-07）
- 文档：<https://docs.vllm.ai/projects/production-stack>
- 许可：Apache-2.0

## 1. 项目事实

| 项 | 值 |
|---|---|
| 创建时间 | 2025-01-21 |
| stars / forks / open issues+PRs | 2,748 / 576 / 325（2026-12-02） |
| 定位 | "vLLM's reference system for K8S-native cluster-wide deployment" |
| 主要维护者 | ApostaC(110)、YuhanLiu11(67)、Shaoting-Feng(54)、ruizhang0101(51)、Hanchenli(32)、gaocegege(16) 等 |
| 与 LMCache 关系 | 同一研究团队；KV cache 卸载/共享依赖 LMCache，router 的 KV-aware 查询直接 import `lmcache.v1.cache_controller` |
| 发布节奏 | 约每 1–2 个月一个 chart release；0.1.8(2025-11) → 0.1.14(2026-11) |
| Python 依赖基线 | router：`vllm==0.32.0`、`lmcache==0.5.6`（optional）；Python >=3.12 |
| Operator | Go 1.24、controller-runtime 0.20.4、K8s 0.33、CRD `production-stack.vllm.ai/v1alpha1` |

## 2. 定位

官方叙事是"reference implementation / reference system"，不是产品、不是推理引擎、不是完整控制面。

它补的是 vLLM 单机引擎之外的集群能力：

- 请求路由（roundrobin/session/prefix/kv/load/priority/disagg）
- KV cache offload 与共享（LMCache）
- 可观测性（Prometheus + Grafana + OTel）
- K8s 部署编排（Helm 为主，Operator 并行）
- 自动扩缩容（HPA/KEDA）
- 多模型、LoRA、Ray 多节点、sleep/wake、PD 分离

外部定位佐证（AI-Infra 2026-05 分层文章）：Production Stack 与 llm-d 属于 "serving stack"；KServe/AIBrix/Kthena/Dynamo 属于 "platform/control plane"；Production Stack 更薄、更贴近 upstream vLLM，不承担统一控制面。

## 3. 仓库结构

```
helm/                    # vllm-stack chart（主部署路径）
src/vllm_router/         # Python FastAPI router
operator/                # Go operator + 4 CRD
src/gateway_inference_extension/  # agentgateway + InferencePool + llm-d EPP 路径
tutorials/               # 26 篇教程
docs/source/             # Sphinx 文档
benchmarks/multi-round-qa/
proposals/               # LoRA、priority、PD orchestrated 等设计文档
```

Helm chart 0.1.14 依赖（均可选）：`kube-prometheus-stack 82.4.3`、`prometheus-adapter 5.3.0`、`k8s-aibom 1.5.1`。

顶层 values：`servingEngineSpec`、`routerSpec`、`cacheserverSpec`、`loraAdapters`、`loraController`、`sharedPvcStorage`、`extraObjects`、`grafanaDashboards`、`kube-prometheus-stack`、`prometheus-adapter`、`k8s-aibom`。

模板覆盖：vLLM Deployment（多 modelSpec）、router Deployment/Service、cache server、LoRA controller/adapter、RayCluster、PVC/shared storage、HPA(router)、KEDA ScaledObject(engine)、ServiceMonitor×2、Grafana dashboards、PDB、Ingress/HTTPRoute、RBAC/SA/Secret。

## 4. Router 内部（src/vllm_router）

### 4.1 进程形态

- FastAPI/Starlette + uvicorn，`uvicorn.run(app)` **单进程**，无 workers。
- aiohttp 仅作后端 HTTP 客户端，`TCPConnector(limit=0)`。
- 所有路由状态是进程内单例：hash ring、prefix trie、KV instance 映射、request stats。
- 结论：`routerSpec.replicaCount > 1` 时各副本状态分叉；prefix/KV 亲和失效，roundrobin/负载计数各自独立。session 的 hash ring 在端点集合一致时是确定性映射，可能碰巧一致。

### 4.2 请求链路

1. `main_router.py` 注册 `/v1/chat/completions`、`/v1/completions`、`/v1/embeddings`、`/pooling`、`/tokenize`、`/detokenize`、`/v1/rerank`、`/v1/score`、`/v1/audio/*`、`/v1/images/*`、`/v1/responses`、`/v1/messages` 等；另有 `/v1/models`、`/engines`、`/health`、`/metrics`、`/version`、`/sleep`、`/wake_up`、`/is_sleeping`。
2. `route_general_request`：取 `X-Request-Id` 或 uuid；body 非 JSON → 400；缺 `model` → 400。
3. 别名替换（`--static-aliases`）；外部 provider 命中则转发到 OpenAI/Anthropic 等适配器。
4. 端点筛选：`model in endpoint.model_names and not endpoint.sleep`；`?id=<engine id>` 可直连。
5. 路由：8 种逻辑，见 §5。
6. 代理：aiohttp 请求后端，`ClientTimeout(total=None)`；`iter_any()` 字节透传，不解析 SSE；剔除 hop-by-hop/长度/编码头；`StreamingResponse` 返回。
7. 非流式或配置 callbacks 时缓冲完整响应，用于 usage 统计、语义缓存、post_request。
8. 失败：`max_attempts = --max-instance-failover-reroute-attempts + 1`，默认 **0**（只试一次）；只在拿到响应头之前失败才重路由；流开始后断流不切换；无退避。
9. 取消：无显式 `is_disconnected`，靠生成器关闭触发 finally 释放 in-flight。
10. 鉴权：`_build_backend_request_headers` 原样透传客户端头（含 `Authorization`），由 vLLM 的 `--api-key` 校验；router 自身无鉴权中间件。`VLLM_API_KEY` 只用于 router 自己探活/sleep 调用。

### 4.3 服务发现

| 模式 | URL | 机制 |
|---|---|---|
| static | `http://host:port` | 逗号列表；可选真实请求健康检查，失败按 `md5(url+model)` 剔除 |
| k8s + pod-ip | `http://pod_ip:port` | watch pods（label selector），`Id=uuid5(DNS,pod_name)`；检查所有容器 ready、非 terminating |
| k8s + service-name | `http://svc:port` | watch services + Endpoints 就绪子集；无法做 KV/PD 精细路由 |
| external-only | 无本地端点 | 仅外部 provider |

sleep 处理：仅当容器命令含 `--enable-sleep-mode` 才查 `/is_sleeping`；`/sleep` 后给 pod/service 打 `sleeping=true` 标签；路由过滤 `x.sleep`。

### 4.4 引擎统计

抓取 `/metrics`：`vllm:num_requests_running`、`num_requests_waiting`、`gpu_prefix_cache_hit_rate`、`gpu_prefix_cache_hits_total`、`gpu_prefix_cache_queries_total`、`gpu_cache_usage_perc` 或 `kv_cache_usage_perc`。默认间隔 30s（Helm 15s）。抓取失败即删除该 URL 的统计（无陈旧值，但抖动会瞬时消失）。

请求统计：滑动窗口 QPS + `in_prefill_requests`/`in_decoding_requests`，由首 token 事件驱动。`avg_decoding_length`、`avg_itl` 恒为 -1，`num_swapped_requests` 恒 0（未实现）。

## 5. 路由算法

`RoutingLogic` 枚举：roundrobin、session、kvaware、loadaware、prefixaware、disaggregated_prefill、disaggregated_prefill_orchestrated、priority。

| 算法 | 状态/信号 | 关键参数 | 回退 |
|---|---|---|---|
| roundrobin | 端点元组 → 计数器 | 无 | 空端点 ValueError |
| session | uhashring | `--session-key`（必填） | 无 session → 最低 QPS |
| prefixaware | 进程内 HashTrie，xxhash64 按 128 字符分块 | `--prefix-min-match-length` | 低于阈值 → 最少 in-flight + 随机；仍写入 trie |
| kvaware | LMCache controller（ZMQ pull/reply/heartbeat）返回每个 instance 的 matched_tokens | `--kv-aware-threshold`(2000)、controller port | 未命中/低于阈值 → session hash 或最低 QPS |
| loadaware | 继承 kvaware + 实时 load | `--loadaware-beta`/`LOADAWARE_BETA`(1.0) | lookup 异常回退 |
| priority | header `x-request-priority` > body `priority` > default | `--priority-threshold` 等 | 高优先 → 最少 in-flight；其余 roundrobin |
| disagg_prefill | 按 model label 分 prefill/decode，`max_tokens==1` 猜阶段 | label 参数 | 直接取第一个 |
| disagg_orchestrated | router 串 P→D，转发 `kv_transfer_params` | label 参数 | 缺角色 → 503 |

KV-aware 细节：

- 需要 `lmcache` 包；缺包时启动不报错，首个请求 `NameError`。
- 本地 `AutoTokenizer.from_pretrained(model).encode(prompt)`，失败则同步 POST 后端 `/tokenize`。
- `LookupMsg(tokens)` → `layout_info = {instance_id: (backend_type, matched_tokens)}`；`QueryInstMsg(ip)` 建立 instance→url 映射；取 matched_tokens 最大者。
- 阈值语义：`matched_tokens < max(len(tokens) - threshold, 0)` 才回退，即未命中部分 < 2000 token 就接受。
- **chat 未处理**：只读 `request_json["prompt"]`，`messages` 请求得到空串 → 必然 miss 并回退；代码有 TODO。loadaware 的 `tokenize_prompt` 已支持 messages。
- 不做逐块命中/淘汰感知。

Prefix-aware 细节：

- 128 字符分块哈希，不是 token 级；长 prompt 的块边界与 tokenizer 不对齐。
- 假设无 prefix cache 淘汰（代码注释明确）。
- 返回候选端点集合，随机选一个。

Load-aware 公式：

```
score(i) = matched_tokens(i)/prompt_tokens - beta * relative_load(i)
relative_load(i) = (load(i) - mean_load) / max(1, mean_load)
load(i) = in_prefill + in_decoding
```

beta=0 退化为 cache-only；beta 很大接近 least-loaded。

Priority：`priority` 小 = 高优先（vLLM 约定）；`priority < threshold` 走最少 in-flight，其余 roundrobin（包含最闲引擎，不预留）；把 priority 注入 body，需引擎 `--scheduling-policy priority` 才真正抢占。

Disagg 两种：

- LMCache 版：vLLM + LMCache + NIXL，router 透明转发；客户端两次请求（prefill `max_tokens=1`，再 decode），router 用 `max_tokens==1` 判断阶段。
- Orchestrated：router 自己先调 prefill（`max_tokens=1`），拿 `kv_transfer_params`，再调 decode，流式返回；支持任意实现 `kv_connector` 的后端（NIXL/NCCL）。多一次 HTTP RTT。

## 6. 部署路径

### A. Helm（主线）

- `helm repo add vllm https://vllm-project.github.io/production-stack` + `helm install vllm vllm/vllm-stack -f ...`
- 本地 chart 需 `helm dependency build`。
- 默认镜像 `lmcache/vllm-openai:latest`、`lmcache/lmstack-router:latest`，`imagePullPolicy: Always`。
- 多模型：`servingEngineSpec.modelSpec[]`，每项独立 Deployment/Service/PVC；router 按 model 路由。
- 资源：requestCPU/Memory/GPU、resources 覆盖、GPU 类型（含 MIG/HAMi 字段 `requestGPUMem*`/`requestGPUCores`）。
- LMCache：`lmcacheConfig.enabled`、`cpuOffloadingBufferSize`、`diskOffloadingBufferSize`、`instanceId`、`kvRole`、NIXL 参数。
- 自动扩缩容：router HPA（CPU）；engine `keda.enabled` + Prometheus trigger。
- 可观测：`serviceMonitor.enabled`、`kube-prometheus-stack.enabled`、Grafana dashboards。
- 其他：Ingress/HTTPRoute、PDB、RayCluster（`raySpec`）、shared PVC、Secrets、extraObjects。

### B. Operator/CRD

- 安装：`kubectl create -f operator/config/default.yaml`（namespace `production-stack-system`）。
- 4 个 CRD（均 namespaced，v1alpha1）：
  - `VLLMRuntime`：model/vllmConfig/lmCacheConfig/deploymentConfig/autoscalingConfig；创建 Service/PVC/ConfigMap/Deployment/KEDA ScaledObject；有 scale subresource。
  - `VLLMRouter`：serviceDiscovery/routingLogic/labelSelector/image；创建 SA/Role/RoleBinding/Service/Deployment。
  - `CacheServer`：LMCache server Deployment/Service。
  - `LoraAdapter`：adapterSource/baseModel/deploymentConfig；controller 直接调 vLLM `/v1/load_lora_adapter`。
- 无 webhook；leader election 默认关闭（`--leader-elect` 开启）。
- Router 不读 VLLMRuntime，也不 watch 它；靠 `k8sLabelSelector` + Pod label 解耦。
- 代码缺口：`spec.enableRouter` 从未被读取；`status.activeRuntimes` 从未写入；LoRA `algorithm` 未生效；s3/http adapter 源未实现；`VLLMRouter.routingLogic` enum 只有 4 种（少 loadaware/priority/disagg）。
- 文档 `deployment/crd.rst` 称 CRD "recommended for production"，但 README/quickstart/26 篇教程都以 Helm 为主；operator 镜像仍是 `:latest`。结论：operator 是并行的 alpha 线，不是已确立的唯一未来。

### C. Gateway Inference Extension

- 路径：`Client -> agentgateway -> HTTPRoute -> InferencePool -> llm-d Router EPP -> vLLM Pod`。
- 固定版本：Gateway API v1.6.0、Inference Extension v1.5.0、agentgateway v1.4.1、llm-d Router v0.9.0。
- 这是 **vllm-router 的替代路径**，不是叠加；不部署 vllm-router，也无 vllm-router 的 KV/prefix 逻辑。
- 适合已有 Gateway API/llm-d 体系、想要标准 InferencePool 契约的场景。

## 7. 能力与前提

| 能力 | 前提 | 成熟度 |
|---|---|---|
| 多模型路由 | modelSpec + router | 稳定 |
| KV offload | LMCache + CPU/disk buffer | 可用 |
| 共享 KV cache | cache server + remote URL | 可用（实验性较强） |
| KV-aware routing | LMCache controller + instanceId + tokenizer | 可用，chat 未覆盖 |
| prefix-aware routing | 进程内 trie | 可用，近似 |
| load-aware | 同上 + beta | 新，文档齐全 |
| PD 分离（LMCache） | NIXL/NVLink、prefill/decode 角色 | 可用，教程完整 |
| PD 分离（orchestrated） | 任意 kv_connector | 新，多一次 RTT |
| 自动扩缩容 | Prometheus + KEDA | 可用（chart 0.1.11+） |
| sleep/wake | vLLM v1 sleep mode | 可用 |
| LoRA 动态加载 | sidecar + controller/operator | 两套实现，部分源未实现 |
| 可观测 | ServiceMonitor + kube-prometheus-stack | 可用 |
| 认证 | 引擎 `--api-key`；router 无鉴权 | 基础 |
| 多租户/配额/限流 | 无 | 缺失 |
| 请求迁移 | 无 | 缺失 |

## 8. 已确认的文档/代码不一致

1. 根 README 与 router README 仍写 prefix-aware "WIP"、`--routing-logic` 只有 roundrobin/session；实际 8 种。
2. `helm/values.yaml` 注释与 `helm/README.md` 缺 `loadaware`/`priority`；`values.schema.json` 的 enum 也没有，`--set routerSpec.routingLogic=loadaware` 与 schema 不一致；`helm lint` 报 `value must be one of ...`（Helm v4 实测；template/install --dry-run 未触发）。
3. `helm/README.md` 说 prefix 低于阈值回退 QPS；代码是最少 in-flight + 随机。
4. `crd.rst` 的 VLLMRuntime 示例字段 `hfTokenSecret.name`/`hfTokenName` 与实际 `hfTokenSecretName`/`hfTokenKeyName` 不符。
5. `tutorials/09` 的 LoraAdapter 用 `deploymentConfig.algorithm`，实际字段是 `loraAdapterDeploymentConfig`。
6. `LoraAdapter.status.phase` 从不赋值，`kubectl get loraadapter` 的 Phase 列恒空。
7. `healthy_pods_total` 读 `EndpointInfo.healthy`，但该字段从不置 False，恒为 1。
8. `--request-rewriter` 只有 `noop`，但初始化逻辑使每条请求都过一遍并打 "was rewritten" 日志。
9. 动态配置字段不含 lmcache 端口/kv 阈值/loadaware beta/prefix 阈值；运行中切到 kvaware 会用 None 端口新建控制器。
10. GIE 的 `configs/vllm/vllm-runtime.yaml` 字段层级与 v1alpha1 CRD 不匹配，实际 install 用 `gpu-deployment.yaml`。

## 9. 性能叙事

- 2025-01 发布博客：声称 3–10x 更低延迟、2–5x 更高吞吐（prefix-aware routing + KV cache sharing），对比 vLLM+KServe 和商业端点；benchmark 是 multi-round QA。
- 仓库 `docs/source/use_cases/benchmarking.rst` 只有 "coming soon"；`benchmarks/multi-round-qa/` 是可运行脚本，但没有随仓库维护的基线结果。
- 因此：官方数字只能作为"厂商声明"，复现需要自己的 workload；KV/prefix 收益强依赖 prompt 共享度、cache 容量、路由命中率。

## 10. 对比

| 项目 | 层次 | 与 Production Stack 的差异 |
|---|---|---|
| llm-d | serving stack | 更强调 cluster-wide routing、KV locality、PD orchestration、Gateway API/EPP；Production Stack 更薄、更贴 upstream |
| KServe | platform | 统一模型生命周期/治理，Generative 路线建在 llm-d 上；Production Stack 无平台治理面 |
| NVIDIA Dynamo | platform/performance | Rust KV-aware router、profiler/planner、DGDR/DGD；更重、更绑定 NVIDIA |
| AIBrix | platform | 组件化控制面（Envoy Gateway、Router、PodAutoscaler、KV cache） |
| SGLang / RBG | runtime + workload primitive | 另一套 runtime/网关/多角色 API |
| 裸 vLLM Deployment | engine | 无跨副本路由、无 KV 复用、无可观测整合 |

## 11. 适用/不适用

适用：

- 已有 K8s + GPU，想用最贴近 upstream vLLM 的方式做多副本/多模型 serving。
- 负载有明显前缀共享（多轮对话、RAG、agent system prompt），愿意部署 LMCache。
- 想要一个可读、可改的参考实现，而不是锁定商业平台。
- 单集群、单租户/小团队，能接受自己补鉴权、配额、监控告警。

不适用：

- 需要多租户、配额、计费、审计、SLA 的平台。
- 需要跨集群/跨地域调度、请求迁移、严格 HA 的大规模生产。
- 需要成熟 operator/CRD 作为唯一控制面。
- 团队没有能力调优 KV cache/PD/网络。

## 12. 待验证

- 0.1.14 上 `--set routingLogic=loadaware` 是否真的被 schema 拒绝（静态检查结论，未跑 helm）。
- router 多副本下 session 路由的实际一致性（hash ring 确定性 vs endpoint 更新时序）。
- KV-aware 在 chat completions 上的实际行为（代码推断为回退，未跑）。
- Operator 0.1.14 的 LoRA/autoscaling 端到端可用性（未跑集群）。
- 官方 10x 数字在自己的 workload 上是否成立。

## 13. 参考

- 仓库：<https://github.com/vllm-project/production-stack>
- 文档：<https://docs.vllm.ai/projects/production-stack>
- 2026 roadmap：<https://github.com/vllm-project/production-stack/issues/855>
- 发布博客：<https://blog.lmcache.ai/en/2025/01/21/high-performance-and-easy-deployment-of-vllm-in-k8s-with-vllm-production-stack/>
- AI-Infra 分层对比：<https://github.com/pacoxu/AI-Infra/blob/main/docs/blog/2026-05-13/2026-05-13-how-to-choose-inference-orchestration-stacks_zh.md>
- llm-d：<https://github.com/llm-d/llm-d>
- Gateway API Inference Extension：<https://github.com/kubernetes-sigs/gateway-api-inference-extension>
