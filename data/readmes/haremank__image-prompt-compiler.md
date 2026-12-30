<div align="center">

# Image Prompt Compiler

**把中文/简略图像需求编译成可复用、多模型适配的英文提示词工作流（Agent Skill）**

Compile natural-language visual briefs into structured IR and dialect-specific English prompts · 中文提需求，英文出成品 · Flux / SDXL / Z-Image / Pony / Illustrious / NovelAI / Wan / Midjourney

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Skill format](https://img.shields.io/badge/skill-SKILL.md-blue.svg)](SKILL.md)
[![Models](https://img.shields.io/badge/models-9%2B-orange.svg)](#支持的模型方言)
[![skills.sh](https://skills.sh/b/haremank/image-prompt-compiler)](https://skills.sh/b/haremank/image-prompt-compiler)

</div>

> **定位说明**：这是一个**纯文本提示词编译器与 Agent 工作流**。它不生成图片、不调用任何图像生成 API，只负责把用户的视觉想法解析为**结构化中间表示（IR）**，再按目标模型的提示词方言渲染为可复制的英文 Prompt、Negative Prompt、参数旁注与质量自审清单。

---

## 核心工作流

```text
中文 / 简略需求 / 旧 Prompt 修订
            │
            ▼
   [1] Intent Parsing       解析主体、场景、景别、光影、风格、约束与编辑增量
            │
            ▼
   [2] Typed IR Schema      补齐默认槽位并执行冲突消解（画风 vs 胶片、镜头 vs 景别）
            │
            ▼
   [3] Dialect Renderers    按目标模型方言重渲（散文派 / 标签派 / 混合派 / 视频分镜）
            │
            ▼
   [4] Negative & Params    生成匹配方言的负面词与分辨率 / CFG / 步数建议（不混入正文）
            │
            ▼
   [5] 5-Point Self-Audit   主体与构图 / 手脚与透视 / 光影与色彩 / 环境与道具 / 方言与风格
```

### 为什么做 IR 编译器而不是堆砌模板？

不同文生图模型的提示词语法差异极大：
- **Flux / Z-Image** 偏爱完整、克制的自然语言英文散文，反感二次元质量词堆砌；
- **Pony / Illustrious / NovelAI** 依赖严格的标签顺序与各自专属的质量头（`score_*` vs `masterpiece, newest`）；
- **SDXL 写实 / SD1.5** 需要短句与关键修饰词的平衡；
- **Wan 视频模型** 需要动作与镜头运动短句，避免静态摄影废话。

通过引入一层**模型无关的 IR（Intermediate Representation）**，用户只需描述一次视觉意图，切换模型时只重新渲染方言，不污染核心语义。

---

## 特性

- **结构化 IR 驱动**：主体、动作、构图、环境、光影、媒介、约束全部槽位化，支持增量修订（如「把背景换成雨夜东京，其他不变」）。
- **9+ 模型方言路由**：内置 Flux、Z-Image / Krea / Qwen-Image、SDXL 写实、Pony、Illustrious / NoobAI、NovelAI、SD1.5、Wan 视频以及 Midjourney / GPT-Image 兼容输出。
- **中文沟通，英文出词**：自动生成简洁中文说明、单段复制即用的英文提示词，以及需要时可分离的 Positive / Negative 双栏格式。
- **五行质量自审**：每次输出前自检「手脚与透视 / 神情与动作 / 多人关系 / 环境与道具 / 方言与风格」，避免模型串味和常见崩坏。
- **按需渐进加载**：`SKILL.md` 保持精简，详细词汇、方言规则与配方表拆分在 `references/` 下，按槽位按需读取，节省上下文 token。

---

## 默认风格示例

以「静物产品 / 商业摄影」为例，Flux 方言输出形态如下：

```text
Commercial studio product photograph of a matte ceramic pour-over coffee dripper resting on a honed dark slate slab beside a thin-walled glass server filled with amber coffee. Framed at a slight three-quarter angle with a 50mm lens, gentle steam curling upward into soft directional side light from the left. Subtle water droplets condense on the glass wall, crisp edges on the ceramic glaze, shallow depth of field fading to a warm charcoal plaster backdrop. Natural film grain, balanced shadows, muted earthy palette, editorial magazine aesthetic.
```

---

## 安装

安装完成后请**新开一轮对话**，确保 skill 根目录直接可见 `SKILL.md`。

### 1. skills.sh 一键安装（推荐）

```bash
npx skills add haremank/image-prompt-compiler
```

更新：

```bash
npx skills update
```

### 2. Git clone

| 代理 / 客户端 | 命令 |
| --- | --- |
| **通用 / Codex / ZCode** | `git clone https://github.com/haremank/image-prompt-compiler.git ~/.agents/skills/image-prompt-compiler` |
| **Claude Code** | `git clone https://github.com/haremank/image-prompt-compiler.git ~/.claude/skills/image-prompt-compiler` |

### 3. 下载压缩包

下载 [main.zip](https://github.com/haremank/image-prompt-compiler/archive/refs/heads/main.zip)，解压后将文件夹重命名为 `image-prompt-compiler` 并放入对应的 skills 目录。

---

## 用法示例

```text
用 $image-prompt-compiler 编译：Flux，咖啡品牌秋季海报，暖色调，窗边手冲特写
```

```text
/image-prompt-compiler SDXL 写实 + Wan 视频双出：雨夜霓虹街角，人物撑透明伞回头
```

```text
基于上一版提示词修改：把镜头拉远到全身景别，光线改成阴天柔光，其他保持不变
```

默认输出结构：
- **目标模型与方言**
- **单段可复制英文提示词**（参数与 Negative 按方言处理）
- **参数旁注**（建议分辨率 / CFG / 步数，不写入 prompt）
- **IR 摘要**（主体 / 动作 / 景别 / 光影 / 风格 / 环境）
- **五行自审结果**

---

## 支持的模型方言

| 模型 | 触发关键词 | 编译风格 | 负面词策略 |
| --- | --- | --- | --- |
| **Flux**（默认） | 未指定 / `flux` / `sd3` / 写实散文 | 完整英文自然语言散文 | 默认省略（或仅简短语义约束） |
| **Z-Image** | `z-image` / `krea` / `qwen-image` | Flux 家族散文，强化材质与光影 | 默认省略 |
| **SDXL 写实** | `sdxl` / `juggernaut` / `realistic vision` | 简洁短句 + 少量高权重词 | 标准写实负面清单 |
| **Pony** | `pony` | `score_9` 体系标签序列 | 匹配 Pony 质量与畸变负面词 |
| **Illustrious / NoobAI** | `illustrious` / `noobai` / xl 动漫 | `masterpiece, newest` 标签序列 | 匹配动漫线条与结构负面词 |
| **NovelAI** | `nai` / `novelai` | NAI 权重与标签习惯 | 简洁动漫负面词 |
| **SD1.5** | `sd1.5` / `1.5` | 精简短标签 | 精简负面词 |
| **Wan 视频** | `wan` / 视频 | 短动作描述 + 运镜语言 | 中文/英文视频稳定负面词 |
| **Midjourney / GPT-Image** | `midjourney` / `mj` / `gpt-image` | 精炼自然语言 + 风格锚点 | 省略独立负面栏 |

---

## 仓库结构

```text
image-prompt-compiler/
├── SKILL.md                           # Agent Skill 主入口（流程、路由、输出契约）
├── README.md                          # 项目说明与快速上手
├── CONTRIBUTING.md                    # 贡献指南
├── LICENSE                            # MIT 许可证
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   └── skill-feedback.md          # Issue 反馈模板
│   └── pull_request_template.md       # PR 检查清单
└── references/                        # 按槽位按需加载的模块化规范
    ├── 00-boundaries.md               # 使用边界与合规原则
    ├── 01-ir-schema.md                # IR 字段定义、默认值与冲突表
    ├── 02-intent-parsing.md           # 中文意图与增量编辑解析
    ├── 03-renderers.md                # 多模型方言渲染规则
    ├── 04-negatives.md                # 负面提示词匹配策略
    ├── 05-composition-lighting.md     # 景别、构图、光线与胶片词汇
    ├── 06-recipes.md                  # 常见商业与创作场景配方
    └── 07-quality-audit.md            # 五行质量自审与修订规则
```

---

## 贡献与反馈

欢迎提交 Issue 或 PR 补充新的模型方言、商业摄影/插画配方或 IR 冲突检测规则，详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可

本项目基于 [MIT License](LICENSE) 开源。
