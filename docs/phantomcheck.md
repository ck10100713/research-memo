---
date: "2026-11-27"
category: "AI 應用"
card_icon: "material-shield-search"
oneliner: "Android 防詐訊息管家：攔所有 App 的通知預覽（不觸發已讀）→ 情報預查 + 多 Provider AI 判詐騙，附 Windows 桌面端區網同步"
tags:
  - security
  - taiwan
  - automation
---

# 幻訊 PhantomCheck 研究筆記

## 資料來源

| 項目 | 連結 |
|------|------|
| GitHub repo | <https://github.com/eric11yothelast-Hwanshen/PhantomCheck> |
| Android `NotificationListenerService` | <https://developer.android.com/reference/android/service/notification/NotificationListenerService> |
| Shizuku | <https://shizuku.rikka.app/> |
| 本機留存 | `~/Documents/myproject/PhantomCheck` |

> Repo 統計：⭐ 39、Kotlin、自訂授權。2026-11-15 建立，到 v5.1.0（versionCode 59），全庫約 11.7 萬行，含 Android App、Windows 桌面端（Compose Multiplatform）、共用協定模組。commit 是大批次 PR（「v5.0.0 巨批實作 #509–#520」），也是 AI 協作產物。
>
> 2026-11-30 補：三天內從 v5.1.0 跑到 v5.6.4（versionCode 70、Desktop 0.12.1），⭐ 43。中間發了 v6.0.0 又整批回退，見下方〈版本動態〉。

## 版本動態（11/27 → 11/30）

| 版本 | 重點 |
|------|------|
| 5.2～5.4 | R1–R17 重構輪、E2E/UI 自動化測試（CI 跑 headless Android emulator）、手機首啟引導、桌面側欄與全域搜尋 |
| 5.5 | 主動情報自癒 + **fail-open**：AI 審查回傳壞掉的 JSON 時視為「通過」並記錯誤，只有明確 `{"relevant": false}` 才擋；桌面聊天狀態收斂成單一 `StateFlow`，手機事件推播、零輪詢 |
| 5.6.0～5.6.1 | AI 對話 SSE 串流、訊息引用到 AI 對話、懸浮球回覆、聯絡人關係視圖、詐騙趨勢儀表板 |
| 6.0.0 | 排程發送、更新通道、整套 UI 改版，Room schema 25 → 28 |
| 5.6.2 | **整批 revert 6.0.0**（`git revert --no-commit` 四個 commit，驗收標準是 `git diff <5.6.1 樹> HEAD` 為空） |
| 5.6.3～5.6.4 | 修「裝過 6.0.0 的人降回 5.x 每次開就閃退」 |

### v6.0.0 回退的教訓：Room 不能降版

code 好退，**資料庫 schema 退不回去**。裝過 6.0.0 的手機 DB 已經是 `user_version = 28`，5.x 的 Room 只認 25，開 DB 直接丟 `A migration from 28 to 25 was required but not found`。

作者的修法（`data/DbDowngradeHelper.kt`）：

1. 在 `Application.onCreate`、Room 建立**之前**，用原生 `SQLiteDatabase` 開同一個 DB 檔。
2. `user_version` 在 26～28 就跑降級腳本（單一 transaction、冪等）：刪掉 v6 新表 `scheduled_sends`、拿掉 `task_template` 的 5 個 v6 欄位（優先 `ALTER TABLE DROP COLUMN`，不支援就照 5.x DDL 重建表）、設回 `user_version = 25`。
3. `DROP TABLE room_master_table`：只刪 identity 那列沒用，Room 2.8 只要這張表存在就會比對 hash，要整張丟掉才會重寫。
4. 全程 try/catch，失敗只記 log；**沒用** `fallbackToDestructiveMigrationOnDowngrade()`，使用者訊息、記事不會被清掉。

還有一個小插曲：第一版 helper 只涵蓋到 27，但實際發出去的 6.0.0 是 28（#641 又加了兩欄），所以 5.6.3 修了還是閃退，5.6.4 才補齊。**寫降級腳本要對「實際發佈的 tag」核 schema，別對 issue 規格核。**

### 開發流程觀察

PR 描述寫明實作 agent 是 OpenCode / Antigravity，review 的是作者（"Vibe review"）。每個 PR 都附「禁止事項確認」（不 force push、不自行 merge、不碰版號）跟自檢清單，版號 bump 固定留給獨立的「發佈同步輪」PR。這套 agent 協作規範本身也值得參考。

## 專案概述

