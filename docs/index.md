# Research Memo

研究與整理感興趣的技術專案、架構模式與工具鏈。

<div class="stats-bar">
  <div class="stat"><div class="stat-num">292</div><div class="stat-label">研究筆記</div></div>
  <div class="stat"><div class="stat-num">12</div><div class="stat-label">主題分類</div></div>
  <div class="stat"><div class="stat-num">2026-12-30</div><div class="stat-label">最近更新</div></div>
</div>

## 分類導覽

<div class="grid cards" markdown>

-   :material-robot-outline:{{ .lg .middle }} **AI Agent 框架**

    ---

    33 篇筆記

    [:octicons-arrow-right-24: 前往](topics/agent-frameworks.md)

-   :material-code-tags:{{ .lg .middle }} **Coding Agent 工具**

    ---

    91 篇筆記

    [:octicons-arrow-right-24: 前往](topics/coding-agent-tools.md)

-   :material-chart-line:{{ .lg .middle }} **量化交易**

    ---

    53 篇筆記

    [:octicons-arrow-right-24: 前往](topics/quant-trading.md)

-   :material-bullhorn-outline:{{ .lg .middle }} **社群行銷**

    ---

    5 篇筆記

    [:octicons-arrow-right-24: 前往](topics/social-marketing.md)

-   :material-palette-outline:{{ .lg .middle }} **AI 創作資源**

    ---

    10 篇筆記

    [:octicons-arrow-right-24: 前往](topics/ai-creative.md)

-   :material-apps:{{ .lg .middle }} **AI 應用**

    ---

    33 篇筆記

    [:octicons-arrow-right-24: 前往](topics/ai-apps.md)

-   :material-radar:{{ .lg .middle }} **OSINT / 情報工具**

    ---

    2 篇筆記

    [:octicons-arrow-right-24: 前往](topics/osint.md)

-   :material-book-open-variant:{{ .lg .middle }} **軟體工程知識**

    ---

    4 篇筆記

    [:octicons-arrow-right-24: 前往](topics/software-engineering.md)

-   :material-wrench-outline:{{ .lg .middle }} **開發工具**

    ---

    14 篇筆記

    [:octicons-arrow-right-24: 前往](topics/dev-tools.md)

-   :material-puzzle-outline:{{ .lg .middle }} **Agent Skills**

    ---

    5 篇筆記

    [:octicons-arrow-right-24: 前往](topics/agent-skills.md)

-   :material-star-outline:{{ .lg .middle }} **資源彙整 / Awesome List**

    ---

    10 篇筆記

    [:octicons-arrow-right-24: 前往](topics/awesome-lists.md)

-   :material-school-outline:{{ .lg .middle }} **學習資源**

    ---

    32 篇筆記

    [:octicons-arrow-right-24: 前往](topics/learning.md)

</div>

---

## 研究更新

最近新增或整理完成的研究筆記。

<div class="grid cards" markdown>

-   :material-shield-half-full:{{ .lg .middle }} **Orus：能在 production 活下來的 AI Agent**

    ---

    `2026-12-30` 法國保險新創 Orus 的 CTO 拆解一個真的在寄掛號信的 agent：LLM 只處理模糊輸入，能做什麼由程式決定，每個對外動作都過人審＋最後一道程式檢查。難得把難看的數字也公布（六週 659 次審核只有 60% 原封不動通過）；但每個結案平均還要升級人工 1.12 次，省了多少工時沒講

    [:octicons-arrow-right-24: 閱讀筆記](orus-agents-in-prod.md)

-   :material-layers-triple-outline:{{ .lg .middle }} **WBD 企業 Agent 平台（AWS AgentCore + SAP 案例）**

    ---

    `2026-12-30` 華納兄弟探索（WBD）用 100 天在 AWS 上做出兩個修 SAP 財務錯誤的 agent，再把身分、記憶、稽核、guardrails 抽成共用 ADK，中間放一層唯讀的企業語意層。分層和「context 五層」很值得抄；但「之後只要幾天」沒有給任何實例或天數，語意層六個 namespace 只有採購做出來，發票 agent 四個半月只處理了 563 張

    [:octicons-arrow-right-24: 閱讀筆記](wbd-agentic-framework-aws.md)

-   :material-sword-cross:{{ .lg .middle }} **Agent Sprite Forge**

    ---

    `2026-12-29` 11K stars 的 2D 遊戲素材 skill 組：一句話做出角色、動作、地圖，甚至瀏覽器能玩的小遊戲。圖交給 Codex／Grok／Antigravity 或 API 畫，去背、對齊像素格、鎖色盤、抓滑步這些用確定性的 Python 處理。Claude Code 只能當導演，要另外配一個會畫圖的；環境裡有 API key 就會直接花錢不再問，預設也沒有上限

    [:octicons-arrow-right-24: 閱讀筆記](agent-sprite-forge.md)

