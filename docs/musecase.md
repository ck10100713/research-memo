---
date: "2026-12-21"
category: "資源彙整 / Awesome List"
card_icon: "material-lightbulb-on-outline"
oneliner: "Museable(musecase.dev)是獨立經營的 Meta Muse 使用案例畫廊,2026-12-21 首頁標示 1,227 筆真實案例(llms.txt 寫 1,330 筆貼文),18 個生活化分類:省錢、旅遊、理財、家庭、健身、藝術、電影、迷因等,另有約百個 connectors 目錄、瀏覽量排行榜與架構部落格。跟 shipwithmuse 比少了 Glimmer 本地模型與 benchmark,跟 Use of Muse 比規模大得多但沒有 guides 與繁中版;案例一樣是單一貼文自述、未獨立驗證,卡片流混贊助與廣告"
tags:
  - ai-agents
  - use-cases
  - meta-muse
  - directory
---

# Museable(musecase.dev)研究筆記

## 資料來源

| 項目 | 連結 |
|------|------|
| 網站 | <https://www.musecase.dev/> |
| 分類 | <https://www.musecase.dev/categories/saving-money>(其餘見 llms.txt) |
| Connectors 目錄 | <https://www.musecase.dev/connectors> |
| 排行榜 | <https://www.musecase.dev/leaderboard> |
| 部落格 | <https://www.musecase.dev/blog>(架構解析、求職、小生意等) |
| 機器可讀索引 | <https://www.musecase.dev/llms.txt> |
| 經營者 | 未公開具名(站名 Museable),獨立社群畫廊,FAQ 明說與 Meta 無關、未獲背書 |

> 2026-12-21 抓取:首頁標題「Meta Muse use cases: 1227 real examples」;llms.txt 寫收錄 1,330 筆公開貼文與影片,兩數字不一致(推測 llms.txt 更新較慢或含未上架)。本筆記讀了首頁、llms.txt(分類筆數與最熱門案例)、connectors、leaderboard、small-businesses 與 Weirdly genius 分類頁,案例以 llms.txt 的 Most viewed 清單與首頁最新卡片為主,未逐筆讀完 1,227 筆。

## 一句話

一個「大家實際拿 Meta Muse 做了什麼」的畫廊型目錄,分類走生活化路線(連迷因、電影、藝術都各成一類),每筆附原始貼文連結與作者;附帶 connectors 生態目錄和依原貼文瀏覽量排的排行榜。

## 站的結構

- **案例來源**:X、Threads、YouTube、TikTok、Instagram、Reddit 公開貼文與影片;也可投稿(貼公開連結),審核後上架。每筆標作者、來源平台、原貼文瀏覽量。
- **分類**(18 個,llms.txt 筆數,多重標籤所以加總大於總數):Memes 103、Weirdly genius 101、Art 101、Getting things done 100、Money & investing 97、Building ideas 86、Movies 86、Saving money 85、Trips & travel 85、Keeping fit 79、Finding deals 75、Work & career 66、Family life 62、Cooking & food 52、Around the house 45、Sports 40、Learning 33、Games 33。
- **Connectors 目錄**:約百個 Muse 連接器,分 Available / Upcoming / Community 三段,標來源(Meta 官方、Partner、Vendor、社群貼文),如 Gmail、GitHub、Plaid、Shopify、Tailscale、Philips Hue;Upcoming 有 Instacart、Walmart、Expedia 等零售商。
- **排行榜**:依原貼文瀏覽量排序,第一名 139 萬次瀏覽;只反映傳播熱度,不反映成效。
- **部落格**:4 篇長文——Muse 架構解析(model、Secure VM、Sentinel 權限)、能不能幫忙找工作、如何找 Muse 用法、小生意版說明。
- **商業模式**:贊助位 $5/週(5 個名額),卡片流中混入贊助與第三方 app 廣告(如 vercat、PokerGod)。

## Muse 可以做哪些事(依分類一一記錄)

### 省錢跑腿與理財(Saving money 85 + Money & investing 97 + Finding deals 75)

- **帳單議價**:AT&T 光纖 $80→$40/月加三個月免費;兩戶 AT&T 共省 $1,920 加保險年省 $1,156;Verizon FiOS 年省 $180;Xfinity 電話議價,遇到驗證簡訊讀不到就把使用者即時接進通話。
- **保險比價**:車險同保障年省 $3,500,agent 直接買新保單、取消舊的;寵物保險從一年 Chewy 訂單 47 份 PDF 篩出 10 份合格收據理賠,拿回 $500+。
- **信用修復**:一小時內兩筆 collections 從信用報告移除;稽核三大徵信局、申訴 $199 與 $73 不明欠款。
- **無人認領財產**:找到 15 年前欠款 $407.79 並填表申請,支票寄到家。
- **投資**:連 Robinhood agentic trading 帳戶;掃 email 找持股來建個人化 Feed。
- **比價購物**:找綠色羽絨外套、套用有效折扣碼買到最低價,順便依食譜裝好 Whole Foods 購物車。

### 旅遊(Trips & travel 85)

- 班機延誤 7 小時,5 分鐘內申請到 Delta $250 credit、改訂新航班、還自己回了客服 email。
- 訂票後持續監測票價,United 降價時追回 $1,026 flight credit。
- 日本行所有餐廳全訂好,還用日文跟箱根飯店談到官網上沒有的晚餐時段。
- 泰國蜜月:同時跟兩家飯店談、訂到蜜月套房(與護照預約、Marketplace 出清同屬一則「3 小時全搞定」貼文)。

