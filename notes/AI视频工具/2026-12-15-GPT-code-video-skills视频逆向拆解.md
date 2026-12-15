# GPT-code-video-skills：视频逆向拆解 + 662 个视频 Skills 技能包（2026-12-15 存）

来源 X 帖（两条推同一项目）：
- 昆哥 @YikunChen1983 https://x.com/YikunChen1983/status/2132478297019949229
- 陈小浩 @haoge6699 https://x.com/haoge6699/status/2132537354145366122
仓库：https://github.com/zhenbai123/GPT-code-video-skills

## 核查结论（EA9066，2026-12-15）

- 真仓库，MIT，Python 100%，最后更新 2026-12-12；只有 10 次提交、单一贡献者、无 Release——很新。
- 热度涨得快：2026-12-15 早上查 672 stars / 85 forks，晚上已 881 stars / 114 forks。
- 本质：一个 Agent Skill 包（主技能名 video-code-studio），不是单一生成器。662 技能清单与分类体系整理自 zhuyansen/awesome-claude-video-skills 与 Agent Skills Hub（快照 2026-12-11）；逆向拆解部分融合 JuneYaooo/rea-video 源码与规范（Apache-2.0，仓库根目录有 NOTICE）。

## 五大能力

1. 视频逆向拆解反推提示词：输入 MP4/MOV，脚本 scripts/reverse_video_probe.py 自动做元数据检测、智能切镜、生成全片 storyboard.jpg、逐镜首/中/尾三联帧（shots/shot_XXX.jpg）、响度/静音检测，输出标准 VIDEO.md 拆片骨架。含 11 类底层画面分类法、7 类实拍 AI 二次加工检测、12 组易混画面对照、10 类转场及声音判别规范。可反推三类产物：AI 文生图/图生视频 Prompt（中英双语，含 cast 角色/场景锁定）、纯代码动画复刻规格（精确到 @帧号的节奏表、配色 Hex、元素层级、缓动曲线）、换主体二创模板（intent.yaml + adapt 物理合理性校验）。
2. 662 个开源视频技能路由选型：10 大分类（general 122、promo 123、explainer 116、editing 76、shorts 93、avatar 11、story 44、motion 45、craft 10、music 22），每条带中英简介、GitHub 直连、星数、语言、授权、安全评级、实测标签；另有 16 项端到端实测基准。
3. 零依赖纯代码导演成片 SOP（6 步闭环）：不用付费视频 API，Canvas/Remotion/Manim/Three.js 选型、分镜、关键帧自检、NumPy 程序化配乐音效、ffmpeg 封装 + ffprobe 终验。
4. 两个零依赖 CLI：scripts/query_skills.py（按分类/关键词/星数/语言/安全等级检索 662 技能）、scripts/reverse_video_probe.py（逆向拆片）。
5. 安全评级护栏：640 个 SAFE、22 个 CAUTION；主指令强制优先 SAFE，CAUTION 须警告且未经人工确认禁止自动执行脚本。

## 常用命令

- 检索：python3 scripts/query_skills.py --stats；python3 scripts/query_skills.py -c story --lang zh；python3 scripts/query_skills.py --risk caution --limit 10
- 逆向：python3 scripts/reverse_video_probe.py -i <参考视频.mp4> -o <拆片目录>，可选 --no-frames、--fps 2、--max-shots 20、--min-shot 0.5、--thumb-width 640、--strict、--no-audio、--audio-threshold -28
- 安装：标准 SKILL.md 规范，clone 后把仓库放进对应平台技能目录，或在豆包/千问/MiniMax Agent 导入 SKILL.md + references/。

## 环境与兼容
- 零 pip 依赖，只要系统 python3 + ffmpeg/ffprobe；无 GPU 要求。
- 兼容 GPT（Codex/ChatGPT）、Claude、Gemini、Muse、豆包、千问、MiniMax、Cursor/Windsurf。

## 注意事项
- 「一键复刻爆款」是帖子话术：实际产出是拆解报告 + 反推提示词 + 复刻规格，成片还要靠生成模型或代码渲染另行完成。
- 拆解准确度未实测验证；要用先拿一条现成视频跑 reverse probe 看质量。
- 22 个 CAUTION 技能不能自动跑。
- 未安装；与 DirectorDesk / video-shotcraft 定位部分重叠（反拆方向），试用前先对比。
