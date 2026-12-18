---
date: "2026-12-18"
category: "AI 應用"
card_icon: "material-account-network-outline"
oneliner: "台灣「人脈數據」出的 Electron 桌面 App：用 linejs 偽裝 Android 副裝置接個人 LINE，開本機 MCP 給你的 Claude Code／Claude 桌面版／Codex 建人脈檔案、列待回、代發訊息；「商機時報」借 LINE 的 X25519 E2EE 金鑰做好友間加密配對。閉源、Mac 未簽章，已拆包讀原始碼確認"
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
| LINE 客戶端函式庫 linejs（RiiCH 實際使用） | <https://github.com/evex-dev/linejs> |
| 同組織的 local-token-buffet-bridge（用自己的 Claude Code／Codex 訂閱當 API） | <https://github.com/AI-GO-APP/local-token-buffet-bridge> |

> 原始碼不公開（releases README 寫「程式碼在另一個 repo」）。技術拆解是 2026-12-18 下載 Mac v0.3.6 更新套件、解壓讀打包後 JS 得到的，**沒有執行 App**。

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

## 技術拆解（已拆包確認）

2026-12-18 下載 Mac v0.3.6 的 `RiiCH-0.3.6-osx-full.nupkg`（SHA256 `12b1df0e…3346`，跟 `releases.osx.json` 對得上），**只解壓、沒有執行**。它是 Electron app，`Contents/Resources/app/` 沒包成 asar，`dist/main.cjs`（3.7 MB，esbuild 打包）裡保留了 `// src/...` 的原始檔標記，切出來共 56 個 RiiCH 自己的模組、約 8,300 行。下面的檔名都是原始碼路徑。

> 更正：這篇第一版根據同團隊的 line-bridge 推測 RiiCH 是「驅動官方 LINE Chrome 擴充」，拆包後證實**錯了**；「商機配對用 LINE ID 算 hash」的推測也錯了。以下是拆包後的實際做法。

### 技術棧

