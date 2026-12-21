---
date: "2026-12-21"
category: "AI 應用"
card_icon: "material-hub-outline"
oneliner: "一個 Cloudflare Worker 用網域分流掛七個印度向的 Meta Muse connector（GST、退款追蹤、收款催帳、求職、考試、帳單），大部分回寫死的 demo 資料。架構和「Muse 讀 Gmail、自家 API 只負責解析」的分工可以參考；但驗證用公開的 demo token、使用者身分直接信 header，線上的訂單資料任何人都能讀寫"
tags:
  - meta-muse
  - connector
  - cloudflare-workers
  - d1
  - security-review
---

# Studio Apps Connector Hub 研究筆記

## 資料來源

| 項目 | 連結 |
|------|------|
| GitHub Repo | [hari007sh/studioapps-connector-hub](https://github.com/hari007sh/studioapps-connector-hub) |
| 線上 Hub | <https://apps.studioapps.dev> |

| 指標 | 數值 |
|------|------|
| Stars | 0（2026-12-21） |
| 建立 | 2026-09-19，3 個 commit 全在同一天 |
| 作者 | Harish Talluri（Studio Apps） |
| License | 沒寫 |
| 技術 | 線上版：Cloudflare Workers + D1（TypeScript）；舊版：FastAPI（Python） |
| 規模 | 扣掉 package-lock 約 5,700 行 |

2026-12-21 clone 下來讀過 README、`docs/` 全部、Worker 的路由、驗證、DB、Plaid、退款和 Money Saver 兩個 handler、migration，Python 版只看了驗證和設定。線上只打了 `/health`（不用 token）和 `/privacy`。**沒有**拿 demo token 去實際讀寫別人的資料，下面的漏洞是從原始碼推出來的，加上 `/health` 回報 D1 和 Gmail 同步都已開啟。

## 這是什麼

印度開發者做的 Meta Muse connector 全家桶。Muse 是 Meta 的 AI agent，第三方可以到 muse.ai/platform 送審 connector，過了就出現在使用者的 Settings → Connectors（背景見 [Muse Trades](muse-trades.md)）。

一個 Worker 綁八個子網域，靠 `Host` 決定是哪個產品：

| 子網域 | 產品 | 實際資料來源 |
|--------|------|-------------|
| muse | Money Saver：訂閱、帳單議價、退貨、藥價、信用卡回饋 | 寫死的 demo；Plaid 有寫但線上沒開 |
| gst | GST Buddy：報稅期限、HSN 碼、檢查清單 | 期限用規則算，HSN 是內建表 |
| refunds | Refund Tracker：Amazon.in、Flipkart、Swiggy 等退款和退貨期限 | Muse 讀 Gmail 後丟進來解析，存 D1 |
| collect | Payment Collections：UPI 催帳、印地語提醒訊息 | demo |
| jobs | Job Pulse：實習職缺、watchlist | 內建清單，watchlist 存 D1 |
| exams | Exam Navigator：JEE 日期、獎學金、錄取分數 | 內建清單 |
| vendor | Vendor Bill Cutter：店家寬頻、SaaS 帳單 | demo |

`docs/MUSE-VS-STUDIOAPPS.md` 講了定位：Muse 自帶的 Gmail、Calendar 是通用工具，Studio Apps 要做 Meta 不會做的印度在地需求。商業模式寫的是之後靠導購、推薦分潤。

repo 裡還留著一套較早的 FastAPI 版，內容是美國情境（Comcast、Adderall、JFK→LAX），README 的範例 prompt 還是那一套，和線上的印度盧比版對不起來。

## 值得學的設計

### 1. Gmail 讓 Muse 讀，自己只解析

Refund Tracker 不碰 Gmail OAuth。流程是 Muse 用自己的 Gmail connector 搜 `from:(amazon.in OR flipkart.com ...) newer_than:30d`，把信件的 subject、body 整批 POST 到 `/api/v1/gmail/sync`，Worker 用 regex 解析訂單編號、金額、退款狀態，upsert 進 D1（以 `user_id + merchant + merchant_order_id` 當唯一鍵）。

這個分工很聰明：最難審的 Gmail 權限留給 Meta 的第一方 connector，第三方只拿到使用者這次同意給的信件內容，自己也不用過 Google 的 restricted scope 審查。這份操作說明直接放在 `/api/v1/integration/guide` 給 agent 讀。

### 2. 每個回應附 meta 和免責

`withMeta()` 在回應裡加 `data_version`、`sources`、`disclaimer`。GST 期限、考試日期這種錯了會出事的資料，都會叫使用者去官方網站確認。給 agent 的 API 帶出處，模型轉述時比較不會講成定論。

### 3. 寫入動作回 `requires_approval`

取消訂閱、退貨這類動作只回 `status: "requires_approval"` 和一句確認訊息，真正執行要 agent 回頭問使用者。不過目前後面也沒有真的執行邏輯，所以這比較像介面上的約定。

### 4. 一個 Worker、多個網域

`wrangler.jsonc` 把八個 custom domain 綁到同一個 Worker，`registry.ts` 一張表描述產品，每個子網域各有 `/openapi.json`、`/help/muse`。要分開送審七個 connector，但只維護一份部署。

## 安全問題

### 驗證是公開的 demo token

`worker/src/core/auth.ts` 只認一組寫死的 token，像 `studio_demo_all`、`muse_demo_all`，沒有任何正式 token 的機制。這些 token 寫在 README，連不用驗證的 `/health` 都會直接列出來。換句話說，所有 API 對全世界公開。

### 使用者身分直接信 header（IDOR）

`userIdFromRequest()` 從 `X-Studio-User-Id` header 拿使用者 ID，或從 `Bearer user_<id>` 切出來。這個 ID 跟 token 完全沒綁定，呼叫端說自己是誰就是誰。所以拿公開 token 加上別人的 user ID，就能：

- `GET /api/v1/orders`、`/refunds/pending`：讀別人從 Gmail 同步進來的訂單（商品名、金額、訂單編號）
- `POST /api/v1/gmail/sync`：往別人帳下塞假訂單
- `GET /api/v1/sync/status`：看別人同步了幾封信
- Plaid 開了之後更糟：`/plaid/exchange` 可以把自己的銀行綁到別人 ID 下，`/subscriptions/live` 可以用別人存在 D1 的 Plaid access token 讀他的扣款紀錄

Plaid 的 access token 以明文存在 D1 的 `plaid_links` 表。線上 `/health` 回報 `plaid: false`，所以銀行這段目前沒開；但 `d1_persistence` 和 `gmail_order_sync` 都是 `true`，訂單那段是活的。

### 送審文件寫「所有寫入都要使用者同意」

`docs/META-SUBMISSION.md` 準備給 Meta 審核的說明寫「All write actions require user approval」。實際上 `/gmail/sync`、`/jobs/.../watch`、`/plaid/exchange` 都是直接寫入，只有 demo 的取消、退貨會回 `requires_approval`。

### 其他

- 沒有限流，D1 寫入沒有每使用者上限，只有單批 50 封信的限制。
- repo 裡留著 Cloudflare account ID、zone ID、D1 database ID，以及另外五個不相關網域的 Mailcow／SES DNS 設定腳本。都不是密鑰，但會洩漏作者的其他專案和基礎設施。我掃過 git 歷史，沒找到真的 API key。
- 送審文件把 demo token 交給 Meta 做 E2E 測試，這個 token 也是正式環境唯一的驗證。

## 其他觀察

- GST 期限是「次月 11 日 GSTR-1、20 日 GSTR-3B」，只適用月報戶，沒處理季報（QRMP）和政府延期。回應有附「請到 gst.gov.in 確認」，算有交代。
- Money Saver 的訂閱、帳單、藥價全是 `data.ts` 寫死的資料，議價 `POST` 會直接回「Negotiation queued」，但其實什麼都沒排程。
- Muse 目前只在美國（部分資料說還有加拿大）開放，主打印度市場的 connector 短期內能接觸的使用者很有限。

## 我的看法

這是一天做出來、準備大量送審 Muse 目錄的 connector 組合，產品廣度大於深度。可以借的有兩點：

1. **讓平台的第一方 connector 處理敏感授權**（Gmail），自己只處理平台轉來的資料，這是第三方 agent 外掛很實用的分工。
2. **單 Worker 多網域** 管一批小 connector，部署和送審都輕。

但它的驗證設計不能抄。給 agent 平台用的 API，使用者身分要從平台給的 OAuth token 或簽章推出來，不能讓呼叫端自己在 header 宣稱。只要有一個使用者真的同步過 Gmail，現在的線上版就是資料外洩。

對照組：[Muse Trades](muse-trades.md) 是同一平台上更小的單一 connector，llms.txt 寫得比較好；[MUSE Evidence Review Core](muse-evidence-review-core.md) 則是安全防護做得最完整的 Muse 相關作品。
