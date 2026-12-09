---
date: "2026-12-09"
category: "量化交易"
card_icon: "material-chart-line"
oneliner: "新加坡 Retis AI 的本機投研終端（配對交易、回測、模擬交易、MCP 給 AI 操作）資安審查：原始碼沒找到惡意指令，會裝登入自動啟動項、Mac 關掉 library validation、元件從 PyPI 裝套件但有 hash 鎖"
tags:
  - quant
  - security-review
  - mcp
  - desktop-app
---

# Retis Terminal 公開測試版（資安審查）

## 資料來源

- Repo：<https://github.com/retis-ai-sg/retis-terminal-beta>（MIT，審查版本 0.1.13-beta，commit `1cca7e3`）
- 2026-12-09 clone 下來讀原始碼 + grep 掃描，沒有實際安裝或執行

## 這是什麼

Retis AI Pte Ltd（新加坡）做的投資研究桌面 App，Mac / Windows 都有。在自己電腦跑一個本機網頁伺服器，登入他們的 tw-001 服務拿資料和計算。主打「策略監看」做配對交易：即時價格、回測、模擬交易，**不會真的下單**。

架構大概是：

| 部分 | 做什麼 |
|------|--------|
| `desktop/` | Mac 選單列 App（Swift）、Windows 系統匣 App（C#），負責啟動/停止、把 vault 金鑰放 Keychain / DPAPI |
| `attas/`、`phemacast/`、`prompits/` | 本機 Terminal 本體（Python FastAPI + 前端 JS），約 40 萬行（含 vendored 的 pdf.js、three.js） |
| `manager/` | Retis MAS 管理員，管本機元件（Local yfinance、RSS、OpenStreetMap、LLM 等） |
| `components/` | 各本機元件的原始碼 |
| MCP | `http://127.0.0.1:<port>/mcp`，讓 Claude Code / Codex 操作 Terminal |

## 先講結論

**原始碼裡沒看到惡意指令。** 沒有混淆後執行（`exec` / `eval` / `marshal` / 長 base64 blob）、沒有讀 SSH 金鑰 / 瀏覽器 Cookie / 錢包、沒有寫死的可疑 IP、沒有 `curl | sh` 這類東西，git 歷史也沒掃到洩漏的金鑰。整體寫法很在意安全，註解把每個安全決策都寫清楚了。

但有幾件事裝之前要知道：

| 項目 | 風險 | 說明 |
|------|------|------|
| 登入自動啟動 | 低（知情即可） | 會裝 MAS 管理員的開機啟動項：Mac `~/Library/LaunchAgents/ai.retis.mas-manager.plist`（`KeepAlive`，非正常結束會被重啟），Windows `HKCU\...\CurrentVersion\Run\RetisMASManager`。不需要管理員權限，`manager-stop` 會移除 |
| Mac 關掉 library validation | 中 | `entitlements.plist` 開了 `disable-library-validation` 和 `allow-unsigned-executable-memory`。理由是元件從 PyPI 裝的 numpy/pandas 簽章不同。副作用是同使用者權限的惡意程式比較容易把 dylib 塞進這個簽過名的 App |
| 執行時從 PyPI 裝套件 | 低 | 只有你在管理員按「安裝」才會裝，而且用 `--require-hashes --no-deps --only-binary=:all:`，hash 對不上就擋，供應鏈風險壓得很低 |
| MCP 讓 AI 操作 | 低 | 只聽 127.0.0.1、檢查 loopback Host；AI 連線要在 Terminal 視窗按「允許」；有每日點數上限（預設 0）、可撤銷；工具不回傳金鑰 |
| 執行檔跟原始碼對不對得上 | 無法驗證 | Release 的 .dmg / .exe 是預建的二進位檔，沒有可重現建置，原始碼乾淨不代表安裝檔一定一樣 |
| 發行者很新 | 注意 | GitHub org 建於 2026-11-18、未驗證、只有 1 個公開 repo、3 顆星 |

## 細節

### 本機伺服器

- uvicorn 綁 `127.0.0.1`，連接埠由系統分配（`scripts/serve_data_terminal.py:35`），區網連不到
- 瀏覽器網址帶 `#local-access=` secret（放在 fragment，不會送到伺服器 log），SECURITY.md 提醒不要外流這個網址
- 另外有區網配對（`paired_computers.py`、`lan_endpoint.py`）只限私有子網，TLS 用固定憑證指紋比對

### 自動更新

只是「通知」：每 12 小時看一次 GitHub Releases 的 `latest.json`，有新版就在選單顯示「下載」，按了開瀏覽器。**不會自己下載或執行安裝檔**（`desktop/retis_desktop.py:589`）。這種設計比自動靜默更新安全。

### 金鑰與資料

- 你輸入的資料商 API 金鑰存在本機 vault，vault 金鑰放 macOS Keychain / Windows DPAPI
- 問題回報檔會用 regex 遮掉 token、password、JWT、長字串、UUID（`desktop/report_tools.py`）
- 隱私條款：帳號、點數、使用紀錄存在 AWS 台北區（ap-east-2）；AI 功能用 Anthropic，第一次送出前會先問

### 其他用到 subprocess 的地方

都是正常用途：`launchctl` / `reg` 裝啟動項、PowerShell 跳系統通知（參數走環境變數，沒有拼字串注入）、`ifconfig` 讀網卡、各元件用自己的 Python 起子程序。

## 該不該裝

想試配對交易又不介意多一個常駐背景程式，可以裝，但建議：

1. 只從官方 Releases 下載，核對 `.sha256`
2. 不用的時候從選單「結束」，或跑 `manager-stop` 拿掉啟動項
3. 不要把真正值錢的券商 / 交易所 API 金鑰丟進去，這是測試版而且只做模擬交易，用不到

## 驗證範圍

- 讀了：desktop 啟動器、登入項、更新檢查、元件安裝、本機綁定、MCP 授權、隱私條款
- 沒做：沒有下載或安裝 Release 安裝檔（.dmg / .exe 的 sha256、簽章、內容與原始碼是否一致都**未驗證**）、沒有抓封包、沒有逐行讀 40 萬行、沒有審 tw-001 伺服器端（不開源）
