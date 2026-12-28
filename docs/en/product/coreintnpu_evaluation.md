# CoreInt-Lite evaluation notes

[中文](../../zh/product/coreintnpu_evaluation.md) · v0.3.0-m1-sim · 2026-12-28

- [J2 single-core comparison and architecture verdict](#eval-j2-comparison)
- [Hardware and data supply](#eval-hardware)
- [Process evidence and non-commercial proxy boundary](#eval-process)
- [Activation operators](#eval-activation)
- [Models and quantization](#eval-models)
- [Simulator baseline](#eval-simulator)
- [Reproducing the review](#eval-reproduce)

**M1-Sim phased sign-off notice (2026-12-28).** At the locked three-repository commits (`CoreIntNPU@473701ba`, `CoreIntNPU-Compiler@d9e7b8f`, `CoreIntNPU-MPACT@ab9ee9a`), **10 of 11 M1 single-core subtasks are signed off on simulation and software stack** (`H1`, `H2`, `H3`, `C1`, `C1-Q`, `C2`, `J1`, and `J2` M1-Sim phased review), locking **256 PE** as the single-core main line and deferring single-port 512 PE. **The sole external blocker is `P1/P2` (missing commercial 12 nm PDK, SRAM macros, and sign-off STA/power).** Full physical+system sign-off across workpoints A–D remains **0/4**; this page strictly reports **M1-Sim staged evaluation findings** and makes no 12 nm silicon frequency, area, power, or chip latency claim.

<a id="eval-j2-comparison" name="eval-j2-comparison"></a>

## J2 single-core comparison and architecture verdict

### Iso-frequency, iso-capacity, iso-bandwidth comparison (C vs A, D vs B)

Fixed configuration: `VLEN=256`, `TE=32`, `DISPATCH3`, 8 KiB ITCM, 32 KiB DTCM, single-port 256-bit LSU (32 B/cycle peak, 28.444 B/cycle measured), and single 256-bit AXI external port:

| Metric | 256 PE (Points A / B) | 512 PE (Points C / D, single-port) | C/A & D/B delta / ratio | Evidence tier |
|---|---:|---:|---|---|
| Isolated array 64³ ideal-supply K cycles (INT8 / BF16) | 256 / 512 (final write 265 / 521) | 128 / 256 (final write 137 / 265) | 2.00× (ideal supply ceiling) | Isolated array RTL (30/30 pass) |
| Full-core 64³ prepacked-A `i8-packed-local` total cycles | 1,484 (K=317, **80.76%** ≤ 320) | 1,477 | **1.005× (−7 cycles)** | Full-core RTL (identical ELF, bit-exact) |
| Full-core 64³ prepacked-A `bf16-packed-stack` total cycles | 2,270 (K=604, **84.77%** ≤ 640) | 2,263 | **1.003× (−7 cycles)** | Full-core RTL (identical ELF, bit-exact) |
| Full-core 64³ row-major A (INT8 / BF16) total cycles | 2,000 / 3,172 (K=828 / 1,501) | 1,992 / 3,164 | **1.004× / 1.003× (−8 cycles)** | Full-core RTL (identical ELF) |
| 19-test full-core ISA / GEMM / fused-op suite | 19/19 pass | 19/19 pass (100% binary-compatible) | 1.000×–1.013× | Full-core RTL + MPACT |
| Hardware resource cost | 256 PE · 16 ports/block | 512 PE · 32 ports/block | **2.0× PEs and 2.0× tile ports** | RTL architecture (12 nm area/power pending) |
| 12 nm timing / area / power | Blocked (no 12 nm PDK) | Blocked (no 12 nm PDK) | Unmeasured (single-port 512 PE efficiency strictly worse than 256 PE) | Missing (P1/P2 blocked) |

### 256-PE applicability, 512-PE trade-off, and dual-port boundary

1. **Lock 256 PE as the single-core product main line**: 256 PE matches the 32 B/cycle single-port 256-bit LSU supply ceiling and passes all three real INT8 vision models with default 4 KiB stack and 0 ITCM overflows.
2. **Defer single-port 512 PE; retain as an M2 architectural option only with 64 B/cycle supply**: Full-core single-port speedup is only **1.003×–1.005×** at 2× PE and 2× tile-port cost. Unlocking 512 PE requires **64 B/cycle local supply** (dual-port 256-bit DTCM + dual vector load pipes, or 512-bit LSU) plus wider issue beyond `DISPATCH3` (capped at ≤ 75% sustained dispatch).
3. **Dual-port writeback gain listed separately (analytical ceiling, unmeasured)**: Splitting 64³ into 2-tile alternating writeback on the current single-port 32 B/cycle DTCM causes a **net slowdown** (+11.5 to +290.3 cycles) due to B reload plus read/write port contention; even assuming a free dedicated writeback port, prepacked-A ceiling gain is only 4.8%–8.5%. Cross-panel **DMA double buffering** (measured −2.79% on MobileNetV1 1×1 with concurrent PE/writeback activity) is the preferred overlap path for 256 PE.

### Single-core bottleneck register

- **Single-port 256-bit LSU ceiling**: Caps 512-PE full-core scaling to 1.003×–1.005× and prevents intra-GEMM alternating writeback.
- **Row-major A 8 B segmented-load penalty**: Accounts for 75%–86% of the 511-cycle (INT8) / 897-cycle (BF16) gap vs prepacked-A; requires upstream layout propagation or offline prepacking.
- **64³ end-to-end writeback share**: Fused INT8 writeback accounts for 57.97% of firmware cycles (`z2r` 73.60%) with `write_k_overlap = 0`.
- **Aligned 256-bit LSU load-response forwarding path at 1 GHz**: Delivers strong cycle-level gains and must be prioritized in 12 nm post-route STA (and interim non-commercial PDK proxy checks).
- **Automatic compiler DMA lowering (`LowerDTCMCopies`)**: Driver and double buffering are verified; automated compiler emission remains a follow-on optimization.

[中文 ↗](../../zh/product/coreintnpu_evaluation.md#eval-j2-comparison)

<a id="eval-hardware" name="eval-hardware"></a>

## Hardware and data supply

| Area | M1-Sim signed-off evidence (`473701ba` / `d9e7b8f`) | Limits and next steps |
|---|---|---|
| Array & decode (H1) | 64 / 256 / 512 PE isolated arrays **30/30 pass** (including `ROD` overflow fix and pure-integer RVBNA reference 52/52 tests); 256 PE & 512 PE full-core **38/38 (19 RTL + 19 MPACT)** pass with 100% binary compatibility | Single-port 512 PE deferred due to LSU bandwidth bottleneck |
| Sustained throughput (H2) | 256 PE 64³ prepacked-A reaches **BF16 604 ≤ 640 cycles (84.77%)** and **INT8 317 ≤ 320 cycles (80.76%)**; row-major A is 1,501 (34.11%) and 828 cycles (30.92%) | 75%–86% of row-major gap is 8 B segmented loads; check LSU forwarding path at 1 GHz in 12 nm STA |
| Memory, DMA & AXI (H3) | `read8` reaches **28.444 B/cycle**, `copy8` reaches 25.692 B/cycle; **26/26 DMA** (including hang recovery & MobileNetV1 double-buffering −2.79%) + **21/21 AXI** latency sweeps pass; `TransposeBuffer` width warnings cleared | Sync-reset boundary documented; 64 B/cycle dual-port for 512 PE not implemented |
| Compiler (C1 / C1-Q) | 1,024/1,024 (512 each at VLEN=128/256) GEMM sweeps exact; 224/224 mandatory matrix shapes matched; per-channel INT8 Q31 double-round fusion, default 4 KiB stack DTCM promotion, and YOLOv8n LUT/transposed/dual-sink epilogue rolling merged (**30/30 transform unit tests pass**) | Automated DMA emission in `CoreIntNPULowerDTCMCopies` tracked as follow-on optimization |

**Local input and dispatch bounds.** A BF16 2×2 accumulator grid with TE=32 and tk=2 consumes 512 B per step for 16,384 FLOP (32 FLOP/B), requiring 32 B/cycle for 256 PE and 64 B/cycle for 512 PE. Three-wide issue (`DISPATCH3`) caps sustained 512-PE dispatch at ≤ 75%. See [theoretical peaks and bandwidth](coreintnpu_product.md#spec-peak).

[中文 ↗](../../zh/product/coreintnpu_evaluation.md#eval-hardware)

<a id="eval-process" name="eval-process"></a>

## Process evidence and non-commercial proxy boundary

- **12 nm commercial sign-off status (P1/P2 blocked)**: Uninstrumented 256-PE `VmeCoreMiniAxi.sv` (`473701ba`) and automated multi-corner STA/area/power audit tooling are ready, but licensed 12 nm stdcell libraries, SRAM compilers, PVT/RC corners, commercial EDA tools, and approved limits are missing. **Points A–D remain blocked on physical sign-off; no 12 nm frequency, area, or power claim is made.**
- **Non-commercial PDK proxy boundary**: Neither commercial 12 nm nor commercial 7 nm PDKs are publicly available without foundry NDA/licensing. The hardware repository provides an [OpenROAD ORFS + ASAP7 7.5T synthesis config](https://github.com/CoreIntuition/CoreIntNPU/blob/473701ba8e0e71526ffcdf84e1aecc19d0b9e4ab/synthesis/rvv_core_mini/asap7/config.mk) and [VME power activity bench](https://github.com/CoreIntuition/CoreIntNPU/blob/473701ba8e0e71526ffcdf84e1aecc19d0b9e4ab/tests/cocotb/vme_test/vme_power_bench.py). Prior to 12 nm PDK delivery, ASAP7 + FakeRAM + OpenSTA results on 256/512 PE serve strictly for **relative area, relative power, and critical-path visibility (Proxy / Non-Signoff)** and must not be extrapolated to or substituted for 12 nm sign-off.

[中文 ↗](../../zh/product/coreintnpu_evaluation.md#eval-process)

<a id="eval-activation" name="eval-activation"></a>

## Activation operators

**C2 is signed off (`20/20` ACT-P0 passing)** across ReLU, ReLU6, Clamp, Sigmoid, SiLU, GELU, Tanh, Erf, Exp, and Softmax in both INT8 and BF16:

- **INT8 10/10 exact**: Includes 33-element tails and back-to-back quantization parameter switches; all 57 YOLOv8n SiLU 256-entry `tosa.table` LUTs fuse cleanly into 256-PE row loops with 0 ITCM overflows.
- **BF16 10/10 pass**: Includes approved `GELU-bf16` ≤ 1 ULP tolerance plus standalone BF16 Sigmoid (3 ULP) and Softmax (4 ULP) baselines.

[中文 ↗](../../zh/product/coreintnpu_evaluation.md#eval-activation)

<a id="eval-models" name="eval-models"></a>

## Models and quantization

**J1 is signed off under the open-license dataset contract (`passed_open_datasets`).** All three real INT8 models compile with **default 4 KiB stack and 0 ITCM overflows** and match `TFLite BUILTIN_REF` element-by-element on 256-bit MPACT (strictly disjoint calibration and evaluation splits):

| Model | Open-license dataset | 256-PE NPU placement | FP32 baseline | TFLite REF INT8 | 256-PE MPACT INT8 | Drop vs FP32 | Parity vs TFLite |
|---|---|---|---:|---:|---:|---:|---|
| **MobileNetV1 0.25×128 INT8** | ImageNetV2 (MIT), 500 eval / 200 cal | 32/33 (97.0%) | Top-1 28.20% | 26.60% | **26.60%** | **1.60 pp** (0.00 pp compiler err) | **500/500** (`max_abs_diff = 0`) |
| **YOLOv8n 160×160 INT8** (norm boxes) | COCO 2017 val (CC-BY-4.0), 500 eval / 100 cal | 86/135 (63.7% / **97.2% Op-Bytes**) | mAP@50:95 17.78% / mAP@50 26.27% | 16.50% / 25.16% | **16.50% / 25.16%** | **1.28 / 1.11 pp** (0.00 pp compiler err) | **500/500** (**0 / 22,050,000** diff) |
| **ResNet8 INT8** (MLCommons Tiny) | CIFAR-10, 500 test | 13/17 (76.5%) | Top-1 89.00% | 88.20% | **88.20%** | **0.80 pp** (0.00 pp compiler err) | 500/500 Top-1 (500/500 exact vs 64 PE) |

**In-repo baseline model file check.** The table below retains the SHA-256 locks for the two checked-in repository samples (MobileNetV1 dummy passes element-exact regression across 64 PE 21/33, 256 PE 800 MHz 29/33, and 256 PE 1 GHz 32/33; YOLOv8n FP32 serves as the graph-import reference while real detection accuracy is reported above on COCO 2017 val):

| Sample and SHA-256 | Scope and status |
|---|---|
| [MobileNetV1 0.25 INT8 dummy](https://github.com/CoreIntuition/CoreIntNPU/blob/473701ba8e0e71526ffcdf84e1aecc19d0b9e4ab/tests/cocotb/tutorial/tfmicro/models/mobilenet_v1_0.25_224_int8_dummy.tflite) · `7ed91e83b0c7892de252109e7dd6045ee2632f25dd80523cbefebabcb86e36d1` | 38 nodes (15 Conv2D + 13 depthwise with fused ReLU6); 64/256-PE pipeline and numerical regression |
| [YOLOv8n-160](https://github.com/CoreIntuition/CoreIntNPU-Compiler/blob/d9e7b8f863bf033f62aa015b622a7a64abea6bd2/examples/yolo-tflite-aot/yolov8n_160.tflite) · `d4a103289b8d1cc00fb86dea7a9318b60a3d7090e0a4ecabc1af5e80d8624252` | 254 nodes (64 Conv2D + 57 SiLU); FP32 graph-import reference, with full INT8 accuracy above |

- **Out of current scope**: Full-graph BF16 Transformer encoder evaluation (sequence length, KV cache, external memory traffic) remains deferred to follow-on work.

[中文 ↗](../../zh/product/coreintnpu_evaluation.md#eval-models)

<a id="eval-simulator" name="eval-simulator"></a>

## Simulator baseline

[CoreIntNPU-MPACT](https://github.com/CoreIntuition/CoreIntNPU-MPACT/blob/ab9ee9a1f2695f6267e4ebd22a1c65942bf390fb/README.md) is extended to VLEN=256 and verified across the full Zvt v0.5 ISA, 38/38 full-core RTL checks, and 1,500 frames of real-model INT8 execution.

The table below retains the regression baseline JSONs for the [six VLEN=128 compiler examples](https://github.com/CoreIntuition/CoreIntNPU-Compiler/blob/d9e7b8f863bf033f62aa015b622a7a64abea6bd2/tests/examples/CMakeLists.txt) (for same-version regression only; do not convert to 800 MHz / 1 GHz chip latency):

| Example and baseline | MPACT total | DDR read bytes | DDR write bytes |
|---|---:|---:|---:|
| [ToyADMOS · JAX](https://github.com/CoreIntuition/CoreIntNPU-Compiler/blob/d9e7b8f863bf033f62aa015b622a7a64abea6bd2/tests/examples/anomaly_detection_test.baseline.json) | 44,418 | 1,105,088 | 6,688 |
| [KWS · JAX](https://github.com/CoreIntuition/CoreIntNPU-Compiler/blob/d9e7b8f863bf033f62aa015b622a7a64abea6bd2/tests/examples/keyword_spotting_test.baseline.json) | 247,060 | 4,189,728 | 288,304 |
| [MobileNetV1 · JAX](https://github.com/CoreIntuition/CoreIntNPU-Compiler/blob/d9e7b8f863bf033f62aa015b622a7a64abea6bd2/tests/examples/mobilenetv1_test.baseline.json) | 1,109,994 | 13,247,904 | 1,651,616 |
| [MobileNetV1 · TFLite INT8](https://github.com/CoreIntuition/CoreIntNPU-Compiler/blob/d9e7b8f863bf033f62aa015b622a7a64abea6bd2/tests/examples/mobilenetv1_tflite_test.baseline.json) | 2,161,790 | 3,912,307 | 803,988 |
| [Person Detection · JAX](https://github.com/CoreIntuition/CoreIntNPU-Compiler/blob/d9e7b8f863bf033f62aa015b622a7a64abea6bd2/tests/examples/person_detection_test.baseline.json) | 676,293 | 8,199,680 | 927,240 |
| [ResNet8 CIFAR-10 · JAX](https://github.com/CoreIntuition/CoreIntNPU-Compiler/blob/d9e7b8f863bf033f62aa015b622a7a64abea6bd2/tests/examples/resnet8_cifar10_test.baseline.json) | 318,356 | 5,534,976 | 344,360 |

Host timings below reflect **x86_64 host + 256-bit MPACT software simulation speed only and must not be converted to 800 MHz / 1 GHz chip latency**:

| Real model (256-PE hybrid execution) | Host platform & mode | Host P50 (ms) | Host P95 (ms) | Single-stream sim FPS |
|---|---|---:|---:|---:|
| MobileNetV1 0.25×128 INT8 (500 frames) | x86_64 `local-sync` + 256-bit MPACT | 72.97 | 74.93 | 13.58 |
| YOLOv8n 160×160 INT8 (2 warmup + 10 timed) | x86_64 `local-task` + 256-bit MPACT | 1,316.16 | 1,330.76 | 0.76 |

[中文 ↗](../../zh/product/coreintnpu_evaluation.md#eval-simulator)

<a id="eval-reproduce" name="eval-reproduce"></a>

## Reproducing the review

| Repository | M1-Sim locked commit (`main`) | Scope & verification status |
|---|---|---|
| [CoreIntNPU](https://github.com/CoreIntuition/CoreIntNPU/blob/473701ba8e0e71526ffcdf84e1aecc19d0b9e4ab/README.md) | `473701ba` | 256/512-PE Zvt v0.5 RTL, LSU forwarding, DMA/AXI, 30/30 array + 38/38 full-core |
| [CoreIntNPU-Compiler](https://github.com/CoreIntuition/CoreIntNPU-Compiler/blob/d9e7b8f863bf033f62aa015b622a7a64abea6bd2/README.md) | `d9e7b8f` | 1,024/1,024 GEMM, 20/20 activations, 4 KiB stack DTCM promotion, YOLOv8n LUT/transposed rolling, 30/30 transform tests |
| [CoreIntNPU-MPACT](https://github.com/CoreIntuition/CoreIntNPU-MPACT/blob/ab9ee9a1f2695f6267e4ebd22a1c65942bf390fb/README.md) | `ab9ee9a` | VLEN=128/256 Zvt v0.5 functional simulation & co-simulation |

After configuring the `dev` build in the compiler repository root, run the following CTest filters to inspect transforms, activations, and examples (replace `-N` with `--output-on-failure --no-tests=error` to execute):

```bash
ctest --preset dev -N -R '^tests/transforms/(approximate_math|raise_apply_scale|matrix_codegen)'
ctest --preset dev -N -R '^tests/models/(linalg|stablehlo)/(matmul_bias_relu_trunc_i8|logistic_.*bf16|softmax_bf16|tanh_.*bf16|erf_bf16|clamp_.*bf16)'
ctest --preset dev -N -R '^tests/models/linalg/exp_bf16_'
ctest --preset dev -N -R '^tests/models/stablehlo/exponential_rank[0-9]+_bf16_'
ctest --preset dev -N -R '^tests/examples/'
```

Commercial 12 nm synthesis, post-route multi-corner STA, area, and power sign-off remain blocked (`P1/P2`) and will be published in a physical addendum once commercial PDK and SRAM macros are available.

[中文 ↗](../../zh/product/coreintnpu_evaluation.md#eval-reproduce)
