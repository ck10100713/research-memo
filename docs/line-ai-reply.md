---
date: "2026-11-27"
category: "AI 應用"
card_icon: "material-message-reply-text-outline"
oneliner: "免 root 的 Android App：攔 LINE 通知 → 丟給 Gemini/OpenAI 擬回覆 → 用通知的 RemoteInput 直接代回，不用開 LINE"
tags:
  - automation
  - taiwan
  - chatbot
---

# LINE AI 回覆（LineAiReply）研究筆記

## 資料來源

| 項目 | 連結 |
|------|------|
| GitHub repo | <https://github.com/steve19860004/line-ai-reply> |
| Releases（CI 自動出 APK） | <https://github.com/steve19860004/line-ai-reply/releases> |
| Android `NotificationListenerService` | <https://developer.android.com/reference/android/service/notification/NotificationListenerService> |
| Android `RemoteInput`（通知直接回覆） | <https://developer.android.com/develop/ui/views/notifications/build-notification#reply-action> |
| 本機留存 | `~/Documents/myproject/line-ai-reply` |

> Repo 統計：⭐ 1、Kotlin、GPL-3.0。2026-11-26 建立，一天內 23 個 commit、release 到 `build-22`，commit 作者多為 Claude（vibe coding 產物）。整個 App 約 1,350 行 Kotlin，**零第三方依賴**（`dependencies {}` 是空的）。

## 專案概述

這是給**個人 LINE 帳號**用的 AI 自動回覆 App，跑在使用者自己的 Android 手機上。LINE 官方的 Messaging API 只開給官方帳號（OA），個人帳號沒有任何 API 可以接。這個專案繞過去的方式是：不碰 LINE 本身，只監聽 LINE 發出來的**系統通知**，再用通知上自帶的「回覆」按鈕把 AI 寫好的字送回去。

所以它不需要 root、不需要 Shizuku、不需要無障礙服務，也不用逆向 LINE 協定。代價是它能做的事被 Android 通知系統框死：只看得到通知裡有的文字（貼圖、圖片看不到），回覆鈕失效就送不出去。

目標使用情境偏「小商家／接單族用個人 LINE 做生意」：外出模式、新朋友歡迎語、關鍵字自動回、急件提醒、每人每日上限這些功能，都是客服需求。

## 技術架構

```
LINE App 發通知
      │
      ▼
LineListener (NotificationListenerService)
      │  只處理 jp.naver.line.android
      ├─► MsgStore：每則訊息存本機（收回救回，常駐）
      │
      ├─ 過濾：總開關 / 群組 / 白名單 / 黑名單 / 間隔 / 回聲偵測
      │
      ├─ 決定回覆內容（優先序）
      │    外出模式固定字 > 新朋友歡迎語 > 關鍵字規則 > AI
      │                                              │
      │                     Ai.kt：Gemini 或 OpenAI 相容端點
      │                     前後文 = 匯入的 LINE 聊天記錄 + 最近 5 則通知
      │
      ├─ 可自動送？（autoSend + 有回覆鈕 + 時段內 + 未達每日上限）
      │    ├─ 是 → fireReply()：填 RemoteInput、送出 action PendingIntent
      │    │        送完 cancelNotification()，逼 LINE 下次給新的回覆鈕
      │    └─ 否 → 擬稿：懸浮視窗（SYSTEM_ALERT_WINDOW）或自家通知「送出／略過」
      │
      └─ 安全煞車：60 秒內自動送 ≥ 6 次 → 自動關掉 autoSend
```

| 檔案 | 行數 | 職責 |
|------|------|------|
| `core/LineListener.kt` | 362 | 主流程：過濾、決策、送出、擬稿、去重 |
| `ui/MainActivity.kt` | 387 | 設定頁（純程式碼排版，沒有 XML layout） |
| `core/Prefs.kt` | 209 | 所有設定，`SharedPreferences` 包一層 |
| `core/Overlay.kt` | 112 | 懸浮視窗擬稿 |
| `core/Ai.kt` | 91 | 用 `HttpURLConnection` 直接打 Gemini / OpenAI，429/5xx 重試 2 次 |
| `core/MsgStore.kt` | 60 | 最多 500 則訊息備份，JSON 字串塞在 SharedPreferences |
| `core/LineChatParser.kt` | 44 | 解析 LINE 匯出的 `.txt` 聊天記錄當前後文 |

