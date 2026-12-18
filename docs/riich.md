---
date: "2026-12-18"
category: "AI 應用"
card_icon: "material-account-network-outline"
oneliner: "台灣「人脈數據」出的桌面 App：用「登入中的裝置」接個人 LINE，丟給你自己的 Claude / ChatGPT 建人脈檔案、列待回訊息、畫人脈圖，另有跨用戶加密配對的「商機時報」。閉源、免費、Mac 版沒簽章，LINE 帳號被限制的風險由使用者自負"
tags:
  - taiwan
  - automation
  - privacy
---

# RiiCH（LINE ＋ AI 人脈助理）研究筆記

## 資料來源

| 項目 | 連結 |
|------|------|
| 官網（研究入口 `#ai`） | <https://riich.net/#ai> |
| 隱私權政策（2026-12-15 更新） | <https://riich.net/privacy/> |
| 使用條款（2026-12-15 更新） | <https://riich.net/terms/> |
| 安裝檔與更新 feed | <https://github.com/AI-GO-APP/riich-releases> |
| 同組織的舊作 line-bridge（公開原始碼） | <https://github.com/AI-GO-APP/FDE-URfit-Personal-LINE-Manager> |
| 同組織的 local-token-buffet-bridge（用自己的 Claude Code／Codex 訂閱當 API） | <https://github.com/AI-GO-APP/local-token-buffet-bridge> |

> 只讀了官網、政策條款和 GitHub 上的公開資料。**沒有下載或安裝 App**，原始碼不公開（releases README 寫「程式碼在另一個 repo」），所以下面講到內部實作的地方都是推測，會標出來。

## 這是什麼

營運公司是「人脈數據股份有限公司」（官網只寫公司名，沒有地址、統編或準據法）。GitHub 發行帳號是 `AI-GO-APP`，跟 AI GO 一系列 skill／接案 repo 放在同一個 org。

RiiCH 是 Windows／Mac 桌面 App，賣點一句話：**把你的個人 LINE 接上你自己的 ChatGPT 或 Claude**。它自己沒有 AI，分析全用使用者的 AI 帳號額度，所以「免費」。

官網 `#ai` 區塊（「LINE ＋ AI」）就是 Hero 加第一個功能區，沒有外部連結，內容如下：

| 功能 | 官網說法 |
|------|---------|
| 人脈檔案自動整理 | 每個有往來的人一份檔案：是誰、哪家公司、怎麼認識、最近在談什麼。使用者自己改過的欄位 AI 不會蓋掉 |
| 該回的不會漏 | 列出還沒回的訊息和答應過的事，在 LINE 回了就自動劃掉 |
| 一句話交代 | 直接問「這週誰在等我回覆？」「上個月誰問過報價？」；要代發訊息時 AI 會先確認對象和內容 |
| 照你的語氣草擬回覆 | Hero 的示範對話就是 AI 列出 3 個待回的人，再問要不要幫你草擬 |
| 人脈圖 | 用最近 30 天的 LINE 往來畫：內圈直接往來、中圈間接、外圈常一起出現的群組；越常聊越靠近、頭像越大，也能問 AI「我想找會計師，誰能幫我介紹？」 |
| 不另收 AI 費用 | 「RiiCH 沒有自己的 AI」，用你自己的 Claude（含 Claude 桌面版）或 ChatGPT |

第二個功能「商機時報」不在 `#ai` 裡，但跟 AI 分析綁在一起：AI 從你的私人對話推出「朋友在找婚禮攝影師」「陳小華認識的人可能需要 AI 導入」這類需求，你可以按一下請朋友牽線。對方身分對你隱藏，配對用「只有你們兩台電腦算得出來的加密配對碼」。

## 官網描述的資料流

```
手機 LINE ──掃 QR──▶ RiiCH（「登入中的裝置」，跟 LINE 電腦版同一種身分）
                         │  收發訊息、下載附件／頭像（經 LINE 伺服器）
                         ▼
                 本機儲存：對話、人脈檔案、待回清單（LINE 登入資料加密存放）
                         │
          ┌──────────────┼───────────────────────┐
          ▼              ▼                       ▼
  你的 Claude / ChatGPT   RiiCH 雲端（可關）        更新站
  （分析對話，走你的帳號）  商機配對碼、產品分類、       GitHub Releases
                         加密邀請、介紹結果；錯誤回報   + policy.json
```

## 技術拆解

RiiCH 閉源，安裝檔也沒拆（研究時不下載打包好的執行檔）。下面是用三種證據拼出來的，每一層都標了把握程度：

