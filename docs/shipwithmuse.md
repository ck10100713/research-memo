---
date: "2026-12-21"
category: "資源彙整 / Awesome List"
card_icon: "material-lightbulb-on-outline"
oneliner: "shipwithmuse 是 Mohith Kumar 整理的 Meta Muse 使用案例目錄,2026-12-21 收錄 1,249 筆,每筆附原始貼文/repo/影片連結。最大類是生活跑腿(259 筆):議價帳單、退費、訂閱稽核、訂票;其次是本地開源模型 Glimmer(200)、寫程式與開發工具(192)、benchmark 與研究(146)。案例多為單一貼文自述、未獨立驗證,適合找靈感與看 Muse 能做什麼,不適合當成效證據"
tags:
  - ai-agents
  - use-cases
  - meta-muse
  - directory
---

# shipwithmuse(Meta Muse 使用案例)研究筆記

## 資料來源

| 項目 | 連結 |
|------|------|
| 網站 | <https://shipwithmuse.live/> |
| 經營者 | Mohith Kumar([X @mohithkumar808](https://x.com/mohithkumar808)),獨立目錄,與 Meta 無關 |
| 案例總覽文 | <https://shipwithmuse.live/blog/muse-use-cases> |
| 機器可讀索引 | <https://shipwithmuse.live/llms.txt>(每筆 build 頁面加 `.md` 有 markdown 版) |
| 收錄說明 | <https://shipwithmuse.live/about> |

> 2026-12-21 抓取:**1,249 筆案例**,首頁標題「1,249 Meta Muse Use Cases & Real Examples」。涵蓋 Muse 個人 agent、Muse Spark 模型、Muse Code、開源權重模型 Muse Glimmer 與 connectors。

## 一句話

一個「大家實際拿 Meta Muse 做了什麼」的目錄。從 X、Reddit、GitHub、影片、部落格蒐集貼文,人工分類成卡片,每筆附原始出處(站上叫 receipt)。想知道 Muse 能做哪些事,看這裡比看官方宣傳具體。

## 站的規模與分類

依主題分 10 類(2026-12-21 數字,類別之間有重疊):

| 分類 | 筆數 | 內容 |
|------|------|------|
| Errands & personal agent | 259 | 生活跑腿:帳單、退費、訂票、家庭行政 |
| Local & open models | 200 | 幾乎全是 Muse Glimmer 30B 本地跑法與量化 |
| Coding & dev tools | 192 | Muse Code、Spark 寫程式、生態工具 |
| Benchmarks & research | 146 | 獨立評測、逆向工程、安全分析 |
| Connectors & MCP | 97 | 自製連接器、MCP 整合 |
| Content & creative | 80 | 影片、podcast、社群內容 |
| Games & 3D | 79 | 用 Spark/Glimmer 做的遊戲 |
| Business & commerce | 79 | 小生意後台、電商、廣告 |
| Agents & automation | 65 | 多 agent、排程自動化 |
| Apps & websites | 52 | 個人 app、網站、dashboard |

依來源分:X 貼文 544、GitHub 175、資源整理 139、Reddit 127、Skills 110、影片 91、網站 54、指南 9。

另外有站方自己寫的長文(用例總覽、自動化食譜、connector 指南、定價、Glimmer 本地安裝、與 ChatGPT/Claude 比較等)和入門指南,品質比卡片本身高,因為有做跨案例統計。

## Muse 可以做哪些事(依類別記錄)

### 1. 省錢跑腿(最大宗,約兩成案例跟錢有關)

站方 2026-09-28 人工讀完 206 筆 errand 案例的統計:約六分之一有報出具體金額;保險比價換約的中位數約省 $1,356/年,帳單議價中位數約 $540/年。成功模式很一致:**任務有邊界、給價格上限、對方有線上客服或電話**。

- **帳單議價**:Chandra Bhavanasi 設定「AT&T 任何低於 $70 的方案都接受」,結果月費 $80 降到 $40 再送 3 個月免費;Basil 讓 Muse 打電話給 Spectrum,$75 降到 $40;William Geronco 開 Verizon 線上客服後去睡覺,醒來月費 $516 降到 $386;Nate 說 10 分鐘內 WiFi 帳單省 $300。
- **訂閱稽核**:掃六個月 email 收據,找到一個忘了的 $100/月方案(約 $1,200/年);Chris Abraham 的 Muse 取消一個一年沒用的書籍訂閱並依退費政策討回一年費用;Feifei Qiu 一小時省約 $720(把方案移到沒用到的 Verizon 權益、取消三個自動續訂)。
- **退費與爭議**:Delta 延誤補償約五分鐘拿到 $250 credit;Yair Savlevi 的 Muse 盯著已訂的 United 票價,降價後跟客服聊到 $1,000 credit;Holdy 讓 Muse 登入醫療入口逐行質疑帳單,找到重複收費,省超過 $4,000(站上最大單筆);Armand Ruiz 累計討回 $2,120.95,含 $516 獸醫理賠;ChrisUniverse 晚上 7:09 送出信用爭議,8:25 兩個催收帳戶被刪除。
- **找無人認領財產**:查住過的每個州,Lincoln 找到超過 $800、約 10 分鐘填完表;Bob Troia 找到 1999 年雇主的 401(k);也有人只找到 $48–$88.92。
- **保險比價**:Joe Devoy 車險同保障省 $3,500/年;Jason Luongo 上傳保單去健身,15 分鐘後省 $1,156/年;Minh Phan 蒐集四家報價當天換約,$500 降到 $335/月。
- **客服代打**:Prakash 咖啡訂閱寄錯數量,Muse 登入帳號(含 email 一次性密碼)處理客服;Amir Atefi 讓 Muse 找出沒在用的訂閱,經許可後向 Delaware 州務卿辦完公司解散文件再取消 LegalZoom 訂閱。

### 2. 旅行與訂票(第二大宗)

Muse 在自己的 cloud VM 裡用瀏覽器,可以跑人會放棄的大量搜尋。

- Deep Mehta 讓它跑 146 次現金+里程機票搜尋(21 個城市、7 個日期)找最便宜的歐洲來回。
- Lyn Loi 第一次去日本,火車、活動、餐廳約 10 分鐘訂完。
- Erik Lammerding 找到克羅埃西亞到義大利的汽車渡輪,省 $2,200 租車異地還車費。
- Shashanka Rao 訂 Bilbao 到 San Sebastián 巴士:Amex 不能用就換 Visa,訂錯班次後重訂並拿到退款。
- Ryanair 拒絕美國卡,Muse 改用 PayPal 完成訂票;Heathrow 停電時有家庭的 Muse 找到航廈內飯店並預填訂房。
- jakef 當晚音樂會拿到兩張 $117 的樂團席位。
- 官方連接器加速:Duffel(500+ 航空公司)、Ticketmaster、Fever;付款走 Stripe Link、Shop Pay、PayPal。

### 3. 家庭、健康與日常行政

站方說這是「試過就留下來」的安靜類別。

- EVA 家庭助理:兩個小孩的學校、游泳隊、截止日整合到一個行事曆;有家長讓 Muse 盯四個小孩在四個訊息 app 的運動行程,每天彙整一份;Shabbir 讓它搶兩個小孩的游泳課名額。
- 表單:Payman Hodaie 的 Muse 在沙發上辦完兒子學校同意書;Cyrus 說美國護照更新辦了約 95%;Confucius 送出路面坑洞維修申請,五天後修好。
- 居家:PREEM 把快壞的熱水器型號傳給 Muse,最後 $1,450 安裝(原報價 $2,300);Dylan Heagy 拍冰箱白板,Muse 照清單在 Sam's Club 下單。
- 健康:Armand Ruiz 讓 Muse 五分鐘內寄信給診所、留語音、填新病人表;Sina 用它處理藥物續領;Avidan 每天早上收到血糖數據連結飲食支出的摘要;Function Health 會員可連結檢驗結果讓 agent 做個人化計畫(廠商公告)。
- Rajiv Karanam 的出租房「自己管理自己」:租約、保險、支出帳本保持更新,每週查信箱、每月支出報告、自動寄信給房客。
- Nicolas Bustamante 一天內:Muse 買襪子、訂 Whole Foods 雜貨、預約清潔、挑晚餐漢堡,還先取消訂閱省了 $200。

### 4. 小生意與工作後台

- Jon ONeill 水管公司:早上 6 點傳一則訊息,Muse 更新工作看板、傳訊息給客戶、8 點前在 Slack 簡報辦公室經理並通知技師。
- Rich Rose 用一週讓 Muse 跑沙龍後台:訂單表、庫存檢查、掃描文件。
- Manik Sharma 讓 Muse 當應收帳款主管,寄信給每個有未付發票的夥伴。
- Dmitry Korzhov 問一個廣告支出問題,Muse 對帳 Meta、pixel、GA4,找到每週漏 $1,742。
- Bryan 的 Muse 花四天爬 3,000 個郡記錄網站找可承接的 VA 房貸。
- Facebook Marketplace:Angus Hardy-Francis 幾分鐘上架六件;有人讓 Muse 對約 50 個賣家殺價,找到全新 MacBook Pro $2,500。
- 商家側:Shopify 商店可透過 Shop Pay 在 Muse 內購買;Muse for Marketing 連接器接 Google Ads、Meta Ads、SEO 工具與 Shopify 等監看廣告。

### 5. 內容與創意

- Jake 讓 Muse 找到剪好沒發的影片,約兩分鐘全部排程發布。
- Matt Deitke 把一整本書變 podcast 系列,subagent 平行處理各章;David Singleton 每天一集 AI 新聞 podcast。
- 有人出版兩本 Amazon KDP 書;Marco H 讓它查 15,000 個追蹤者誰沒回追。
- Muse Video 2 / Image 2:9 分鐘短片《The Keepers of Odds and Ends》10 天完成;Higgsfield 用 MCP 做王家衛風短片;fal 上架 Muse Image(會規劃構圖、用工具、自我修正的 agentic 影像模型)。
- Michelle Ko 用原生多模態的 visual grounding + coding 做互動 UI(瑜伽姿勢修正)。

### 6. 做個人 app 與網站

Muse 在 VM 寫 code,發布分享頁。定位是個人工具,不是正式軟體。

- Dre Voudouris 約 10 分鐘做 workout tracker;Pavuluri Gopikrishna 取消熱量追蹤訂閱,改用 Muse 做的拍照版。
- Armand Ruiz 給女兒做每日計息的兒童銀行 app。
- Chiasmus Capital 把 Google Drive 的電子書做成私人圖書館 app,依主題分書架、像真書翻頁。
- wyn 的 Muse 做了網站賣給兩家本地商家(約 50 次推銷成 2 家)。
- o1ie12 用 5–6 個 prompt 在 Meta AI 裡用 Spark 做單檔行銷站(hash routing、GSAP、Three.js),無手動改 code。
- Amjad Masad 宣布 Muse 可以在 Replit 上做 app。

### 7. 自製連接器與自動化

進階使用者不再讓 Muse 點網站,而是給它直接存取。

- 從 API key 做 Linear 連接器不到一分鐘;TickTick 整合五分鐘;給自己做 Strava 連接器維持比賽計畫。
- Zach Holman 同步一個沒有官方 API 的 todo app;有人把 Muse VM 加入 Tailscale 網路操作家裡伺服器。
- Trevin Chow 的常駐 prompt:每個工作日早上幫 14 天行事曆加交通緩衝。
- Taylor Arndt 連接 Gmail、Google Calendar、GitHub 與自己的產品管理工具後,Muse 從行事曆推斷她的 COO 角色,變成持續的任務管理幫手。
- Telep IO 的開源連接器目錄:agent 準備真實世界動作(寄信、傳真、打電話),人審核付款後供應商執行。
- 自動化食譜文整理 12 個真實 workflow:收據稽核、DM 篩選、每日 podcast、帳單議價、學校行程彙整等。原則是一個連接器、一個明確停止規則、定期任務用排程。

### 8. 寫程式與開發工具(Spark / Muse Code)

- 遊戲是 Spark 最常被要求做的事:Derya Unutmaz 的海盜平台遊戲一次成功;mihawkxxx 單一 HTML 檔的程序生成 Minecraft 世界,開發成本 10 美分;Moss AI Studio 重做 Spooky Clicker 總成本 $0.63;AI/ML API 測試 Glimmer 用 $0.02 產出五個可跑遊戲。
- Avi Flombaum 提到自己的停車 app,Muse 約 12 小時後主動回報已用紐約停車標誌規則壓力測試過。
- 有人讓 Spark 追一個吃 2GB RAM 的 kernel bug。
- BeefyDan 的 VR Forge:agent 能自己移動、抓取、搬運物件並改色,目標是 Minecraft 式 VR 建造。
- 生態工具:evangit2 的純 stdlib Python proxy,把 Meta API 包成 OpenAI 相容端點給 OpenCode/Hermes;LimpingNinja 的 Oh My Pi plugin 把 Muse Code 註冊成模型供應商;akshat12 的 Herdr 整合用 lifecycle hooks 顯示 muse pane 狀態;cellear 的唯讀視覺工具把 Muse Code session log 重建成即時樹狀圖;aniketmaurya 做開源版 Muse agent app,可接任何模型供應商、本地模型私下跑。
- RuntimeWire 逆向 Muse Code binary,找到休眠的 JavaScript workflow 引擎、多 agent 編排原語、環境門控的 plugin manager。

### 9. 本地開源模型 Muse Glimmer 30B

第二大類,幾乎全是「怎麼在自己硬體跑」。

- Ollama 上架當天支援 `ollama run muse-glimmer`,Apple Silicon 的 MLX 版快 1.5–1.8 倍;Simon Willison 分享 Hugging Face GGUF 版。
- atomic.chat:16GB VRAM 本地跑,自製 GGUF 量化在 RTX 4080 上 62 tok/s 含視覺;webml-community 用自製 WebGPU kernel 在瀏覽器跑 Glimmer 30B。
- Kyle Hessling 測到單張 RTX 5090 208 tok/s;Unsloth 的 2-bit 版在 14GB RAM 做 100+ 次 tool call;12GB 筆電 GPU 可跑 100K context、約 30 tok/s。
- kaitchup 用 Intel AutoRound 3.5-bit 量化在 vLLM 測試;EryriLabs 微調 Glimmer 寫/調/翻譯偵測規則(Sigma 轉 KQL/SPL、YARA、Wazuh),4-bit 跑單張 24GB 卡。
- NVIDIA build.nvidia.com 提供 Glimmer endpoint(~29.6B 多模態、131K context)。
- Reddit 使用者把 Glimmer 當本地主力模型之一:低記憶體佔用、128K context、指令遵循好;PandaBearFred 的案例是讓沒有視覺的 agent 呼叫本地 Glimmer 當「眼睛」描述畫面。

### 10. Benchmark、研究與安全

- pilvar 跑網路安全 benchmark:Muse Spark 1.3 pass@1 平均重現 19/32 個 CVE,Grok 4.6 是 23.3/32——站上照登負面結果。
- RuntimeWire 對決評測:Spark 1.1 總分贏 Claude Opus 4.8 十分(95% 信賴);另一篇說 Spark 1.1 在較難、易失敗任務領先 GLM 5.2。
- DataCamp 測試發現某情境成本淨增 12%,與 Meta 宣稱的節省相反。
- DeepLearning.AI《The Batch》談 Muse 安全設計:隔離 VM、Sentinel 憑證層、prompt injection 分類器、每週 100M tokens 免費額度。
- explainx.ai 拆解 Meta 9/19 開放 connector 平台:開發者帶 API,Muse 帶 agent、瀏覽器與使用者 context。

## 做不到/失敗的案例(站方有專門整理)

- **Captcha 與驗證碼**:Slate 評測員看訂機票卡在 captcha 30 分鐘;Xfinity 電話停在簡訊驗證碼。
- **零售商封鎖 agent**:Joel 買恆溫器,Walmart、Amazon、Best Buy 全封鎖,只有原廠網站(貴 20%)能買。
- **資訊過時**:Sheel Mohnot 的 Muse 花七分鐘試著訂一家已歇業的餐廳。
- **超大資料庫**:整理 18 個 Spotify 播放清單成功,同一人的 40,000 張照片任務失敗。
- 站方統計:描述出錯的 agent 案例 11 筆——網站/支付封鎖 3(其中 2 筆找到繞法)、agent 自信地答錯 3(含回報 Namecheap 轉址已設定但其實沒有)、人類檢查點或基礎設施過不去 5。

## 怎麼收錄

- 人工分類的目錄,每筆附原始貼文/repo/影片連結;可以投稿(submit)。
- 站方長文的統計是人工讀每筆摘要做的,不是關鍵字比對;數字是作者自述,站方明說未稽核。
- 有贊助廣告(BlogFast SEO 工具出現在卡片流中)。
- 對 LLM 友善:llms.txt 索引、llms-full.txt 全文、每筆 build 有 .md 版。

## 評價

**好用的地方**

- 每筆都有原始出處,可以自己點回去判斷,不像純行銷文。
- 站方長文有做跨案例統計(206 筆 errand 人工分類、失敗案例歸類),而且照登負面結果(安全 benchmark 不佳、成本增加的測試)。
- 分類貼近「想做什麼」而不是「產品功能」,找靈感快;自動化食譜文可以直接抄 workflow 形狀。
- 與 agentusecases.ai 互補:那邊跨 agent 比較,這邊只看 Muse 且深得多(1,249 vs 那邊 Muse 類 65 筆)。

**要注意的**

- 幾乎每筆都是單一貼文自述,金額與時間未獨立驗證;人傾向貼成功案例,數字會美化 agent。
- 類別混雜不同產品:個人 agent、Spark、Muse Code、Glimmer、connector 公告、廠商新聞稿都算「use case」,看總數要打折。
- 有贊助內容混在卡片流,和案例長得很像。
- 案例偏向「有人願意貼出來」的事,是樣本不是普查;站方自己也這樣提醒。

## 跟其他筆記的關係

- 跨 agent 的同類目錄:[Agent Use Cases](agentusecases.md)
- 其他資源清單:[Awesome OpenClaw Skills](awesome-openclaw-skills.md)
