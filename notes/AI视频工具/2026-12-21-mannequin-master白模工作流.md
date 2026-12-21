# mannequin-master 白模动作母版工作流（DASungta/mannequin-master）

来源：作者 @dasungta_zhang 的 X 帖（2026-12-20 两帖）；2026-12-20 核查仓库、2026-12-21 用户确认设备可行性后存档。未安装、未运行。

## 是什么

把电影／视频片段做成红白模绿幕动作母版的 agent skill + 本地脚本：保留原片的动作、走位、节奏和剪切，剥掉演员肖像、服装和场景。产出 4 种文件：`*_reference.mp4`、`*_greenscreen.mp4`、`*_motion.mp4`、`*_mocap.mp4`。

## 核查结果（2026-12-20，对照仓库原文）

- 仓库：https://github.com/DASungta/mannequin-master ，MIT，2026-12-10 建仓（核查时 160 星，作者帖时 109 星）。
- 本地脚本（ffmpeg/OpenCV/YOLO/RVM）：镜头切分、只糊头的去肖像、QA 检查图、红白整镜对调修复、拼接、音频合成。依赖 ffmpeg/ffprobe 6.0+、bash 3.2+、Python 3.9+（GPU 脚本需 PyTorch+numpy+opencv）。
- 生成段不在本地：走视频参考生成平台适配器，已跑通 YouArt MAGI-2（1080p）与 MiniMax H3（768p）——H3 正是用户 SpicyAPI 在用的路线。
- 作者自设边界：电影源仅限个人／非商用；平台以版权拦截时不要伪装来源。

## 设备可行性（2026-12-21 核）

- 本地脚本段：CPU 可跑（比 CUDA 慢约一个数量级），用户的 M3 Mac / M4 mini 可全程跑短片；Windows 电脑有 N 卡会快很多，非必需。
- 生成段：云端 H3，不占本地算力。
- 唯一关闭项：可选 mocap 下游（GVHMR → Blender FBX/BVH）需 NVIDIA GPU 且**仅非商用**，Mac 跑不了。

## 与现有工作的关系

- 与 DirectorDesk 目标（视频转白模）是不同路线：本条产出绿幕母版视频，DirectorDesk 产出可编辑工程。
- 用户 2026-12-21 决定：只存档，不安装；等用户发视频点名时再用它试。
