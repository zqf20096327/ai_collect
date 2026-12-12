# interactive-film-game

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

把**一本小说**或**一句话灵感**做成**能上传 TapTap 发布的互动影游**：

```
选画风 → 改编分析 → 时长规划 → 互动剧本 → 分支模拟 → 视觉圣经 → 分镜
→ 图片/视频提示词 → RunningHub / 本地 ComfyUI 生成 → 打包 → 上传 TapTap
```

画风不是一张贴在项目上的标签：选中的 22 款预设之一会经**统一提示词构建器**进入人物、场景、
分镜、图片、视频任务，并随任务与资产留档。见 `docs/style-library.md`。

最终交付物是一个 zip 包体，用 `taptap-cli upload-h5-package` 直接上传，不需要服务器、不需要引擎工程。

## 创作者工作台（日常入口）

双击 **`启动器.pyw`**，或跑 `python ifg.py ui`，浏览器打开的是一个**创作者工作台**，不是任务监控台：

**首页就是开工的地方**

- 大输入框写一句话（谁、在什么处境、要做什么选择）；
- 一行选完题材 / 时长 / 制作模式 / 画风 / 编剧风格 / 导演风格；
- 点「开始生成」，自动建项目、跑完整流水线，并切到详情看实时日志；
- 目录名与项目 ID 留空会自动生成，收在「高级选项」里。

**下面是「我的作品」**

每张卡片有封面（取成片第一帧）、状态角标（可试玩 / 生成中 / 待确认 / 失败）、任务进度条，以及「▶ 试玩」「进度与任务」两个按钮。点进详情才看得到任务明细、QA、日志与构建。

**随机灵感**

输入框上方有「🎲 随机灵感」，点一下直接填一条创意。两套来源：

- 没接文本模型：从内置的 20 条高概念池里抽（具体职业 + 具体异常 + 具体代价，不是「平行宇宙」那套）；
- 接了文本模型：每次抽三个元素（身份 × 异常 × 代价）塞进提示词，让模型按「一句话、必须落到具体人事物、结尾必须有选择」来写。
  模型超时或没 Key 会自动回落本地池，只标注来源，不弹错误。

**接口设置**

右上角「接口设置」按作品配三类接口：

| 槽位 | 可选类型 | 说明 |
| --- | --- | --- |
| 文本模型 | `openai_compatible` / `mock` | 剧本润色与随机灵感；不配用规则引擎 |
| 生图模型 | RunningHub 工作流 / AI 应用 / 闭源模型 / ComfyUI / mock | 人物参考、场景、关键帧 |
| 视频模型 | 同上 | 分镜片段，成本最高 |

**本地 ComfyUI 只需要工作流 JSON 路径**：地址默认 `http://127.0.0.1:8188`、没有鉴权，不填 URL 也不填 Key。
保存时会读工作流把注入点（prompt / negative / width / height / seed）自动识别出来写进 `node_map`，
不用手工对节点 ID；识别不到的字段会留空并在 `ifg doctor` 里提示。

下拉切换类型会动态出现必填项（工作流 ID / AI 应用 ID / 接口路径 / 工作流 JSON 路径 / Base URL）。
**密钥只存本机** `build/launcher/secrets.json`，项目的 `project.config.json` 里只写 `api_key_env` 这个名字，
生成任务启动时以环境变量注入。所以配置可以入库，密钥不会。

**详情页**（点卡片进入）

- 看：试玩成片 / 制作中心 / 剧情画布 / 系统浏览器打开；
- 跑：继续生成 / 自动质检 / 构建 H5 / 穷举结局 / 任务列表；
- 待确认与失败任务直接在这里确认或重试；日志实时回传。

服务只监听 `127.0.0.1`；重复双击不会起第二份（检测到已运行就直接开浏览器）。

| 文件 | 用途 |
| --- | --- |
| `启动器.pyw` | 双击启动，走 pythonw，没有黑窗 |
| `启动器命令版.py` | 双击启动，日志打在控制台；排错时用这个 |
| `python ifg.py ui` | 命令行等价写法（`--port` / `--no-open`） |

pythonw 静默启动时的异常会写到 `build/launcher/launcher.log`。

## 打开界面（先看效果）

