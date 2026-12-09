---
date: "2026-12-09"
category: "Coding Agent 工具"
card_icon: "material-car-outline"
oneliner: "Uber 工程部落格：一年內從 1 個 skill 長到 5,300+、單月 100 萬次呼叫，他們怎麼管、怎麼評、怎麼省錢。重點是三層 marketplace、spec 先行、5/80/15 的 eval 組成、70~90% 通過率才健康、ablation 對照、讓 agent 自己回報 papercut，還有一堆真實的省錢數字（Code Mode、便宜模型 subagent、把 polling 移出主 session）"
tags:
  - skills
  - evals
  - claude-code
  - context-engineering
  - enterprise
---

# Uber：每月評測 100 萬次 Agent Skill 呼叫

## 資料來源

| 項目 | 連結 |
|------|------|
| 原文 | [How Uber Evals 1 Million Agent Skill Invocations a Month](https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/)（2026-11-23） |
| 作者 | Andrew Mager（Frontier Tech Labs）、Jason Varbedian（Mobility Applied AI）、Uday Kiran Medisetty（VP，工程效率） |
| 引用的規格 | [Agent Skills spec](https://agentskills.io) |
| 引用的靈感 | [Cloudflare Code Mode](https://blog.cloudflare.com/code-mode/) |

2026-12-09 全文讀完。文章裡的數字都是 Uber 自己報的，外部沒辦法驗證；有些圖註自己寫了「Token counts are our estimates」。

## 先講結論

- 這裡的 skill 就是標準 **Agent Skills（SKILL.md）**，同一份給 Claude Code、Codex、OpenCode 和 Uber 內部 agent 共用。
- 規模：2025-10 只有 1 個 skill，2026-11 超過 **5,300 個**；單月呼叫 **超過 100 萬次**；寫過 skill 的人以千計，而且很多不是工程師。
- 最值得抄的四件事：**spec 先寫**、**eval 混真實 prompt 評軌跡**、**用 ablation 證明 skill 真的有用**、**讓 agent 自己回報踩到的坑**。
- 文章**沒有**做 description 觸發率調校、沒有 A/B 結果、沒有自動搜尋最佳 skill 寫法。A/B 和依模型分別編譯 skill 都還在「下一步」。

## 他們碰到的問題

| 問題 | 描述 |
|------|------|
| 品質難判斷 | skill 要在各種情境下都能用，有些領域要人判斷，光靠使用者回饋不夠 |
| 成本 | skill 指令和工具結果會留在 context，之後每一輪都重付一次 |
| 工具定義膨脹 | 預設 MCP 安裝會把所有工具描述塞進每次呼叫，100 多個工具時「使用者還沒打字就先吃掉 5~7 萬 token」 |
| 多 agent 分裂 | 每家 agent 定義、安裝 skill 的方式不同 |

## 架構

### 三層 marketplace，一個 Git repo

| 層級 | 誰能放 | 審查 |
|------|--------|------|
| Domain | 任何團隊 | 一個同事 approve + CI |
| Core | 廣泛使用、有團隊維護 | 平台團隊審每一次改動 |
| Always-on | 約 100 個大家都會用到的 | 預設對所有人開啟 |

升級要先跑過 eval 和品質檢查。全部放一個 Git repo，理由很簡單：版本控制天生就有 owner、review、歷史。

### aifx CLI

`aifx plugin add data-analyst` 這種指令幫每種 agent 裝 plugin 和 skill。設定分六層疊加：公司預設 → 團隊 → repo → 工作目錄 → 使用者 → 本機覆寫。**後面的層只能加、不能刪**，所以公司預設的東西不會被誰偷偷拿掉。最後輸出成 Claude Code、Codex、OpenCode 各自的設定檔。

### 遙測

用 agent hook 送 OpenTelemetry 事件（session 開始、工具呼叫）。skill 事件記錄是哪個 skill、哪個版本、是 agent 自己選的還是使用者打指令叫的。**不記 prompt 內容和檔案內容。**

Skill Workshop 介面每個 skill 看 12 個指標：使用量、留存、觸及、共用、成本、context、延遲、錯誤、工具、版本、agent、安裝數。

### 找 skill

有個 `find-skills` skill 負責搜尋、下載、跑品質檢查。排序依 eval、執行次數和品質分數。內部 context graph 還能查「同事在用、我還沒用的 skill」。

## 品質怎麼管

### Spec 先行

每個 skill 先寫 `spec.md`：目標、輸出、必須或禁止的工具動作、目標 agent 和模型。Skill Workshop 從 spec **編譯**出 SKILL.md 和測試 prompt，模型或 agent 換了就重新編譯。

### Linter

從好 skill 的寫法、論文和 prompting guide 歸納出 pass/fail 檢查，例如：

- 步驟要編號，每步一個目標，附軟性驗證
- 每步給具體指令，而且要檢查結果
- 要有錯誤處理對照表，「Try again」不算數

### Eval 組成

| 比例 | 類型 | 怎麼評 |
|------|------|--------|
| ~5% | Golden case | 固定輸入、預期輸出、工具 mock |
| ~80% | 真實 prompt | 評**軌跡**：有沒有用對 skill 和工具、順序對不對 |
| ~15% | 作者自己判 | 人工評分 |

跑在三種環境：clean room（抓出依賴作者筆電的地方）、本機、unit test。遠端跑真的抓到缺檔案路徑、快取文件、OS 工具假設這類問題。

兩個反直覺但很實用的觀點：

- **通過率 70~90% 的 eval 比 100% 的有用**。100% 可能代表 eval 根本沒抓到答案裡有意義的變化。
- **LLM-as-judge 一定要配人工標註集**，而且要反覆校準；golden、真實 prompt、作者自建三種 case 分開放。

### Ablation：skill 到底有沒有用

拿真實 prompt 重播，有 skill / 沒 skill / 拿掉一部分，讓盲評 judge 選哪個好。結論是**多數情況 skill 讓 session 更成功也更便宜**。幫最多的是讓 agent 拿到它自己找不到的東西（內部文件、資料倉儲查詢），幫最少的是工具探索。他們也測「刪字」，因為更強的模型遇到多餘文字有時反而變差。

## 真實數字

| 數字 | 量的是什麼 |
|------|-----------|
| 1 → 5,300+ | 一年內 skill 數量（從 Git 歷史算） |
| 100 萬+ / 月 | skill 呼叫次數 |
| 5~7 萬 token | 100+ 工具的 MCP 安裝，開場就吃掉的工具定義 |
| 140 萬 vs 900 token | 撈 50 列資料：裝 tool server vs Code Mode（Uber 估算值） |
| 沒 skill 時工具呼叫 +13%、錯誤 6 倍、時間 +31%；有 skill 的答案 87% 勝出 | 資料倉儲查詢 skill 的 ablation |
| 每次呼叫成本 -46% | tracing skill 把工作丟給便宜模型的 subagent |
| 4 輪 → 3 輪、平均成本 -32% | search skill 改成載入時就跑 script |
| 約 1/3 花費 | 前 20 大花費 session 裡，通知 / polling 的回合占比 |
| 3 個月數千個 papercut，修了數百個 | agent 自己回報的問題 |

成本的算法：skill 呼叫前最後一個 session 累計成本快照，和呼叫後第一個快照的差，按天平均。

## 省錢手段

1. **Code Mode**：確定性的步驟寫成 script，經 gateway 呼叫工具，結果寫檔，agent 只讀需要的部分。skill 和 plugin 裡**禁止放 `.mcp.json`**。
2. **便宜模型 subagent**：大的工具結果留在 worker，只回傳有限長度摘要。
3. **載入時跑 script**：小而必要的輸出直接進 prompt，省一輪。
4. **polling 移出主 session**：PR 監控改由便宜的背景 agent 做（2026-09 起）。
5. **每次改完都量**。

## Papercut：讓 agent 自己報 bug

always-on skill `log-papercut`：agent 踩到坑（旗標錯、靜默錯誤、文件錯）就自己填一張單，寫清楚試了什麼、預期什麼、實際發生什麼、建議怎麼修。全部進同一個 dashboard、按 skill 分組，再經分類 → 找根因 → 修 → eval → 核准 → 量回歸，其中兩步要人。

抓到的真實 bug 很有代表性：

- PR skill 把 commit message 寫到共用暫存檔，同時開兩個 session 就互相覆蓋
- deploy skill 傳秒數，但 API 要毫秒
- config 查詢遇到不存在的 key 不報錯，回傳別的屬性
- PR skill 在沒有 CI 的 repo 上一直 poll，404 到 timeout

另外 Fawkes（Uber 的自動維護工廠）開的 PR 被留言、來回修、被拒，這些訊號也回灌到 skill，被擋的 PR 直接加進 eval 集。

## 對我們有什麼用

跟 [SkillOpt](skillopt.md) 那種「自動搜尋最佳 skill 文字」的路線比，Uber 走的是**營運**路線：靠遙測、ablation、papercut 持續修。小團隊可以直接抄的：

- skill 裡每一步都要能驗證，錯誤處理寫成對照表
- 拿幾個真實 prompt 跑「有 skill / 沒 skill」對照，證明它值得佔 context
- 確定性步驟寫成 script，不要讓 LLM 每次重新想
- 輪詢類工作丟背景，不要在主 session 燒 token
- 加一個「回報 papercut」的 skill，問題自己會浮上來

## 要注意的地方

- TL;DR 裡列了「SpaceXSI Cursor®」這個看起來打錯或被置換過的名字，其他地方都沒出現，不要引用。
- 140 萬 vs 900 token 是估算值，不是量測值。
- 文章引用 Shyam Sankar 在 Stratechery 的訪談（「企業的原子單位是 workflow」），沒去讀原訪談。

## 相關筆記

- [microsoft/skills](microsoft-skills.md)
- [SkillOpt](skillopt.md)
- [Tech Leads Club Agent Skills](tlc-agent-skills.md)
