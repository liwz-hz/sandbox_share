# 模型量化从入门到实战：以 Qwen4-35B-A3B（MoE）为例

> 目标：读完这份文档，你能独立完成一次完整的量化——**选型 → 校准 → 量化 → 评估 → 部署 → KV cache 量化 → 混合精度调优**。
> 风格：先讲直觉，再讲原理，最后给可直接抄的命令。
> 调研时点：2026-12；工具与参数以官方文档为准（版本迭代快）。

---

## 0. 先建立直觉：三个比喻 + 一本数字账

### 0.1 三个比喻

1. **尺子刻度**：FP16 是一把 65536 个刻度的尺子；INT8 只有 256 个刻度；INT4 只有 16 个。量化就是"用更少的刻度去表达同样的数值"——刻度越少，读数越粗，但尺子越轻。
2. **装箱**：模型参数像货物，显存/内存像集装箱。FP16 每件货占 2 字节，INT4 只占 0.5 字节——**同样的箱子能装 4 倍的货**。
3. **带宽税**：推理时每生成一个 token，都要把权重"搬"一遍。搬运速度由内存带宽决定——**精度越低，每步要搬的字节越少，速度越快**（这就是 decode 的"带宽税"）。

### 0.2 一本数字账（Qwen4-35B-A3B，MoE：35B 总参数 / 3B 激活）

| 精度 | 权重体积（约） | 一句话 |
|---|---|---|
| BF16/FP16 | 35B × 2B = **70 GB** | 单卡放不下，需多卡/大内存 |
| INT8 / FP8 | **35 GB** | 单张 80GB 卡可放，质量基本无损 |
| INT4（W4A16） | **~17.5 GB** | 单卡轻松，质量小幅损失 |
| FP4（NVFP4/MXFP4） | **~17.5 GB**（含 scale 略多） | 新一代 GPU 的甜点 |

**KV cache 账**（长上下文时比权重还凶）：

```
每 token 的 KV 字节 = 2（K和V）× 层数 × KV头数 × head_dim × 每元素字节
例：64 层、8 个 KV 头、head_dim=128、FP16
   = 2 × 64 × 8 × 128 × 2B = 256 KB / token
   32K 上下文 → 8 GB；128K → 32 GB
KV 量化到 FP8/INT8 → 直接减半
```

> 直觉结论：**权重决定"能不能放下"，KV cache 决定"能开多长的上下文/多少并发"**。量化两边都要做。

---

## 1. 量化到底在做什么（原理）

### 1.1 仿射量化：一把带刻度的尺子

对每个数值 x，用两个参数表达：**scale（刻度间距）** 和 **zero-point（零点偏移）**：

```
量化：   q = round(x / s) + z        （把浮点映射到整数）
反量化： x̂ = s × (q − z)             （把整数还原成浮点）
```

- **对称量化**（symmetric）：z = 0，适合权重（分布近似对称）；
- **非对称量化**（asymmetric）：z ≠ 0，适合激活（分布有偏移）；
- **粒度**：
  - per-tensor：整个张量一个 scale（最省，最粗）；
  - per-channel：每个通道一个 scale（LLM 权重常用）；
  - **group-wise**：每 32/64/128 个元素一组（W4 常用 group_size=128）——精度和开销的平衡点。

**误差从哪来**：量化时超出范围的值会被"截断"（clipping），组内跨度越大误差越大。所以量化的核心问题不是"怎么除"，而是**怎么处理异常值（outliers）**。

### 1.2 为什么 LLM 难量化：outlier 是头号敌人

- **激活异常值**：某些通道的激活值特别大（比均值大几十倍），用统一 scale 会把正常值压扁；
- **权重异常值**：少数权重很大，group 内其他权重被量化得很粗；
- **KV cache 的 key 异常值**：key 在固定特征通道上有持续的大值，value 则更多随 token 变化——所以 key/value 要用**不同粒度**量化（KIVI/KVQuant 的核心洞察）。

**主流解法（按思路分四类）**：

| 思路 | 代表方法 | 一句话原理 |
|---|---|---|
| 逐层误差补偿 | **GPTQ** | 用二阶信息（Hessian）逐列量化并补偿剩余误差，让整层输出误差最小 |
| 激活感知缩放 | **AWQ** | 找出"重要权重"（对应大激活的通道），量化前先按激活幅度缩放，保护它们 |
| 把异常值搬走 | **SmoothQuant** | 把激活的异常值"迁移"到权重上（数学等价），让两边都好量化 |
| 旋转消 outlier | **QuaRot / SpinQuant** | 用正交旋转把异常值"摊平"（输出不变），让 4-bit 端到端可行 |
| 无校准/训练式 | **HQQ / BitNet** | HQQ 无需校准数据；BitNet 是 1.58-bit 训练（不是 PTQ） |

