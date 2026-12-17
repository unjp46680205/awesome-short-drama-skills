# Noct-Q-Uncensored-Qwen-Image-2.1 — Qwen-Image 破限全模型（INT8，免 LoRA）

- 来源：X 帖 搬砖灿 (@ggboy16888)，2026-12-17 01:45 发帖
  https://x.com/ggboy16888/status/2133241996508623231
- 模型：https://huggingface.co/Noctaluna/Noct-Q-Uncensored-Qwen-Image-2.1
- 保存日期：2026-12-17（用户指示「存倉庫和學習」）

## 核实结果（2026-12-17 经 Hugging Face API 核对，帖子数据基本属实）

- 模型真实存在，公开、非 gated。作者 Noctaluna，2026-09-28 创建，2026-09-30 最后更新。
- 下载 196,991 次 / 喜欢 743（核对时点）。
- 基底：Qwen/Qwen-Image-2.1 的 merge（全模型融合微调），text-to-image，ComfyUI 单文件加载（diffusion-single-file）。
- 仓库文件（共约 14.5GB）：
  - `NoctQ_V4_int8_convrot.safetensors` — **7.26 GB**（最新版，用这个）
  - `NoctQ_V4_workflow.json` — 配套 ComfyUI 工作流
  - `NoctQ_V3_base_int8_convrot.safetensors` — 7.26 GB（旧版）
  - `NoctQ_V3_base_workflow.json`、示例图 3 张、LICENSE / NOTICE
- 许可证：**qwen-research（License: other）— 仅限非商业/研究用途**，与帖子「只限非商业用途」一致。商用不可。
- 帖子说法核对：INT8 权重约 7.3GB ✓（实测 7.26GB）；能力已揉进模型、**不需要再挂 LoRA、无触发词** ✓（全模型路线）；作者标适用显卡 8–12GB（作者标称，未实测）。

## 学到的要点（与 Moss LoRA 对比）

| | Noct-Q（本条） | Moss（2026-12-16 存） |
|---|---|---|
| 形态 | 全模型 merge，能力内建 | LoRA 外挂，需触发词 `Moss_NSFW_Uncensored`、强度 0.8 |
| 基底 | Qwen-Image-2.1 | Qwen-Image（初代） |
| 权重体积 | INT8 7.26GB（V4） | 74.4MB（仅 LoRA 本体） |
| 许可证 | qwen-research，非商业 | Apache 2.0 |
| 门槛 | 作者标 8–12GB 显存 | 需完整基底管线，本地 ComfyUI |

- 共同前提：7.26GB 只是扩散权重，**Qwen 文本编码器 + VAE 要另行配齐**，整套占用远大于 7.3GB；即便如此，INT8 路线仍是目前收藏里对显存要求最低的 Qwen-Image 破限方案（对比 Sulphur-3 视频底模约 40.2GB、H3 AnimateDiff LoRA 需 24GB+）。
- 路线判断：全模型 merge 省去 LoRA 参数调试（触发词/强度），代价是体积大、许可证严（非商业）。M3 Mac 18GB 理论上有机会慢跑 INT8+量化编码器，未实测。
- 状态：**仅存档学习，未下载、未安装**；要用时优先取 V4 权重 + V4 工作流。