这个项目**没有"先启动一个 Web 服务"这一步**：所有界面都是离线单文件 HTML，双击就能用，
不需要 npm、不需要服务器、不需要数据库。素材走相对路径，**整包一起搬走**也能跑。

| 想看什么 | 直接双击 |
| --- | --- |
| 玩成片（全屏互动影游） | `examples/production-rain/11-release/staging/RAIN01/index.html` |
| 制作进度与任务状态 | `examples/production-rain/00-production/production-center.html`（右上角「▶ 试玩成片」直接跳进游戏） |
| 剧情画布（节点/连线/任务） | 先跑一次 `ifg canvas`，再双击 `examples/production-rain/12-build/canvas.html` |
| 22 款画风选择页 | `python ifg.py styles --picker --open` |

命令行等价写法：

```bash
# 玩成片：打印入口 / 直接打开 / 起本地服务器（手机同 WiFi 可看）
python ifg.py play --project examples/production-rain
python ifg.py play --project examples/production-rain --open
python ifg.py play --project examples/production-rain --serve --port 8080

# 制作中心（右上角带试玩入口）
python ifg.py production --project examples/production-rain --open

# 剧情画布
python ifg.py canvas --config examples/production-rain/project.config.json \
  --story examples/production-rain/04-graph/story.json
```

游戏内快捷键：`1–4` 选项、`空格` 继续、`A` 自动、`M` 静音、`R` 重开。
注意：这是**浏览器里的 H5**，不是原生 App；手机上用 `--serve` 后访问
`http://<本机IP>:8080/index.html`。

## 第四阶段：一句话 → 可玩 H5 的自动制作

前三阶段解决"能编辑、能出提示词、能选画风"。第四阶段把中间所有人工步骤收进一条可追踪的任务流水线：

```bash
python ifg.py produce \
  --project examples/production-rain \
  --premise "暴雨夜，一名年轻女记者收到已经失踪三年的妹妹发来的语音。她调查城市中的一栋废弃公寓，逐渐发现自己的记忆也被篡改了。玩家需要选择相信警方、相信恋人，或者独自调查真相。最终走向不同结局。" \
  --project-id RAIN01 --genres "悬疑,爱情" --seconds 360 \
  --mode standard --style surrealist-cinema
```

它依次完成：创意解析 → 剧本 → 游戏策划 → 剧情节点图 → 视觉圣经 → 人物/场景设计 → 分镜
→ 媒体任务 → 连续性检查 → 游戏组装 → 自动质检 → H5 构建，产出：

```
examples/production-rain/
├── 00-production/workflow.json          任务 DAG：状态、依赖、输入指纹、耗时、错误
├── 00-production/production-center.html 制作中心（真实状态，没有假进度条）
├── 04-graph/story.json                  20 节点 / 3 结局 / 3 条可达路径
├── 05-visual/visual-bible.json          角色、场景、镜头、色彩、光线
├── 07-shots/storyboard.json             40 个镜头 / 34 个视频片段，含景别/机位/运镜/提示词
├── 08-media/assets.json                 资产台账（使用位置、版本、MIME、尺寸）
├── 10-build/qa-report.json              PASS：0 错误 / 0 警告 / 选项覆盖 6/6
└── 11-release/RAIN01-1.0.0.zip          解压后 `python -m http.server` 可直接玩
```

### 全屏画面内交互

播放器不是“上面画面、下面文字、再下面按钮”的网页，而是全屏 FMV：

- 视频/关键帧 `object-fit: cover` 铺满视口，没有独立文字区；
- 字幕按片段时间叠在画面底部，带说话人；
- 选择点压暗画面，选项直接浮在画面下半部，数字键 1–4 可选；
- 线索/道具是画面内卡片；结局是覆盖层，隐藏 HUD；
- 一场戏拆成 1–4 个 5–9 秒片段，运行时顺序播放、交叉淡入；
- 视频缺失时降级为本段首帧缓推、场景参考图、占位卡，画面标明当前层级。

### 编剧风格 / 导演风格 / 碎片化片段

三种风格层分开，不互相覆盖：

