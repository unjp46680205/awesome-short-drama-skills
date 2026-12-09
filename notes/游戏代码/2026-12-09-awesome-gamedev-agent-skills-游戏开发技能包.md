# 游戏开发 Agent 技能包（gamedev-skills/awesome-gamedev-agent-skills）

来源：陈小浩 @haoge6699 X 帖（2026-12-08）https://x.com/haoge6699/status/2130295330117656624
仓库：https://github.com/gamedev-skills/awesome-gamedev-agent-skills
核实日期：2026-12-09（GitHub API）：14,025 stars / 1,481 forks，Apache-2.0，2026-06 建仓，2026-12-07 仍在更新。帖子写 8,200+ 星是旧数，实际已过 1.4 万。

## 是什么

给 AI 编程 agent（Codex / Claude Code / Cursor 通用）用的游戏开发技能集：**79 个 skill + 1 个路由器**，支持 12 种引擎（Godot、Unity、Unreal、Roblox、three.js、Phaser、PixiJS、Bevy、pygame、LÖVE、Defold、Ebitengine）。你描述要做什么，路由器先自动挑 2–3 个对口 skill 加载，agent 再动手写代码。安装：`npx skills add gamedev-skills/awesome-gamedev-agent-skills`。

分类（帖子口径 77 个，与仓库现行 79 个略有出入，以仓库为准）：引擎类约 49、游戏系统类 15（存档、打击感、敌人 AI、随机生成、关卡设计）、游戏类型类 9（RPG、塔防、卡牌、Roguelike、生存）、发布类 4（原型、Game Jam、Steam、itch 上架）。

## 可信度

- 仓库自述：skill 按各引擎官方文档写、锁定当前版本（Godot 4.7.2、Unity 6.3 LTS、Unreal 5.8 等，核查日期 2026-11-11）；代码示例在 12 个引擎中的 10 个真实工具链上跑过/编译过；366 次盲测里 98.7% 正确加载 skill。以上为项目自述，未独立复测。
- 评论区有人点出真问题：游戏最难的玩法与数值平衡，靠这类 skill 仍然难做好——技能包解决的是「怎么写」，不是「好不好玩」。

## 与今天存的 GameDev OS 的区别

- 本包：教 agent **写游戏代码**（引擎/系统/类型/发布），纯技能文件，不绑定任何付费平台。
- GameDev OS（scenario-labs/skills）：管**美术资产生产**（出图/3D/音效/预告），生成走 Scenario 付费平台。
- 两者互补：一个管代码，一个管美术。对《星际王城》这类网页游戏，three.js/Phaser 方向的 skill 和塔防类型 skill 是最先能用上的；将来在 Mac 上用 Claude Code 做游戏时可直接装。