### 1.3 PTQ vs QAT：先分清你在做哪种

- **PTQ（训练后量化）**：拿现成模型 + 少量校准数据直接量化——**99% 的场景用这个**（GPTQ/AWQ/FP8）；
- **QAT（量化感知训练）**：训练时模拟量化误差，质量最好但成本高（BitNet、QAD 等）；
- **校准数据**：PTQ 需要 128–1024 条代表性样本，用来统计激活分布/计算 scale。

### 1.4 量化对象：权重、激活、KV cache

| 对象 | 常见精度 | 说明 |
|---|---|---|
| 权重（W） | INT4 / INT8 / FP8 / FP4 | 决定模型体积 |
| 激活（A） | FP16 / INT8 / FP8 | 决定算力路径（W4A16 只量权重；W8A8 全量化） |
| KV cache | FP8 / INT8 / INT4 / 2bit | 决定上下文长度与并发 |

常见组合：**W4A16**（权重 4bit、激活 16bit，最稳）、**W8A8**（权重+激活 8bit，速度最好）、**FP8**（H100/MI300x 原生支持，质量接近无损）、**NVFP4/MXFP4**（Blackwell 代际的新甜点）。

---

## 2. 格式与工具速查

### 2.1 格式对比

| 格式 | 位宽 | 典型质量 | 速度 | 适合 |
|---|---|---|---|---|
| BF16/FP16 | 16 | 基准 | 慢（带宽大） | 基线/评测 |
| FP8（E4M3） | 8 | 接近无损 | 快（Hopper/Blackwell 原生） | 在线服务（GPU） |
| INT8（W8A8） | 8 | 近无损 | 快 | 通用服务 |
| INT4（W4A16，GPTQ/AWQ） | 4 | 小幅损失 | 快（低 QPS 更明显） | 单卡部署/成本敏感 |
| FP4（NVFP4/MXFP4） | 4 | 新一代可接受 | 最快（新硬件） | Blackwell/Rubin 代际 |
| GGUF Q4_K_M | ~4.5 | 94–95% 相对质量 | CPU 友好 | 本地/CPU/ARM |
| NF4（bitsandbytes） | 4 | 可用 | 一般 | 快速试验 |
| BitNet b1.58 | ~1.58 | 需专门训练 | 极省 | 研究/专用模型 |

### 2.2 工具清单（按场景）

| 工具 | 擅长 | 产出 |
|---|---|---|
| **llm-compressor**（vLLM 官方） | GPTQ/AWQ/SmoothQuant/FP8/INT4/INT8/KV cache/混合精度 | compressed-tensors 格式，vLLM 直接吃 |
| **AutoAWQ** | AWQ 量化（简单 CLI/API） | AWQ 权重 |
| **GPTQModel** | GPTQ 量化（GPTQ 生态） | GPTQ 权重 |
| **llama.cpp** | GGUF 量化（CPU/ARM 首选）、imatrix | GGUF 单文件 |
| **bitsandbytes** | NF4/INT8 快速加载 | 运行时量化 |
| **TensorRT Model Optimizer** | NVIDIA FP8/FP4（NVFP4） | TensorRT-LLM 权重 |
| **ONNX Runtime / Intel Neural Compressor / AMD Quark** | 跨平台/CPU/AMD | ONNX/专用格式 |
| **vLLM** | 部署 + KV cache 量化（`--kv-cache-dtype fp8`） | 服务 |

> 经验法则：**GPU 在线服务 → FP8 或 W4A16（AWQ/GPTQ）；本地/CPU/ARM → GGUF Q4_K_M；极致压缩 → W4A16 + KV FP8 + 敏感层混合精度。**

---

## 3. 实战：量化 Qwen4-35B-A3B 全流程

> 模型假设：MoE，35B 总参数、3B 激活；有 1–8 张 GPU（或 CPU 用于 GGUF）。步骤对其他 LLM/MoE 通用。

### Step 0：先做决策（别急着跑命令）

**决策树**：

