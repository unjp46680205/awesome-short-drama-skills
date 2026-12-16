# Moss — Qwen-Image NSFW 破限 LoRA（2026-12-16 存）

來源：X 帖 https://x.com/0xSWYAM/status/2132909958035595693 （作者 R - HIT @0xSWYAM，2026-12-16 发）
模型页：https://huggingface.co/axiomofmind/Moss-image-nsfw-uncensored-lora （上传者 axiomofmind，2025-12-13 上线，14 commits）

## 是什么
- 给 **Qwen-Image**（图像基底模型）用的 NSFW 破限 LoRA：去掉内容过滤、生成明确成人图，自称保画质、风格控制与提示词遵循。
- 注意：这是**静图** LoRA，不是视频；与 HMNSFW（MiniMax H3 视频 LoRA、走 SpicyAPI）不是一回事，SpicyAPI 挂不了它，只能本地 ComfyUI 跑。

## 核实过的参数（2026-12-16 查 HF 模型卡）
- 触发词：`Moss_NSFW_Uncensored`
- 建议 LoRA 强度：0.8
- 采样：Steps 20、CFG 2.5、Sampler euler、Scheduler simple、分辨率 1024×1024
- 授权：Apache 2.0；免费、公开，浏览免登入（有敏感内容提示页）
- ComfyUI 兼容：Yes；仓库附 workflow JSON（Moss-LoRA-ComfyUI.json）与示例图
- 文件：Moss-NSFW-Uncensored.safetensors 74.4 MB；另有 GGUF 版同为 74.4 MB（模型卡写 70.93 MiB，帖子写 71MB，单位/取整差异）
- 热度：1.24k 喜欢；HF 显示上月下载 70,798（帖子宣称 80K，略有出入）
- 模型卡自带声明：18+ only；不推荐用于非自愿影像、未成年人内容、骚扰剥削

## 使用步骤（模型卡原文流程）
1. 装 Qwen-Image 的 ComfyUI workflow
2. 加 LoRA 节点，加载 Moss-NSFW-Uncensored.safetensors
3. 强度设 0.8
4. 提示词里加触发词 Moss_NSFW_Uncensored
5. 直接生成，无额外设置

## 落地条件 / 注意
- 本地 ComfyUI 专用；Qwen-Image 基底很大，显存吃紧时用 GGUF 量化版。用户现有设备：M3 Mac 18GB 可用量化版慢跑；正经使用等 24GB+ 显存机器（与其它停泊中的 ComfyUI 项目同组）。
- 2026-12-16 仅查证并存档，未下载、未安装、未实测出图效果。
