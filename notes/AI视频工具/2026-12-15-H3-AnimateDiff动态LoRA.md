# MiniMax H3 AnimateDiff 动态 LoRA（2026-12-15 存，等 24GB+ 显卡机器）

来源：X 帖 https://x.com/SD_Tutorial/status/2132396199655477758 （作者 Stable Diffusion Tutorials @SD_Tutorial）
模型页：https://huggingface.co/kentskooking/MiniMax-H3-AnimateDiff-LoRAs （作者 kentskooking）
源码/重现仓库：https://huggingface.co/kentskooking/MiniMax-H3-AnimateDiff-V2-Source

## 核查结论（EA9066，2026-12-15）

- 把 SD 1.5 时代 AnimateDiff 的超现实变形动态移植到 MiniMax H3：训练目标是只学动态、不学 SD 外观，保留 H3 的真实皮肤质感、光线与相机感，避免蜡感/塑胶感漂移。
- 模型卡 2026-12-13 更新（提交 e07e711），上月下载 4,846 次、37 likes；维护是活的。LoRA 本身 MIT；底模 MiniMax H3 按其 Community License；配套节点包 MIT；ComfyUI GPL-3.0。

## 版本

- V2（主力，768p）：H3_AnimateDiff_V2_768.safetensors，90.3 MiB，672×864，rank 12，100 个注意力模块。三阶段训练（外观吸收器隔离静态外观 → 注意力动态 LoRA → 768p 精修）+ Temporal-Bandpass Loss、Soft-TAP/Partial-RoPE。宣称已修复 V1 的花卉伪影与过度变形；提示过弱时仍可能出现幽灵变形，要用正面提示词引导。
- V1（旧版，512p）：H3_AnimateDiff_V1_512.safetensors，512p 变形更强，但保留较多 SD 梦境/花卉伪影，不建议放大到 768p。
- 另有 V2 512p 中途检查点。

## 用法要点

- 触发词：提示词开头必须 AnimateDiff,（大小写和逗号照写）。
- 提示词写普通写实描述即可，不要加训练用的风格词、不要磨皮/SD 1.5 风格词。
- LoRA 强度 1.0–1.5（I2V/T2V 均可，含 8 步 turbo 与 20 步采样）。
- 必须用作者节点包的 H3 Bypass LoRA Loader（comfyui-minimaxh3-experiments，ComfyUI Manager 可装）：对 INT8 ConvRot / NVFP4 底模检查点，用普通 LoraLoaderModelOnly 直接合并再量化会损失 41%–82% 的 LoRA 信号；Bypass 以 BF16 计算，不动量化权重。
- Sigma 预设：配 H3 Custom Sigmas 时，T2V 先用 Safest（shift 8, denoise 0.85），I2V 用 Safe Surreal（shift 8, 1.0 anchor）；Max Surreal（shift 6, denoise 0.75）可能过度变形。
- 工作流文件（模型页 Files 区）：example_workflow_h3_animatediff_lora.json、H3_Animatediff_V2_Multi-Image_Flow.json、H3_Animatediff_V2_Auto-Prompt.json、V1/V2 512 与 768 INT8/NVFP4 共 7 个。

## 硬件门槛（当前跑不了，等设备）

- 只能本地 ComfyUI：INT8 路线 24GB VRAM 起（默认），NVFP4 路线 40GB+ VRAM。
- 用户当前设备均不满足：EA9066 的 VM 无 GPU，M3 Mac 18GB 无 CUDA/显存不足。与之前停放的 H3 ComfyUI 项目同类，等用户提供 24GB+ 显存机器再试。
- SpicyAPI 路线挂不上：API 只认平台内 LoRA，自训 LoRA 无法经 API 加载。

## 训练复现（备查）
- 训练数据：27 支原始 SD 1.5 AnimateDiff 视频扩增为 81 支（含光度变化版），另 13 支花卉伪影片段作对抗。
- 框架：Ostris ai-toolkit v0.13.43 + MiniMax H3 训练适配器 v3；全部 17 个 V5 进度检查点在 Source 仓库。