| 層 | 用什麼 |
|---|---|
| 殼 | Electron（`app.riich.desktop`），React 前端在 `dist/renderer/`，`preload.cjs` 只開一個 `window.riich.call()` IPC |
| LINE 客戶端 | [`@evex-dev/linejs`](https://github.com/evex-dev/linejs)（MIT、544★，自稱「建立 LINE SelfBot 的 JS 函式庫」），底下是 `thrift` + `curve25519-js` + `tweetnacl` + `@noble/ciphers` |
| 本機資料庫 | Node 內建的 `node:sqlite`（`DatabaseSync`） |
| 憑證加密 | Electron `safeStorage`（Mac 是鑰匙圈、Windows 是 DPAPI） |
| AI 介面 | 自己寫的 MCP server（`src/core/mcp/`），只綁 `127.0.0.1` |
| 雲端 | 兩個 Cloudflare Worker：`riich-network.agent99apps.workers.dev`（商機）、`riich-reports.agent99apps.workers.dev`（錯誤回報） |
| 更新 | Velopack（`node_modules/velopack`），從 GitHub Releases 拉 |

### 1. LINE 端：偽裝成 Android 副裝置，直接講 LINE 私有協定

`src/core/line/service.ts`：

```js
var DEVICE = "ANDROIDSECONDARY";
var DEVICE_NAME = "RiiCH";
const base = new BaseClient({ device: DEVICE, storage, legy: { encrypted: false } });
lp.qrCodeLoginV2ForSecure = (sqr, nonce) => original(sqr, nonce, DEVICE_NAME, DEVICE_NAME);
```

- 用 linejs 以 `ANDROIDSECONDARY` 裝置類型做 QR 登入（LINE 的「副裝置」身分，就是平板或第二支手機那種），裝置名稱改成「RiiCH」，所以手機的「登入中的裝置」會顯示 RiiCH。沒有瀏覽器，直接用 Thrift 呼叫 LINE 的 API，收訊息走 LEGY push 長連線。
- 1:1 的 Letter Sealing 端對端加密由 linejs 處理，E2EE 金鑰存在 session storage 的 `e2eeKeys:<mid>`、`e2eePublicKeys:<mid>:<keyId>`。
- 登入資料（authToken、refreshToken、E2EE 金鑰）整包用 `safeStorage` 加密，寫成 `RIICH-SESSION1` 開頭的檔案，權限 `0600`。token 過期前一小時會自動 refresh。這就是「更新後要允許使用鑰匙圈」的原因。
- 有「push 4 分鐘沒動靜就重連」的心跳機制（`PUSH_SILENT_MS`）。

**防封號的節流**（`src/core/pacing.ts`）：

| 動作 | 每小時上限 | 間隔 |
|---|---|---|
| 送訊息 | 150 | 4～9 秒隨機 |
| 加好友 | 10 | 5～20 秒隨機 |
| 建群組 | 5 | 同上 |
| 邀請 | 15 | 同上 |

每連續 8～15 次寫入（隨機）會再多休 8～25 秒。所有寫入排成單一佇列，讀取不受限。這是在模仿人的操作節奏，躲 LINE 的自動化偵測。

### 2. 本機資料與 MCP server

- 訊息、聊天室、人脈檔案、待回清單都在 SQLite。人脈欄位有記來源（`user` 或 `ai`），AI 寫入時跳過使用者改過的欄位，對應官網「你改過的 AI 不會蓋掉」。
- MCP server 綁 `127.0.0.1`，會擋非 localhost 的 Host header，**也擋帶 `Origin` 或 `Sec-Fetch-Site` 的請求**，網頁沒辦法偷打本機 API（防 DNS rebinding／CSRF）。認證用 Bearer token，本機只存雜湊。
- 工具分兩組：日常工具（`find`、`people`、`findings`、`read_messages`、`send_message`、`send_file`、`memory`…）和 LINE 全功能工具（`chats`、`contacts`、`openchat`、`calls`、`albums`、`voom`、`liff`… 還有一個 **`raw_api`**，可以列出並呼叫 linejs 的任何 Thrift 方法，只擋掉跟登入憑證有關的服務與方法）。
- `send_file` 只准傳 `~/Downloads`、`~/Documents`、`~/Desktop`、`~/Pictures` 和 RiiCH 自己的媒體資料夾裡的檔案。
- 每次寫入動作都記進「操作紀錄」（哪個 AI、哪個工具、對象、成功與否）。

### 3. AI 端：「按一下接上」實際做了什麼

`src/main/links.ts` 的連結流程：

**接 Claude** 時，會找本機的 Claude Code CLI，找不到就去翻 Claude 桌面版內建的 `claude-code` 執行檔（`~/Library/Application Support/Claude/claude-code/<版本>/claude`），然後：

1. `claude mcp add --scope user --transport http riich http://127.0.0.1:<port>/mcp --header "Authorization: Bearer <token>"`
2. 把 `skill/riich/SKILL.md` 複製到 `~/.claude/skills/riich/`
3. 在 `claude_desktop_config.json` 的 `mcpServers` 加一筆，指向 `mcp-stdio.cjs`（一個 60 行的 stdio↔HTTP 轉接器，從 `runtime.json` 讀 port，token 放在 `RIICH_TOKEN` 環境變數）

**接 ChatGPT** 實際上是接 **Codex CLI**（介面上叫「ChatGPT（Codex）」）：`codex mcp add riich --env RIICH_TOKEN=… -- <mcp-stdio>`，skill 放到 `~/.agents/skills/riich/`。也有「其他 AI」選項，只發 token 讓你手動設定。

這些都會碰到使用者的全域設定：user scope 的 MCP、`~/.claude/skills/`、Claude 桌面版設定檔。名稱衝突時（已經有一個不是 RiiCH 加的 `riich`）會拒絕覆蓋。

**背景分析**（`src/main/analysis.ts`）是用 headless 的 CLI 跑，Claude Code 優先：

```
claude -p <prompt> --mcp-config <暫存檔> --strict-mcp-config \
  --allowedTools mcp__riich --tools "" --model sonnet \
  --output-format json --no-session-persistence --max-turns 120
```

```
codex exec --skip-git-repo-check --ephemeral --sandbox read-only --json \
  -c mcp_servers.riich.command=… -c mcp_servers.riich.default_tools_approval_mode="approve" <prompt>
```

- `--tools ""` 加 `--strict-mcp-config` 把 Claude 的內建工具（讀寫檔、跑 shell）全關掉，只剩 RiiCH 的 MCP；Codex 用 read-only sandbox。
- 每批發一把**分析專用 token**（6 小時失效、跑完就撤銷），這把 token 只拿得到標了 `analysis: true` 的工具，`send_message` 這類工具根本不在清單裡。所以就算對方傳來的訊息裡藏了提示注入，背景分析也沒辦法替你發訊息。
- 分批：每批最多 8 個聊天室、約 300 則訊息，同時跑 2 批，每批 20 分鐘逾時，失敗重試一次。
- prompt 要 AI 對每個聊天室做：讀訊息 → 更新人脈檔案（群組另外挑最多 8 個重要的人）→ 記下你在這個聊天室的語氣（`set_tone`）→ 回報待辦（`findings`）→ 1:1 聊天另外抽「對方在找什麼產品或服務」。明確排除健康、債務、法律糾紛、感情家庭、求職。
- 費用用的是 CLI 回報的 `total_cost_usd` 和 token 數，訂閱方案就是吃額度。

**待回清單**有一部分是純規則（`ruleFindings`），分析完會再用規則補一次。

### 4. 商機時報的配對：借用 LINE 自己的 E2EE 金鑰

`src/core/referral/crypto.ts` 是整個產品最巧妙的地方：

```js
sharedSecret = X25519( 我的 LINE E2EE 私鑰, 朋友的 LINE E2EE 公鑰 )
edgeToken    = HMAC-SHA256(sharedSecret, "riich-edge-v1|" + 兩把 keyId 排序)
boxKey       = HMAC-SHA256(sharedSecret, "riich-box-v1|"  + 兩把 keyId 排序)
上傳的 edge   = SHA256("riich-edge-hash|" + edgeToken) 取前 40 字元
邀請內容      = AES-256-GCM(boxKey, payload)
```

LINE 的 Letter Sealing 本來就幫每個人產生 X25519 金鑰對，而且會把好友的公鑰發給你。RiiCH 拿這組金鑰做 Diffie-Hellman，算出只有你和朋友兩端知道的共同秘密，所以「只有你們兩台電腦算得出來」是真的：伺服器沒有任何一方的私鑰，算不出來，LINE 也不會把私鑰給別人。

雲端同步（`/v1/sync`）實際送出：`edges`（你所有好友關係的 edge hash）、`offers`（你登記的產品 id 與分類）、`hints`（「某個 edge 在某分類有需求」）、`account`（用私鑰算的帳號標記）。邀請內容用 `boxKey` 封好才上傳。

幾個隱私上的細節做得不錯：

- hint 在送出前會先**隨機延遲**（`HINT_MAX_DELAY_DAYS`），避免伺服器從時間點猜出是哪段對話觸發的；好友數不夠多（`MIN_CONTACTS_FOR_HINTS`）就完全不送。
- 每一次送到雲端的內容都記在本機（`store.logSent`），使用者看得到送了什麼。

但要講清楚它的極限：伺服器雖然不知道 edge 背後是誰，**它看得到一張匿名的社交圖**，也就是哪些 RiiCH 節點互為好友、各自賣什麼分類、誰有哪類需求。用的人越多，這張圖越有價值，也越有可能被拿來做再識別。另外，把 LINE 的加密金鑰拿去做別的協定屬於「金鑰跨用途」，靠 HMAC 的標籤做區隔是常見的緩解方式，但這種用法 LINE 沒預期到，哪天 LINE 換金鑰格式，配對就會壞。

### 5. 錯誤回報與更新

- 錯誤回報（`src/main/reporter.ts`、`src/core/report.ts`）會送版本、OS、隨機產生的 `installId`、錯誤訊息與 stack，另外附上**最近 80 行 log**（使用者主動回報時是 200 行）。送出前會清洗：LINE ID（`u`/`c`/`r`… 加 32 位 hex）、email、電話號碼、40 字以上的長字串、家目錄的使用者名稱都會被遮掉；log 只保留 `event`、`status`、`error` 這類欄位。同一次執行最多自動送 20 筆，可以在設定裡關掉。
- 更新走 GitHub Releases 加上 `policy.json` 的 `minVersion`（遠端版本下限）。

### 6. 跟 line-bridge 的關係

同組織的 line-bridge（2026-07）是用 Selenium 驅動官方 LINE Chrome 擴充，擴充檔是從第三方商業工具 `LINE_Auto_windows_0.6.2.exe` 解包拿的。line-bridge 的 `NOTICE.md` 自己寫了「這違反 LINE 服務條款」和「不要公開這個 repo」，但這個 repo 現在是公開的（2026-12-18 查）。RiiCH **沒有沿用這條路**，改用 linejs 直接講協定。不用背一個 Chromium，功能也更完整（工具涵蓋群組、OpenChat、通話、相簿），代價是更明顯地屬於非官方客戶端。內建 skill 自己也寫了，記事本、VOOM、LIFF、生日範本這幾類「目前被 LINE 拒絕」。

### 整體架構

```
手機 LINE ──QR──▶ linejs（ANDROIDSECONDARY 副裝置，Thrift + LEGY push）
                    │  E2EE 由 linejs 解；憑證 → safeStorage（鑰匙圈／DPAPI）
                    ▼
            RiiCH（Electron 主程序）
            ├─ node:sqlite：訊息、人脈、待回、語氣、操作紀錄
            ├─ Pacer：每小時上限 + 隨機間隔
            ├─ MCP server 127.0.0.1:<port>/mcp（Bearer token、擋瀏覽器請求）
            │     ▲ Claude Code（user scope MCP + ~/.claude/skills/riich）
            │     ▲ Claude 桌面版（claude_desktop_config.json → mcp-stdio.cjs）
            │     ▲ Codex CLI（codex mcp add → mcp-stdio.cjs）
            ├─ 背景分析：claude -p --tools "" --model sonnet ／ codex exec --sandbox read-only
            │            （分析專用 token，拿不到送訊息的工具）
            ├─▶ riich-network Worker：edge hash、offers、延遲送出的 hints、AES-GCM 邀請
            ├─▶ riich-reports Worker：清洗過的錯誤 + log 尾巴（可關）
            └─▶ GitHub Releases：Velopack 更新 + policy.json
```

## 資料流：官網說法 vs 政策原文

首頁和 FAQ 的說法是「訊息只存在你的電腦」「聊天內容不會上傳到 RiiCH，只有 AI 分析時經由你的 Claude/ChatGPT 送到那家 AI 公司」。對照隱私權政策，實際會離開電腦的東西有：

| 去哪 | 送什麼 | 能關嗎 |
|------|--------|--------|
| LINE 伺服器 | 收發訊息、附件、頭像（本來就要經過 LINE） | 不能 |
| Anthropic / OpenAI | 被分析的對話內容，依你跟 AI 公司的合約 | 不用 AI 就沒功能 |
| RiiCH 雲端（商機，Cloudflare Worker） | 所有好友關係的 edge hash、你登記的產品分類、隨機延遲後送出的需求 hint、AES-GCM 加密的邀請、介紹結果 | 可以 |
| RiiCH 錯誤回報（Cloudflare Worker） | 版本、OS、installId、清洗過的錯誤訊息與 stack、最近 80 行 log 的部分欄位；回報表單裡你自己打的字 | 可以 |
| GitHub Releases | 檢查與下載新版、讀 `policy.json` | 沒說 |

拆包後看到的程式碼跟政策大致吻合，「聊天內容不上 RiiCH」在程式碼層面成立。剩下兩點政策沒講清楚：

1. 邀請內容是端對端加密的，伺服器讀不到，但內容由 AI 從對話產生，裡面會寫什麼取決於 AI。
2. edge hash 加上分類 hint，等於讓伺服器拿到一張匿名社交圖和「誰需要什麼」的分佈。雖然去識別，這些都是從私人對話推論出來、確實離開了電腦的資訊。

另外，政策**沒寫任何保存期限**，雲端資料要寄信請公司刪；兩個雲端服務都是 `agent99apps.workers.dev` 底下的 Cloudflare Worker，政策沒寫。使用條款沒有準據法和管轄法院。

## 風險

- **LINE 帳號被限制**：官網和條款都明講 LINE 可能限制這類程式，「可能造成連線中斷或帳號受到限制」，使用者「了解並自行承擔這項風險」。用個人 LINE 做生意的人，帳號被鎖的代價很高。
- **偽裝 Android 副裝置 + 節流躲偵測**：`ANDROIDSECONDARY` 加上隨機間隔與每小時上限，本質上就是 selfbot。LINE 要抓不難，抓到時受影響的是你的主帳號。
- **閉源 + 未簽章 + 要鑰匙圈永遠允許**：這個 App 手上有 LINE 登入憑證（等同帳密）和 E2EE 私鑰、全部聊天紀錄，又能透過 AI 代發訊息。Mac 版沒經 Apple 公證、每次更新都可能換掉程式碼。這次拆到的版本沒看到可疑外送，但下一版沒人保證。
- **動到你的 AI 設定**：連結時會改 user scope 的 Claude Code MCP、寫入 `~/.claude/skills/riich/`、修改 `claude_desktop_config.json`、`codex mcp add`。之後你在任何專案開 Claude Code，`riich` 工具都在，包含 `send_message` 和 `raw_api`。
- **朋友的隱私**：被分析的是你跟朋友的對話，朋友沒同意過把聊天內容送給 Anthropic/OpenAI，也沒同意被拿去推「他可能需要什麼產品」。條款只把責任丟給使用者（「尊重朋友的意願與隱私」）。
- **AI 代發訊息與提示注入**：背景分析用的 token 拿不到送訊息工具，這點做得對。互動模式就不一樣了，「先確認再送」只寫在 skill 的規則裡，是給模型看的指示，擋不擋得住要看你的 AI 客戶端有沒有在工具呼叫前跳出確認。`raw_api` 等於把整個 LINE API 交給模型。
- **遠端停用開關**：`policy.json` 的 `minVersion` 可以讓舊版直接斷線。拿來推安全修補是合理的，但也代表開發商隨時能停掉你的 App。

## 跟其他 LINE 個人帳號方案比較

| | RiiCH | [LINE AI 回覆](line-ai-reply.md) | line-bridge（同組織舊作） |
|---|---|---|---|
| 平台 | Win / Mac 桌面 | Android | 任何能跑 Python + Chrome 的機器 |
| 接 LINE 的方式 | linejs 直接講 LINE 協定，偽裝 `ANDROIDSECONDARY` 副裝置 | 攔系統通知 + RemoteInput 代回 | Selenium 驅動官方 LINE Chrome 擴充 |
| 看得到歷史對話 | 可以（建人脈檔案靠這個） | 不行，只看得到通知文字 | 可以 |
| AI | 使用者自己的 Claude Code／Claude 桌面版／Codex，透過本機 MCP | 自填 Gemini / OpenAI key | 無，只給 HTTP API |
| 原始碼 | 閉源 | 開源 GPL-3.0 | 開源 |
| 帳號風險 | 官方自己承認有 | 低（不碰 LINE 協定） | 有 |

## 心得

產品切點很準：台灣大量生意跑在個人 LINE 上，LINE 又不開 API，「誰還沒回」「上次跟他聊到哪」是真痛點。「BYO AI」的設計也聰明，RiiCH 不用養推論成本就能免費，而且隱私說法比較好講（資料去的是你本來就信任的 AI 公司）。

拆開來看，工程品質比預期好很多：MCP server 有擋瀏覽器請求、背景分析把 Claude 的內建工具全關掉、分析 token 拿不到送訊息的工具、錯誤回報有清洗、每筆雲端外送都留本機紀錄。最漂亮的是商機配對，借用 LINE 自己發的 X25519 E2EE 金鑰做 ECDH，不用另外交換金鑰就能讓兩個好友算出伺服器算不出來的共同秘密，還加了隨機延遲防止時間關聯。

問題出在地基：用 linejs 偽裝 Android 副裝置，本質就是 selfbot，帳號風險全由使用者扛。「商機時報」把朋友的私人對話推論成銷售線索，朋友本人完全不知情。還有一件事要注意：它把 `riich` 裝成 user scope 的 MCP，連 `raw_api` 都開給模型。

想試的話，我會建議用非主力的 LINE 帳號、把「商機」和「錯誤回報」先關掉、在 Claude/ChatGPT 端確認對話資料不會被拿去訓練，並且記得在不用時 `claude mcp remove --scope user riich`。
