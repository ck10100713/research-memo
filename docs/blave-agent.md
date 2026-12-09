---
date: "2026-12-09"
category: "量化交易"
card_icon: "material-robot-industrial-outline"
oneliner: "台灣 Blave 做的開源桌面 app（Apache-2.0）：讓 Claude Code / Codex 把交易想法寫成策略、回測、接 8 家加密貨幣交易所和永豐、群益、統一期貨自動下單。資安設計少見地認真，LLM 金鑰和帳號 token 都走本機轉送不讓 agent 碰到，讀網頁的排程回合沒有 shell；但聊天回合是 bypassPermissions，交易所金鑰明文放在 agent 讀得到的 .env，遙測預設開啟"
tags:
  - quant
  - security-review
  - claude-code
  - desktop-app
  - taiwan
---

# Blave Agent（資安審查）

## 資料來源

| 項目 | 連結 |
|------|------|
| GitHub repo | <https://github.com/Blave-TW/blave-agent> |
| 文件 | <https://blave.org/docs/en> |
| 雲端方案（付費） | <https://blave.org/agent/en> |

2026-12-09 clone 最新版（workspace `2026-12-09-b`、desktop 0.1.74）讀原始碼和 grep 掃描。**沒有下載或安裝 dmg / exe**，也沒有實際跑回測或下單。

## 這是什麼

台灣團隊 Blave 做的 Mac / Windows 桌面 app。你用自然語言描述交易想法，背後的 Claude Code 或 Codex 寫成 Python 策略、回測、掃參數，滿意了就接交易所自動下單。

| 項目 | 內容 |
|------|------|
| Stars / Forks | 400 / 37（2026-04 建立） |
| 授權 | Apache-2.0，策略歸你；「Blave」是商標，fork 要改名 |
| 開發 | 幾乎一人：Blave-Wei 3,117 個 commit |
| 更新頻率 | 很高，12 月一週出三版 |
| 外殼 | Electron 44，約 1.8 萬行 JS |
| 引擎 | Python runtime + `lib/`，用 Claude Agent SDK 或 `codex exec` 跑回合 |
| 測試 | `tests/` 有 772 個檔，一個契約一支 |

**可以選的 AI**：Claude Code、Codex、DeepSeek API key，或付費的 Blave AI。

**可以接的交易**：Binance、OKX、Bybit、BingX、Gate.io、Bitget、StockCoin、Bitunix，加台指期：永豐期貨（Mac / Win）、群益和統一期貨（只有 Windows）。另有不用金鑰的模擬交易。

### 回測功能

主打會**主動標出過擬合**：MCPT（Monte Carlo 置換檢定）p-value、參數高原、walk-forward。手續費預設照真實算，設成 0 會跳警告。內建 TradingView Pine、MultiCharts PowerLanguage、XQ XS 的轉換參考文件，方便把舊策略搬過來。

## 資安審查

### 做得好的地方

這是我看過把「agent 跟 app 是同一個系統使用者」當成正式威脅模型的少數專案，原始碼註解直接寫出每道防線在擋什麼。

| 項目 | 怎麼做 |
|------|--------|
| **LLM API 金鑰** | 不進任何子行程。agent 只拿到 `127.0.0.1` 轉送位址和一顆只活一輪的 token，轉出去時才換成真金鑰（`llmrelay.js`）。目的地寫死在打包檔裡，不讀檔、不讀環境變數，agent 改設定也改不了金鑰送去哪 |
| **Blave 帳號 token** | 同樣走本機轉送（`acctrelay.js`），每 24 小時輪替 |
| **「選哪個 AI」設定** | 用 Keychain 保管的金鑰做 HMAC。舊版是明文，agent 改一個字就能拿到使用者沒授權的計費憑證，稽核後修掉了（`connstore.js`） |
| **讀網頁的排程回合** | **完全沒有 shell**：工具白名單只剩 WebFetch / WebSearch 加報告工具，再疊 deny-all hook，還隔離 settings.json 和 `.mcp.json`，避免網頁 prompt injection 跑指令 |
| **官方程式碼凍結** | 56 支下單、對帳相關的官方檔 agent 不能寫，hook 會把 `//`、`a/../`、`~` 正規化後再比對；venv、site-packages、`.pth` 也不准寫 |
| **下單** | agent 只能停止交易，不能撥資金或恢復交易；每筆單跟交易所核對並寫進 `state/audit.jsonl` |
| **自動更新** | Windows 包沒有 Authenticode，所以另外用作者本機的 Ed25519 私鑰簽「網址 + 版號 + sha512」，app 內嵌公鑰驗證，私鑰不在 CI 也不在 repo（`updatesig.js`）。下單中不會自動重啟更新 |
| **Electron** | 視窗都是 `contextIsolation: true`、`nodeIntegration: false`、`sandbox: true` |

### 要注意的地方

| 風險 | 說明 |
|------|------|
| **聊天回合是 `bypassPermissions`、沒有沙盒** | 你在 app 裡跟 agent 對話時，它有完整 Bash，不會逐一問你。上面那些 hook 是防它改官方檔，不是全面沙盒 |
| **交易所金鑰明文放在 workspace `.env`** | 官方文件就是叫 agent 用 `dotenv_values()` 在程式裡讀。排程回合有 `Read(/.env)` 擋，聊天回合沒有。聊天回合如果被注入惡意指令（例如你貼了一段來路不明的策略），理論上讀得到金鑰 |
| **遙測預設開啟、app 內沒有首次告知** | 程式碼寫明「預設開、照實告知、可關」，告知只放在隱私權政策和「設定 › 隱私」。好的是送的只有 30 種列舉事件，對話、策略、標的、金額、金鑰都進不來，伺服器端還有白名單 |
| **手機對話功能會上傳對話紀錄** | 開啟後把這台電腦近 30 天的對話（遮蔽後）同步到 Blave 伺服器。要同意框才會開 |
| **雲端交接給 agent SSH 權限** | 付費雲端方案的 MCP 接入碼能讓 agent 拿到你雲端主機的 SSH；碼只在記憶體、會輪替 |
| **Windows 安裝檔沒簽章** | README 寫明要按「仍要執行」，還在申請 SignPath。Mac 版有簽章和公證 |
| **一人專案** | 開發速度快、文件極細，但 bus factor 是 1 |

### 實際建議

1. **交易所 API key 只開讀取 + 交易，不開提幣**，能綁 IP 白名單就綁。官方文件也這樣建議，這是 `.env` 風險的主要解法。
2. 不要把來路不明的策略碼或 prompt 直接貼進聊天回合。
3. 先用模擬交易跑一陣子再接真錢。
4. 介意遙測就到「設定 › 隱私」關掉。
5. Windows 使用者如果在意供應鏈，可以從原始碼自己 build（需要 Node.js 22.12+ 和 Python 3）。

## 跟 Retis Terminal 比

同一天審查的 [Retis Terminal](retis-terminal.md) 只做研究和模擬交易，不真的下單；Blave 會真的下單，所以防線多得多，也做得細很多。兩者都是「本機 app + AI agent + 交易」的路線，但 Blave 是直接把 Claude Code / Codex 當引擎，不自己做 agent。

## 相關筆記

- [Retis Terminal（資安審查）](retis-terminal.md)
- [OpenBB](openbb.md)
- [Uber Agent Skills 評測](uber-agent-skills-evals.md)
