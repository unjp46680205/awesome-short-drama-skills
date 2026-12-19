# script-ali 编剧 Skill（阿狸开源，Codex 向）

- 来源帖：https://x.com/R_alilili/status/2134297223274111051（@R_alilili，2026-12-19 长文）
- 仓库：https://github.com/terese1993-lang/script-ali（公开，6 stars 起步，作者 terese1993-lang 单人维护）
- 核查日期：2026-12-20（只读静态审计，克隆在 ~/workspace/skill-trials/script-ali-audit/，未运行任何代码）

## 是什么

给 Codex 用的编剧 Skill：一句话给点子 → 写分集剧本 → 把剧本拆成逐镜文字表（七列：镜号/场景/人物/动作描述/主画面描述/运镜/台词），支持按反馈改稿、按需导出 Excel。核心方法三步：点子变故事（谁在什么处境想要什么、阻碍、得到/失去）、故事变分集（每集必须有新信息或关系变化）、分集拆逐镜（查接话、知情先后、道具交接等连续性）。

## 安全审计结论：干净（2026-12-20）

全仓 9 个文件、约 212KB，无二进制。唯一脚本 `scripts/export_storyboard.py`（187 行，Markdown 镜表转 xlsx）：

- 不联网（无任何网络库导入）、不执行外部命令（无 subprocess/eval/exec）、不读凭据/环境变量、不碰 home/config 路径；无 base64/pickle 等混淆藏匿。
- 文件读写全部来自命令行参数；输出用独占模式拒绝覆盖同名文件。
- 主动防御写得比一般工具还细：图片路径防穿越（拒绝对路径/..，校验在清单目录内、后缀白名单、Pillow 验真格式、像素上限）；写 Excel 强制纯文本类型防公式注入，导出后回读校验。
- 全部 Markdown（SKILL.md、README、references 5 篇）通篇编剧方法论，无针对 AI 的注入指令；export.md 反而明写「不要上传用户剧本或自动更改全局环境」，配图费用需事先获准。
- 保留：静态审计未运行验证；克隆步骤触发过运行时风险提示（与 rea-video 同类提示）。未安装。

## 可用性

- 原生面向 Codex：`agents/openai.yaml` + `$script-ali` 提及调用是 Codex 专有件，Muse 技能体系不用。
- 迁移到 Muse Skill 成本低：SKILL.md 本体就是通用 frontmatter（name+description）+ 方法论正文，references 渐进引用结构与 Muse 习惯一致，正文不依赖 Codex 专有工具；复制 SKILL.md + references/ + scripts/ 即可，丢弃 openai.yaml。
- 导出 Excel 需 Python 3.10+ 与 openpyxl 3.1（嵌图另需 Pillow），仅核对 import，未安装未运行。

## 对现有短剧拆解格式的可借鉴点

1. 动作描述与主画面描述分列：更容易查出「这个景别看不见这个细节」。
2. 镜号体系 EP02-S03-001 编码集/场/镜，插镜用 a/b 后缀、取消/替换留痕——多轮改稿不全盘错位。
3. 连续性核对清单：道具交接、知情先后、长台词跨镜拆分拼回仍是原话、反查新增细节是否提前揭底——可整段吸收为检查步骤。
4. 改稿纪律：锁句连标点保留；改一处向前查铺垫、向后查影响；第二轮反馈分漏改/回退/改方向三类。
5. 它没有时间列、音效并入台词列——用户现行 `[time | shot, move]` 格式在配音时长对位上更实用，这点不必反向迁移。

## 状态

已审计、已存档；未安装、未迁移。等用户指示再决定是否迁成 Muse 技能或只吸收方法。