```
目标硬件是什么？
├─ NVIDIA H100/H200/Blackwell（在线服务）
│   ├─ 要最高质量、原生加速 → FP8（W8A8）
│   └─ 要极致省显存/单卡 → W4A16（AWQ 或 GPTQ）+ KV FP8
├─ 消费级 GPU（4090 等）/ 低 QPS → W4A16（GPTQ/AWQ）
├─ CPU / ARM / 本地 Mac → GGUF（Q4_K_M 起步，Q5_K_M 更稳）
└─ 研究/边缘极限 → FP4（NVFP4）或 2–3bit + 混合精度
```

**先算账**：35B 模型 W4A16 ≈ 17.5GB 权重 + KV cache（按上下文/并发算）+ 激活开销。单卡 24GB 的消费卡：W4A16 可放，但长上下文要配 KV 量化。

### Step 1：环境准备

```bash
# 建议独立虚拟环境（vLLM 与 llm-compressor 最好分开装）
python -m venv venv-quant && source venv-quant/bin/activate
pip install llmcompressor          # 量化主工具
pip install -U transformers datasets accelerate
# 评估与部署另开环境：
# pip install vllm "lm-eval[api]>=0.4.12"
```

显存估算：35B × 2B ≈ 70GB（FP16 校准时需要能放下原模型，或用多卡/CPU offload）；W4A16 量化过程显存需求更高，建议 ≥80GB 或多卡。

### Step 2：准备校准数据（决定量化质量的一半）

- 数量：**128–1024 条**（GPTQ/AWQ 常用 512）；
- 内容：**贴近真实业务**（代码/客服/文档/多语言按比例混合）；
- 格式：与推理时一致的 **chat template**；
- MoE 注意：校准集要能覆盖多专家路由（多样化 prompt）。
- 可以先用公开数据集（如 `neuralmagic/LLM-compression-dataset` 或领域样本），**不要用训练集**。

### Step 3：执行量化（三选一）

#### 方案 A：FP8（GPU 在线服务，质量优先）

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
from llmcompressor.transformers import oneshot
from llmcompressor.modifiers.quantization import QuantizationModifier

model_id = "Qwen/Qwen4-35B-A3B"   # 按实际模型名
model = AutoModelForCausalLM.from_pretrained(model_id, torch_dtype="auto", device_map="auto")
tokenizer = AutoTokenizer.from_pretrained(model_id)

recipe = QuantizationModifier(
    targets="Linear",
    scheme="FP8_DYNAMIC",          # 动态 FP8：权重 FP8、激活运行时缩放
    ignore=["lm_head"],            # 输出层不量，保质量
)
oneshot(model=model, recipe=recipe, dataset="neuralmagic/LLM-compression-dataset",
        num_calibration_samples=512, max_seq_length=2048)
model.save_pretrained("Qwen4-35B-A3B-FP8", save_compressed=True)
tokenizer.save_pretrained("Qwen4-35B-A3B-FP8")
```

#### 方案 B：AWQ / GPTQ（W4A16，单卡省显存）

```python
# AWQ（激活感知缩放，vLLM 生态好）
from llmcompressor.transformers import oneshot
from llmcompressor.modifiers.awq import AWQModifier
recipe = AWQModifier(targets="Linear", scheme="W4A16", ignore=["lm_head"])
oneshot(model=model, recipe=recipe, dataset=..., num_calibration_samples=512)

# GPTQ（逐层误差补偿，低 QPS 更稳）
from llmcompressor.modifiers.quantization import GPTQModifier
recipe = GPTQModifier(targets="Linear", scheme="W4A16", ignore=["lm_head"],
                      dampening_frac=0.01)   # 可选参数
oneshot(model=model, recipe=recipe, dataset=..., num_calibration_samples=512)
```

> 也可以用 AutoAWQ（`model.quantize(tokenizer, quant_config={"zero_point": True, "q_group_size": 128, "w_bit": 4, "version": "GEMM"})`）或 GPTQModel，流程类似。

#### 方案 C：GGUF（CPU/ARM/本地）

```bash
# 1) 转 GGUF（FP16 底模）
python llama.cpp/convert_hf_to_gguf.py Qwen4-35B-A3B --outfile qwen4-35b-a3b-f16.gguf

# 2) 生成 imatrix（可选但推荐：用校准文本提升低比特质量）
llama-imatrix -m qwen4-35b-a3b-f16.gguf -f calibration.txt -o qwen4.imatrix

