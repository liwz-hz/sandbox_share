# CPU 在 AI / Agent 时代的竞争力洞察：以 ARM 服务器 CPU 为主，x86 为对照

> 调研时点：2026-12
> 方法：arXiv 论文（SMEPilot、TileKV、KTransformers 相关、Alcor、IsoMoE、DartMoQP、MatMoE、MpGEMM 等）、厂商资料（Arm/Intel/AWS/Google 等）、行业基准与文章；关键结论标注来源与置信度（✅ 已核对原文 / ⚠️ 报道/需核实）。
> 配套：`../model-quantization/quantization-guide.md`（量化，CPU 部署的关键手段）；`../confidential-vm-snapshot-migration-research.md`（机密计算，ARM CCA 是 CPU 的差异化牌）。

---

## 0. TL;DR（五条）

1. **Agent 时代把 CPU 从"GPU 的挂件"变成"AI 系统的主控面 + 数据面"**：编排调度、工具调用、沙箱、RAG/向量检索、小模型推理、MoE 专家承载、KV 缓存与数据管道，全部吃 CPU。
2. **推理经济学决定分工**：decode 是**内存带宽**问题（tokens/s ≈ 带宽 ÷ 每 token 活跃字节），prefill 是**算力**问题。小模型 / 低并发 / 大内存 / MoE 专家 / 长上下文 KV 是 CPU 的甜点区。
3. **ARM 服务器 CPU 的竞争力**：核心密度（如 Graviton5 / Neoverse V3 报道 128 核）+ 内存带宽 + CXL 3.0 + 每瓦成本 + KleidiAI 微内核生态。SVE2 是基础盘，**SME/SME2 矩阵引擎是下一张牌**（客户端/移动端先行，服务器侧需按型号核实）。
4. **x86 的 AMX（INT8/BF16/FP16）仍是 CPU 矩阵算力最成熟的实现**，oneDNN/OpenVINO 生态最深；Arm 用 SME + KleidiAI 追赶。
5. **真正的护城河不是"CPU 跑大模型"，而是"CPU 作为 Agent 控制面 + 小模型/专家/缓存的内存池"**——机密计算（CCA/SEV/TDX）是 ARM 服务器最有差异化的机会。

---

## 1. 推理经济学：CPU 到底在哪里赢

### 1.1 两个阶段、两种瓶颈

- **Prefill（读 prompt）**：一次处理整段输入，是**计算密集**——矩阵乘为主，吃向量/矩阵算力；
- **Decode（逐 token 生成）**：每次只生成一个 token，是**内存带宽密集**——每步都要把权重和 KV 从头读一遍；
- 经验公式（decode）：`tokens/s ≈ 内存带宽 ÷ 每 token 需要读取的字节数`。加核心不增加带宽，所以 **decode 的瓶颈是内存控制器，不是核数**（✅ 行业文章一致口径）。

**数字感**（以 8B 模型为例）：

| 精度 | 权重体积 | 100 GB/s 带宽下的理论 decode 速度 |
|---|---|---|
| FP16/BF16 | ~16 GB | ~6 tok/s |
| INT8 | ~8 GB | ~12 tok/s |
| INT4（W4A16） | ~4 GB | ~25 tok/s |

这解释了为什么"量化 + 内存带宽"是 CPU 推理的两把钥匙（量化细节见配套文档）。

### 1.2 现实基准（⚠️ 第三方/厂商数据，供数量级参考）

- x86 服务器 CPU：8B 模型 decode **15–25 tok/s**（✅ 行业文章）；
- ARM（llama.cpp + KleidiAI 内核）：某 ARM 平台实测 **prompt 12.3 t/s、generation 9.1 t/s**（✅ 文章）；
- Intel AMX：m8i（AMX）比 m7i（AVX-512）同类负载**吞吐高 8–17%**；BF16(AMX) batch 32 达 **187.3 tok/s**（✅ 第三方基准文章）；
- 云上对比：AWS Graviton4 vs NVIDIA H200 的**成本-性能**基准（2026）被广泛讨论——大模型高并发 GPU 仍碾压，但小模型/低并发/成本敏感场景 CPU 有位置（⚠️ 第三方）；
- AWS Graviton4 与 Google Axion 的对比：llama3.1:8b / llama3.2:1b 上 **Axion 略优**（⚠️ aarch64.cloud 测试）。

