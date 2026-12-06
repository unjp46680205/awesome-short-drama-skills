# mcp-for-blender：用大模型对话驱动 Blender（ahujasid/mcp-for-blender）

- 来源：Jonny @Jonnyhlkw 的 X 帖（2026-12-06）及 GitHub 仓库页（2026-12-07 查阅核对）
- 原帖：https://x.com/Jonnyhlkw/status/2129425604344955354
- 仓库：https://github.com/ahujasid/mcp-for-blender
- 官网：https://www.mcp-for-blender.com/
- 归类：工具软件

## 这是什么

社区开发的 MCP 插件（原名 blender-mcp），通过 MCP 协议把大模型和 Blender 双向连接：模型可以直接在 Blender 里建模、调材质、布光、摆机位，并截取视口画面喂回模型自己检查、再迭代修改。37.6k 星、3.5k forks（原帖写的「1.5 万星」已过时），是同类项目里最火的一个。

## 要点

- 支持 Blender 4.3+ / 5.0，Python 3.11 / 3.12
- 不绑单一模型：Claude、ChatGPT、Gemini 等都可接入
- 素材整合：PolyHaven、Sketchfab 的免费模型与贴图可直接搜索导入场景
- 授权：GPL-3.0（2.4.0 起为 GPL v3.0 or later；2.3.4 及以前为 MIT）
- 社区项目，与 Blender 官方基金会无关

## 注意

- 这类 MCP 桥的本质是让模型在 Blender 内执行代码，只接信得过的模型与客户端
- AI 直接建模适合搭场景、做白模预演和快速原型，精细建模仍需人工修
- 与本机线索的关系：Blender 在 Mac 上运行没问题，此插件可作为白模/场景预演流水线的「对话驱动 Blender」一环；本条仅存档，未安装、未运行