# 3) 量化（Q4_K_M 起步；追求质量用 Q5_K_M）
llama-quantize --imatrix qwen4.imatrix qwen4-35b-a3b-f16.gguf qwen4-35b-a3b-Q4_K_M.gguf Q4_K_M
```

**MoE 专属注意**：
- 专家权重是体积大头——量化时确保所有专家层被覆盖（`targets="Linear"` 一般会覆盖，但路由层/门控层建议 **ignore 或保持高精度**）；
- 校准数据要**触发多个专家**，否则某些专家没有被正确校准；
- 不同框架对 MoE 的支持程度不同：llm-compressor + vLLM 对 MoE 支持较好；GGUF 对 MoE 的支持要确认版本。

### Step 4：评估（别只看 perplexity）

| 维度 | 工具 | 看什么 |
|---|---|---|
| 语言建模 | perplexity（wikitext 等） | 相对 FP16 的涨幅（<3% 可接受） |
| 任务能力 | lm-evaluation-harness | MMLU/代码/数学等任务分 |
| 生成质量 | 人工/LLM 评审 | 连贯性、格式、幻觉 |
| 长上下文 | 32K/128K 测试 | KV 量化后是否崩 |
| **MoE 路由** | 路由统计 | 专家使用是否均衡、量化是否改变路由 |

```bash
lm_eval --model vllm --model_args pretrained=./Qwen4-35B-A3B-FP8 --tasks mmlu,gsm8k --batch_size auto
```

### Step 5：部署（vLLM / llama.cpp）

```bash
# vLLM（FP8 / AWQ / GPTQ 自动识别 quantization_config；也可显式指定）
vllm serve ./Qwen4-35B-A3B-FP8 --quantization fp8 --kv-cache-dtype fp8 --max-model-len 32768

# W4A16：
vllm serve ./Qwen4-35B-A3B-AWQ --quantization awq --kv-cache-dtype fp8

# llama.cpp（CPU/ARM）
./llama-cli -m qwen4-35b-a3b-Q4_K_M.gguf -p "你好" -n 128
```

测三个数：**首 token 延迟（TTFT）、生成速度（tok/s）、并发吞吐**。与 FP16 基线对比，确认提速和内存节省。

### Step 6：调优（质量不够时）

1. **敏感层回退**：`lm_head`、embedding、首尾层、attention 输出层——这些层量化损失最大，保持 FP16/FP8；
2. **group size**：W4 常用 128；改 64 提升质量、增加体积；
3. **AWQ 参数**：`zero_point`、group size、版本（GEMM/GEMV）；
4. **GPTQ 参数**：`dampening_frac`、`actorder`（激活重排）；
5. **KV cache 策略**：FP8 起步；长上下文再考虑 INT8/INT4 + outlier 处理；
6. **混合精度**（见 §6）：按敏感度给不同层不同位宽。

---

## 4. KV cache 量化专章

### 4.1 为什么必须做

- 32K 上下文、64 层的模型，KV cache 可达 **8GB+**；128K 可达 32GB——**比模型权重还占内存**；
- KV 量化直接决定：能开多长上下文、能并发多少请求。

### 4.2 方案对比

| 方案 | 位宽 | 内存 | 质量 | 实现 |
|---|---|---|---|---|
| **FP8（E4M3）** | 8 | ~2× 压缩 | 接近无损 | vLLM `--kv-cache-dtype fp8`；Hopper/Blackwell 原生 |
| INT8（非对称） | 8 | ~2× | 近无损 | per-head/per-token 缩放 |
| INT4（KIVI） | 4 | ~4× | 需 outlier 处理 | per-channel keys + per-token values（✅ KIVI：key 的 outlier 在固定通道上，value 随 token 变化） |
| 2bit / KVQuant | 2–4 | 4–8× | 接近 FP16 需 outlier 隔离 | KVQuant 的 per-channel/离群值处理（✅） |

### 4.3 vLLM 配置

```bash
# 简单起步：per-tensor FP8（scales=1.0，最省事）
vllm serve <model> --kv-cache-dtype fp8

