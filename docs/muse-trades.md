---
date: "2026-12-21"
category: "AI 應用"
card_icon: "material-wrench-outline"
oneliner: "給 Meta Muse 用的 HVAC／水電報價預約 API：報價區間、鎖時段 15 分鐘、收訂金、成立預約，一千行 Next.js。最值得抄的是 llms.txt 那份給 agent 的操作守則；但資料全放記憶體、時區用 UTC、店家後台沒驗證，旗艦案例「冷氣壞了」還會讓預約不佔時段，可以被重複訂走"
tags:
  - meta-muse
  - connector
  - openapi
  - llms-txt
  - nextjs
---

# Muse Trades 研究筆記

## 資料來源

| 項目 | 連結 |
|------|------|
| GitHub Repo | [kyl3kan3/muse-trades](https://github.com/kyl3kan3/muse-trades) |
| 線上 Demo | <https://muse-trades.vercel.app> |

| 指標 | 數值 |
|------|------|
| Stars | 0（2026-12-21） |
| 建立 | 2026-09-24，7 個 commit 全在同一天，最後 push 是 2026-10-15 |
| 作者 | Kyle Kane |
| License | 沒寫 |
| 技術 | Next.js 15 + React 19 + TypeScript，零額外相依 |
| 規模 | 26 個檔，約 1,050 行 |

2026-12-21 clone 下來把全部原始碼讀完，另外打了線上站的 `/llms.txt`、`/api/v1/shops`、`/api/v1/availability`、`/api/v1/owner` 和一次 `POST /api/v1/quote`。沒有在本機跑 `npm run dev`。

## 這是什麼

一個給 Meta Muse 當 connector 的 API，對象是美國聖路易都會區的冷氣暖氣（HVAC）和水電行。情境是使用者跟 Muse 說「我 2014 年的冷氣掛了，房子 1,800 平方英尺」，Muse 不用打電話就能把報價、排時段、收訂金一路做完。

Muse 的 connector 有兩種：**custom connector** 是使用者自己丟一個 OpenAPI URL 給 Muse，Meta 不審、只有自己看得到；**directory connector** 要到 muse.ai/platform 送審，過了才會出現在大家的 Settings → Connectors。這個 repo 兩條路都寫了：README 教你先用「Add my custom connector: https://YOUR-HOST/openapi.json」測，等審核過再上目錄。

兩家店（River City Comfort、Metro East Plumbing）是假的，電話是 555 開頭，README 也說等第一家店答應再換成真的表。

## 流程

```
POST /api/v1/quote          → 價格區間 + 包含/不包含 + needsHuman
GET  /api/v1/availability   → 未來幾天 90 分鐘一格的時段
POST /api/v1/holds          → 鎖一格 15 分鐘
POST /api/v1/bookings       → 用 holdId 成立預約，回 paymentUrl 收訂金
GET  /owner                 → 店家看進來的單
```

報價邏輯在 `lib/quotes.ts`，就是一張寫死的價目表乘兩個係數：

| 係數 | 規則 |
|------|------|
| 機齡 | 18 年以上 ×1.18，12 年以上 ×1.08 |
| 尺寸 | 5 噸以上 ×1.35、4 噸 ×1.2、2 噸以下 ×0.88；沒給噸數才看坪數，2,800 呎以上 ×1.28 |

區間上下限差超過 4,000 美元，或服務是整棟換管（repipe），就標 `needsHuman: true`，叫使用者先約診斷、師傅到場再報實價。

收訂金目前是假的，`/pay/[shopId]` 只顯示一段「正式版這裡接 Stripe Link」。

## 值得學的設計

### 1. llms.txt 寫成 agent 的作業守則

`app/llms.txt/route.ts` 是整個 repo 最有參考價值的一段。它沒在介紹產品，而是直接對 agent 下指令：

- 什麼時候用這個 connector（列出服務類型和城市）
- 八步流程，第 8 步是「送出訂金連結後就停，使用者沒問就別再聊」
- 規則：永遠給區間不給單一價、不准接服務範圍外的單、hold 回 409 就重新拉時段、不准跳過訂金

OpenAPI 管「能呼叫什麼」，llms.txt 管「該怎麼用」。只給 OpenAPI 的話，模型很容易自己編價格或少收訂金，這份守則把商業規則講清楚，成本只有十幾行文字。

### 2. 錯誤訊息直接告訴 agent 下一步

API 的錯誤回應都是給模型看的句子，例如 `"That slot is gone. Pull availability again."`、`"Hold expired or missing. Get a new slot."`，搭配 llms.txt 裡「409 就重拉」的規則，agent 不用猜怎麼恢復。

### 3. 報價刻意只給區間

`includes` / `excludes` 列得很具體（「不含電箱升級」「冷媒超過 2 磅另計」），區間太寬就交給人。對到府維修這種現場才知道狀況的生意，這比讓模型講一個數字安全得多。

## 問題

### 時區直接用伺服器時間

`lib/calendar.ts` 用 `setHours()` 套店家營業時間，Vercel 跑在 UTC，所以「08:00 開門」變成 UTC 08:00，也就是聖路易凌晨 2 點。線上 `/availability` 回來的第一格就是 `2026-12-21T08:00:00.000Z`，實測確認。

### 冷氣更換的預約不佔時段

`ac_replace` 的基本價差是 4,800～9,200 美元，價差 4,400 已經超過 4,000 的門檻，所以 README 拿來當範例的「冷氣壞了要換」**一定**會是 `needsHuman`。接著：

1. 預約成立時 `status` 被設成 `needs_human`
2. hold 變成 `converted`，不再擋時段
3. `listSlots()` 判斷時段被佔用時，刻意跳過 `status === "needs_human"` 的預約

結果這格又變回可預約，下一個客人可以訂同一時段。另外 `POST /bookings` 也可以不帶 `holdId`、直接給 `slotStart`/`slotEnd`，完全不檢查時段是否可用，等於繞過整個 hold 機制。

### 沒選行業時會派錯店

`pickShop()` 沒有 `trade` 就拿城市比對結果的第一家。Belleville、Columbia 兩家都在服務範圍，第一家是冷氣行，所以「熱水器」會被派給冷氣行；冷氣行的價目表沒有 `water_heater` 也沒有 `other`，最後 fallback 到水電的 `other`，報出一個 129～890 美元的診斷價。

### 資料在記憶體，店家後台沒驗證

- quotes、holds、bookings 全放在 module 層的 `Map`。Vercel serverless 每個 instance 各一份，重新部署就清空，`/owner` 很可能永遠看不到別的 instance 收的單。README 自己也承認下一步要上 Postgres。
- `/owner` 和 `GET /api/v1/bookings` 沒有任何驗證，會回客戶姓名、電話、地址。demo 階段沒差，真的接店家前一定要補。
- API 本身也沒驗證或限流，任何人都能一直 hold 時段把店家行事曆鎖光。

## 我的看法

這比較像一個「Muse connector 長什麼樣」的範本，寫一天的 MVP，不是能上線的產品。值得帶走的有兩件事：

1. **llms.txt 當行為規範**：connector 要給的除了 API 規格，還有一份「什麼時候用、步驟、禁止事項」的短文，這對任何 agent 平台（Muse、ChatGPT Apps、MCP）都適用。
2. **報價→鎖位→訂金→成立** 這個四段式很適合拿來做預約型 connector 的骨架，只是要補上真的資料庫、時區、時段鎖定的一致性和店家端驗證。

同樣是 Muse connector 的作品可以對照 [Studio Apps Connector Hub](studioapps-connector-hub.md)（一個 Worker 掛七個 connector，問題更大）和 [MUSE Evidence Review Core](muse-evidence-review-core.md)（直接打 Muse 模型 API，防護做得很重）。
