<div align="center">
  <img src="assets/logo.svg" alt="GitHub README Writer Logo" width="108" />
  <h1>GitHub README Writer</h1>
  <p>
    <strong>面向 Antigravity 的高 Star GitHub 开源项目文档 4-Turn 极速全链路插件 · 零依赖自动化门禁 · 原子一键发布</strong>
  </p>
  <p>
    <em>4-Turn High-Performance GitHub Open-Source Documentation Plugin for Antigravity — Offline Bundled SPDX Licenses, Deterministic Anchor Auto-Repair, Combined Local Gate, and Atomic Publish with Live HTML Verification.</em>
  </p>

  <p>
    <strong>简体中文</strong> | <a href="./README_EN.md">English</a>
  </p>

  <p>
    <a href="https://github.com/CaiJichang212/github-readme-writer/releases"><img src="https://img.shields.io/badge/Version-v1.3.0-blue?style=flat-square" alt="Version v1.3.0" /></a>
    <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License: MIT" /></a>
    <a href="https://github.com/CaiJichang212/github-readme-writer/stargazers"><img src="https://img.shields.io/github/stars/CaiJichang212/github-readme-writer?style=flat-square&logo=github" alt="GitHub Stars" /></a>
    <a href="https://github.com/CaiJichang212/github-readme-writer/network/members"><img src="https://img.shields.io/github/forks/CaiJichang212/github-readme-writer?style=flat-square&logo=git" alt="GitHub Forks" /></a>
    <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.10+" />
    <img src="https://img.shields.io/badge/Dependencies-Zero%20(Stdlib)-007808?style=flat-square" alt="Zero Dependencies" />
    <img src="https://img.shields.io/badge/Antigravity-Plugin-8A2BE2?style=flat-square" alt="Antigravity Plugin" />
  </p>

  <p>
    <a href="#features">核心特性</a> •
    <a href="#architecture">4-Turn 架构</a> •
    <a href="#benchmarks">实战效能</a> •
    <a href="#quick-start">快速开始</a> •
    <a href="#cli-reference">CLI 工具链</a> •
    <a href="#releases">版本演进</a> •
    <a href="#license">开源协议</a>
  </p>
</div>

---

> **一句话定位**：指向任意本地开源仓库，在 **4 个回合、0–1 次提权审批**内全自动完成**单命令代码事实盘点 + 离线官方 SPDX `LICENSE` 自动填年份/作者 → 中英双语高转化 README 编写 → `verify-local` 聚合门禁/测试/提交 → `publish` 原子幂等建仓、推送、写 Topics 与线上 HTML 渲染锚点终验**。

<a id="features"></a>
## ✨ 核心特性

- **⚡ 4-Turn 极速全量交付（双语 + 离线 SPDX + Topics + 原子发布）**：默认一步到位交付中英双语 `README.md` / `README_EN.md`、内置 7 份官方正版 SPDX 协议离线包（`MIT`、`Apache-2.0`、`PolyForm-Noncommercial-1.0.0`、`GPL-3.0-only`、`BSD-3-Clause`、`AGPL-3.0-only`、`MPL-2.0`，自动替换年份与版权归属人，沙箱内 `<0.05s` 免审落盘），并由 `publish` 1 条命令完成幂等建仓、推分支/标签、配置 Topics 与线上锚点终验。
- **🔧 确定性锚点自动修复（`fix-anchors`）与严格门禁（`verify-local`）**：自动检测并一键替换导致 GitHub 断链的复合 Emoji 不可见变体符 `U+FE0F`/`U+200D`，为顶部导航自动注入显式纯 ASCII `<a id>`；`verify-local` 单命令串联 `lint --strict` + 仓库单元测试 + 本地 `git commit`/打标，任一门禁不通过即中止提交。
- **🔍 零依赖单命令盘点（`inspect`）**：纯 Python 标准库一次采集 `git remote`/tags/commits、`suggested_holder`、版本源、资产与静态 CLI 子命令，无需执行项目 `.venv`；对指定保留章节（如 `# 推荐`）支持快照与字节级 SHA-256 零篡改校验。
- **🌐 线上 GitHub 真实渲染终验（`verify-remote` / `publish`）**：调用 `gh api repos/<owner>/<repo>/contents/<file>`（带 `Accept: application/vnd.github.html+json`）实测核验全部章节链接 100% 命中 GitHub 实际渲染出的 `user-content-` ID，并输出毫秒级分步耗时 `timings_ms`。
- **📚 沉淀权威方法论与 13 条实战排雷手册**：内联高 Star README 12 模块架构与真实踩坑复盘，免去每轮重复联网调研；提供 `bin/readme-toolkit` 短前缀启动器，支持一次授权全局复用。

---

<a id="architecture"></a>
## 📐 4-Turn 极速工作流