| 层 | 决定什么 | 数量 | 命令 |
| --- | --- | --- | --- |
| 画风（已有） | 画面介质与原始提示词 | 22 款 | `ifg styles` |
| 编剧风格 | 结构、台词规则、选择语法、结局气质 | 6 款 | `ifg creators` / `--writer-style` |
| 导演风格 | 景别序列、机位、构图、运镜、剪辑、片段时长 | 6 款 | `--director-style` |

```bash
python ifg.py creators
# 编剧：hook-mystery / romance-comedy / palace-intrigue / spy-thriller / youth-growth / noir-melancholy
# 导演：neon-noir / handheld-intimacy / classical-coverage / static-tableau / doc-follow / costume-opera

python ifg.py produce ... --writer-style hook-mystery --director-style neon-noir
```

不指定时按题材推断：古装权谋 → 古装权谋 / 古装大戏；爱情 → 手持近身；谍战 → 谍战潜行；默认悬疑 / 霓虹黑色。

`produce` 建项目时默认开启**碎片化模式**：一场戏按 `clip_seconds`（5–7 秒）拆成 1–4 段，
逐段生成、逐段回退，运行时顺序拼成一场戏。标准示例 20 个节点拆出 34 个视频片段。

标准模式在剧本、策划、节点图、视觉圣经、分镜 5 处停下等人确认：

```bash
python ifg.py jobs --project examples/production-rain --list
python ifg.py jobs --project examples/production-rain --approve story.script
python ifg.py bible --project examples/production-rain --confirm
```

`--mode fast` 关闭审核点，只生成参考图、关键镜头和最多 2 条视频；其余镜头用关键帧/场景图回退，仍然可玩。

详细设计见 `docs/production-pipeline.md`，审计结论见 `docs/audit-phase4.md`。

## 交付物长什么样

```
dist/taptap/
├── SevenFloorEP01-1.0.0.zip      ← 上传包体
│   └── SevenFloorEP01/           ← 第一级唯一文件夹（纯英文数字）
│       ├── index.html            ← 入口
│       ├── meta.json             ← 版本信息
│       └── raw/                  ← 全部素材
├── package-report.json           ← 8 项自检结果
├── preview/                      ← 运行截图
└── materials/                    ← 商店资料
    ├── icon-512.png              ← 512×512 图标
    ├── store-copy.md             ← 简介/特色/开发者的话
    ├── privacy-policy.md         ← 隐私政策
    └── screenshots/              ← 截图
```

上传步骤与发布规范见 `docs/taptap-publish.md`。

## 五分钟跑通（不花钱）

```bash
# 0. 选画风（22 款精选；也可只生成选择页在浏览器里挑）
python ifg.py styles --picker --open
python ifg.py init --config project.config.json --seconds 300 --style suspense-film

# 1. 配置（默认 mock，不联网不计费）
#    已有项目换画风：python ifg.py styles --config project.config.json --set cyberpunk

# 2. 时长预算
python ifg.py plan --config project.config.json

# 3. 生成任务清单
python ifg.py handoff --config project.config.json \
  --story examples/sample-story.json \
  --prompts examples/sample-prompt-pack.md

# 4. 先看计划，再执行（mock 产出占位文件）
python ifg.py render --config project.config.json --dry-run
python ifg.py render --config project.config.json

# 5. 画布：看剧情、画风与每个镜头的任务状态
python ifg.py canvas --config project.config.json --story examples/sample-story.json

# 6. 验证每个结局都走得到
python ifg.py simulate --story examples/sample-story.json

# 7. 打成 TapTap 包体
python ifg.py package --config project.config.json \
  --story examples/sample-story.json \
  --name SevenFloorEP01 --version 1.0.0
# → dist/taptap/SevenFloorEP01-1.0.0.zip
```

mock 产出的是**占位文件**（SVG 与 `.mp4.placeholder`），状态标为 `mock`，包内会显示占位卡。目的是验证流程，不是出片。

## 接真实模型

| 类型 | 用在哪 | 需要 |
| --- | --- | --- |
| `runninghub_workflow` | 已有 ComfyUI 工作流，云端批量跑 | `workflow_id` + `RH_API_KEY` |
| `runninghub_app` | 已发布成 AI 应用 | `webapp_id` + `RH_API_KEY` |
| `runninghub_model` | 平台闭源模型 | `endpoint` + `RH_MAGIC_KEY`（企业共享 Key） |
| `comfyui` | 本机/局域网 GPU | `base_url` + API 格式工作流 |
| `openai_compatible` | 文本阶段（剧本台词润色，可选） | `base_url` + `model` + 环境变量名 |

