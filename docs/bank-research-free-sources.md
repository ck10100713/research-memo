---
date: "2026-11-27"
category: "資源彙整 / Awesome List"
card_icon: "material-bank-outline"
oneliner: "16 家投行 / 研究機構的公開研究頁實測：免費的是展望、專題、podcast，個股與完整賣方報告全部要客戶登入；附每家值得追的系列與一家自薦的 Substack"
tags:
  - finance
  - research
  - directory
---

# 投行免費研究報告來源

## 資料來源

網路上流傳的一份「投行研究報告免費下載」清單，16 個連結，其中 BofA、UBS、HSBC 的網址被截斷。2026-11-27 逐一實測（curl + 網頁讀取），補上正確網址。

## 先講結論

**沒有一家把正式的賣方研究報告公開。** 個股評等、目標價、產業深度報告都在客戶入口後面（UBS Neo、Barclays Live、RBC Insight、HSBC research.hsbc.com、MS Research Portal 等）。公開能看的是：

- 年度 / 半年度市場展望（11~12 月是出刊季，現在剛好是 2027 Outlook）
- 主題專刊（AI、地緣政治、人口、能源轉型）
- 每週 podcast、短文、Chart of the Day

拿來掌握大行的總經觀點和敘事很好用；想找個股研究，這份清單幫不上忙。

## 各來源實測

| 來源 | 網址 | 免費看得到什麼 | 值得追的系列 |
|------|------|----------------|--------------|
| Goldman Sachs | <https://www.goldmansachs.com/insights> | 文章、影片、podcast、部分 Reports、2027 Outlooks | **Top of Mind**（單一主題深度訪談）、Exchanges（podcast）、The Markets、Talks at GS |
| J.P. Morgan | <https://www.jpmorgan.com/insights/research> | Global Research 文章、年度 Outlook | In Context（週報）、Outlooks |
| Morgan Stanley | <https://www.morganstanley.com/insights> | Ideas 文章、2027 Outlook | **Thoughts on the Market**（每日短 podcast） |
| BofA | <https://business.bofa.com/en-us/content/market-strategies-insights.html> | 2 分鐘短文、研討會影片 | Global Research Unlocked（週更 podcast）、Must Read Research（週回顧）；BofA Institute 的 Consumer Checkpoint |
| Citi | <https://www.citigroup.com/global/insights/citigps> | 文章、影片、podcast（列表靠 JS 載入） | Citi GPS（Global Perspectives & Solutions 主題報告） |
| UBS | <https://www.ubs.com/global/en/investment-bank/insights-and-data.html> | 深度文章、podcast | **Global Investment Returns Yearbook**、Global Research Pod Hub、各種「…in focus」 |
| Barclays | <https://www.ib.barclays/our-insights.html> | Insights（2008 起）、podcast | Barclays Brief（每週 10 分鐘）、The Flip Side、The Eagle Eye（週報，要訂閱） |
| Deutsche Bank | <https://www.dbresearch.com> | **最開放**：研究摘要、Chart of the Day、The Hausblick（PDF）；PDF 能否直接下載這次沒確認 | Featured Research、Chart of The Day、dbDecodes、Rate Check；有德文版 |
| HSBC | <https://www.business.hsbc.com/en-gb/insights> | 文章、影片 | The Macro Brief（週更 podcast）、Under the Banyan Tree；Open Pass、Talking Points 在 LinkedIn |
| Jefferies | <https://www.jefferies.com/insights/> | 完整文章（偏 M&A、政策、Prime Services） | 沒有明確系列 |
| Nomura | <https://www.nomuraholdings.com/en/services/global_research.html> | 只是部門介紹頁 | 內容在 <https://www.nomuraconnects.com/>（Nomura Connects） |
| Société Générale | <https://insight-public.sgmarkets.com> | JS 渲染，工具抓不到，要用瀏覽器看 | 未驗證 |
| BNP Paribas | <https://globalmarkets.cib.bnpparibas/markets-360/> | 兩次連線都逾時，未驗證 | Markets 360 |
| RBC Capital Markets | <https://www.rbccm.com/en/insights> | 文章、podcast、影片 | Real-Time Geopolitics（Helima Croft）、Macro Minutes、Markets in Motion |
| Wells Fargo | <https://www.wellsfargoadvisors.com/research-analysis.htm> | 每日市場評論、週 / 月報、Chart of the Week | 這是財管（Wells Fargo Investment Institute），寫給一般投資人，不是投行賣方研究 |
| Aurelion Research | <https://read.aurelionresearch.com> | 免費文章 + 付費報告預覽 | 見下方說明 |

### 關於 Aurelion Research

原清單作者寫「my investment research firm」，這是夾帶自家的推廣，跟其他 15 家不是同一類：

- Substack 電子報，「The Aurelion Team」署名，沒寫個人姓名；最早看得到的文章是 2026-09
- 免費 / 付費兩層，付費每週 1~2 篇、主打選股（long-only）和模型投組「Aurelion Index」
- 自己寫明**沒有向 SEC、AMF 或任何監理機關註冊**；績效是自報、未扣費用
- 跟可自動跟單模型投組的平台 Plutus 合作，連結帶追蹤參數

可以當一般 Substack 參考，不要跟投行研究放在同一個信任等級。

## 怎麼用比較有效率

1. **只挑 3~4 個固定追**：GS Top of Mind（一期一主題，正反方都訪）、MS Thoughts on the Market（每天幾分鐘）、DB Research（公開內容最多）、UBS Global Investment Returns Yearbook（長期資產報酬數據，一年一本）。
2. **年底集中看 Outlook**：11~12 月各家都出明年展望，並排比較共識和分歧，比平常零散看文章有用。
3. **Podcast 訂 RSS**：大多數系列在 Apple Podcasts / Spotify 都有，比逛官網方便。
4. **要正式報告**：要成為客戶才拿得到，或透過學校、公司的 Bloomberg / LSEG 終端機。

## 目前限制 / 注意事項

| 類型 | 說明 |
|------|------|
| 未驗證 | SG（JS 渲染）、BNP（連線逾時）沒實際讀到內容 |
| 動態列表 | Citi、Barclays、JPM 的文章列表靠 JS 載入，只確認到頁面架構 |
| 網址會變 | JPM 原本的 `/insights/global-research` 已轉到 `/insights/research`；RBC `.page` 也被轉址 |
| 合規 | 這些公開內容都附免責聲明，不構成投資建議；轉載前看各家條款 |

## 與其他筆記的關聯

- [GS Quant](gs-quant.md)：Goldman 的開源量化工具包，跟這裡的研究內容是不同產品線
- [AutoHedge](autohedge.md)：拿這類總經觀點餵給 agent 做交易決策的例子
