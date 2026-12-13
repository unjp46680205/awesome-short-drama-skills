# Spine-AI-Generator: 一张立绘自动拆件绑骨 (funsanity/Spine-AI-Generator)

- 来源: @dextune X 帖 2026-12-13, 用户 2026-12-14 让看能否用上并先存; EA9066 已读帖+仓库 README 摘要核实
- 仓库: https://github.com/funsanity/Spine-AI-Generator
- 功能: 上传一张 2D 角色立绘/PSD → 自动拆 16+ 部件 → 推断遮挡并补全(LaMa 修复) → 生成骨骼层级+网格权重 → 一键导出 Spine 资源 (Cocos Creator / Unity spine-unity / LayaAir / Phaser / PixiJS / Spine 编辑器; Runtime 3.8/4.0/4.1/4.2)
- 技术栈: SAM3/MobileSAM 分割, Gemini 2.5 Flash 语义分析 / Qwen2.5-VL 72B, LaMa inpainting, MediaPipe Pose / RTMPose 姿态
- 运行: Node.js 为主; npm install; .env 填 ANTHROPIC_API_KEY (语义分析需联网调 API); npm run sam:setup 下载 SAM 模型; npm run web 启动
- 注意: README 有授权与"请勿用于未经授权的商业用途"声明, 商用前须细读许可证; 未安装未运行
- 可用性判断: 对乱斗游戏/星际王城这类 2D 游戏角色动画有用 — 立绘直接变可动 Spine 资产, 省手工拆件绑骨; 与 dextune 之前的部件组装路线 (Nano Banana 拆件) 互补: 那是拆件出图, 这是拆件+绑骨+导出引擎资产
