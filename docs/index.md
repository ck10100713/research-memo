# Research Memo

研究與整理感興趣的技術專案、架構模式與工具鏈。

<div class="stats-bar">
  <div class="stat"><div class="stat-num">279</div><div class="stat-label">研究筆記</div></div>
  <div class="stat"><div class="stat-num">12</div><div class="stat-label">主題分類</div></div>
  <div class="stat"><div class="stat-num">2026-12-09</div><div class="stat-label">最近更新</div></div>
</div>

## 分類導覽

<div class="grid cards" markdown>

-   :material-robot-outline:{{ .lg .middle }} **AI Agent 框架**

    ---

    31 篇筆記

    [:octicons-arrow-right-24: 前往](topics/agent-frameworks.md)

-   :material-code-tags:{{ .lg .middle }} **Coding Agent 工具**

    ---

    90 篇筆記

    [:octicons-arrow-right-24: 前往](topics/coding-agent-tools.md)

-   :material-chart-line:{{ .lg .middle }} **量化交易**

    ---

    52 篇筆記

    [:octicons-arrow-right-24: 前往](topics/quant-trading.md)

-   :material-bullhorn-outline:{{ .lg .middle }} **社群行銷**

    ---

    5 篇筆記

    [:octicons-arrow-right-24: 前往](topics/social-marketing.md)

-   :material-palette-outline:{{ .lg .middle }} **AI 創作資源**

    ---

    9 篇筆記

    [:octicons-arrow-right-24: 前往](topics/ai-creative.md)

-   :material-apps:{{ .lg .middle }} **AI 應用**

    ---

    29 篇筆記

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

    4 篇筆記

    [:octicons-arrow-right-24: 前往](topics/agent-skills.md)

-   :material-star-outline:{{ .lg .middle }} **資源彙整 / Awesome List**

    ---

    7 篇筆記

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

-   :material-language-python:{{ .lg .middle }} **J.P. Morgan Python Training**

    ---

    `2026-12-09` 摩根大通給交易員和業務分析師的 Python 入門課，14.5K stars、Apache-2.0：10 本 notebook 從 Jupyter 基礎一路到用 Monte Carlo 算 straddle、拿 Alpha Vantage 財報算 Altman Z'' 信用評等。2026-08 剛翻新到 Python 3.11，但 lockfile 漏了 lxml、missingno，perspective 5.x 也拿掉了 psp，好幾本照著跑會壞

    [:octicons-arrow-right-24: 閱讀筆記](jpmorgan-python-training.md)

-   :material-chart-line:{{ .lg .middle }} **Retis Terminal 公開測試版（資安審查）**

    ---

    `2026-12-09` 新加坡 Retis AI 的本機投研終端（配對交易、回測、模擬交易、MCP 給 AI 操作）資安審查：原始碼沒找到惡意指令，會裝登入自動啟動項、Mac 關掉 library validation、元件從 PyPI 裝套件但有 hash 鎖

    [:octicons-arrow-right-24: 閱讀筆記](retis-terminal.md)

-   :material-car-outline:{{ .lg .middle }} **Uber：每月評測 100 萬次 Agent Skill 呼叫**

    ---

    `2026-12-09` Uber 工程部落格：一年內從 1 個 skill 長到 5,300+、單月 100 萬次呼叫，他們怎麼管、怎麼評、怎麼省錢。重點是三層 marketplace、spec 先行、5/80/15 的 eval 組成、70~90% 通過率才健康、ablation 對照、讓 agent 自己回報 papercut，還有一堆真實的省錢數字（Code Mode、便宜模型 subagent、把 polling 移出主 session）

    [:octicons-arrow-right-24: 閱讀筆記](uber-agent-skills-evals.md)

-   :material-briefcase-search-outline:{{ .lg .middle }} **遠距工作 / 接案平台整理**

    ---

    `2026-12-09` 社群流傳的 13 個遠距 / 接案 / AI 外包平台查證：求職者全部免費，抽成從 0%（Toptal、Braintrust）到 20%（Fiverr）；DataAnnotation 只收英語系六國，台灣人基本上進不去

    [:octicons-arrow-right-24: 閱讀筆記](remote-work-platforms.md)

-   :material-filmstrip:{{ .lg .middle }} **Editkin**

    ---

    `2026-12-04` 本機優先的 AI 影片剪輯器：EditGraph 單一真相 + 結構化指令，讓 Claude Code / Codex 透過 MCP 剪片；GPL 原始碼凍結在 0.15，0.16 起改免費閉源

    [:octicons-arrow-right-24: 閱讀筆記](editkin.md)