-   :material-sword-cross:{{ .lg .middle }} **Agent Sprite Forge（2D 遊戲素材 Skill 組）**

    ---

    `2026-12-29` 一包五個 skill，把一句需求變成 2D 遊戲的角色、動畫、地圖和可玩頁面。圖由 Codex／Grok／Antigravity 或 API 畫，Python 負責去背、對位、檢查和匯出。審查 🟡：沒發現惡意行為，但環境裡有 API key 就會直接付費生圖，預設沒有上限

    [:octicons-arrow-right-24: 閱讀筆記](skill-agent-sprite-forge.md)

-   :material-web:{{ .lg .middle }} **ego lite**

    ---

    `2026-12-22` 29K stars 的 agent 專用瀏覽器：一個 Chromium 分出很多 Space，agent 在背景開自己的分頁、用你真的登入狀態做事，你照常上網不被搶滑鼠。agent 不下指令列命令，而是一次寫一段 JS 跑完多步驟。開源的只有連接層和 skill，瀏覽器本體閉源；macOS 安裝腳本不驗簽章還拔掉 quarantine，使用說明也沒提防範網頁裡的 prompt injection

    [:octicons-arrow-right-24: 閱讀筆記](ego-lite.md)

-   :material-hub-outline:{{ .lg .middle }} **Studio Apps Connector Hub**

    ---

    `2026-12-21` 一個 Cloudflare Worker 用網域分流掛七個印度向的 Meta Muse connector（GST、退款追蹤、收款催帳、求職、考試、帳單），大部分回寫死的 demo 資料。架構和「Muse 讀 Gmail、自家 API 只負責解析」的分工可以參考；但驗證用公開的 demo token、使用者身分直接信 header，線上的訂單資料任何人都能讀寫

    [:octicons-arrow-right-24: 閱讀筆記](studioapps-connector-hub.md)

-   :material-lightbulb-on-outline:{{ .lg .middle }} **Use of Muse(Meta Muse 指南)**

    ---

    `2026-12-21` Use of Muse 是 Tyler Blake 經營的 Meta Muse 真實使用案例社群目錄(317 筆、14 分類,與 Meta 無關),guides 區有 57 篇繁中指南,每篇固定用目錄裡 7 個真實故事加可複製 prompt 教一件事:省錢、旅遊、收件匣、小生意、定價、安全,還有跟 ChatGPT/Claude/Gemini/Perplexity 的對決。跟 shipwithmuse 比,這裡只收個人 agent 的生活/工作案例,沒有 Glimmer 本地模型、benchmark 與開發者生態;案例一樣是單一貼文自述、未獨立驗證

    [:octicons-arrow-right-24: 閱讀筆記](useofmuse.md)

-   :material-wrench-outline:{{ .lg .middle }} **Muse Trades**

    ---

    `2026-12-21` 給 Meta Muse 用的 HVAC／水電報價預約 API：報價區間、鎖時段 15 分鐘、收訂金、成立預約，一千行 Next.js。最值得抄的是 llms.txt 那份給 agent 的操作守則；但資料全放記憶體、時區用 UTC、店家後台沒驗證，旗艦案例「冷氣壞了」還會讓預約不佔時段，可以被重複訂走

    [:octicons-arrow-right-24: 閱讀筆記](muse-trades.md)

-   :material-lightbulb-on-outline:{{ .lg .middle }} **Museable(musecase.dev)**

    ---

    `2026-12-21` Museable(musecase.dev)是獨立經營的 Meta Muse 使用案例畫廊,2026-12-21 首頁標示 1,227 筆真實案例(llms.txt 寫 1,330 筆貼文),18 個生活化分類:省錢、旅遊、理財、家庭、健身、藝術、電影、迷因等,另有約百個 connectors 目錄、瀏覽量排行榜與架構部落格。跟 shipwithmuse 比少了 Glimmer 本地模型與 benchmark,跟 Use of Muse 比規模大得多但沒有 guides 與繁中版;案例一樣是單一貼文自述、未獨立驗證,卡片流混贊助與廣告

    [:octicons-arrow-right-24: 閱讀筆記](musecase.md)

-   :material-lightbulb-on-outline:{{ .lg .middle }} **shipwithmuse(Meta Muse 使用案例)**

    ---

    `2026-12-21` shipwithmuse 是 Mohith Kumar 整理的 Meta Muse 使用案例目錄,2026-12-21 收錄 1,249 筆,每筆附原始貼文/repo/影片連結。最大類是生活跑腿(259 筆):議價帳單、退費、訂閱稽核、訂票;其次是本地開源模型 Glimmer(200)、寫程式與開發工具(192)、benchmark 與研究(146)。案例多為單一貼文自述、未獨立驗證,適合找靈感與看 Muse 能做什麼,不適合當成效證據

    [:octicons-arrow-right-24: 閱讀筆記](shipwithmuse.md)