```mermaid
flowchart LR
    T1["Turn 1 本地盘点\ninspect + 离线SPDX"] --> T2["Turn 2 双语编写\nHero · LR架构图 · 折叠参考"]
    T2 --> T3["Turn 3 聚合门禁\nverify-local + 自动提交"]
    T3 -.->|fix-anchors| T2
    T3 --> T4["Turn 4 原子发布\npublish 10s 推送+终验"]
```

---

<a id="benchmarks"></a>
## ⚡ 实战效能对比

基于 3 场真实开源插件仓库重构与发布会话的逐秒遥测复盘（详见 [`references/error-playbook.md`](./skills/github-readme-writer/references/error-playbook.md)）：

| 维度 / 痛点场景 | 无技能基线 | `v1.0.0` 初版 | `v1.3.0` 极速版 |
| :--- | :--- | :--- | :--- |
| **总活跃耗时 & 返工率** | 14–16.5 min（5 次返工） | 10m 10s（0 返工） | **≤ 2–3 min（0 返工，提速 3.5–5×）** |
| **远端发布 + 验锚点耗时** | 4–6 次零散命令/试错 | 5 次提权审批阻塞 **284s** | `publish` 1 次审批实测 **10–13s（提速 20×+）** |
| **官方 SPDX `LICENSE` 生成** | `curl` 挂起或 LLM 版权拦截 | 提权 57s + 手改占位符 77s | **7 份内置离线包 `<0.05s` 免审 + 自动填年份/作者** |
| **`U+FE0F` 复合 Emoji 锚点断链** | 推送后人工点才发现失效 | `lint` 拦截 + 手工 `edit_file` | **`fix-anchors --write` 0.1s 确定性自动修复** |
| **本地门禁 + 测试 + 提交** | 3–4 轮零散命令 | 2 轮（`lint`/测试 + `commit`） | **`verify-local` 1 条沙盒命令全包（`<0.5s`）** |

---

<a id="quick-start"></a>
## 🚀 快速开始

### 1. 环境准备
- **Python 3.10+**（纯标准库，**零第三方依赖**，无需 `pip install`）
- **Git** 与已登录的 **GitHub CLI (`gh`)**（仅远端 `publish` / `verify-remote` 需要）

### 2. 安装插件与短命令启动器

```bash
# 1) 克隆到本地插件目录并软链接至 Antigravity 全局插件目录
git clone https://github.com/CaiJichang212/github-readme-writer.git ~/plugins/github-readme-writer
ln -sfn ~/plugins/github-readme-writer ~/.gemini/config/plugins/github-readme-writer

# 2) （推荐）软链接短命令启动器，支持在 Antigravity 中一次授权全局复用
mkdir -p ~/.local/bin
ln -sfn ~/plugins/github-readme-writer/bin/readme-toolkit ~/.local/bin/readme-toolkit
```

### 3. 在 Antigravity 中直接对话启动
- 「依据当前代码与文档，为 `/path/to/repo` 全量重构中英双语 README、补齐 MIT LICENSE 并配置 GitHub Topics（保留 `# 推荐` 章节）」
- 「用 `fix-anchors` 一键修复当前仓库 README 的 `U+FE0F` 锚点断链并通过 `verify-local --strict` 门禁」
- 「用 `readme-toolkit publish` 一键推送并验证线上 GitHub 渲染锚点」

### 4. 命令行最小示例（CLI Quick Start）

```bash
# 1) 沙盒内一键盘点 + 离线写入官方 MIT 协议（自动填当年与版权归属人）
readme-toolkit inspect --repo /path/to/repo --json
readme-toolkit fetch-license --spdx mit --repo /path/to/repo --out /path/to/repo/LICENSE

# 2) （可选）确定性一键修复旧文档中的 U+FE0F 与导航锚点
readme-toolkit fix-anchors --repo /path/to/repo --files README.md README_EN.md --write

# 3) 沙盒内聚合门禁 + 跑单测 + 本地提交打标
readme-toolkit verify-local --repo /path/to/repo --strict --run-tests \
  --commit-message "docs: revamp bilingual READMEs and add LICENSE" --tag v1.0

# 4) 1 条命令原子发布：幂等建仓/推送 + 设 Topics + 线上 HTML 锚点终验
readme-toolkit publish --repo /path/to/repo --repo-slug OWNER/REPO --tag v1.0 \
  --topics "github-readme,open-source,python,antigravity-plugin" --json
```

---

<a id="cli-reference"></a>
## 🔧 CLI 工具链与目录结构

<details>
<summary><strong>点击展开：8 个子命令速查与插件目录树</strong></summary>

