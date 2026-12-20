# GPT-SoVITS 少样本声音克隆（bilibili/GPT-SoVITS）

来源：@munaguovuo 的 X 帖（2026-12-20）推荐；2026-12-21 核查 GitHub 仓库原文后存档。未安装、未运行。

## 是什么

开源少样本语音克隆／TTS 工具（WebUI）：

- **零样本**：5 秒声音样本即可即时合成该音色的任意文本。
- **少样本微调**：1 分钟录音微调，相似度和真实感更好。
- 跨语种推理：英、日、韩、粤、中。
- WebUI 自带工具链：人声伴奏分离（UVR5）、自动切分训练集、ASR、文本标注。

## 核查结果（2026-12-21，对照仓库原文）

- 仓库：https://github.com/bilibili/GPT-SoVITS ，**MIT** 授权，64,812 星 / 6,876 fork / 1,068 commits，2024-01-14 创建，持续更新，现已到 V5。
- 帖子说法纠正：「12 月涨了 6.4 万星」不成立——6.4 万是**总星数**，不是 12 月单月增量。
- 平台：Windows 有整合包；Linux/macOS 用 conda + install.sh。**Apple silicon 是官方测试环境**，但官方注明 Mac 上 GPU 训练质量明显较低、暂用 CPU——Mac 上推理没问题（官方数据 M4 CPU RTF 0.526），微调质量是短板，认真训练更适合 NVIDIA GPU 或 Colab。
- 全本地运行，不上传第三方服务器；无 +86 手机号要求（国内镜像下载渠道是可选项）。

## 与现有工具的关系

- 现行 voice-clone-tts（VoxCPM2）走 OpenBMB 公共 HF demo，录音要上传到公网 demo；GPT-SoVITS 是**全本地**替代，隐私和稳定性都更好，且支持日语——可用于睡前故事第 7 集等参考声音的本地克隆（零样本几秒样本起步，或 1 分钟微调）。
- 与 VoiceStudio（全本地替代，未决）同类；如要装，优先在 M4 Mac mini / M3 Mac 上装推理，微调视质量再决定要不要上 GPU 机器。
