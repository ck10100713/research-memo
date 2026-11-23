---
date: "2026-11-23"
category: "學習資源"
card_icon: "material-notebook-outline"
oneliner: "OpenAI 官方 77K stars 的 API 食譜庫：325 篇條目有 204 篇已封存，真正值得看的是 2026 新增的 Agents API 應用與 11 家 sandbox 整合，加上一份 registry.yaml 驅動整個網站的出版流程"
tags:
  - learning
  - agent-framework
  - rag
  - prompt-engineering
---

# OpenAI Cookbook 研究筆記

## 資料來源

| 項目 | 連結 |
|------|------|
| GitHub repo | <https://github.com/openai/openai-cookbook> |
| 網站 | <https://cookbook.openai.com>（CONTRIBUTING 已改指向 <https://developers.openai.com/cookbook>） |
| 出版索引 | [`registry.yaml`](https://github.com/openai/openai-cookbook/blob/main/registry.yaml)、[`registry_schema.json`](https://github.com/openai/openai-cookbook/blob/main/.github/registry_schema.json) |
| Agent 指引 | [`AGENTS.md`](https://github.com/openai/openai-cookbook/blob/main/AGENTS.md) |
| 投稿規則 | [`CONTRIBUTING.md`](https://github.com/openai/openai-cookbook/blob/main/CONTRIBUTING.md) |
| 編輯 skill | [`.codex/skills/docs-editor/SKILL.md`](https://github.com/openai/openai-cookbook/blob/main/.codex/skills/docs-editor/SKILL.md) |
| Agents API 範例 | [`examples/agents_api/`](https://github.com/openai/openai-cookbook/tree/main/examples/agents_api) |
| 封存舊模型範例的 PR | [#3154 Archive examples that call retired legacy models](https://github.com/openai/openai-cookbook/pull/3154) |

## 專案概述

OpenAI 官方維護的 OpenAI API 範例合集，從 2022 年 3 月開始累積，以 Jupyter Notebook 為主，少數是 Markdown 長文。repo 本身 README 只有幾行，真正的目錄在 `registry.yaml`：網站 cookbook.openai.com 就是從這份 YAML 產生頁面、標籤和作者資訊。

這個 repo 的價值跟時間軸強綁。2022–2023 年的內容是 embeddings、Completions、向量資料庫整合；2026 年新增的則集中在 Agents API、Agents SDK、Codex、evals 和 ChatGPT 企業管理 API。中間 2024 年的內容幾乎全數被封存。

| 項目 | 數值（2026-11-23） |
|------|------|
| Stars / Forks | 77,402 / 13,074 |
| 語言 | Jupyter Notebook（Python 為主） |
| 授權 | MIT |
| 建立 | 2022-03-11 |
| 最近推送 | 2026-11-23（持續活躍） |
| repo 大小 | 約 1 GB（notebook 輸出與圖片多，clone 前要有心理準備） |
| registry 條目 | 325 篇（`examples/` 302、`articles/` 23） |
| 已封存 | **204 篇**（`archived: true`），未封存 121 篇 |

## 內容盤點

### 依年份：封存比例說明了什麼

從 `registry.yaml` 統計（本筆記自行解析）：

| 年份 | 條目數 | 未封存 | 主要內容 |
|------|------:|------:|------|
| 2022 | 27 | 24 | embeddings 基本功、分類/分群/搜尋、tiktoken |
| 2023 | 97 | 37 | 向量資料庫整合（Pinecone、Weaviate、Redis、Milvus…）、LangChain |
| 2024 | 63 | **0** | Assistants API、GPT-4o、早期 structured outputs |
| 2025 | 86 | 13 | gpt-oss、GPT-5 prompt 優化、Codex CLI、context engineering |
| 2026 | 52 | 47 | Agents API、sandbox、evals、ChatGPT Admin API、語音 agent |

2024 年全滅是因為那一代 API（Assistants API、舊模型 snapshot）已經退場；反而 2022 年的 embeddings 教學幾乎都還活著，因為向量運算的概念沒過期。PR #3154 就是一例：`gpt-3.5-turbo-instruct`、`babbage-002` 等在 2026-09-28 停用後，對應 notebook 只加 `archived: true`，不改內容、不遷移。

### 依標籤（未封存的 121 篇）

| 標籤 | 篇數 | 標籤 | 篇數 |
|------|----:|------|----:|
| `embeddings` | 51 | `security` | 10 |
| `agents` | 28 | `codex` | 9 |
| `completions` | 25 | `gpt-oss` / `open-models` | 8 |
| `evals` | 15 | `sandbox` | 7 |
| `agents-sdk` | 15 | `tracing` | 5 |

CONTRIBUTING 把標籤對到網站首頁的 18 個主題（Agents、Audio、Codex、Evals、Fine-tuning、Guardrails、Retrieval、Tool use…），新投稿至少要挑一個。

## 2026 重點：Agents API 範例

這是目前 repo 裡最新、最完整的一塊。用的是 `openai>=3.13.0` 的 `client.beta.agents` 與 `sessions.stream()`。

```python
from openai import OpenAI

client = OpenAI()
session = client.beta.agents.sessions.create(
    agent={"model": "gpt-5.6-sol"},
    environment={"type": "self_hosted", "workspace_directory": "/workspace"},
)
```

架構上 agent 在 OpenAI 雲端跑，工具執行在你自己的 sandbox，中間用 `codex exec-server` 連起來：

```
┌───────── OpenAI 雲端 ─────────┐        ┌──── 你的 sandbox ────┐
│ Agents API session            │ ◀────▶ │ codex exec-server    │
│ (model, turn, stream events)  │  WS    │ /workspace、shell、檔案│
└──────────────┬────────────────┘        └──────────▲───────────┘
               │ sessions.stream()                   │ 啟動 / 回收
        你的 application ──── application-managed ───┘
               或
        webhook handler ───── webhook-managed（OpenAI 發 webhook 才開機）
```

| 類別 | 內容 |
|------|------|
| 完整應用（5 個） | SRE bot（調查告警、需核准才執行恢復）、Slack bot、Data analyst（唯讀查倉儲）、GitHub issue investigator（重現 bug）、Document reviewer（發票合約審查 + policy skills） |
| Sandbox 供應商（11 家） | Blaxel、Cloudflare、Databricks、Daytona、DigitalOcean、Docker、E2B、Modal、AWS Lambda MicroVMs、OCI、Vercel |
| 兩種開機模式 | application-managed（你的程式直接開關機器）／webhook-managed（部署 handler，收到 webhook 再開或重連） |

幾個實作細節值得記：

- 應用範例要求 **Python 3.14**，每支 entry point 用 [uv](https://docs.astral.sh/uv/) inline 宣告相依套件，沒有共用 `requirements.txt`。
- sandbox 用另一把權限受限的 `OPENAI_EXECUTOR_API_KEY`，只需要 `api.agents.environments.connect` scope，還要設 IP 限制。
- **刪除 API session 不會關掉供應商那邊的機器**，每個範例都另外寫了清理步驟，忘了就是燒錢。

## 其他還值得看的條目

| 主題 | 條目 |
|------|------|
| 基本功（2022 至今仍有效） | How to count tokens with Tiktoken、Using embeddings、Semantic text search using embeddings、Embedding texts longer than max context |
| Agent 成本與品質 | Optimizing Customer Support Agents for Cost and Quality（2026-09）、Build a per-run spending controller with the Responses API（2026-08） |
| Evals | Harness-aware evaluation of plugins（MCP plugin 經 Codex harness 評估）、GPT-Live evaluation guide、Moving from OpenAI Evals to Promptfoo |
| 語音 | Build a voice agent that follows an SOP（2026-11）、Migrate from Whisper to GPT-Transcribe |
| 開源模型 | gpt-oss 系列：Ollama 本機跑、Transformers 微調、Harmony response format |
| 夥伴整合 | AWS Bedrock AgentCore 系列（AML 分析、事前授權審查、agentic commerce） |

## repo 的維運方式（比內容本身更有參考價值）

```
新內容 ─▶ examples/<topic>/*.ipynb 或 articles/*.md
       ─▶ registry.yaml 加條目（title/path/slug/tags/authors 必填，JSON Schema 驗證）
       ─▶ authors.yaml 加作者（name/website/avatar）
       ─▶ check_notebooks.py 驗 notebook 結構（CI: validate-notebooks.yaml）
       ─▶ docs-editor skill 跑過所有改動的 Markdown（P0/P1 要修或在 PR 說明）
       ─▶ Developer Experience 團隊核准才上線
```

- **`AGENTS.md` 有「Recent Learnings」段**：用「問題 → 做法 → 為什麼」三段式記下 agent 踩過的坑，例如 `uv run` 會繼承錯的 virtualenv、pytest 匯入到別的 `shared` 套件。這是把 agent 的經驗寫回 repo 的實例。
- **P0 定義很嚴**：命名不符規範、錯字、壞連結、placeholder 變數名、metadata 不同步，全部列為 P0。
- **`docs-editor` 是 Codex skill**：限定 editorial 修改只能動 notebook 的 Markdown cell，不准重新序列化整個 `.ipynb`、不准跑會打外部服務的 code。
- **投稿門檻提高**：新食譜要先在維護者的 Slack 頻道提案，官方明說 review 是 best-effort、不保證會合併。

## 目前限制 / 注意事項

- **過時內容比有效內容多**：GitHub 上直接逛 `examples/` 會撞到大量已封存的 notebook，資料夾本身不會標示封存。要用網站或先看 `registry.yaml` 的 `archived` 欄位。
- **封存 ≠ 已更新**：被封存的範例沒有遷移到新模型，只是保留當歷史參考。
- **README 幾乎沒資訊**：repo 首頁沒有目錄，找東西得靠網站搜尋或 grep registry。
- **Agents API 還是 beta**（`client.beta.agents`），介面可能再變；範例綁定 Python 3.14 與 uv。
- **2023 年的向量資料庫整合篇雖然沒封存，但寫法很舊**：多半是 Completions 時代的 RAG，沒用 Responses API 或內建 file search。
- 本筆記只讀原始碼與 metadata，沒有執行任何 notebook（需要 OpenAI API key 且會產生費用）。

## 研究價值與啟示

### 關鍵洞察

1. **用 `archived` 旗標處理內容腐爛**：OpenAI 沒有刪舊範例，也沒有花人力全部遷移，而是在 registry 加一個布林值，網站據此隱藏或標示。成本極低，連結也不會斷。這招可以直接搬到 research-memo，舊筆記標「已過時」比刪掉或重寫實際。
2. **一份 YAML 當唯一目錄**：內容檔案散在各處，`registry.yaml` 才是網站的 source of truth，再用 JSON Schema 擋格式錯誤。跟 research-memo 用 frontmatter + `sync.py` 產索引是同一種思路，只是 OpenAI 選擇集中式、我們選擇分散在各檔 frontmatter。
3. **封存率反映 API 的半衰期**：概念型內容（embeddings、token 計算）四年還活著，綁特定 API 形狀的內容（Assistants API）一年多就全數封存。學新平台時，優先投資概念、對 API 形狀保持輕量。
4. **官方範例的重心已經從「怎麼呼叫模型」轉到「怎麼讓 agent 在你的環境安全地跑」**：2026 年新增內容主要談 sandbox 隔離、受限 executor key、需核准的恢復動作、per-run 花費上限，這些都是 harness 層的問題。
5. **AGENTS.md 的 Recent Learnings 段落**是 agent 協作 repo 的好範本：每條都是可執行的教訓，格式固定，下一個 agent 讀了就能避坑。

### 與其他專案的關聯

| 筆記 | 關係 |
|------|------|
| [Claude Cookbooks](claude-cookbooks.md) | 對照組。兩邊結構幾乎一樣（Notebook + 主題資料夾），Anthropic 版沒有集中式 registry；都出現「README 落後實際內容、價值集中在最新資料夾」的現象 |
| [OpenAI Agents SDK](openai-agents-sdk.md) | cookbook 裡 `agents-sdk` 標籤 15 篇未封存範例是它的實戰補充 |
| [OpenAI Agent 建構指南](openai-practical-guide-building-agents.md) | 指南講設計原則，cookbook 的 Agents API apps 是落地範例 |
| [Herdr](herdr.md)、[modern-web-guidance](modern-web-guidance.md) | 同樣在 repo 內放 agent skill（`.codex/skills/`），把專案規範交給 agent 執行 |
