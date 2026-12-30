# CoreInt-Lite 单核 NPU

[English](../en/index.md) · v0.3.0-m1-sim 阶段性评审

**面向边缘视觉与语音推理的 RISC-V NPU IP**。在单核内用 Zvt 执行密集乘加，用 RVV 处理激活、归约和重定标。

[查看产品规格](product/coreintnpu_product.md) · [查看验证依据](product/coreintnpu_evaluation.md)

<a id="home-status" name="home-status"></a>

## 如何选型

M1-Sim 阶段性评审已锁定 **256 PE** 为单核产品主线，**单口 512 PE** 已暂缓（仅在 M2 升级 64 B/拍供数后重评）。两种配置的目标频点（800 MHz / 1 GHz）理论峰值见[理论峰值与带宽](product/coreintnpu_product.md#spec-peak)，12 nm 物理签核（`P1/P2`）仍受阻。

| 状态 | v0.3.0-m1-sim 适用范围 |
|---|---|
| **M1-Sim 评审** | [256 PE 单核](product/coreintnpu_evaluation.md#eval-j2-comparison)通过 19 项 RTL 与 19 项 MPACT 测试。64³ 预排 A 的 K 循环利用率超过 80%。详见[激活容差](product/coreintnpu_evaluation.md#eval-activation)与[模型逐元素对照](product/coreintnpu_evaluation.md#eval-models)。 |
| **暂缓（单口）** | [512 PE 单口配置](product/coreintnpu_evaluation.md#eval-j2-comparison)：单口 32 B/拍下仅提速 1.003×–1.005×，留作 M2 64 B/拍架构候选 |
| **受阻（待 12 nm）** | [12 nm 物理签核（P1/P2）](product/coreintnpu_evaluation.md#eval-process)：缺商业 PDK / SRAM 宏，800 MHz 与 1 GHz 实测时序、面积、功耗均待补齐 |

<a id="home-architecture" name="home-architecture"></a>

## 系统架构

![单核目标架构。蓝色虚线表示主机与 RV32 的控制路径，绿色实线表示外存经 AXI4、DMA 和片上 SRAM 向 RVV 和 Zvt 供数。](../assets/coreint-lite.svg)

RV32 标量核负责任务调度。规划中的数据路径从 AXI4 经 DMA 搬入片上存储，再为 RVV 和矩阵单元供数。核内复用决定了[外部接口的带宽需求](product/coreintnpu_product.md#spec-integration)。

<a id="home-validation" name="home-validation"></a>

## 从模型到验证

先将已量化 TFLite 或 JAX 模型导入 IREE / MLIR，编译为固件。使用 MPACT 核对功能，再用 RTL 统计周期。已完成 [MobileNetV1 / YOLOv8n / ResNet8 INT8](product/coreintnpu_evaluation.md#eval-models) 与 [INT8/BF16 激活](product/coreintnpu_evaluation.md#eval-activation) 端到端验证。

<a id="home-progress" name="home-progress"></a>

## 研发进度

[里程碑](https://github.com/CoreIntuition/CoreIntNPUDocs/milestones) · [M1 单核评估与验证](https://github.com/CoreIntuition/CoreIntNPUDocs/issues/1) · [M2 多核需求调研](https://github.com/CoreIntuition/CoreIntNPUDocs/issues/2)

各仓库的子任务和验证依据汇总在对应的跟踪任务中。

[硬件](https://github.com/CoreIntuition/CoreIntNPU) · [编译器](https://github.com/CoreIntuition/CoreIntNPU-Compiler) · [模拟器](https://github.com/CoreIntuition/CoreIntNPU-MPACT)
