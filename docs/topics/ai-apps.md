# AI 應用

本分類收錄 33 篇研究筆記。

| 日期 | 筆記 | 摘要 |
| --- | --- | --- |
| 2026-12-21 | [Muse Trades](../muse-trades.md) | 給 Meta Muse 用的 HVAC／水電報價預約 API：報價區間、鎖時段 15 分鐘、收訂金、成立預約，一千行 Next.js。最值得抄的是 llms.txt 那份給 agent 的操作守則；但資料全放記憶體、時區用 UTC、店家後台沒驗證，旗艦案例「冷氣壞了」還會讓預約不佔時段，可以被重複訂走 |
| 2026-12-21 | [Studio Apps Connector Hub](../studioapps-connector-hub.md) | 一個 Cloudflare Worker 用網域分流掛七個印度向的 Meta Muse connector（GST、退款追蹤、收款催帳、求職、考試、帳單），大部分回寫死的 demo 資料。架構和「Muse 讀 Gmail、自家 API 只負責解析」的分工可以參考；但驗證用公開的 demo token、使用者身分直接信 header，線上的訂單資料任何人都能讀寫 |
| 2026-12-18 | [RiiCH（LINE ＋ AI 人脈助理）](../riich.md) | 台灣「人脈數據」出的 Electron 桌面 App：用 linejs 偽裝 Android 副裝置接個人 LINE，開本機 MCP 給你的 Claude Code／Claude 桌面版／Codex 建人脈檔案、列待回、代發訊息；「商機時報」借 LINE 的 X25519 E2EE 金鑰做好友間加密配對。閉源、Mac 未簽章，已拆包讀原始碼確認 |
| 2026-12-09 | [靠幫企業導入 AI 年收 450 萬美元（Mixergy 訪談）](../mixergy-ai-implementation-4-5m.md) | Mixergy 訪談 GenAIPI 創辦人 Jon Cheney：用「兼職 AI 長」月費 1.5~2 萬美元包企業導入 AI，自稱一年多做到 450 萬美元 ARR；營收全是本人口述、沒有第三方佐證 |
| 2026-11-27 | [LINE AI 回覆（LineAiReply）](../line-ai-reply.md) | 免 root 的 Android App：攔 LINE 通知 → 丟給 Gemini/OpenAI 擬回覆 → 用通知的 RemoteInput 直接代回，不用開 LINE |
| 2026-11-27 | [幻訊 PhantomCheck](../phantomcheck.md) | Android 防詐訊息管家：攔所有 App 的通知預覽（不觸發已讀）→ 情報預查 + 多 Provider AI 判詐騙，附 Windows 桌面端區網同步 |
| 2026-11-05 | [MUSE Evidence Review Core](../muse-evidence-review-core.md) | 黑客松作品：拿 Meta muse-wonder-1.0 逐句審稿，每句判 SUPPORTED / CONTRADICTED / NOT_ESTABLISHED / NEEDS_HUMAN_REVIEW，引文在本機逐字對回原文；改稿後舊審查自動變 STALE。純 Python 標準函式庫，對 API 金鑰、送出同意、網路出口的防護做得很重 |
| 2026-10-22 | [Wan2GP(WanGP)](../wan2gp.md) | DeepBeepMeep 一人主導的「GPU 窮人」本機生成超級 app:從 Wan2.1 fork 起家,現在一個 Gradio 介面塞進 Wan 2.1/2.2、LTX-2.x、Hunyuan Video、MiniMax H3、Flux、Qwen Image、TTS、音樂、3D 等 277 個模型定義;靠自家 mmgp 做分塊 offload、量化與 VRAM 配置,部分模型 6 GB VRAM 就能跑。內建 Python API + MCP server + 官方 agent skill,Claude Code / Codex 可以直接當遙控器。授權從 Apache-2.0 一路改成自訂的 WanGP Community License 2.0 |
| 2026-09-15 | [VoiceStudio](../voicestudio.md) | 29.5K★、AGPL-3.0 的「本機版 ElevenLabs」——聲音複製、聲音設計、影片配音、聽寫、轉錄、有聲書，16 個 TTS + 11 個 ASR 引擎、646 種語言，全程跑在自己機器上，不用帳號、金鑰、訂閱。Tauri v2 + React + FastAPI，預設接 loopback，內建 AudioSeal 浮水印與 MCP server。repo 本身也是 AI 輔助開發的樣本（CLAUDE.md 18KB、skills/、skills-lock.json） |
| 2026-09-04 | [abogen](../abogen.md) | 土耳其 Deniz Şafak 的 Python 有聲書工廠:把 EPUB/PDF/txt/markdown/字幕檔丟進去,用 Kokoro-82M(82M 參數、Apache-2.0)本機 TTS 生成自然語音,並同步吐出逐句/逐字字幕(SRT/ASS/VTT)。重點不在自研模型,而在完整 pipeline——章節解析、章節標記、M4B 封面/metadata、語音混音、佇列批次、離線下載,外加可插拔 TTS 引擎架構(Kokoro + Supertonic)與 PyQt6 桌面 + Flask Web UI 雙介面;Web UI 還接了 LLM 正規化、多角色配音、Audiobookshelf 整合 |
| 2026-09-02 | [ai-job-search](../ai-job-search.md) | 丹麥地球物理學家失業後打造、建構在 Claude Code / Agent Skills 之上的『fork 到自己機器上跑』求職框架:五維 fit 評分 + 雙硬 gate、drafter-reviewer 雙 agent、會實際編譯 PDF 並逐頁檢查版面 + ATS 文字層驗證的 CV/求職信產生流;刻意不做海投、送出由人。近 4 萬星 MIT |
| 2026-08-18 | [Koharu](../koharu.md) | Rust 寫的本機優先漫畫翻譯器,把偵測→OCR→修復→翻譯→排版→PSD 匯出串成 staged ML pipeline;更關鍵的是內建一個 in-process、OAuth 打 ChatGPT Codex backend 的 agent,用 function-calling tool + revision-safe 編輯驅動整個翻譯專案 |
| 2026-08-04 | [lecture-to-notes](../lecture-to-notes.md) | 演講／研習錄影 → 結構化「可溯源」筆記 + 影片-逐字稿-摘要三向同步的 HTML 檢視器；本機 GPU pipeline(Whisper·投影片抽取·OCR·VLM),Claude Code skill + CLI |
| 2026-08-03 | [pdf-inspector](../pdf-inspector.md) | Firecrawl 開源 Rust PDF 解析器 — 免 OCR 分類文字/掃描檔，200ms 內轉乾淨 Markdown |
| 2026-07-28 | [AI Real Estate Assistant](../ai-real-estate-assistant.md) | 單人（1314/1400 commits）做出 6 萬行、7000 測試、13 個 LLM provider 的房產 RAG 搜尋平台，MIT 授權 + 明碼標價的 open-core 漏斗（Pro $29/mo）；最值得看的是它把「Render 免費層 512MB 逼出的 lazy import hack」連同「這不是最佳實踐」一起寫進 README |
| 2026-06-12 | [LINE Chatbot Boilerplate](../line-chatbot-boilerplate.md) | 用 decorator 註冊指令、Redis 存對話狀態的早期 LINE chatbot Python boilerplate（Wit.ai NLU、Yeoman 產生器） |
| 2026-06-11 | [AI 虛擬人 Widget（ai-avatar-bot）](../ai-avatar-bot.md) | 一行 <script> 嵌入任何網站的右下角 Live2D 語音 AI 虛擬人 widget：皮（角色模型）／肉（引擎）／內容（知識庫）三分離，預設純前端、零後端、零金鑰，語音用瀏覽器內建、可選配神經語音 |
| 2026-05-29 | [Trend Monitor](../trend-monitor.md) | dongzhang84 個人專案，每日自動聚合 6 個 AI/科技趨勢來源（Product Hunt/Toolify/TAAFT/Chrome ExtensionStore/GitHub Trending/HN），email + GitHub Pages dashboard 雙輸出，亮點是「Indie Opportunity Analysis」對每個產品做 4 維評分 + 前 5 名 8 題深度分析 |
| 2026-05-25 | [notebooklm-py](../notebooklm-py.md) | teng-lin 非官方 NotebookLM Python API + agentic skill，15k stars/4.5 個月，CLI/Python/Claude Code/Codex/OpenClaw 三入口，能解鎖 web UI 沒有的批次下載/PPTX/JSON 心智圖等隱藏能力 |
| 2026-05-19 | [OpenHuman](../openhuman.md) | tinyhumansai 的個人 AI 桌面助理，Rust+Tauri 桌面 mascot 會說話/開會、118+ OAuth 整合 20 分鐘自動 fetch、Memory Tree + Obsidian Wiki 在地持久記憶 |
| 2026-05-14 | [LINE Bot Multimodal RAG (kkdai)](../linebot-multimodal-rag.md) | kkdai 的 LINE Bot + Gemini File Search API 多模態 RAG 範例，靠 metadata_filter 在單一 store 做多租戶隔離、Cloud Run 部署 |
| 2026-05-05 | [FlyAI Skill](../flyai-skill.md) | 阿里巴巴飛豬出品的 Claude Code / OpenClaw skill，把 Fliggy 機票飯店景點門票庫存接到 coding agent，2 個月衝 590 stars |
| 2026-04-14 | [tw-house-ops](../tw-house-ops.md) | 台灣看房 AI 管線 — Claude Code 驅動，自動掃描 591/信義/永慶，評估、追蹤、議價一條龍 |
| 2026-04-13 | [n8n-workflows](../n8n-workflows.md) | 4,343 個免費 n8n 自動化工作流模板庫 — 從 AI Agent 到行銷自動化，一鍵匯入即用 |
| 2026-04-10 | [AppFlowy — 開源 AI 協作工作區](../appflowy.md) | 開源 Notion 替代品 — Flutter + Rust 打造，支援本地 AI、自架部署、資料自主 |
| 2026-04-10 | [Cabinet — AI-First 知識庫與新創作業系統](../cabinet.md) | AI-first 知識庫 + 新創 OS — Markdown on disk、AI Agent 團隊、排程任務、自架部署 |
| 2026-04-02 | [Career-Ops](../career-ops.md) | Claude Code 驅動的 AI 求職系統 — 14 個 skill modes、A-F 評分、ATS 履歷生成、批次處理 740+ 職缺 |
| 2026-04-02 | [MemPalace](../mempalace.md) | Milla Jovovich 的 AI 記憶宮殿系統 — 本地 ChromaDB 全文儲存 + 空間隱喻導航，96.6% LongMemEval |
| 2026-03-31 | [ITA Matrix 機票搜尋引擎](../ita-matrix.md) | Google 旗下最強機票研究引擎——Routing Code + Extension Code + 日曆比價 + Open Jaw，Skyscanner 做不到的進階查詢全靠它 |
| 2026-03-30 | [Deep-Live-Cam](../deep-live-cam.md) | 開源即時 AI 換臉工具 — 單張照片即可驅動 |
| 2026-03-30 | [OpenClam](../openclam.md) | 台灣資安研究員開發的開源惡意程式分析工具 |
| 2026-03-30 | [OpenDataLoader PDF](../opendataloader-pdf.md) | Hancom 開源 PDF 資料載入器 — LangChain 整合、Benchmark 第一 |
| 2026-03-30 | [Ramp AI Agents — $32B 公司如何讓 AI Agent 主導一切](../ramp-ai-agents.md) | Ramp $32B 公司如何讓 AI Agent 主導 30% 的 PR |
