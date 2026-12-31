# AI Team OS

**你的 AI 不缺工具，缺的是一套帶團隊的方法。**
AI Team OS 是一套從真實日常運作中打磨出來的作業系統：決策標準、派工流程、驗收紀律、記憶治理，全部是 Markdown，複製進你的 agent 就能用。

**Your AI doesn't need more tools. It needs a way to run a team.**
AI Team OS is an operating system distilled from real daily use: decision standards, dispatch workflow, delivery discipline, and memory governance — all in Markdown, ready to drop into your agent.

---

## 解決什麼痛點 / The pain it solves

- AI 每次遇到取捨都要問你，或自己亂選 → **三件套**先寫好標準，它照標準選。
- 免費額度一堆模型閒著，主力 agent 卻自己燒額度做小事 → **強制派工**：公開小事先派免費模型，主力只拆題、驗收、整合。
- 單一模型額度滿就停工等重置 → **換手鏈**：額度低於 20% 自動換備援，整鏈滿才排隊，永不默默停工。
- 做完宣布完成，上線才發現點不開、手機版擠爆 → **完成定義**：真做到＋雙版實測＋真人流程複查＋版控先行，缺一不算。
- 換皮充版本、模擬充真執行、假數字 → **誠實紀律**：真引擎、真機制、真數字，模擬就標明。
- 記憶越記越亂、整理時悄悄弄丟 → **兩層記憶治理**＋GC 只提案、失效兩段式、條目對賬。
- 「免費」服務走到建機才發現要綁卡 → **免費門檻查證**：在真正的建立步驟驗證，不看行銷頁。
- 備援看似很多、故障時一起倒 → **派工治理**：獨立故障域、跨鏈集中度、三態熔斷、Retry Budget、交接信封、品質門與背壓，見 [docs/dispatch-governance.md](docs/dispatch-governance.md)。

## 架構 / Architecture

```
你（老闆，只拍板）
  └─ 主力 agent（總經理：拆題、派工、驗收、整合、紅燈把關）
       ├─ 免費模型群（按能力分流：程式／文案／看圖／生圖／粗篩）
       ├─ 任務板＋台帳（誰做什麼、逾期、待驗收，一目了然）
       └─ 專家會議（定期審各系統，P0 當輪落地）
```

紅燈（付款、刪除、對外發送、改帳號）永遠先給你看、獲同意才做。免費模型只給公開資訊，私人資料不外送。

You (the boss, decisions only) → lead agent (general manager: split, dispatch, verify, integrate, red-line gate) → free models routed by capability, a task board with a ledger, and a recurring expert meeting. Red lines (payment, deletion, outbound sends, account changes) always need your approval first. Free models only ever see public information.

## 三件套 / The three documents

| 文件 | 回答什麼 | Document | Answers |
|---|---|---|---|
| [docs/design-principles.md](docs/design-principles.md) | 怎麼取捨、哪些規則不能破 | design-principles | How to choose; which rules never break |
| [docs/project-goals.md](docs/project-goals.md) | 整個專案和每一部分，怎樣才算成功 | project-goals | What "good" and "done" mean |
| [docs/empirical-research.md](docs/empirical-research.md) | 新點子先對照原則，再找證據實測 | empirical-research | Check ideas against principles, then evidence |

新需求或新點子進來，先對照三件套，再找證據看站不站得住腳，才決定做不做。

## Skills