### 1.3 CPU vs GPU：不是替代，是分工

| 场景 | 更优选择 | 原因 |
|---|---|---|
| 大模型训练 | GPU | 算力密度、互联 |
| 大模型高并发在线推理 | GPU | 吞吐/延迟 |
| **小模型（1–8B）/ 低并发** | **CPU** | 内存容量大、无显存墙、每瓦成本 |
| **MoE 专家承载/卸载** | **CPU + GPU 混合** | 专家稀疏，CPU-DRAM 便宜且大 |
| **Agent 编排/沙箱/工具调用** | **CPU** | 控制面负载，核心密度 |
| **RAG/向量检索/embedding** | CPU（或 GPU 混合） | 数据面，内存带宽 |
| **长上下文 KV/前缀缓存** | CPU/CXL 内存池 | 容量扩展 |
| 机密 AI | CPU（CCA/SEV/TDX） | TEE 在 CPU 侧 |

---

## 2. ARM 服务器 CPU：硬件与指令级能力（重点）

### 2.1 平台与路线（⚠️ 以厂商发布为准）

- **Neoverse V2**：Grace（NVIDIA）等采用；SVE2；
- **Neoverse V3**：2026 年企业服务器主线之一——媒体报道 Graviton5 采用 Neoverse V3、**128 核、CXL 3.0**；Arm 官方定位"大而快的内存子系统 + 高速 die-to-die，适合 AI 加速器宿主"（⚠️ 报道/官方页面）；
- **NVIDIA 用最新 Neoverse 做 Grace**（⚠️ 报道）；
- 云厂商自研：AWS Graviton4/5、Google Axion、Microsoft Cobalt 200（配 Maia）、Ampere 等——**ARM 服务器 CPU 已是云上主流选项**。

### 2.2 指令级特性与对 AI 的意义

| 特性 | 是什么 | 对 AI/推理的意义 |
|---|---|---|
| **SVE2**（可伸缩向量） | 变长向量（VLA）、谓词、循环控制 | 通用向量化：elementwise、归一化、softmax、量化/反量化 |
| **dotprod** | int8 点积指令 | 量化推理（W8A8）的基础加速 |
| **i8mm** | int8 矩阵乘指令 | 小矩阵/GEMM 加速，低比特推理 |
| **bf16 支持** | bfloat16 运算 | 与训练/推理精度对齐，省带宽 |
| **SME**（Scalable Matrix Extension） | 矩阵引擎（ZA tile、streaming mode、谓词矩阵运算） | **CPU 内的矩阵乘加速器**；GEMM/attention 的算子甜点 |
| **SME2** | 多向量/多 tile 增强 | 更高矩阵吞吐，适合 bf16/int8 推理 |
| **内存子系统** | DDR5 多通道、CXL 3.0、NUMA、大页 | **decode 的命门**（带宽）；CXL 内存池扩展 KV/专家容量 |

**生态信号**（✅ 检索到）：

- **Linux 6.16 加入 Arm SME 支持**；
- **GCC 15 支持 SME 自动向量化**（2026）；
- **Arm 新一代 Android CPU 带 SME**（客户端先行，说明矩阵引擎正在下沉到更多 ARM 芯片）；
- 服务器侧 Neoverse 的 SME 支持**需按具体型号核实**（⚠️ 不同代际差异大）。

### 2.3 KleidiAI：ARM 的"AI 微内核"生态

- **KleidiAI** 是 ARM 开源的 AI 微内核库（bf16/i8mm/dotprod/SME 内核），面向框架开发者，**只需引入对应 .c/.h 文件**即可集成（✅ README 原文）；
- 已被 **llama.cpp、PyTorch/ExecuTorch** 等采用；Android 上 llama.cpp 通过 KleidiAI 用上 **SME/SVE**（✅ 文章）；
- **MpGEMM**（arXiv 2512.21473）：针对 SME 的 GEMM 优化库，多精度、cache-aware；
- **SMEPilot**（arXiv 2606.16332）：用 roofline 建模 SME CPU 上 LLM 的 prefill/decode/attention/KV 行为——**矩阵单元不是通用替代品**：不同阶段算术强度不同，且 SME 与 CPU 核**争抢共享内存带宽**。

### 2.4 内存带宽：ARM 服务器的真正优势

