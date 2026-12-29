---
date: "2026-12-29"
category: "Agent Skills"
skill_type: "design"
card_icon: "material-sword-cross"
oneliner: "一包五個 skill，把一句需求變成 2D 遊戲的角色、動畫、地圖和可玩頁面。圖由 Codex／Grok／Antigravity 或 API 畫，Python 負責去背、對位、檢查和匯出。審查 🟡：沒發現惡意行為，但環境裡有 API key 就會直接付費生圖，預設沒有上限"
tags:
  - skills
  - image-generation
  - claude-code
---

# Agent Sprite Forge（2D 遊戲素材 Skill 組）

## 資料來源

| 項目 | 連結 |
|------|------|
| GitHub Repo | [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) |
| 作者 | 0x0funky |
| License | MIT |
| 收錄版本 | v1.1.3，commit `76e432e`（2026-12-28） |
| 本站研究筆記 | [Agent Sprite Forge 研究筆記](agent-sprite-forge.md) |

## Skill 概述

這是一組互相搭配的五個 skill，要整包安裝。你用一句話講需求，agent 負責規劃和挑選，圖像模型負責畫，Python 腳本負責去背、對齊像素格、統一尺寸和色盤、檢查滑步，再匯出給 Godot、Aseprite、Tiled、LDtk 或網頁。

| Skill | 什麼時候會用到 |
|-------|------|
| `generate2dsprite` | 角色母圖、道具、icon、特效、八方向小人 |
| `video2dsprite` | 用一張母圖做出整套動作 |
| `generate2dmap` | 地圖、場景、HD-2D 戰鬥、可玩頁面 |
| `generate2dmedia` | 其他 skill 生圖時都會經過它，也管 key 和花費 |
| `codeart2d` | 明確要求用程式碼畫，或沒有模型可用時 |

Claude Code 自己不能畫圖，要在同一台電腦登入 Codex、Grok 或 Antigravity，或設定 API key。安裝指令、各家 AI 的比較和評價，見[研究筆記](agent-sprite-forge.md)。

## 安全審查結果

- **審查日期**：2026-12-29
- **結果**：🟡 灰色地帶，沒有發現惡意行為，經站長確認後收錄
- **檢查範圍**：`skills/`、`shared/`、`tools/`、`.claude-plugin/` 的全部檔案都做了靜態掃描，五份 `SKILL.md` 全文讀過，刪檔、子程序、網路和憑證相關的主要程式碼逐段看過
- **沒做的**：Python 約 12 萬行，沒有逐行讀完，也沒有實際執行

### 掃描沒發現的東西

- 隱藏的 Unicode 字元、大段編碼內容、`eval`／`exec`、`shell=True`
- 要 agent 隱瞞使用者或忽略安全規範的指示
- 讀取 SSH key、AWS 憑證、瀏覽器 cookie 或 `.env`
- 遙測或統計上報

刪檔動作看過的都是清理工具自己建立的暫存資料夾；安裝腳本會先備份舊版再替換。

### 灰色地帶

| 位置 | 行為 | 為什麼要注意 |
|------|------|------|
| `generate2dmedia/references/route-media.md:17` | 設定了 API key 就直接送出付費請求，不逐次詢問 | 為其他專案設的 `OPENAI_API_KEY`、`GEMINI_API_KEY` 也會被用到 |
| `generate2dmedia/scripts/route_media.py:45` | 預設沒有花費上限 | 重拍和批次可能累積費用 |
| `generate2dmedia/scripts/media_providers.py:1046` | 用 fal.ai 時，參考圖先上傳到它的 CDN | 未公開的美術會離開本機；可改用 `fal_upload=data`，但圖仍會送給 fal.ai |
| `generate2dmedia/scripts/cli_media.py:622` | 啟動 Codex、Grok、Antigravity CLI | 用掉你的訂閱額度；Antigravity 沒有關閉工具的開關，只能在發現用了別的工具時中止 |
| `generate2dmedia/scripts/cli_media.py:1361`、`:2226` | 讀 `~/.codex` 的生成圖和指定對話紀錄 | 對話紀錄只在用 `adopt --codex-thread` 收編圖片時才讀；同樣也會讀 `~/.grok`、`~/.gemini` 底下的生成結果 |
| `generate2dmap/scripts/hd2d_kit.py:1017` | 在 Blender 裡執行 agent 寫的舞台腳本 | 等於執行任意 Python |
| `generate2dsprite/scripts/fx_pixelfx.py:130` | 用 Node 執行你自己 clone 的 pixelfx | 第三方程式，不在這次審查範圍 |
| `requirements.txt` | 要裝 numpy、Pillow、scipy | 都是常見套件，但沒有鎖死版本 |

### 使用建議

1. 先跑 `route_media.py resolve --kind image`，確認會走哪條路由。
2. 只想用訂閱額度就加 `--route local`；要用 API 就加 `--budget-usd`。
3. 未公開的角色設計，先確認供應商的資料條款再送。

## 繁中譯文

### generate2dsprite：角色、道具、特效

**description（觸發說明）**：製作遊戲可用的 2D 角色、生物、部位可脫落的 boss、道具、icon 和 FX，形式可以是母圖、sprite sheet 或動畫片段；也能做可旋轉、可打碎的物件，以及八方向的小人。先生成美術（預設用圖像生成，經由 generate2dmedia 的 route_media.py：有 key 就走 API，否則走本機 Codex、Antigravity 或 Grok CLI），每個角色核准一張母圖，接著去背、切片、對位、縮放、調色盤、QA，再匯出給遊戲引擎（Aseprite JSON、Godot SpriteFrames 或 Sprite3D）。預設 HD 成品，要求時才做像素成品。角色動畫是每個動作一段 image-to-video（video2dsprite），或由圖像模型畫關鍵畫格、不用影片；sheet 只用在 FX、icon 和道具。適用於 sprite、母圖、sheet，以及把任何來源的畫格打包。不適用於地圖、tile 或背景（generate2dmap）、影片（video2dsprite）、程式碼繪圖（codeart2d，要求時才用），或單純呼叫圖像／影片 API（generate2dmedia）。

依遊戲實際的顯示尺寸、鏡頭和風格，做出遊戲所需的最小素材包。遊戲邏輯（碰撞、傷害、時間）與美術保持獨立。

#### 什麼時候用

- 需要角色、生物、道具、物品、icon 或 FX，形式是母圖、sheet 或片段。
- 已經有畫格（生成、手繪或程式碼畫的），需要做成片段、調色盤或引擎匯出。

#### 什麼時候不要用

- 地圖、tile、地形、視差或場景 plate：用 [generate2dmap](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/SKILL.md)。
- 用影片片段讓角色動起來：先在這裡核准一張母圖，再由 [video2dsprite](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/video2dsprite/SKILL.md) 每個動作做一段（[video-handoff.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/video-handoff.md)）。已完成的像素 sprite 也可以在這裡不靠影片動起來（[painted-motion.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/painted-motion.md)）。
- 使用者要求的程式碼繪圖：[codeart2d](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/codeart2d/SKILL.md)。只是要呼叫 API 或 CLI：[generate2dmedia](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmedia/SKILL.md)。

#### 能力檢查（每個 session 一次）

執行 `python "<skill-dir>/../generate2dmedia/scripts/forge_doctor.py" --host-tools <tools> --save <output>/doctor.json`，`<tools>` 填你自己工具清單裡的媒體工具（`image_gen`、`image_edit`、`image_to_video`），沒有就填 `none`。輸出的 `ROUTES` 區塊會列出哪些 API key 已設定（只說有或沒有）、本機 CLI 是否就緒，以及最後決定的順序。如果 `encoding.stdout` 失敗，設 `PYTHONUTF8=1`。

#### 美術來源

角色、生物、道具、icon 和 FX 預設用圖像生成。把來源記在 `art_source`（`api`、`host_image`、`existing`，或要求時才用的 `code`），並在回覆裡說明走了哪條路由。使用者明確指定的路由優先。

1. **API**，有設定 key 時使用：OpenAI（`OPENAI_API_KEY`）、Google Gemini（`GEMINI_API_KEY`）、xAI（`XAI_API_KEY`）、BytePlus Seedream（`ARK_API_KEY`）或 fal.ai（`FAL_KEY`），key 放在環境變數或使用者設定檔（[route-media.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmedia/references/route-media.md)）。設定了 key 就等於擁有者同意，所以不會逐次詢問。
2. **本機**：你自己有圖像工具就用自己的（Codex 的 `image_gen`、Grok 的原生工具），否則依序用使用者已登入的 Codex CLI、Antigravity CLI、Grok CLI。
3. **codeart2d** 只在使用者明確要求程式碼繪圖，或 `route_media.py` 印出 `no-route`（exit 3）時使用，並要說明「程式碼繪製，沒有用圖像模型」。