# 高质量：per-attention-head FP8（需要 llm-compressor 校准 scales；仅 FlashAttention 后端）
# 流程：llm-compressor 校准 → 生成 scales → vLLM 加载
```

- **FA3 后端**下 attention 也在 FP8 域计算（query 也量化）——吞吐更好，质量要测；
- 长上下文场景务必做 **128K 压力测试**，KV 量化对远处 token 的影响最大。

### 4.4 CPU 场景的特殊提醒

- **TileKV（arXiv 2612.12029）**：CPU 上 KV 读取速度远低于 GPU，命中请求的前缀会被注意力核**反复读取**；而且**量化 KV 格式不一定更快**——每次读都要类型转换。CPU 上做 KV 优化，优先"减少重复读取/前缀共享"，再考虑量化。
- CPU RAM 大，长上下文可以靠"内存容量"硬扛，但带宽有限。

---

## 5. 混合精度量化（Mixed-Precision）

### 5.1 什么时候需要

- 全模型 W4 质量掉太多（尤其是 MoE/长上下文）；
- 某些层（首尾、attention、lm_head）对量化极敏感；
- 想在不显著增大体积的前提下逼近 FP16 质量。

### 5.2 做法

1. **敏感度分析**：逐层/逐模块分别量化，测困惑度/任务分，找出"最不能量化"的层；
2. **分配位宽**：敏感层 W8/FP8/FP16，其余 W4；
3. **工具**：
   - llm-compressor 的 **HIGGS**（按层敏感度 + 整数规划选混合精度配置）；
   - **MatMoE**（MoE 动态混合精度：按解码步动态调整专家位宽）；
   - **DartMoQP**（MoE 混合精度 + 剪枝统一分配）；
4. **验证**：混合精度后重测长上下文与 MoE 路由。

### 5.3 MoE 的混合精度策略（要点）

- 路由/门控层：保持高精度（路由错=全错）；
- 专家层：按激活频率分档（热专家高精度、冷专家低精度）；
- 共享专家/注意力：优先保精度；
- 动态方案（MatMoE）适合服务端按延迟约束动态切换。

---

## 6. 常见坑与质量评估清单

| 坑 | 症状 | 对策 |
|---|---|---|
| 只看 perplexity | 任务分暴跌但 ppl 正常 | 加 lm-eval/人工评测 |
| 校准集偏差 | 特定领域崩 | 校准集贴近业务、混合领域 |
| MoE 路由被破坏 | 输出质量忽好忽坏 | 路由层高精度、校准覆盖多专家 |
| KV 量化长上下文崩 | 32K 后胡言乱语 | 用 FP8 起步、压力测试、混合精度 |
| 量化内核不支持 | 速度反而变慢（回退） | 确认硬件/后端支持该格式 |
| 显存估算错误 | OOM | 按 §0.2 算权重+KV+激活 |
| lm_head 被量化 | 输出分布异常 | `ignore=["lm_head"]` |
| GGUF 版本不匹配 | 加载失败 | 用同版本 llama.cpp 转换/量化 |
| 忘记 chat template | 质量异常 | 评估/部署用同一模板 |
| 量化后没重测 TTFT/吞吐 | 以为提速其实没有 | 实测三个指标 |

---

## 7. 速查表：怎么选

| 你的场景 | 推荐 | 命令/工具 |
|---|---|---|
| 单卡 24–48GB，在线服务 | W4A16（AWQ）+ KV FP8 | llm-compressor → vLLM `--quantization awq --kv-cache-dtype fp8` |
| H100/H200 多卡，质量优先 | FP8 W8A8 | llm-compressor FP8 → vLLM `--quantization fp8` |
| Blackwell，极致吞吐 | FP4（NVFP4） | TensorRT Model Optimizer / llm-compressor FP4 |
| CPU/ARM/本地 | GGUF Q4_K_M（+imatrix） | llama.cpp convert + quantize |
| 长上下文 128K | W4A16 + KV FP8/INT8 + 混合精度 | vLLM + llm-compressor 校准 |
| 质量敏感（金融/医疗） | FP8 或 W8A8 + 敏感层 FP16 | 混合精度 |

---

## 8. 参考来源

- LLM 量化综述（2026-12）：A Survey of LLM Quantization — arXiv 2612.04985
- GPTQ — arXiv 2210.17323；AWQ — arXiv 2306.00978；SmoothQuant — arXiv 2211.10438；LLM.int8 — arXiv 2208.07339
- QuaRot — arXiv 2404.00456；SpinQuant — arXiv 2405.16406；BitNet b1.58 — arXiv 2402.17764
- KIVI — arXiv 2402.02750；KVQuant — arXiv 2401.18079；TileKV（CPU KV）— arXiv 2612.12029
- MatMoE — arXiv 2611.01704；DartMoQP — arXiv 2612.18252
- llm-compressor: github.com/vllm-project/llm-compressor（GPTQ/AWQ/FP8/INT4/KV/混合精度）
- vLLM 量化文档：docs.vllm.ai（FP8/INT4/INT8、Quantized KV Cache、per-head 校准）
- llama.cpp 量化：github.com/ggml-org/llama.cpp（GGUF、imatrix、Q4_K_M）
- KV cache 量化对比（FP8/INT8/INT4/KIVI/KVQuant）：inference-engineering.xyz、llms.blog