- 核心密度高（128 核级）+ 多通道 DDR5 + CXL 3.0；
- 对 decode：带宽 = 吞吐上限；对 MoE/KV：容量 = 可服务模型规模；
- CXL 内存池：把 KV cache/专家权重放到可扩展内存，CPU 作为"内存池的管家"（⚠️ 生态成熟度需评估）。

---

## 3. x86 对照：AMX / AVX-512 的成熟矩阵算力

| 能力 | x86 | ARM |
|---|---|---|
| 矩阵引擎 | **AMX-INT8 / AMX-BF16 / AMX-FP16**（Sapphire Rapids 起，Granite Rapids 增强） | **SME/SME2**（Armv9；客户端先行，服务器按型号） |
| 向量 | AVX-512（VNNI/BF16）、AVX10、APX（更多 GPR） | SVE2（可伸缩向量） |
| 软件生态 | oneDNN、OpenVINO、IPEX、oneMKL——**最成熟** | KleidiAI、Arm Performance Libraries、MpGEMM——**快速追赶** |
| 典型收益 | AMX 代际提升 8–17%（第三方）；BF16 batch32 187 tok/s | KleidiAI + SME 内核（llama.cpp 实测 9–12 tok/s 级） |
| 短板 | 功耗/核心密度 | 矩阵引擎覆盖与编译生态仍在铺开 |

**结论**：x86 的 AMX 是"CPU 矩阵算力"的标杆；ARM 的竞争力在**核心密度 + 带宽 + 每瓦成本**，SME/SME2 是补齐矩阵算力的关键增量。

---

## 4. 软件栈：把 CPU 的算力真正用出来

| 层 | 工具/项目 | 要点 |
|---|---|---|
| 推理引擎 | **llama.cpp/ggml** | CPU 推理事实标准；ARM 走 KleidiAI 内核；GGUF 量化 |
| | **vLLM（CPU backend）** | 服务化、连续批处理；量化格式齐全（AWQ/GPTQ/FP8/INT8…） |
| | **KTransformers** | **CPU-first 异构 MoE**：专家常驻 CPU 内存并在 CPU 上计算；AVX2/AVX512/AMX 内核、NUMA 感知、专家延迟执行（✅ 文档） |
| | ONNX Runtime / OpenVINO / PyTorch / ExecuTorch | 通用推理与端侧 |
| | Arm Performance Libraries / MpGEMM | ARM 数学库/SME GEMM |
| 关键优化 | 量化（GGUF/INT8/FP8） | 见配套量化文档 |
| | **KV 前缀缓存**（TileKV, arXiv 2612.12029） | CPU 上命中请求共享 KV 读取；**量化 KV 不一定更快**（类型转换开销） |
| | **MoE 专家卸载**（KTransformers / IsoMoE 2611.27604 / Alcor 2612.16088） | CPU-DRAM 承载专家；热专家 CPU 协助；12-bit 无损压缩 |
| | NUMA/亲和性/大页/预取 | 带宽与延迟的工程细节 |
| | Prefill/Decode 分离、投机解码 | 按阶段选硬件 |

---

## 5. Agent 工作负载的 CPU 画像

### 5.1 负载结构（✅ 行业文章 "Agents as CPU Workloads" / Computex 2026 观察）

- **训练**：约 **1 CPU : 8 GPU**（宿主/数据管线）；
- **推理编排**：CPU 核数决定并发（多 agent 场景 **50–200 agents → 32–48 核、256 GB 内存、独立 CPU 编排节点**）；
- **每个 agent 的 CPU 侧工作**：调度、工具调用、沙箱（E2B 类）、RAG/向量检索、embedding/rerank、小模型、评测。

### 5.2 为什么 Agent 是"CPU 友好"的负载

- 大量短请求、工具调用、格式解析、检索——**不是大矩阵**，而是标量/向量/分支密集；
- 沙箱与隔离（microVM/Realm）本质是 CPU 虚拟化 + 内存管理；
- 机密性需求（医疗/金融 Agent）→ **CPU TEE**（CCA/SEV-SNP/TDX）成为差异化载体（见机密 VM 调研文档）。

### 5.3 表格：Agent 阶段 → CPU 负载 → 优化点