跟 [LINE AI 回覆](line-ai-reply.md) 同一個路數：不碰各家通訊 App 本身，只讀系統通知。差別是範圍和目的：

| | LINE AI 回覆 | PhantomCheck |
|---|---|---|
| 監聽對象 | 只有 LINE | 所有 App（LINE、IG、簡訊…），可設靜音清單 |
| 主要目的 | AI 代回 | 防詐判讀 + 訊息集中管理 |
| 規模 | 1,350 行、零依賴 | 11.7 萬行、Room / WorkManager / Ktor / ML Kit |
| 保活 | 無 | 前景服務 + 心跳 + Shizuku 看門狗 |

功能非常多（AI 助手、記事待辦、11 款小工具、Health Connect、桌面端…），核心還是「通知進來 → 存 DB → 判斷是不是詐騙」。

## 訊息是怎麼拿到的

**一句話：Android 的通知讀取權限（`NotificationListenerService`）。** 對方傳訊息 → 那個 App 發系統通知 → 系統把同一份通知也轉給 PhantomCheck。因為沒打開原 App，所以不會已讀。

```
LINE / IG / Messenger / 簡訊 App 發通知
        │  系統廣播給所有有「通知存取權」的 listener
        ▼
NotificationCollectorService.onNotificationPosted(sbn)
        │
        ├─ 過濾：自己的通知、App 靜音、持續性通知、群組摘要通知
        ├─ 解析：MessagingStyle → EXTRA_TEXT / BIG_TEXT → 最後一則 message
        │        寄件者 = MessagingStyle 最後一則的 person.name
        │        對話 key = EXTRA_CONVERSATION_TITLE（群組名）或寄件者
        ├─ 去重 / 抽增量（見下表）
        ├─ 自己回覆的 echo 抑制
        ▼
Room DB → 情報預查（URL / 加密貨幣地址）→ AI 批次分析 → DecisionEngine → 警示
```

`AndroidManifest.xml` 裡就是一個綁 `BIND_NOTIFICATION_LISTENER_SERVICE` 的 service，使用者要手動到系統設定開「通知存取權」。主要程式在 `app/src/main/java/com/phantom/checker/service/NotificationCollectorService.kt`（1,945 行），解析邏輯在 `onNotificationPosted`。

### 從通知抽文字的順序

```kotlin
val messagingStyle = NotificationCompat.MessagingStyle.extractMessagingStyleFromNotification(notification)
val rawText = extras.getCharSequence(Notification.EXTRA_TEXT)
    ?: extras.getCharSequence(Notification.EXTRA_BIG_TEXT)
    ?: messagingStyle?.messages?.lastOrNull()?.text
```

寄件者頭像也從 `EXTRA_MESSAGES` 裡的 `Person.icon` 抓，抓不到才退回 App 圖示、首字母頭像。

### 通知 ≠ 訊息，要處理的坑

這段是整個 App 最有參考價值的地方。通知是「顯示用」的，同一則訊息可能被發好幾次，或一則通知裡疊了好幾則訊息：

| 問題 | 做法 |
|------|------|
| 同一個通知被更新，內文是「舊訊息 + 新訊息」疊起來 | 記住同 `sbn.key` 上次的文字；新文字若是以舊文字開頭，只取尾巴那段當新訊息 |
| 系統 re-post（內容、`postTime` 都沒變） | 通訊類通知同 key 同內容同時間就丟掉 |
| 非通訊類通知只是數字在跳（下載進度、計時） | 數字和空白正規化後一樣就節流，秒數可以每個 App 個別設 |
| listener 斷線重連後，系統把舊通知重播一次 | `postTime` 早於連線時間就標成疑似重播，再拿 `sha256(pkg|key|title|text)` 去 DB 查 ±視窗內有沒有收過 |
| 自己從 App 內回覆後，原 App 通知又秀出自己的話 | 3 分鐘內的回覆記錄，用 Dice bigram 相似度 ≥ 0.9 比對，命中就不存；群組裡還會先剝掉「我的名稱：」前綴 |

### 簡訊走哪條

簡訊**一樣走通知路徑收錄**，避免重複。`SMS_RECEIVED` 廣播接收器（`service/AutoReply.kt`）只負責勿擾時段自動回簡訊，有每人 4 小時冷卻、每日 3 次上限。

### Shizuku 是拿來做什麼

