# AI 創作資源

本分類收錄 10 篇研究筆記。

| 日期 | 筆記 | 摘要 |
| --- | --- | --- |
| 2026-12-29 | [Agent Sprite Forge](../agent-sprite-forge.md) | 11K stars 的 2D 遊戲素材 skill 組：一句話做出角色、動作、地圖，甚至瀏覽器能玩的小遊戲。圖交給 Codex／Grok／Antigravity 或 API 畫，去背、對齊像素格、鎖色盤、抓滑步這些用確定性的 Python 處理。Claude Code 只能當導演，要另外配一個會畫圖的；環境裡有 API key 就會直接花錢不再問，預設也沒有上限 |
| 2026-12-09 | [3D 真實地圖 FPV 運鏡提示詞查證](../osm-blender-fpv-prompt.md) | 社群流傳的「3D 真實地圖 → Blender FPV 穿越機 → Colab L4 算圖 → AI 實拍化」一鍵提示詞查證：Blender 參數都合法、Gemini Omni 真的存在，但 pip 的 colab-cli 是裝錯套件（官方是 google-colab-cli）、Veo 不能吃外部影片做 v2v、Blender 4.2 已 EOL、OSM 給的只是建物輪廓加少量高度 |
| 2026-12-04 | [Editkin](../editkin.md) | 本機優先的 AI 影片剪輯器：EditGraph 單一真相 + 結構化指令，讓 Claude Code / Codex 透過 MCP 剪片；GPL 原始碼凍結在 0.15，0.16 起改免費閉源 |
| 2026-11-03 | [napali](../napali.md) | 用 Claude Code(Opus 5.5)跑 13 輪 agent 做出來的 Na Pali 海岸無人機空拍,沒有任何貼圖、模型或圖片,地形侵蝕、FFT 海浪、浪花、礁岩、一棵棵 SDF 樹、體積雲全部在一個 5,273 行的 index.html 裡用 WebGL2 shader 算。做法是水/天/地形/植被各派一個 specialist 平行改、再合併、最後由 judge 對照實景照片打分。MIT,129★ |
| 2026-10-23 | [storytold(ArtCraft)](../storytold.md) | ArtCraft 團隊(前身是 FakeYou / vo.codes 語音生成)的 GitHub org:主力產品 ArtCraft 是「給藝術家的 IDE」,在 2D/3D 場景裡組好構圖再丟給 62 個圖像/影片/3D 模型生成;2026-09-30 起又用 AI agent 大量產出一整套純 Rust 的 clean-room 辦公/創作軟體(PhotoCraft 對標 Photoshop、WordCraft 對標 Word 等 13 個 app),PhotoCraft 三週 7.1 萬星、66 萬行 Rust、每個動作都能透過 CLI / JSON / MCP 讓 agent 操作 |
| 2026-07-20 | [video-autopilot-kit](../video-autopilot-kit.md) | 填問卷變成你的系統 — YouTube/短影音自動化框架，ffmpeg pipeline + CapCut 自動化，零私人數據 |
| 2026-06-11 | [Open Design](../open-design.md) | 本地優先、開源的 Claude Design 替代品：原生桌面 app，不自帶 agent——用你 PATH 上既有的 Claude Code/Codex/Cursor 等 21 種 CLI 當設計引擎，讀 DESIGN.md 品牌契約串出網頁/簡報/圖/影片，支援 HTML/PDF/PPTX/MP4 匯出，Apache-2.0，兩週衝破 6 萬星 |
| 2026-04-15 | [Awesome Design Systems](../awesome-design-systems.md) | 200+ 全球企業設計系統精選清單 — Google Material、Apple HIG、Shopify Polaris 到各國政府 |
| 2026-03-27 | [AI 圖像生成 Prompt Gallery 生態](../ai-image-prompt-galleries.md) | Civitai、PromptHero、Lexica 等 15+ 平台全景比較，涵蓋 SFW/NSFW、選擇決策樹 |
| 2026-03-27 | [Uniform Map AI Prompts Database](../uniform-map-prompts.md) | 台灣制服地圖的 3,000+ AI 圖像生成 prompt 資料庫，視覺預覽 + 跨維度快速組合 |
