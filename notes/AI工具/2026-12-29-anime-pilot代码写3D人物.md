# anime-pilot：用代码写 3D 动漫人物（Clay Engine）

- 来源：Threads @malilion.dev 转载 X @andrew_dizenzo；仓库 https://github.com/andrewtdiz/anime-pilot
- 保存日期：2026-12-29，用户指定保存；用途定位：以后做游戏角色用。

## 核实结论（2026-12-29，读仓库一手页面）

仓库真实：2026-12-26 创建，约 1,010 星 / 115 fork，MIT 授权（但 `prompt/` 里的参考原画除外），5 次提交，无 release。项目只有 3 天大，是概念验证，不是成熟工具。

## 它是什么

一个完整的动漫角色（女飞行员）完全用 TypeScript 代码在 Clay Engine 里写出来，仓库里没有任何模型文件：

- 身体：切片数字表围面生成，约 25.3 万三角面
- 头发：发丝沿从原画量取的点生长，带弹簧摆动
- 衣服：截面布片成型，改 `models/coat.ts` 的 `HEM` 数字即可改外套长短
- 眼睛：shader 用曲线现画，可眨眼，近景不糊
- 骨骼权重由计算生成；走/跑 6 档步态是一张参数表

运行 `clay run`，不到一分钟把角色「烤」成 15MB 的 `pilot.glb`。改形象 = 改数字重新烤。

## 最有价值的部分：自带 skill

仓库带 `.claude/skills/anime-character-in-code`，把整套方法写成文档：量原画 → 写代码 → 无头渲染对比调数字 → 脸/眼/身体/头发/衣服/动作，注明不限引擎、不依赖 Claude 也能读。与 Humanoit 互补：Humanoit 是手工在 GUI 里拖滑杆捏，这个是代码驱动、适合 AI 助手迭代（写数字、渲染抽帧检查、按意见改数字重烤）。

## 依赖与坑

- 烤模型需 Clay Engine（clayengine.com）：目前免费、无抽成，但闭源，需 Google 登录下载；EULA 保留未来收费的口子，授权终止后不能再分发含引擎的新副本。
- 烤出的 GLB 本身是标准格式，可移植到 Three.js 等引擎；方法本身也可脱离 Clay 复刻。
- 写新角色 = 重新量画 + 长时间调数字，是一次小时级迭代活，不是一键生成；目前只有动漫风示范。
- 仓库 `prompt/` 里的参考原画和他的角色形象不要直接拿去商用（不在 MIT 覆盖内）。

## 本地存档

仓库已克隆到 `~/workspace/anime-pilot`，仅作存档；未安装 Clay Engine，未运行任何东西。
