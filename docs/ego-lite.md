---
date: "2026-12-22"
category: "Coding Agent 工具"
card_icon: "material-web"
oneliner: "29K stars 的 agent 專用瀏覽器：一個 Chromium 分出很多 Space，agent 在背景開自己的分頁、用你真的登入狀態做事，你照常上網不被搶滑鼠。agent 不下指令列命令，而是一次寫一段 JS 跑完多步驟。開源的只有連接層和 skill，瀏覽器本體閉源；macOS 安裝腳本不驗簽章還拔掉 quarantine，使用說明也沒提防範網頁裡的 prompt injection"
tags:
  - browser-automation
  - agent-skills
  - cdp
  - claude-code
  - security-review
---

# ego lite 研究筆記

## 資料來源

| 項目 | 連結 |
|------|------|
| GitHub Repo | [citrolabs/ego-lite](https://github.com/citrolabs/ego-lite) |
| 官網／文件 | <https://lite.ego.app> |

| 指標 | 數值 |
|------|------|
| Stars / Forks | 29.2K / 1.7K（2026-12-22） |
| 公司 | Citro Labs（新加坡，安裝檔簽章是 CITRO LABS PTE. LIMITED） |
| 第一個 commit | 2026-05-29，共 772 個 commit，最近一次 push 2026-12-22 |
| License | repo 內容 MIT；瀏覽器本體是免費但閉源的另外下載 |
| 平台 | macOS、Windows；Linux 在 roadmap |
| 瀏覽器版本 | 0.6.5.x，Chromium 158（從 issue 回報看到的） |
| 程式量 | TypeScript 連接層約 7 萬行，大約一半是測試 |

2026-12-22 clone 下來讀過 README、`AGENTS.md`、`docs/` 的整合規格、入口 skill、macOS 和 Windows 安裝腳本，以及 `skill-body/SKILL.md` 使用說明的大部分內容；另外看了 GitHub 上最近 25 個 issue。**沒有安裝 ego lite**，也沒跑測試：瀏覽器本體只能下載 dmg/exe 取得，這類安裝檔我不自己裝。速度、snapshot 品質這些都還沒實測。

## 這是什麼

一個給 AI agent 跟人共用的 Chromium 瀏覽器。賣點是三件事：

1. **用你的真實登入狀態**：第一次開會問要不要匯入 Chrome 的資料（登入、cookie、擴充套件、書籤），之後 agent 能直接操作你已登入的網站。
2. **不搶你的瀏覽器**：每個 agent 任務在自己的 **Space**（同一個瀏覽器裡隔開的工作區）裡跑，你在前景照常用，滑鼠不會被拿走。你隨時可以看哪個 Space 有 agent、接手或停掉它。
3. **寫程式，不下指令**：agent 一次寫一段 JavaScript，把好幾步串在一起跑，不用「下兩個指令、看結果、再下兩個」這樣來回。

README 把自己跟 Claude/Codex in Chrome 擴充套件、ChatGPT 內建瀏覽器、Browserbase 這種雲端瀏覽器、playwright-cli 這類 CLI，以及 Comet、Dia 這些 AI 瀏覽器並排比較，主打「任何 agent 都能用、用你的登入、不搶瀏覽器、免費」。

## 架構

```
Claude Code / Codex / Cursor
   │  讀 skill，產生一段 JS
   ▼
ego-browser nodejs <<'EOF' ... EOF     ← App 內建的 CLI（閉源啟動器）
   │  載入這個 repo 建出來的 SDK（dist/out/index.js）
   ▼
globalThis.ego.sendCDPMessage(...)       ← App 注入的原生綁定
   ▼
ego lite 瀏覽器（閉源 Chromium 分支）
```

- 這個 repo **只有連接層和 skill**。`AGENTS.md` 開頭就寫明，瀏覽器本體不在這裡。
- SDK 透過 App 注入的 `globalThis.ego` 傳 CDP 訊息，所以不用像 Playwright 那樣自己開一個瀏覽器、連 debug port。`docs/native-bindings-api.md` 列了這組原生 API：建立/接手 Space、列分頁、snapshot、交還控制權等。
- 腳本跑在 Node.js 裡，helper 直接注入作用域，不用 import。

### Skill 分兩層

這是我覺得最值得看的設計：

| 層 | 位置 | 內容 |
|----|------|------|
| 入口 skill | `skills/ego-browser/SKILL.md` | 很短，只叫 agent 先跑 `ego-browser skill`，再附安裝說明 |
| 使用說明 | `package/ego-browser/skill-body/SKILL.md` | 約 600 行，打包進 App，由 `ego-browser skill` 印出來 |

這樣 skill 市集上的版本永遠是薄薄一層，真正的 API 說明跟著使用者裝的瀏覽器版本走，不會發生「skill 寫的 API 這版瀏覽器還沒有」。說明還按作業系統分版（macOS／Windows），在 `<!-- platform: windows -->` 區塊裡講 PowerShell 沒 heredoc 要改用檔案。結尾固定印 `[ego-browser:skill] end of guide`，agent 看不到這行就知道輸出被截斷。

### 使用說明裡的 API 設計

- **TaskSpace + Page**：`createTaskSpace("trip")` 開一個 Space，分頁叫 `p1`、`p2`。JS 變數每輪都會清掉，但 Space 和分頁會留著，下一輪用 `useTaskSpace("trip")` 接回去。
- **Ref 和 locator 分開**：snapshot 給 `@21` 這種短命 ref，當下操作用；要跨輪重找就用 `loc=role:button[name='Sign in']` 這種穩定寫法。
- **每輪結尾印狀態列**：像 `[7 "trip" ready: p1 "Flights" ...; 9 "notes" finished: p2 "Sign in" (user)]`，告訴 agent 哪些 Space 還在、哪個分頁是使用者自己開的。
- **明確的禁止事項**：「這不是 Playwright」，不准假設有 `locator()`、`expect()`；不准 `waitForTimeout()`；不准在 wait 裡猜 selector；使用者接手就停，不要繞過去；不准關使用者的分頁；需要登入或過 CAPTCHA 就交還控制權，不要猜帳密。
- **`page.fetch()`** 在網頁裡跑 `window.fetch`，會帶上那個網站的 cookie。agent 可以直接打網站的內部 API，不用模擬點擊。

錯誤分成 `transient`（可以重試）和 `permanent`，wait 迴圈靠這個判斷要不要繼續等。

## 值得注意的地方

### 1. 開源的部分只有一半

MIT 授權的只有 SDK 和 skill。真正拿著你所有 cookie 的是閉源瀏覽器，README 說資料留在本機、只收「是否設為預設瀏覽器」這類產品指標，但沒辦法從原始碼驗證。

另一個例子是 issue [#1002](https://github.com/citrolabs/ego-lite/issues/1002)：有使用者在側邊欄 Agent Chat 連上 Codex CLI 之後，用 Process Monitor 看到 `ego.exe` 會改寫 `~/.codex/auth.json`，把他切換過的 Codex 帳號換回去。瀏覽器會動到其他工具的憑證檔，這在閉源軟體裡很難事先知道。

### 2. macOS 安裝腳本

`skills/ego-browser/scripts/install.sh` 是寫給 agent 跑的，它會：

- 用 `curl` 從 `cdn.ego.app` 下載 dmg，**沒有驗 checksum 也沒驗簽章**
- 用 `xattr -dr com.apple.quarantine` 拔掉隔離屬性，讓 Gatekeeper 第一次開啟時不檢查
- 失敗就退回 `sudo`，dmg 裡如果是 `.pkg` 就跑 `sudo installer -pkg`

Windows 版 `install.ps1` 反而有做：用 `Get-AuthenticodeSignature` 確認簽章有效、簽署者是 CITRO LABS。兩邊防護程度不一樣。另外腳本裡寫死的 dmg 檔名（`fHoqgZ74bOEM`）跟 README 的下載連結（`Y7MbxKIuhzFB`）不同，腳本可能裝到舊版。

issue [#997](https://github.com/citrolabs/ego-lite/issues/997) 有人提過 NVIDIA SkillSpector 會把這個 skill 標成 MEDIUM（有系統層級安裝卻沒宣告權限），後來提案人自己撤回，理由是 `allowed-tools` 只是預先核准、不是權限邊界，加了反而更危險。

### 3. App 會把 skill 寫進每個 agent 的目錄

README 說裝好 App 後，它會把 `ego-browser` skill 放進「你電腦上每個 agent 的 skills 目錄」（文件寫的是 `~/.agents/skills/ego-browser`）。入口 skill 的 description 寫：「需要瀏覽器時預設讀這個 Skill……優先用 ego-browser，不要用內建瀏覽器或其他網頁工具」。等於裝一個瀏覽器，所有 agent 的工具選擇都會被它改掉。

### 4. 沒有提 prompt injection

agent 拿的是你真的登入狀態，還能用 `page.fetch()` 帶著 cookie 打任何 API。網頁內容一旦藏著指令，影響範圍就是你所有登入的帳號。我在 600 行的使用說明裡搜 inject、untrusted、payment、purchase 都沒有結果：它有教「要登入就交還控制權」，但沒有教 agent 把網頁內容當不可信資料，也沒有要求付款、送出表單前先問使用者。

### 5. 反偵測

「CAPTCHA 比較少」是賣點之一。issue [#1023](https://github.com/citrolabs/ego-lite/issues/1023) 回報 ego lite 在載入 hCaptcha 的頁面會把 `console.log` 等方法全換成空函式，結果反而被 hCaptcha 當成自動化，Epic Games 登入卡在無限驗證。看起來瀏覽器本體有做反偵測，只是做法被抓到了。

### 6. Benchmark 沒附原始碼

README 的 Real-World Bench 說比 Browser Harness、playwright-cli、chrome-devtools-cli、agent-browser 快 47%～63%，31 題、同一個 agent（pi）跟模型。但 repo 裡只有一張圖，沒有題目、腳本或評分 rubric，沒辦法重現。

## 跟其他方案比

| | ego lite | [Webwright](webwright.md) | Playwright／agent-browser 這類 CLI |
|---|---|---|---|
| 瀏覽器 | 自家閉源 Chromium | 用完就丟的 Playwright 瀏覽器 | 另開一個瀏覽器 |
| 登入狀態 | 匯入你的 Chrome | 沒有 | 通常沒有，要另外處理 |
| Agent 怎麼操作 | 寫 JS 腳本 | 寫 Playwright 腳本 | 一次一個指令 |
| 跟人共用 | Space 隔離、可交接 | 不共用 | 會搶同一個視窗 |

ego lite 跟 Webwright 都選了「讓 agent 寫程式」這條路，差在 ego lite 押注「用你真的瀏覽器」，Webwright 刻意把瀏覽器當可拋棄的環境。前者方便、後者安全。

## 我的看法

設計上有三件事值得學：

1. **Skill 分兩層**，入口只負責把 agent 導到跟執行檔同版本的說明，解決 skill 跟工具版本對不上的問題，任何「skill + CLI」的工具都能照做。
2. **每輪結尾印狀態列**，把「哪些分頁是 agent 的、哪些是使用者的」直接寫進輸出，agent 不用另外查。
3. **一個瀏覽器裡用 Space 隔開人跟 agent**，比 Chrome 擴充套件搶同一個視窗合理很多。

但要拿來用，我會很保守：

- 這等於把**所有登入中的帳號**交給 agent 和一個閉源瀏覽器，加上說明裡沒處理 prompt injection，最好開一個獨立 profile，只登入任務需要的網站，不要整包匯入 Chrome。
- 不要讓 agent 自己跑 `install.sh`（下載不驗證、拔 quarantine、可能 sudo），要裝就自己去官網下載手動裝。
- 裝完記得檢查各 agent 的 skills 目錄，留意它是不是蓋過你原本設定的瀏覽器工具。
