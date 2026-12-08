# Muse Video Skill（muse-video-skill）虛擬劇組引擎

- 來源：@_creatorzz_（AI動画研究所）X 帖（2026-12-08）；倉庫 https://github.com/LuoJiangYong/muse-video-skill
- 核實（2026-12-09）：375 stars / 68 forks，MIT，v0.37.0，214 commits，最近提交在核實前數小時；單人維護（LuoJiangYong，署名 Hermes Agent + 錢多多）

## 是什麼

給 Claude Code 等 AI Agent 用的 Skill：一套「導演方法論」，不是視頻生成工具。輸入創意，輸出劇本 / 分鏡 / 美術方案 / 模型調用指令（JSON），由下游視頻模型實際出片。

## 結構（已逐項清點，與宣稱相符）

- 38 個案例技法庫（references/cases/）：廣告 25（Apple 1984、Honda Cog、IKEA Lamp、Nike、Old Spice 等）、電影 4（銀翼殺手 2049、小丑、星際穿越、阿甘正傳）、Logo 演繹、短片等；單份案例可達 265 行 / 41KB，含分鏡節奏、逐角色分析、可遷移規則
- 6 個角色定義（references/roles/）：導演、編劇、攝影指導、美術指導、VFX 總監、聲音設計師，各 95–173 行詳細角色卡
- 7 套模型編譯器（references/compilers/）：Seedance、Kling、Wan、MiniMax 海螺、Google Flow/Veo、Sand.ai MAGI-2、generic-agent，把中性提示詞編譯為各模型專用格式
- 2 條管線：default（8 階段）、fast-track（合併劇本 / 分鏡 / 美術為一輪）
- 三層提示詞架構：故事層 / 視覺層 / 技術層；七維度場景模板
- scripts/ 共 11 個 Python 工具：索引構建、編譯驗證、HTML / XLSX 導出、提示詞組裝等，均為確定性工具

## 工作流

階段 0 前置檢查（輸入不完整必須提問、不許猜）→ 1 創意開發 → 2 劇本 → 3 分鏡 → 4 美術 → 5 聲音 → 6 提示詞工程 → 7 六角色品質審查 → 8 模型編譯。每階段有品質門；角色衝突由導演仲裁或記為待確認項，不由 Agent 擅自決定。

## 安裝

git clone 後把倉庫根目錄（含 SKILL.md）放進所用 Agent 的 skills 目錄（如 ~/.claude/skills/），在 Agent 裡輸入 /muse-video 或用自然語言觸發。無安裝腳本、無 requirements.txt。

## 注意

- 本身不調用視頻模型、不出片；價值取決於下游模型（Seedance / Kling / Veo 等）的賬號與額度
- README 的目錄樹與安裝路徑和實際結構對不上（SKILL.md 實際在根目錄，倉庫沒有 skills/ 文件夾），安裝以實際結構為準
- 單一作者維護，Issues / PR 極少；metadata/phase_gates.yaml 等文件半年未更新
