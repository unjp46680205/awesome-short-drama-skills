# MiniMax H3 成人 LoRA（HMNSFW AIO Sex LoRA V3）

> 记录日期：2026-12-13。用户决定：学习并存仓库。未下载、未运行，等 GPU 设备到位再测。

## 是什么

- 不是「无审查版 MiniMax H3 整模型」，是挂在 MiniMax H3 底模上的成人 LoRA：HMNSFW - AIO Sex LoRA - V3 - Extreme Realism，作者 HearmemanAI。
- 来源：X @SolhawkGo 2026-12-12 帖子推荐；Hugging Face 镜像 Sentinel7/h3（路径 2834417/3446189/README.md），原发布在 CivitAI。
- 训练：近 1000 部成人视频（作者自述），主打极致写实、去 AI 感、动作多样。
- 无触发词（Trigger Words: None）。
- 推荐参数：Sampler Euler，Scheduler Simple/Beta/Normal，Steps 18，Shift 12；可与 Turbo LoRA 共用。
- 作者承认不是 plug-and-play，要自己实验提示词与 LoRA 混合；V2.5 不完美，V3 持续迭代。
- 配套：作者提供免费 ComfyUI 工作流、Runpod 模板与教程（hearmemanai.com / Discord）。

## 运行条件与我们的现状

- 需要 ComfyUI + MiniMax H3 底模 + NVIDIA 显卡。帖子称 8–16G 显存可跑（量化底模门槛，480p 勉强、720p 吃紧）。
- 助手 VM 无 GPU；用户 M3 Mac 无 CUDA，H3 线在 Mac 基本跑不动。
- Kaggle T4 16G 理论可跑，但生成成人内容有封号风险，不用。
- 对口设备：计划中的台式机（16/24/32G 显存 + 64G 内存，尚未购买）；到位后接此前搁置的 H3 ComfyUI 项目（Director / H3Anim / character swap / acceleration），用于成人短剧线。
- 急用可选 Runpod 租卡（作者模板），需付费，未经用户批准不用。

## 使用边界

- 仅成人内容，角色一律 20+，无未成年（用户既定规则）。
- 下载前核对文件来源与哈希，优先作者原发布渠道；镜像站文件注意安全扫描。
- 模型许可为 other，商用前查 CivitAI 原页条款。

下一步：GPU 设备到位后下载 LoRA + H3 量化底模，480p 先测一条，验证写实度与人物一致性再决定是否进成人短剧流水线。
