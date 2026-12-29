# Agent Skills

本分類收錄 5 篇研究筆記。

## 設計

| 日期 | 筆記 | 摘要 |
| --- | --- | --- |
| 2026-12-29 | [Agent Sprite Forge（2D 遊戲素材 Skill 組）](../skill-agent-sprite-forge.md) | 一包五個 skill，把一句需求變成 2D 遊戲的角色、動畫、地圖和可玩頁面。圖由 Codex／Grok／Antigravity 或 API 畫，Python 負責去背、對位、檢查和匯出。審查 🟡：沒發現惡意行為，但環境裡有 API key 就會直接付費生圖，預設沒有上限 |

## 自動化

| 日期 | 筆記 | 摘要 |
| --- | --- | --- |
| 2026-06-11 | [social-post](../skill-social-post.md) | 駱君昊（Hao）的 Claude Code skill：學使用者 FB 語氣 → 排 14 天內容日曆 → 透過 Claude in Chrome MCP 自動發到 FB/IG/Threads/X；內建「發佈前必打『確認』」硬安全閘，首發即 72K 觸及的實證 viral 框架（v1.0.1：R1-R35 規則 + F1-F27 公式 + 4 種 Mode） |
| 2026-06-08 | [book-to-skill（書轉 Skill 產生器）](../skill-book-to-skill.md) | 把任何技術書/文件（PDF、EPUB、DOCX…）轉成結構化 Claude Code skill，隨用隨查 |

## 研究

| 日期 | 筆記 | 摘要 |
| --- | --- | --- |
| 2026-06-05 | [research（研究筆記產生器）](../skill-research.md) | 本站自用的研究筆記產生器 skill：搜集資料 → 結構化筆記 → 更新索引 → 部署 |

## 其他

| 日期 | 筆記 | 摘要 |
| --- | --- | --- |
| 2026-11-12 | [socratic-tutor（Jane Street 蘇格拉底家教 Skill）](../skill-socratic-tutor.md) | Jane Street 開源的第一個 agent skill：把 LLM 變成嚴格的蘇格拉底式家教，先診斷程度、拆 0-5 級技能地圖，一次只問一題、答錯不給答案、穿插無預警複習，全部子技能到 4/5 才結業；純 prompt、沒有任何程式碼 |
