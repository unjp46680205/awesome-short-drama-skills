# LocAvatar 本地实时数字人（Vidu S3 / H3 双引擎）

- 来源帖：https://x.com/haoge6699/status/2134328656340386056（@haoge6699 陈小浩，2026-12-20）
- 仓库：https://github.com/locraftapp/locavatar ；官网：https://locraft.app/en/locavatar/
- 核查日期：2026-12-20

## 是什么

本地实时 AI 数字人方案：一张照片生成能说话、带表情的数字人，接大模型做实时对话，主打数字人直播带货/口播/客服，全本地不按时长收费。原生 C++20/CUDA 引擎，四块功能：S3 Avatar（Vidu S3）、H3 Avatar（SenseNova-Realita H3）、WearAct 虚拟试穿、Loxi-Edit 角色替换。HF 模型包：vidu-s3-avatar-mini-int4、h3-realtime、wearact-480p-fp8、loxi-edit-fp8。本地链路组件含 Silero VAD、SenseVoice-Small、MOSS-TTS-Nano（零样本声音克隆）、Qwen3-VL-32B 等。

仓库数据（2026-12-20）：310★、67 forks、93 commits，最近提交 2026-12-18，活跃。

## 核查结论

- ✅ 项目真实、活跃；帖文性能数字与 README/官网一致（厂商自述，未独立实测）：RTX 5090 上 Vidu S3 40.66 fps（1.69 倍实时）；RTX 4090 约 24.57 fps；试穿 35.5 fps（10.7 GiB VRAM）；角色替换 24.5 fps（11.5 GiB）。
- ⚠️ 平台支持有夸大：仓库简介写支持 Linux/Windows/macOS，但 README 与官网正文写明现行版本只有 Linux (CUDA)，Windows/macOS 桌面应用是「即将推出/计划中」。
- ⚠️ 授权不是宽松开源：权重走 Vidu S3 与 MiniMax H3 的 Community License（社区许可，含用途限制），上游组件才是 Apache-2.0/MIT。商用前必须细看两份社区许可。
- ⚠️ 硬件门槛：单张 NVIDIA GPU（CUDA），实时档实际要 4090/5090 级；用户现有机器（M3 Mac、M4 Mac mini、Windows PC 显卡未明）没有 NVIDIA 卡，跑不了——与 24GB+ VRAM 桌面机计划相关。

## 状态

已存档，未安装。与已研究过的 OpenHer（云 API + 本地渲染需 4090/5090）、LiveTalking（仅存档）同属数字人方向；区别是这家是全本地 C++ 引擎、双模型（Vidu S3 + H3）路线。