-   :material-account-network-outline:{{ .lg .middle }} **RiiCH（LINE ＋ AI 人脈助理）**

    ---

    `2026-12-18` 台灣「人脈數據」出的 Electron 桌面 App：用 linejs 偽裝 Android 副裝置接個人 LINE，開本機 MCP 給你的 Claude Code／Claude 桌面版／Codex 建人脈檔案、列待回、代發訊息；「商機時報」借 LINE 的 X25519 E2EE 金鑰做好友間加密配對。閉源、Mac 未簽章，已拆包讀原始碼確認

    [:octicons-arrow-right-24: 閱讀筆記](riich.md)

-   :material-ferry:{{ .lg .middle }} **NautilusTrader**

    ---

    `2026-12-14` 32K stars 的事件驅動交易引擎，回測和實盤用同一份策略碼。2026-08 起整個搬到 v2：拿掉 Cython，核心全改 Rust、Python 改用 PyO3 綁定，v1 只剩約三個月的資安修補。v2 還在 RC（rc11），pip 不加 --pre 會裝到 API 不相容的 v1；開源範圍刻意只做單機，不做 UI、分散式回測和 AI/ML 工具

    [:octicons-arrow-right-24: 閱讀筆記](nautilus-trader.md)

-   :material-robot-industrial-outline:{{ .lg .middle }} **Blave Agent（資安審查）**

    ---

    `2026-12-09` 台灣 Blave 做的開源桌面 app（Apache-2.0）：讓 Claude Code / Codex 把交易想法寫成策略、回測、接 8 家加密貨幣交易所和永豐、群益、統一期貨自動下單。資安設計少見地認真，LLM 金鑰和帳號 token 都走本機轉送不讓 agent 碰到，讀網頁的排程回合沒有 shell；但聊天回合是 bypassPermissions，交易所金鑰明文放在 agent 讀得到的 .env，遙測預設開啟

    [:octicons-arrow-right-24: 閱讀筆記](blave-agent.md)

-   :material-finance:{{ .lg .middle }} **OpenBB（Open Data Platform）**

    ---

    `2026-12-09` 76K stars 的開源金融資料平台，2026-09 的 V5 把授權從 AGPL 改成 Apache-2.0、改名 Open Data Platform，但同時把 yfinance、FMP 等 16 個 provider 移出 repo。實測 pip install openbb 後 README 第一個範例就 AttributeError；補上 routers 後預設的 Cboe 回 403，TMX 的 AAPL 是加幣 CDR。要拿美股價格得另裝 AGPL 的 openbb-yfinance

    [:octicons-arrow-right-24: 閱讀筆記](openbb.md)

-   :material-quadcopter:{{ .lg .middle }} **3D 真實地圖 FPV 運鏡提示詞查證**

    ---

    `2026-12-09` 社群流傳的「3D 真實地圖 → Blender FPV 穿越機 → Colab L4 算圖 → AI 實拍化」一鍵提示詞查證：Blender 參數都合法、Gemini Omni 真的存在，但 pip 的 colab-cli 是裝錯套件（官方是 google-colab-cli）、Veo 不能吃外部影片做 v2v、Blender 4.2 已 EOL、OSM 給的只是建物輪廓加少量高度

    [:octicons-arrow-right-24: 閱讀筆記](osm-blender-fpv-prompt.md)

-   :material-account-tie-outline:{{ .lg .middle }} **靠幫企業導入 AI 年收 450 萬美元（Mixergy 訪談）**

    ---

    `2026-12-09` Mixergy 訪談 GenAIPI 創辦人 Jon Cheney：用「兼職 AI 長」月費 1.5~2 萬美元包企業導入 AI，自稱一年多做到 450 萬美元 ARR；營收全是本人口述、沒有第三方佐證

    [:octicons-arrow-right-24: 閱讀筆記](mixergy-ai-implementation-4-5m.md)

-   :material-language-python:{{ .lg .middle }} **J.P. Morgan Python Training**

    ---

    `2026-12-09` 摩根大通給交易員和業務分析師的 Python 入門課，14.5K stars、Apache-2.0：10 本 notebook 從 Jupyter 基礎一路到用 Monte Carlo 算 straddle、拿 Alpha Vantage 財報算 Altman Z'' 信用評等。2026-08 剛翻新到 Python 3.11，但 lockfile 漏了 lxml、missingno，perspective 5.x 也拿掉了 psp，好幾本照著跑會壞

    [:octicons-arrow-right-24: 閱讀筆記](jpmorgan-python-training.md)

</div>

[查看研究索引](news.md)
