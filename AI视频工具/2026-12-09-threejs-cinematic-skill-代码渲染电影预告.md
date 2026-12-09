# Threejs Cinematic Skill for Agents（一张图生成代码渲染电影预告）

- 来源：@s21walker（AI Days）X 帖（2026-12-08，韩文）；仓库 https://github.com/michaelheina/threejs-cinematic-skill-for-agents
- 在线 demo：https://www.michaelheina.com/lab/last-autumn-on-earth/
- 核实（2026-12-09）：152 stars / 19 forks，MIT；仓库极新——2026-12-04 才首次提交，全仓仅 2 次提交，贡献者图仅列 claude 账号 1 人，未经长期检验

## 是什么

给 Claude Code / Codex / Cursor 用的 Skill：给 Agent 一张静态图片 + 分镜，Agent 用 Three.js（r150+，示例用 r187）+ GLSL 把场景以代码程序化搭建，在浏览器 WebGL 里实时渲染成电影感预告片。全程不用视频生成模型、无云端、无 API key。示例《Last Autumn on Earth》：64 秒、13 镜、3 幕，作者自述约 19,000 行代码（贡献者页显示新增 17,112 行，同量级）。

## 结构

- skills/threejs-cinematic-scenes/SKILL.md（195 行 / 12.9KB）：读图 → 先写分镜表 → 建世界 → 自截圖檢查（2-shot 规则：连续两镜不好看就砍掉重做）→ 取舍 → 交付；含镜头语言、光线、体积云、雾、后期链、性能预算
- references/ 共 11 份：相机与镜头规格、天空/体积云/大气、地形与纹理、后期链、预告结构与音乐、离线渲染、测试、载具与生物等——帖主称这是仓库真正的价值（数十轮导演审片的经验沉淀）
- example/last-autumn-on-earth/：完整示例工程（Node 20+，three ^0.187.0，esbuild 打包，Playwright 逐帧捕获 + ffmpeg 封装离线渲染）

## 产出与性能（示例 README 自述）

- 实时：浏览器 1080p 渲染，RTX 4070 约 24+ fps、M4 Pro 约 27 fps、M1 MacBook Air 约 12 fps
- 离线：4K 24fps 逐帧渲染 + ffmpeg 混音封装 MP4，约 10-bit 4:2:0 BT.709
- 安装：把 skills/threejs-cinematic-scenes 文件夹复制进 Agent 的 skills 目录即可，无安装脚本

## 可行性与限制

- 可行：纯代码渲染，不吃视频模型额度；M3 Pro 18GB Mac 可迭代（实时帧率介于 M1 Air 与 M4 Pro 之间），成片走离线渲染。与 video-shotcraft、代码赛璐珞同属代码渲染族，互补点在实时 3D 场景与电影镜头语言
- 硬限制（作者明示）：图片只是构图/色调/氛围参考，没有 3D 重建、没有深度图；做不了脸、手和近景人物，主角级角色不行，只能远景小人或剪影——适合风景/氛围预告，不适合人物剧情
- 作者自述：第一次渲染通常不好看，要预留 20–60 分钟修最明显的 5 个问题；画面非像素级完美
- 成熟度：2 次提交、单人（claude 账号）出品，示例自述数字未逐档验算；dist 内音乐文件授权未核