-   :material-bank-outline:{{ .lg .middle }} **投行免費研究報告來源**

    ---

    `2026-11-27` 16 家投行 / 研究機構的公開研究頁實測：免費的是展望、專題、podcast，個股與完整賣方報告全部要客戶登入；附每家值得追的系列與一家自薦的 Substack

    [:octicons-arrow-right-24: 閱讀筆記](bank-research-free-sources.md)

-   :material-shield-search:{{ .lg .middle }} **幻訊 PhantomCheck**

    ---

    `2026-11-27` Android 防詐訊息管家：攔所有 App 的通知預覽（不觸發已讀）→ 情報預查 + 多 Provider AI 判詐騙，附 Windows 桌面端區網同步

    [:octicons-arrow-right-24: 閱讀筆記](phantomcheck.md)

-   :material-message-reply-text-outline:{{ .lg .middle }} **LINE AI 回覆（LineAiReply）**

    ---

    `2026-11-27` 免 root 的 Android App：攔 LINE 通知 → 丟給 Gemini/OpenAI 擬回覆 → 用通知的 RemoteInput 直接代回，不用開 LINE

    [:octicons-arrow-right-24: 閱讀筆記](line-ai-reply.md)

-   :material-notebook-outline:{{ .lg .middle }} **OpenAI Cookbook**

    ---

    `2026-11-23` OpenAI 官方 77K stars 的 API 食譜庫：325 篇條目有 204 篇已封存，真正值得看的是 2026 新增的 Agents API 應用與 11 家 sandbox 整合，加上一份 registry.yaml 驅動整個網站的出版流程

    [:octicons-arrow-right-24: 閱讀筆記](openai-cookbook.md)

-   :material-console-network:{{ .lg .middle }} **Herdr**

    ---

    `2026-11-16` 給 coding agent 用的 tmux：Rust 單一執行檔的終端多工器，能判斷每個 pane 裡的 agent 是 working、blocked 還是 idle，並讓 agent 透過 CLI / socket API 互相派工，8 個月 51k stars

    [:octicons-arrow-right-24: 閱讀筆記](herdr.md)

-   :material-web:{{ .lg .middle }} **Modern Web Guidance（GoogleChrome/modern-web-guidance）**

    ---

    `2026-11-12` Chrome 團隊（加上 Edge、Firefox、MDN）出的 coding agent skill：agent 寫前端前先用本機 CLI 搜 209 篇現代 Web 指南，拿到 dialog、popover、anchor positioning 這類原生寫法和 Baseline 相容資料，避免它照訓練資料寫舊式 JS；官方 eval 說能把通過率從五成多拉到八、九成

    [:octicons-arrow-right-24: 閱讀筆記](modern-web-guidance.md)

-   :material-school-outline:{{ .lg .middle }} **socratic-tutor（Jane Street 蘇格拉底家教 Skill）**

    ---

    `2026-11-12` Jane Street 開源的第一個 agent skill：把 LLM 變成嚴格的蘇格拉底式家教，先診斷程度、拆 0-5 級技能地圖，一次只問一題、答錯不給答案、穿插無預警複習，全部子技能到 4/5 才結業；純 prompt、沒有任何程式碼

    [:octicons-arrow-right-24: 閱讀筆記](skill-socratic-tutor.md)

-   :material-clock-alert-outline:{{ .lg .middle }} **AI On-Duty（AI 自動化工作流：困難部分）**

    ---

    `2026-11-10` 繁中策展影片課，主題是排程與 CI/CD：GitHub Actions、Cloudflare Cron Triggers、把 Claude Code 放進 CI。13 章 49 單元 201 支影片，每個單元對照 2026 官方文件標時效（49 單元查 29 個，17 個已飄移），repo 本身用週排程驗連結、死了自動開 issue

    [:octicons-arrow-right-24: 閱讀筆記](ai-onduty.md)

-   :material-file-check-outline:{{ .lg .middle }} **MUSE Evidence Review Core**

    ---

    `2026-11-05` 黑客松作品：拿 Meta muse-wonder-1.0 逐句審稿，每句判 SUPPORTED / CONTRADICTED / NOT_ESTABLISHED / NEEDS_HUMAN_REVIEW，引文在本機逐字對回原文；改稿後舊審查自動變 STALE。純 Python 標準函式庫，對 API 金鑰、送出同意、網路出口的防護做得很重

    [:octicons-arrow-right-24: 閱讀筆記](muse-evidence-review-core.md)

</div>

[查看研究索引](news.md)