Shizuku 不是用來讀訊息的，是用來**讓 listener 不要死**。國產 ROM 常把背景服務殺掉或悄悄撤掉通知權限，Shizuku 拿到 adb 等級權限後跑這些指令（`shizuku/ShizukuKeepAlive.kt`）：

| 指令 | 用途 |
|------|------|
| `cmd notification allow_listener <component>` | 權限被撤掉時自動補回 |
| `dumpsys deviceidle whitelist +<pkg>` | 加入省電白名單 |
| `cmd appops set <pkg> RUN_ANY_IN_BACKGROUND allow` | 允許背景執行 |
| `am set-standby-bucket <pkg> active` | 固定在 active bucket |
| `pm grant <pkg> <perm>` | 一鍵補 runtime 權限 |

沒 Shizuku 也能用，斷線時走 `requestRebind()`（Android 11+）加 WorkManager 心跳補救。

### 回覆怎麼送

跟上一篇一樣：從 `activeNotifications` 找同 App、同對話的通知，填 `RemoteInput` 再觸發 action 的 `PendingIntent`（`sendReplyToNotification`）。找不到可回覆的通知就誠實回報失敗。

### 桌面端的訊息從哪來

Windows 桌面端不自己抓訊息。電腦開 `wss://<lan-ip>:49515/link`，手機主動連過去，把 DB 裡的訊息同步上去；配對靠 QR Code + 6 位數單次碼 + TLS 憑證指紋綁定。

## 防詐判讀管線

1. **情報預查（不用 AI）**：抽出 URL、短網址、BTC/ETH/TRON 地址，查本地 72h 快取 → `fraud.tw`（165 通報）→ Google Safe Browsing → 選配 PhishTank / Chainabuse。只送網址或地址，不送全文。命中直接警示。
2. **AI 分析**：多 Provider（Mistral、OpenAI、Groq、OpenRouter、Gemini、DeepSeek），同一 App 的訊息會短暫累積再批次送；失敗進 WorkManager 離線佇列。
3. **`DecisionEngine` 決策**：確定性訊號優先，AI 分數有上限；要自動標成 `scam` 必須有情報命中、加密貨幣地址或具體詐騙操作，只有一般連結或寄件者是 30 天熟人就降級成確認卡。

## 目前限制 / 注意事項

| 類型 | 說明 |
|------|------|
| 只看得到通知 | 原 App 關通知或關「顯示內容」就收不到；圖片、貼圖只剩「傳送了一張貼圖」這類字 |
| 通知格式依賴 | LINE 這類 App 改通知結構（MessagingStyle 欄位、疊加方式）解析就會偏 |
| 隱私 | 開 AI 分析後，訊息全文會送第三方 AI（情報預查只送網址）；通知權限本身能讀到所有 App 的通知，包含 OTP |
| 權限面很大 | SMS 收發、通訊錄、日曆、健康資料、相機、裝 APK、Shizuku shell。功能是使用者自己開的，但攻擊面大 |
| 自更新 | 從 GitHub Releases 下載 APK 安裝，信任鏈就是作者的 GitHub 帳號和簽章金鑰 |
| 成熟度 | 兩週長到 11.7 萬行，README 一段寫到幾百字，功能堆疊快；未實際 build、未實機測試 |

## 研究價值與啟示

### 關鍵洞察

1. **「不觸發已讀」的原理就是通知讀取權。** 所有「偷看 LINE 不已讀」的 App 都是這招，沒有任何黑魔法，限制也一樣：通知裡沒有的東西就拿不到。
2. **難點是把「通知」還原成「訊息」。** 疊加式通知抽尾巴、re-post 判斷、斷線重播用 hash 查 DB、自己回覆的 echo，這幾個處理比 AI 那段更值得抄。LINE AI 回覆只處理了 LINE 一家的雙通知，這裡是泛用版。
3. **保活才是 Android 背景 App 的真正戰場。** Shizuku 在這裡的角色是「防止通知權限被 ROM 撤掉」，這個用法在其他 listener 類 App 也通用。
4. **先跑零 token 規則再叫 AI。** 情報庫命中就直接警示、不吃額度，AI 只當語義補充且分數封頂，降低誤判又省錢。
5. **大改版要先想好怎麼退。** v6.0.0 回退證明 code revert 很簡單，難的是已經升級的本機 DB。上線 schema migration 前先備好 downgrade 路徑。

### 與其他專案的關聯

- [LINE AI 回覆](line-ai-reply.md)：同樣靠 `NotificationListenerService` + `RemoteInput`，只做 LINE 代回；可以把那篇當這篇的最小版本看。
