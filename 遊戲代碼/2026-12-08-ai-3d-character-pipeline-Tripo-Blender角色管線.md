# ai-3d-character-pipeline：四視圖→可進引擎 GLB 的 AI 3D 角色管線（bakboem）

- 來源：NoMagic @icebakbum 的 X 帖與長文（2026-12-08）及 GitHub 倉庫 README（同日查閱核對）
- 原帖：https://x.com/icebakbum/status/2129963024522018836
- 倉庫：https://github.com/bakboem/ai-3d-character-pipeline
- 作者開發日誌：https://senk.dev
- 歸類：遊戲代碼

## 這是什麼

韓國獨立開發者 NoMagic 把自研 Web 3D 遊戲《千甲者》生產在用的 AI 3D 角色管線開源：輸入一組角色四視圖，輸出拓撲乾淨、帶 4K 貼圖、骨骼規範、綁好全套動作、約 1 MB 的標準化 .glb，可直接進 Three.js / Unity / Godot。倉庫剛公開（18 星）但有 2,135 次提交，授權 MIT。

## 五階段管線

1. 四視圖標準化：自動檢查正/背/左/右比例與背景純淨度，帶手臂遮罩與鎖定拳頭朝向的提示詞模板，防背視圖長出反手大拇指
2. Tripo Studio MCP 建模：原生接入官方 MCP（https://msapi.tripo3d.ai/mcp），smart_mesh（Nexus v2）一步出約 2 萬面 + 4K 貼圖並完成 Mixamo 人形綁骨，單角色約 1 分半鐘
3. Blender 無頭清洗：統一原點與真實身高、修復頸肩/軀幹權重串擾、對齊骨骼朝向（<0.5°）、求解手部武器掛點，輸出 Meshopt + KTX2 壓縮 GLB（約 1 MB）
4. Mixamo 動作合成：防限流批量下載 + Blender 世界空間 COPY_TRANSFORMS 烘焙，把 T-Pose 動作無損重定向到 A-Pose 並合併為純骨架動作庫
5. 精修與質檢：19 個動作精修工具（腳陷地、原地化、左右鏡像、手腕軸向）；內置零構建本地 3D Web 工作台（npm run ui）即時查線框/骨骼/掛點/動作；GitHub Actions CI 每次提交自動校驗

## Agent 兼容

管線與 Agent 解耦：倉庫帶通用 AGENTS.md，Antigravity / Cursor / Windsurf / Claude Code / Codex CLI / Gemini CLI / OpenCode 打開即可按協議執行。出圖階段支持 codex / manual / custom / openai 四種引擎。環境體檢 charpipe doctor，缺依賴可用 npm run setup -- --yes 在 macOS / Windows / Linux 自動補齊。倉庫自帶示例角色（四視圖 + 成品模型 + 14 段動作），零積分可先跑 npm run demo。

## 與已有工作的關係

- 與 Charakuru（單圖→VRM，Tripo 雲端）同為 Tripo 線：Charakuru 只到出模型，這套把清洗、綁骨、合動作、質檢的「最後一公里」全包，更貼近遊戲量產
- 對亂鬥遊戲：角色量產的候選管線（四視圖鎖定 + A-Pose 規範與現有美術流程相容）
- 與 mcp-for-blender 區別：那是通用 Blender 操控接口，這是角色專用的完整生產管線

## 注意

- Tripo 建模為付費雲端（按積分），Mixamo 需 Adobe 賬號手動環節已盡量自動化但賬號本身要自備
- 本條僅存檔，未安裝、未運行
