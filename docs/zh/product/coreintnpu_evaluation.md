# CoreInt-Lite 评估记录

[English](../../en/product/coreintnpu_evaluation.md) · v0.3.0-m1-sim · 2026-12-28

- [J2 单核方案对照与架构结论](#eval-j2-comparison)
- [硬件与供数](#eval-hardware)
- [工艺证据与非商业代理边界](#eval-process)
- [激活算子](#eval-activation)
- [模型与量化](#eval-models)
- [模拟器基线](#eval-simulator)
- [复核版本与测试](#eval-reproduce)

**M1-Sim 阶段性签核声明（2026-12-28）。** 截至本次三仓锁定提交（`CoreIntNPU@473701ba`、`CoreIntNPU-Compiler@d9e7b8f`、`CoreIntNPU-MPACT@ab9ee9a`），M1 单核验证的 11 项子任务中已有 **10/11 完成仿真与软件栈签核**（含 `H1`、`H2`、`H3`、`C1`、`C1-Q`、`C2`、`J1` 与 `J2` M1-Sim 阶段评审），锁定 **256 PE** 为单核主线、暂缓单口 512 PE。**唯一外部阻塞为 `P1/P2`（缺 12 nm 商业 PDK / SRAM 宏与签核 STA/功耗）**；因此 4 个工作点（A–D）的完整物理+系统签核数仍为 **0/4**，本页严格限定为 **M1-Sim 阶段性评估结论**，不声明任何 12 nm 实测时钟、面积、功耗或芯片延迟。

<a id="eval-j2-comparison" name="eval-j2-comparison"></a>

## J2 单核方案对照与架构结论

### 同频、同容量、同外存带宽对照（C 对 A、D 对 B）

固定 `VLEN=256`、`TE=32`、`DISPATCH3`、8 KiB ITCM、32 KiB DTCM、单口 256-bit LSU（峰值 32 B/拍，实测 28.444 B/拍）与单路 256-bit AXI 外口：

| 对比项 | 256 PE（工作点 A / B） | 512 PE（工作点 C / D，单口现状） | C/A 与 D/B 差值 / 比值 | 证据级别 |
|---|---:|---:|---|---|
| 独立阵列 64³ 理想供数 K 拍（INT8 / BF16） | 256 / 512 拍（末写 265 / 521） | 128 / 256 拍（末写 137 / 265） | 2.00×（理想供数上限） | 独立阵列 RTL 实测（30/30 通过） |
| 整核 64³ 预排 A `i8-packed-local` 总周期 | 1,484 拍（K=317 拍，**80.76%** ≤ 320） | 1,477 拍 | **1.005×（−7 拍）** | 整核 RTL 实测（同 ELF，输出逐比特一致） |
| 整核 64³ 预排 A `bf16-packed-stack` 总周期 | 2,270 拍（K=604 拍，**84.77%** ≤ 640） | 2,263 拍 | **1.003×（−7 拍）** | 整核 RTL 实测（同 ELF，输出逐比特一致） |
| 整核 64³ 行序 A（INT8 / BF16）总周期 | 2,000 / 3,172 拍（K=828 / 1,501） | 1,992 / 3,164 拍 | **1.004× / 1.003×（−8 拍）** | 整核 RTL 实测（同 ELF） |
| 19 项整核 ISA / GEMM / 融合算子套件 | 19/19 通过 | 19/19 通过（100% 二进制兼容） | 1.000×–1.013× | 整核 RTL + MPACT 实测 |
| 硬件资源代价 | 256 PE · 16 端口/块 | 512 PE · 32 端口/块 | **2.0× PE 与 2.0× Tile 端口** | RTL 架构参数（面积/功耗待 12 nm） |
| 12 nm 时序 / 面积 / 功耗 | 受阻（缺 12 nm PDK） | 受阻（缺 12 nm PDK） | 未测（单口下 512 PE 能效劣于 256 PE） | 缺失（P1/P2 受阻） |

### 256 PE 适用范围、512 PE 取舍与双口收益边界

1. **锁定 256 PE 为单核产品主线**：256 PE 满载需 32 B/拍输入，与现行单口 256-bit LSU 精确匹配；端到端三款真实 INT8 视觉模型均在默认 4 KiB 栈、0 ITCM 溢出下 100% 精确通过。
2. **暂缓单口 512 PE，留作 M2 架构演进候选**：同固件实测仅提速 **1.003×–1.005×**，代价为 2× PE 与 2× Tile 端口。释放 512 PE 必须同步升级 **64 B/拍核内供数**（双口 256-bit DTCM + 双向量加载管线，或 512-bit LSU）并评估突破三发射（`DISPATCH3` 理论上限 ≤ 75%）的派发宽度。
3. **双口写回收益单列（解析上限，未实测）**：在单口 32 B/拍 DTCM 下将 64³ 拆为 2-tile 交替写回会因矩阵 B 重载叠加读写争用而**净退化**（+11.5 至 +290.3 拍）；即使假设免费独立写回双口，预排 A 理论上限仅省 4.8%–8.5%。现阶段优先采用已实测验证的跨面板 **DMA 双缓冲**（MobileNetV1 1×1 实测节省 2.79% 并验证写回与 PE 并行）。

### 单核核心瓶颈清单

- **单口 256-bit LSU 天花板**：锁死 512 PE 单核收益并阻断片内交替写回。
- **行序 A 8 B 分段读惩罚**：占行序与预排 A 差距（511 拍 INT8 / 897 拍 BF16）的 75%–86%，须依赖上游离线预排或布局传播。
- **64³ 端到端写回占比**：预排 A 融合 INT8 写回占固件总拍 57.97%（`z2r` 73.60%），`write_k_overlap = 0`。
- **对齐 256-bit LSU 加载响应转发路径 1 GHz 时序裕量**：周期仿真收益显著，须在 12 nm 布局布线后多角 STA（及过渡期非商业 PDK 摸底）中重点核查。
- **编译器自动 DMA 降级（`LowerDTCMCopies`）**：驱动与双缓冲已验通，编译器自动发射列为后续优化项。

[English ↗](../../en/product/coreintnpu_evaluation.md#eval-j2-comparison)

<a id="eval-hardware" name="eval-hardware"></a>

## 硬件与供数

| 检查项 | M1-Sim 签核实测结果（`473701ba` / `d9e7b8f`） | 限制与后续动作 |
|---|---|---|
| 阵列与译码（H1） | 64 / 256 / 512 PE 独立阵列均 **30/30 通过**（含 `ROD` 溢出修复与纯整数 RVBNA 参考 52/52 测试）；256 PE 与 512 PE 整核 **38/38（19 RTL + 19 MPACT）** 全部通过且 100% 二进制兼容 | 512 PE 整核受单口 LSU 限制，暂缓作为单口产品线 |
| 持续吞吐（H2） | 256 PE 64³ 预排 A 达 **BF16 604 ≤ 640 拍（84.77%）**、**INT8 317 ≤ 320 拍（80.76%）**；行序 A 为 1,501 拍（34.11%）与 828 拍（30.92%） | 行序与预排差距 75%–86% 来自 8 B 分段读；12 nm 1 GHz 需重点核查 LSU 转发路径 |
| 存储、DMA 与 AXI（H3） | `read8` 稳态达 **28.444 B/拍**，`copy8` 读写混合达 25.692 B/拍；**26/26 DMA**（含无响应挂起恢复、MobileNetV1 双缓冲节省 2.79%）+ **21/21 AXI** 延迟扫描全过；`TransposeBuffer` 位宽告警清零 | 同步复位边界已记录；512 PE 所需 64 B/拍双口未实现 |
| 编译器（C1 / C1-Q） | 1,024/1,024（VLEN=128/256 各 512）GEMM 全扫零差异；224/224 必选矩阵正例匹配；逐通道 INT8 Q31 双舍入融合、4 KiB 默认栈 DTCM 自动提升与 YOLOv8n LUT/转置/双输出行循环全部合并，**30/30 变换单测通过** | `CoreIntNPULowerDTCMCopies` 自动 DMA 发射列为后续优化项 |

**输入带宽与派发边界**　以 BF16、2×2 累加网格、TE=32、tk=2 为例，每步读入 512 B、计算 16,384 FLOP（32 FLOP/B）；256 PE 需 32 B/拍，512 PE 需 64 B/拍。三发射（`DISPATCH3`）对 512 PE 的持续派发上限 ≤ 75%。参见[理论峰值与带宽](coreintnpu_product.md#spec-peak)。

[English ↗](../../en/product/coreintnpu_evaluation.md#eval-hardware)

<a id="eval-process" name="eval-process"></a>

## 工艺证据与非商业代理边界

- **12 nm 商业签核状态（P1/P2 受阻）**：未插桩 256 PE 签核顶层 `VmeCoreMiniAxi.sv`（`473701ba`）与多角 STA/面积/功耗审计脚本已就绪，但仍缺 12 nm 商业标准单元库、SRAM Compiler、PVT/RC 角、商业 EDA 与批准上限，**A–D 物理实现仍为受阻，不对外声明任何 12 nm 时钟、面积或功耗达标**。
- **非商业 PDK 代理方案边界**：商业 12 nm 与 7 nm PDK 均受晶圆厂 NDA 保护，无公开免费版本。硬件仓库已提供 [OpenROAD ORFS + ASAP7 7.5T 综合配置](https://github.com/CoreIntuition/CoreIntNPU/blob/473701ba8e0e71526ffcdf84e1aecc19d0b9e4ab/synthesis/rvv_core_mini/asap7/config.mk) 与 [VME 功耗激励脚本](https://github.com/CoreIntuition/CoreIntNPU/blob/473701ba8e0e71526ffcdf84e1aecc19d0b9e4ab/tests/cocotb/vme_test/vme_power_bench.py)。在 12 nm 商业 PDK 到位前，基于 ASAP7 + FakeRAM + OpenSTA 得到的 256 PE / 512 PE 数据仅用于**相对面积/功耗/关键路径摸底（Proxy / Non-Signoff）**，不可外推或替代 12 nm 签核。

[English ↗](../../en/product/coreintnpu_evaluation.md#eval-process)

<a id="eval-activation" name="eval-activation"></a>

## 激活算子

**C2 已签核关闭（20/20 ACT-P0 全部通过）。** 覆盖 ReLU、ReLU6、Clamp、Sigmoid、SiLU、GELU、Tanh、Erf、Exp、Softmax 共 10 类 × INT8 / BF16 全部 20 项 P0 基础组合：

- **INT8 10/10 零误差**：含 33 元素短尾与背靠背量化参数切换；YOLOv8n 57 组 SiLU 256 项 `tosa.table` LUT 已在 256 PE 编译器行循环内全量融合且 0 ITCM 溢出。
- **BF16 10/10 通过**：含 `GELU-bf16` ≤ 1 ULP 正式签核与独立 BF16 Sigmoid（3 ULP）/ Softmax（4 ULP）对照。

[English ↗](../../en/product/coreintnpu_evaluation.md#eval-activation)

<a id="eval-models" name="eval-models"></a>

## 模型与量化

**J1 已按开源许可数据集口径签核关闭（`passed_open_datasets`）。** 三款真实 INT8 模型均在 256 PE、**默认 4 KiB 栈、0 ITCM 溢出**下完成端到端编译与 256-bit MPACT 逐张量验证（校准集与评估集严格互斥）：

| 模型 | 开源验证集 | 256 PE NPU 放置 | FP32 基准 | TFLite REF INT8 | 256 PE MPACT INT8 | 相对 FP32 降幅 | 相对 TFLite 一致性 |
|---|---|---|---:|---:|---:|---:|---|
| **MobileNetV1 0.25×128 INT8** | ImageNetV2（MIT）500 eval / 200 cal | 32/33（97.0%） | Top-1 28.20% | 26.60% | **26.60%** | **1.60 pp**（编译器误差 0.00 pp） | **500/500**（`max_abs_diff = 0`） |
| **YOLOv8n 160×160 INT8**（归一化框） | COCO 2017 val（CC-BY-4.0）500 eval / 100 cal | 86/135（63.7% / **97.2% Op-Bytes**） | mAP@50:95 17.78% / mAP@50 26.27% | 16.50% / 25.16% | **16.50% / 25.16%** | **1.28 / 1.11 pp**（编译器误差 0.00 pp） | **500/500**（**0 / 22,050,000** 差异） |
| **ResNet8 INT8**（MLCommons Tiny） | CIFAR-10 500 test | 13/17（76.5%） | Top-1 89.00% | 88.20% | **88.20%** | **0.80 pp**（编译器误差 0.00 pp） | 500/500 Top-1（500/500 与 64 PE 逐比特一致） |

**仓库内置基线模型文件核对**　下表保留仓库内两份样例模型的 SHA-256 锁定记录（MobileNetV1 dummy 已在 64 PE 21/33、256 PE 800 MHz 29/33 与 256 PE 1 GHz 32/33 通过逐元素回归；YOLOv8n FP32 样例用作图结构参考，真实检测精度由上表 COCO 2017 val 量化导出结果给出）：

| 可复核样例 | 范围与说明 |
|---|---|
| [MobileNetV1 0.25 INT8 dummy](https://github.com/CoreIntuition/CoreIntNPU/blob/473701ba8e0e71526ffcdf84e1aecc19d0b9e4ab/tests/cocotb/tutorial/tfmicro/models/mobilenet_v1_0.25_224_int8_dummy.tflite) · SHA-256 `7ed91e83b0c7892de252109e7dd6045ee2632f25dd80523cbefebabcb86e36d1` | 38 节点（15 Conv2D + 13 Depthwise，融合 ReLU6）；用于 64/256 PE 数值与链路回归 |
| [YOLOv8n-160](https://github.com/CoreIntuition/CoreIntNPU-Compiler/blob/d9e7b8f863bf033f62aa015b622a7a64abea6bd2/examples/yolo-tflite-aot/yolov8n_160.tflite) · SHA-256 `d4a103289b8d1cc00fb86dea7a9318b60a3d7090e0a4ecabc1af5e80d8624252` | 254 节点（64 Conv2D + 57 SiLU）；FP32 图导入样例，INT8 端到端实测见上表 |

- **未覆盖范围**：轻量 BF16 Transformer 编码器整图（序列长、KV 缓存与外存流量）尚未实测，留待后续专项评估。

[English ↗](../../en/product/coreintnpu_evaluation.md#eval-models)

<a id="eval-simulator" name="eval-simulator"></a>

## 模拟器基线

[CoreIntNPU-MPACT](https://github.com/CoreIntuition/CoreIntNPU-MPACT/blob/ab9ee9a1f2695f6267e4ebd22a1c65942bf390fb/README.md) 已扩展至 VLEN=256 并完成 Zvt v0.5 ISA、38/38 整核协同验证与 1,500 帧真实 INT8 模型验证。

下表保留编译器仓库[六项 VLEN=128 示例](https://github.com/CoreIntuition/CoreIntNPU-Compiler/blob/d9e7b8f863bf033f62aa015b622a7a64abea6bd2/tests/examples/CMakeLists.txt)的回归基线 JSON（仅用于同版本回归，严禁按 800 MHz / 1 GHz 换算为芯片延迟）：

| 用例与原始记录 | MPACT 总计数 | DDR 读字节 | DDR 写字节 |
|---|---:|---:|---:|
| [ToyADMOS · JAX](https://github.com/CoreIntuition/CoreIntNPU-Compiler/blob/d9e7b8f863bf033f62aa015b622a7a64abea6bd2/tests/examples/anomaly_detection_test.baseline.json) | 44,418 | 1,105,088 | 6,688 |
| [KWS · JAX](https://github.com/CoreIntuition/CoreIntNPU-Compiler/blob/d9e7b8f863bf033f62aa015b622a7a64abea6bd2/tests/examples/keyword_spotting_test.baseline.json) | 247,060 | 4,189,728 | 288,304 |
| [MobileNetV1 · JAX](https://github.com/CoreIntuition/CoreIntNPU-Compiler/blob/d9e7b8f863bf033f62aa015b622a7a64abea6bd2/tests/examples/mobilenetv1_test.baseline.json) | 1,109,994 | 13,247,904 | 1,651,616 |
| [MobileNetV1 · TFLite INT8](https://github.com/CoreIntuition/CoreIntNPU-Compiler/blob/d9e7b8f863bf033f62aa015b622a7a64abea6bd2/tests/examples/mobilenetv1_tflite_test.baseline.json) | 2,161,790 | 3,912,307 | 803,988 |
| [Person Detection · JAX](https://github.com/CoreIntuition/CoreIntNPU-Compiler/blob/d9e7b8f863bf033f62aa015b622a7a64abea6bd2/tests/examples/person_detection_test.baseline.json) | 676,293 | 8,199,680 | 927,240 |
| [ResNet8 CIFAR-10 · JAX](https://github.com/CoreIntuition/CoreIntNPU-Compiler/blob/d9e7b8f863bf033f62aa015b622a7a64abea6bd2/tests/examples/resnet8_cifar10_test.baseline.json) | 318,356 | 5,534,976 | 344,360 |

以下为 256 PE 混合执行在 **x86_64 主机 + 256-bit MPACT 软件仿真**上的实测主机耗时（**仅反映主机仿真速度，严禁换算为 800 MHz / 1 GHz 芯片延迟**）：

| 真实模型（256 PE 混合执行） | 主机平台与执行模式 | 主机 P50（ms） | 主机 P95（ms） | 单路仿真吞吐（FPS） |
|---|---|---:|---:|---:|
| MobileNetV1 0.25×128 INT8（500 帧） | x86_64 `local-sync` + 256-bit MPACT | 72.97 | 74.93 | 13.58 |
| YOLOv8n 160×160 INT8（2 预热 + 10 连续帧） | x86_64 `local-task` + 256-bit MPACT | 1,316.16 | 1,330.76 | 0.76 |

[English ↗](../../en/product/coreintnpu_evaluation.md#eval-simulator)

<a id="eval-reproduce" name="eval-reproduce"></a>

## 复核版本与测试

| 仓库 | M1-Sim 锁定提交（`main`） | 范围与验证状态 |
|---|---|---|
| [CoreIntNPU](https://github.com/CoreIntuition/CoreIntNPU/blob/473701ba8e0e71526ffcdf84e1aecc19d0b9e4ab/README.md) | `473701ba` | 256/512 PE Zvt v0.5 RTL、LSU 转发、DMA/AXI、30/30 阵列 + 38/38 整核 |
| [CoreIntNPU-Compiler](https://github.com/CoreIntuition/CoreIntNPU-Compiler/blob/d9e7b8f863bf033f62aa015b622a7a64abea6bd2/README.md) | `d9e7b8f` | 1,024/1,024 GEMM、20/20 激活、4 KiB 栈 DTCM 提升、YOLOv8n LUT/转置降级、30/30 变换单测 |
| [CoreIntNPU-MPACT](https://github.com/CoreIntuition/CoreIntNPU-MPACT/blob/ab9ee9a1f2695f6267e4ebd22a1c65942bf390fb/README.md) | `ab9ee9a` | VLEN=128/256 Zvt v0.5 功能仿真与协同验证 |

在编译器仓库配置 `dev` 构建后，可用下列 CTest 筛选核对变换、激活与示例清单（将 `-N` 替换为 `--output-on-failure --no-tests=error` 可执行完整测试）：

```bash
ctest --preset dev -N -R '^tests/transforms/(approximate_math|raise_apply_scale|matrix_codegen)'
ctest --preset dev -N -R '^tests/models/(linalg|stablehlo)/(matmul_bias_relu_trunc_i8|logistic_.*bf16|softmax_bf16|tanh_.*bf16|erf_bf16|clamp_.*bf16)'
ctest --preset dev -N -R '^tests/models/linalg/exp_bf16_'
ctest --preset dev -N -R '^tests/models/stablehlo/exponential_rank[0-9]+_bf16_'
ctest --preset dev -N -R '^tests/examples/'
```

12 nm 商业工艺综合、布局布线后多角 STA、面积与功耗签核仍处于受阻状态（`P1/P2`），待商业 PDK 与 SRAM 宏到位后另发物理增补版。

[English ↗](../../en/product/coreintnpu_evaluation.md#eval-reproduce)
