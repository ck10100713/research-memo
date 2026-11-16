---
date: "2026-11-16"
category: "Coding Agent 工具"
card_icon: "material-console-network"
oneliner: "給 coding agent 用的 tmux：Rust 單一執行檔的終端多工器，能判斷每個 pane 裡的 agent 是 working、blocked 還是 idle，並讓 agent 透過 CLI / socket API 互相派工，8 個月 51k stars"
tags:
  - terminal
  - multi-agent
  - claude-code
  - harness
---

# Herdr 研究筆記

## 資料來源

| 項目 | 連結 |
|------|------|
| GitHub repo | <https://github.com/herdrdev/herdr>（原 `ogulcancelik/herdr`，已轉移） |
| 官網 / 文件 | <https://herdr.dev/docs/> |
| Concepts | <https://herdr.dev/docs/concepts/> |
| Supported agents | <https://herdr.dev/docs/agents/> |
| Socket API | <https://herdr.dev/docs/socket-api/> |
| Agent skill | <https://herdr.dev/docs/agent-skill/>、[`skills/herdr/SKILL.md`](https://github.com/herdrdev/herdr/blob/main/skills/herdr/SKILL.md) |
| 遠端機器 | <https://herdr.dev/docs/connecting-machines/> |
| 比較文：Herdr vs tmux vs Zellij | <https://flaviocopes.com/herdr-vs-tmux-zellij/> |
| 評論：Herdr Adds the Agent State tmux Never Had | <https://falcao.org/posts/herdr-adds-agent-state-tmux-never-had/> |
| 社群外掛清單 | <https://github.com/yigitkonur/awesome-herdr> |

## 專案概述

Herdr 自稱「the runtime your coding agents live on」。本質上是一個**懂 agent 的終端多工器**：跟 tmux 一樣有背景 server、detach / reattach、分割 pane，但多了一層語意，它知道每個 pane 裡跑的是 Claude Code、Codex 還是其他 CLI agent，也知道它現在是在做事、卡在等你核准，還是做完了。

它不包裝也不取代 agent，只接管 agent 所在的終端。所以 Claude Code、Codex、Cursor、OpenCode 等照原本方式跑，Herdr 從畫面和 process 判斷狀態，再把狀態彙整到側欄、通知和 API。

| 項目 | 數值（2026-11-16） |
|------|------|
| Stars / Forks | 51,223 / 4,144 |
| 語言 | Rust（終端模擬用 vendored 的 `ghostty-vt`） |
| 授權 | Apache-2.0（2026-07-22 從原本的雙授權改成 Apache-2.0；第三方網站寫 AGPL 是舊資料） |
| 建立 | 2026-03-22 initial release |
| 最新穩定版 | v0.9.5（2026-10-14），另有 preview channel |
| 平台 | macOS / Linux / Windows（Windows 有 beta 注意事項） |

## 核心架構

```
              ┌──────── client (TUI) ×N ────────┐
              │ 側欄：workspace → agent 狀態彙整 │
              └───────────────┬─────────────────┘
                              │ attach / detach (ctrl+b q)
┌─────────────────────────────▼──────────────────────────────┐
│ herdr server（每個 session 一個，背景常駐）                  │
│  workspace ─┬─ tab ─┬─ pane (真終端) ── claude / codex / sh │
│             │       └─ pane ...                             │
│  agent 偵測：foreground process + 畫面底部 manifest 規則     │
│             + 選配 integration（hook 主動回報，優先採用）     │
│  Socket API：~/.config/herdr/herdr.sock（NDJSON）            │
└───────────────┬────────────────────────────┬───────────────┘
                │ herdr CLI（agent 自己也能呼叫）│ SSH
                ▼                            ▼
        pane 裡的 agent 派工給鄰居      遠端機器各自跑 herdr server
```

### 五種 agent 狀態

| 狀態 | 意義 |
|------|------|
| `working` | 正在跑 |
| `blocked` | 等你核准 / 回答問題（只有畫面符合已知的 approval UI 才算，判斷很保守） |
| `done` | 做完、你還沒看 |
| `idle` | 做完或等待中、已看過 |
| `unknown` | 有 agent 但無法判斷 |

`done` 徽章是**每個 client 各自計算**的，A 終端看過不會清掉 B 終端的徽章。CLI / API 則用 server 的 seen 狀態。

### 狀態偵測三種來源

| 來源 | 說明 | 例子 |
|------|------|------|
| 畫面 manifest | 找到 pane 的 agent process，讀畫面底部，用規則對應到 idle / working / blocked | Claude Code、Codex、Copilot、Droid… |
| Integration 回報 | `herdr integration install <name>` 裝 hook，由 agent 主動回報，蓋過畫面判斷；也是 session resume 的前提 | OpenCode、Pi、Kimi、Kilo；OMP、MastraCode 必裝 |
| Agent 自己支援 | agent 內建回報 Herdr，不用裝任何東西 | Crush、Kiro CLI、Command Code… |

支援清單 20 多個 agent；Gemini CLI、Cline 只有狀態偵測且標註「less tested」。

### 持久化的邊界

- **client 關掉 / SSH 斷線**：server 還在，process 繼續跑。
- **server 或機器重開**：只還原 layout；原 process 已經死了。有裝 integration 的 agent 可以用記下的 session ID resume 對話。
- **named session**（`herdr session attach <name>`）：完全隔離的 server、socket、狀態。

## Agent 互相派工

這是 Herdr 跟 tmux 最大的差別。agent 在 Herdr pane 裡會拿到 `HERDR_ENV=1` 和 `HERDR_WORKSPACE_ID / TAB_ID / PANE_ID`，可以直接用 `herdr` CLI 控制鄰居。官方附一個 `SKILL.md` 教 agent 怎麼用：