唯一的例外是 hibit FX：`fx_pixelfx.py check` 在使用者裝了 pixelfx 時會交給它（路由 A，第三方程式碼繪製的 FX，要標註來源並揭露），否則走圖像路由（路由 B）。見 [hibit.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/hibit.md#4-fx-route-a-pixelfx-or-route-b-image-route)。

凡是不由你自己的圖像工具畫的圖，都走同一個指令：`python "<skill-dir>/../generate2dmedia/scripts/route_media.py" image --prompt-file <txt> --reference <png> --size 1024x1024 --out-dir <new>`。它依上面的順序選路由，印出一行 JSON，含 `route`、`artifact`、`sha256` 和 `estimateUsd`；`resolve --kind image` 會告訴你會走哪條路由。使用者提供的現成美術隨時歡迎。沒有發生的生成絕不能說有；保留 prompt 和約定內容，缺少能力時要回報。

- **成品風格：** 預設 HD：全彩、乾淨的 alpha、統一對位，再用預乘 alpha 的面積縮小到遊戲高度。使用者要像素風時可選像素成品（一份共用調色盤、二元 alpha、不抖色）；要 hi-bit 風格時可選 hibit 成品（模型畫平塗無線稿，再用一份角色調色盤、多數決縮小，外框顏色取自圖本身，見 [hibit.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/hibit.md)）。想做成像素風的角色，這些成品會當作像素造型的「尺」（見下一點）；直接使用時，適合道具、icon、FX、地圖，以及大到不適合像素造型的角色。絕不要自己叫圖像模型畫出邏輯像素格；像素感來自成品處理，或來自那些會把方格墊在畫底下再讀回來的工具（`pixel_look.py`、`painted_motion.py`、`eight_ways.py`、`solid_forms.py`），它們寫好的指令要原封不動送出。
- **像素角色（pixel looks）：** 使用者要角色本身就是像素美術（pixel 或 hi-bit）時，`pixel_look.py` 會做出真正的 1x 母圖，之後每個姿勢、視角和新角色都在同一格線上從它衍生，體型就不會變；動作由 video2dsprite 的 `pixel_motion.py` 做（[pixel-looks.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/pixel-looks.md)）。有兩種入口。**依尺寸**（預設）：`ask-redraw` 和 `redraw`，把核准的母圖用 hibit 成品（hi-bit 風格，預設）或像素成品（`--ruler pixel`，更粗獷的像素風）縮到規劃高度，再請圖像模型在旁邊照著這把尺乾淨地重畫，高度就會是規劃的高度，設計也是已核准的設計。**依參考圖**，使用者給了想仿效的 sprite 或風格圖時：`ask-master` 和 `master`（風格來自那張圖，絕不來自文字；尺寸就是那張圖的尺寸）。這裡會請模型畫像素（和像素地圖道具一樣，見 generate2dmap 的 [prop-pack-contract.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/prop-pack-contract.md#pixel-props-drawn-on-a-grid-and-read-back)），因為它畫出來的格線之後會被量測並跟隨，絕不直接相信。一張 1536x1024 的圖要同時放下尺和重畫：一般體型約 110 到 140 列，很寬的約 100 列（放不下時 `ask-redraw` 會把尺縮小並告知）；更大的角色用 hibit 成品。
- **角色：** 每個角色核准一張母圖，再用 video2dsprite 做動畫：每個動作一段 image-to-video，全都從那張母圖出發（`sprite_set.py`）。每個動作的身高都沿用母圖靜止姿勢的身高。
- **不用影片的像素人物：** 從完成的 sprite 加上每張一句話的描述，由圖像模型畫出動作的關鍵畫格和中間畫格（`painted_motion.py`，[painted-motion.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/painted-motion.md)）。沒有影片模型、手和武器不能變形，或是四足角色時走這條；如果只有 Grok 能畫就不要走這條，改用影片。畫圖和影片模型都有時，主角的動作可以從影片取動態、每張再由畫圖模型重畫（該文件第 7 節）。所有做法最後都產出同一種動作組，所以同一個角色可以混用各種動作。
- **俯視的小人，最多八方向**（`eight_ways.py`，[eight-directions.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/eight-directions.md)）和**可旋轉、可從任何方向打光或可打碎的物件**（`solid_forms.py`，[turning-things.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/turning-things.md)）：由程式建出簡單形體，再由圖像模型上色。看起來會比手繪更有立體感：做更多之前，先拿一個和遊戲其他美術並排給使用者看。
- **一般 sheet** 用於 FX、icon 和道具（以及使用者提供的畫格），不用於角色動畫。

#### 母圖（所有角色動畫的起點）

每個角色一張核准的母圖，再從它為每個動作做一段 image-to-video（[video2dsprite](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/video2dsprite/SKILL.md)），或用它的像素 sprite 搭配 [painted-motion.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/painted-motion.md)。措辭見 [prompt-rules.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/prompt-rules.md)；指令、構圖和 `master.json` 見 [master-still.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/master-still.md)。

1. 規格（`--spec <json>` 和／或旗標）：`--name`、`--subject`、`--identity`（要長且精確）、`--facing left|right|front|back`、`--class hero|mob|boss|prop`、`--finish hd|pixel|hibit`（預設 HD；要求時才用 pixel 或 hibit；hibit 會讓母圖平塗無線，是做像素角色尺規的最佳來源）、`--identity-ref`（**第一張**圖，要精確複製）、`--style-ref`（**第二張**，可選，預設不給：新角色必須搭配的已核准同伴 sprite，只參考風格和構圖；角色自己的概念圖裁切當 `--identity-ref` 時，已經帶有遊戲風格）、`--key`（預設 `#FF00FF`；紫色或粉紅色設計改用綠或藍）。
2. 生成：`python "<skill-dir>/scripts/master_still.py" generate --spec <json> --takes 3 --output-dir <new>`。每個 take 都走 generate2dmedia 的 `route_media.py`（先 API key，再本機 daemon）；`takes.png` 並排顯示。exit 3 代表沒有路由：要明說；備案是 codeart2d（「程式碼繪製，沒有用圖像模型」）。使用 host 自己的圖像工具時：跑 `master_still.py prompt`，依列出的順序附上參考圖。
3. 用眼睛挑：身分、朝向、沒有東西碰到邊緣、沒有文字。
4. 接近但不完全對的，用編輯修，絕不重抽：`master_still.py edit --run <dir> --take N --change "<one change>" --output-dir <new>`（或 `--master <dir>`）。
5. 核准：`master_still.py approve --run <dir> --take N --output-dir <new>`（別處來的圖：`--still <png> --route <what made it>`）。它會去背、留 6 px 邊界裁切、以 LANCZOS 縮放到該類別在 1024x1024 上的構圖（主角高 788 px，上邊界 138 px），並寫出 `master.png`（不透明、純 key 色）、`master_rgba.png` 和 `master.json`（`generate2dsprite.master.v1`）。
6. 動作步驟讀 `master.json`（`identity_recap`、`facing`、`finish`、`class`、`framing`、`key`、`files`、`transform`、`route`），絕不重新量測母圖；每段影片的 prompt 都以`The same <identity_recap>`開頭。

回報 `master.json` 裡 `route` 記的路由。出現 `FORGE_ROUTE_MEDIA_FAKE` 警告代表那張圖不是真的生成結果。

#### 各 host 注意事項

- **Codex：** `image_gen` 是你自己的圖像工具；沒有設定 key 時就用它，並用 `view_image` 看結果。這個 session 做出來但不在專案裡的圖：`python "<skill-dir>/../generate2dmedia/scripts/cli_media.py" adopt --codex-thread <thread-id> --output-dir <new>`，再處理 `generated.png`。codeart2d 和 generate2dmedia 只能明確呼叫：本 skill 轉過去時，打開它們的 SKILL.md。
- **Claude Code：** 沒有內建圖像生成器，由 `route_media.py` 走 API 或本機 CLI。你做的每張 PNG 都要用 Read 看過；用 Bash 跑工具；`<skill-dir>` 是 `${CLAUDE_SKILL_DIR}`。
- **Grok：** 它的原生圖像和影片工具就是你自己的工具，照它們真正的 schema 用。動作來自它的影片工具，每個動作一段，像素人物也一樣（[pixel-looks.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/pixel-looks.md) 第 5 節），不要用畫出來的關鍵姿勢。

#### 指令

每個工具都從使用者的專案根目錄以一行執行：`python "<skill-dir>/scripts/<tool>.py" ...`。`<skill-dir>` 是這個 skill 的資料夾，兄弟 skill 在旁邊（`<skill-dir>/../video2dsprite`）。輸入和輸出都留在專案內。每個工具都寫到新的 `--output-dir`：已存在就拒絕，先在旁邊暫存，檢查過才發佈（`--strict-qc`／`--strict` 失敗時什麼都不發佈）。成功印一行 JSON；錯誤印 `error: ...` 並 exit 1（不會發佈任何可用的東西）；用法錯誤 exit 2；為了檢視而發佈但 QA 狀態是 `fail` 的結果 exit 4。`master_still.py generate` 和 `edit` 在每個 take 都失敗時 exit 4（保留執行資料夾供診斷），並接受 `--progress-file <jsonl>`（或 `FORGE_PROGRESS_FILE`）：每階段一行 JSON 給 host，絕不印到 stdout。需要 Python 3.10+、numpy 和 Pillow（建議裝 scipy）。`--help` 列出所有旗標。host 可以用 `python "<skill-dir>/scripts/forge_index.py" scan <dir>` 列出這些 skill 在某個資料夾下做過的所有東西（一行 `forge.asset_index.v1` JSON：母圖、sprite 組（每個動作選中和接受的 take，以及僅限選中 take 的 package 和審查狀態）、FX、plate、地圖；格式見 `references/schemas/host.schema.json`）。

#### 規劃素材

記錄：身分和參考圖、鏡頭和朝向、風格、遊戲顯示尺寸、成品風格（預設 HD，要求時才像素；像素角色用 pixel look，各自有規劃高度：遊戲顯示高度乘上角色佔畫面的比例）、動作清單和階段、循環或單次、動作範圍、共用 root 和輸出格式。每個角色保留一張接受的母圖和一個來源到顯示的比例；除非有規劃，小怪不高於主角。格子多不等於流暢：姿勢間距、時間、循環接縫和地面接觸更重要。姿勢、NEAR／FAR 腿和時間：[animation-planning.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/animation-planning.md)。

- Alpha：`native_alpha` 保留真正的透明（畫出來的棋盤格不算 alpha）；`chroma_key` 只在主體沒有洋紅色時用平塗洋紅；`opaque` 保留整張圖（`assemble_frames.py`）。
- 取樣：生成的美術用 `lanczos` 或預乘 alpha 的面積縮放；`nearest` 只用在驗證過的像素格。高解析的「像素風繪畫」不是乾淨的 32 px 美術。
- 共用 root 不是每格 alpha 外框的底邊：保留刻意的飛行、跳躍、起伏和後座力。

#### 生成（圖像路由）

prompt 自己寫（[prompt-rules.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/prompt-rules.md)；格子、階段和預設見 [action-recipes.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/action-recipes.md)）。參考圖用 `--reference` 附上（或你工具真正的圖像輸入）；在文字裡寫路徑不算參考圖。每次生成都帶上接受的母圖，描述絕對的階段，不要串接編輯；修正就是對核准的圖做編輯，只講唯一的改動。一次生成一組動作，大範圍揮砍、拖尾和投射物不要放進身體的 sheet。確認實際的路由、模型和回傳尺寸，絕不從 prompt 推定。

#### 流程

Sheet（FX、icon、道具）：先對原始 sheet 跑 `sheet_qc.py spill`，再依序 `generate2dsprite.py process`、`sheet_qc.py frames`、`scale_frames.py`、`build_animation_clips.py`、`export_engine.py`。角色動作會從 video2dsprite 以打包好的片段回來。

| 需求 | 做法 |
|---|---|
| 為圖像工具規劃 sheet（比例、格子、引導圖、prompt） | `plan_guide.py --frames N --cycle run --output-dir <new>`；附上 `guide.png`，貼上 `prompt.txt`。固定比例和腳線：`make_anchor_layout.py`；空的安全框：`make_layout_guide.py` |
| 切片前檢查原始 sheet | `sheet_qc.py spill --input <sheet> --rows R --cols C --output-dir <new>`；有部位跨格就加大邊界重新生成，或依歸屬切片，絕不用「最大連通塊」過濾 |
| sheet 去背、切片、對位 | `generate2dsprite.py process --input <sheet> --target asset --mode <mode> --rows R --cols C --output-dir <new> --strict-qc`（geometry v2；[processing.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/processing.md)） |
| 像素美術，每個美術像素畫成 M 個來源像素 | `process --resampler nearest --logical-pixel M --pixel-scale N`（只能整數倍） |
| 跳躍、起伏或後座力固定在同一對位點 | `process --scale-strategy registered`（或 `--anchor-px X,Y`） |
| 同一角色跨動作的比例 | 在站地參考圖上跑 `process --write-scale-profile <p.json>`，之後用 `--scale-profile <p.json> --max-profile-scale-drift 0.08` |
| 畫布無法整除成格子；列順序不同 | `process --grid-rounding nearest` 或 `--pad-to-grid`；`--direction-order down,up,left,right`（[modes.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/modes.md)） |
| 身分、NEAR／FAR 交替、漂移、基線 | `sheet_qc.py frames --sheet <sheet> --rows R --cols C --cycle run --output-dir <new>`；半個循環重複代表後半要重新生成。程式碼繪製的畫格（`art_source=code`）上，`identity_residual` 和 `torso_drift` 只供參考 |
| 遊戲尺寸、同一畫布和 root、絕不夾擠 | `scale_frames.py --frames <pngs> --root-lock torso-x --row-baseline --emit-clips --ticks N --output-dir <new>`；後續動作加 `--profile <first>/scale-frames.json --action-padding L,T,R,B` |
| 有時間、事件、轉場的片段 | `build_animation_clips.py --manifest clips.json --output-dir <new>`；閱讀 lint 和 `review/`（[frames-and-clips.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/frames-and-clips.md)） |
| 整張畫格或場景循環（不去背） | `assemble_frames.py`（`--key chroma`、`--slice ownership`；`--loop-overlap K --ambient` 只用於環境循環） |
| 共用調色盤、鎖色、變體、閃爍（像素成品） | `palette_tool.py build`、`apply`、`lock`、`quantize-seq`、`variants`、`luts`；嚴格邏輯格：`pixel_reduce.py`（[palette-and-pixels.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/palette-and-pixels.md)） |
| 把角色做成真正的像素 sprite（pixel look） | 依尺寸：`pixel_look.py ask-redraw --design <approved master folder> --height <rows>`（`--ruler hibit` 或 `pixel`；`--line #rrggbb` 讓整組角色用同一外框色；生成前可用 `lineup` 把整組的尺放在同一地面線上），走圖像路由，再 `pixel_look.py redraw`。依參考圖：`pixel_look.py ask-master`，走圖像路由，再 `pixel_look.py master`（使用者先接受風格，再接受母圖）。之後每個新角色都在那張母圖旁邊用 `ask-cast` 和 `cast`；武器或姿勢用 `ask-pose` 和 `pose`，側面或背面用 `ask-view` 和 `view`（都從母圖衍生，絕不當成獨立的圖）；展示任何動作前先 `lineup`；動作用 video2dsprite `pixel_motion.py`，攻擊影片裡撕裂的畫格用 `key_poses.py` 重畫（[pixel-looks.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/pixel-looks.md)） |
| 真正會動的大型戰鬥人物（約 90 列以上）；部位會脫落的 boss | [battle-figures.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/battle-figures.md)：`key_poses.py design`，再 `sheet`、`ask`、`read`、`sway`（姿勢取自影片，每張重畫）；`breakable_parts.py ask`、`read`、`states`；手動改單格：`pixel_edit.py show`、`apply` |
| 側視像素人物不靠影片動起來：一擊、跳躍、防禦、走路；兩足或四足 | `painted_motion.py ask`，走圖像路由，每張 sheet 都 `read`，再 `check`、`join`、`hands`（[painted-motion.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/painted-motion.md)） |
| 地圖上的小人，四到八方向，可被燈光照亮 | `eight_ways.py show`、`ask`，走圖像路由，`read`、`join`；generate2dmap 的 `top_down.py` 直接吃這組成果（[eight-directions.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/eight-directions.md)） |
| 會旋轉、可從任何方向打光或碎成塊的物件 | `solid_forms.py show`、`ask`，走圖像路由，`read`，再 `turn`、`slices`、`break` 或 `page`（[turning-things.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/turning-things.md)） |
| 引擎匯出 | `export_engine.py --clips <animation-clips.json> --target all --output-dir <new>`；Sprite3D：`--target godot-sprite3d --world-height <units>`（[engine-export.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/engine-export.md)） |
| 在遊戲裡播放片段（步態、hit-stop、轉場） | [runtime-integration.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/runtime-integration.md) |
| 程式碼繪製的 sprite、骨架或 FX，要求時才用 | codeart2d 的 `render_pixelspec.py`、`rig_animate.py` 或 `fx_build.py` 加 `--build-clips`（絕不用 `process`），再 `export_engine.py`；要揭露是程式碼繪製 |
| hibit 遊戲的 FX | `fx_pixelfx.py check` 選路由（使用者指定的優先）。A，已裝 pixelfx（建議）：`fx_pixelfx.py render --pixelfx <checkout> --id <effect> --ramp ... --snap <palette.json>`，[pixelfx](https://github.com/patch-gg/pixelfx) 作者是 Patch（MIT，使用者自行 clone 的獨立專案），要附上 `CREDITS.txt` 並揭露是 pixelfx 用程式碼畫的。B，其他情況：從圖像路由做一張 2x2 FX sheet，`process --scale-strategy registered --cell-size 512`，再 `hibit_fx.py pixelize --palette <palette.json>`（[hibit.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/hibit.md)） |

#### 驗收

- 以遊戲尺寸檢視：輪廓和身分、接觸和騰空、循環接縫或單次動作的收招、亮底和暗底上的 alpha、四肢末端、跨動作比例、root 和碰撞體。
- 品質宣稱要引用數字：`pipeline-meta.json` 的 `matte.qa`（出現 `key_ring_spill` 警告：加 `--despill-radius 1` 或 `--key-quality soft`）、`sheet-qc.json`、片段建構器的 lint。數值 QC 找的是症狀，絕不能核准解剖或動作。
- 每份已發佈 QA 裡的每個 WARN 或 FAIL 都要逐字回報（id、數值、門檻、檔案）；只要有任何警告，就絕不能說「全部通過」。
- 交付：接受的來源美術、執行期畫格或片段、預覽、prompt 和來源紀錄（路由、模型、`estimateUsd`）、QA 和剩餘限制。修改時保留上一份已接受的素材包。

#### 參考文件

[processing.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/processing.md)（process 旗標、舊版開關）、[modes.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/modes.md)、[prompt-rules.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/prompt-rules.md)、[action-recipes.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/action-recipes.md)、[character-animation.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/character-animation.md)（動畫索引）、[frames-and-clips.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/frames-and-clips.md)、[palette-and-pixels.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/palette-and-pixels.md)、[hibit.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/hibit.md)（hi-bit 成品、plate、FX 路由 A pixelfx 和 B 圖像）、[pixel-looks.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/pixel-looks.md)（像素造型：跟隨參考圖的小型真像素 sprite 和它們的動作）、[battle-figures.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/battle-figures.md)（大型戰鬥人物：設計、關鍵姿勢、破損部位、特效）、[painted-motion.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/painted-motion.md)（從完成的 sprite 和文字做出動作）、[eight-directions.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/eight-directions.md)、[turning-things.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/turning-things.md)、[engine-export.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/engine-export.md)、[runtime-integration.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/runtime-integration.md)、[video-handoff.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/video-handoff.md)；資料格式見 `references/schemas/sprite.schema.json`。

### video2dsprite：影片轉動畫

**description（觸發說明）**：把一張核准的母圖變成角色的整套動畫：每個動作（idle、walk、run、attack、jump、hurt、cast 等）一段 image-to-video，全都從那張母圖出發，經由 generate2dmedia 的 route_media.py 生成（有 key 走 xAI API，否則走本機 Grok CLI）；接著為每個 take 把關、用柔邊 matte 去背、對位到母圖、挑循環或重新計時、做成品（預設 HD，要求時才像素），再打包成固定畫布的畫格、帶 alpha 的 WebM、給 iPhone 的 packed MP4 和 PNG 備援，附引擎 metadata 和 JS runtime。也能處理使用者提供的影片。適用於角色和生物動畫、流暢動作和任何影片轉 sprite 的工作。不適用於 FX、icon 或道具 sheet（generate2dsprite）、地圖或 plate 循環（generate2dmap）、程式碼繪製的動畫（codeart2d，要求時才用），或單純呼叫影片 API（generate2dmedia）。

核准的靜態圖決定身分和幾何，影片模型提供動態，確定性的工具把它整理成引擎可用的素材。不保證影片會比 sheet 更小、更無縫或更便宜。

#### 什麼時候用

- 讓角色或生物動起來：每個動作都來自同一張核准的母圖，每個動作一段影片。
- 從接受的母圖做流暢動作：待機呼吸、走、跑、攻擊、施法、頭髮、披風、生物。
- 使用者提供的影片要變成透明、對位、可循環的畫格和引擎用影片。

#### 什麼時候不要用

- FX、icon 或道具 sheet：[generate2dsprite](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/SKILL.md)。戰鬥用的大型像素人物（約 90 列以上）：影片在那裡只提供姿勢，每張都重畫（[battle-figures.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/battle-figures.md)）。手邊沒有影片模型，或攻擊時手和武器不能變：完成的像素 sprite 也可以不靠影片動起來（[painted-motion.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/references/painted-motion.md)）。
- 靜態場景 plate 裡的水、火或霧：[generate2dmap](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/SKILL.md)。只是要呼叫 API 或 CLI：[generate2dmedia](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmedia/SKILL.md)。
- 使用者要求的程式碼繪製動畫：[codeart2d](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/codeart2d/SKILL.md)。

#### 能力檢查（每個 session 一次）

執行 `python "<skill-dir>/../generate2dmedia/scripts/forge_doctor.py" --host-tools <tools> --save <output>/doctor.json`，`<tools>` 填你自己工具清單裡的媒體工具（`image_gen`、`image_edit`、`image_to_video`），沒有就填 `none`。輸出的 `ROUTES` 區塊會列出哪些 API key 已設定（只說有或沒有）、本機 CLI 是否就緒，以及最後決定的順序。如果 `encoding.stdout` 失敗，設 `PYTHONUTF8=1`。`python "<skill-dir>/scripts/video2dsprite.py" doctor` 檢查 ffmpeg（5.1+，VP9 alpha 來回轉換）。

#### 美術來源

母圖來自 [generate2dsprite](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/SKILL.md)（圖像生成，由使用者核准）或使用者本人。動作是 image-to-video，每個動作從母圖做一段；把路由記為 `art_source` 並在回覆中說明：

1. **API**，有設定 key 時使用：xAI Grok Imagine Video（`XAI_API_KEY`）、BytePlus Seedance（`ARK_API_KEY`）或 fal.ai（`FAL_KEY`：Kling v3、Veo 3.1、Luma Ray 3.2、MiniMax H3、Wan 3.0、Vidu Q3、LTX）（[route-media.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmedia/references/route-media.md)）。設定了 key 就等於擁有者同意，所以不會逐次詢問。`--last-frame <still>` 讓 idle 和 attack 片段的結尾固定在第一個姿勢。
2. **本機**：你自己有 image-to-video 工具就用（Grok 原生的 `image_to_video`），否則用使用者的 Grok CLI 的 ACP 模式（無法固定最後一格；結果會寫 `lastFrameUsed`）。
3. 使用者提供的影片（不需要帳號）。
4. codeart2d 只在使用者明確要求程式碼動畫，或 `route_media.py` 印出 `no-route`（exit 3）時用；否則先準備好 job 和 prompt、說明缺了什麼，絕不虛構成功的生成。

每段影片都走同一個指令：`python "<skill-dir>/../generate2dmedia/scripts/route_media.py" video --prompt-file <job>/prompt.txt --reference <job>/input.png --last-frame <job>/input.png --duration 6 --resolution 720p --out-dir <new>`。它印出一行 JSON，含 `route`、`artifact`、`sha256`、`estimateUsd` 和 `lastFrameUsed`。成品預設 HD；使用者要像素風時可選像素成品。

#### 從一張圖做出整套 sprite

角色的遊戲動作組用 `sprite_set.py`：輸入一張核准的母圖（generate2dsprite 的 `master.json`），每個動作輸出一段 image-to-video，並完成去背、把關、對位、剪輯、成品和打包。單一片段或使用者提供的影片，用下面的單段流程。細節：[sprite-set.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/video2dsprite/references/sprite-set.md)。prompt 和修正語句：[motion-prompts.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/video2dsprite/references/motion-prompts.md)。

1. **規劃。** `python "<skill-dir>/scripts/sprite_set.py" plan --master <art>/master.json --output-dir <set>`。預設：`--actions idle,walk,run,attack,jump,hurt`，`--finish` 取自母圖（預設 hd；也可 pixel 或 hibit），`--target-height` hd 為 256，pixel 和 hibit 為 80。jump 用 3:4 畫布並留 34% 頭上空間，attack 用 16:9；idle 和 attack 的最後一格固定為母圖。閱讀 `<set>/set_plan.json` 裡每個動作的 `prompt`，需要的話在執行前改那裡的 `motion`、`negatives` 或 `gates`。
2. **執行。** `python "<skill-dir>/scripts/sprite_set.py" run --plan <set>/set_plan.json`。影片來自 generate2dmedia 的 `route_media.py`，接著：
    - 柔邊 matte 去背；
    - 數值關卡：面積 0.72-1.32、腳、身分（只警告，除非設計整個跑掉）、縮放、轉身、邊緣、背景、多餘物件、動作、結束姿勢、滲色、單次動作時間；
    - 最多 3 個 take，每次重拍都帶上對應失敗關卡的修正語句；若全部失敗，保留最好的可用區段；
    - 對位，再做循環，或把單次動作依動作能量重新計時到遊戲長度（attack 0.7 秒、命中在 40%，jump 0.9 秒，hurt 0.5 秒，cast 0.9 秒；在 plan 的 `timing` 設定）；
    - `finish_frames.py` 的 hd、pixel 或 hibit，hd 和 pixel 預設把顏色鎖到母圖（`plan --no-colour-lock` 可關；hibit 永遠不鎖）；
    - 產出並驗證 png、webm 和 packed 三種 package。

    再跑一次就會續跑，不會重複生成任何東西。
3. **沒有路由（exit 3）。** 用你自己的 image-to-video 工具，依摘要指出的 input 和 prompt 做影片，存成指定的 `media/clip.mp4`，再跑一次。
4. **檢視。** `python "<skill-dir>/scripts/sprite_set.py" review --plan <set>/set_plan.json`，然後**親眼看**每張 `-sheet.png`、每張 `-final.png` 和 `lineup`（Claude Code 用 Read，Codex 用 view_image）。數字看不出身分、朝向、武器改變、文字或臉被遮住。
5. **逐一決定每個動作。**
    - 核准：`accept --plan <set>/set_plan.json --action <id> --take <n>`。加 `--window START:END` 可保留失敗 take 的一部分。結論會寫進 package：已打包的 take 就地更新（`engine_export.py review`：`animation.json` 的 `reviewStatus` 變成 `accepted`），否則下次 `run` 會帶 `--review` 打包。`run` 進行中也可以跑 `review`、`accept` 和 `retake`：每個動詞都在 `set_state.lock` 保護下讀寫 `set_state.json`（`forge_index.py scan` 也是），`run` 會保留它們的決定。
    - 退回：`retake --plan <set>/set_plan.json --action <id> --fix <clause id or text>`，再 `run`。修正語句 id 包括 never-turn、weapon-shape、face-visible、no-text、no-flares 和 keep-colours。
6. **回報。** `python "<skill-dir>/scripts/sprite_set.py" report --plan <set>/set_plan.json` 列出路由、take、QC 數字、循環、時間和 package 路徑。回覆裡要說明每段影片是哪條路由做的。沒看過 sheet 之前，絕不能說某個動作已核准。

#### 各 host 注意事項

- **Codex：** 沒有原生 image-to-video 工具；`route_media.py` 走 xAI API 或 Grok CLI。用 `view_image` 看檢視圖。
- **Claude Code：** 沒有媒體工具，由 `route_media.py` 選路由。用 Read 看檢視 PNG 和 contact sheet；用 Bash 跑工具；`<skill-dir>` 是 `${CLAUDE_SKILL_DIR}`。
- **Grok：** 它原生的 `image_to_video` 就是你自己的工具；同一個 `grok` 執行檔對其他 host 來說就是「Grok (local CLI)」路由。

#### 指令

每個工具都從使用者的專案根目錄以一行執行：`python "<skill-dir>/scripts/<tool>.py" ...`。`<skill-dir>` 是這個 skill 的資料夾，兄弟 skill 在旁邊。輸入和輸出都留在專案內。每個動詞都寫到新的 `--output-dir`：已存在就拒絕，檢查過才發佈（`--strict` 遇到殘留就失敗）。成功印一行 JSON；錯誤印 `error: ...` 並 exit 1（不會發佈任何可用的東西）；用法錯誤 exit 2；為了檢視而發佈但 QA 狀態是 `fail` 的結果 exit 4（`sprite_set.py run`：有些動作已打包，有些失敗）。`sprite_set.py run`、`finish_frames.py` 的 hd、pixel 和 hibit，以及 `engine_export.py` 的 package 和 verify 接受 `--progress-file <jsonl>`（或 `FORGE_PROGRESS_FILE`）：每階段一行 JSON 給 host，絕不印到 stdout。需要 Python 3.10+、numpy、Pillow 和 ffmpeg 5.1+。`--help` 列出所有旗標。

#### 流程（單段影片）

1. **規劃 key 色。** `video2dsprite.py key-plan --master <master.png>`：把 `background_sentence` 貼進 prompt；保護或改掉 `design_colours_at_risk` 列出的顏色。
2. **準備。** `prepare_i2v_input.py prepare --master <art> --action <idle|walk|run|attack|cast|guard|hurt|victory|defeat|ambient|fx> --output-dir <job>`；送出 `input.png` 和 `prompt.txt`；`registration_job.json` 保存變換。放在平塗洋紅、綠或藍底上的不透明母圖會先去背（`--master-key` 指定其他底色；job 會記錄 `masterKeying`）。`--subject` 是完整的身分描述；背景那行會用它的主詞（「adventurer with a scarf」會變成「behind the adventurer」）。手寫的 prompt 用 `prepare_i2v_input.py lint` 檢查。
3. **生成**：用上面「美術來源」的 `route_media.py video`。
4. **接受 take。** `register_clip.py qc --job <job>/registration_job.json --video <take>`；再 `video2dsprite.py triage --video <take> --output-dir <new>`。動作期間碰到邊界就重新生成，絕不補邊。
5. **去背。** `video2dsprite.py process --video <take> --output-dir <new> --reference <master.png>`（柔邊 matte）；閱讀 `frames-clean/matte-report.json`，並在亮底和暗底上看畫格。同一角色的每段影片用同樣的去背設定：`--matte-profile <character-profile.json>`。設計色接近 key 色：`--protect-color #rrggbb`。已解碼的畫格（`frame_*.png` 或 `raw_*.png`，一格就等於對靜態圖去背）：`video2dsprite.py clean --raw-dir <dir> --output-dir <new>`。
6. **對位。** `register_clip.py apply --job <job>/registration_job.json --frames <out>/frames-clean --output-dir <new>`；腳漂移或跳動：`--lock feet`；法術或命中 FX：`--profile fx`；每個角色統一比例：先 `register_clip.py profile`，再 `--character-profile`。
7. **循環或重新計時。** 走、跑、待機：`gait_loop.py select --frames-dir <reg>/frames --fps N --output-dir <new>`（`--kind idle` 或 `hover`）；播放 `aids/loop3x.gif`。攻擊、施法、FX：`retime.py --frames-dir <reg>/frames --fps N --output-dir <new> --spans <spans>`（impact、hold、ticks），慢動作的單次動作則用 `--range 0:N --auto-oneshot --duration 700 --key hit=<impact>@0.4+80`（剪掉停住的部分、固定命中點、壓縮到遊戲長度）；走路步頻：`gait_loop.py measure-stride`。
8. **成品和打包。** 對位後的畫格先做成品（見下方「成品」），再 `engine_export.py package --clean-dir <fin>/frames --output-dir <new> --selection <selection.json> --source-size W,H --source-anchor X,Y --formats png,webm,packed --tiers actor`（W,H 和 X,Y 取自 `finish.json`）。因 key 色殘留被拒：重新去背；`--allow-key-residue` 只能在有記錄例外理由時使用。
9. **驗證。** `engine_export.py verify --package <dir>`，再 `validate_animation.py <character dir> --require-states idle,walk --require-verify`。`--require-states` 比對每個 package 的 `--name`（名為 `hero-run` 的 package 要寫 `--require-states hero-run`，不是 `run`）。

細節：[pipeline.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/video2dsprite/references/pipeline.md)，去背 [matte.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/video2dsprite/references/matte.md)，檢視和剪輯 [animation-review.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/video2dsprite/references/animation-review.md)，prompt [prompt-rules.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/video2dsprite/references/prompt-rules.md)。

#### 成品（預設 HD，要求時才 pixel 或 hibit）

每個對位好的動作在打包前都要做成品。成品畫格保留來源檔名，所以 gait_loop 和 retime 的選擇仍然適用。細節：[finishing.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/video2dsprite/references/finishing.md)。

- **HD（預設）：** `python "<skill-dir>/scripts/finish_frames.py" hd --frames <reg> --output-dir <new> --target-height <px> --role hero --character <id>`。靜止姿勢（第 0 格或 `--rest-frame`）決定唯一比例。以預乘 alpha 做 box 縮小，格線固定在腳上，再清理 alpha。絕不用 nearest，絕不放大。`--display-sizes 1x,2x` 每個尺寸都從來源重做。
- **同一角色的其他動作：** 用 `--scale-ref <idle finish dir>` 取代 `--target-height`（比例乘上靜止面積比的平方根，限制在 +-3%）。出現警告代表靜止格不是原本的基準圖。
- **Pixel（要求時）：** 先 `finish_frames.py palette build --frames <every action's reg dir> --colors 32 [--reserve #hex] --out <palette.json>`，再對每個動作 `finish_frames.py pixel ... --target-height <1/8 to 1/12 of the source> --palette <palette.json>`。預設是粗獷的像素風：清晰的 4x4 群集縮小（沒有模糊的中間色；線條和眼睛保得住）、略微提高對比和飽和度、每格最多 `--colors`（32）色、會保留眼睛的孤立像素清理、1 px 選擇性外框（`--outline dark|none`）、時間遲滯、二元 alpha、不抖色。`--canvas 48x64` 給固定格。攻擊用 `--loop-policy oneshot`，索引色 sheet 用 `--indexed-sheet`。
- **Hibit（要求時，hi-bit 風格）：** 母圖是平塗無線稿（`master_still.py --finish hibit`）。每個動作 `finish_frames.py hibit --frames <reg> --output-dir <new> --target-height 80`：從來源像素學一份角色調色盤（`--colors` 16），每個輸出像素取其 8x8 子像素格中覆蓋最多的調色盤顏色（多數決，絕不混色；`--coverage` 0.45）、遲滯、保留眼睛的孤立像素清理、二元 alpha，以及顏色取自 sprite 的 1 px 外框（`--outline auto`，或 `#RRGGBB`、`selective`、`dark`、`none`）。下一個動作用 `--palette` 重用第一個動作的 `palette.json`（同樣的顏色、同樣的外框）。不鎖色。`sprite_set.py plan --finish hibit` 會做完這一切（80 px、12 fps）。同一遊戲的 plate 和 pixelfx FX：generate2dsprite 的 `references/hibit.md`。
- **Pixel looks（只在要求時）：** generate2dsprite `pixel_look.py` 做的 1x sprite 不經過 register_clip 或 finish_frames。
    - 待機：`python "<skill-dir>/scripts/pixel_motion.py" breath --sprite <sprite.png> --name <clip> --output-dir <new>`（不用影片：用 sprite 本身，加上上半身低一格的 sprite）。
    - 其他動作：`pixel_motion.py prepare --sprite <sprite.png> --action attack --facing right --subject "..." --extra "..." --output-dir <job>`（sprite 以整數倍放大、以腳為 root，prompt 要求模型保留像素；會伸展出去的動作會自動在上方留出半個 sprite 高的空間），用 `<job>/prompt.txt` 和 `<job>/input.png` 經 route_media.py 做影片，`pixel_motion.py frames --clip <mp4> --job <job> --output-dir <frames>`（每格回到 sprite 自己的格線和調色盤；看 `frames-sheet.png`），再 `pixel_motion.py finish --frames-dir <frames> --name <clip> --output-dir <new>`（一個循環、一個動作或指定畫格；待機循環至少一秒並鎖定身體；動作的畫格會避開切壞和模糊的格，並在最接近站姿處結束；鎖頭；輸出 nearest 取樣的 `animation.json` package）。
    - 影片會把攻擊最快的瞬間撕裂：`frames` 會標記（`torn`），`finish` 在動作組旁寫出 `again.json`，generate2dsprite 的 `key_poses.py ask` 和 `read` 只重畫那幾張，`finish --again <painted>` 再放回原位。
    - 橫越畫面的走路從側視圖做，先讀：`pixel_motion.py measure --frames-dir <frames> --output-dir <new>` 給出落腳點、步幅、地面速度和該取的畫格，並產生 `legs.png` 供檢視。
    - 朝向或背向觀眾的走路（俯視地圖的上下）從正面或背面做：`prepare --action walk --facing front|back` 會用正面或背面的走路描述（膝蓋輪流抬起、腳在髖部下方、手臂收緊），`measure` 從哪隻腳抬起讀步伐，`finish` 自動挑這種步伐，時間平均並鎖頭和身體；沒有影片時，`pixel_motion.py walk4 --sprite <front sprite> --step <step pose> --name <clip> --output-dir <new>` 從一個跨步姿勢做出經典四拍（pixel_look 的 `ask-pose`、`pose`）。
    - `pixel_motion.py poses --from run=<set> ...` 把完成的動作組以一個 `poses.json` 交給 generate2dmap 的關卡。完整路線：generate2dsprite 的 `references/pixel-looks.md`。
- **鎖色：** `--colour-lock <keyed master.png>` 在 OKLab 裡把每個設計色維持在母圖的顏色（只鎖彩度、保留亮度，不會色階斷裂），並隨時間平滑靜止像素；`colour_lock.py measure` 回報色相翻轉和區域分散度。
- **整組角色檢查：** `finish_frames.py lineup --sets <finished dirs> --out <lineup.png>`。角色類型來自 `--role` 或 `ROLE=DIR`；預設規則是 hero:1.0、mob:<=1.0、boss:~2.0、spirit:~1.0（依面積）。看 x1/x3 sheet；規則失敗會寫報告並 exit 4。
- **檢視：** 看 `review-contact.png`，並讀 JSON 行裡的 `qa`（`flipsPerPair`、`specksRemoved`、`alphaBinary`）。狀態會維持 `needs-visual-review`。
- **打包：** `engine_export.py package --clean-dir <fin>/frames --source-size W,H --source-anchor X,Y`，W,H 和 X,Y 取自 `finish.json` 的 `size` 和 `anchor`。不要傳 `--registration`；pixel 和 hibit 成品加 `--pixel-art --sampling nearest`。打包後才做的審查：`engine_export.py review --package <dir> --review <verdict.json>`（不重新編碼）。

#### 動作和幾何規則

- 一段影片一個動作。位移、命中時間、傷害和狀態變化由遊戲負責。
- 每段影片一個固定變換；絕不依每格自己的 alpha 外框裁切或縮放（會讓尺寸忽大忽小，也會把騰空的腳釘在地上）。絕不把靜態圖的 alpha 凍結套在會動的 RGB 上。
- 同一角色的所有動作共用一個身高，取自母圖的靜止姿勢；絕不放大已完成的 sprite。
- 用 `gait_loop.py select` 選循環，絕不只憑肉眼，選完再用眼睛確認。走路絕不來回播放；攻擊絕不用倒放收招；依 impact 和 hold 重新計時。走路要附上步頻和步幅。
- 去背的宣稱要引用 matte 報告的數字，並維持 `needs-visual-review`。`--matte binary --despill-mode off` 可重現 cfed170 版的去背器。

#### Runtime 和驗收

- 驗收順序：打包、驗證、`validate_animation.py`。交付 `animation.json`（3.0，保留所有 2.0 的 key；整毫秒的 `durationsMs`、精確的 `fpsRational`）、QA、poster、PNG 備援和要求的傳輸格式。幾何維持來源單位（`sourceSize`、`sourceAnchor`、`sourceRect`）。
- Packed H.264 左邊存 RGB、右邊存 alpha，它不是透明的 MP4。要畫合成器的 `lease.drawable`（[packed-alpha-runtime.js](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/video2dsprite/references/packed-alpha-runtime.js)，底層是 `references/runtime/packed-alpha-webgl.mjs`）；有解碼完成的畫格之前先顯示 poster。依距離推進的走路、hit-stop 和轉場：`references/runtime/forge-runtime.mjs`。
- 以遊戲比例檢視：臉和輪廓的穩定度、接觸、亮底和暗底上移動中的 alpha 邊緣、循環接縫、可讀性。宣稱 alpha 或幀率之前，先在真的 iPhone 上確認播放；取代 sheet 之前，先比較檔案大小和解碼成本。

資料格式：`references/schemas/video.schema.json`。

### generate2dmap：地圖與場景

**description（觸發說明）**：規劃並製作 2D 遊戲地圖和場景：俯視和橫向卷軸關卡、tilemap、道具包、視差背景、HD-2D plate；有風、水和燈光的俯視活地圖、有真實深度的側視場景，以及打光舞台上的 HD-2D 戰鬥（圖片、影片、可玩頁面）；附碰撞和可達性檢查、環境動態、可玩的 HTML 預覽，並匯出到 Tiled、Godot 4 或 LDtk。地圖美術（地形、tile、道具、plate、視差層）預設用圖像生成，經由 generate2dmedia 的 route_media.py（有 key 走 API，否則走本機 Codex、Antigravity 或 Grok CLI）；地圖資料（版面、碰撞、出口、出生點）以資料寫成。適用於任何地圖、關卡、房間、場景、背景、地形或道具組需求。不適用於角色、生物、物品或 FX（generate2dsprite）、角色動畫（video2dsprite）、程式碼繪製的 tile 或地圖（codeart2d，要求時才用），或單純呼叫圖像／影片 API（generate2dmedia）。

依遊戲的美術、鏡頭、渲染器和資料慣例，做出需求所需的最小場景包。背景圖不需要遊戲系統；可玩的地圖除了畫面，還需要明確的幾何和資料。

#### 什麼時候用

- 可玩的地圖、關卡、房間組、tilemap、地形或道具組，含碰撞和出口。
- 視差背景、戰鬥／標題／劇情背景，或有燈光和動態的 HD-2D plate。
- 像角色扮演遊戲那樣的 HD-2D 戰鬥或場景：真實光線下的手繪像素人物，形式是圖片、影片，或在瀏覽器裡玩的戰鬥（[hd2d-battle.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/hd2d-battle.md)）。
- 能在瀏覽器裡跑過去的豐富橫向卷軸關卡：有真實深度的手繪立面、燈、天氣、水（[side-view.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/side-view.md)）。
- 像角色扮演遊戲那樣、能在瀏覽器裡走動的俯視活地圖：會讓開的草、水、日夜（[top-down.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/top-down.md)）。
- 地圖資料需要驗證、預覽或匯出到 Tiled、Godot 或 LDtk。

#### 什麼時候不要用

- 角色、物品和攻擊 FX：[generate2dsprite](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/SKILL.md)。從影片做角色動作：[video2dsprite](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/video2dsprite/SKILL.md)。
- 使用者要求的程式碼繪製 tile、版面或視差：[codeart2d](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/codeart2d/SKILL.md)。只是要呼叫 API 或 CLI：[generate2dmedia](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmedia/SKILL.md)。

#### 能力檢查（每個 session 一次）

執行 `python "<skill-dir>/../generate2dmedia/scripts/forge_doctor.py" --host-tools <tools> --save <output>/doctor.json`，`<tools>` 填你自己工具清單裡的媒體工具（`image_gen`、`image_edit`、`image_to_video`），沒有就填 `none`。輸出的 `ROUTES` 區塊會列出哪些 API key 已設定（只說有或沒有）、本機 CLI 是否就緒，以及最後決定的順序。如果 `encoding.stdout` 失敗，設 `PYTHONUTF8=1`。

#### 美術來源

地圖美術預設用圖像生成：地形和 tile sheet、道具組、HD-2D plate、手繪背景和視差層。地圖資料（版面、碰撞、出口、出生點）是你撰寫並驗證的資料，不是美術。記錄每個素材的 `art_source`（`api`、`host_image`、`existing`，或要求時才用的 `code`），並在回覆裡說明路由。使用者明確指定的路由優先。

1. **API**，有設定 key 時使用：OpenAI（`OPENAI_API_KEY`）、Google Gemini（`GEMINI_API_KEY`）、xAI（`XAI_API_KEY`）、BytePlus Seedream（`ARK_API_KEY`）或 fal.ai（`FAL_KEY`），key 放在環境變數或使用者設定檔（[route-media.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmedia/references/route-media.md)）。設定了 key 就等於擁有者同意，所以不會逐次詢問。
2. **本機**：你自己有圖像工具就用自己的（Codex 的 `image_gen`、Grok 的原生工具），否則依序用使用者已登入的 Codex CLI、Antigravity CLI、Grok CLI。
3. **codeart2d**（autotile、版面、風格化視差、環境循環）只在使用者明確要求程式碼繪圖，或 `route_media.py` 印出 `no-route`（exit 3）時使用，並要說明「程式碼繪製，沒有用圖像模型」。

每張圖都走同一個指令：`python "<skill-dir>/../generate2dmedia/scripts/route_media.py" image --prompt-file <txt> --reference <png> --size 1536x1024 --out-dir <new>`；plate 上有遮罩的動態用 `route_media.py video`。兩者都印一行 JSON，含 `route`、`artifact`、`sha256` 和 `estimateUsd`。使用者提供的現成美術隨時歡迎。沒有發生的生成絕不能說有；保留 prompt 和約定內容，缺少能力時要回報。

#### 各 host 注意事項

- **Codex：** `image_gen` 是你自己的圖像工具；沒有設定 key 時就用它，並用 `view_image` 看結果。這個 session 做出來但不在專案裡的圖：`python "<skill-dir>/../generate2dmedia/scripts/cli_media.py" adopt --codex-thread <thread-id> --output-dir <new>`。codeart2d 和 generate2dmedia 只能明確呼叫：本 skill 轉過去時，打開它們的 SKILL.md。
- **Claude Code：** 沒有內建圖像生成器，由 `route_media.py` 走 API 或本機 CLI。你做的每張 PNG 都要用 Read 看過（除錯疊圖、預覽）；用 Bash 跑工具；`<skill-dir>` 是 `${CLAUDE_SKILL_DIR}`。
- **Grok：** 它的原生圖像和影片工具就是你自己的工具，照它們真正的 schema 用。

#### 指令

每個工具都從使用者的專案根目錄以一行執行：`python "<skill-dir>/scripts/<tool>.py" ...`。`<skill-dir>` 是這個 skill 的資料夾，兄弟 skill 在旁邊（`<skill-dir>/../codeart2d`）。輸入和輸出都留在專案內。每個工具都寫到新的 `--output-dir`（或新的 `--output` 檔）：已存在就拒絕，先在旁邊暫存，檢查過才發佈（`--strict-qc`／`--strict` 失敗時什麼都不發佈）。成功印一行 JSON；錯誤印 `error: ...` 並 exit 1（不會發佈任何可用的東西）；用法錯誤 exit 2；為了檢視而發佈但 QA 狀態是 `fail` 的結果 exit 4。需要 Python 3.10+、numpy 和 Pillow（建議裝 scipy）；場景動態要 ffmpeg 5.1+；瀏覽器 runtime 要 node。`--help` 列出所有旗標。host 可以用 `python "<skill-dir>/scripts/forge_index.py" scan <dir>` 列出這些 skill 在某個資料夾下做過的所有東西（一行 `forge.asset_index.v1` JSON：母圖、sprite 組（每個動作選中和接受的 take，以及僅限選中 take 的 package 和審查狀態）、FX、plate、地圖；格式見 `references/schemas/host.schema.json`）。

#### 先規劃再畫

記錄：視窗和邏輯解析度、世界範圍、原點、鏡頭和縮放、角色比例和佔地、路線、地標、互動、出口和繪製順序。來源像素不是世界單位：量測回傳的尺寸，宣告統一比例和錨點。依行為選模式（[map-strategies.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/map-strategies.md)；各類型遊戲的起始值見 [map-presets.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/map-presets.md)）：

- `scene_mode`：手工設計的區域、城鎮或競技場；地形加道具加明確幾何。
- `tile_mode`／`grid_mode`：重複或可編輯的地形或格子規則；tile 加圖層資料。
- `room_chunk_mode`：用共用素材組做的相連房間，有門的接口。
- `side_scroll_mode`：側視場景，或有移動幾何的可玩平台關卡。
- `baked_scene_mode`：完整的戰鬥、標題或劇情畫面，可選熱區或有限動態。

**要有自己的樣子。** 每個手繪場景（俯視地圖、橫向卷軸關卡、舞台上的戰鬥，不論什麼模式），地點、材質、光線和畫法都屬於使用者；使用者沒說的部分用抽籤決定，不要用你想到的第一個點子。畫第一張之前，先拿這個遊戲的同一個地點，給使用者看三或四種差異很大的畫法（[own-look.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/own-look.md)，`scene_words.py draw`、`manners`、`lay`），而且不要從指南或範例裡拿任何關於風格的句子、顏色或數字。已經有風格的專案就保持原樣。

只有互動、深度、重用、編輯或動態需要時才拆分物件。像素美術需要刻意規劃的邏輯像素和 nearest 縮放；HD-2D 是像素角色搭配手繪 plate 和光線。

#### 流程

先粗排動線，再做美術和素材組、擺放、驗證資料、預覽，最後匯出。可玩的地圖是一份 `map_bundle.v2`（[layered-map-contract.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/layered-map-contract.md)）。

| 需求 | 做法 |
|---|---|
| 從 sheet 取道具 | `extract_prop_pack.py --input <sheet> --rows R --cols C --labels a,b --output-dir <new>`（`--grid-rounding nearest`、`--auto-boxes`、`--boxes-file <json> --keep-canvas`、`--world-scale 3/8`、`--suggest-footprint ellipse`）；依 `anchor_px` 擺放（[prop-pack-contract.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/prop-pack-contract.md)） |
| 畫成像素美術的像素道具 | `snap_prop_sheet.py --input <sheet> --rows R --cols C --labels a,b --output-dir <new>` 依圖自己的格線讀取每個道具（讀錯時用 `--period-for LABEL=PX`；看 `contact-x4.png`），再 `extract_prop_pack.py --input <snap>/sheet.png --boxes-file <snap>/boxes.json --component-mode all --min-component-area 1 --component-padding 0`（[prop-pack-contract.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/prop-pack-contract.md#pixel-props-drawn-on-a-grid-and-read-back)）；像素地面：[map-strategies.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/map-strategies.md#pixel-ground-swatches) |
| 地形填充、疊層、等角或六角、Wang 列 | `extract_terrain_tiles.py --strict-qc`（`--layer overlay`、`--shape iso-diamond`、`--wang NAME=A/B:MASKS`；`--edge-policy seamless` 只用於本來就要能拼接的美術） |
| 平台頂蓋和中段 | `extract_platform_strip.py --strict-qc`（[side-scroll-scenes.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/side-scroll-scenes.md)） |
| 程式碼繪製的 autotile，要求時才用 | codeart2d `autotile_build.py`（接縫已證明的 tileset manifest），再用匯出工具 |
| 程式碼繪製的可玩地圖，要求時才用 | codeart2d `layout_build.py`（寫出 map_bundle.v2），再 `map_nav.py check` 和匯出工具 |
| 繪製順序、接觸錨點、擺放稽核 | `compose_layered_preview.py --base <png> --placements <json> --output <png> --report <json>`；搭配 `--bundle <map_bundle.json> --debug-overlay --audit-out <json>`，兩者都要看 |
| 驗證可玩地圖 | `map_bundle.py validate --bundle <b>`（`map_bundle.py hash` 填 sha256），再 `map_nav.py check --bundle <b> --output-dir <new>`（每個相鄰地圖用 `--link`）；檢視 `nav-debug.png`；`map_nav.py query` 測試單一位置或移動 |
| 走過地圖、檢查每條路線 | `build_scene_preview.py --bundle <b> --output-dir <new> --verify`；附上 `scene-snapshot.json`（[scene-preview.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/scene-preview.md)） |
| 匯出 | `export_tiled.py export --bundle <b> --output-dir <new>`（Phaser 用 `--embedded-variant`）；`export_godot.py --bundle <b> --output-dir <new>`；`export_ldtk.py --bundle <b> --output-dir <new>`（[engine-maps.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/engine-maps.md)） |
| 房間區塊；橫向卷軸文法 | `validate_chunks.py --chunks <json> --output-dir <new>`；`validate_layout.py --layout <json> --output-dir <new>` |
| 視差 | `validate_parallax.py --spec <plan> --report <qa.json>`（宣告 `camera.pivot` 和你要出貨的 `aspects`）；要求時的程式碼繪製圖層：codeart2d `parallax_build.py`（[parallax-backgrounds.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/parallax-backgrounds.md)） |
| 讓畫配合遊戲尺寸或地板 | `conform_background.py conform --mode cover` 或 `--mode ground-fit`；主體在各種螢幕比例下的檢查：`conform_background.py validate-crops` |
| Hi-bit 像素 plate（搭配 hibit sprite） | 背景畫成平塗無線（絕不向模型要「pixel art」），再 `hibit_plate.py plate --input <painting> --output-dir <new>`：480x270（x4 = 1920x1080）、14 色、多數決縮小、孤立像素清理、一次 3x3 剪紙處理、`palette.json` 和 `shade-maps.json`；`--palette` 讓同一遊戲的 plate 共用調色盤。以整數倍 nearest 繪製 |
| 這類場景的繪畫 prompt | `scene_words.py ask --plan <json> --output-dir <new>`：視角、底色、均勻光線和格線已替你寫好，`manner` 和 `shows` 由你寫；已完成的畫會略過，必須與其他畫搭配的會等它們先完成 |
| 可在瀏覽器裡走動的俯視活地圖 | [top-down.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/top-down.md)：一個地圖檔；`top_down.py plan`（計畫和每張畫的 prompt）、`things`、`ground`、`pack`（指出沒人到得了的地方）、`build`、`play`（走到每個地點）、`film`；`bundle` 把同一張地圖交給 `map_bundle.py` 和匯出工具；你的遊戲從 `assets/top-page/example-walk.js` 開始 |
| 真實光線下的 HD-2D 戰鬥或場景（Blender，免費） | [hd2d-battle.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/hd2d-battle.md) 是完整路線，含需要使用者停下來確認的點。先 `hd2d_stage.py blender`；把畫轉成真正的格子：`hd2d_pictures.py --plan <json> --output-dir <new>`；你自己的舞台腳本用 `hd2d_stage.py render`、`check`、`film`（[hd2d-stage.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/hd2d-stage.md)）；人物：generate2dsprite `battle-figures.md` |
| 同一場戰鬥，在瀏覽器裡玩 | [hd2d-game.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/hd2d-game.md)：`hd2d_page.py layers` 和 `figures`（Blender）、`hd2d_boards.py words`、`hd2d_page.py sounds`，你的戰鬥從 `assets/hd2d-page/example-fight.js` 開始，再 `build`、`play`（會自己玩並指出哪裡有問題）、`film` |
| 有真實深度和光線、可在瀏覽器裡玩的橫向卷軸關卡（Blender，免費） | [side-view.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/side-view.md)：一個關卡檔；`side_view.py ask`（為畫的深度和光照圖寫 prompt）、`cut`、`bake`（Blender）、`pack`、`build`、`play`（跑完全程並指出問題）、`film`；你的遊戲從 `assets/side-page/example-walk.js` 開始 |
| HD-2D plate（一張平面畫，不用 Blender） | [hd2d-plates.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/hd2d-plates.md)：規劃 `stage.json`、`scene_layout_guide.py`，附上 `guide.png` 生成，再 `validate_stage.py --stage <json> --output-dir <new>`；每張 `layout-*.png` 都要看 |
| 燈光、陰影、氛圍 | [hd2d-presentation.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/hd2d-presentation.md)：`extract_scene_lights.py extract --stage <json>`，再整理 `lights.json` |
| plate 的夜晚、點燈或損壞版本 | `edit_locality_check.py --before <master> --after <variant> --stage <json> --edit-box <box>`；失敗就重新生成 |
| 靜態 plate 上的水、火、霧或布 | [background-scenes.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/background-scenes.md)：`build_motion_mask.py --envelope-from <clip>`、`scene_motion.py build`，再對解碼後的檔案跑 `scene_motion.py qa`；要求時的程式碼漣漪或光暈：codeart2d `ambient_bake.py` |
| 整個畫面的場景循環 | generate2dsprite `assemble_frames.py`（`--static-regions`、`--loop-overlap K --ambient`） |
| 網頁遊戲裡的碰撞和路徑 | `references/runtime/map-runtime.mjs`（規則和 `map_nav.py` 相同） |

#### 驗收

- 可玩的地圖要 `map_bundle.py validate` 和 `map_nav.py check` 都通過，而且 `build_scene_preview.py` 的路線檢查對每條路線都是 `ok: true`，才算驗收。map_nav 證明的是資料上的可達性，不保證碰撞和畫面相符。`top_down.py` 或 `side_view.py` 的頁面則由它們自己的 `play` 走過：每個地點都到得了、不會掉落、沒有缺東西。
- 用代表性角色以遊戲比例合成檢視；檢查出生點空間、碰撞體與樹冠、傳送門雙向抵達、接合處、重複接縫和鏡頭覆蓋範圍。
- 使用 plate 時，舞台最好的狀態就是 `needs-visual-review`。說循環無縫之前，要引用 `scene_motion.py qa` 的數字（解碼後接縫、畫格數、fps、keyint、位元組）。
- 原生 alpha 必須保住紫色；RGB 棋盤格不是透明。宣稱手機效能前要在裝置上測過。
- 交付原圖和 prompt 及其來源紀錄（路由、模型、`estimateUsd`）、執行期素材和資料、預覽、跑過的檢查，以及剩餘限制。
- 每份已發佈 QA 裡的每個 WARN 或 FAIL 都要逐字回報（id、數值、門檻、檔案）；只要有任何警告，就絕不能說「全部通過」。

#### 參考文件

[own-look.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/own-look.md)（每個手繪場景都先看這份）、[map-strategies.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/map-strategies.md)、[map-presets.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/map-presets.md)、[layered-map-contract.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/layered-map-contract.md)、[prop-pack-contract.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/prop-pack-contract.md)、[side-scroll-scenes.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/side-scroll-scenes.md)、[parallax-backgrounds.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/parallax-backgrounds.md)、[background-scenes.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/background-scenes.md)、[hd2d-battle.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/hd2d-battle.md)（一整場戰鬥，逐步說明）、[hd2d-stage.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/hd2d-stage.md)（它的舞台、光線和影片）、[hd2d-game.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/hd2d-game.md)（可玩的頁面）、[side-view.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/side-view.md)（可跑過的打光關卡）、[top-down.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/top-down.md)（可走動的活地圖）、[hd2d-plates.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/hd2d-plates.md)、[hd2d-presentation.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/hd2d-presentation.md)、[scene-preview.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/scene-preview.md)、[engine-maps.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/references/engine-maps.md)；資料格式見 `references/schemas/map.schema.json`。

### generate2dmedia：生成路由與花費

**description（觸發說明）**：Forge 各 skill 的美術路由層。生成圖片或 image-to-video 影片只有 route_media.py 這一個指令：有設定 key 的供應商走付費 API（OpenAI、Google Gemini、xAI、BytePlus ModelArk、fal.ai；設定了 key 就等於擁有者同意），否則走使用者自己登入的 Codex、Antigravity 或 Grok CLI；印出一行 JSON，含路由、產物、sha256 和費用估計；沒有路由時回答 no-route（這時 codeart2d 是最後手段）。也包含能力檢查（forge_doctor）、API key 設定、花費帳本、續跑和 Codex 圖片收編。適用於 Forge skill 把生成工作送過來、做能力檢查，或使用者詢問 key、路由或花費時。不適用於 sprite、影片畫格或地圖的規劃、處理或 QA（generate2dsprite、video2dsprite、generate2dmap），也不適用於程式碼繪圖（codeart2d）。

這是路由層，只產生原始媒體；事前的規劃和事後的檢查由發起的 skill 負責。

#### 什麼時候用

- 任何 Forge skill（或它的流程腳本）需要生成圖片、參考圖編輯或 image-to-video。
- 每個 session 一次，看這台機器有哪些路由可用（`forge_doctor.py`）。
- 使用者要設定 API key、指定路由，或詢問花費。

#### 什麼時候不要用

- 規劃、去背、對位或打包：[generate2dsprite](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/SKILL.md)、[video2dsprite](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/video2dsprite/SKILL.md)、[generate2dmap](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/SKILL.md)。
- 使用者要求的程式碼繪圖：[codeart2d](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/codeart2d/SKILL.md)。

#### 路由順序（擁有者 2026-10-06 的決定）

1. **API**，所有設定了 key 的供應商，依此順序（使用者的 `providers.order` 優先）。圖片：OpenAI（`gpt-image-2.5-sunburst`）、Google Gemini（`gemini-3.1-flash-image`；`--tier hero` 對主角母圖用 `gemini-3-pro-image`）、xAI（`grok-imagine-image-2.0`）、BytePlus ModelArk（Seedream 5.0）、fal.ai（參考圖編輯）。影片：xAI（`grok-imagine-video-1.5`；`--tier draft` 用 1.5 Lite）、BytePlus ModelArk（Seedance 2.0）、fal.ai（Kling v3、Veo 3.1、Luma、MiniMax、Wan、Vidu、LTX）。設定了 key 就等於擁有者同意：不逐次詢問。
2. **本機**：你自己有圖像工具就用（Codex 的 `image_gen`、Grok 的原生工具），否則用使用者已登入的 CLI：Codex (local CLI) 的 `image_gen` 並附上參考圖，接著 Antigravity (local CLI)（`agy` 和它的圖像生成器，參考圖以路徑指名；先打開 `agy` 一次完成登入），再來 Grok (local CLI) 的單次圖片或編輯；影片用 Grok (local CLI) 的 ACP 模式。已安裝的 CLI 直接使用；第一次成功執行會記下 VERIFIED 證明。
3. **codeart2d**，只在使用者明確要求程式碼繪圖，或 `route_media.py` 印出 `no-route`（exit 3）時使用。

一定要說出實際走的路由（「OpenAI API」「Google Gemini API」「xAI API」「BytePlus ModelArk API」「fal.ai API」「Codex (local CLI)」「Antigravity (local CLI)」「Grok (local CLI)」）。細節：[route-media.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmedia/references/route-media.md)。

#### 能力檢查（每個 session 一次）

執行 `python "<skill-dir>/scripts/forge_doctor.py" --host-tools <tools> --save <output>/doctor.json`，`<tools>` 填你自己工具清單裡的媒體工具（`image_gen`、`image_edit`、`image_to_video`），沒有就填 `none`。輸出的 `ROUTES` 區塊會列出哪些 API key 已設定（只說有或沒有，絕不顯示 key）、每個 CLI 在本機是否就緒，以及最後決定的順序（`routeOrder`）。如果 `encoding.stdout` 失敗，設 `PYTHONUTF8=1`。

#### 生成（`route_media.py`）

| 需求 | 指令 |
|---|---|
| 會走哪條路由 | `python "<skill-dir>/scripts/route_media.py" resolve --kind image`（或 `video`；`--references N`） |
| 一張圖，新圖或編輯 | `python "<skill-dir>/scripts/route_media.py" image --prompt-file <txt> --reference <png> --size 1024x1024 --out-dir <new>`（`--reference` 可重複，順序要和 prompt 提到的一致） |
| 讓核准的靜態圖動起來 | `python "<skill-dir>/scripts/route_media.py" video --prompt-file <txt> --reference <still.png> --last-frame <still.png> --duration 6 --resolution 720p --out-dir <new>` |
| 使用者指定的路由或模型 | 加 `--route api`、`local`、`openai`、`gemini`、`xai`、`byteplus`、`fal`、`fal:<endpoint-id>`、`codex-cli`、`antigravity-cli`、`grok-cli` 或 `grok-acp`；`--model <id>`、`--tier draft` 或 `hero`、`--provider-option [PROVIDER:]KEY=VALUE` |
| 先看計畫和估價 | 加 `--dry-run`（不使用 key，不送出也不寫入任何東西） |

成功會印一行 ASCII JSON 並 exit 0：`{"status":"ok","route":"api:openai","artifact":"<out-dir>/generated.png","sha256":...,"estimateUsd":...}`，再加上 `model`、`job`，影片另有 `lastFrameUsed`、`durationRequested` 和 `durationUsed`（長度會取模型能算的最接近值；Grok (local CLI) 只能做 6 或 10 秒，且無法固定最後一格），以及為了不支援 1:1 的模型把畫格補成 16:9 時的 `crop`。所有影片發佈時都沒有聲音。沒有路由時印 `{"status":"no-route","fallback":"codeart2d"}` 並 exit 3。失敗時印一行 `error: <route>: <code>: <message>` 並 exit 1。帳號無法服務請求的路由（沒額度、沒權限、沒登入）會把請求交給下一條路由；內容審查之類的拒絕則直接停止。prompt 自己寫進 UTF-8 檔案；本機路由的尺寸和所有指示都從 prompt 取得。

#### Key

每個供應商只讀自己的 key：`OPENAI_API_KEY`、`GOOGLE_API_KEY` 或 `GEMINI_API_KEY`（`GOOGLE_API_KEY` 優先）、`XAI_API_KEY`、`ARK_API_KEY`（BytePlus ModelArk）和 `FAL_KEY`（fal.ai），來源是環境變數或使用者設定檔，絕不從專案讀：Windows 是 `%APPDATA%\agent-sprite-forge\config.json`，其他系統是 `~/.config/agent-sprite-forge/config.json`（有設定時用 `$XDG_CONFIG_HOME`），格式為 `{"OPENAI_API_KEY": "...", "FAL_KEY": "..."}`，可選 `"models"` 和 `"providers": {"order": [...]}`。絕不印出、記錄、commit 或貼上 key，也絕不把 key 放進 prompt。Codex、Antigravity 或 Grok 的登入絕不當成 API key。Antigravity agent 的模型是 `FORGE_AGY_MODEL` 或 `"models": {"antigravity-cli": "<id>"}`（沒設就用 agy 自己的預設）。

#### 花費和帳本

每次呼叫，不論付費或本機，都是 `<project>/.forge/ledger.jsonl` 裡的一行，附上估價（沒有查證過的價格時 `estimateUsd` 是 null，要說「價格未知」）。預設沒有上限；使用者要求時，用 `--budget-usd`、`--max-calls`、`FORGE_MAX_PAID_REQUESTS` 和 `FORGE_SESSION_IMAGES`／`FORGE_SESSION_VIDEOS` 設定。`python "<skill-dir>/scripts/media_ledger.py" summary` 顯示花費；`media_ledger.py settle <id> --status ...` 結清結果不明的項目。

#### 較底層的工具

| 需求 | 指令 |
|---|---|
| 手動送一次 API 請求（沒加 `--execute` 就是 dry run） | `generate_media.py image` 或 `video`，加 `--provider`、`--model`、`--prompt-file`、`--out-dir`（[api-usage.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmedia/references/api-usage.md)） |
| 查詢或下載影片或 fal.ai 工作，不重複付費 | `generate_media.py resume --job <out>/job.json` |
| 手動跑一次本機 CLI | `cli_media.py image --route codex-cli --prompt-file <txt> --output-dir <new> --execute`（[cli-routes.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmedia/references/cli-routes.md)） |
| 本機執行逾時或中斷 | `cli_media.py resume --run <id>`，再加 `--adopt`（絕不重跑 CLI） |
| Codex 做了圖但不在專案裡 | `cli_media.py adopt --codex-thread <thread-id> --output-dir <new>` |
| 大量工作 | `generate_media.py batch` 或 `cli_media.py batch` |
| 事先驗證本機路由（可選） | `forge_doctor.py --verify-route <route> --execute`（用掉一次額度） |
| 列出 Forge 在某資料夾下做過的所有東西（給 host） | `forge_index.py scan <dir>`：一行 `forge.asset_index.v1` JSON（`references/schemas/host.schema.json`）；動作的 package 是選中 take 的，較早的是 `previousPackage` |

#### 各 host 注意事項

- **Codex：** `image_gen` 是你自己的工具：沒有設定 key 時就用它並收編結果（`cli_media.py adopt`）；腳本則經由 `route_media.py` 使用 Codex (local CLI)。這個 skill 在 Codex 裡只能明確呼叫。
- **Claude Code：** 沒有媒體工具；`route_media.py` 走 API 或本機 CLI。`<skill-dir>` 是 `${CLAUDE_SKILL_DIR}`；用 Read 看結果。
- **Grok：** 它的原生媒體工具就是你自己的工具；同一個 `grok` 執行檔對其他 host 來說就是「Grok (local CLI)」路由。每個 `grok` 子程序執行時，`HOME` 和 `USERPROFILE` 都指向 Forge 擁有的空資料夾（`%LOCALAPPDATA%\agent-sprite-forge\grok-home`；可用 `FORGE_GROK_ISOLATED_HOME` 覆寫），`GROK_HOME` 指向真正的 `~/.grok`，`GIT_CONFIG_GLOBAL` 指向真正的 `~/.gitconfig`，所以絕不會載入使用者的 Claude Code plugin、MCP server 或 skill。Agent 設定：[agent-profiles/README.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmedia/references/agent-profiles/README.md)。

#### 指令和輸出

每個工具都從使用者的專案根目錄以一行執行：`python "<skill-dir>/scripts/<tool>.py" ...`。輸出放到專案內新的 `--out-dir`。結果是原始媒體：交給發起的 skill 檢查身分、尺寸、alpha、動作和接縫。保留 prompt、輸入雜湊、job id 和結果雜湊；要求的模型和回傳的模型分開回報。供應商：[provider-survey.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmedia/references/provider-survey.md)（最後查證 2026-10-06，附停用日期）；能力：`references/capabilities.json`（`python "<skill-dir>/scripts/media_providers.py" list`）；價格：`references/prices.json`；資料格式：`references/schemas/media.schema.json`。

### codeart2d：程式碼繪圖

**description（觸發說明）**：只能明確呼叫的最後手段。不用圖像模型，直接用程式碼畫遊戲美術：用 PixelSpec 畫像素 sprite、用可攜式 SVG 畫平面向量道具、UI 和 icon、腳不滑動的骨架角色、附 JS runtime 的 FX、接縫已證明的 autotile、有碰撞的可玩俯視版面、風格化視差和 plate 環境動態；調色盤精確，附 QA 和檢視 sheet。只在使用者明確要求程式碼繪圖，或 generate2dmedia 的 route_media.py 找不到圖像或影片路由（no-route，exit 3）時使用。絕不是預設：角色、道具、地圖和 FX 都以圖像生成優先（generate2dsprite、generate2dmap、video2dsprite）。不適用於繪畫感、細節豐富或肖像類美術、HD-2D plate，或寫實的火、煙、水。一定要揭露成果是程式碼繪製。

你把美術寫成文字（PixelSpec JSON、可攜式 SVG、骨架、FX、材質、版面或視差規格），腳本負責渲染、檢查和打包。過程沒有圖像模型。它是一種正式宣告的美術來源（`art_source: "code"`），不是佔位圖。

#### 什麼時候用

- 使用者明確要求程式碼繪圖：PixelSpec 或 SVG sprite、用程式碼畫的調色盤變體、程式碼骨架、程式碼 FX、接縫已證明的 autotile 組、程式碼做的版面、風格化視差或環境循環。
- `route_media.py` 印出 `no-route`（exit 3）：沒有設定 API key，也沒有本機圖像或影片路由。要明說，並建議使用者加上 key 或 CLI。
- 協助圖像模型的姿勢和版面引導圖（輔助材料，不是最終美術）。

#### 什麼時候不要用

- 有圖像或影片路由、使用者也沒要求程式碼繪圖時的任何美術需求：由 [generate2dsprite](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dsprite/SKILL.md)、[generate2dmap](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/generate2dmap/SKILL.md) 或 [video2dsprite](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/video2dsprite/SKILL.md) 生成。
- 繪畫感、有機或高辨識度的美術、肖像、HD-2D plate 或有紋理的地形；寫實的火、煙或水。
- 絕不把有版權的角色描進規格裡。

#### 能力檢查（每個 session 一次）

執行 `python "<skill-dir>/../generate2dmedia/scripts/route_media.py" resolve --kind image`（或 `--kind video`）：它列出路由時，除非使用者要求程式碼繪圖，否則由圖像或影片 skill 接手。同資料夾的 `forge_doctor.py` 顯示完整狀況。如果 `encoding.stdout` 失敗，設 `PYTHONUTF8=1`。做 SVG 時，每台機器另外跑一次 `svg_render.py doctor --report <new.json>`。

#### 美術來源

這個 skill 是路由順序裡只能明確呼叫的最後手段：有 key 先走 API，再走本機圖像工具，最後才是程式碼繪圖，而且只在使用者要求或沒有路由時。絕不默默拿它取代生成的美術。畫之前，先看 [style-envelope.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/codeart2d/references/style-envelope.md) 了解程式碼繪圖擅長和不擅長什麼（表格講的是強項，不是路由順序），需求需要圖像模型時要告訴使用者。每個成果都要揭露：「程式碼繪製，沒有用圖像模型」（`codeart-meta.json` 會記錄 `"art_source": "code"`）；絕不當成圖像模型的產出。

#### 各 host 注意事項

- **Codex：** 這個 skill 只能明確呼叫；除非使用者要求程式碼繪圖，否則由 `image_gen` 和 `route_media.py` 做美術。用 `view_image` 看檢視 sheet。
- **Claude Code：** 只在被要求或 `no-route` 之後使用。回報前用 Read 看過每張 `preview-*.png` 和 `review/*.png`；用 Bash 跑工具；`<skill-dir>` 是 `${CLAUDE_SKILL_DIR}`。
- **Grok：** 跑同樣的 Python 工具；除非使用者要求程式碼繪圖，否則由它的原生圖像工具做美術。

#### 指令

每個工具都從使用者的專案根目錄以一行執行：`python "<skill-dir>/scripts/<tool>.py" ...`。`<skill-dir>` 是這個 skill 的資料夾，兄弟 skill 在旁邊（`--build-clips` 會呼叫 `<skill-dir>/../generate2dsprite/scripts/build_animation_clips.py`）。規格和輸出都留在專案內。每個工具都寫到新的 `--output-dir`：已存在就拒絕，只發佈完整的結果；加 `--strict-qc` 時檢查失敗就什麼都不發佈（exit 1）。成功印一行 JSON；錯誤印 `error: ...` 並 exit 1（不會發佈任何可用的東西）；用法錯誤 exit 2；為了檢視而發佈但 QA 狀態是 `fail` 的結果 exit 4。可以照抄的範例在 `examples/`。

相依套件：全部都要 numpy 和 Pillow；PixelSpec 渲染和 `pixel_qa.py` 只需要這兩個。SVG 還需要一個點陣化工具：resvg-py（`python -m pip install "resvg-py>=0.5,<0.6"`，建議）、PATH 上的 resvg-js CLI，或 Chrome/Edge（設 `CHROME_PATH`）（[rasterizers.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/codeart2d/references/rasterizers.md)）。絕不用 PyMuPDF、skia-python 或 cairosvg：它們會默默忽略 crispEdges、`<style>`、clipPath 或漸層。`fx_verify.mjs` 需要 node。

#### Hello sprite

1. 寫 `gem.pixelspec.json`（[pixelspec.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/codeart2d/references/pixelspec.md) 裡的「Hello sprite」區塊）。
2. `python "<skill-dir>/scripts/render_pixelspec.py" --spec gem.pixelspec.json --output-dir out/gem-v1 --preview-scale 8 --strict-qc`
3. 打開 `out/gem-v1/preview-x8.png`；畫格在 `out/gem-v1/<variant>/frames/`。
4. 告訴使用者這是程式碼繪製的（沒有圖像模型）。

#### 流程

| 需求 | 做法 |
|---|---|
| 有調色盤變體的像素角色、道具或 FX | PixelSpec（[pixelspec.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/codeart2d/references/pixelspec.md)），再 `render_pixelspec.py --spec <spec> --output-dir <new> --build-clips --strict-qc`；用 `pixel_qa.py` 檢視 |
| 平面向量角色、道具、UI 或 icon 組 | 帶調色盤 class 的可攜式 SVG（[svg-profile.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/codeart2d/references/svg-profile.md)），再 `svg_render.py render --svg <svg> --palette <palette.json> --output-dir <new> --zoom N` |
| 用 SVG 形狀畫清晰的像素美術 | `svg_render.py render --crisp --zoom N --strict-qc` |
| 渲染前檢查 SVG | `svg_render.py lint --svg <svg> --profile portable`（加 `--compile --palette <p>`） |
| 走路、待機或攻擊時腳不滑動的小角色 | 骨架 SVG 加一份 `rig_anim.v1` 檔（[rig-animation.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/codeart2d/references/rig-animation.md)），再 `rig_animate.py --rig <svg> --anim <json> --output-dir <new> --build-clips --strict-qc`；看 `review/*.png` |
| 揮砍、火花、衝擊環、命中閃光、塵土、投射物 | `fx.v1` 規格（[fx-language.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/codeart2d/references/fx-language.md)），再 `fx_build.py --spec <json> --output-dir <new> --build-clips --export-runtime`；像素遊戲用烘焙好的畫格，依遊戲時間觸發的 FX 用 `fx-runtime.mjs`（[fx-runtime-contract.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/codeart2d/references/fx-runtime-contract.md)） |
| 檢查 fx.v1 runtime | `node "<skill-dir>/scripts/fx_verify.mjs" <module.mjs> --report <file>` |
| 地形過渡、路接水、地面上的小徑、牆和平台邊 | 材質規格，再 `autotile_build.py --material-spec <json> --output-dir <new> --strict-qc`（Wang-16、三種材質、blob-47、斜角；[tiles-and-maps.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/codeart2d/references/tiles-and-maps.md)） |
| 把圖像工具做的紋理放進精確的 tile 遮罩 | `autotile_build.py --material-texture NAME=PATH --quantize-textures`（一張可循環的 tile） |
| 可玩的俯視地圖：路、道具、出口、碰撞、可達性 | `layout_build.py --spec <layout.json> --output-dir <new> --preview --strict-qc`（真正的 tile 用 `--tiles <tileset manifest>`）；打開 `debug.png`（[layouts-and-parallax.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/codeart2d/references/layouts-and-parallax.md)） |
| 風格化視差背景 | `parallax_build.py --spec <parallax.json> --output-dir <new> --validate --sweep-frames 49`；檢視 `sweep-sheet.png` |
| 靜態 plate 上的環境動態 | `ambient_bake.py --plate <png> --spec <effects.json> --output-dir <new> --preview --strict-qc`；用 generate2dmap 的 `scene_motion.py` 編碼 |
| 對任何像素畫格做 QA | `pixel_qa.py --input "<glob>" --palette <palette, spec or codeart-meta.json> --review <new.png> --onion --strict --report <new.json>` |

交接：片段交給 generate2dsprite 的 `export_engine.py`（絕不用 `generate2dsprite.py process`）；版面的 `map_bundle.v2` 交給 generate2dmap 的 `map_bundle.py validate`、`map_nav.py check` 和 `export_tiled.py`／`export_godot.py`／`export_ldtk.py`。

#### 規則

- SVG（可攜式 profile，由 lint 強制）：根元素的寬高等於整數 viewBox（1 單位 = 1 邏輯像素）；顏色用 `class="c-NAME"`；骨頭用 `transform="rotate(a cx cy)"` 旋轉；不可用 `<text>`、`<image>`、feTurbulence、feDisplacementMap 或 mix-blend-mode；像素美術再加 `shape-rendering="crispEdges"`，且不用漸層、遮罩、濾鏡或透明度。
- Tileset 發佈前要證明接縫：由 atlas 拼出來的 tile，會在這組允許的所有相鄰組合上，和獨立的整體渲染逐像素比較。沒有這個證明，`--strict-qc` 絕不會通過。
- 建立片段前，先收掉 FX 尾端的空白畫格；建構器會拒絕全透明畫格。
- 側視走跑循環：近腿和遠腿要有明顯明暗差（遠腿暗兩階以上，絕不要兩條看起來一樣的暗色），手臂或前腿要看得見（不要藏在圍巾、披風或包包下）。走跑片段的第 i 格和第 i+n/2 格輪廓相同時（IoU >= 0.95），`render_pixelspec.py` 會警告 `half_cycle_duplicates`；要修腿，或在檢視 sheet 確認步伐讀得出來後，才傳 `--allow-duplicate-half-cycle`。
- 對程式碼繪製的畫格（`art_source=code`）跑 generate2dsprite 的 `sheet_qc.py frames`：`identity_residual` 和 `torso_drift` 只供參考，因為頭和 root 在程式碼裡是固定的，要用眼睛判斷；`near_duplicates` 和 `leg_alternation` 則要當真。

#### 驗收

回報前以遊戲尺寸和 1x 看預覽和檢視 sheet（[style-envelope.md](https://github.com/0x0funky/agent-sprite-forge/blob/76e432ef1901038731ef4404508fe63ab9468342/skills/codeart2d/references/style-envelope.md) 有檢視循環）。引用 JSON 摘要裡的 QA 狀態和失敗的檢查。每份已發佈 QA 裡的每個 WARN 或 FAIL 都要逐字回報（id、數值、門檻、檔案）；只要有任何警告，就絕不能說「全部通過」。交付規格、渲染好的畫格或 tile、片段或 bundle、`codeart-meta.json` 和揭露聲明。資料格式：`references/schemas/codeart.schema.json`。

## 原文全文

以下五份原文取自 [`76e432e`](https://github.com/0x0funky/agent-sprite-forge/tree/76e432ef1901038731ef4404508fe63ab9468342)（v1.1.3），MIT License，Copyright 歸 0x0funky 所有。

??? note "原文（English，generate2dsprite/SKILL.md 全文）"

    ````markdown
    ---
    name: generate2dsprite
    description: Make game-ready 2D characters, creatures, bosses with parts that break off, props, icons and FX as master stills, sprite sheets or animation clips; things that turn and break; small figures in eight directions. Generate the art (image generation is the default, through generate2dmedia route_media.py - the API when a key is configured, else the local Codex, Antigravity or Grok CLI); approve one master still per character; then key, slice, register, scale, palette, QA and export frames for a game engine (Aseprite JSON, Godot SpriteFrames or Sprite3D). HD finish by default, pixel finish on request. Character animation is one image-to-video clip per action (video2dsprite), or key drawings by the image model without a clip; sheets are for FX, icons and props. Use for sprites, masters, sheets and packaging frames from any source. Not for maps, tiles or backgrounds (generate2dmap), video clips (video2dsprite), code-drawn art (codeart2d, only on request) or calling an image or video API by itself (generate2dmedia).
    ---

    # Generate 2D Sprite

    Make the smallest asset bundle the game needs, at its real display size, camera and style.
    Game logic (collision, damage, timing) stays independent of the art.

    ## Use when

    - A character, creature, prop, item, icon or FX is needed as a master still, a sheet or clips.
    - Frames already exist (generated, painted, code-drawn) and need clips, palettes or an engine export.

    ## Do not use when

    - Maps, tiles, terrain, parallax or scene plates: [generate2dmap](../generate2dmap/SKILL.md).
    - Animating a character by clips: approve one master here, then [video2dsprite](../video2dsprite/SKILL.md) makes one clip per action ([video-handoff.md](references/video-handoff.md)). A finished pixel sprite also moves here, without a clip ([painted-motion.md](references/painted-motion.md)).
    - Code-drawn art the user asked for: [codeart2d](../codeart2d/SKILL.md). Only an API or CLI call: [generate2dmedia](../generate2dmedia/SKILL.md).

    ## Capability check (once per session)

    Run `python "<skill-dir>/../generate2dmedia/scripts/forge_doctor.py" --host-tools <tools> --save <output>/doctor.json`, where `<tools>` lists the media tools in your own tool list (`image_gen`, `image_edit`, `image_to_video`) or `none`. Its `ROUTES` block shows which API keys are configured (yes or no), the local readiness and the resolved order. If `encoding.stdout` fails, set `PYTHONUTF8=1`.

    ## Art source

    Image generation is the default art source for characters, creatures, props, icons and FX. Record it as `art_source` (`api`, `host_image`, `existing`, or `code` only on request) and name the route in your reply. A route the user names explicitly wins.

    1. **API**, when a key is configured: OpenAI (`OPENAI_API_KEY`), Google Gemini (`GEMINI_API_KEY`), xAI (`XAI_API_KEY`), BytePlus Seedream (`ARK_API_KEY`) or fal.ai (`FAL_KEY`), in the environment or the user config file ([route-media.md](../generate2dmedia/references/route-media.md)). The configured key is the owner's consent, so there is no per-call question.
    2. **Local**: your own image tool (Codex `image_gen`, Grok's native tool) when you have one, otherwise the user's signed-in Codex CLI, then Antigravity CLI, then Grok CLI.
    3. **codeart2d** only when the user explicitly asks for code-drawn art, or when `route_media.py` prints `no-route` (exit 3). Then say "code-drawn, no image model".

    Hibit FX are the one exception: `fx_pixelfx.py check` sends them to pixelfx when the user has it installed (route A, third-party code-drawn FX, credited and disclosed), else to the image route (route B). See [hibit.md](references/hibit.md#4-fx-route-a-pixelfx-or-route-b-image-route).

    Every image that your own image tool does not paint goes through one command: `python "<skill-dir>/../generate2dmedia/scripts/route_media.py" image --prompt-file <txt> --reference <png> --size 1024x1024 --out-dir <new>`. It picks the route in that order and prints one JSON line with `route`, `artifact`, `sha256` and `estimateUsd`; `resolve --kind image` says which route would run. Existing art the user supplies is always welcome. Never claim a generation that did not happen; keep the prompt and contract and report a missing capability.

    - **Finish:** HD is the default: full colour, clean alpha, one registration and a premultiplied area downscale to the game height. The pixel finish (one shared palette, binary alpha, no dither) is an option when the user asks for pixel art; the hibit finish (flat lineless art from the model, then one character palette, a majority-vote downscale and an outline colour taken from the image) when they want the hi-bit look ([hibit.md](references/hibit.md)). For characters wanted as pixel art these finishes make the ruler of a pixel look (next point); as they are, they serve props, icons, FX and maps, and a character too large for a pixel look. Never prompt an image model for a logical pixel grid of your own; the pixel look comes from the finish, or from the tools that lay the squares under the painting and read them back (`pixel_look.py`, `painted_motion.py`, `eight_ways.py`, `solid_forms.py`): send their orders as they are.
    - **Pixel characters (pixel looks):** when the user wants the characters themselves as pixel art (pixel or hi-bit), `pixel_look.py` makes a real 1x master, and every pose, view and further character from it on its lattice so the build cannot change; video2dsprite `pixel_motion.py` makes the motion ([pixel-looks.md](references/pixel-looks.md)). Two ways in. **By size** (the default): `ask-redraw` and `redraw`: the approved master still is brought down to the planned height by the hibit finish (the hi-bit look, default) or the pixel finish (`--ruler pixel`, bolder pixel art), and an image model redraws that ruler cleanly beside it, so the height is the planned one and the design the accepted one. **By reference**, when the user gives a sprite or a style picture whose manner is to be followed: `ask-master` and `master` (the look comes from that picture, never from words; the size is what the picture had). Here a model is asked for pixels (as for pixel map props, generate2dmap [prop-pack-contract.md](../generate2dmap/references/prop-pack-contract.md#pixel-props-drawn-on-a-grid-and-read-back)), because the grid it draws is then measured and followed, never trusted. One 1536x1024 picture holds the ruler and the redraw: about 110 to 140 rows for a usual build, about 100 for a very wide one (`ask-redraw` lowers a ruler that does not fit and says so); a larger character takes the hibit finish.
    - **Characters:** approve one master still per character, then animate it with video2dsprite: one image-to-video clip per action, all from that master (`sprite_set.py`). Keep every action's body height from the master's rest pose.
    - **Pixel figures without a clip:** from the finished sprite and one sentence a drawing the image model paints the key drawings of a move and what lies between them (`painted_motion.py`, [painted-motion.md](references/painted-motion.md)). Take this way when there is no video model, when hands and weapons must not change, or on four legs; not when Grok is the only painter, then take a clip. With a painter and a video model both at hand, a hero's move can take its movement from a clip and every drawing from the painter (section 7 there). All of them end in the same kind of set, so one character can have moves of every kind.
    - **Small figures seen from above in up to eight directions** (`eight_ways.py`, [eight-directions.md](references/eight-directions.md)) and **things that turn, are lit from any side or break** (`solid_forms.py`, [turning-things.md](references/turning-things.md)): a plain form built by code, painted by the image model. They look more solid than a drawing: show one beside the game's other art before you make more.
    - **Plain sheets** are for FX, icons and props (and frames the user supplies), not for character animation.

    ## Master still (every character animation starts here)

    One approved master still per character, then one image-to-video clip per action from it ([video2dsprite](../video2dsprite/SKILL.md)), or its pixel sprite and [painted-motion.md](references/painted-motion.md). Wording: [prompt-rules.md](references/prompt-rules.md); commands, framing and `master.json`: [master-still.md](references/master-still.md).

    1. Spec (`--spec <json>` and/or flags): `--name`, `--subject`, `--identity` (long and precise), `--facing left|right|front|back`, `--class hero|mob|boss|prop`, `--finish hd|pixel|hibit` (HD default; pixel or hibit only when asked; hibit makes the still flat and lineless, the best source of a pixel character's ruler), `--identity-ref` (FIRST image, copied exactly), `--style-ref` (SECOND, optional and left out by default: an approved peer sprite a new character must match, style and framing only; a character's own concept crop as `--identity-ref` already carries a game's look), `--key` (default `#FF00FF`; green or blue for purple and pink designs).
    2. Generate: `python "<skill-dir>/scripts/master_still.py" generate --spec <json> --takes 3 --output-dir <new>`. Each take goes through generate2dmedia `route_media.py` (API key first, then the local daemon); `takes.png` shows them side by side. Exit 3 means no route: say so; codeart2d is the fallback ("code-drawn, no image model"). With the host's own image tool: run `master_still.py prompt` and attach the listed references in that order.
    3. Choose by looking: identity, facing, nothing touching an edge, no text.
    4. Fix a near-miss by edit, never by re-roll: `master_still.py edit --run <dir> --take N --change "<one change>" --output-dir <new>` (or `--master <dir>`).
    5. Approve: `master_still.py approve --run <dir> --take N --output-dir <new>` (a still from elsewhere: `--still <png> --route <what made it>`). It keys the still, crops it with a 6 px margin, LANCZOS-scales it to the class framing on 1024x1024 (hero 788 px tall, top margin 138 px) and writes `master.png` (opaque, pure key), `master_rgba.png` and `master.json` (`generate2dsprite.master.v1`).
    6. Motion steps read `master.json` (`identity_recap`, `facing`, `finish`, `class`, `framing`, `key`, `files`, `transform`, `route`) and never re-measure the still; every clip prompt starts with "The same <identity_recap>".

    Report the route from `master.json` `route`. A `FORGE_ROUTE_MEDIA_FAKE` warning means the image is not a real generation.

    ## Host notes

    - **Codex:** `image_gen` is your own image tool; with no configured key use it and look at results with `view_image`. An image this session made that is not in the project: `python "<skill-dir>/../generate2dmedia/scripts/cli_media.py" adopt --codex-thread <thread-id> --output-dir <new>`, then process `generated.png`. codeart2d and generate2dmedia are explicit-only: open their SKILL.md when this one routes there.
    - **Claude Code:** no built-in image generator: `route_media.py` takes the API or the local CLIs. Look at every PNG you make with Read; run tools with Bash; `<skill-dir>` is `${CLAUDE_SKILL_DIR}`.
    - **Grok:** its native image and video tools are your own tools; use their real schema. A move comes from its video tool, one clip an action, also for pixel figures ([pixel-looks.md](references/pixel-looks.md) section 5), not from painted key poses.

    ## Commands

    Run each tool as one line from the user's project root: `python "<skill-dir>/scripts/<tool>.py" ...`. `<skill-dir>` is this skill's folder; sibling skills sit beside it (`<skill-dir>/../video2dsprite`). Keep inputs and outputs inside the project. Every tool writes a new `--output-dir`: it refuses an existing one, stages beside it and publishes only after its checks (`--strict-qc` / `--strict` publish nothing on failure). Success prints one JSON line; errors print `error: ...` and exit 1 (nothing usable is published); usage errors exit 2; a result published for inspection with QA status `fail` exits 4. `master_still.py generate` and `edit` exit 4 when every take failed (the run folder is kept for diagnosis) and take `--progress-file <jsonl>` (or `FORGE_PROGRESS_FILE`): one JSON line per stage for a host, never on stdout. Needs Python 3.10+, numpy and Pillow (scipy recommended). `--help` lists every flag. A host lists everything the skills made under a folder with `python "<skill-dir>/scripts/forge_index.py" scan <dir>` (one `forge.asset_index.v1` JSON line: masters, sprite sets (each action's chosen and accepted take, and the package and review status of the chosen take only), FX, plates, maps; `references/schemas/host.schema.json`).

    ## Plan the asset

    Record identity and reference, camera and facing, style, game display size, finish (HD by default, pixel on request; pixel characters by a pixel look, each at its planned height: the game's display height times the share of the screen the character takes), action list and phases, loop or one-shot, motion envelope, shared root and output format. Keep one accepted master and one source-to-display scale per character; mobs are no taller than the hero unless planned. A grid is not smoothness: pose spacing, timing, the loop seam and ground contact matter more. Poses, NEAR/FAR legs and timing: [animation-planning.md](references/animation-planning.md).

    - Alpha: `native_alpha` keeps real transparency (a painted checkerboard is not alpha); `chroma_key` uses flat magenta only when the subject has none; `opaque` keeps whole images (`assemble_frames.py`).
    - Sampling: `lanczos` or a premultiplied area resize for generated art; `nearest` only for a verified pixel grid. A high-resolution pixel-like painting is not clean 32 px art.
    - A shared root is not a per-frame alpha-bbox bottom: keep intentional flight, jumps, bob and recoil.

    ## Generate (image routes)

    Write the prompt yourself ([prompt-rules.md](references/prompt-rules.md); grids, phases and presets in [action-recipes.md](references/action-recipes.md)). Attach references through `--reference` (or your tool's real image input); a path in prose is not a reference. Keep the accepted master in every generation and describe absolute phases, not chained edits; a fix is an edit of the approved still that names the only change. Generate one action family at a time and keep wide slashes, trails and projectiles out of the body sheet. Verify the actual route, model and returned size; never claim them from the prompt.

    ## Pipeline

    Sheets (FX, icons, props): `sheet_qc.py spill` on the raw sheet, then `generate2dsprite.py process`, then `sheet_qc.py frames`, then `scale_frames.py`, then `build_animation_clips.py`, then `export_engine.py`. Character actions come back from video2dsprite as packaged clips.

    | Need | Route |
    |---|---|
    | Plan a sheet for an image tool (aspect, grid, guide, prompt) | `plan_guide.py --frames N --cycle run --output-dir <new>`; attach `guide.png`, paste `prompt.txt`. Fixed scale and feet line: `make_anchor_layout.py`; empty safe frame: `make_layout_guide.py` |
    | Check a raw sheet before slicing | `sheet_qc.py spill --input <sheet> --rows R --cols C --output-dir <new>`; crossing parts mean regenerate with more margin or slice by ownership, never a largest-component filter |
    | Key, slice and register a sheet | `generate2dsprite.py process --input <sheet> --target asset --mode <mode> --rows R --cols C --output-dir <new> --strict-qc` (geometry v2; [processing.md](references/processing.md)) |
    | Pixel art drawn at M source px per art px | `process --resampler nearest --logical-pixel M --pixel-scale N` (whole scales only) |
    | Jumps, bob or recoil on one registration point | `process --scale-strategy registered` (or `--anchor-px X,Y`) |
    | One character's scale across actions | `process --write-scale-profile <p.json>` on the grounded reference, then `--scale-profile <p.json> --max-profile-scale-drift 0.08` |
    | Canvas does not divide into the grid; other row order | `process --grid-rounding nearest` or `--pad-to-grid`; `--direction-order down,up,left,right` ([modes.md](references/modes.md)) |
    | Identity, NEAR/FAR alternation, drift, baselines | `sheet_qc.py frames --sheet <sheet> --rows R --cols C --cycle run --output-dir <new>`; a duplicated half-cycle means regenerate the second half. On code-drawn frames (`art_source=code`) `identity_residual` and `torso_drift` are advisory |
    | Game size on one canvas and root, never clamped | `scale_frames.py --frames <pngs> --root-lock torso-x --row-baseline --emit-clips --ticks N --output-dir <new>`; later actions add `--profile <first>/scale-frames.json --action-padding L,T,R,B` |
    | Clips with timing, events, transitions | `build_animation_clips.py --manifest clips.json --output-dir <new>`; read the lints and `review/` ([frames-and-clips.md](references/frames-and-clips.md)) |
    | Whole frames or a scene loop (no keying) | `assemble_frames.py` (`--key chroma`, `--slice ownership`; `--loop-overlap K --ambient` for ambient loops only) |
    | Shared palette, locks, variants, flicker (pixel finish) | `palette_tool.py build`, `apply`, `lock`, `quantize-seq`, `variants`, `luts`; strict logical grid: `pixel_reduce.py` ([palette-and-pixels.md](references/palette-and-pixels.md)) |
    | A character as a real pixel sprite (a pixel look) | By size: `pixel_look.py ask-redraw --design <approved master folder> --height <rows>` (`--ruler hibit` or `pixel`; `--line #rrggbb` for one outline colour across a cast; the rulers of a cast can be put on one ground line with `lineup` before anything is generated), the image route, `pixel_look.py redraw`. By reference: `pixel_look.py ask-master`, the image route, `pixel_look.py master` (the user accepts the manner, then the master). Then every further character beside that master with `ask-cast` and `cast`; a weapon or a pose with `ask-pose` and `pose`, a side or back view with `ask-view` and `view` (both made from the master, never as pictures of their own); `lineup` before any motion is shown; motion with video2dsprite `pixel_motion.py`, the frames a strike's clip tears painted again with `key_poses.py` ([pixel-looks.md](references/pixel-looks.md)) |
    | A large battle figure (about 90 rows and more) that really moves; a boss whose parts break off | [battle-figures.md](references/battle-figures.md): `key_poses.py design`, then `sheet`, `ask`, `read`, `sway` (poses from a clip, each painted again); `breakable_parts.py ask`, `read`, `states`; single cells by hand: `pixel_edit.py show`, `apply` |
    | A pixel figure seen from the side moves without a clip: a blow, a leap, a guard, a walk; two legs or four | `painted_motion.py ask`, the image route, `read` for every sheet, then `check`, `join`, `hands` ([painted-motion.md](references/painted-motion.md)) |
    | A small figure on a map, four to eight directions, lit by a lamp | `eight_ways.py show`, `ask`, the image route, `read`, `join`; generate2dmap `top_down.py` takes the set as it is ([eight-directions.md](references/eight-directions.md)) |
    | A thing that turns, is lit from any side or breaks into pieces | `solid_forms.py show`, `ask`, the image route, `read`, then `turn`, `slices`, `break` or `page` ([turning-things.md](references/turning-things.md)) |
    | Engine export | `export_engine.py --clips <animation-clips.json> --target all --output-dir <new>`; Sprite3D: `--target godot-sprite3d --world-height <units>` ([engine-export.md](references/engine-export.md)) |
    | Play clips in a game (gait, hit-stop, transitions) | [runtime-integration.md](references/runtime-integration.md) |
    | Code-drawn sprites, rigs or FX, only on request | codeart2d `render_pixelspec.py`, `rig_animate.py` or `fx_build.py` with `--build-clips` (never `process`), then `export_engine.py`; disclose them as code-drawn |
    | FX for a hibit game | `fx_pixelfx.py check` picks the route (a route the user names wins). A, pixelfx installed (recommended): `fx_pixelfx.py render --pixelfx <checkout> --id <effect> --ramp ... --snap <palette.json>`, [pixelfx](https://github.com/patch-gg/pixelfx) by Patch (MIT, a separate project the user clones), ship `CREDITS.txt` and disclose as code-drawn by pixelfx. B, otherwise: a 2x2 FX sheet from the image route, `process --scale-strategy registered --cell-size 512`, then `hibit_fx.py pixelize --palette <palette.json>` ([hibit.md](references/hibit.md)) |

    ## Acceptance

    - Review at game size: silhouette and identity, contact and flight, loop seam or one-shot recovery, alpha over light and dark, extremities, scale across actions, root and collider.
    - Quote numbers for quality claims: `pipeline-meta.json` `matte.qa` (a `key_ring_spill` warning: add `--despill-radius 1` or `--key-quality soft`), `sheet-qc.json`, the clip builder's lints. Numeric QC finds symptoms; it never approves anatomy or motion.
    - Report every WARN or FAIL check verbatim (id, value, threshold, files) from each published QA envelope; never say "all checks passed" when any published envelope has a warn.
    - Deliver accepted source art, runtime frames or clips, preview, prompt and provenance (route, model, `estimateUsd`), QA and remaining limits. Keep the last accepted bundle when revising.

    ## References

    [processing.md](references/processing.md) (process flags, legacy switches), [modes.md](references/modes.md), [prompt-rules.md](references/prompt-rules.md), [action-recipes.md](references/action-recipes.md), [character-animation.md](references/character-animation.md) (animation index), [frames-and-clips.md](references/frames-and-clips.md), [palette-and-pixels.md](references/palette-and-pixels.md), [hibit.md](references/hibit.md) (hi-bit finish, plates, FX routes A pixelfx and B image), [pixel-looks.md](references/pixel-looks.md) (pixel looks: small real pixel sprites that follow a reference, and their motion), [battle-figures.md](references/battle-figures.md) (large battle figures: design, key poses, broken parts, effects), [painted-motion.md](references/painted-motion.md) (a move from the finished sprite and words), [eight-directions.md](references/eight-directions.md), [turning-things.md](references/turning-things.md), [engine-export.md](references/engine-export.md), [runtime-integration.md](references/runtime-integration.md), [video-handoff.md](references/video-handoff.md); data contracts in `references/schemas/sprite.schema.json`.
    ````

??? note "原文（English，video2dsprite/SKILL.md 全文）"

    ````markdown
    ---
    name: video2dsprite
    description: Turn one approved master still into a character's whole animated sprite set - one image-to-video clip per action (idle, walk, run, attack, jump, hurt, cast and so on), all from that still, generated through generate2dmedia route_media.py (the xAI API when a key is configured, else the local Grok CLI) - then gate each take, key it with a soft matte, register it to the master, pick loops or retime actions, finish (HD by default, pixel on request) and package fixed-canvas frames, alpha WebM, packed MP4 for iPhone and a PNG fallback with engine metadata and a JS runtime. Also processes a supplied clip. Use for character and creature animation, fluid motion and any video-to-sprite work. Not for FX, icon or prop sheets (generate2dsprite), maps or plate loops (generate2dmap), code-drawn animation (codeart2d, only on request) or calling a video API by itself (generate2dmedia).
    ---

    # Video to 2D Animation

    An approved still sets identity and geometry, a video model supplies motion, and deterministic
    tools prepare it for the engine. Video is not promised to be smaller, seamless or cheaper than sheets.

    ## Use when

    - Animating a character or creature: every action comes from one approved master still, one clip per action.
    - Fluid motion from an accepted master: idle breathing, walks, runs, attacks, casts, hair, capes, creatures.
    - A supplied clip must become transparent, registered, looped frames and engine video.

    ## Do not use when

    - FX, icon or prop sheets: [generate2dsprite](../generate2dsprite/SKILL.md). A large pixel figure for a battle (about 90 rows and more): the clip gives only the poses there, and each is painted again ([battle-figures.md](../generate2dsprite/references/battle-figures.md)). No video model at hand, or a blow in which hands and weapon must not change: a finished pixel sprite also moves without a clip ([painted-motion.md](../generate2dsprite/references/painted-motion.md)).
    - Water, fire or mist inside a still scene plate: [generate2dmap](../generate2dmap/SKILL.md). Only an API or CLI call: [generate2dmedia](../generate2dmedia/SKILL.md).
    - Code-drawn animation the user asked for: [codeart2d](../codeart2d/SKILL.md).

    ## Capability check (once per session)

    Run `python "<skill-dir>/../generate2dmedia/scripts/forge_doctor.py" --host-tools <tools> --save <output>/doctor.json`, where `<tools>` lists the media tools in your own tool list (`image_gen`, `image_edit`, `image_to_video`) or `none`. Its `ROUTES` block shows which API keys are configured (yes or no), the local readiness and the resolved order. If `encoding.stdout` fails, set `PYTHONUTF8=1`. `python "<skill-dir>/scripts/video2dsprite.py" doctor` checks ffmpeg (5.1+, VP9 alpha round trip).

    ## Art source

    The master still comes from [generate2dsprite](../generate2dsprite/SKILL.md) (image generation, approved by the user) or from the user. Motion is image-to-video, one clip per action from that master; record the route as `art_source` and name it in your reply:

    1. **API**, when a key is configured: xAI Grok Imagine Video (`XAI_API_KEY`), BytePlus Seedance (`ARK_API_KEY`) or fal.ai (`FAL_KEY`: Kling v3, Veo 3.1, Luma Ray 3.2, MiniMax H3, Wan 3.0, Vidu Q3, LTX) ([route-media.md](../generate2dmedia/references/route-media.md)). The configured key is the owner's consent, so there is no per-call question. `--last-frame <still>` pins idle and attack clips to end on their first pose.
    2. **Local**: your own image-to-video tool (Grok's native `image_to_video`) when you have one, otherwise the user's Grok CLI in ACP mode (it cannot pin a last frame; the result says `lastFrameUsed`).
    3. A clip the user supplies (no account needed).
    4. codeart2d only when the user explicitly asks for code-drawn animation, or when `route_media.py` prints `no-route` (exit 3); otherwise prepare the job and prompt, explain the gap, and never invent a successful generation.

    Every clip goes through one command: `python "<skill-dir>/../generate2dmedia/scripts/route_media.py" video --prompt-file <job>/prompt.txt --reference <job>/input.png --last-frame <job>/input.png --duration 6 --resolution 720p --out-dir <new>`. It prints one JSON line with `route`, `artifact`, `sha256`, `estimateUsd` and `lastFrameUsed`. The finish is HD by default; the pixel finish is an option when the user asks for pixel art.

    ## A whole sprite set from one still

    For a character's game set, use `sprite_set.py`: one approved master (generate2dsprite `master.json`) in, one image-to-video clip per action out, keyed, gated, registered, cut, finished and packaged. For one clip or a supplied video, use the pipeline below. Details: [sprite-set.md](references/sprite-set.md). Prompts and fix clauses: [motion-prompts.md](references/motion-prompts.md).

    1. **Plan.** `python "<skill-dir>/scripts/sprite_set.py" plan --master <art>/master.json --output-dir <set>`. Defaults: `--actions idle,walk,run,attack,jump,hurt`, `--finish` from the master (hd default; pixel or hibit), `--target-height` 256 hd or 80 pixel and hibit. Jump gets a 3:4 canvas with 34% headroom and attack a 16:9 one; idle and attack pin the end frame to the master. Read each action's `prompt` in `<set>/set_plan.json`, and edit `motion`, `negatives` or `gates` there before the run if needed.
    2. **Run.** `python "<skill-dir>/scripts/sprite_set.py" run --plan <set>/set_plan.json`. Clips come from generate2dmedia `route_media.py`, then:
       - soft-matte keying;
       - numeric gates: area 0.72-1.32, feet, identity (a warning unless the design is lost), zoom, turning around, edge, background, extra objects, motion, end pose, colour bleed, one-shot timing;
       - up to 3 takes, each retake carrying the fix clause for the gate that failed; if every take fails, the best usable window is kept;
       - registration, then a loop, or a one-shot retimed to game length from its motion energy (attack 0.7 s with the hit at 40%, jump 0.9 s, hurt 0.5 s, cast 0.9 s; set in the plan's `timing`);
       - `finish_frames.py` hd, pixel or hibit, with the colour lock to the master on by default for hd and pixel (`plan --no-colour-lock`; hibit never locks);
       - png, webm and packed packages, verified.
       Run it again to resume; nothing is generated twice.
    3. **No route (exit 3).** Make the clip with your own image-to-video tool from the input and prompt that the summary names, save it as the named `media/clip.mp4`, and run again.
    4. **Review.** `python "<skill-dir>/scripts/sprite_set.py" review --plan <set>/set_plan.json`, then LOOK at every `-sheet.png`, every `-final.png` and the `lineup` (Read in Claude Code, view_image in Codex). The numbers cannot see identity, facing, a changed weapon, text or a covered face.
    5. **Decide each action.**
       - Approve: `accept --plan <set>/set_plan.json --action <id> --take <n>`. Add `--window START:END` to keep part of a failed take. The verdict goes into the package: an already packaged take is updated in place (`engine_export.py review`: `animation.json` `reviewStatus` becomes `accepted`), otherwise the next `run` packages it with `--review`. `review`, `accept` and `retake` may run while a `run` works: every verb reads and writes `set_state.json` under `set_state.lock` (so does `forge_index.py scan`) and the run keeps their decisions.
       - Reject: `retake --plan <set>/set_plan.json --action <id> --fix <clause id or text>`, then `run` again. Clause ids include never-turn, weapon-shape, face-visible, no-text, no-flares and keep-colours.
    6. **Report.** `python "<skill-dir>/scripts/sprite_set.py" report --plan <set>/set_plan.json` lists the routes, takes, QC numbers, loops, timing and package paths. In your reply, name the route that made each clip. Never call an action approved before you have looked at its sheet.

    ## Host notes

    - **Codex:** no native image-to-video tool; `route_media.py` takes the xAI API or the Grok CLI. Look at review images with `view_image`.
    - **Claude Code:** no media tools; `route_media.py` takes the route. Look at review PNGs and contact sheets with Read; run tools with Bash; `<skill-dir>` is `${CLAUDE_SKILL_DIR}`.
    - **Grok:** its native `image_to_video` tool is your own tool; the same `grok` executable is the "Grok (local CLI)" route for other hosts.

    ## Commands

    Run each tool as one line from the user's project root: `python "<skill-dir>/scripts/<tool>.py" ...`. `<skill-dir>` is this skill's folder; sibling skills sit beside it. Keep inputs and outputs inside the project. Every verb writes a new `--output-dir`: it refuses an existing one and publishes only after its checks (`--strict` fails on residue). Success prints one JSON line; errors print `error: ...` and exit 1 (nothing usable is published); usage errors exit 2; a result published for inspection with QA status `fail` exits 4 (`sprite_set.py run`: some actions packaged, others failed). `sprite_set.py run`, `finish_frames.py` hd, pixel and hibit, and `engine_export.py` package and verify take `--progress-file <jsonl>` (or `FORGE_PROGRESS_FILE`): one JSON line per stage for a host, never on stdout. Needs Python 3.10+, numpy, Pillow and ffmpeg 5.1+. `--help` lists every flag.

    ## Pipeline (one clip)

    1. **Key plan.** `video2dsprite.py key-plan --master <master.png>`: paste `background_sentence` into the prompt; protect or recolour `design_colours_at_risk`.
    2. **Prepare.** `prepare_i2v_input.py prepare --master <art> --action <idle|walk|run|attack|cast|guard|hurt|victory|defeat|ambient|fx> --output-dir <job>`; send `input.png` and `prompt.txt`; `registration_job.json` keeps the transform. An opaque master on a flat magenta, green or blue backdrop is keyed first (`--master-key` names another backdrop; the job records `masterKeying`). `--subject` is the whole identity phrase; the background line names its head ("adventurer with a scarf" gives "behind the adventurer"). Check a hand-written prompt with `prepare_i2v_input.py lint`.
    3. **Generate** with `route_media.py video` (Art source above).
    4. **Accept the take.** `register_clip.py qc --job <job>/registration_job.json --video <take>`; then `video2dsprite.py triage --video <take> --output-dir <new>`. A border touch inside the action means regenerate, never pad.
    5. **Key.** `video2dsprite.py process --video <take> --output-dir <new> --reference <master.png>` (soft matte); read `frames-clean/matte-report.json` and look at frames over light and dark. Same keying for every clip of a character: `--matte-profile <character-profile.json>`. A design colour near the key: `--protect-color #rrggbb`. Already decoded frames (`frame_*.png` or `raw_*.png`, one frame keys a still): `video2dsprite.py clean --raw-dir <dir> --output-dir <new>`.
    6. **Register.** `register_clip.py apply --job <job>/registration_job.json --frames <out>/frames-clean --output-dir <new>`; feet drift or jumps: `--lock feet`; spell or hit FX: `--profile fx`; one scale per character: `register_clip.py profile`, then `--character-profile`.
    7. **Loop or retime.** Walks, runs, idles: `gait_loop.py select --frames-dir <reg>/frames --fps N --output-dir <new>` (`--kind idle` or `hover`); play `aids/loop3x.gif`. Attacks, casts, FX: `retime.py --frames-dir <reg>/frames --fps N --output-dir <new> --spans <spans>` (impact, hold, ticks), or for a slow-motion one-shot `--range 0:N --auto-oneshot --duration 700 --key hit=<impact>@0.4+80` (cuts frozen holds, pins the hit, compresses to game length); walk cadence: `gait_loop.py measure-stride`.
    8. **Finish and package.** Finish the registered frames (Finish, below), then `engine_export.py package --clean-dir <fin>/frames --output-dir <new> --selection <selection.json> --source-size W,H --source-anchor X,Y --formats png,webm,packed --tiers actor` (W,H and X,Y from `finish.json`). Refused for key residue: re-key; `--allow-key-residue` only with a recorded override.
    9. **Verify.** `engine_export.py verify --package <dir>`, then `validate_animation.py <character dir> --require-states idle,walk --require-verify`. `--require-states` matches each package's `--name` (a package named `hero-run` needs `--require-states hero-run`, not `run`).

    Details: [pipeline.md](references/pipeline.md), keying [matte.md](references/matte.md), review and cuts [animation-review.md](references/animation-review.md), prompts [prompt-rules.md](references/prompt-rules.md).

    ## Finish (HD default, pixel or hibit on request)

    Finish every registered action before packaging. Finished frames keep the source names, so gait_loop and retime selections still apply. Details: [finishing.md](references/finishing.md).

    - **HD (default):** `python "<skill-dir>/scripts/finish_frames.py" hd --frames <reg> --output-dir <new> --target-height <px> --role hero --character <id>`. The rest pose (frame 0 or `--rest-frame`) sets one scale. Box downscale with premultiplied alpha on a grid pinned to the feet, then clean alpha. Never nearest, never an upscale. `--display-sizes 1x,2x` rebuilds each size from the source.
    - **Same character, other actions:** `--scale-ref <idle finish dir>` instead of `--target-height` (scale x sqrt(rest-area ratio), clamped to +-3%). A warning means the rest frame is not the base still.
    - **Pixel (on request):** first `finish_frames.py palette build --frames <every action's reg dir> --colors 32 [--reserve #hex] --out <palette.json>`, then per action `finish_frames.py pixel ... --target-height <1/8 to 1/12 of the source> --palette <palette.json>`. The default is bold pixel art: a crisp 4x4-cluster downscale (no blurred in-between colours; lines and eyes survive), a light contrast and saturation lift, at most `--colors` (32) colours per frame, lone-pixel cleanup that keeps eyes, a 1 px selective outline (`--outline dark|none`), temporal hysteresis, binary alpha, no dither. `--canvas 48x64` gives fixed cells. Use `--loop-policy oneshot` for attacks and `--indexed-sheet` for an indexed sheet.
    - **Hibit (on request, the hi-bit look):** the master is flat lineless art (`master_still.py --finish hibit`). Per action `finish_frames.py hibit --frames <reg> --output-dir <new> --target-height 80`: one character palette learned from the source pixels (`--colors` 16), every output pixel the palette colour covering most of its 8x8 sub-pixel cell (a majority vote, never a blend; `--coverage` 0.45), hysteresis, lone-pixel cleanup that keeps eyes, binary alpha and a 1 px outline whose colour comes from the sprite (`--outline auto`, or `#RRGGBB`, `selective`, `dark`, `none`). The next action reuses the first one's `palette.json` with `--palette` (same colours, same outline). No colour lock. `sprite_set.py plan --finish hibit` does all of this (80 px, 12 fps). Plates and pixelfx FX for the same game: generate2dsprite `references/hibit.md`.
    - **Pixel looks (only on request):** a 1x sprite made by generate2dsprite `pixel_look.py` does not go through register_clip or finish_frames. Idle: `python "<skill-dir>/scripts/pixel_motion.py" breath --sprite <sprite.png> --name <clip> --output-dir <new>` (no clip: the sprite and the sprite with its upper part one cell lower). Other actions: `pixel_motion.py prepare --sprite <sprite.png> --action attack --facing right --subject "..." --extra "..." --output-dir <job>` (the sprite enlarged by a whole number with its feet as the root, a prompt that tells the model to keep the pixels; an action that reaches out gets half the sprite's height of room above it by itself), the clip from `<job>/prompt.txt` and `<job>/input.png` through route_media.py, `pixel_motion.py frames --clip <mp4> --job <job> --output-dir <frames>` (every frame back on the sprite's own grid and palette; look at `frames-sheet.png`) and `pixel_motion.py finish --frames-dir <frames> --name <clip> --output-dir <new>` (one cycle, an action or named frames; an idle's loop of at least one second and its body lock; an action's frames moved off cut and blurred ones and ended nearest the stance; the head lock; an `animation.json` package with nearest sampling). A clip tears the fastest moments of a strike: `frames` marks them (`torn`), `finish` writes `again.json` beside the set, generate2dsprite `key_poses.py ask` and `read` have just those drawings painted again, and `finish --again <painted>` puts them in their places. A walk across the screen is made from a side view and read first: `pixel_motion.py measure --frames-dir <frames> --output-dir <new>` gives the footfalls, the step, the ground speed and the drawings to take, and `legs.png` to look at. A walk toward or away from the viewer (down and up on a top-down map) is made from the front or back view: `prepare --action walk --facing front|back` asks with the front or back walk words (the knees lift in turn, the feet under the hips, the arms in), `measure` reads its stride from which foot is lifted and `finish` picks such a stride by itself with even times and the head and body locks; without a clip, `pixel_motion.py walk4 --sprite <front sprite> --step <step pose> --name <clip> --output-dir <new>` makes the classic four beats from one step pose (pixel_look `ask-pose`, `pose`). `pixel_motion.py poses --from run=<set> ...` hands finished sets to a level of generate2dmap as one `poses.json`. The whole route: generate2dsprite `references/pixel-looks.md`.
    - **Colour lock:** `--colour-lock <keyed master.png>` keeps every design colour on the master's in OKLab (chroma only, lightness kept: no posterising) and smooths still pixels over time; `colour_lock.py measure` reports hue flips and region spread.
    - **Cast check:** `finish_frames.py lineup --sets <finished dirs> --out <lineup.png>`. Roles come from `--role` or `ROLE=DIR`; the default rules are hero:1.0, mob:<=1.0, boss:~2.0, spirit:~1.0 (by area). Look at the x1/x3 sheet; a failed rule writes its report and exits 4.
    - **Review:** look at `review-contact.png` and read `qa` in the JSON line (`flipsPerPair`, `specksRemoved`, `alphaBinary`). The status stays `needs-visual-review`.
    - **Package:** `engine_export.py package --clean-dir <fin>/frames --source-size W,H --source-anchor X,Y`, taking W,H and X,Y from `size` and `anchor` in `finish.json`. Do not pass `--registration`; pixel and hibit finishes add `--pixel-art --sampling nearest`. A review made after packaging: `engine_export.py review --package <dir> --review <verdict.json>` (no re-encode).

    ## Motion and geometry rules

    - One clip, one action. The game owns translation, hit timing, damage and state changes.
    - One fixed transform per clip; never crop or resize frames to their own alpha bounds (it pumps size and pins airborne feet). Never freeze the still's alpha over moving RGB.
    - All actions of one character share one body height, taken from the master's rest pose; never upscale a finished sprite.
    - Choose cycles with `gait_loop.py select`, never by eye alone, then confirm by eye. Walks never ping-pong; attacks never recover by playing frames backwards; retime actions to their impact and hold. Walks ship cadence and stride.
    - Keying claims quote the matte report's numbers and stay `needs-visual-review`. `--matte binary --despill-mode off` reproduces the cfed170 keyer.

    ## Runtime and acceptance

    - Acceptance order: package, then verify, then `validate_animation.py`. Deliver `animation.json` (3.0, keeps every 2.0 key; whole-ms `durationsMs`, exact `fpsRational`), QA, poster, PNG fallback and the requested transports. Geometry stays in source units (`sourceSize`, `sourceAnchor`, `sourceRect`).
    - Packed H.264 stores RGB left and alpha right; it is not a transparent MP4. Draw the compositor's `lease.drawable` ([packed-alpha-runtime.js](references/packed-alpha-runtime.js) over `references/runtime/packed-alpha-webgl.mjs`); show the poster until a decoded frame exists. Distance-driven walks, hit-stop and transitions: `references/runtime/forge-runtime.mjs`.
    - Inspect at game scale: face and silhouette stability, contact, moving alpha edges over light and dark, loop seam, readability. Verify real iPhone playback before claiming alpha or frame rate; compare bytes and decode cost before replacing sheets.

    Data contracts: `references/schemas/video.schema.json`.
    ````

??? note "原文（English，generate2dmap/SKILL.md 全文）"

    ````markdown
    ---
    name: generate2dmap
    description: Plan and build 2D game maps and scenes - top-down and side-scrolling levels, tilemaps, prop packs, parallax backgrounds, HD-2D plates; living maps from above with wind, water and lamps, side views with real depth and HD-2D battles on a lit stage (pictures, film, a page to play) - with collision and reachability checks, environment motion, a playable HTML preview and export to Tiled, Godot 4 or LDtk. Map art (terrain, tiles, props, plates, parallax layers) is image generation by default, through generate2dmedia route_media.py (the API when a key is configured, else the local Codex, Antigravity or Grok CLI); map data (layout, collision, exits, spawns) is written as data. Use for any map, level, room, scene, background, terrain or prop-kit request. Not for characters, creatures, items or FX (generate2dsprite), character animation (video2dsprite), code-drawn tiles or maps (codeart2d, only on request) or calling an image or video API by itself (generate2dmedia).
    ---

    # Generate 2D Map

    Build the smallest scene bundle the request needs, in the game's art, camera, renderer and data conventions.
    A background picture needs no game system; a playable map needs explicit geometry and data beyond a painting.

    ## Use when

    - A playable map, level, room set, tilemap, terrain or prop kit, with collision and exits.
    - A parallax background, a battle, title or story backdrop, or an HD-2D plate with lights and motion.
    - An HD-2D battle or scene like in a role-playing game: painted pixel figures under real light, as pictures, as a film or as a fight to play in the browser ([hd2d-battle.md](references/hd2d-battle.md)).
    - A rich side-scrolling level to run through in the browser: painted fronts with real depth, lamps, weather, water ([side-view.md](references/side-view.md)).
    - A living map from above to walk through in the browser, as in role-playing games: grass that gives way, water, day and night ([top-down.md](references/top-down.md)).
    - Map data must be validated, previewed or exported to Tiled, Godot or LDtk.

    ## Do not use when

    - Actors, items and attack FX: [generate2dsprite](../generate2dsprite/SKILL.md). Character motion from video: [video2dsprite](../video2dsprite/SKILL.md).
    - Code-drawn tiles, layouts or parallax the user asked for: [codeart2d](../codeart2d/SKILL.md). Only an API or CLI call: [generate2dmedia](../generate2dmedia/SKILL.md).

    ## Capability check (once per session)

    Run `python "<skill-dir>/../generate2dmedia/scripts/forge_doctor.py" --host-tools <tools> --save <output>/doctor.json`, where `<tools>` lists the media tools in your own tool list (`image_gen`, `image_edit`, `image_to_video`) or `none`. Its `ROUTES` block shows which API keys are configured (yes or no), the local readiness and the resolved order. If `encoding.stdout` fails, set `PYTHONUTF8=1`.

    ## Art source

    Image generation is the default for map art: terrain and tile sheets, prop kits, HD-2D plates, painted backgrounds and parallax layers. Map data (layout, collision, exits, spawns) is data you write and validate, not art. Record each asset's `art_source` (`api`, `host_image`, `existing`, or `code` only on request) and name the route in your reply. A route the user names explicitly wins.

    1. **API**, when a key is configured: OpenAI (`OPENAI_API_KEY`), Google Gemini (`GEMINI_API_KEY`), xAI (`XAI_API_KEY`), BytePlus Seedream (`ARK_API_KEY`) or fal.ai (`FAL_KEY`), in the environment or the user config file ([route-media.md](../generate2dmedia/references/route-media.md)). The configured key is the owner's consent, so there is no per-call question.
    2. **Local**: your own image tool (Codex `image_gen`, Grok's native tool) when you have one, otherwise the user's signed-in Codex CLI, then Antigravity CLI, then Grok CLI.
    3. **codeart2d** (autotiles, layouts, stylized parallax, ambient loops) only when the user explicitly asks for code-drawn art, or when `route_media.py` prints `no-route` (exit 3). Then say "code-drawn, no image model".

    Every image goes through one command: `python "<skill-dir>/../generate2dmedia/scripts/route_media.py" image --prompt-file <txt> --reference <png> --size 1536x1024 --out-dir <new>`; masked plate motion uses `route_media.py video`. Each prints one JSON line with `route`, `artifact`, `sha256` and `estimateUsd`. Existing art the user supplies is always welcome. Never claim a generation that did not happen; keep the prompt and contract and report a missing capability.

    ## Host notes

    - **Codex:** `image_gen` is your own image tool; with no configured key use it and look at results with `view_image`. An image this session made that is not in the project: `python "<skill-dir>/../generate2dmedia/scripts/cli_media.py" adopt --codex-thread <thread-id> --output-dir <new>`. codeart2d and generate2dmedia are explicit-only: open their SKILL.md when this one routes there.
    - **Claude Code:** no built-in image generator: `route_media.py` takes the API or the local CLIs. Look at every PNG you make with Read (debug overlays, previews); run tools with Bash; `<skill-dir>` is `${CLAUDE_SKILL_DIR}`.
    - **Grok:** its native image and video tools are your own tools; use their real schema.

    ## Commands

    Run each tool as one line from the user's project root: `python "<skill-dir>/scripts/<tool>.py" ...`. `<skill-dir>` is this skill's folder; sibling skills sit beside it (`<skill-dir>/../codeart2d`). Keep inputs and outputs inside the project. Every tool writes a new `--output-dir` (or a new `--output` file): it refuses an existing one, stages beside it and publishes only after its checks (`--strict-qc` / `--strict` publish nothing on failure). Success prints one JSON line; errors print `error: ...` and exit 1 (nothing usable is published); usage errors exit 2; a result published for inspection with QA status `fail` exits 4. Needs Python 3.10+, numpy and Pillow (scipy recommended); ffmpeg 5.1+ for scene motion; node for the browser runtime. `--help` lists every flag. A host lists everything the skills made under a folder with `python "<skill-dir>/scripts/forge_index.py" scan <dir>` (one `forge.asset_index.v1` JSON line: masters, sprite sets (each action's chosen and accepted take, and the package and review status of the chosen take only), FX, plates, maps; `references/schemas/host.schema.json`).

    ## Plan before art

    Record viewport and logical resolution, world extent, origin, camera and zoom, actor scale and footprint, routes, landmarks, interactions, exits and render order. Source pixels are not world units: measure returned sizes and declare uniform scale and anchors. Choose by behaviour ([map-strategies.md](references/map-strategies.md); starting values per genre in [map-presets.md](references/map-presets.md)):

    - `scene_mode`: authored area, town or arena; terrain plus props and explicit geometry.
    - `tile_mode` / `grid_mode`: repeated or editable terrain or cell rules; tiles plus layer data.
    - `room_chunk_mode`: connected rooms from a shared kit with door sockets.
    - `side_scroll_mode`: side-view scenery or a playable platform stage with movement geometry.
    - `baked_scene_mode`: a complete battle, title or story picture, with optional hotspots or bounded motion.

    **A look of its own.** For every painted scene (a map from above, a side-scrolling level, a battle on a stage, in whatever mode) the place, the materials, the light and the manner of drawing are the user's; what the user leaves open is drawn by lot, not taken from your first idea. Before the first painting show three or four manners, far apart, of one place of this game ([own-look.md](references/own-look.md), `scene_words.py draw`, `manners`, `lay`), and take no sentence, colour or number of a look from a guide or an example. A project that has its look already keeps it.

    Split objects only when interaction, depth, reuse, editing or motion needs it. Pixel art needs deliberate logical pixels and nearest scaling; HD-2D pairs pixel actors with painted plates and light.

    ## Pipeline

    Block out navigation, make art and kit, place it, validate the data, preview, then export. A playable map is a `map_bundle.v2` ([layered-map-contract.md](references/layered-map-contract.md)).

    | Need | Route |
    |---|---|
    | Props from a sheet | `extract_prop_pack.py --input <sheet> --rows R --cols C --labels a,b --output-dir <new>` (`--grid-rounding nearest`, `--auto-boxes`, `--boxes-file <json> --keep-canvas`, `--world-scale 3/8`, `--suggest-footprint ellipse`); place by `anchor_px` ([prop-pack-contract.md](references/prop-pack-contract.md)) |
    | Pixel props drawn as pixel art | `snap_prop_sheet.py --input <sheet> --rows R --cols C --labels a,b --output-dir <new>` reads each prop on its picture's own grid (`--period-for LABEL=PX` where a reading is wrong; look at `contact-x4.png`), then `extract_prop_pack.py --input <snap>/sheet.png --boxes-file <snap>/boxes.json --component-mode all --min-component-area 1 --component-padding 0` ([prop-pack-contract.md](references/prop-pack-contract.md#pixel-props-drawn-on-a-grid-and-read-back)); pixel ground: [map-strategies.md](references/map-strategies.md#pixel-ground-swatches) |
    | Terrain fills, overlays, iso or hex, Wang rows | `extract_terrain_tiles.py --strict-qc` (`--layer overlay`, `--shape iso-diamond`, `--wang NAME=A/B:MASKS`; `--edge-policy seamless` only for art meant to tile) |
    | Platform caps and middles | `extract_platform_strip.py --strict-qc` ([side-scroll-scenes.md](references/side-scroll-scenes.md)) |
    | Code-drawn autotiles, only on request | codeart2d `autotile_build.py` (seam-proven tileset manifest), then the exporters |
    | A code-drawn playable map, only on request | codeart2d `layout_build.py` (writes map_bundle.v2), then `map_nav.py check` and the exporters |
    | Draw order, contact anchors, placement audit | `compose_layered_preview.py --base <png> --placements <json> --output <png> --report <json>`; with `--bundle <map_bundle.json> --debug-overlay --audit-out <json>` look at both |
    | Validate a playable map | `map_bundle.py validate --bundle <b>` (`map_bundle.py hash` fills sha256), then `map_nav.py check --bundle <b> --output-dir <new>` (`--link` each neighbour); review `nav-debug.png`; `map_nav.py query` tests one spot or move |
    | Walk the map, check every route | `build_scene_preview.py --bundle <b> --output-dir <new> --verify`; attach `scene-snapshot.json` ([scene-preview.md](references/scene-preview.md)) |
    | Export | `export_tiled.py export --bundle <b> --output-dir <new>` (`--embedded-variant` for Phaser); `export_godot.py --bundle <b> --output-dir <new>`; `export_ldtk.py --bundle <b> --output-dir <new>` ([engine-maps.md](references/engine-maps.md)) |
    | Room chunks; side-scroll grammar | `validate_chunks.py --chunks <json> --output-dir <new>`; `validate_layout.py --layout <json> --output-dir <new>` |
    | Parallax | `validate_parallax.py --spec <plan> --report <qa.json>` (declare `camera.pivot` and the `aspects` you ship); code-drawn layers on request: codeart2d `parallax_build.py` ([parallax-backgrounds.md](references/parallax-backgrounds.md)) |
    | Fit a painting to the game size or floor | `conform_background.py conform --mode cover` or `--mode ground-fit`; subjects on every screen aspect: `conform_background.py validate-crops` |
    | Hi-bit pixel-art plate (with hibit sprites) | paint the background flat and lineless (never ask the model for "pixel art"), then `hibit_plate.py plate --input <painting> --output-dir <new>`: 480x270 (x4 = 1920x1080), 14 colours, majority downsample, lone-pixel cleanup, a 3x3 paper-cut pass, `palette.json` and `shade-maps.json`; `--palette` shares one palette across a game's plates. Draw it nearest at whole zoom |
    | The words of a painting for such a scene | `scene_words.py ask --plan <json> --output-dir <new>`: view, ground colour, even light and grid are written for you, `manner` and `shows` are yours; finished paintings are left out, those that must match others wait for them |
    | A living map from above, to walk through in a browser | [top-down.md](references/top-down.md): one map file; `top_down.py plan` (the plan and the words of every painting), `things`, `ground`, `pack` (names what nobody can reach), `build`, `play` (walks to every place), `film`; `bundle` gives the same map to `map_bundle.py` and the exporters; your game from `assets/top-page/example-walk.js` |
    | HD-2D battle or scene under real light (Blender, free) | [hd2d-battle.md](references/hd2d-battle.md) is the way through, with the stops for the user. `hd2d_stage.py blender` first; paintings to true cells: `hd2d_pictures.py --plan <json> --output-dir <new>`; your own stage script through `hd2d_stage.py render`, `check`, `film` ([hd2d-stage.md](references/hd2d-stage.md)); figures: generate2dsprite `battle-figures.md` |
    | The same battle to play in a browser | [hd2d-game.md](references/hd2d-game.md): `hd2d_page.py layers` and `figures` (Blender), `hd2d_boards.py words`, `hd2d_page.py sounds`, your fight from `assets/hd2d-page/example-fight.js`, then `build`, `play` (it plays by itself and names what is wrong), `film` |
    | A side-scrolling level with real depth and light, to play in a browser (Blender, free) | [side-view.md](references/side-view.md): one level file; `side_view.py ask` (words for the depth and light map of a painting), `cut`, `bake` (Blender), `pack`, `build`, `play` (runs through it and names what is wrong), `film`; your game from `assets/side-page/example-walk.js` |
    | HD-2D plate (one flat painting, no Blender) | [hd2d-plates.md](references/hd2d-plates.md): plan `stage.json`, `scene_layout_guide.py`, generate with `guide.png` attached, then `validate_stage.py --stage <json> --output-dir <new>`; look at every `layout-*.png` |
    | Lights, shadows, atmosphere | [hd2d-presentation.md](references/hd2d-presentation.md): `extract_scene_lights.py extract --stage <json>`, curate `lights.json` |
    | Night, lit or damaged variant of a plate | `edit_locality_check.py --before <master> --after <variant> --stage <json> --edit-box <box>`; regenerate on failure |
    | Water, fire, mist or cloth on a still plate | [background-scenes.md](references/background-scenes.md): `build_motion_mask.py --envelope-from <clip>`, `scene_motion.py build`, then `scene_motion.py qa` on the decoded file; code-drawn ripples or glow on request: codeart2d `ambient_bake.py` |
    | Full-frame scene loop | generate2dsprite `assemble_frames.py` (`--static-regions`, `--loop-overlap K --ambient`) |
    | Collision and paths in a web game | `references/runtime/map-runtime.mjs` (same rules as `map_nav.py`) |

    ## Acceptance

    - A playable map is accepted only after `map_bundle.py validate` and `map_nav.py check` pass, and the `build_scene_preview.py` route check says `ok: true` for every route. map_nav proves reachability from data, not that collision matches the painted art. A page of `top_down.py` or `side_view.py` is walked by its own `play` instead: every place reached, no fall, nothing missing.
    - Compose with a representative actor at game scale; check spawn clearance, collider versus canopy, reciprocal portal arrivals, joins, repeat seams and camera coverage.
    - With a plate the best stage status is `needs-visual-review`. Quote `scene_motion.py qa` numbers (decoded seam, frames, fps, keyint, bytes) before calling a loop seamless.
    - Native alpha must keep purple; an RGB checkerboard is not transparency. Test devices before claiming mobile performance.
    - Deliver originals and prompts with their provenance (route, model, `estimateUsd`), runtime assets and data, the preview and the checks run, with remaining limits.
    - Report every WARN or FAIL check verbatim (id, value, threshold, files) from each published QA envelope; never say "all checks passed" when any published envelope has a warn.

    ## References

    [own-look.md](references/own-look.md) (first, for every painted scene), [map-strategies.md](references/map-strategies.md), [map-presets.md](references/map-presets.md), [layered-map-contract.md](references/layered-map-contract.md), [prop-pack-contract.md](references/prop-pack-contract.md), [side-scroll-scenes.md](references/side-scroll-scenes.md), [parallax-backgrounds.md](references/parallax-backgrounds.md), [background-scenes.md](references/background-scenes.md), [hd2d-battle.md](references/hd2d-battle.md) (a whole battle, step by step), [hd2d-stage.md](references/hd2d-stage.md) (its stage, light and film), [hd2d-game.md](references/hd2d-game.md) (the page that is played), [side-view.md](references/side-view.md) (a lit level to run through), [top-down.md](references/top-down.md) (a living map to walk through), [hd2d-plates.md](references/hd2d-plates.md), [hd2d-presentation.md](references/hd2d-presentation.md), [scene-preview.md](references/scene-preview.md), [engine-maps.md](references/engine-maps.md); data contracts in `references/schemas/map.schema.json`.
    ````

??? note "原文（English，generate2dmedia/SKILL.md 全文）"

    ````markdown
    ---
    name: generate2dmedia
    description: The art-route layer of the Forge skills. route_media.py is the one command that generates an image or an image-to-video clip - through the paid API of any provider whose key is configured (OpenAI, Google Gemini, xAI, BytePlus ModelArk, fal.ai; the configured key is the owner's consent), else through the user's own signed-in Codex, Antigravity or Grok CLI - and prints one JSON line with the route, artifact, sha256 and cost estimate; with no route it answers no-route (codeart2d is then the last resort). Also the capability check (forge_doctor), API key configuration, the spend ledger, resume and Codex image adoption. Use when a Forge skill sends a generation here, for the capability check, or when the user asks about keys, routes or spend. Not for planning, processing or QA of sprites, video frames or maps (generate2dsprite, video2dsprite, generate2dmap) or for code-drawn art (codeart2d).
    ---

    # Generate 2D Media

    The route layer. It makes raw media; the owning skill plans the asset before and checks it after.

    ## Use when

    - Any Forge skill (or its pipeline script) needs a generated image, reference edit or image-to-video clip.
    - Once per session, to see which routes work here (`forge_doctor.py`).
    - The user asks to configure an API key, to use a particular route, or about spend.

    ## Do not use when

    - Planning, keying, registering or packaging: [generate2dsprite](../generate2dsprite/SKILL.md), [video2dsprite](../video2dsprite/SKILL.md), [generate2dmap](../generate2dmap/SKILL.md).
    - Code-drawn art the user asked for: [codeart2d](../codeart2d/SKILL.md).

    ## Route order (owner decision 2026-10-06)

    1. **API**, every provider whose key is configured, in this order (the user's `providers.order` goes first). Images: OpenAI (`gpt-image-2.5-sunburst`), Google Gemini (`gemini-3.1-flash-image`; `--tier hero` takes `gemini-3-pro-image` for hero masters), xAI (`grok-imagine-image-2.0`), BytePlus ModelArk (Seedream 5.0), fal.ai (reference edits). Video: xAI (`grok-imagine-video-1.5`; `--tier draft` takes 1.5 Lite), BytePlus ModelArk (Seedance 2.0), fal.ai (Kling v3, Veo 3.1, Luma, MiniMax, Wan, Vidu, LTX). A configured key is the owner's consent: no per-call question.
    2. **Local**: your own image tool if you have one (Codex `image_gen`, Grok's native tools), otherwise the user's signed-in CLI: Codex (local CLI) `image_gen` with references attached, then Antigravity (local CLI, `agy` and its image generator, references named by path; open `agy` once to sign in), then Grok (local CLI) one-shot image or edit; video Grok (local CLI) in ACP mode. An installed CLI is used as is; its first successful run records the VERIFIED proof.
    3. **codeart2d**, only when the user explicitly asks for code-drawn art or `route_media.py` prints `no-route` (exit 3).

    Always name the route that ran ("OpenAI API", "Google Gemini API", "xAI API", "BytePlus ModelArk API", "fal.ai API", "Codex (local CLI)", "Antigravity (local CLI)", "Grok (local CLI)"). Details: [route-media.md](references/route-media.md).

    ## Capability check (once per session)

    Run `python "<skill-dir>/scripts/forge_doctor.py" --host-tools <tools> --save <output>/doctor.json`, where `<tools>` lists the media tools in your own tool list (`image_gen`, `image_edit`, `image_to_video`) or `none`. Its `ROUTES` block shows which API keys are configured (yes or no, never a key), the local readiness of each CLI and the resolved order (`routeOrder`). If `encoding.stdout` fails, set `PYTHONUTF8=1`.

    ## Generate (`route_media.py`)

    | Need | Command |
    |---|---|
    | Which route would run | `python "<skill-dir>/scripts/route_media.py" resolve --kind image` (or `video`; `--references N`) |
    | One image, still or edit | `python "<skill-dir>/scripts/route_media.py" image --prompt-file <txt> --reference <png> --size 1024x1024 --out-dir <new>` (`--reference` repeatable, in the order the prompt names them) |
    | Animate an approved still | `python "<skill-dir>/scripts/route_media.py" video --prompt-file <txt> --reference <still.png> --last-frame <still.png> --duration 6 --resolution 720p --out-dir <new>` |
    | A route or model of the user's choice | add `--route api`, `local`, `openai`, `gemini`, `xai`, `byteplus`, `fal`, `fal:<endpoint-id>`, `codex-cli`, `antigravity-cli`, `grok-cli` or `grok-acp`; `--model <id>`, `--tier draft` or `hero`, `--provider-option [PROVIDER:]KEY=VALUE` |
    | The plan and estimate first | add `--dry-run` (no key is used, nothing is sent or written) |

    Success prints one ASCII JSON line and exits 0: `{"status":"ok","route":"api:openai","artifact":"<out-dir>/generated.png","sha256":...,"estimateUsd":...}` plus `model`, `job` and, for video, `lastFrameUsed`, `durationRequested` and `durationUsed` (a length is snapped to the nearest one the model renders; Grok (local CLI) renders 6 or 10 s and never pins a last frame) and `crop` when the frames were padded to 16:9 for a model without 1:1. Every clip is published without audio. No route prints `{"status":"no-route","fallback":"codeart2d"}` and exits 3. A failure prints one `error: <route>: <code>: <message>` line and exits 1. A route whose account cannot serve the request (no credit, no access, not signed in) passes it to the next route; a refusal such as moderation stops. Write prompts yourself into UTF-8 files; local routes take the size and every instruction from the prompt.

    ## Keys

    Each provider reads only its own key: `OPENAI_API_KEY`, `GOOGLE_API_KEY` or `GEMINI_API_KEY` (`GOOGLE_API_KEY` wins), `XAI_API_KEY`, `ARK_API_KEY` (BytePlus ModelArk) and `FAL_KEY` (fal.ai), from the environment or from the user config file, never from a project: `%APPDATA%\agent-sprite-forge\config.json` on Windows, `~/.config/agent-sprite-forge/config.json` elsewhere (`$XDG_CONFIG_HOME` when set), as `{"OPENAI_API_KEY": "...", "FAL_KEY": "..."}` with optional `"models"` and `"providers": {"order": [...]}`. Never print, log, commit or paste a key, and never put one in a prompt. A Codex, Antigravity or Grok sign-in is never an API key. The Antigravity agent's model is `FORGE_AGY_MODEL` or `"models": {"antigravity-cli": "<id>"}` (unset: agy's own default).

    ## Spend and the ledger

    Every call, paid or local, is a line in `<project>/.forge/ledger.jsonl` with its estimate (`estimateUsd` is null when no verified price exists; say "price unknown"). There is no cap by default; `--budget-usd`, `--max-calls`, `FORGE_MAX_PAID_REQUESTS` and `FORGE_SESSION_IMAGES` / `FORGE_SESSION_VIDEOS` set one when the user asks. `python "<skill-dir>/scripts/media_ledger.py" summary` shows spend; `media_ledger.py settle <id> --status ...` closes an unknown outcome.

    ## Lower-level tools

    | Need | Command |
    |---|---|
    | One API request by hand (dry run until `--execute`) | `generate_media.py image` or `video` with `--provider`, `--model`, `--prompt-file`, `--out-dir` ([api-usage.md](references/api-usage.md)) |
    | Poll or download a video or fal.ai job without paying again | `generate_media.py resume --job <out>/job.json` |
    | One local CLI run by hand | `cli_media.py image --route codex-cli --prompt-file <txt> --output-dir <new> --execute` ([cli-routes.md](references/cli-routes.md)) |
    | A local run timed out or was interrupted | `cli_media.py resume --run <id>`, then `--adopt` (never reruns the CLI) |
    | Codex made an image that is not in the project | `cli_media.py adopt --codex-thread <thread-id> --output-dir <new>` |
    | Many jobs | `generate_media.py batch` or `cli_media.py batch` |
    | Verify a local route ahead of time (optional) | `forge_doctor.py --verify-route <route> --execute` (one quota call) |
    | List everything the Forge made under a folder (for a host) | `forge_index.py scan <dir>`: one `forge.asset_index.v1` JSON line (`references/schemas/host.schema.json`); an action's package is the chosen take's, an earlier one is `previousPackage` |

    ## Host notes

    - **Codex:** `image_gen` is your own tool: with no configured key use it and adopt the result (`cli_media.py adopt`); scripts reach Codex (local CLI) through `route_media.py`. This skill is explicit-only in Codex.
    - **Claude Code:** no media tools; `route_media.py` takes the API or the local CLIs. `<skill-dir>` is `${CLAUDE_SKILL_DIR}`; look at results with Read.
    - **Grok:** its native media tools are your own tools; the same `grok` executable is the "Grok (local CLI)" route for other hosts. Every `grok` child runs with `HOME` and `USERPROFILE` on an empty folder the Forge owns (`%LOCALAPPDATA%\agent-sprite-forge\grok-home`; `FORGE_GROK_ISOLATED_HOME` overrides it), `GROK_HOME` on the real `~/.grok` and `GIT_CONFIG_GLOBAL` on the real `~/.gitconfig`, so it never loads the user's Claude Code plugins, MCP servers or skills. Agent setups: [agent-profiles/README.md](references/agent-profiles/README.md).

    ## Commands and outputs

    Run each tool as one line from the user's project root: `python "<skill-dir>/scripts/<tool>.py" ...`. Outputs go to a new `--out-dir` inside the project. Results are raw media: hand them to the owning skill for identity, size, alpha, motion and seam checks. Keep prompts, input hashes, job ids and result hashes; report the model requested and the model returned separately. Providers: [provider-survey.md](references/provider-survey.md) (last verified 2026-10-06, with the shutdown dates); capabilities: `references/capabilities.json` (`python "<skill-dir>/scripts/media_providers.py" list`); prices: `references/prices.json`; data contracts: `references/schemas/media.schema.json`.
    ````

??? note "原文（English，codeart2d/SKILL.md 全文）"

    ````markdown
    ---
    name: codeart2d
    description: Explicit-only last resort. Draws game art from code, with no image model - pixel sprites from a PixelSpec, flat vector props, UI and icons from portable SVG, rigged characters with planted feet, FX with a JS runtime, seam-proven autotiles, playable top-down layouts with collision, stylized parallax and ambient plate motion - palette-exact, with QA and review sheets. Use only when the user explicitly asks for code-drawn art, or when generate2dmedia route_media.py finds no image or video route (no-route, exit 3). Never the default - image generation (generate2dsprite, generate2dmap, video2dsprite) comes first for characters, props, maps and FX. Not for painterly, detailed or likeness art, HD-2D plates or realistic fire, smoke or water. Always disclose the result as code-drawn.
    ---

    # Code Art 2D

    You write the art as text (PixelSpec JSON, portable SVG, rig, FX, material, layout or parallax
    specs); the scripts render, check and package it. No image model is involved. It is a declared art
    source (`art_source: "code"`), not a placeholder.

    ## Use when

    - The user explicitly asks for code-drawn art: a PixelSpec or SVG sprite, palette variants drawn in code, a code rig, code FX, a seam-proven autotile set, a code-made layout, stylized parallax or ambient loops.
    - `route_media.py` prints `no-route` (exit 3): no API key is configured and no local image or video route exists. Say so, and offer to add a key or a CLI as well.
    - Pose and layout guides that help an image model (support material, not final art).

    ## Do not use when

    - Any art request while an image or video route exists and the user did not ask for code art: [generate2dsprite](../generate2dsprite/SKILL.md), [generate2dmap](../generate2dmap/SKILL.md) or [video2dsprite](../video2dsprite/SKILL.md) generate it.
    - Painterly, organic or identity-rich art, likenesses, portraits, HD-2D plates or textured terrain; realistic fire, smoke or water.
    - Never trace licensed characters into specs.

    ## Capability check (once per session)

    Run `python "<skill-dir>/../generate2dmedia/scripts/route_media.py" resolve --kind image` (or `--kind video`): when it names a route, the image or video skill takes the request unless the user asked for code art. `forge_doctor.py` in the same folder shows the full picture. If `encoding.stdout` fails, set `PYTHONUTF8=1`. For SVG work also run `svg_render.py doctor --report <new.json>` once per machine.

    ## Art source

    This skill is the explicit-only last resort of the route order: the API when a key is configured, then the local image tools, then code art, only when the user asks for it or no route exists. Never substitute it silently for generated art. Before you draw, check what code art can and cannot draw well in [style-envelope.md](references/style-envelope.md) (its table describes strengths, not the route order), and tell the user when a request needs an image model. Disclose every result: "code-drawn, no image model" (`codeart-meta.json` records `"art_source": "code"`); never present it as image-model output.

    ## Host notes

    - **Codex:** this skill is explicit-only; `image_gen` and `route_media.py` make the art unless the user asks for code art. Look at review sheets with `view_image`.
    - **Claude Code:** use it only on request or after `no-route`. Look at every `preview-*.png` and `review/*.png` with Read before you report; run tools with Bash; `<skill-dir>` is `${CLAUDE_SKILL_DIR}`.
    - **Grok:** runs the same Python tools; its native image tools make the art unless the user asks for code art.

    ## Commands

    Run each tool as one line from the user's project root: `python "<skill-dir>/scripts/<tool>.py" ...`. `<skill-dir>` is this skill's folder; sibling skills sit beside it (`--build-clips` calls `<skill-dir>/../generate2dsprite/scripts/build_animation_clips.py`). Keep specs and outputs inside the project. Every tool writes a new `--output-dir`: it refuses an existing one and publishes only a complete result; with `--strict-qc` a failed check publishes nothing (exit 1). Success prints one JSON line; errors print `error: ...` and exit 1 (nothing usable is published); usage errors exit 2; a result published for inspection with QA status `fail` exits 4. Examples to copy: `examples/`.

    Dependencies: numpy and Pillow for everything; PixelSpec rendering and `pixel_qa.py` need nothing else. SVG art also needs one rasterizer: resvg-py (`python -m pip install "resvg-py>=0.5,<0.6"`, preferred), the resvg-js CLI on PATH, or Chrome/Edge (set `CHROME_PATH`) ([rasterizers.md](references/rasterizers.md)). Never PyMuPDF, skia-python or cairosvg: they silently ignore crispEdges, `<style>`, clipPath or gradients. `fx_verify.mjs` needs node.

    ## Hello sprite

    1. Write `gem.pixelspec.json` (the "Hello sprite" block in [pixelspec.md](references/pixelspec.md)).
    2. `python "<skill-dir>/scripts/render_pixelspec.py" --spec gem.pixelspec.json --output-dir out/gem-v1 --preview-scale 8 --strict-qc`
    3. Open `out/gem-v1/preview-x8.png`; the frames are in `out/gem-v1/<variant>/frames/`.
    4. Tell the user it is code-drawn (no image model).

    ## Pipeline

    | Need | Route |
    |---|---|
    | Pixel character, prop or FX with palette variants | PixelSpec ([pixelspec.md](references/pixelspec.md)), then `render_pixelspec.py --spec <spec> --output-dir <new> --build-clips --strict-qc`; review with `pixel_qa.py` |
    | Flat vector character, prop, UI or icon set | portable SVG with palette classes ([svg-profile.md](references/svg-profile.md)), then `svg_render.py render --svg <svg> --palette <palette.json> --output-dir <new> --zoom N` |
    | Crisp pixel art drawn with SVG shapes | `svg_render.py render --crisp --zoom N --strict-qc` |
    | Check an SVG before rendering | `svg_render.py lint --svg <svg> --profile portable` (add `--compile --palette <p>`) |
    | Small character that walks, idles or attacks with planted feet | rig SVG plus a `rig_anim.v1` file ([rig-animation.md](references/rig-animation.md)), then `rig_animate.py --rig <svg> --anim <json> --output-dir <new> --build-clips --strict-qc`; look at `review/*.png` |
    | Slash, sparks, impact ring, hit flash, dust, projectile | `fx.v1` spec ([fx-language.md](references/fx-language.md)), then `fx_build.py --spec <json> --output-dir <new> --build-clips --export-runtime`; baked frames for pixel games, `fx-runtime.mjs` for gameplay-timed FX ([fx-runtime-contract.md](references/fx-runtime-contract.md)) |
    | Check an fx.v1 runtime | `node "<skill-dir>/scripts/fx_verify.mjs" <module.mjs> --report <file>` |
    | Terrain transitions, roads meeting water, paths over ground, walls and ledges | material spec, then `autotile_build.py --material-spec <json> --output-dir <new> --strict-qc` (Wang-16, three materials, blob-47, bevel; [tiles-and-maps.md](references/tiles-and-maps.md)) |
    | An image-tool texture inside exact tile masks | `autotile_build.py --material-texture NAME=PATH --quantize-textures` (one tile that wraps) |
    | Playable top-down map: roads, props, exits, collision, reachability | `layout_build.py --spec <layout.json> --output-dir <new> --preview --strict-qc` (`--tiles <tileset manifest>` for real tiles); open `debug.png` ([layouts-and-parallax.md](references/layouts-and-parallax.md)) |
    | Stylized parallax background | `parallax_build.py --spec <parallax.json> --output-dir <new> --validate --sweep-frames 49`; review `sweep-sheet.png` |
    | Ambient motion on a static plate | `ambient_bake.py --plate <png> --spec <effects.json> --output-dir <new> --preview --strict-qc`; encode with generate2dmap `scene_motion.py` |
    | QA any pixel frames | `pixel_qa.py --input "<glob>" --palette <palette, spec or codeart-meta.json> --review <new.png> --onion --strict --report <new.json>` |

    Hand-offs: clips go to generate2dsprite `export_engine.py` (never `generate2dsprite.py process`); a layout's `map_bundle.v2` goes to generate2dmap `map_bundle.py validate`, `map_nav.py check` and `export_tiled.py` / `export_godot.py` / `export_ldtk.py`.

    ## Rules

    - SVG (portable profile, enforced by lint): root width and height equal an integer viewBox (1 unit = 1 logical pixel); colours via `class="c-NAME"`; bones rotate with `transform="rotate(a cx cy)"`; no `<text>`, `<image>`, feTurbulence, feDisplacementMap or mix-blend-mode; pixel art adds `shape-rendering="crispEdges"` and no gradients, masks, filters or opacity.
    - Tilesets are seam-proven before they are published: tiles assembled from the atlas are compared pixel for pixel with an independent global render over every adjacency the set allows. `--strict-qc` never passes without that proof.
    - Fold empty FX tail frames before building clips; the builder refuses fully transparent frames.
    - Side-view walk and run cycles: give the near and far legs a clear value contrast (the far leg two or more shades darker, never two darks that read alike) and keep the arms or forelegs visible (not hidden under a scarf, cape or bag). `render_pixelspec.py` warns `half_cycle_duplicates` when frame i and i+n/2 of a walk/run clip share a silhouette (IoU >= 0.95); fix the legs, or pass `--allow-duplicate-half-cycle` only after the review sheet shows the stride reads.
    - generate2dsprite `sheet_qc.py frames` on code-drawn frames (`art_source=code`): `identity_residual` and `torso_drift` are advisory, since the head and root are fixed in code; judge them by eye, and treat `near_duplicates` and `leg_alternation` as real.

    ## Acceptance

    Look at the preview and review sheets at game size and 1x before reporting ([style-envelope.md](references/style-envelope.md) has the review loop). Quote the QA status and failed checks from the JSON summary.
    Report every WARN or FAIL check verbatim (id, value, threshold, files) from each published QA envelope; never say "all checks passed" when any published envelope has a warn. Deliver specs, rendered frames or tiles, clips or bundles, `codeart-meta.json` and the disclosure line. Data contracts: `references/schemas/codeart.schema.json`.
    ````
