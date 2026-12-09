---
date: "2026-12-09"
category: "量化交易"
card_icon: "material-finance"
oneliner: "76K stars 的開源金融資料平台，2026-09 的 V5 把授權從 AGPL 改成 Apache-2.0、改名 Open Data Platform，但同時把 yfinance、FMP 等 16 個 provider 移出 repo。實測 pip install openbb 後 README 第一個範例就 AttributeError；補上 routers 後預設的 Cboe 回 403，TMX 的 AAPL 是加幣 CDR。要拿美股價格得另裝 AGPL 的 openbb-yfinance"
tags:
  - quant
  - finance-data
  - mcp
  - python
---

# OpenBB（Open Data Platform）

## 資料來源

| 項目 | 連結 |
|------|------|
| GitHub repo | <https://github.com/OpenBB-finance/OpenBB> |
| 文件 | <https://docs.openbb.co> |
| V5 changelog | [openbb-v5.0.0 release](https://github.com/OpenBB-finance/OpenBB/releases/tag/openbb-v5.0.0) |
| 商業產品 | [OpenBB Workspace](https://pro.openbb.co) |
| Workspace 範例 | [backends-for-openbb](https://github.com/OpenBB-finance/backends-for-openbb)、[agents-for-openbb](https://github.com/OpenBB-finance/agents-for-openbb) |

2026-12-09 clone 最新 develop（2026-11-29 commit）讀過結構、V5 changelog、MCP server README，並在本機 venv 實測 `pip install openbb` 5.0.0。Desktop app 沒有下載或安裝。

## 這是什麼

前身是 2020 年爆紅的 Gamestonk Terminal，後來改名 OpenBB Terminal，現在叫 **Open Data Platform（ODP）**。定位已經從「開源版 Bloomberg 終端機」轉成**資料整合層**：把各家公開、授權、私有的金融資料接一次，同時吐給四種出口。

| 出口 | 怎麼用 |
|------|--------|
| Python | `from openbb import obb` |
| REST API | `openbb-api`，FastAPI 跑在 `127.0.0.1:6900` |
| MCP server | `openbb-mcp`，給 AI agent 用 |
| OpenBB Workspace / Excel | 商業 UI，把本機 API 接進去當 backend |

| 項目 | 數字 |
|------|------|
| Stars / Forks | 76.2K / 8K |
| 授權 | **Apache-2.0**（V5 起；之前是 AGPL-3.0） |
| Python | 3.10~3.14 |
| 最新版 | `openbb` 5.0.0（2026-09-30） |
| Open issues | 123 |

## V5 改了什麼

2026-09-30 發布，幾乎是重寫。主要作者是 Danglewood（deeleeramone），changelog 裡大部分 PR 都是他。

- **授權從 AGPL-3.0 改成 Apache-2.0**（[#7677](https://github.com/OpenBB-finance/OpenBB/pull/7677)），商業整合不再有 copyleft 疑慮。這是 V5 最重要的變化。
- **移掉 16 個 provider**：yfinance、FMP、Intrinio、Tiingo、Tradier、Seeking Alpha、Benzinga、Alpha Vantage、Finviz、Trading Economics、WSJ、Biztoc、Stockgrid、Multpl、EconDB 等。留下的幾乎全是**免費官方資料源**：SEC、FRED、Fed、BLS、ECB、IMF、OECD、EIA、CFTC、FINRA、Cboe、Nasdaq、TMX、Deribit，再加新的 JODI（全球油氣資料庫）。
- **provider 自帶路由**：每個 provider 現在直接掛在 `obb` 底下（`obb.sec`、`obb.fred`、`obb.cboe`…）。舊的 `obb.equity`、`obb.economy` 這類跨 provider 標準路由變成 `routers` extra。
- 打包從 Poetry 換成 hatchling + uv，lint 換 ruff + ty，設定改成分層 `openbb.toml`。
- 新增串流 `OBBStream`、CLI 2.0（可吃 OpenAPI 生成 `.spec` 檔，任何 REST API 都能包成 CLI）、charting 4.0 拆成獨立套件。

被移掉的 provider 沒有消失：`openbb-yfinance` 2.1.0 還在 PyPI 上（2026-11 更新），但改從作者個人 repo [openbb-danglewood](https://github.com/deeleeramone/openbb-danglewood) 發布，**授權仍是 AGPL-3.0**。

## 實測：照 README 跑會怎樣

| 步驟 | 結果 |
|------|------|
| `pip install openbb` 後跑 README 的 `obb.equity.price.historical("AAPL")` | **`AttributeError: 'App' object has no attribute 'equity'`**。metapackage 預設不裝 `openbb-equity` |
| `pip install "openbb[routers]"` 再跑 | 預設 provider 是 Cboe，回 **403**。我直接 curl Cboe 的 API 也是 403，可能是擋了我這邊的網路，沒辦法確定是全球都壞 |
| `provider="tmx"` | 成功，但收盤價 **49.59**，這是多倫多掛牌的 Apple CDR（加幣計價），不是美股 AAPL |
| 另裝 `openbb-yfinance`，`provider="yfinance"` | 成功，收盤 354.05，251 筆 |

結論：**V5 拿美股日線最省事的路還是 yfinance**，但這樣又把 AGPL 套件裝回來了。要純 Apache-2.0，美股價格得自己接付費資料源，或寫自己的 provider extension。

## MCP server

`openbb-mcp-server` 是 V5 很值得看的一塊，設計跟 [Uber 那篇 skills 文章](uber-agent-skills-evals.md) 提的「工具定義膨脹」問題直接對應：

- **Tool discovery 模式**（`--tool-discovery`）：不把幾百個 endpoint 全部列成工具，只暴露 `available_categories`、`available_tools`、`search_tools`、`call_tool` 四個入口，agent 需要什麼再搜。discovery 是無狀態的，多個 agent 可以共用一個 server。
- `--default-categories equity,news` 可以只開部分類別。
- **內建 5 個 Agent Skills**（`skill://` resource）：`use-openbb-cli`、`work-with-server`、`develop-extension`、`build-workspace-app`、`configure-mcp-server`。
- `--spec` 可以吃 CLI 生成的 `.spec` 檔，把任何 REST API 代理成 MCP 工具。

**資安注意**：MCP server 有一個 `install_skill` 工具，**任何連上的 client 都能呼叫，而且會寫到 server 的硬碟**。README 自己有警告：client 不可信時，skills 目錄要設成唯讀，或開 `server_auth`。

```bash
uvx --from openbb-mcp-server --with openbb openbb-mcp --tool-discovery
```

## ODP Desktop

Tauri + React 寫的系統匣 app（約 35 MB），第一次執行會**自動裝 Miniforge**，再建好 REST API、MCP server、NodeJS、Jupyter Lab 的環境。目標使用者是沒有 admin 權限、沒裝開發工具的分析師。官方只出 macOS 和 Windows 安裝檔，Linux 要自己 build。這次沒下載測試。

## 適合誰

- **要接美國總經和監管資料的人**：SEC、FRED、Fed、BLS、CFTC、EIA 這些官方源整理得很完整，這是 V5 最強的地方。
- **想讓 AI agent 查金融資料的人**：MCP server 的 tool discovery 設計成熟，可以直接拿來用。
- **要在商業產品裡嵌金融資料層的團隊**：Apache-2.0 之後可以放心改。
- **不適合**：只想快速抓美股價格做回測的人。V5 之後反而比以前麻煩，直接用 yfinance 更快。

## 相關筆記

- [Uber Agent Skills 評測](uber-agent-skills-evals.md)
- [J.P. Morgan Python Training](jpmorgan-python-training.md)
