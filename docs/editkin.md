---
date: "2026-12-04"
category: "AI 創作資源"
card_icon: "material-filmstrip"
oneliner: "本機優先的 AI 影片剪輯器：EditGraph 單一真相 + 結構化指令，讓 Claude Code / Codex 透過 MCP 剪片；GPL 原始碼凍結在 0.15，0.16 起改免費閉源"
tags:
  - mcp
  - desktop-app
  - automation
  - taiwan
---

# Editkin 研究筆記

## 資料來源

| 項目 | 連結 |
|------|------|
| GitHub（社群原始碼版） | [Hao0321/Editkin](https://github.com/Hao0321/Editkin) |
| 最新 release（0.33.0，2026-12-02） | [Releases](https://github.com/Hao0321/Editkin/releases/latest) |
| 前身（已退休） | [Hao0321/video-autopilot-kit](https://github.com/Hao0321/video-autopilot-kit)，站內筆記 [video-autopilot-kit](video-autopilot-kit.md) |
| Agent 指引 | repo 內 `AGENTS.md`、`docs/SECURITY_MODEL.md` |

> 研究方式：clone 原始碼（commit `51b1e31`）讀 code 與文件，加上 GitHub API 抓 release / issues。**沒有跑測試、沒有裝 binary 實測**。網路上搜不到第三方評測，以下都是一手資料。

## 專案概述

Editkin 是台灣開發者 Hao0321 做的 **本機優先（local-first）影片剪輯器**，有一般剪輯軟體的時間軸 UI，同時開一個 MCP server，讓 Claude Code、Codex、Claude Desktop 這類 agent 直接「下指令剪片」。分工講得很清楚：**Editkin 是剪輯引擎，剪輯決策交給 agent**。

它是 [video-autopilot-kit](video-autopilot-kit.md) 的後繼。VA 早期是 Python + ffmpeg 直接輸出成片，v0.25 之後改成透過 Editkin 剪，2026-11-19 VA 正式退休，所有功能收進 Editkin。

數據（2026-12-04）：602 stars、71 forks、TypeScript 為主、GPL-3.0-or-later。repo 2026-09-23 建立，release 節奏很快，兩個月從 0.15 跑到 0.33。

### 授權轉向（重要）

| 版本 | 狀態 |
|------|------|
| ≤ 0.15.0-preview.20261029 | GPL 原始碼公開在這個 repo，**之後不再更新** |
| ≥ 0.16.0 | **免費閉源**，任何人可免費使用（含商用），只發 installer |

所以 repo 看到的程式碼跟你實際下載用的 0.33 已經差很多。研究架構看 repo 可以，要知道目前功能得看 release notes。

## 技術架構

```
           ┌──────────── Agent（Claude Code / Codex / Claude Desktop）
           │ MCP (stdio)
           ▼
   src/mcp/server.ts ── ~65 個 tool（prepare / audit / apply / render）
           │
           ▼
   src/application  ← 共用 use-case 層（UI、MCP、Electron 都走這裡）
           │
           ▼
   src/domain  EditorCommand → applyCommand（純函式）→ EditGraph（schemaVersion 8）
           │
           ▼
   src/render  render planner ─┬─ FFmpeg adapter
                              ├─ native hao-core（Rust，frame 對齊 / 排程）
                              └─ GPU compositor（Rust spike）
   殼層：Tauri 2（主力）/ Electron（Windows 更新流程）
```

| 層 | 技術 |
|----|------|
| UI | React 19 + Vite 6 + TypeScript 5.9（strict） |
| 驗證 | Zod 4，大量 `strictObject`，未知 key 直接拒絕 |
| Agent 介面 | `@modelcontextprotocol/server` 2.0.0 |
| 桌面殼 | Tauri 2（約 98 個 `#[tauri::command]`）＋ Electron |
| 原生 | Rust：`native/hao-core`、GPU compositor、effect plugin C ABI |
| 外部 runtime | FFmpeg、whisper.cpp、ONNX Runtime（不在 repo，要另外裝） |

規模：736 個 `.ts`、89 個 `.rs`、約 316 個測試檔、`scripts/` 底下約 370 支 build / gate 腳本。

### 核心設計：EditGraph + 結構化指令

- **EditGraph 是唯一真相**：整個專案是一份 JSON（`.editkin.json`），有版本號，舊版靠 `migrateProject` 一路升上來。
- **所有修改都是 `EditorCommand`**：UI 拖時間軸、agent 下指令、plugin 套效果，走的都是同一條 `applyCommand`。這個函式是純的：clone → 套用 → normalize → validate，不會原地改 state。
- **撤銷 / 重做**保留最近 100 個 snapshot；存檔走 lock file + `.previous` 備份 + atomic rename，並用 `revision` 做樂觀鎖，人跟 agent 同時改會丟 `ProjectRevisionConflictError`（訊息是「專案已被其他視窗或 Agent 更新」）。
- **時間一律對齊 frame**：`alignTime(value, fps)`，Rust 跟 TS 兩套 planner 要在凍結的測試集上產出一樣的切點。

### MCP 工具：prepare → audit → apply → render

agent 剪片的流程是一份「v4 plan」：

| 階段 | 代表 tool |
|------|-----------|
| 了解素材 | `get_material_context`、`prepare_ai_material`、`view_material_keyframes`、`auto_transcribe_captions` |
| 規劃 | `get_autopilot_contract`、`get_autopilot_design_brief`、`resolve_cinematic_recipe`、`prepare_floating_frame_scene` |
| 審核 | `audit_autopilot_plan`、`validate_project` |
| 套用 | `apply_autopilot_plan`、`apply_edit_commands` |
| 輸出 | `render_project`、`render_editorial_batch` |
| 一鍵 | `auto_cut_silence`、`auto_edit_highlights`、`compile_beat_montage`、`auto_add_music` |

計畫在套用前會綁定所用 Skill 的版本與 workflow contract，套用時再檢查一次有沒有被改過。

### 安全邊界

- **MCP workspace 邊界**：所有路徑限制在 `EDITKIN_WORKSPACE` 內，先做字面檢查、再用 `realpath` 擋 symlink / junction 逃逸。
- **Plugin fail closed**：版本不對、權限缺、路徑跳出 plugin 根目錄、native library SHA-256 不符都直接拒絕。GPU 效果是受限的 data-only bytecode，不是任意 shader。
- **手機遙控**：區網 HTTP 配對，128-bit token 10 分鐘一次性、裝置憑證只存 SHA-256、30 天沒用自動失效。文件自己寫明區網是明文，要在信任的網路上配對。
- **原始碼邊界**：CI 有 `source:scan` 掃私有路徑、binary、金鑰；fork PR 唯讀、Actions 釘 SHA。

## 快速開始

**一般使用者**：到 [Releases](https://github.com/Hao0321/Editkin/releases/latest) 下載 Windows `.exe` 或 macOS `.dmg`。打開後按「讓 AI 幫我剪片」，選 Claude Code 或 Codex，照畫面完成連線，重開 AI 後直接說要剪什麼。

**從原始碼（0.15 社群版）**：

```sh
npm ci          # Node >= 22.13（要有 node:sqlite）
npm test        # 只跑不需要外部 runtime 的測試
npm run dev     # http://127.0.0.1:5173，瀏覽器版
npm run mcp     # stdio MCP server
```

瀏覽器版可以匯入、預覽、編時間軸，但**不能輸出影片**（只能下載 EditGraph JSON），也不會自動存檔。語音轉字幕、媒體分析、輸出都要桌面版。

## 目前限制 / 注意事項

| 項目 | 說明 |
|------|------|
| 原始碼已凍結 | 想跟著新功能走只能用閉源 binary；GPL 版要自己 fork 維護 |
| 沒簽章 | Windows 沒 Authenticode、macOS 沒公證，要手動繞 SmartScreen / Gatekeeper |
| 測試覆蓋有落差 | `npm test` 預設跳過 39 個要 FFmpeg / native runtime 的整合測試；typecheck 不檢查測試檔 |
| CI 不編 Rust 三平台 | 只有 Linux GTK job 做 community desktop build |
| 開放 issue 不少 | Rust/TS render plan 不一致、Windows MCP render 失敗、macOS 閃退、M5 晶片 whisper Metal 崩潰等 |
| 社群版缺素材 | 作者的私人素材包、音樂、模型權重、個人 Skills 都不在 repo |
| 單人維護 | 所有 security path 都是作者一個人 CODEOWNERS |

## 研究價值與啟示

### 關鍵洞察

1. **「人和 agent 共用同一條指令管線」是 AI 原生應用的好範本。** UI 跟 MCP 都只能發 `EditorCommand`，所以 agent 剪完的東西人可以直接在時間軸上改、可以 undo。比起讓 agent 直接呼叫 ffmpeg 吐成片（VA 早期做法），可編輯性差很多。這也是 VA 退休的主因：成片沒有專案檔就沒辦法微調。
2. **prepare → audit → apply 是給 agent 的交易模式。** 先產計畫、先驗證、再一次性套用，配合 revision 樂觀鎖，agent 出錯不會把專案改到一半。這跟 DB transaction、Terraform plan/apply 是同一個想法，做 agent 工具時值得照抄。
3. **AGENTS.md 寫得很扎實。** 架構規則有 `architecture-check.ts` 用 AST 強制執行，文件還主動列出「會讓人踩雷的地方」（測試被跳過、typecheck 不含測試）。開頭還寫「文件跟 code 衝突時以 code 為準，然後修文件」。想寫好 agent 指引可以參考它。
4. **「誠實的限制說明」是一致的風格。** README 和 release notes 一直寫「2.5D 不是 3D」、「這只測過 RTX 2060，Intel/AMD 待測」、「web build 不代表 render 路徑可用」。可信度比行銷式 README 高很多。
5. **GPL → 閉源的轉向值得留意。** 兩個月內開源又凍結，71 個 fork 拿到的是 0.15 快照。對使用者來說免費閉源 binary 能用就好；想當 GPL 剪輯器底座的開發者就要評估自己維護的成本。

### 與其他專案的關聯

- [video-autopilot-kit](video-autopilot-kit.md)：直接前身，從「Skill + Python pipeline」演化到「Skill 退場、引擎內建」。兩篇一起看就是完整的演化過程。
- [Wan2GP](wan2gp.md)：AI **生成**影片；Editkin 是 AI **剪輯**現有素材，兩者可以接起來。
- [Koharu](koharu.md)：同樣是「本機桌面 App + Codex/Claude agent 驅動」的架構，Koharu 做漫畫翻譯，Editkin 做影片，可以對照它們怎麼把 agent 接進桌面 App。
