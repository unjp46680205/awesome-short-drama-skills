# all-uncensored-ai 本地无审查AI一键安装（核验 2026-12-12）

仓库：https://github.com/51bodila/all-uncensored-ai （MIT，4071 stars，2026-12-10建）
一条命令在自己电脑/手机装本地无审查AI：检测GPU/内存/磁盘，从几百个模型按UGI（无审查程度）+NatInt（智力）排行挑最强能跑的，装Ollama+模型，上下文按空闲内存调8K-64K（解决Ollama默认4K），带20题拒绝测试 uai test。

## 核验
- 结构完整：data/models.json模型库、install.sh/ps1、CI、PHONE.md手机版
- install.sh：不用sudo，装 ~/.uncensored-ai，只改一行PATH，Python缺失用官方uv；下载源仅GitHub/astral.sh，无可疑源
- 实测仅作者RTX 3060：Qwen3.5-9B-heretic-v2 Q4_K_M 38-41 tok/s，32K上下文，20/20通过；Mac/Linux/手机未实测（README自述）
- 与 Locally Uncensored 区别：本项目终端工具+自动选型；对方桌面App
- 安装：macOS/Linux `curl -fsSL https://raw.githubusercontent.com/51bodila/all-uncensored-ai/main/install.sh | bash`；Windows PowerShell `irm https://raw.githubusercontent.com/51bodila/all-uncensored-ai/main/install.ps1 | iex`
- M3 Mac 18GB可跑9B-14B量级；未安装，等用户决定
