# muse-inference：Meta Muse Glimmer 本地推理引擎

来源：@slash1sol 的 X 帖（2026-12-21）；同日核查 GitHub 仓库原文后存档。未安装、未运行。

## 是什么

Meta 官方的本地推理引擎，在自己机器上跑 Muse Glimmer 1.5 30B（多模态理解模型，MoE、约 13B 激活参数）。全本地：无 API key、不上传、无遥测。提供 OpenAI 兼容 HTTP API、Open WebUI 浏览器聊天、Python 客户端，还能给本地编码 agent（Pi/OpenCode 等）当后端。

## 核查结果（2026-12-21，对照仓库原文）

- 仓库：https://github.com/meta-models/muse-inference ，Apache-2.0，575 星 / 49 fork / 14 commits / 4 releases，2026-12-08 创建。
- 模型：Muse Glimmer 1.5 30B（HF）。与 2026-12-20 核查的 @atomic_chat_hq「无审查 GGUF」是同一个基座——那是第三方 abliteration 版，本条是官方引擎。
- 安装：`uv pip install muse-inference` → `muse-inference pull glimmer_1_5` → `muse-inference serve`。
- 系统要求：**macOS 26.2+（Apple 芯片）**，或 Linux + NVIDIA（CUDA 13.2）/ AMD（ROCm 10.0）；Python 3.11+。

## 打折项（帖子口径 vs 实际）

- 「解码任何视频」是夸大：Glimmer 是**理解**模型（看图/看视频回答问题），不生成视频。
- 默认检查点是**纯文本**版；图片需 `--variant metal-int4-text-vision`（Mac）；视频输入需专门的 video-capable MLX 模型文件，不是默认包含。

## 与用户的关系

- M3 Mac（18GB）/ M4 mini 若系统 ≥ macOS 26.2 可装 int4 文本+视觉版；两台机器的 macOS 版本未记录，安装前先确认。
- 潜在用途：本地拆解参考视频（反推提示词、逐镜分析），片子不离开本机。