| 子命令 | 核心职责 | 退出码约定 |
| :--- | :--- | :--- |
| `inspect` | 一键盘点 git remote/tags/commits、`suggested_holder`、版本源、资产、CLI 与保留块 | `0` 成功 / `1` 错误 |
| `fetch-license` | 优先从 7 份内置官方 SPDX 离线包读取并自动替换年份/版权人（冷门回退 `gh api`） | `0` 成功 / `2` 网络阻断 |
| `fix-anchors` | 确定性替换标题中 `U+FE0F` 复合 Emoji 并为导航注入显式纯 ASCII `<a id>` | `0` 成功 / `1` 错误 |
| `lint` | 本地确定性校验：锚点、`U+FE0F`、相对死链、Mermaid、Badge/版本、双语互链、保留块 | `0` 通过 / `1` 缺陷 |
| `verify-local` | 聚合本地门禁：`lint` + 自动运行单元测试 + 全部通过后可选自动 `git commit` 与打标 | `0` 通过 / `1` 阻断 |
| `publish` | 原子远端发布：前置 Topics 快检 + 幂等建仓/推分支标签 + 设 Topics + 线上验锚点 | `0` 全通过 / `2` 网络阻断 |
| `set-topics` | 单独校验并写入 GitHub Topics（`≤20` 个小写连字符标签） | `0` 成功 / `2` 网络阻断 |
| `verify-remote` | 单独经 GitHub HTML 渲染 API 实测核验线上 `#anchor` 命中率 | `0` 全命中 / `1` 断链 / `2` 阻断 |

```text
github-readme-writer/
├── plugin.json                                     # Antigravity 插件元数据（v1.3.0）
├── bin/readme-toolkit                              # 短前缀可执行启动器
├── LICENSE                                         # MIT 开源协议
├── assets/logo.svg                                 # 插件品牌矢量图标
├── README.md / README_EN.md                        # 中英双语文档
├── skills/github-readme-writer/
│   ├── SKILL.md                                    # 4-Turn 极速流水线与 8 子命令速查
│   ├── scripts/readme_toolkit.py                   # 零依赖纯 stdlib 全链路引擎
│   ├── references/
│   │   ├── readme-methodology.md                   # 高 Star 12 模块方法论与 7 协议选型
│   │   └── error-playbook.md                       # 13 条实战异常与性能排雷手册
│   └── resources/
│       ├── readme-template.md                      # 双语模块化 README 标准骨架
│       └── licenses/*.txt                          # 7 份官方正版 SPDX 离线协议包
└── tests/test_readme_toolkit.py                    # 离线单元测试套件（13 项全覆盖）
```

</details>

---

<a id="releases"></a>
## 📈 版本演进

| 版本 | 核心里程碑 |
| :--- | :--- |
| **`v1.3`** | **P2 规范沉淀与文档同步**：`SKILL.md` 升级为 4-Turn 极速全量流水线与反空转纪律，`error-playbook.md` 扩充至 13 条实战复盘，双语 README 与 `plugin.json` 全量对齐。 |
| **`v1.2`** | **P1 确定性增强包**：新增 `verify-local`（`lint` + 单测 + 自动提交聚合门禁）与 `fix-anchors`（`U+FE0F` 替换 + 显式 ASCII `<a id>` 自动注入），单测扩至 13 项。 |
| **`v1.1`** | **P0 提速止血包**：内置 7 份官方 SPDX 离线协议包 + 年份/版权人自动替换、新增 `bin/readme-toolkit` 短前缀启动器与原子发布 `publish`（远端阶段实测由 284s 压至 **10s**）。 |
| **`v1.0`** | **首个完整正式版**：6 阶段双语 + LICENSE + Topics 流水线、零依赖 5 子命令工具箱与线上 HTML 渲染锚点终验。 |

---

## 🤝 参与贡献与生态联动

欢迎提交 Issue 或 Pull Request 补充更多开源项目模板、SPDX 别名或门禁规则！运行离线单元测试套件：

```bash
python3 -m unittest discover -s tests -v
```

### 同系列 Antigravity 开源插件
- [**NarratoAI Film & TV Narration**](https://github.com/CaiJichang212/film-tv-narration)：端到端影视解说插件（跨模型异构视觉质检 + 纯 FFmpeg 工业级管线）
- [**Douban Character Kit**](https://github.com/CaiJichang212/douban-character-kit)：豆瓣演员剧照与中文官方海报双轨高速工具套件（无损 2×2 PNG 拼图 + `RMSE = 0` 校验）

如果这个项目帮你省下了反复调排版与修锚点的时间，欢迎点一颗 **Star ⭐** 支持持续迭代！

[![Star History Chart](https://api.star-history.com/svg?repos=CaiJichang212/github-readme-writer&type=Date)](https://star-history.com/#CaiJichang212/github-readme-writer&Date)

---

<a id="license"></a>
## 📄 开源协议

本项目基于 [**MIT License**](./LICENSE) 开源：

- ✅ **允许**：个人学习、学术研究、自由修改、再分发以及**商业使用（Commercial Use）**。
- 📌 **条件**：在所有副本或重要衍生部分中，须**保留原始版权声明与本许可声明（标明出处）**。
