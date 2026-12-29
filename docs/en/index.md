# CoreInt-Lite single-core NPU

[中文](../zh/index.md) · v0.3.0-m1-sim staged review

**RISC-V NPU IP for edge vision and speech inference.** The Zvt matrix unit handles dense multiply-accumulate operations. RVV handles activations, reductions and requantization.

[Product specification](product/coreintnpu_product.md) · [Evaluation notes](product/coreintnpu_evaluation.md)

<a id="home-status" name="home-status"></a>

## Choosing a configuration

The M1-Sim staged review locks **256 PEs** as the single-core product main line and defers **single-port 512 PEs** (re-evaluated only with 64 B/cycle local supply in M2). Compare [theoretical peak throughput and bandwidth](product/coreintnpu_product.md#spec-peak) by precision and target clock; 12 nm physical sign-off (`P1/P2`) remains blocked.

| Status | Scope in v0.3.0-m1-sim |
|---|---|
| **M1-Sim review** | The [256-PE core](product/coreintnpu_evaluation.md#eval-j2-comparison) passed 19 RTL and 19 MPACT checks. K-loop utilization exceeded 80% on 64³ GEMM with prepacked A. See [activation tolerances](product/coreintnpu_evaluation.md#eval-activation) and [model parity](product/coreintnpu_evaluation.md#eval-models). |
| **Deferred (single-port)** | [512-PE single-port option](product/coreintnpu_evaluation.md#eval-j2-comparison): only 1.003×–1.005× speedup under 32 B/cycle LSU; retained for M2 64 B/cycle study |
| **Blocked (12 nm PDK)** | [12 nm physical sign-off (P1/P2)](product/coreintnpu_evaluation.md#eval-process): missing commercial PDK/SRAM macros; 800 MHz and 1 GHz timing, area, and power remain pending |

<a id="home-architecture" name="home-architecture"></a>

## System architecture

![Single-core design target. Dashed blue lines show host and RV32 control. Solid green lines show the AXI4 and DMA data path between DRAM, SRAM, RVV and Zvt.](../assets/coreint-lite.svg)

The RV32 scalar core schedules work. The proposed data path uses DMA to move data from AXI4 into on-chip memory for RVV and the matrix unit. On-chip reuse determines the [external bandwidth requirement](product/coreintnpu_product.md#spec-integration).

<a id="home-validation" name="home-validation"></a>

## From model to verification

Import a quantized TFLite or JAX model into IREE / MLIR and compile the firmware. Check functional results with MPACT and measure cycles in RTL. End-to-end validation covers [MobileNetV1 / YOLOv8n / ResNet8 INT8](product/coreintnpu_evaluation.md#eval-models) and [INT8/BF16 activations](product/coreintnpu_evaluation.md#eval-activation).

<a id="home-progress" name="home-progress"></a>

## Development progress

[Milestones](https://github.com/CoreIntuition/CoreIntNPUDocs/milestones) · [M1 Single-core verification](https://github.com/CoreIntuition/CoreIntNPUDocs/issues/1) · [M2 Multi-core requirements](https://github.com/CoreIntuition/CoreIntNPUDocs/issues/2)

Each tracking issue links to the engineering tasks and verification evidence across repositories.

[Hardware](https://github.com/CoreIntuition/CoreIntNPU) · [Compiler](https://github.com/CoreIntuition/CoreIntNPU-Compiler) · [Simulator](https://github.com/CoreIntuition/CoreIntNPU-MPACT)