文本模型是可选项，不配就使用确定性剧本；配置后只改写台词，不改结构，失败会自动回落：

```json
"providers": {
  "text": {
    "type": "openai_compatible",
    "base_url": "http://127.0.0.1:8000/v1",
    "model": "your-model",
    "api_key_env": "TEXT_API_KEY"
  }
}
```

配置片段抄 `templates/providers/`。密钥只放环境变量：

```bash
setx RH_API_KEY "你的会员Key"
setx RH_MAGIC_KEY "你的企业共享Key"
```

然后过门禁、小批量试跑、全量：

```bash
python ifg.py intake --config project.config.json --probe
python ifg.py render --config project.config.json --limit 3
python ifg.py render --config project.config.json
```

## 命令一览

| 命令 | 作用 |
| --- | --- |
| `init` | 生成配置骨架（默认 mock），可带 `--style` 指定画风 |
| `styles` | 看 / 切 22 款精选画风，改补充要求，生成离线选择页 |
| `canvas` | 剧情画布：平移缩放、节点任务状态、画风继承 |
| `analyze` | 分析小说/短故事，给改编参数 |
| `plan` | 时长预算；带 `--story` 时做实测比对 |
| `board` | 把剧情拆成镜头，产出 `storyboard.json`（资产 ID、复用候选、待办清单） |
| `prompts` | 生成/检查提示词包 `prompts.json`；`--check` 只挑错 |
| `validate` | 剧情结构校验 |
| `audit` | 叙事体检：无效选择、信息不足、结局同质、变量只写不读 |
| `doctor` | 六道体检一次跑完，给出下一步 |
| `simulate` | 穷举路径，验证每个结局在条件求值下可达 |
| `intake` | 启动门禁：生成能力与密钥确认 |
| `handoff` | 剧情 + 提示词 → 生成任务清单 |
| `render` | 执行生成（`--dry-run` / `--only` / `--limit` / `--force`），产物自动初筛 |
| `review` | 看待确认清单，逐条确认或打回（打回必须给理由）；`--recheck` 按当前规则重算初筛结论 |
| `player` | 生成单文件网页（本地预览） |
| `package` | **打包成 TapTap H5 包体（zip）** |
| `status` | 查看任务状态与产物齐全度 |
| `reset` | 重置状态并清理产物目录 |
| `produce` | **一句话 → 剧本 → 节点 → 视觉圣经 → 分镜 → 媒体 → 组装 → QA → H5** |
| `jobs` | 任务管理：列表/详情/重试/取消/确认/打回/失效/暂停 |
| `script` | 剧本与节点台词漂移检查；`--set-line` 一次改两份 |
| `bible` | 查看/确认视觉圣经 |
| `qa` | 查看自动质检报告（七组检查 + 选项覆盖率） |
| `build` | 重新构建 H5 包并输出构建报告 |
| `production` | 生成离线制作中心（真实任务状态） |
| `creators` | 查看 6 款编剧风格与 6 款导演风格 |
| `ui` | **打开本地启动器**（看 / 跑 / 建 一个页面） |
| `play` | 打开可玩的 H5 成片（`--open` 用浏览器开，`--serve` 起局域网服务） |
| `assets` | 资产台账：搜索/类型筛选/未引用/替换/删除守卫 |

## 时长口径

按 **全部路径总时长** 规划：所有唯一节点时长之和。同一节点被多条路径复用时只计一次。

因此**玩家单周目时长约为总时长的 60%–75%**。设 20 分钟，一次通关约 12–15 分钟。

## 目录

