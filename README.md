# CoreInt-Lite · CoreIntNPU Docs

[产品网站 · Documentation](https://coreintuition.github.io/CoreIntNPUDocs/) · [中文](docs/zh/index.md) · [English](docs/en/index.md)

CoreInt-Lite is a single-core RISC-V NPU design for edge inference. This v0.1 design review covers the 64-PE RTL baseline, the 12 nm 256-PE design target and a 512-PE option under evaluation. The target clocks and theoretical peaks await verification.

CoreInt-Lite 面向边缘推理。v0.1 记录 64 PE 公开 RTL 基线、12 nm 单核 256 PE 设计目标及 512 PE 扩展评估方案。目标频率与理论峰值仍待验证。

| 中文 | English |
|---|---|
| [产品规格](docs/zh/product/coreintnpu_product.md) | [Product specification](docs/en/product/coreintnpu_product.md) |
| [评估与复现](docs/zh/product/coreintnpu_evaluation.md) | [Evaluation and reproduction](docs/en/product/coreintnpu_evaluation.md) |

[里程碑 · Milestones](https://github.com/CoreIntuition/CoreIntNPUDocs/milestones) · [M1 单核验证 · Single core](https://github.com/CoreIntuition/CoreIntNPUDocs/issues/1) · [M2 多核调研 · Multi-core study](https://github.com/CoreIntuition/CoreIntNPUDocs/issues/2)

[Hardware](https://github.com/CoreIntuition/CoreIntNPU) · [Compiler](https://github.com/CoreIntuition/CoreIntNPU-Compiler) · [Simulator](https://github.com/CoreIntuition/CoreIntNPU-MPACT)

## 本地检查

使用 Python 3.12 与包含中文 `Intl.Segmenter` 的 Node.js，建议 Node.js 22 或更新版本。在本目录运行以下命令。

```bash
python3.12 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.lock
zensical build --clean --strict
python prepare_site.py
node check_search.cjs
```

1. `prepare_site.py` 检查源稿与站点内链、静态文件、双语页面和锚点配对、峰值、基线、版本链接、模型哈希及 CTest 命令。它只修改 `site/` 中的生成文件。
2. 脚本将固定 ID 移至标题，同步导航、永久链接及 `search.json`。按 `zensical.toml` 的 `[coreint]` 配置补齐搜索语言、页面语言、描述、Open Graph 和双向 hreflang。根页作为语言选择入口，标记为 `x-default`。
3. `check_search.cjs` 调用构建产物中的搜索工作线程，要求“峰值算力”“激活”和对应英文查询在前五项中命中指定章节。升级 Zensical 时需复核工作线程消息格式和浏览器搜索表现。

`zensical serve` 可预览源稿。检查最终效果时请把处理后的 `site/` 挂载到 `/CoreIntNPUDocs/` 子路径，核对移动端、键盘操作、外链和搜索跳转。

## 内容维护

- 规格和评估按 `docs/{zh,en}/product/` 配对维护，数字、单位、成熟度、证据与限制同步审阅。新增页面时在 `[coreint.descriptions]` 填写对应语言的摘要。
- 在章节标题前独立放置 `<a id="spec-peak" name="spec-peak"></a>`，空一行后写标题。两种语言使用同一标识。跨页使用相对 `.md#片段` 链接，静态资源按源文件位置相对引用 `docs/assets/`。禁止以 `/` 开头的链接。
- 首页使用 [SVG 架构图](docs/assets/coreint-lite.svg)，社交分享使用[对应 PNG](docs/assets/coreint-lite.png)。变更架构时同步更新两份资源和双语替代文字。
- [产品清单](manifests/product-v0.1.yml)为独立评估快照及待补的联合验证输入。请保留 `draft` 和 `release_eligible: false` 直到完成审批。工程构建需另行锁定实际依赖、环境和金标，归档独立的联合报告。

## 站点发布

[Pages 工作流](.github/workflows/docs-pages.yml)在 PR 中执行构建和检查。仅本仓库 `main` 的推送上传 `site/`，部署作业核对分支最新提交后发布本次产物。网站展示设计评估结果，联合 SDK 的适用范围以单独的验证报告为准。