| Skill | 用途 |
|---|---|
| [design-principles](skills/design-principles/SKILL.md) | 取捨優先序與不能破的規則 |
| [project-goals](skills/project-goals/SKILL.md) | 成功標準與完成定義 |
| [empirical-research](skills/empirical-research/SKILL.md) | 新點子查證實測流程 |
| [free-labor-dispatch](skills/free-labor-dispatch/SKILL.md) | 免費模型強制派工、換手鏈、台帳 |
| [find-a-way](skills/find-a-way/SKILL.md) | 被擋先換路再說做不到 |
| [real-engine-no-reskin](skills/real-engine-no-reskin/SKILL.md) | 真套用不換皮、不灌版本數 |
| [free-tier-provisioning-check](skills/free-tier-provisioning-check/SKILL.md) | 免費服務在建立門檻查證 |
| [delegated-task-brief](skills/delegated-task-brief/SKILL.md) | 派工簡報一次寫完整 |
| [decision-package-presentation](skills/decision-package-presentation/SKILL.md) | 決策清單完整盤點、逐件拍板 |
| [responsive-content-delivery-check](skills/responsive-content-delivery-check/SKILL.md) | 手機＋電腦雙版交付實測 |
| [approved-sample-fidelity](skills/approved-sample-fidelity/SKILL.md) | 核准小樣整體搬進正式版 |
| [simulation-economy-balance](skills/simulation-economy-balance/SKILL.md) | 經營系統經濟閉環檢查 |
| [social-publishing-render-check](skills/social-publishing-render-check/SKILL.md) | 發文後讀回實際呈現核對 |
| [sacred-essence-muse](skills/sacred-essence-muse/SKILL.md) | 兩層記憶治理與 GC |

## 安裝 / Install

把需要的 skill 資料夾複製到你的 agent skill 目錄即可（不同 agent 路徑不同，常見如 `~/.muse/skills/`、`~/workspace/custom-skills/`）：

```bash
git clone https://github.com/vivkersatin/ai-team-os.git
cp -r ai-team-os/skills/* <your-agent-skill-dir>/
cp -r ai-team-os/docs <your-workspace>/   # 三件套全文，改成你的專案
```

Copy the skill folders you want into your agent's skill directory, and the `docs/` folder into your workspace. Then edit the three documents to match your own projects — the principles are the product, the examples are yours to replace.

建議起步順序：先改三件套成你的標準 → 裝 free-labor-dispatch 開始派工 → 裝 empirical-research 管新點子 → 其餘按痛點挑。

## 專家會議流程 / Expert meeting

每隔固定週期（例如每 4 小時或每天）開一輪：

1. 挑一個系統當主題（主要專案優先，其餘輪替）。
2. 派 2–3 位不同免費模型專家各自審查，提 P0／P1／P2 建議，只給公開資訊。
3. 主力 agent 彙整挑 P0，當輪實作、部署、雙版實測複查；P1／P2 進待辦佇列。
4. 記台帳、短報三行：主題、共識 P0、做了什麼上線沒。夜間輪次併晨報，不吵人。
5. 紅燈不自動執行，帶回給你拍板；假狀態的建議（例如沒有真資料卻要做狀態徽章）擋下列待辦。

Every cycle: pick one system, have 2–3 free models review it with P0/P1/P2 proposals, implement the consensus P0 in the same round, verify on phone and desktop, log it, and report three lines. Red lines come back to you; fake-state proposals get blocked.

## 更新紀錄 / Changelog

- **2026-12-31**：派工治理升級——公開／私用拆分、獨立備援與故障域、P0–P3 與三資源池、三態熔斷與 Retry Budget、交接信封與副作用分級、品質門與冪等任務狀態、能力登記表 TTL、輕量 Orchestrator、背壓／恢復／配置治理／告警處置；設計收斂，架構凍結，只針對可重現故障小幅迭代。詳見 [docs/dispatch-governance.md](docs/dispatch-governance.md)。

## 致謝 / Credits

三件套（design-principles／project-goals／empirical-research）的靈感來自 @ailazytech 土豆姊在 Threads 分享的「最後三個 skill」概念，我們照自己的實作經驗寫成文件與 skill，謝謝啟發。

The three-piece framework (design-principles / project-goals / empirical-research) was inspired by @ailazytech's Threads post on the "final three skills"; the documents and skills here are our own implementation. Thanks for the spark.

## 授權 / License

MIT — 見 [LICENSE](LICENSE)。find-a-way 與 sacred-essence-muse 為概念改寫，出處註明於各自 SKILL.md。

MIT. See [LICENSE](LICENSE). find-a-way and sacred-essence-muse are concept rewrites with sources noted in their SKILL.md files.