```
SKILL.md                     Agent 指令：边界、门禁、流程、打包规范
ifg.py                       命令行入口
启动器.pyw                   双击启动器（无控制台窗口）
启动器命令版.py              双击启动器（带日志，排错用）
data/                        22 款画风 + 6 款编剧风格 + 6 款导演风格
agent/                       工具链
  config.py                  配置与密钥（只读环境变量）；项目画风块
  styles.py                  画风库查询服务 + 项目级风格配置
  style_prompts.py           统一提示词构建器（StylePromptComposer）
  style_import.py            画风解析与核验（导入脚本的纯逻辑层）
  style_picker.py            离线画风选择页生成
  canvas.py                  剧情画布生成
  launcher.py                本地启动器：项目扫描 / 任务子进程 / 静态代理
  intake.py                  启动门禁
  source_analysis.py         小说分析
  runtime_plan.py            时长规划与实测
  storyboard.py              分镜层：节点拆镜、资产 ID、复用候选、待办
  prompting.py               提示词层：收口 prompts.json、补位、自检
  bible.py                   视觉设定库：角色锚点、场景光位、风格
  review.py                  产物验收与人工确认
  audit.py                   叙事体检
  doctor.py                  六道体检汇总
  handoff.py                 任务清单与提示词解析
  render.py                  执行器（拓扑/重试/预算/续跑）
  simulate.py                路径穷举（结局可达性）
  player.py                  全屏 FMV 播放器（画面内字幕/选项 + 片段拼装 + 媒体回退）
  packager.py                TapTap H5 打包 + 自检 + 商店物料
  creator_styles.py          编剧/导演风格库（6+6 款）
  workflow.py                任务 DAG 引擎（状态/幂等/重试/失效传播）
  crew.py                    12 个专业 Agent + ProductionOrchestrator
  story_forge.py             创意 → 结构化剧本 → 游戏策划（确定性规则引擎）
  story_graph.py             剧本 → story/1.0 节点图 + 差异保护
  script_sync.py             剧本与节点台词双向同步/漂移检测
  visual_bible.py            visual-bible/1.0：画风继承 + 角色/场景/镜头规范
  shotplan.py                分镜执行：景别/机位/运镜 + 图片与视频提示词
  assets.py                  资产台账（使用位置/版本/MIME/删除守卫）
  game_assembler.py          GameDefinition + Video→AnimatedImage→Fallback 解析
  qa.py                      七组自动质检 + 选项覆盖率 + 安全修复
  release.py                 独立 H5 包（data/manifest/README）+ 静态服务器实测
  production_ui.py           离线制作中心（真实任务状态）
  providers/                 RH 工作流 / RH 应用 / RH 模型 / ComfyUI / mock
references/                  改编法、时长规划、接入规范、schema、提示词、审查清单
templates/                   配置、圣经、剧情、镜头、提示词、四类 provider 片段
examples/                    示例小说、16 节点剧情、完整提示词包、production-rain 自动制作项目
dist/taptap/                 交付产物（包体、自检报告、商店物料）
scripts/import_style_presets.py  画风导入（原子写入、可重复执行、异常不覆盖）
tests/                       371 个回归测试（含 HTTP 打桩、播放器 JS 逻辑、画风专项、制作链路，全离线）
docs/                        规格、架构、验收、接入记录、TapTap 上传指南、审计、制作链路
```

## 示例项目

`EP01《第七层没有灯》`：原作短篇 1119 字 → 16 节点、2 结局、3 变量、5 个视频、11 张图，全部路径 266 秒（目标 300 秒）。
示例项目默认画风 `cinematic`（电影超写实）；`ifg styles --set` 可随时换，已有素材不会被覆盖。

双结局路径（`simulate` 实测）：

```
E01  9 步  N001 → N002 → N003 → N004 → N007 → N008 → N009 → N010 → N011 → E01
E02  9 步  N001 → N002 → N003 → N004 → N007 → N008 → N009 → N010 → N012 → E02
```

`examples/production-rain` 是第四阶段的固定样板：一句话 → 20 节点 / 3 结局 / 6 款编剧风格 / 6 款导演风格
→ 40 个镜头 / 34 个视频片段 / 77 条提示词 / 77 个资产 → 90 个任务全部成功 → QA PASS
→ 全屏画面内选项的可独立 H5 包。

```
$ python ifg.py simulate --story examples/production-rain/04-graph/story.json
E01  10 步 …
E02  12 步 …
E03  11 步 …
结论：所有结局均可达，无死路。

$ python ifg.py qa --project examples/production-rain
QA：PASS  错误 0  警告 0  检查项 6
  选项覆盖 6/6

$ python ifg.py build --project examples/production-rain
构建：暴雨回声 v1.0.0
  包体 examples/production-rain/11-release/RAIN01-1.0.0.zip
  文件 81  体积 0.27 MB
  视频 0  图片 40  回退 0
  就绪 是
```