### 幾個值得看的實作細節

| 問題 | 做法 |
|------|------|
| LINE 同一則訊息常發兩個通知（一個有回覆鈕、一個沒有） | 用「標題 + 內文」當 key，20 秒內有鈕那個送了，沒鈕那個就不跳擬稿 |
| 自己送出的回覆又被當成新訊息（迴圈） | `lastSentReply[key]` 記住剛送的字，看到一樣的就略過 |
| 同一對話第一句後回覆鈕就失效 | 送完主動 `cancelNotification()`，讓 LINE 下次重發新的 action |
| AI 判斷不該回 | prompt 要求回空字串，空字串就不送 |
| 回覆裡要帶對方名字或時間 | `{名字}` `{時間}` `{日期}` 變數替換 |

## 快速開始

1. 到 Releases 下載 `LineAiReply.apk` 安裝（或自己 `gradle :app:assembleRelease`，沒設簽章環境變數就用 debug 簽）。
2. 開「通知讀取權限」，LINE 要開通知且開「顯示訊息內容」。
3. 填 AI 金鑰（預設 Gemini，模型 `gemini-3.5-flash-lite`；或填 OpenAI 相容 endpoint）。
4. 先用**擬稿模式**跑一陣子，確認語氣對了再開全自動。

## 目前限制 / 注意事項

| 類型 | 說明 |
|------|------|
| 服務條款 | 自動代回個人 LINE 帳號可能違反 LINE ToS，作者自己也在 README 警告 |
| 隱私 | 每則訊息（含對方名字與前後文）都會送到你設定的 AI 供應商；對方不知道 |
| 簽章金鑰外洩史 | 初版 commit `b4cab13` 把 `lineai.keystore` 和明文密碼一起推上公開 repo，後來 `75abed3` 改走 GitHub Secrets，但**舊金鑰還留在 git 歷史**。如果你裝過 build-21 以前的 APK，理論上任何人都能用舊金鑰簽出可覆蓋安裝的 APK |
| 金鑰儲存 | API key 存在一般 `SharedPreferences`（`MODE_PRIVATE`），沒用 Android Keystore 加密；有設 `allowBackup="false"`，至少不會被雲端備份帶走 |
| 能力上限 | 只讀得到通知文字，貼圖、圖片、檔案都看不到；LINE 改通知格式就會壞 |
| 狀態在記憶體 | 去重、每日計數、煞車計數都放 companion object，Service 被系統殺掉就歸零 |
| 成熟度 | 一天寫完的專案，沒有測試，commit 訊息大多在修「送不出去」這類通知時序問題 |

## 研究價值與啟示

### 關鍵洞察

1. **通知 RemoteInput 是個人通訊軟體唯一的「官方」自動化入口。** 沒有 API 的 App（LINE、WhatsApp 個人版），只要它支援通知直接回覆，第三方就能用 `NotificationListenerService` 拿到 action 再觸發。這比無障礙服務點畫面穩，也比逆向協定安全得多。
2. **難的是通知時序。** AI 呼叫只有 90 行，真正花時間的是 LINE 的雙通知、回覆鈕用一次就失效、自己的回覆回聲。看 commit 歷史，後半段幾乎都在修這些。做這類工具，該先花時間觀察目標 App 的通知行為。
3. **擬稿模式加安全煞車是合理的預設。** 預設 `autoSend = false`，加上 60 秒 6 次自動停、每人每日上限、回一次就轉擬稿，等於承認 AI 代回會出事，把人留在迴路裡。
4. **vibe coding 產物的典型風險就在這裡。** 功能齊、零依賴、能用，但第一版就把簽章金鑰和密碼推上公開 repo。用 AI 快速做 App 時，secrets 管理要第一天就處理好，事後補救洗不掉 git 歷史。

### 與其他專案的關聯

- [LINE Chatbot Boilerplate](line-chatbot-boilerplate.md)、[LINE Bot Multimodal RAG](linebot-multimodal-rag.md) 走的是官方 Messaging API（OA 帳號、webhook、伺服器端）；這個專案走手機端通知，服務的是**個人帳號**，兩條路剛好互補。
- [LINE Rich Menus Manager](line-richmenus-manager.md) 同樣是補 LINE 官方工具缺口的小工具。
