---
date: "2026-12-09"
category: "AI 創作資源"
card_icon: "material-quadcopter"
oneliner: "社群流傳的「3D 真實地圖 → Blender FPV 穿越機 → Colab L4 算圖 → AI 實拍化」一鍵提示詞查證：Blender 參數都合法、Gemini Omni 真的存在，但 pip 的 colab-cli 是裝錯套件（官方是 google-colab-cli）、Veo 不能吃外部影片做 v2v、Blender 4.2 已 EOL、OSM 給的只是建物輪廓加少量高度"
tags:
  - blender
  - video-generation
  - prompt-engineering
  - colab
  - osm
---

# 3D 真實地圖 FPV 運鏡提示詞查證

## 資料來源

社群流傳的一段「完整提示詞可直接複製」，要 AI coding agent 幫你蓋一條四段流程。2026-12-09 逐項對官方文件、GitHub、定價頁查證。沒有實際跑過整條流程，算圖時間和 Colab L4 費率找不到一手數字。

原提示詞的四段：

1. **場景**：Blender 4.2 Cycles GPU，用 OSM Overpass API 抓真實建築和水岸，抓不到就換高密度城市備援模型；照 GPS 強化地標剪影，加夜間導引燈，暗色波光水面反射。
2. **運鏡**：16mm 超廣角全片幅、`motion_blur_shutter 0.35`；用四元數沿相機前向軸疊 ±22~28° 側傾（不鎖水平）；10 秒 / 24fps / 720p：貼水面 4.5m 高速掠過地標 → 甩尾急轉垂直拔升 250m → 減速回正懸停俯瞰。
3. **算圖**：打包成不用手動上傳的 `.ipynb`，Colab L4 一鍵跑，MP4 存回 Drive，用 colab-cli 跑完自動關機。
4. **實拍化**：同時產出英文 video-to-video 提示詞（Gemini Omni / Veo / Kling），鎖住路徑、側傾和地標剪影，轉成 24fps 電影級霓虹夜景，附四段音效。

## 先講結論

這條流程技術上做得出來，提示詞本身寫得也算專業（參數都對得上 Blender API）。但有幾處照抄會踩坑：

| 提示詞說的 | 實際情況 |
|-----------|---------|
| 用 colab-cli 自動關機 | `pip install colab-cli` 裝到的是第三方 notebook 同步工具，**不能開 GPU 也不能關機**。要用的是 Google 官方的 `google-colab-cli` |
| Veo 做 video-to-video | **Veo 3.1 只能延伸它自己生成的影片**，不能把 Blender 算出來的影片轉成實拍風。要交給 Gemini Omni 或 Kling |
| Blender 4.2 | 是 LTS，但 2026-07 已經 EOL，建議改 4.5 LTS |
| OSM 抓真實建築 | 抓到的是 **2D 輪廓加稀疏的高度 tag**，全球只有約 6% 建物有高度。地標不手動補模型，出來就是一堆方塊 |
| 一鍵執行、不用手動 | `drive.mount` 第一次還是要點 OAuth；L4 要付費，免費版只有 T4 |
| 轉 24fps | Omni 和 Kling 輸出本來就是 24fps，不用特地轉 |
| Gemini Omni | 真的存在，這點沒錯 |
| `motion_blur_shutter 0.35`、16mm 全片幅 | 都是合法參數 |

## 逐段查證

### ① 場景：OSM Overpass + Blender

**Overpass API**

