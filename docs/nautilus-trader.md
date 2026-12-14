---
date: "2026-12-14"
category: "量化交易"
card_icon: "material-ferry"
oneliner: "32K stars 的事件驅動交易引擎，回測和實盤用同一份策略碼。2026-08 起整個搬到 v2：拿掉 Cython，核心全改 Rust、Python 改用 PyO3 綁定，v1 只剩約三個月的資安修補。v2 還在 RC（rc11），pip 不加 --pre 會裝到 API 不相容的 v1；開源範圍刻意只做單機，不做 UI、分散式回測和 AI/ML 工具"
tags:
  - quant
  - backtesting
  - live-trading
  - rust
  - python
---

# NautilusTrader

## 資料來源

| 項目 | 連結 |
|------|------|
| GitHub repo | <https://github.com/nautechsystems/nautilus_trader> |
| 文件 | <https://nautilustrader.io/docs/> |
| v1 → v2 遷移指南 | [MIGRATION_V2.md](https://github.com/nautechsystems/nautilus_trader/blob/develop/MIGRATION_V2.md) |
| Roadmap | [ROADMAP.md](https://github.com/nautechsystems/nautilus_trader/blob/develop/ROADMAP.md) |
| v2 剩餘工作 | [issue #4042](https://github.com/nautechsystems/nautilus_trader/issues/4042) |

2026-12-14 shallow clone `develop`（同日 commit `3e2eec8`）讀過 README、遷移指南、roadmap、RELEASES、`docs/concepts` 裡的架構、DST、fill model、live 差異幾篇。本機 venv（Python 3.13）用 uv 裝了 `nautilus_trader==2.0.0rc11` wheel，`import` 成功、套件 159 MB。**回測範例沒有跑**：執行 repo 內範例腳本被 Claude Code 的自動模式擋下，所以效能和回測結果都沒實測。

## 這是什麼

澳洲 Nautech Systems 做的開源交易引擎，2018 年開源，定位是「**研究和實盤用同一套事件驅動架構**」。一般量化流程是 Python 向量化回測、再用 C++/Java 重寫成實盤系統，兩邊行為對不上。Nautilus 的作法是核心引擎只寫一次，回測時餵歷史資料、推進模擬時鐘，實盤時接交易所 adapter，策略碼不用改。

| 項目 | 數字 |
|------|------|
| Stars / Forks | 32.3K / 4.5K |
| 授權 | LGPL-3.0（開源核心，open-core 模式） |
| 最新版 | v2.0.0rc11（2026-12-14，pre-release）；穩定版仍是 1.x |
| Python | 3.13~3.15（v2 wheel） |
| Rust | MSRV 1.100.1，基本上跟最新 stable |
| 發版節奏 | 約兩週一版 |
| 程式量 | Rust 約 246 萬行（排除 >500KB 的單檔），Python 約 3.6 萬行 |

Rust 行數很誇張，主要是測試和 adapter：最大的檔案是 Lighter 的 `execution.rs`（1.2 MB）、matching engine 整合測試（1 MB）。Python 那層已經很薄，只剩設定、組裝和策略介面。

## v2：拿掉 Cython，核心全 Rust

這是 2026 年最大的變化，也是現在看這個專案最需要先知道的事。

- **時間線**：1.231.0（2026-08-02）是最後一個 v1 正式版，附上 v2 轉換公告；2.0.0rc3 在 2026-08-20 發布，之後約兩週一個 RC，現在到 rc11。
- **架構**：v1 是 Cython + Rust 混合，v2 把 Cython 全部移除，Python 改成透過 [PyO3](https://pyo3.rs) 呼叫 Rust。rc3 的 release note 提到，Cython 時代的 C API 共用一個 enum 命名空間，像 `AggressorSide` 只能叫 `Buyer`/`Seller`，拿掉後才能改回 `Buy`/`Sell`。
- **v1 停止開發**：v1 移到 `develop_v1` 分支，只收重大資安修補，大約維持三個月。
- **API 大改**：import 路徑扁平化（`nautilus_trader.backtest.engine.BacktestEngine` → `nautilus_trader.backtest.BacktestEngine`）、`TradingNode` 改名 `LiveNode`、`on_quote_tick` 改 `on_quote`、config 從 msgspec `Struct` 改成 Rust/PyO3 型別，自訂欄位要改寫 `__init__`。遷移指南有 1,336 行。
- **兩版同名**：v1 和 v2 都 import 成 `nautilus_trader`，**不能裝在同一個環境**。

### 安裝陷阱

```bash
pip install -U nautilus_trader --pre   # v2 RC
pip install -U nautilus_trader         # 裝到 v1，跑不了現在的官方文件
```

GitHub 上的 README 和官網文件都已經是 v2，但 PyPI 的穩定版還是 1.x。**照文件寫 code 卻沒加 `--pre`，會裝到 API 不相容的舊版**。官方也明講 RC 不建議用在真錢實盤。

### v2 還缺什麼

遷移指南的 Known limitations 列了幾項，對要搬的人影響比較大的：

- `BacktestNode` 不支援 v1 的 data-client factory、即時下載、自訂資料和 DataFrame 輸入。
- 自訂 Python 資料 adapter 不支援資料庫 cache backing。
- PostgreSQL 存狀態只載入 position，不存 actor/strategy 狀態；要完整功能得用 Redis。
- message bus 只能用內建的 `RedisMessageBusConfig`，不能塞任意 Python factory。

rc11 一版就有 40 多條 breaking changes，v2 API 還在動。

## 核心設計

### 單執行緒核心

一個 node 裡，所有訊息的消費和派發都在**同一條執行緒**上：data engine、execution engine、risk engine、策略 callback 都是。網路 I/O 跑在 Tokio 多執行緒 runtime，透過 channel 把事件送回核心執行緒。這樣策略寫起來不用管鎖，順序也可預期。

### 回測和實盤哪裡不一樣

README 很老實地說「同一份策略碼」不等於「同樣的結果」，`docs/concepts/live.md` 列出差異：

| 面向 | 回測 | 實盤 |
|------|------|------|
| Callback | 時間推進前把所有 pending callback 送完 | 每輪 loop 最多送 1,024 個，積壓會延遲 |
| 網路 | 不會失敗 | 下單結果可能是「不知道」，要 reconciliation |
| 外部活動 | 沒有 | 交易所回報可能有 node 外建立的單 |
| 持久化 | 不影響 | cache 寫入和交易所傳輸獨立進行 |

### Fill model：成交假設要自己選

歷史資料看不到你的單會怎麼跟其他人互動，所以成交方式靠 fill model 假設。內建 11 種，從「最佳價無限量」（`BestPriceFillModel`）到依掛單量變形狀的 `SizeAwareFillModel`。

- 預設 `DefaultFillModel`：限價單被碰到就成交、不加滑價，**偏樂觀**。
- L2/L3 資料時由訂單簿決定價格衝擊，但歷史簿是唯讀的。**預設 `liquidity_consumption=False`，同一筆掛量可以被多張模擬單重複吃掉**，要打開才會扣量。
- 有隨機性的 model 要設 `random_seed` 才能重現。

跟 [hftbacktest](hftbacktest.md) 比：hftbacktest 專門模擬掛單在佇列裡的位置和兩種延遲，造市回測更細；Nautilus 範圍廣得多（多資產、多交易所、完整訂單類型和風控），但成交模擬比較粗。

### Deterministic Simulation Testing

`docs/concepts/dst.md` 是整個 repo 最有工程味的一篇。開 `simulation` feature 並設 `RUSTFLAGS="--cfg madsim"` 後，Tokio 的 time、task、runtime 換成 [madsim](https://crates.io/crates/madsim)，一個 seed 決定任務排程、timer 觸發和亂數。同一個 seed 重跑就是同一個交錯順序，抓得到 shutdown race、reconciliation 順序這類 CI 偶發 bug。概念來自 FoundationDB。文件把每個「這裡會退回真實時間」的地方都列出來，當作對下游的契約。

## 策略長什麼樣

v2 的 Python 策略（`docs/tutorials/ema_cross.py` 節錄）：

```python
class EMACross(Strategy):
    def on_start(self) -> None:
        self.register_indicator_for_bars(self.config.bar_type, self.fast_ema)
        self.register_indicator_for_bars(self.config.bar_type, self.slow_ema)
        self.subscribe_bars(self.config.bar_type)

    def on_bar(self, _bar: Bar) -> None:
        if not self.indicators_initialized():
            return
        if self.fast_ema.value >= self.slow_ema.value:
            if self.portfolio.is_net_flat(self.config.instrument_id):
                self.buy()
```

指標掛在 bar 上自動更新，下單走 `order_factory`，持倉從 `portfolio` 查。寫法跟 v1 差不多，主要差在 config 類別的寫法。

## 支援的交易所

22 個 adapter，全部是 Rust 實作，Python 端只拿到 config 和 factory。

| 類型 | 交易所 / 資料源 |
|------|----------------|
| 加密貨幣 CEX | Binance、Bybit、OKX、Coinbase、Kraken、Deribit |
| 加密貨幣 DEX | Hyperliquid、dYdX、Lighter（含 Robinhood 鏈）、Derive |
| 傳統市場 | Interactive Brokers（股票、期貨、選擇權、外匯）、AX Exchange |
| 預測市場 | Polymarket、Kalshi（beta） |
| 運動博彩 | Betfair |
| 資料源 | Databento、Tardis、CoinAPI、FinFeed、Aperiodic（beta）、鏈上 Blockchain |

**沒有台股券商**。要接台股得自己寫 adapter，而且官方不太收新 adapter，要先開 RFC 討論。

## 開源範圍

ROADMAP 寫得很直接，開源版只做**單機回測和單機實盤**，給個人和小團隊用。明確不做：

- UI dashboard
- 分散式或大規模平行回測
- 超參數最佳化、內建 AI/ML 工具
- 雲端服務、資料庫、監控工具整合（除非清單上有）

連在官方 Discord、GitHub 上**討論或展示**範圍外的東西都不行。README 寫「Engine fast enough to train AI trading agents (RL/ES)」，但 RL 環境、最佳化框架要自己接。

## 資安和供應鏈

這個專案在供應鏈上做得比大部分開源量化工具都重：

- Rust 依賴只從 crates.io 拉，用 `cargo-vet`、`cargo-deny`、`cargo-audit` 每日稽核；新版本有發布冷卻期才採用。
- Python 第三方套件只裝 wheel，不跑 sdist 的 build script。
- GitHub Actions 釘 commit SHA，CI runner 限制對外網路白名單。
- wheel 帶 SLSA provenance，Docker image 用 Sigstore 簽章加 SBOM，PyPI 和 crates.io 用 OIDC Trusted Publishing。

rc11 的 Security 段落修了幾個值得注意的：Redis ingress 會接受沒有權限的 writer 改帳戶狀態、Architect AX 在錯誤訊息和 log 印出 session token、Databento 會跟隨 redirect。用 Redis 做多 node 共享狀態的人要升級。

### 貢獻規則

`AI_POLICY.md` 允許用 AI 輔助，但要求人類選題、驗證、為每一次 GitHub 互動負責，**不接受全自動 agent 貢獻**。另外禁止在 commit 裡寫 `Co-authored-by:` AI 工具，也不准加 `Generated with ...` 這類品牌 footer。要用 Claude Code 之類的工具送 PR，得把預設的署名拿掉。

## 適合誰

- **做加密貨幣或預測市場的系統化交易者**：adapter 最完整的就是這一塊，Hyperliquid、Polymarket、Binance 都是 stable。
- **想讓回測盡量貼近實盤的人**：事件驅動、奈秒時間戳、完整訂單類型（OCO、iceberg、post-only…），比向量化回測可信。
- **團隊要從研究直接上線**：Python 寫策略、Rust 跑引擎，不用再請人重寫。
- **不適合**：
    - 只想快速試一個想法：學習曲線陡，向量化工具（例如 vectorbt）快很多。
    - 台股：沒有 adapter。
    - 現在要用真錢、又不想追 API 變動：v2 還在 RC，每版都有 breaking changes。新專案直接上 v2，舊的 v1 專案要排遷移時間。

## 相關筆記

- [hftbacktest](hftbacktest.md)
- [OpenBB（Open Data Platform）](openbb.md)
- [pmxt](pmxt.md)
- [Prediction Market Analysis](prediction-market-analysis.md)