```bash
# 開一個不搶焦點的鄰居 pane
herdr pane split --current --direction right --cwd "$PWD" --no-focus
# 在裡面啟動一個叫 reviewer 的 codex（等它 ready 才回傳）
herdr agent start reviewer --kind codex --pane <pane_id>
# 派工並等它進入 settled 狀態（idle / done / blocked）
herdr agent prompt reviewer "Review the current diff and report only actionable findings." --wait --timeout 120000
# 讀結果
herdr agent read reviewer --source recent-unwrapped --lines 120
```

一般指令也行：`pane run` → `pane wait-output --match "test result"` → `pane read`。

Socket API 是 NDJSON over Unix socket（Windows 為 named pipe），可訂閱事件：

```json
{"id":"sub_1","method":"events.subscribe","params":{"subscriptions":[{"type":"pane.agent_status_changed","pane_id":"w1:p1","agent_status":"blocked"}]}}
```

事件只當「快取失效訊號」，落後太多會收到 `events_lost`，要用 `session.snapshot` 重新對齊，不要把事件 replay 到 snapshot 上。

### SKILL.md 裡值得學的防呆設計

- 沒有 `HERDR_ENV=1` 就停，避免 agent 從外面操控使用者的 session。
- 不要跑裸 `herdr` 來探索（會開 TUI），也不要省略參數去「試」會修改狀態的指令（`workspace create` 有預設值，會直接執行）。
- ID 一律從 JSON 回應讀，不要從側欄順序或範例猜。
- `--wait` 逾時或 stalled 不代表 prompt 沒送到，**不要盲目重送**，先 `agent get` / `agent read`。
- agent 卡在 `blocked` 時，先看畫面、問使用者再回答，不要自己按核准。
- 不准關掉不是自己建立的 workspace / pane，不准 `herdr server stop`。

## 快速開始

```bash
brew install herdr            # 或 curl -fsSL https://herdr.dev/install.sh | sh
herdr                         # 在專案目錄啟動 / 重新 attach
# 開 agent、分割 pane；ctrl+b q 離開但不停止
herdr integration install claude              # 選配：更準的狀態 + resume
npx skills add herdrdev/herdr --skill herdr -g  # 讓 agent 會用 herdr
herdr machine add user@host   # 加遠端機器，多台合併成一個 agent 清單
```

## 目前限制 / 注意事項

| 限制 | 說明 |
|------|------|
| 畫面偵測會漏 | `blocked` 只認得已知 UI，陌生的確認提示會先顯示成 `idle`；Antigravity、Grok 的背景子任務在 idle 時可能還在跑 |
| 不能套在 tmux / Zellij 裡 | 外層多工器會擋住 foreground process，Herdr 看不到 agent |
| 重開機不保 process | 只還原 layout 和支援的 agent 對話 |
| 遠端 | 一個 profile 只對一個遠端 session；背景重連不能安裝或升級 server；SSH 共用連線 10 分鐘 idle timeout；Windows 本機不支援 SSH 認證恢復 |
| 成熟度 | 8 個月的專案，外掛市集剛起步，API 還在演進；client / server 版本可能不一致，要先 `herdr status` |
| Telemetry | 有部落格說 release 版預設開 telemetry，我沒在官方文件查到，**未驗證**，用之前自己看設定 |

## 研究價值與啟示

### 關鍵洞察

1. **多 agent 的瓶頸是「人的注意力」。** 同時開 5 個 agent，真正浪費時間的是一個個切過去看誰卡住了。Herdr 把 `blocked` 做成一級狀態並彙整到側欄，解的是這件事。HN 上有人說 tmux 加 hook 也做得到，這沒錯，但 Herdr 把 20 多個 agent 的畫面規則都整理好了，這才是門檻。
2. **「接管終端、不包裝 agent」是很聰明的切入點。** 不用等 Claude Code 或 Codex 開 API，直接讀畫面就能用；廠商願意配合時再升級成 hook 回報。這讓它能跟著每個新 CLI agent 擴充，不被任何一家綁住。
3. **把多工器變成 agent 的工具。** `agent prompt --wait` 這種「送出 + 等語意狀態」的原語，讓 agent 能像呼叫函式一樣呼叫另一個 agent，而且每個子 agent 都是人看得到、隨時能接手的真終端。這比在程式裡開 subagent 透明很多。
4. **SKILL.md 是寫 agent 操作手冊的好範本。** 它花大量篇幅寫「不要做什麼」以及「失敗不代表沒發生」（逾時不代表沒送出、連線失敗不代表沒寫入），這正是 agent 最容易犯錯的地方。
5. **成長速度跟成熟度落差大。** 8 個月 51k stars、授權改過一次、repo 換過 owner，當成日常工具前要接受 API 還會變。

### 與其他專案的關聯

| 專案 | 關係 |
|------|------|
| [Better Agent Terminal](better-agent-terminal.md) | 同樣是「多 agent 終端」，但走 Electron App 內嵌 Claude Code SDK；Herdr 是 Rust TUI、不嵌 SDK，跑在你原本的終端裡 |
| [Agent Orchestrator](agent-orchestrator.md) | Composio 的方案是 issue → worktree → PR 的自動流水線；Herdr 層級更低，只提供終端和狀態原語，流程由人或 agent 自己決定 |
| [Claude HUD](claude-hud.md) | 都在補「看不到 agent 狀態」的缺口，HUD 看單一 session 細節，Herdr 看多個 agent 的總覽 |
| [OpenCode](opencode.md) | Herdr 支援的 agent 之一，而且有 integration 主動回報狀態 |
