# Google GNM — 开源 3D 数字人头部引擎（GNM Head + Prediction）

- 来源：X 帖子，Berryxia.AI @berryxia，2026-12-21 发帖推广
- 仓库：https://github.com/google/GNM
- 项目页：https://google.github.io （仓库 README 链接）
- 核实日期：2026-12-23（EA9066 直读 GitHub 仓库页核对）

## 是什么

Google 开源的参数化 3D 人体模型生态，第一弹是头部：GNM Head 是高精度统计 3D 头部模型，皮肤、眼球、牙齿、舌头都是独立可控的部件，表情与头姿可单独驱动。配套的 GNM Prediction（感知栈）把一张普通照片或一段单目视频重建成 GNM Head 网格，并可输出 OpenXR 角色用的表情混合形状，接数字人/XR 角色使用。2026-12-21 另发布了 GNM Body（全身+头+手）预览版。

## 核实结果（2026-12-23）

- 仓库真实：google/GNM，2026-03-23 创建，277 commits，2 个 release，未归档，活跃维护中。
- 星数：核实时 **8,135 星、728 forks**。帖子称「总星标冲破 4.4K、登顶 GitHub Trending 榜一连榜 2 天」——4.4K 是发帖当时数字，现已涨到 8.1K，非编造；Trending 榜一无法回溯核实，按帖子说法记录。
- 授权：**Apache License 2.0**，代码与模型资产均可商用，属实——这是它最大的价值点：头部基础资产没有授权门槛。
- 组成：GNM Shape（Head 正式版 + Body 预览，2026-12-21 发布）与 GNM Head Prediction（2026-12-17 发布，单目重建套件）；底层形状模型原生兼容 NumPy、JAX、PyTorch、TensorFlow 四大框架。
- 帖子所称「729 点密集面部追踪、68 个 OpenXR 实时表情混合形状」出自帖子与项目资料，README 确认 Prediction 负责把 RGB 图/单目视频转成 GNM Head 网格并产出 OpenXR 角色，细项数字未逐项复核。

## 设备要求（用户问「我要用什么设备才能用上」）

- 系统：Linux / macOS / Windows 三平台都支持（三平台 CI 均在跑）。
- 环境：**Python 3.12+**（官方以 3.12/3.13 测试），`git clone` 后 `pip install -e ".[all]"` 一行装齐。
- 前置依赖：LLVM（渲染用，macOS 用 Homebrew 装 llvm 并设 DRJIT_LIBLLVM_PATH；Windows 用 conda-forge 的 libllvm-c19 或官方 LLVM 安装器）+ ffmpeg（视频读写）。
- **不需要 NVIDIA 显卡**：渲染走 Mitsuba/Dr.Jit，默认就是 CPU 后端（llvm_ad_rgb）；只有显式指定 RenderDevice.GPU 时才用 NVIDIA CUDA 加速渲染。拟合/推理本身是 JAX 优化流程，CPU 可跑，速度另说。
- 对照用户现有设备：**Mac mini M4 Pro 24GB 最合适**（macOS 原生支持、内存够、常开）；M3 MacBook 18GB 也能装能跑；Windows PC 同样可以。无需为它买显卡。
- 模型检查点可从 Kaggle 拉取（可选依赖 kagglehub）。

## 结论

真实、活跃、Apache 2.0 可商用，已存档备用；未安装。后续若要做数字人/虚拟角色头部资产，这就是目前授权最干净的底座；真要试，先在 Mac mini 上装 Python 3.12 环境跑 Prediction 示例即可。
