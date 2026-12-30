---
date: "2026-12-30"
category: "開發工具"
card_icon: "material-view-dashboard-outline"
oneliner: "GitHub 內建的專案管理：把多個 repo 的 issue 和 PR 拉進同一張表，可切成表格、看板、時程圖，免費版就能用。2026 年底 GitHub 又推出 issue status 和 repo 看板（預覽中），所以只有一個 repo 時多半不用開 Project，跨 repo、要排時程或看圖表才需要"
tags:
  - github
  - project-management
  - taskboard
  - automation
  - mcp
---

# GitHub Projects

## 資料來源

- [About Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects) 和同系列官方文件
- [GitHub Changelog](https://github.blog/changelog/) 2026 年的相關更新
- 本機 `gh project --help`、[github-mcp-server](https://github.com/github/github-mcp-server) README

2026-12-30 查的。只讀了文件，沒有實際開一個 Project 來測。

## 一句話

**Issue 是一張工單，Project 是把很多工單排在一起看的那張表。**

Project 掛在個人或組織底下，不屬於某個 repo，所以可以把好幾個 repo 的 issue 和 PR 放在一起。資料雙向同步：在 Project 裡改負責人，issue 那邊也會跟著變。

```mermaid
flowchart LR
    A[repo A 的 issue / PR] --> P[(Project)]
    B[repo B 的 issue / PR] --> P
    D[草稿項目] --> P
    P --> T[表格]
    P --> K[看板]
    P --> R[時程圖]
    P --> C[圖表]
```

## 有哪些東西

| 功能 | 說明 |
|------|------|
| 三種版面 | 表格、看板、時程圖（roadmap）。同一份資料可以存很多個 view |
| 自訂欄位 | 文字、數字、日期、單選、迭代（sprint）等，連內建欄位最多 50 個 |
| 階層 | 直接展開 sub-issue，[2026-03 正式推出](https://github.blog/changelog/2026-03-19-hierarchy-view-in-github-projects-is-now-generally-available/) |
| 篩選 | 可以用 AND / OR 組合，[2026-07 正式推出](https://github.blog/changelog/2026-07-16-advanced-search-for-projects-is-generally-available/) |
| 圖表 | 目前分布、燃起圖（burn-up） |
| 進度更新 | 標「On track」「At risk」並寫一段說明 |
| 範本 | 組織可以把設定好的 Project 當範本 |

## 自動化

**內建，不用寫程式：**

- 項目關閉或 PR 合併，狀態自動變 Done（預設開啟）
- 符合條件的 issue 自動加入。**只抓之後新增或更新的**，舊的要手動批次加
- 太久沒動的自動封存

自動加入的規則數有方案限制，而且每條規則只能對一個 repo：

| Free | Pro / Team | Enterprise Cloud |
|------|-----------|------------------|
| 1 條 | 5 條 | 20 條 |

**要寫程式：** GitHub Actions、GraphQL API、REST API、`gh` CLI。

```bash
gh auth refresh -s project                 # token 要有 project 權限
gh project create --owner "@me" --title "我的計畫"
gh project item-add 1 --owner "@me" --url <issue 網址>
gh project item-list 1 --owner "@me"
```

## 2026 年底的變化：很多事不用開 Project 了

以前 issue 只有開和關，想要「進行中」就得開 Project。[2026-11-23 起](https://github.blog/changelog/2026-11-23-issue-statuses-and-repository-boards-are-in-public-preview/) issue 本身就有狀態，repo 裡也能直接切看板。兩個都還在 **public preview**。

狀態有 Backlog、Todo、In progress、In review、Done、Not planned、Duplicate，而且會自己動：

| 你做的事 | 狀態變成 |
|---------|---------|
| 指派給人 | Todo |
| 指派給 agent | In progress |
| 連上草稿 PR | In progress |
| PR 可以 review 了 | In review |

[2026-11-11](https://github.blog/changelog/2026-11-11-issue-types-and-fields-are-available-for-personal-accounts/) 起，個人帳號也有 issue 類型和欄位（預設有優先度、工作量、開始日、目標日）。

!!! warning "狀態不會自動同步"
    issue 狀態和 Project 的 Status 欄位是兩個東西，[預設不同步](https://github.blog/changelog/2026-12-10-issue-statuses-and-repository-boards-public-preview-improvements-public-preview/)，要到 Project 的 Workflows 打開「Sync with issue status」。打開後，在 Project 拖卡片可能會直接關掉或重開 issue。

### 該用哪一個

| 情況 | 用什麼 |
|------|--------|
| 一個 repo，只想看進度 | repo 看板 |
| 好幾個 repo 要一起看 | **Project** |
| 要時程圖、sprint、燃起圖 | **Project** |
| 要放還沒變成 issue 的想法 | **Project**（草稿項目） |

## 和 AI agent 搭配

- **看得到 agent 在幹嘛**：Project 裡[預設顯示 agent session](https://github.blog/changelog/2026-04-23-view-and-manage-agent-sessions-from-issues-and-projects/)，點開能看進度、下指示。這是給 Copilot cloud agent 用的
- **其他 agent 走 MCP**：官方 GitHub MCP server 的 `projects` 工具組有 `projects_get`、`projects_list`、`projects_write`，可以讀欄位、加項目、改狀態，一次最多更新 50 筆
- **讓 agent 先提議**：[agent 改 issue 時可以附理由和信心](https://github.blog/changelog/2026-07-23-agent-automation-controls-in-github-issues-in-public-preview/)，信心不夠的留給人審（preview）。官方明講這**只是方便，不是安全機制**，有權限的 agent 還是能直接改
- **附上產出**：[issue artifacts](https://github.blog/changelog/2026-12-10-issue-artifacts-ga/) 可以把計畫、研究掛在 issue 上，用 `gh issue artifact` 操作

最簡單的用法是把 Project 當成人和 agent 共用的待辦清單：人排優先度，agent 挑 Todo 來做，PR 一開狀態就往前走。

## 要注意的

1. **公開 Project 不會洩漏私有 repo 的項目內容**，沒權限的人只看到上鎖的列。但草稿項目和 Project 的 README 不屬於任何 repo，放機密前先確認可見度
2. **上限 50,000 個項目，封存的也算**，滿了只能刪
3. **圖表不算封存和刪除的項目**，開了自動封存，歷史數字會受影響
4. **不懂 GitHub 的人用起來有門檻**，要先搞懂 repo 和 issue。需要跟業務、行銷一起用的話，Notion 或 Asana 會比較順
5. **網路上的舊資料很多過時**：項目上限早就不是 1,200，歷史圖表也[在 2025-02 開放給所有方案](https://github.blog/changelog/2025-02-26-increased-items-in-github-projects-now-in-public-preview)

## 建議怎麼開始

1. 只有一個 repo，先用 repo 看板，不夠再開 Project
2. 開 Project 時欄位先留 Status 和 Priority 就好，欄位越多越沒人填
3. 開自動加入，不然很快就會漏
4. 開三個 view：看板看現況、表格排優先度、時程圖對外說明

## 相關筆記

- [dashi-taskboard](dashi-taskboard.md)：本機版、給 coding agent 用的看板
- [GitHub Copilot SDK](github-copilot-sdk.md)