- **直接證據**：官網、隱私權政策、`riich-releases` 的更新 metadata（`releases.*.json`、`RELEASES`、`policy.json`）。
- **同團隊的公開原始碼**：`AI-GO-APP` 組織下的 [line-bridge](https://github.com/AI-GO-APP/FDE-URfit-Personal-LINE-Manager)（2026-07，LINE 個人帳號接成本機 API）和 [local-token-buffet-bridge](https://github.com/AI-GO-APP/local-token-buffet-bridge)（用自己的 Claude Code／Codex 訂閱當 API）。這兩個剛好是 RiiCH 的兩半。
- **推論**：行為對得上、但沒有原始碼可以確認的部分。

### 1. LINE 端：驅動官方 LINE Chrome 擴充功能（推論，把握高）

LINE 個人帳號沒有 API。可行的路只有三條：攔手機通知（[LINE AI 回覆](line-ai-reply.md) 的做法）、逆向 LINE 私有協定、或自動化一個官方客戶端。RiiCH 說「掃 QR 後手機的『登入中的裝置』會看到 RiiCH」「同帳號一次只能一台電腦」，這是官方桌面型客戶端的行為，跟 line-bridge 的路線一致。line-bridge 原始碼寫得很清楚怎麼做：

| 環節 | line-bridge 的做法 |
|------|------------------|
| 客戶端 | 自動下載 Chrome for Testing，載入**未修改的官方 LINE Chrome 擴充 v3.6.1**（擴充 id `ophjlpahpchlmihnnnihgmmeilfjmjjc`），Selenium + CDP 控制；支援 headless，會把 UA 裡的 `HeadlessChrome` 抹掉 |
| 收訊息 | 用 `Page.addScriptToEvaluateOnNewDocument` 在 LINE 自己的 JS 之前注入 hook，包住 `EventSource`／`XMLHttpRequest`／`fetch`，攔 `/api/operation/receive` 這條 SSE 長連線。operation `type` 25 = 自己送出、26 = 收到；`toType` 0 = 1:1、1 = 聊天室、2 = 群組 |
| 1:1 解密 | 1:1 走 Letter Sealing 端對端加密，SSE 只拿得到密文 `chunks`（`e2eeMark: "2"`），金鑰在擴充內部。解法是兩段式：SSE 拿「誰、何時、訊息 id」，明文從**聊天列表 DOM 的預覽文字**讀（不開聊天室所以不會已讀）。群組不走 Letter Sealing，operation 裡直接有 `text` |
| 送訊息 | 導到 `#/friends/<mid>` 或 `#/chats/<mid>`，輸入框在 `<textarea-ex>` 的 shadow root 裡，用原生 value setter + `input` 事件繞過 React 受控元件，再攔 `TalkService/sendMessage` 的回應，`code === 0` 才算送成功 |
| 登入保存 | 登入態只要兩樣：`line-chrome-gw.line-apps.com` 的 `lct` cookie，加上 localStorage 裡 `lcs_` 開頭的鍵（含 E2EE 金鑰）。`lct` 是 session cookie，Chrome 一關就沒，所以每次啟動都從本機備份灌回去；灌的時候先斷網，免得擴充初始化把值蓋掉 |

對照 RiiCH 的說法：「LINE 登入資料加密存在電腦」＝這組 `lct` + `lcs_*`（Mac 上放鑰匙圈，所以更新後才會問「RiiCH 要使用鑰匙圈」）；「關機期間的訊息下次打開會盡量補上」＝擴充重新連線後的同步，補不補得齊看 LINE；Mac 安裝檔約 126 MB、Win full 套件 151 MB，塞得下一個 Chromium。

兩個值得注意的出處問題：line-bridge 的 `NOTICE.md` 寫擴充檔是從第三方工具 `LINE_Auto_windows_0.6.2.exe` 解包拿到的，著作權屬 LY Corporation，並寫「不要公開散佈這個 repo，目前是 private」；但這個 repo 現在是**公開的**（2026-12-18 查，`private: false`）。同一份文件也直接承認「以 Selenium/CDP 驅動官方擴充功能，這違反 LINE 服務條款，帳號有被停權的風險」。

### 2. 本機資料層：人脈檔案、待回清單、人脈圖（推論，把握中）

收到的 operation 本身就有 `from`、`to`、`toType`、`createdTime`，這些欄位就夠做出大部分功能，不一定要 AI：

- **待回清單**：對方最後一則訊息（type 26）之後，你沒有送出（type 25）就是「待回」；你在 LINE 回了就劃掉。這跟官網「在 LINE 回了就自動劃掉」完全對得上，是純規則判斷。「答應過的事」才需要 AI 從內容抽。
- **人脈圖**：最近 30 天的往來次數決定距離和頭像大小；「中圈間接往來」「外圈常一起出現的群組」可以從群組成員共現算出來。圖本身是統計，AI 只負責回答「誰能幫我介紹會計師」這種問題。
- **人脈檔案**：公司、怎麼認識、最近在談什麼，這部分要 AI 讀對話摘要。「你改過的欄位 AI 不會蓋掉」代表每個欄位有記來源（人工 vs AI），更新時跳過人工欄位。

### 3. AI 端：用你的訂閱，而且是你的額度（推論，把握中）

官網有兩句話是關鍵：「需要 Claude 或 ChatGPT 的帳號，**分析對話會用到你方案的額度**」，以及「Claude（**包含 Claude 桌面版**）與 ChatGPT，在 RiiCH 裡按一下就能接上」。「方案額度」指的是訂閱方案，不是 API key 計費。同一團隊的 local-token-buffet-bridge 正是在做這件事：在本機呼叫已登入的 **Claude Code／Codex CLI**，拿使用者的 Claude／ChatGPT 訂閱額度當推論來源（Codex CLI 是用 ChatGPT 帳號登入的，這也解釋了為什麼寫「ChatGPT」而不是「OpenAI API」）。

所以我猜 RiiCH 有兩條 AI 路徑：

1. **背景分析**（建人脈檔案、抽待辦、推商機）：RiiCH 在本機叫 Claude Code／Codex CLI 跑，吃的是你的訂閱額度。
2. **互動問答**（「這週誰在等我回覆？」「幫我回王經理」）：在 Claude 桌面版裡問，最合理的接法是 RiiCH 幫你在 Claude Desktop 註冊一個**本機 MCP server**，提供查人脈、查待回、送訊息這類工具。「代發前會先確認」可以是 MCP 工具呼叫時客戶端跳出的確認，也可以是 RiiCH 自己的確認框。ChatGPT 桌面版怎麼接，我找不到依據。

這一層沒有任何直接證據，官網只講結果。

### 4. 商機時報的加密配對（推論，把握低）

官網說配對碼「只有你們兩台電腦算得出來」，雲端只有「去識別的配對碼、產品分類與加密的邀請」。最簡單符合這個描述的設計是：兩邊都知道對方的 LINE mid（使用者 ID），所以各自算 `hash(排序後的兩個 mid)` 當配對碼上傳，伺服器看到同一個碼出現兩次，就知道「這兩台 RiiCH 是朋友」，但不知道是誰；邀請內容用從這組 mid 推出的金鑰加密，只有兩端解得開。

如果真是這樣，它的限制是：mid 不是秘密（LINE 本身、任何跟你同群組的人都看得到），所以「只有你們兩台算得出來」比較準確的說法是「RiiCH 伺服器手上沒有 mid 就算不出來」。實際協定沒公開，可能比這個嚴謹，也可能更鬆，外人沒辦法驗證。

### 5. 打包與發行（直接證據）

- Release 檔案是 `*.nupkg`（full + delta）+ `releases.{win,osx}.json` + `RELEASES` + `Setup.exe/.pkg` + `Portable.zip`，這是 **Velopack** 的格式，metadata 裡 `PackageId` 是 `RiiCH`，每個套件都有 SHA1／SHA256。delta 更新只有幾百 KB（v0.3.6 Mac delta 347 KB vs full 130 MB）。
- 同團隊的 token-buffet-bridge 寫明 Windows 用「PyInstaller + Velopack + 系統 WebView2」、Mac 用「Cocoa／WKWebView 管理視窗」，RiiCH 很可能是同一套殼（Python 後端 + WebView UI），但沒拆包確認。
- `policy.json` 的 `minVersion`：低於這個版本的 RiiCH「停止連線、只留更新」，是遠端強制升級／停用的開關，目前值 `0.0.0`。
- `riich-releases` 2026-12-13 建立，到 12-16 出了 v0.3.0～v0.3.6 共 7 版（Win 3 版、Mac 4 版，版本號共用、各平台跳號）。Mac v0.3.6 的 Setup.pkg 下載數 93（2026-12-18 查）。
- Mac 版沒有 Apple 簽章，要到「隱私權與安全性」按「仍要打開」；不支援 Intel Mac。

### 整體架構

```
手機 LINE ──掃 QR──▶ 官方 LINE Chrome 擴充（內嵌 Chromium，CDP 控制）
                        │ SSE /api/operation/receive  ← JS hook 攔事件
                        │ 聊天列表 DOM               ← 讀 1:1 解密後的明文
                        ▼
                RiiCH 本機程式（推測 Python + WebView）
                ├─ 本機資料：對話、人脈檔案、待回清單、人脈圖
                ├─ LINE 憑證 lct + lcs_* → 鑰匙圈／加密檔
                ├─▶ Claude Code / Codex CLI（你的訂閱額度）  背景分析
                ├─▶ 本機 MCP server ◀─ Claude 桌面版           互動問答、代發
                ├─▶ RiiCH 雲端（可關）：配對碼、產品分類、加密邀請、錯誤回報
                └─▶ GitHub Releases：Velopack 更新 + policy.json 版本下限
```

## 資料流：官網說法 vs 政策原文

首頁和 FAQ 的說法是「訊息只存在你的電腦」「聊天內容不會上傳到 RiiCH，只有 AI 分析時經由你的 Claude/ChatGPT 送到那家 AI 公司」。對照隱私權政策，實際會離開電腦的東西有：

| 去哪 | 送什麼 | 能關嗎 |
|------|--------|--------|
| LINE 伺服器 | 收發訊息、附件、頭像（本來就要經過 LINE） | 不能 |
| Anthropic / OpenAI | 被分析的對話內容，依你跟 AI 公司的合約 | 不用 AI 就沒功能 |
| RiiCH 雲端（商機） | 加密配對碼、你登記的產品分類、「這位朋友可能在某分類有商機」標記、加密的邀請內容、介紹結果 | 可以 |
| RiiCH（錯誤回報） | App 版本、OS、錯誤內容、最近的事件名稱；回報表單裡你自己打的字 | 可以 |
| 更新站 | 檢查與下載新版 | 沒說 |

所以「聊天內容不上 RiiCH」這句話在字面上大致成立，有兩個模糊地帶：

1. 「加密的邀請內容」是什麼沒定義，邀請是 AI 從對話推出來的，內容會不會帶到對話片段，政策沒排除。
2. 「這位朋友可能在某分類有商機」這個標記本身就是從私人對話推論出來的資訊，雖然去識別，但它確實離開了電腦。

另外，政策**沒寫任何保存期限**，雲端資料要寄信請公司刪；錯誤回報用哪家服務、網站託管在哪也沒寫。使用條款沒有準據法和管轄法院。

## 風險

- **LINE 帳號被限制**：官網和條款都明講 LINE 可能限制這類程式，「可能造成連線中斷或帳號受到限制」，使用者「了解並自行承擔這項風險」。用個人 LINE 做生意的人，帳號被鎖的代價很高。
- **閉源 + 未簽章 + 要鑰匙圈永遠允許**：這個 App 手上有 LINE 登入憑證（等同帳密）、全部聊天紀錄，又能透過 AI 代發訊息。原始碼看不到，Mac 版沒經 Apple 公證，又請你給鑰匙圈永久授權，信任全靠開發商一面之詞。
- **朋友的隱私**：被分析的是你跟朋友的對話，朋友沒同意過把聊天內容送給 Anthropic/OpenAI，也沒同意被拿去推「他可能需要什麼產品」。條款只把責任丟給使用者（「尊重朋友的意願與隱私」）。
- **AI 代發訊息**：有「先確認」這道關，但走的是你的 AI 客戶端，提示注入（例如對方傳一段指令進來）會不會繞過，官網沒交代。
- **遠端停用開關**：`policy.json` 的 `minVersion` 可以讓舊版直接斷線。拿來推安全修補是合理的，但也代表開發商隨時能停掉你的 App。

## 跟其他 LINE 個人帳號方案比較

| | RiiCH | [LINE AI 回覆](line-ai-reply.md) | line-bridge（同組織舊作） |
|---|---|---|---|
| 平台 | Win / Mac 桌面 | Android | 任何能跑 Python + Chrome 的機器 |
| 接 LINE 的方式 | 「登入中的裝置」（推測同 line-bridge：自動化官方 Chrome 擴充） | 攔系統通知 + RemoteInput 代回 | Selenium 驅動官方 LINE Chrome 擴充 |
| 看得到歷史對話 | 可以（建人脈檔案靠這個） | 不行，只看得到通知文字 | 可以 |
| AI | 使用者自己的 Claude / ChatGPT | 自填 Gemini / OpenAI key | 無，只給 HTTP API |
| 原始碼 | 閉源 | 開源 GPL-3.0 | 開源 |
| 帳號風險 | 官方自己承認有 | 低（不碰 LINE 協定） | 有 |

## 心得

產品切點很準：台灣大量生意跑在個人 LINE 上，LINE 又不開 API，「誰還沒回」「上次跟他聊到哪」是真痛點。「BYO AI」的設計也聰明，RiiCH 不用養推論成本就能免費，而且隱私說法比較好講（資料去的是你本來就信任的 AI 公司）。

但它的技術根基跟 line-bridge 一樣站在 LINE 的灰色地帶，而且閉源、Mac 未簽章、版本一天出好幾版，還在很早期。「商機時報」是整個產品最有商業野心的部分，同時也是隱私最敏感的部分：它把朋友的私人對話推論成「銷售線索」，再跨用戶配對。加密配對碼的設計方向是對的，可是沒公開協定細節，外人無從驗證。

想試的話，我會建議用非主力的 LINE 帳號、把「商機」和「錯誤回報」先關掉，並且在 Claude/ChatGPT 端確認對話資料不會被拿去訓練。
