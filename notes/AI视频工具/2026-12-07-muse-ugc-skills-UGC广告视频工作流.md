# muse-ugc-skills：Muse 做 UGC 广告视频的工作流（Frio99/muse-ugc-skills）

- 来源：弗里 @0xEcho99 的 X 帖与长文（2026-12-05/06）及仓库页（2026-12-06 直接读仓库核验）
- 原帖：https://x.com/0xEcho99/status/2129194315528098020
- 仓库：https://github.com/Frio99/muse-ugc-skills
- 归类：AI视频工具

## 这是什么

一套用 Muse 做 AI UGC 广告短视频的 Claude Code Skills：从脚本到成片的 7 步流程，由 "/ugc-video" 唤起。案例是 SOLA 海苔产品，9 个镜头、每段 5–8 秒，作者称 3 小时完成。仓库 MIT 协议，2026-12-05 创建，约 25 星、6 forks、4 次提交——很新、很小，质量未经验证。

## 核验要点

- 实际内容是 **2 个 Skill**（不是长文说的 4 个）：`skills/muse-ugc-video`（7 步全流程引导）和 `skills/photo-reverse-prompt`（真人照片反推生图提示词），另有生图/生视频/审片脚本和一个 `muse2api-patch` 目录
- 7 步：台词脚本 → 真人照片反推提示词 → 定妆母图 → 视频脚本拆镜 → 每段首帧 → Muse 逐段生成＋审片 → 剪辑成片（可用开源 Hypit 或 CapCut 手动剪）
- 手动模式默认不用配 API（Gemini 网页版 Nano Banana Pro + Muse 账号 + CapCut + ffmpeg）；自动模式才要 Docker + muse2api
- 运行要求：macOS/Linux + Node 18+ + Git + Muse CLI/Claude Code

## 注意

- **「完全免费」是作者说法**：称 Muse 每天免费 100K token、每天 5 个免费视频——与免费版周额度实际体验对不上（2026-12-02 免费周额度已跑满），当营销话术看
- **muse2api 不要碰**：把 Muse 网页会话转成 API，与 muse4ai 同类风险（违反 ToS、有封号可能）。本条只存分析，未抄入其任何内容
- 未安装、未运行任何 Skill；只是存档备查
- 与现有工作的关系：带货/UGC 真人感短视频工作流，与短剧制作互补；定妆母图＋逐段审片的思路与人物一致性四件套相通
