---
date: "2026-12-09"
category: "學習資源"
card_icon: "material-language-python"
oneliner: "摩根大通給交易員和業務分析師的 Python 入門課，14.5K stars、Apache-2.0：10 本 notebook 從 Jupyter 基礎一路到用 Monte Carlo 算 straddle、拿 Alpha Vantage 財報算 Altman Z'' 信用評等。2026-08 剛翻新到 Python 3.11，但 lockfile 漏了 lxml、missingno，perspective 5.x 也拿掉了 psp，好幾本照著跑會壞"
tags:
  - learning
  - python
  - quant
  - jupyter
---

# J.P. Morgan Python Training

## 資料來源

| 項目 | 連結 |
|------|------|
| GitHub repo | <https://github.com/jpmorganchase/python-training> |
| 線上跑（Binder） | <http://mybinder.org/v2/gh/jpmorganchase/python-training/main?urlpath=lab> |
| 財務資料 | [Alpha Vantage](https://www.alphavantage.co)（原本用 IEX Cloud，2024-08-31 停服後換掉） |
| 航線資料 | [OpenFlights.org](https://openflights.org/data.html) |

2026-12-09 clone 下來讀過全部 notebook 原始碼和 lockfile，另外單獨裝 perspective-python 5.2.0 驗證 import。整套 notebook 沒有實際跑過。

## 這是什麼

JPMorgan 拿來教**業務分析師、交易員和部分客戶**的 Python 課。README 講得很清楚：這是「動機示範」，讓沒寫過程式的人看到複雜金融計算其實寫得出來，不是完整的程式設計課。原本是 JPM 工程師和交易員現場帶的，repo 只放教材。

| 項目 | 數字 |
|------|------|
| Stars / Forks | 14.5K / 2.3K |
| 授權 | Apache-2.0 |
| 建立 | 2019-07 |
| 最近大改 | 2026-08-24（PR #91~#94） |
| Open issue/PR | 7 個，全是 Dependabot 升版 |

## 課程內容

| Notebook | 主題 | 用到的東西 |
|----------|------|-----------|
| `0_best_practices` | 科學計算好習慣：可讀性、Zen of Python、git 概念、unit test、模組與 PyPI | numpy.testing、自寫 mandelbrot 模組 |
| `1_basic` | Jupyter 怎麼用 | 無 |
| `2_straddle` | **定價 ATM straddle**：公式近似 → 函式 → numpy → Monte Carlo → pandas 向量化 | numpy、pandas、perspective、matplotlib |
| `3_flights` | 讀 CSV、看缺值、groupby 找最繁忙航線 | pandas、missingno |
| `4_webapi` | 打 REST API 拿 JSON 轉 DataFrame | requests（CoinDesk 比特幣 API） |
| `5_website` | 爬 HTML 表格 | BeautifulSoup、`pd.read_html`（Wikipedia、Yahoo Finance、ESPN） |
| `6_financial_data` | **空的**，只有一個空 code cell | |
| `7_advanced_plotting` | matplotlib 以外的圖：seaborn、plotly | seaborn、plotly、scipy |
| `8_altman_z_double_prime` | **用財報算 Altman Z'' 分數再對應成信用評等** | Alpha Vantage API |
| `9_3d_plotting` | 殖利率曲線 3D 曲面 | plotly |

### 最值得看的兩本

**Straddle 定價**是整門課的主線，教法很聰明：先丟一個公式

$$STRADDLE_{ATMF} \approx \frac{2}{\sqrt{2\pi}} F\sigma\sqrt{T}$$

（也就是交易員常講的 0.8 × σ√T），然後一步步把它變成函式、加預設參數、換成 `np.pi`、再用 Monte Carlo 模擬價格路徑驗證，最後把 for loop 改成 pandas 一次產生 `(252 天, 10 萬條路徑)` 的矩陣。每一步都在教一個 Python 概念，而題目是交易員本來就懂的東西。

**Altman Z''** 拿 IBM 財報算四個比率（營運資金、保留盈餘、EBIT 各除以總資產，市值除以總負債），加權後加 3.25 再查表對應到 AAA~D 的隱含評等。Alpha Vantage 的 `demo` key 只給 IBM 的真資料，換別的 ticker 要自己申請免費 key，放環境變數 `ALPHA_VANTAGE_API_KEY`。

## 照著跑會碰到的問題

這些是讀 lockfile 和程式碼找到的，除了 perspective 那條實測過，其他沒實際跑 notebook。

| 問題 | 影響 | 依據 |
|------|------|------|
| `Pipfile.lock` 沒有 **lxml** | `5_website` 的 `BeautifulSoup(..., 'lxml')` 和 `pd.read_html` 會報缺套件 | lockfile 查無 lxml |
| `Pipfile.lock` 沒有 **missingno** | `3_flights` 的 `import missingno` 直接 ImportError | lockfile 查無 missingno |
| perspective-python 鎖 5.2.0，`from perspective import psp` **已不存在** | `2_straddle` 那格會 ImportError（其他格不受影響） | 實測：`ImportError: cannot import name 'psp'` |
| CoinDesk `v1/bpi` API | `4_webapi` 拿不到資料 | 本機 curl 連線失敗；這支 API 已停很久，但沒查到官方公告 |
| Yahoo Finance 歷史頁爬表 | `5_website` 大概率被擋或結構變了 | 推測，沒實測 |
| `pd.read_html(str(...))` | pandas 3.0 要求包成 `StringIO`，直接傳字串在 2.1 起已 deprecated | 推測，沒實測 |
| `6_financial_data` 是空的 | 編號跳過一本 | 讀檔 |

2026-08 那波 PR 把 IEX Cloud 換成 Alpha Vantage、升到 Python 3.11、拿掉壞掉的 `nbresuse` 和沒用到的 `spacy`，但上面幾個漏網之魚沒一起修。

## 適合誰

- **金融業想入門 Python 的人**：題材（straddle、信用評分、殖利率曲線）比一般 Python 入門貼近工作，教法是「從你懂的公式出發」。
- **教 Python 的人**：`2_straddle` 從一行算式演化到向量化 Monte Carlo 的節奏，值得參考。
- **不適合**：想學量化交易策略或系統的人。這裡只有入門 numpy/pandas，沒有回測、沒有風控。

要跑的話，自己補 `pip install lxml missingno`，把 `psp(...)` 那格換成 `simulatedAsset.plot()` 就好，不用為了它裝 perspective。

## 相關筆記

- [Awesome Quant Interview](awesome-quant-interview.md)
- [OpenAI Cookbook](openai-cookbook.md)
