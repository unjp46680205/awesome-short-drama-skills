# 3D OS：Scenario 官方技能庫 scenario-labs/skills（@hervenivon，驗證）

- 來源：X 帖 by Hervé Nivon（@hervenivon，Scenario 團隊），2026-12-19 發，約 1.1 萬瀏覽：https://x.com/hervenivon/status/2134291575798718647
- 倉庫：https://github.com/scenario-labs/skills（Scenario 官方組織倉庫，非第三方項目）
- 驗證（2026-12-20，GitHub API＋倉庫頁＋README/manifest 原文，只讀，未克隆未運行）：
  - **真實且體量大**：5,198 星、507 fork、MIT 授權，2026-08-12 建倉，441 次提交、33 個 release，最後推送 2026-12-18，活躍維護中。無二進制文件、無混淆、無可疑外鏈，有 SECURITY.md 與 CI。
  - **帖子數字對不上**：帖稱「184 skills」、演示視頻顯示「80 skills loaded」；倉庫實際有 **200 個 SKILL.md**（git tree 與官方 skills-manifest.json 雙重核實）。倉庫更新極快，帖子數字可能是發帖當時的舊數，但按現倉庫無法對上。
  - **「6 大部門（Animation/Art/Modeling/Look Dev/Worlds/Pipeline）」是帖子的包裝，倉庫裡沒有這套結構**。實際組織：87 個 `scenario-*` 技能（按 Images、Video and audio、Game art and 3D、Consistency 等主題分組）＋113 個專家工具技能（按軟件分家：Blender 15、Unity 14、Godot 14、Roblox 14、After Effects 14、3ds Max 12、Maya 11、Unreal 10、ZBrush 9）。
  - **收費結構要分清**：87 個 Scenario 技能是商業平台的前端——必須連 Scenario MCP（mcp.scenario.com）＋Scenario 帳號（OAuth 或 API key），生成走平台點數（CU），部分模型受訂閱計劃限制。倉庫本身 MIT 免費，但它驅動的生成是付費帳號服務，本質是 Scenario 官方的入口。**113 個專家工具技能則不需要 Scenario 帳號**，它們驅動本地安裝的軟件（Blender 5.2、Maya 2027、ZBrush 2026、Unreal 5.8、Unity 6.3、Godot 4.7、Roblox Studio、3ds Max 2027、After Effects），前提是自己有這些軟件（多數為商業軟件）。驗證程度不一：manifest 明示 ZBrush 家族的完整實測尚待完成，Blender/Unity/Godot 稱已實測通過。
  - 安裝方式：無倉內安裝器，用第三方的 `npx skills add`（vercel-labs/skills）；支持 Claude Code、Codex、Cursor、Copilot 等宿主（帖子此說屬實）。
  - 無 +86 手機號要求（註冊在 scenario.com，倉庫文檔未提手機驗證）。
- 狀態：僅驗證與存檔，未安裝、未試跑。

## 內容速覽

- Scenario 技能（87）：文生圖/圖生 3D、硬表面武器車輛、任意角色綁骨、視頻生動作、預演分鏡、角色生物、HDRI、調色、場景搭建、重拓撲 UV 烘焙、遊戲就緒導出等——全部經 Scenario 平台生成，計費。
- 專家工具（113）：讓編程智能體直接操作本地 DCC/引擎：Blender、Maya、ZBrush、Unreal、Unity、Godot、Roblox、3ds Max、After Effects，各家一組技能（含橋接腳本，源碼公開：Python 為主，另有 C#、GDScript、Luau、MAXScript 等）。
- 對遊戲/3D 資產工作的實際價值在專家工具那半：免費、本地、與帳號無關；Scenario 那半先看清計費再考慮。
