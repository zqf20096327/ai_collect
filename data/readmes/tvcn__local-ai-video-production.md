# 本地 AI 做视频开放课程与实战片场 / Local AI Video Production

> TVCN 的开源 AI 视频内容仓，只对应 **AI 做视频站**（ai.tvcn.org）：**152 篇中英双语 Markdown（76 对，18 个栏目）**，覆盖本地优先的 AI 视频生产、AI 短剧、短视频、工作流、模型选型、工具、排障与交付。两大主体：
>
> 1. **实战片场 Studio V2**——围绕 50 秒横屏主样片《渡口的灯》（The Ferry Lamp）的 10 个工位中英 40 页教材、24 个模板、38 张原创图解、4 个 ComfyUI 工作流、8 份基准文件与可下载样例包。
> 2. **本地 AI 视频管线库 P0–P14**——15 条片型管线中英 30 页逐工位选型（每条 10 工位、5 步开工顺序、候选对比、主选/零条件降级/取舍与验收），并全部在本地跑出真实样片：75 个分支成片、15 组 LTX-2.5 vs MiniMax H3 同首帧 5 秒 A/B、45 张真实图像模型分镜对照（Qwen-Image 2512 / Z-Image Turbo / MOSS-Image）。样片与对照资产共 181 个文件（约 662 MB），通过 [AI 做视频站管线库](https://ai.tvcn.org/pipelines/) 与 [GitHub Release](https://github.com/tvcn/ai-video/releases/tag/ai-pipelines-2026-12-28) 提供，源目录 `pipelines/assets/` 不随内容仓提交。
>
> 关键词：local AI video production · local-first AI video · local AI video pipeline · AI short drama · ComfyUI · Ollama · LTX-2.5 · MiniMax H3 · Qwen-Image · text-to-video · video generation · bilingual course。

本仓是 [TVCN](https://tvcn.org/) 的开源内容仓之一，只对应 AI 视频内容：

- AI 做视频：<https://ai.tvcn.org/>（含 [实战片场 Studio](https://ai.tvcn.org/studio/) · [50 秒主样片与实跑记录](https://ai.tvcn.org/studio/run/) · [样例包下载](https://ai.tvcn.org/studio/downloads/)）
- 主站入口：<https://tvcn.org/>
- 姊妹内容仓：
  - 学视频：[video-production-course](https://github.com/tvcn/video-production-course)
  - 影像史：[visual-media-history](https://github.com/tvcn/visual-media-history)
  - 看视频指南与直播/短剧数据：[video-watch-guide](https://github.com/tvcn/video-watch-guide)
  - 免费可商用视频素材与许可：[free-video-resources](https://github.com/tvcn/free-video-resources)

## 目录结构

```text
local-ai-video-production/
├─ studio/{zh,en}/                实战片场 Studio V2：10 个工位中英各 20 页（40 页）
├─ studio/assets/studio/          模板 24 · 图解 38 · 工作流 4（另模型清单/说明 2）· 基准 8 · 样例 71 · 下载 6 · 脚本 6
├─ pipelines/{zh,en}/             15 条管线中英各 15 页（30 页）：10 工位选型、取舍、验收与常见失败
├─ pipelines/assets/P0..P14/      本地实跑样片（.gitignore 排除，约 662 MB，经 AI 站与 Release 托管）：主片 · English cut · 双旗舰交换 · 竖屏 · 零条件 · A/B 锚点 · 图像对照
├─ pipelines/{flows,samples,branches,comparisons}/  逐工位、样片、分支、对照结构化数据
├─ pipelines/{atlas,coverage,index}.json            模型全景与覆盖统计
├─ start/ drama/ short/ workflow/ models/ tools/ brand/ explainer/
├─ music-video/ travel/ fix/ knowledge/ deliver/ lab/ articles/ about/
├─ assets/                        图解、官方公开页截图、示例素材与模板
├─ index.json                     机器可读索引（152 条：76 中文 + 76 英文）
├─ README.md                      本文件
└─ LICENSE                        内容许可（CC BY-SA 4.0）
```

> 旧仓 `video-production-course/ai/` 的全部内容与提交历史已迁入本仓根目录，不再套一层 `ai/`；旧仓的学视频内容保留在 [video-production-course](https://github.com/tvcn/video-production-course)。

## 怎么读

- **先判断路线**：从 [`start/zh/route.md`](start/zh/route.md) 开始，判断走本地、云还是混合；再看硬件预算与许可核对。
- **想跟着固定项目走完整条本地流程**：从 [`studio/zh/index.md`](studio/zh/index.md) 进入实战片场 Studio，按 [`choose.md`](studio/zh/choose.md) 选路线，跟 10 个工位（立项、故事、剧本、分镜、定妆与关键帧、声音、镜头生成、剪辑、字幕混音导出、交付归档）做到 `deliver.md`；实跑与成片在 [`run.md`](studio/zh/run.md)，模板、工作流和资料包在 `studio/assets/studio/`。
- **想按片型找一条能出片的完整管线**：从 [`pipelines/README.md`](pipelines/README.md) 或管线总入口进入 P0–P14；每条管线有 10 工位完整选型、真实样片（主片 + English cut + 双旗舰交换 + 竖屏 + 零条件栈）、5 秒同首帧 LTX-2.5 / MiniMax H3 A/B，以及真实分镜图像模型对照。许可与取舍先看主站模型全景与 `generator/v5/data/local-model-license-registry.json`。
- **按任务查找**：短剧看 `drama/`，短视频看 `short/`，模型看 `models/`，工具看 `tools/`，排障与交付看 `fix/`、`deliver/`，知识与技巧看 `knowledge/`。
- **英文阅读**：每个栏目下都有 `en/` 目录；中英页面按 `translation_key` 配对，英文页按英语读者习惯独立成稿，不是逐字翻译。
- **按索引找**：[`index.json`](index.json) 记录每篇的 `lang`、`v5_site`、`v5_section`、`title`、`summary`、`slug`、`file`、`diagram`、`level` 与 `deep_minutes`；`repo` 与 `content_site` 均为 `local-ai-video-production`。

### 课程 frontmatter 约定

每篇 Markdown 顶部包含：

| 字段 | 含义 |
| --- | --- |
| `title` / `summary` | 标题与摘要 |
| `lang` / `slug` / `section` | 语言、唯一 slug（如 `start-route`）、所属栏目 |
| `level` / `deep_minutes` | 难度（beginner / intermediate / advanced）与预计阅读分钟 |
| `diagram` | 首张原创图解的仓库相对路径（无则为空） |
| `license` / `source_url` | 许可与原始页面地址 |
| `legacy_path` / `translation_key` | 旧站路径（保持链接不失效）与中英配对键 |
| `hero_eyebrow` / `updated` / `task` / `meta` | 页面眉题、编辑日期、任务卡与页面元信息 |

正文是标准 Markdown：标题、段落、表格、列表、提示词代码块、图片与相对链接。站内链接写成相对 `.md` 路径，在 GitHub 上可直接跳转；站点构建时会还原为正式 URL。

## 内容标准

- **出版级编辑**：每篇先给可执行步骤与验收清单，再给参数、成本、失败排查与参考来源；不写空泛的“AI 味”套话。
- **本地优先**：路线、模型、硬件与工作流以本地部署、本地出片为主线，云端付费只作卡点补位；许可与商用边界逐条核对，模型与素材优先公有领域、Apache-2.0 / MIT 等宽松许可。
- **可复现**：工具/模型页面写清价格口径、限制、许可与最后核对日期；价格与可用性会变，执行前以官方页为准。
- **中英成对**：按 `translation_key` 做中英配对索引；英文页按英语读者习惯独立写作，不逐字直译。
- **实战片场口径**：Studio V2 主样片《渡口的灯》为 50 秒横屏（1920×1080 / 24fps / 10 镜 / 5 句旁白 / 零对白）；模型与素材许可、限制与实测记录见 `studio/` 页面及 `studio/assets/studio/sample/logs/license-ledger.csv`。

## 如何贡献

1. 修错别字、补来源或更新过期信息：请直接提 Pull Request，并在说明里附官方链接与核对日期。
2. 新增文章：在对应 `<栏目>/<语言>/` 下新建 `.md`，同步更新 `index.json`，保持 frontmatter 字段完整；Studio 页面由 TVCN 的 `sync-studio-index.mjs` 从 Markdown frontmatter 同步索引。
3. 新增图解：放入 `assets/diagrams/`（Studio 图解在 `studio/assets/studio/diagrams/`），在正文用相对路径引用。
4. 不要提交广告、无来源断言、侵权图片、未核验许可的模型/素材，或从其他网站整段复制的内容。

## 许可

- 文字、课程内容与原创图解：**CC BY-SA 4.0**（见 [LICENSE](LICENSE)）。
- `assets/` 与 `studio/assets/` 中的官方公开页截图、示例素材、模板与样例成片：仅用于来源说明与教学引用，版权归原权利人；模型与素材许可见对应页面与许可台账，转载或商用前请自行核对。
- TVCN 名称与标识不在 CC BY-SA 4.0 授权范围内。

---

## English

Open **local-first AI video production** curriculum and studio from TVCN: **122 bilingual Markdown pages** (61 zh/en pairs across 17 sections) covering route planning, AI short dramas, short videos, workflows, models, tools, troubleshooting and delivery. The centrepiece is **Studio V2**, a ten-station bilingual track (40 pages) built around the 50-second landscape main sample *The Ferry Lamp*, with 24 templates, 38 original diagrams, 4 ComfyUI workflows (6 files in the workflow pack including the model manifest and README), 8 benchmark files and downloadable starter/sample packs. Every page is plain Markdown with frontmatter, tables, checklists and relative links that work on GitHub. Chinese and English pages are paired by `translation_key` but edited for their own readers. Content is licensed CC BY-SA 4.0; tools, prices, models and licences follow their official pages. Sister repositories: [video-production-course](https://github.com/tvcn/video-production-course), [visual-media-history](https://github.com/tvcn/visual-media-history), [video-watch-guide](https://github.com/tvcn/video-watch-guide), [free-video-resources](https://github.com/tvcn/free-video-resources).