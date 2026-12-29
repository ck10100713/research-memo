---
date: "2026-12-29"
category: "AI 創作資源"
card_icon: "material-sword-cross"
oneliner: "11K stars 的 2D 遊戲素材 skill 組：一句話做出角色、動作、地圖，甚至瀏覽器能玩的小遊戲。圖交給 Codex／Grok／Antigravity 或 API 畫，去背、對齊像素格、鎖色盤、抓滑步這些用確定性的 Python 處理。Claude Code 只能當導演，要另外配一個會畫圖的；環境裡有 API key 就會直接花錢不再問，預設也沒有上限"
tags:
  - skills
  - image-generation
  - claude-code
---

# Agent Sprite Forge 研究筆記

## 資料來源

| 項目 | 連結 |
|------|------|
| GitHub Repo | [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)（有[繁中 README](https://github.com/0x0funky/agent-sprite-forge/blob/main/README.zh-TW.md)） |
| 各家 AI 比較 | [docs/which-ai.md](https://github.com/0x0funky/agent-sprite-forge/blob/main/docs/which-ai.md) |
| 已知限制 | [docs/known-limitations.md](https://github.com/0x0funky/agent-sprite-forge/blob/main/docs/known-limitations.md) |
| 第三方試用文 | [HackMD：borisHackMD](https://hackmd.io/@borisHackMD/BkEP-Hx0be)（看內容是只支援 Codex 的早期版本） |

| 指標 | 數值 |
|------|------|
| Stars / Forks | 11.5K / 959（2026-12-29） |
| 版本 | v1.1.3（2026-12-28） |
| 第一個 commit | 2026-04-24，共 317 個，其中 204 個集中在 10 月 |
| 維護者 | 幾乎是 0x0funky 一個人，外部貢獻者 4 位 |
| License | 程式和文件 MIT；生成的圖依各模型供應商條款 |
| 程式量 | `skills/` 下 Python 約 12 萬行（含重複的共用模組），測試約 5.8 萬行 |

2026-12-29 clone v1.1.3，讀了 README、主要 skill、部分核心模組的說明、CLI 呼叫層、已知限制和 issue。**沒有安裝，也沒有生成圖或跑測試**，下面的時間和張數都是作者自己報的。

## 這是什麼

一組裝在 coding agent 上的 skill，把「我要一個拿斧頭的水獺，會呼吸、會劈一下」變成遊戲引擎能用的檔案。

| Skill | 負責 |
|-------|------|
| `generate2dsprite` | 角色母圖、道具、icon、特效、關鍵畫格、八方向小人、可旋轉可打碎的物件 |
| `video2dsprite` | 一張母圖加上每個動作一段 image-to-video，轉成整套動畫 |
| `generate2dmap` | 有碰撞的地圖、HD-2D 戰鬥、橫向卷軸、可走動的俯視地圖 |
| `generate2dmedia` | 統一的生圖／生影片入口，管路由、API key、花費帳本 |
| `codeart2d` | 用程式碼畫圖，沒有模型可用或使用者指定時才上場 |

輸出有 PNG 畫格和 sprite sheet、Aseprite JSON、Godot 4、透明 WebM、Tiled、LDtk，可玩的頁面則是單一 HTML 檔。Unity 目前只給 pivot 和 PPU 對照值要自己填，sprite sheet metadata 還在 [PR #39](https://github.com/0x0funky/agent-sprite-forge/pull/39)。

## 要配哪個 AI

**Claude Code 不能畫圖**，得在同一台電腦登入 Codex、Grok 或 Antigravity 的 CLI，或設 API key。

作者拿同一個角色、同一個需求（飛踢加跑步）比較：

| 組合 | 用量 | 時間 |
|------|------|------|
| Codex 單獨 | 6 張圖 | 13 分鐘 |
| Grok 單獨 | 3 段影片 | 22 分鐘 |
| Claude Code + Codex | 12 張圖 | 101 分鐘 |
| Claude Code + Codex + Grok（作者推薦） | 13 張圖 + 2 段影片 | 65 分鐘 |

每組只跑一次，作者也說這不是排名。推薦組合的分工是 Grok 影片提供動態、Codex 逐張重畫、Claude 挑格和檢查。Claude 花的時間最長，修的也最多。

## 運作方式

```
一句需求
   ▼
母圖（預設出 3 張，人挑一張核准）
   ├─► 每個動作一段影片 ──► 去背 → 檢查 → 對位 → 找循環
   └─► 6 張關鍵畫格 ──► 補中間格 → 讀回像素格
                    ▼
        統一尺寸／色盤／時間 → 人看過 → 匯出引擎
```

### 把「假像素」變成真像素

圖像模型畫的像素風，方格大小不一，也不在整數格線上。`forge_pixelgrid.py` 的做法：

1. 從邊緣分布用 FFT 找出格子大小，不清楚時退回自相關。
2. 每格取內側的中位數顏色，變成真正的一格一像素。
3. 在 OKLab 色彩空間合併相近色，讓眼睛這種稀有色留得住。

作者有量過模型聽不聽話：要求每格 4 點，110 張裡有 81 張照做；要求 5 點，24 張只有 6 張。所以工具會**先量實際格線再讀**，不相信 prompt 裡的要求。

### 不靠影片的動作（v1.1）

`painted_motion.py` 請圖像模型先畫六個關鍵姿勢，再補中間格。有兩招很實用：

- **染色標記**：把左右手、前後腳染成不同的強烈顏色再請模型畫，畫完由工具換回原色，避免左右腳搞混。
- **先自由畫，再描一次**：第一輪不管尺寸，工具縮放到正確大小後當草稿，第二輪請模型照著畫乾淨。

### 影片動作的關卡

`sprite_set.py` 會檢查面積、腳的位置、鏡頭縮放、是否轉身、背景等。沒過就重拍，最多三次，每次把對應的修正語句加進 prompt。攻擊、跳躍再依動作能量壓到遊戲長度，例如攻擊 0.7 秒、命中點在 40%。

## 安裝

Claude Code：

```bash
claude plugin marketplace add 0x0funky/agent-sprite-forge --sparse .claude-plugin skills
claude plugin install agent-sprite-forge@agent-sprite-forge
python -m pip install "numpy>=1.26" "Pillow>=10.1" "scipy>=1.11"
```

`--sparse` 別省，展示圖資料夾 `src/` 就有 144 MB。做影片動作要 ffmpeg 5.1+，HD-2D 和橫向卷軸要 Blender 4.2+。

## 注意事項

### 1. 有 API key 就會直接花錢

路由順序是 **API 優先，本機 CLI 其次**。文件寫明「設定了 key 就等於同意」，不會逐次詢問，而且**預設沒有花費上限**。

如果你的 shell 本來就為了別的專案設了 `OPENAI_API_KEY` 或 `GEMINI_API_KEY`，它會先用那把 key，不會先用訂閱額度。避免的方法：

- 先跑 `route_media.py resolve --kind image` 看會走哪條路
- 指定 `--route local`
- 或用 `--budget-usd`、`FORGE_MAX_PAID_REQUESTS` 設上限

每次呼叫都會記在專案的 `.forge/ledger.jsonl`，事後查得到。

### 2. macOS 沒測過

作者的開發和量測都在 Windows 11，已知限制直接寫明 Linux 和 macOS 沒跑過測試，repo 也沒有 GitHub Actions。Mac 使用者要有自己踩雷的準備。

### 3. 子 CLI 的隔離程度不同

Codex 和 Grok 這兩條圖片路由防護很完整：Codex 用唯讀 sandbox，關掉 shell、plugin、網路搜尋；Grok 只開放一個圖片工具，還給它空的 HOME，讀不到你的 Claude Code 設定。啟動子程序時也會拿掉 API key。

Antigravity 沒有這種開關，是用 `accept-edits` 模式啟動，靠 prompt 要求它只畫圖，再監看事件，發現用了別的工具就中止。這屬於事後攔截，防護比較弱。

掃過 `skills/` 和 `tools/` 裡寫死的網址和 telemetry 關鍵字，沒看到回傳使用資料的跡象。後來做的資安審查結果是 🟡，細節見[收錄頁](skill-agent-sprite-forge.md)。

### 4. 工具看不出畫得對不對

數值檢查抓得到滑步、尺寸漂移、顏色溢出，抓不到手有沒有握住武器。作者自己的測試就出現過三隻手、手放開握把的畫格。手、臉、武器長度都要人放大逐格看。

### 5. 「能玩的遊戲」是網頁

HD-2D 戰鬥、橫向卷軸都是單一 HTML，不是 Godot 或 Unity 專案，光影、風、水沒有匯出。Godot 匯出只用無視窗模式載入過 5 組，確認數量、時間、循環正確，沒有人在場景裡看過；其他引擎格式大多只驗證到能解析。

### 6. Star 數的雜訊

有第三方機器人開 [issue #41](https://github.com/0x0funky/agent-sprite-forge/issues/41) 說一天內互動的 285 個帳號裡有 11 個疑似假帳號，但同一份報告把 repo 判為 `clean`。上 GitHub Trending 的專案本來就會引來這類帳號，這不能當成刷星證據。

## 研究價值與啟示

### 關鍵洞察

1. **模型負責畫，程式負責量。** 模型的輸出一律當成不準的原料，格線、尺寸、色盤都重新量過。其他生成式流程也能照搬。
2. **壞哪張修哪張。** 核准母圖後，修正都用「編輯並只講一個改動」，不整組重抽，成本和一致性都比較好控制。
3. **把容易混淆的東西變成看得見的差異。** 與其在 prompt 裡反覆強調「左腳在前」，不如直接把左腳染成紫色。
4. **限制寫得很老實。** 失敗次數、只跑一次、沒測過的平台都有寫，比多數同類專案可信。
5. **代價是龐大。** 光 references 就約 12 萬個英文字，共用模組還在各 skill 之間逐位元組複製。這讓每個 skill 能獨立安裝，但一個人維護這個量，長期風險不小。

### 適合誰

- **適合**：獨立開發者、game jam、做原型，而且已經有 Codex 或 Grok 訂閱。
- **先觀望**：需要大量角色維持同一畫風的正式專案，或主力是 macOS、Unity 的人。
- **建議試法**：先用 Codex 單獨做一個小角色的待機加一個攻擊，看過品質再決定要不要上三家組合。

### 與其他筆記的關聯

- [Agent Sprite Forge skill 收錄頁](skill-agent-sprite-forge.md)：五份 SKILL.md 的全文翻譯、原文和資安審查結果。
- [Claude Code Game Studios](claude-code-game-studios.md)：管遊戲開發的流程和分工，這個補的是美術素材，兩者可以搭配。
- [napali](napali.md)：完全用程式碼畫、不用任何圖片，和這裡把 `codeart2d` 當最後手段剛好相反。
- [storytold（ArtCraft）](storytold.md)：同樣想控制生成結果，ArtCraft 靠人在場景裡先擺構圖，這裡靠事後量測和修補。
