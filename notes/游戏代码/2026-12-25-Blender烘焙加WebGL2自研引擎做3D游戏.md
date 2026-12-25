# Blender 烘焙 + WebGL2 自研引擎做 3D 游戏（fuzzwaa 路线）

- 来源：X 帖子，Jack @Jackmudr 转述开发者 fuzzwaa 的原创 3D 休闲运输游戏（发条邮车穿森林给小动物送橡果），2026-12-24
  转述：https://x.com/Jackmudr/status/2135998098233278700
  原帖：https://x.com/fuzzwaa/status/2135855222354546728
- 核实：2026-12-25 读原帖与评论区工具链，8 个工具逐个核对 GitHub，全部真实。
- 用户 2026-12-25 决定：存档这套方法，以后做游戏时用。

## 方法（管线）

1. **Blender Python 程序化建模**：脚本生成 3D 场景（微缩世界：苔藓、植物、石块、溪流），设计师把控美术。
2. **减面优化**：顶点缓存 + 三角形排序，把约 200 万面压到约 7 万面（作者自述 -96.5%）；工具 meshoptimizer / gltfpack（MIT）。
3. **Cycles 预烘焙光照**：复杂光照提前烘成光照贴图，运行时只采样，把实时渲染压力降到最低。
4. **ASTC 纹理压缩**：降显存/内存占用；工具 ARM astc-encoder（Apache-2.0）。注：ASTC 出自 Jack 转述与评论区提示词，原帖未提。
5. **自研引擎**：纯 JavaScript + WebGL2 + GLSL 实时渲染 + 简单车辆物理、跟随相机；不依赖 Unity/Unreal。
6. **打包（可选）**：Capacitor（MIT）包 iOS/Android；Playwright 做性能检测（帧率/渲染时间/内存）。
7. **AI 协作方式**：AI 编程工具（Claude Code / Codex）+ Blender MCP 连接，负责建模脚本、渲染架构与性能优化，人负责美术方向与迭代。

## 核实与边界

- 工具链全真：Blender GPL-3.0、meshoptimizer MIT、astc-encoder Apache-2.0、Capacitor MIT、Playwright Apache-2.0、MCP TS SDK Apache-2.0、Codex Apache-2.0；Claude Code 为 Anthropic 商业条款（专有）。
- 性能数字（2M→70K、iPhone 17 实测第一关）为作者自述，无公开帧率数据，游戏未发布、无开源仓库；复现靠方法描述 + 评论区提示词（提示词有一小段被 X 截断）。
- 契合用户：WebGL2 直接跑浏览器，做成空间游戏免应用商店；用户的 M3 / Mac mini M4 Pro 远超作者的 M1 Air。难点在美术与迭代，不在工具。