### 生活行政與家庭(Getting things done 100 + Family life 62 + Around the house 45)

- **打電話訂東西**:打去麵包店訂 8 吋栗子生日蛋糕($36.95),附完整通話逐字稿,是站上最熱門案例之一。
- **Marketplace 出清自動化**:上架、議價、通知買家取貨時間、保留備選買家,錢進 PayPal;本人只負責面交。
- **收件匣與檔案**:Casey 的 agent「Hal」管數十年 email;把父母健保 email 自動歸進正確 Drive 資料夾(沒被告知資料夾名),還自己抓到重複資料夾,接著用 PARA 法整理整個 Drive。
- **居家**:77 歲媽媽的 agent 第一天就幫忙找排水溝報價;自然語言控制家庭自動化;依評論與 Reddit 找 $50 以下、週日可約的理髮店並訂好。
- **餐食**:Plantry 家庭餐食規劃(購物清單、庫存、拍冰箱照片盤點);把 5 年存的 IG 食譜 reels 變成個人食譜書。

### 工作與小生意(Work & career 66)

- 水管公司老闆早上 6 點躺床上傳訊息給 agent,它更新工單板、傳訊息給客戶、在 Slack 通知辦公室經理、提醒技師。
- 工作費用報銷追趕:落後的 expense reports 全部補齊核准付款。
- 成長行銷:找競品 IG 貼文的按讚者,自動 DM 促銷;開 Shopify 店面。
- 求職:部落格專文整理 Muse 幫忙找工作的真實案例。

### 做東西(Building ideas 86 + Games 33)

- 個人時尚造型 app:餵身高體重三圍、照片、常逛的 20 家店與預算,組出整套穿搭。
- 在 Muse 的 VM 裡跑 Claude Code(2 vCPU、約 8GB RAM、100GB 磁碟),用排程任務當橋接、xterm.js 做終端機。
- 「議會」模式:讓 Muse 指揮 Claude Code、Codex、SuperGrok 與 Gemini API 一起做網站、互相驗證答案。
- 24/7 Notion 資料庫維護 agent「Oracle」;Musecade 文字冒險街機;500 個產品 icon 一次對話規劃、渲染、建目錄。

### 創意、娛樂與怪招(Art 101 + Movies 86 + Memes 103 + Weirdly genius 101 + Sports 40 + Keeping fit 79 + Learning 33 + Cooking & food 52)

- 把 agent 當電子雞養(Noodle、企鵝造型加自製 app icon)。
- 鑑定 1966 年海灘徽章:eBay 查證加翻 800 人 Facebook 收藏社團,順便做兒童足球練習計畫。
- 把 2,572 篇舊貼文下載進 VM 做向量嵌入,變成语意搜尋檔案庫。
- 陌生人的 Muse 打電話給自己的 Muse,兩邊辯論加密協定(agent-to-agent)。
- 「super-sick dancing」28 秒動畫影片;健身、學習、電影片單、運動訓練等生活型案例各成一類,是三站中分類最生活化的。

## 與前兩站的對照

| 面向 | Museable(musecase.dev) | shipwithmuse | Use of Muse |
|------|-------------|--------------|-------------|
| 規模 | 1,227 筆(首頁)/1,330 筆(llms.txt) | 1,249 筆 | 317 筆 + 57 篇 guides |
| 範圍 | 個人 agent 生活/工作/創意,含迷因與藝術 | 另含 Glimmer(200)、benchmark(146)、開發者生態 | 只收個人 agent 生活/工作 |
| 獨有內容 | connectors 目錄(約百個)、瀏覽量排行榜、架構部落格 | 本地模型跑法、逆向工程、站方統計長文 | 定價/安全專文、四家對決、繁中 guides |
| 形式 | 畫廊卡片 + 分類頁,英文 | 卡片目錄 + 長文,英文 | 目錄 + 7 故事 guides,繁中完整 |
| 商業模式 | 贊助位 $5/週、卡片流廣告 | 贊助位 | 電子報、投稿 |
| 共同點 | 單一貼文自述、附原文連結、成功偏誤 | 同左 | 同左 |

三站案例高度重疊:車險年省 $3,500、AT&T $80→$40、水管公司、無人認領財產等明星案例在三站都出現,本質上是同一批 X/Threads 貼文被三個目錄重複收錄。Museable 的價值在 connectors 目錄與生活化分類;想看模型與開發者面選 shipwithmuse,想照著做選 Use of Muse 的 guides。

## 評價

**好用的地方**

- 分類最貼近一般使用者:健身、家庭、電影、迷因都有專區,找生活靈感最快。
- connectors 目錄實用:一眼看 Muse 能接哪些服務、哪些還在 Upcoming、哪些是社群做的。
- 每筆標原貼文瀏覽量與作者,查證路徑清楚;架構部落格有引用一手來源。

**要注意的**

- 案例是當事人自述、單一來源,金額與成效未獨立驗證;排行榜排的是傳播量,不是成功率。
- 首頁 1,227 與 llms.txt 1,330 數字不一致,分類筆數因多重標籤加總遠超總數,統計只能當量級參考。
- 卡片流混贊助與第三方廣告,部分案例本身是邀請碼推廣(如 Noodle 貼文附 token 邀請碼),有行銷動機。
- 與 Meta 無關的獨立站,經營者未具名;connectors 的 Available/Upcoming 狀態以站方整理為準,可能過時。