ZIP 解压后起静态服务器，用无头 Chromium 实际试玩：三条路径分别到达「可核对的那一夜」「空白的那一页」「留在雨里」，无 JS 错误。

## 验证状态

```
$ python -m unittest discover -s tests
Ran 371 tests
OK

$ python scripts/import_style_presets.py
导入 22 款（真人影视 12 / 2D 动画与插画 7 / 3D 动画 3）
核验 总数 22/22  ID 唯一 22/22  Key 唯一 22/22  中英文提示词齐备 22/22
```

- 第四阶段链路：`produce` 单命令完成 90 个任务（含 78 个逐资产媒体任务），标准模式 5 个人工确认点，QA 0 错 0 警；
- 交付包 10 项自检全过，其中 `static_server_start` 是真起 HTTP 服务取页面；解压后可直接 `python -m http.server` 游玩；
- 播放器运行时已支持 9 种节点、媒体回退链、单槽存档与续播；无头 Chromium 实测三个结局可达；
- 四类图片/视频适配器**只有 HTTP 打桩测试，未真机联调**——需要你的 Key 与工作流；
- **文本阶段是确定性规则引擎，不是 LLM**：结构、条件、分支可校验，文采需人工过一遍；
- **语音/音效 Provider 未实现**，运行时只有音频通道，没有任务来源；
- 包内素材为 mock 占位，**技术上可上传，内容上不可提交审核**；
- 22 款画风已接入人物/场景/分镜/图片/视频任务，并由 Mock Provider 验证提示词与元数据传递；
  **真实模型出图尚未验证**（缺 Key）；
- 源文件里有 6 款画风的「中文提示词」本身就是英文，属服务端原文，未做机器翻译；
- 画风选择页的 22 张预览图尚未生成，当前统一用明确标注的占位图。

## 已知限制

- 存档是**单槽、按项目 ID 隔离、存在浏览器 localStorage**：清缓存即丢，不支持多存档与云存档。
- 打包形态是 **H5/网页游戏**。需要 APK（离线安装、TapTap 登录、云存档、内购）时，要另做 WebView 壳工程；本机无 Android SDK，未提供。
- 提示词包结构有硬约定：每个资产一个三级标题 + 一个引用块。结构不符时 `handoff` 报提示词缺失，不猜。
- `runninghub_model` 的响应结构因模型而异，需按模型文档填 `payload_template` 与 `task_id_path`。
- ComfyUI 必须用 **API 格式**工作流（`Save (API Format)`）。
- 资质（软著/版号/实名防沉迷）需开发者自行办理，工具不涉及。
- 生成结果的视觉质量仍需人工核对验收标准，工具不替人做审美判断。
- 画风只有**项目级**默认选择，暂不支持单节点覆盖；换画风不会重跑历史素材，只标 `style_drift`。
- 文本阶段是**确定性规则引擎**，不是大模型：同输入必得同输出，结构可校验，文采需要人或外部模型再加工。
- 连续性检查是**规则与元数据级**，没有视觉识别；报告里明确写 `vision_model_used: false`。
- 上游失效传播是**任务级 + 媒体提示词指纹**，改一个角色会重跑整条分镜，而不是只失效他出现的镜头。
- 制作中心是离线只读页：能看真实状态、复制命令，**不能在页面里直接点执行**。
- 没有可视化节点编辑器；改结构要改 `story.json`，改台词用 `ifg script --set-line`。
- 语音/音效/BGM 未接入 Provider；运行时保留了音频通道，但没有任务来源。
- 普通 H5 包**不等于能过所有平台审核**；TapTap / 字节系接入需按各自当前官方文档另做 Adapter。

## 许可证

本项目采用 [GNU General Public License v3.0](LICENSE) 发布。

简单说清它意味着什么：

- 你可以自由使用、修改、分发，**包括商业用途**；
- 但基于它产生的衍生作品若要分发，**也必须以 GPL-3.0 开源**；
- 软件按「现状」提供，不附带任何担保。

协议全文见 [LICENSE](LICENSE)。这是 2007 年 6 月 29 日发布的官方版本，未做任何改动。
