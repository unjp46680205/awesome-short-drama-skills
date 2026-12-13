# video-shotcraft 现状与 Kanvis Studio 对比

> 记录日期：2026-12-13。用户决定：先存，回头测试。两个工具均未安装、未运行。

## video-shotcraft（首选）

- 仓库：https://github.com/Vincentwei1021/video-shotcraft
- 作者 Vincentwei1021，Apache-2.0，2026-07-19 建仓；截至 2026-12-13：26,705 stars / 2,404 forks，160 次提交，活跃维护。
- 定位：给 Claude Code / Codex 的 AI 视频 Skill。用 Remotion 代码渲染做产品宣传片，不是视频生成模型——每帧由代码从自己的截图和文案绘制，清晰、可编辑。
- 镜头库：124 张镜头配方卡（10 类）/ 150 个动效，Gallery 可在线预览。
- 2026-09 新增 Motion Workbench：剪映式浏览器编辑器，交付后继续改（改文案/字号/颜色、移动/裁剪/变速、拖入 150 个库内镜头、Remotion 导出，预览与渲染逐帧一致）。
- 2026-08 姊妹项目 video-talkcraft：口播解说视频，脚本+配音输入，动效节拍锁配音（78 个解说预览）。
- 可导出剪映（CapCut CN）草稿：逐镜头片段、原生字幕轨、独立音效/BGM 轨（macOS 剪映 Pro 11.2 验证过）。
- 可选自动发布：经 Upload-Post 发 TikTok / Instagram / YouTube / LinkedIn / X 等（需确认文案与平台，先 dry-run）。
- 安装（用户 M3 Mac 18GB）：`npx skills add Vincentwei1021/video-shotcraft`，或 clone 后软链到 `~/.claude/skills/` / `~/.codex/skills/`。需要 Node.js/npm、ffmpeg/ffprobe；BGM 卡点分析需 uv；页面抓取需 puppeteer（按需自装）。Remotion 首次渲染自下载 headless Chrome。macOS 已测。
- 状态：**未安装**。此前克隆到助手 VM 但未运行（执行风险检查）；等用户说测再在 M3 Mac 上装并跑一条。

## Kanvis Studio 3.0（备选，宣传有水分）

- 仓库：https://github.com/Kanvis-chen/kanvis-studio-3.0
- MIT，172 stars / 33 forks，2026-12-06 建仓，仅 7 次提交，成熟度低。
- 主张：浏览器剪辑工作台、AI 自动剪辑 Skill、50 套口播动效、AI 字幕、剪映式多轨时间线、MCP 接 Codex/Claude。
- 核实：多轨时间线、AI 字幕、MCP server、50+ 模板（有在线体验页）属实；本地优先、项目存本地。
- 水分：「浏览器打开就能用」不实——需先装 Node.js 22+ 和 pnpm，clone 后 build 再起本地服务；「146 个原生动效组件」README 只写 50+ 模板，未核实；数字人「0 部署、零 token」为作者单方主张，无第三方验证。
- 评论区有人指控其动效库抄袭 video-talkcraft 并卖高价课：时间线对得上（talkcraft 2026-08 在先，Kanvis 仓库 2026-12 才建），但未做代码比对，指控未经证实。
- README 末尾有 399 元答疑群商业引流。
- 结论：东西是真的，但宣传打折；真要用优先 video-shotcraft，Kanvis 当备选存着。

## 对比小结

| | video-shotcraft | Kanvis Studio 3.0 |
|---|---|---|
| 成熟度 | 26.7k stars，160 提交 | 172 stars，7 提交 |
| 镜头/动效 | 124 卡 / 150 动效 | 50+ 模板（146 未核实） |
| 编辑器 | Motion Workbench | 可视化时间线 + MCP |
| 口播 | 姊妹项目 video-talkcraft | 主打口播自动剪 |
| 剪映草稿 | 支持导出 | 不含商业剪映草稿导入 |
| 许可 | Apache-2.0 | MIT |

下一步：用户说测时，在 M3 Mac 装 video-shotcraft 跑一条样片；Kanvis 暂不装。
