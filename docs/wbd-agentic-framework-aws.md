---
date: "2026-12-30"
category: "AI Agent 框架"
card_icon: "material-layers-triple-outline"
oneliner: "華納兄弟探索（WBD）用 100 天在 AWS 上做出兩個修 SAP 財務錯誤的 agent，再把身分、記憶、稽核、guardrails 抽成共用 ADK，中間放一層唯讀的企業語意層。分層和「context 五層」很值得抄；但「之後只要幾天」沒有給任何實例或天數，語意層六個 namespace 只有採購做出來，發票 agent 四個半月只處理了 563 張"
tags:
  - agent-framework
  - multi-agent
  - mcp
  - context-engineering
  - finance
  - case-study
---

# WBD 企業 Agent 平台（AWS AgentCore + SAP 案例）

## 資料來源

| 項目 | 連結 |
|------|------|
| 上集：兩個 agent 怎麼做 | [100 Days to Value](https://aws.amazon.com/blogs/awsforsap/100-days-to-value-how-warner-bros-discovery-put-ai-agents-to-work-on-procurement-and-finance-errors-on-aws/)（2026-12-17） |
| 下集：怎麼變成平台 | [Agents in Days, Not Months](https://aws.amazon.com/blogs/awsforsap/agents-in-days-not-months-the-reusable-and-scalable-architecture-behind-warner-bros-discoverys-agentic-framework-on-aws/)（2026-12-17） |
| re:Invent 2026 場次 | [Transforming business and SAP with Amazon Innovations](https://www.youtube.com/watch?v=1fWv4zq6X6o)（沒看，只確認標題） |

兩篇都是 AWS 員工和 WBD 員工合寫的官方案例，數字全是當事人自己講的。沒有公開程式碼。WBD 現在併入 Skydance，文中稱 Legacy WBD。

本篇兩集的內文和架構圖都讀過。圖裡有幾處和內文對不上，整理在[圖文對不上的地方](#mismatch)。

## 上集：兩個 agent 解什麼問題

| | 發票錯誤處理（IEH） | AIF 過帳錯誤處理 |
|---|---|---|
| 部門 | 採購／應付帳款 | 財務月結 |
| 痛點 | 一年約 8.8 萬張發票，約 1.76 萬張（五分之一）失敗進人工佇列，其中約 4,400 張是供應商主檔問題 | 四套舊 ERP 的帳過到 S/4HANA Central Finance 會卡住，多半是主檔對應缺漏 |
| 跨的系統 | Relish → SAP Ariba → S/4HANA | SAP ECC ×2、Oracle、S/4HANA → Central Finance |
| 誰核准 | 一位 AP 分析師 | 依錯誤類型分給主檔、財務 IT、財務業務三個團隊 |
| 公布的成效 | 7/31 上線後處理 563 張，建議有 95% 被核准 | 沒有給數字 |

挑題目的三個條件很實用：量大、要在好幾個團隊之間傳來傳去、成效能用「付款天數」「結帳時數」衡量。

### 兩個 agent 共用一個迴圈

```mermaid
flowchart LR
    A[偵測] --> B[診斷<br/>跨系統查根因] --> C[計畫<br/>白話寫修法] --> D{人核准}
    D -->|核准| E[執行<br/>寫回 SAP] --> F[驗證並記錄]
    D -->|退回| G[人工處理]
    F -.->|案例寫回記憶| B
```

- **每次寫入都要人點頭**。AIF agent 不會自己決定主檔的值。
- **規則寫成白話 SOP**。流程改了就改文件，不用改程式。
- IEH 把迴圈拆成七個 sub-agent，AIF 拆成六步，形狀一樣。

作者自己的結論是，這個共用迴圈比任何一個 agent 都值錢。

## 下集：怎麼變成平台

### 建置分層

越底層越要寫程式、越少人碰；越上層越像在填設定。

| 層 | 做什麼 | 誰負責 |
|----|--------|--------|
| Layer 1 Frontend | Okta SSO、依角色分流、各領域入口、單一管理台和稽核日誌 | 平台 |
| Layer 2 AI Platform | 註冊、執行、監控 agent，工作流編排、自動測試、用量報表 | 平台 |
| Layer 3.3 Domain Agents | 業務邏輯：用哪些 SOP、哪些工具、哪些核准關卡 | **領域團隊只寫這層** |
| Layer 3.2 ADK Adapter | 薄轉接層，把公司標準接到 Strands / LangChain / LangGraph / CrewAI | 平台 |
| Layer 3.1 ESS ADK | 共用函式庫：身分、記憶、觀測、guardrails＋PII 遮罩、MCP、RAG、密鑰 | 平台 |
| 地基 | AgentCore、IAM、KMS、VPC 等，全用 Terraform 模組開環境 | 平台 |

ADK 用 CodeArtifact 發版，各領域釘住穩定版本，升版就拿到新的 guardrail 或稽核功能。

CI/CD 是 build → test → **evaluate** → deploy。evaluate 用一組預期案例檢查 agent 的推理和 SOP 遵循度，沒過不能上線。

### 記憶分三種

| 種類 | 存什麼 |
|------|--------|
| 短期 | 手上這個案子 |
| 情節（episodic） | 某個案子發生什麼、怎麼解的 |
| 長期 | 可重複用的規律，例如某類錯誤通常怎麼修 |

記憶只屬於自己的領域，不跨領域共享。

### Enterprise Context Layer（ECL）

採購 agent 認得 S/4 的 vendor ID，另一個 agent 認得 Ariba 的 supplier ID，兩邊都沒錯，但不知道是同一家公司。ECL 就是解這件事：放在中央 AWS 帳號，唯讀，所有 agent 都透過同一個 MCP server（走 PrivateLink）去問。

它把「context」拆成五層，這是整篇最值得帶走的部分：

| # | 層 | 例子 | 放在哪 |
|---|----|------|--------|
| 1 | 標準物件與定義 | S/4 vendor 10234 = Ariba supplier AN-778 | 資料目錄，每個物件有業務和技術 owner |
| 2 | 本體與關係 | Vendor → PR → PO → Invoice | Neptune 知識圖譜 |
| 3 | 對應與路由 | Ariba `PO.vendor_id` → Vendor；查發票狀態走 S/4 | 對照表＋Context Manager |
| 4 | 原地讀的資料 | 某供應商的未結 PO 和付款紀錄 | 原系統即時讀＋Snowflake |
| 5 | 彙總後的互動經驗 | 常見錯誤類型、人工推翻紀錄、慣犯供應商 | Neptune |

**刻意不放進來的**：對話細節、prompt、工具呼叫、完整案例留在各領域；付款放行這類業務規則留在原系統。

Context Manager 依問題分三條路：查治理過的指標、自然語言轉 SQL、完整 agent 推理。能用便宜又確定的路就不必動到 agent。

### 領域自治與治理

- **帳號隔離**：採購到付款、訂單到收款、總帳、財務規劃共用一個 AWS 帳號；分潤、人資、法務各一個。
- **Namespace**：每個領域一個、一個 owner，內容走 CI/CD 發版。查詢不能跨 namespace，要兩邊資料就各問一次自己合。
- **Backplane**：每個 agent 註冊一次，統一管認證（Entra ID / OAuth / RBAC / ABAC）、稽核、PII 遮罩和 A2A 路由。
- **回饋**：各領域把去識別化的彙總推回 ECL，下一個 agent 就能用。

## 圖文對不上的地方 {#mismatch}

| 內文這樣講 | 圖上這樣寫 |
|-----------|-----------|
| Backplane 像是自家架構的一部分，完全沒提供應商 | 圖 2 標明是 **AgentIQ，Vendor platform (SaaS)**，圖 4、5 也寫 via AgentIQ |
| Layer 2 已上線，可給所有領域共用 | 圖 1 標註 **currently domain**，看起來目前還是領域層級 |
| 共用物件（公司代碼、成本中心）由擁有領域定義一次 | 圖 5 寫 **proposed** common namespace，**AWS to confirm** |
| 每個 namespace 由一個 ESS 領域擁有 | 圖 5 副標寫 owned by EDAIS，格子裡又寫各 ESS 帳號 |

六個 namespace 裡只有採購標成第一個，其他全是 Planned，這點內文也有承認。

AgentIQ 是哪家的沒辦法確認。AWS Marketplace 上有 [LTM 賣的同名產品](https://aws.amazon.com/marketplace/pp/prodview-r3753s2qtxdvs)，但主打軟體開發自動化，沒有證據說是同一個。

## 存疑的地方

1. **「幾天」沒有證據**。全文沒有點名任何一個用幾天做出來的 agent，也沒有實際天數。上集結尾寫的還是「in weeks」，下集標題就變成 days。
2. **量還很小**。用年失敗量推算，7/31 到發文日 12/17 約有 6,700 張失敗發票，563 張約占 **8%**，一天約 4 張。這是我自己的估算，文中沒說統計截止日，也沒說是不是限縮範圍試行。
3. **95% 是核准率，不是正確率**。沒有修錯的比例、沒有處理時間前後對比，流程圖寫的「hours instead of days」也沒附數據。核准率高也可能是人點到麻木。
4. **改供應商銀行帳號很敏感**。圖中範例是 agent 建議補銀行資料、AP 核准、直接寫進 SAP。這正是付款詐騙最愛的入口，IEH 又是單一 AP 分析師核准。文中沒提銀行資料怎麼驗證，也沒提職責分離。
5. **經驗回寫的品質沒交代**。案例會自動寫回記憶影響之後的診斷，錯誤的修法怎麼被擋掉、怎麼撤回，沒有說明。
6. **去識別化和「慣犯供應商」有點打架**。要讓別的領域用得上，供應商就得認得出來。
7. **沒講成本**，模型、token 花費、團隊人數都沒有。

## 現在還要自己蓋嗎

WBD 自建的東西，AWS 已經有對應的託管服務。文中沒有解釋為什麼不用。

| WBD 的做法 | AWS 現成的 | 現況 |
|-----------|-----------|------|
| ECL（圖譜＋本體＋MCP） | [AWS Context](https://docs.aws.amazon.com/context/latest/userguide/how-it-works-architecture-flow.html) | re:Invent 2026 GA，但 [ontology、從回饋學習、Snowflake 連接仍是 preview](https://dev.classmethod.jp/en/articles/20261223-aws-reinvent-2026-ant351-aws-context/)，首發區域沒有東京 |
| Backplane 的 agent 註冊 | [AWS Agent Registry](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/registry.html) | 支援跨帳號分享和 PrivateLink |
| CI/CD 的 evaluate | [AgentCore Evaluations](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/evaluations.html) | 支援 Strands、LangGraph 的 trace |
| 工具呼叫限制 | [AgentCore Policy](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy.html) | 在 Gateway 攔每次呼叫，用確定性規則判斷 |

想動手的話，AWS 有一份 [AP／AR 例外處理範例](https://docs.aws.amazon.com/solutions/agentic-erp-accounts-payable-and-receivable-exception-handling-on-aws/)，附[原始碼](https://github.com/aws-solutions-library-samples/guidance-for-agentic-erp-account-payable-and-receivable-exception-handling-on-aws)，題目和 IEH 很接近（沒跑過）。

同一個 AWS 作者也寫過 [Rivian 的案例](https://aws.amazon.com/blogs/awsforsap/how-rivian-accelerated-finance-operations-with-ai-agents-on-amazon-bedrock)：PO 應計費用自動化，五週做完 PoC，自稱每次結帳省 15 天以上人工。做法同樣是 SOP 放知識庫、人工核准、MCP 接 SAP，可見這套模式不是 WBD 獨有。

## 可以帶走的東西

1. **先做兩個，再抽平台**。WBD 是兩個 agent 都上線、確認迴圈一樣之後才抽共用層。小團隊只有一個 agent 時，不需要這套架構。
2. **最先該共用的是身分、稽核、核准關卡**。這些每個 agent 都要，而且做錯會出事。
3. **context 先做第 1 層和第 3 層**。一張 ID 對照表加路由規則，就能解掉「兩個 agent 講的不是同一家公司」，不必一開始就上圖資料庫。
4. **先寫清楚共享層不放什麼**，不然很快會變成什麼都丟的資料沼澤。
5. **核准之外還要量事後正確率**。抽查已核准的案子，才知道 95% 是真的準還是沒人細看。

## 相關筆記

- [Orus：能在 production 活下來的 AI Agent](orus-agents-in-prod.md)（單一流程的細部做法，附對照表）
- [Ramp AI Agents](ramp-ai-agents.md)
- [LiteLLM](litellm.md)
- [GraphRAG](graphrag.md)
- [Context Hub](context-hub.md)