| 阶段 | CPU 负载 | 优化 |
|---|---|---|
| 规划/编排 | 调度、队列、JSON/工具解析 | 多核并发、低延迟调度 |
| 工具/沙箱 | 虚拟化、内存管理、文件 I/O | microVM/Realm、大页、CXL |
| RAG/检索 | 向量距离、排序、embedding | SIMD/SVE2、int8 量化、内存带宽 |
| 小模型推理 | decode（带宽） | 量化（GGUF/int8）、KV 缓存 |
| MoE 推理 | 专家权重读取/计算 | CPU 专家池、IsoMoE/Alcor |
| 评测/RL | 批量生成、打分 | 高核数、批处理 |

---

## 6. 竞争格局与 ARM 的机会：六个可发挥的独特价值

1. **Agent 控制面**：把 CPU 做成"编排 + 沙箱 + 工具执行"的主控节点（核心密度 + 内存容量）；
2. **小模型/量化推理的每瓦成本**：1–8B 模型 + GGUF/INT8，在边缘/私有云/成本敏感场景击败 GPU；
3. **MoE 专家内存池 + CPU 计算**：KTransformers（CPU-DRAM 专家）、IsoMoE（无损 12-bit）、Alcor（热专家 CPU 协助）——ARM 的大内存 + 多核正合适；
4. **KV cache / 前缀缓存内存池**：CXL 3.0 扩展容量；TileKV 类系统优化；
5. **SME/SME2 矩阵引擎的算子甜点**：KleidiAI/MpGEMM；SMEPilot 的 roofline 指导"哪些算子放 SME、哪些放核"；
6. **机密 AI（ARM CCA）**：CPU 侧 TEE 是 agent 沙箱的差异化（详见机密 VM 调研）。

### 风险与开放问题

- **Decode 带宽天花板**：CPU 无法靠加核解决；只能靠量化/带宽/CXL；
- **SME 生态早期**：服务器型号覆盖、编译器/内核支持（Linux 6.16、GCC 15 是积极信号）；
- **GPU 护城河**：大模型/高并发仍是 GPU；
- **Agent 负载突发性**：需要弹性与调度（CPU 池化 + 快照/沙箱技术）。

---

## 7. 结论

**ARM 服务器 CPU 在 AI 时代的定位不是"替代 GPU 跑大模型"，而是：Agent 系统的控制面 + 小模型/专家/缓存的内存池 + 机密计算载体。** 其竞争力来自"核心密度 + 内存带宽 + CXL + 每瓦成本"，而 SME/SME2 + KleidiAI 是补齐矩阵算力的关键增量。x86 的 AMX 仍是矩阵算力标杆，ARM 的机会在"系统级组合"而非单点算力。

---

## 8. 参考来源（节选，含置信度）

- SMEPilot: Characterizing and Optimizing LLM Inference with SME — arXiv 2606.16332（✅ 摘要）
- TileKV: Rearchitecting the KV Cache for On-CPU LLM Serving — arXiv 2612.12029（✅ 摘要）
- Demystifying ARM SME to Optimize GEMM (MpGEMM) — arXiv 2512.21473（✅ 摘要）
- KTransformers（CPU-first 异构 MoE）文档（✅ 文章/文档）
- Alcor: CPU-Assisted Hot-Expert Load Balancing — arXiv 2612.16088（✅ 摘要）
- IsoMoE: Placement-Invariant Hybrid CPU-GPU MoE — arXiv 2611.27604（✅ 摘要）
- KleidiAI README（ARM 微内核库） — github.com/ARM-software/kleidiai（✅）
- Linux 6.16 Arm SME 支持；GCC 15 SME 自动向量化（⚠️ 报道）
- Neoverse V3 / Graviton5（128 核、CXL 3.0）/ Grace 采用最新 Neoverse（⚠️ 报道）
- AMX 基准（m8i vs m7i 8–17%；BF16 batch32 187 tok/s）（⚠️ 第三方）
- 8B 模型 CPU 15–25 tok/s；llama.cpp ARM prompt 12.3 / gen 9.1 t/s（⚠️ 第三方）
- Agents as CPU Workloads / Computex 2026（多 agent 32–48 核、256GB、1 CPU : 8 GPU）（✅/⚠️ 行业文章）
- AWS Graviton4 vs H200 成本性能；Axion vs Graviton4（⚠️ 第三方）