- 公用端點 `https://overpass-api.de/api/interpreter`，wiki 寫明「for use by the OSM community only」，商業用途不鼓勵（[wiki](https://wiki.openstreetmap.org/wiki/Overpass_API)）。
- 準則：每天約 1 萬個 request、1 GB 下載量以內；預設 timeout 180 秒、記憶體 512 MiB；排隊超過 15 秒回 429，資源不夠回 504（[說明](https://dev.overpass-api.de/overpass-doc/en/preface/commons.html)）。
- 城市級 bbox 很容易撞到上限，要自己加 `[timeout:900][maxsize:...]`。提示詞寫「抓不到就換備援模型」是對的。

**建物高度**：靠 `height` 或 `building:levels` tag，覆蓋率很低。Mapbox 舊統計約 6%，美國約 10%，日本 4.7%，市中心較高約 24%（[Mapbox](https://blog.mapbox.com/mapping-3d-building-features-in-openstreetmap-7685ee12712a)、[ISPRS 2025](https://isprs-archives.copernicus.org/articles/XLVIII-4-W15-2025/149/2025/)）。沒高度的就只能用預設值 extrude。

**授權**：OSM 是 ODbL，成片要標「© OpenStreetMap contributors」（[copyright](https://www.openstreetmap.org/copyright)）。

**Blender 匯入 OSM 的現成工具**（比讓 AI 從零寫 Overpass 解析穩）：

| 工具 | 費用 | 說明 |
|------|------|------|
| [Blosm](https://github.com/vvoovv/blosm)（前 blender-osm） | 基本版免費（GPL），Pro 付費 | Pro 有建物貼圖、亮窗材質，還能匯入 Google 3D Tiles（要注意 Google 授權）。4.2 相容性沒查到 |
| [BlenderGIS](https://github.com/domlysz/BlenderGIS/wiki/OSM-import) | 免費 | 「Get OSM」直接查 Overpass。有 4.0 壞掉的 issue，4.2 支援沒查到 |

**Blender 4.2**：2024-07 發布的 LTS，支援到 2026-07，官方已建議改用 4.5 LTS（支援到 2027-07）。

### ② 運鏡：參數查證

| 參數 | 查證 |
|------|------|
| `scene.render.motion_blur_shutter` | 存在，預設 0.5（單位是 frame），0.35 合法。**要另外開 `use_motion_blur = True` 才生效**（[API](https://docs.blender.org/api/4.2/bpy.types.RenderSettings.html)） |
| 16mm 全片幅 | `camera.data.lens = 16`；`sensor_width` 預設就是 36mm，不用改（[API](https://docs.blender.org/api/4.2/bpy.types.Camera.html)） |
| 四元數側傾 | 用 quaternion 沿相機局部 -Z（前向）軸疊加 roll 是正確做法，可以避免 Euler 在急轉拔升時的萬向鎖 |

運鏡本身（貼水 4.5m → 甩尾 → 拔升 250m → 懸停）是典型 FPV 穿越機語言，10 秒 240 幀塞三段動作很緊湊，AI 寫出來的關鍵幀通常要手動修 F-curve 才順。

### ③ 算圖：Colab L4

**L4 規格**：Ada Lovelace、24 GB VRAM、有 RT Core，支援 OptiX（[NVIDIA](https://www.nvidia.com/en-us/data-center/l4/)）。沒找到 Colab L4 跑 Blender OptiX 的實測，**算圖時間未知**，水面反射加 motion blur 加夜景光源都會拖慢 Cycles。

**費用**：官方 FAQ 只說免費版 GPU 受限，沒點名 L4。二手來源說免費版只有 T4，L4 約 1.7~1.9 CU/小時，100 CU 約 US$10，換算每小時約 US$0.17~0.19（[McCormick](https://mccormickml.com/2024/04/23/colab-gpus-features-and-pricing/)）。官方定價頁要登入，沒拿到一手數字。

**Headless 算圖**要在 Python 裡明確開 GPU，不然常常默默用 CPU：

```python
import bpy
prefs = bpy.context.preferences.addons["cycles"].preferences
prefs.compute_device_type = "OPTIX"   # 或 "CUDA"
prefs.get_devices()
for d in prefs.devices:
    d.use = True
bpy.context.scene.cycles.device = "GPU"
```

```bash
blender -b scene.blend -E CYCLES -a -- --cycles-device OPTIX
```

**colab-cli 到底是哪個**

| 名字 | 是什麼 | 能不能開 GPU / 關機 |
|------|--------|-------------------|
| [`google-colab-cli`](https://github.com/googlecolab/google-colab-cli)（指令 `colab`） | **Google 官方**，2026-06 發布，Apache-2.0，Linux/macOS | 能。`colab run` 開新 VM、跑完自動拆；GPU 可選 T4 / L4 / A100 / H100 |
| [`colab-cli`](https://pypi.org/project/colab-cli)（PyPI） | 第三方，本機和 Drive 之間 push/pull notebook | **不能** |
| [Colab MCP Server](https://developers.googleblog.com/en/announcing-the-colab-mcp-server-connect-any-ai-agent-to-google-colab/) | 官方，2026-03 發布 | 要先在瀏覽器開好 notebook，agent 去操作 cell |

所以提示詞「打包 .ipynb 給人在 Colab 跑，再用 colab-cli 關機」組合是錯位的。兩條正確路線擇一：

- **全終端**：官方 CLI 直接 `colab run`（README 說 `colab exec -f` 可以吃 `.ipynb`），跑完 VM 自己拆，根本不需要另外關機。官方部落格沒提 `.ipynb` 和 L4，這兩點只有 README 寫。
- **瀏覽器**：notebook 最後一格放 `from google.colab import runtime; runtime.unassign()`。這個 API 社群常用，但沒找到官方文件。

### ④ 實拍化：video-to-video 模型

| 模型 | 能吃外部影片做 v2v 嗎 | 長度上限 | 備註 |
|------|---------------------|---------|------|
| **Gemini Omni 1.2 Flash** | 能 | 編輯輸入 15 秒，輸出 3~15 秒 | 2026-05 I/O 發布，在 Gemini app 取代 Veo；API 720p 約 US$0.07/秒，無免費額度（[AI Studio](https://aistudio.google.com/docs/models/gemini-omni-flash)） |
| **Kling 4.0** | 能，也能吃參考影片帶運鏡和節奏 | 編輯最多 5 支影片共 30 秒 | 2026-10 正式推出，連白模和深度圖影片都能當參考（[Kling](https://kling.ai/blog/kling-4-ai-video-model)） |
| **Veo 3.1** | **不能**，只能延伸 Veo 自己生成的影片 | 單次 8 秒 | 提示詞列它當 v2v 選項是錯的（[Vertex AI](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/extend-a-veo-video)） |
| Runway Aleph | 能 | 舊版 5 秒，2.0 據第三方說 30 秒 | 提示詞沒列，可當備案 |
| Luma Modify Video | 能 | 官方寫 10 秒 | 剛好卡在上限 |

**鎖住路徑、側傾和地標剪影**這件事做不到百分之百。v2v 模型在快速翻滾和甩尾急轉最容易漂，提示詞寫越細只是降低漂移，不是保證。Kling 4 能吃深度圖影片當參考，這條路比純文字鎖定可靠：Blender 順手多輸出一條 depth pass 給它。

Omni 和 Kling 都有原生音訊，四段音效可以直接寫進 v2v 提示詞，不一定要另外做。

## 照著用的話怎麼改

1. Blender 換 **4.5 LTS**；OSM 匯入改用 Blosm 或 BlenderGIS，地標手動補模型。
2. 記得開 `use_motion_blur`，並在腳本裡明確設 GPU。
3. Colab 二選一：裝 `google-colab-cli` 用 `colab run`，或瀏覽器跑、最後一格 `runtime.unassign()`。別 `pip install colab-cli`。
4. v2v 用 **Gemini Omni 或 Kling 4**，把 Veo 從清單拿掉。多輸出一條 depth 影片給 Kling 當參考。
5. 成片標「© OpenStreetMap contributors」。

## 相關筆記

- [Video Autopilot Kit](video-autopilot-kit.md)
