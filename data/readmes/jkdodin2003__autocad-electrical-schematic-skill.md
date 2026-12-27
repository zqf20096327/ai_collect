<div align="center">

# ⚡ AutoCAD / AutoCAD Electrical AI 工业级无头电气制图技能 (CAD Skill v1.1.0)

**简体中文** | [English](./README.en.md)

> **全面支持 AutoCAD / AutoCAD Electrical (ACADE) `2020–2027+` 全版本无头自动化出图！**
> 让 **Claude Code / Codex / Antigravity / Cursor / DeepSeek Harness** 稳定产出「**官方 GB2 / IEC-60617 标准符号库 & 官网原厂 2D 图块（严禁散线手绘假元器件）、真 TrustedDWG（默认 2007 全版本通吃）、原生矢量 PDF、四道硬门控 0 压字 0 残留净包**」的专业工业电气图纸。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![AutoCAD Support](https://img.shields.io/badge/AutoCAD%20%2F%20ACADE-2020--2027%2B-success.svg)](#-%E5%85%A8%E7%89%88%E6%9C%AC%E5%85%BC%E5%AE%B9%E7%9F%A9%E9%98%B5autocad--acade-20202027)
[![DWG Format](https://img.shields.io/badge/Output-TrustedDWG%202007--2018%20%2B%20Vector%20PDF-0A66C2.svg)](#-%E5%85%A8%E7%89%88%E6%9C%AC%E5%85%BC%E5%AE%B9%E7%9F%A9%E9%98%B5autocad--acade-20202027)
[![Zero Line Fakes](https://img.shields.io/badge/Components-Official%20Libs%20%26%20Vendor%20CAD%20Only-crimson.svg)](#-%E6%A0%B8%E5%BF%83%E9%93%81%E5%BE%8B%E5%BC%BA%E5%88%B6%E6%A0%87%E5%87%86%E5%BA%93%E4%B8%8E%E5%AE%98%E7%BD%91%E5%8E%9F%E5%8E%82%E5%9B%BE%E5%9D%97%E4%B8%A5%E7%A6%81%E7%BA%BF%E6%9D%A1%E6%89%8B%E7%BB%98%E5%85%83%E5%99%A8%E4%BB%B6)
[![Compatible Agents](https://img.shields.io/badge/Agents-Claude%20Code%20%7C%20Codex%20%7C%20Antigravity%20%7C%20Cursor%20%7C%20DeepSeek-orange.svg)](#-30-%E7%A7%92%E4%B8%80%E9%94%AE%E9%83%A8%E7%BD%B2%E5%AE%89%E5%85%A8%E4%B8%8D%E8%A6%86%E7%9B%96%E6%97%A7%E7%89%88)

**姐妹仓库推荐**：需要原生 **EPLAN Electric P8**（`2.7–2.9` & `2022–2027`）`.zw1` 自动出图与改图？请移步 👉 [`eplan-electrical-schematic-skill`](https://github.com/jkdodin2003/eplan-electrical-schematic-skill)

</div>

---

## 🎯 为什么普通 AI 画 AutoCAD 电气图纸总是一眼假、反复返工？

通用 AI Agent 没有硬核工艺约束时，画 CAD 电气图几乎必踩以下 **7 大致命雷区**：

1. **拿散线和空方框写俩字冒充元器件（最不专业！）**：不查官方符号库、不去品牌官网下原厂 CAD 图块，随手画个 `RECTANGLE` 加几根 `LINE` 充当断路器、PLC、变频器或仪表，内行一眼看穿。
2. **用 Python `matplotlib` / `reportlab` 画“伪 CAD PDF”充数**：根本没有可编辑的 `.dwg` 原生工程，或者拿未经 AutoCAD 固化处理的 `ezdxf` 文件直接交付，打开后中文满屏偏移错位、还带着 `EZDXF_META` 机器指纹。
3. **脆弱 COM / 重型 MCP 频频死锁吞上下文**：活体 COM 弹窗卡死、抢用户鼠标焦点；动辄 200+ 工具的 MCP 每轮吞掉数万 Token，还常以散线冒充智能导线。
4. **低版本打不开、打开停在空白布局页**：直接存 2018 高版本导致客户 AutoCAD 2007/2013/天正/浩辰/中望打不开；保存前没切回 `Model` 空间，客户打开以为是空图。
5. **压字、穿线、越框、静默崩溃**：`accoreconsole` 偶发原生访问违例静默退出返回 `0`；脚本不报几何碰撞但视觉笔画糊成一团。
6. **改客户老图改出残留毒瘤**：覆盖原件不备份、框外留几十个幽灵对象、断链旧电脑本地图片路径、旧客户名/旧柜号清不干净、重跑补丁报 `eWasErased`。
7. **违背人类电气常识与安全红线**：总隔离开关放主变二次侧、总漏保把故障报警电源一起切断、拿普通 PLC DI 当安全光栅/急停联锁、二脚符号凑三线传感器、交付压缩包混进 `.py`/`.log`/`README`。

**本 Skill (`autocad-electrical-schematic-skill`) 把 20+ 真实工业电气 CAD 项目的踩坑经验、无头 `accoreconsole.exe` 引擎、三轨自动化脚本与四道硬门控全部打包成开箱即用的 Agent Skill**——不弹窗、不抢焦点、不靠脆弱 COM、零散线假器件、零 AI 痕迹直出交付净包。

---

## 🧱 核心铁律：强制标准库与官网原厂图块（严禁线条手绘元器件）

本技能将**「元器件真实库源」**置为最高优先级红线，强制执行三级来源规范：

| 优先级 | 元器件来源 | 适用场景 | 强约束 |
| :---: | :--- | :--- | :--- |
| **P1（首选）** | **本机官方符号库 / 器件库 / 客户原厂块** | 原理图（`GB2` / `IEC-60617` 原生智能块）、旧图改造（1:1 克隆原厂块）、柜体布局（ACADE Panel Footprint 库） | 先跑 `probe_symbols.py` 实测 `X?TERM*` 真实引脚坐标，导线误差 `< 0.5 mm` 精确贴合 |
| **P2（必备）** | **品牌官网 / 权威工业零件库原厂 2D CAD** | 本机缺件的西门子、施耐德、ABB、三菱、欧姆龙、汇川、正泰、德力西、菲尼克斯、魏德米勒、威纶通等型号 | 主动从品牌官网下载页或 TraceParts / PARTcommunity / CADENAS 获取真实 `.dwg`/`.dxf` 轮廓图块，清洗转为标准 `BLOCK` 导入 |
| **P3（严控兜底）** | **仅官网确无公开 CAD 档时** | 极少数无官方图档的定制/冷门器件 | **严禁散线空框糊弄**；必须向用户明示，严格按官方手册实测外形、端子区与安装孔封装可复用标准 `BLOCK` 并标注出处 |

---

## 🏗️ 三轨智能路由架构（Three-Track Architecture）

```mermaid
flowchart LR
    A["0. doctor.py 环境体检<br/>自动探测 accoreconsole<br/>年份 / 语言包 / GB2·IEC 库"] --> B{"按输入资料选唯一主轨道"}
    B -->|从零新建电气原理图| T1["轨道 1：原生原理图新建<br/>probe_symbols.py 实测引脚<br/>acade_sheet_engine.py<br/>GB2 / IEC-60617 + WDP"]
    B -->|客户模板 WDP/DWG 改造| T2["轨道 2：母版克隆与句柄改图<br/>只读基线 SHA-256 保护<br/>normalize_imv.py 差异矩阵<br/>幂等补丁 + 原厂块 1:1 克隆"]
    B -->|柜体布局 / 建筑底图叠加| T3["轨道 3：布局构图 + 无头固化<br/>本机器件库 / 官网原厂图块<br/>ezdxf 1:1 构图<br/>finalize_dxf_to_dwg.py 固化"]
    T1 --> G["四道硬门控验收 (audit_and_diff.py)<br/>1. 原生重开 AUDIT=0 + 哨兵校验<br/>2. 几何 16 项零碰撞 + 语义 Diff<br/>3. 零散线假器件 + 零旧项残留<br/>4. 矢量 PDF 转 PNG 逐页目检 + 净包交付"]
    T2 --> G
    T3 --> G
```

---

## 🧩 全版本兼容矩阵（AutoCAD / ACADE 2020–2027+）

| 维度 | 支持范围 | 自动适配机制 |
| :--- | :--- | :--- |
| **AutoCAD / ACADE 主机** | **2020 / 2021 / 2022 / 2023 / 2024 / 2025 / 2026 / 2027+** | `doctor.py` 自动扫描环境变量、注册表与 `C:\`–`G:\` 盘，零硬编码路径 |
| **语言包兼容** | `zh-CN`（中文版） / `en-US`（英文版） | 自动识别语言包并切换 `-PLOT` 纸张名称（`毫米` vs `MM`）与脚本编码（`utf-8-sig` vs `gbk`） |
| **输出 DWG 版本** | **默认 `2007 (AC1021)`** · 可选 `2010` / `2013` / `2018` | 默认 2007 全版本通吃（AutoCAD 2007–2027 / 天正 / 浩辰 / 中望 / 看图王）；二进制头字节实测校验 |
| **无头 `.NET` 插件** | `net48` (2020–2024) / `net8.0` (2025–2026) / `net10.0` (2027) | 提供 `acade_dotnet_headless.csproj.tmpl`，严格禁用 `AcMgd.dll` 防无头闪退 |
| **兼容 AI Agent** | **Claude Code / Codex / Antigravity / Cursor / DeepSeek Harness** | 标准 `SKILL.md` 规范，一键部署即生效，零重型 MCP 依赖 |

---

## 🛠️ 内置 7 大工程级无头脚本（零窗口、零弹窗、实测闭环）

| 脚本 | 所属轨道/阶段 | 核心能力 |
| :--- | :--- | :--- |
| `scripts/doctor.py` | 开工体检 | 一键探测本机 `accoreconsole.exe`、年份、语言包、`GB2`/`IEC-60617` 符号库、`ACE_GB_*.dwt` 样板、Python 与 `.NET` 依赖 |
| `scripts/probe_symbols.py` | 轨道 1 探库 | 批量无头探查标准符号库真实 `X?TERM*` 引脚坐标与图签属性，彻底消灭盲猜偏移 |
| `scripts/acade_sheet_engine.py` | 轨道 1 出图 | 在官方 `ACE_GB_*.dwt` 上自动插入真实 `GB2`/`IEC` 块、精准连线、输出 DWG + `.wdp/.aepx/.wdt/.wdl` + 原生矢量 PDF |
| `scripts/normalize_imv.py` | 轨道 2 预处理 | 标准化客户 Excel/CSV 设备清单，展开区间位号（如 `M01-M07`），揪出重号、缺控制方式与安全分类模糊项 |
| `scripts/cad_core.py` | 通用内核 | 无头封装器：强制静默系统变量 + **Crash-Marker 哨兵（防 `0xC0000005` 静默崩）** + DWG 信息盘点、降版本、打印、自定义 LISP 执行 |
| `scripts/finalize_dxf_to_dwg.py` | 轨道 3 固化 | `ezdxf` 转正版 TrustedDWG：SHX↔TTF 强制重刷中文字体对齐缓存、清除 `EZDXF_META` 字典、锁定视口出矢量 PDF、切回 Model + `_PURGE` + `_AUDIT` |
| `scripts/audit_and_diff.py` | 四道硬门控 | `audit-dwg`（重开 AUDIT + 几何 16 项碰撞 + 黑名单残留扫雷）· `check-wdp` · `diff`（语义增删改比对）· `pack-check`（净包审查 + PDF 转高清 PNG 目检） |

---

## 🚀 30 秒一键部署（安全不覆盖旧版）

### 方式 1：让你的 AI Agent 自动部署（最省心）

克隆本仓库（或点击右上角 `Code -> Download ZIP` 解压），把下面这段话发给 **Claude Code / Codex / Antigravity / Cursor / DeepSeek Harness**（更多出图提示词见 [`PROMPTS.md`](./PROMPTS.md)）：

```text
请严格按照本仓库根目录的 AGENT_AUTO_DEPLOY.md 帮我部署 AutoCAD 电气图纸技能（cad）：
1. 根据当前环境运行 deploy.ps1（支持 -Target Agents / Antigravity / Codex / Claude / DeepSeek），若目录已有旧版先停止汇报，不要静默覆盖；
2. 检查并安装所需 Python 依赖（ezdxf pypdf pypdfium2 pillow openpyxl）；
3. 跑完 scripts/doctor.py 环境体检，输出本机 AutoCAD/ACADE 版本、符号库、样板与三条轨道就绪状态报告。
```

### 方式 2：PowerShell 一行手动部署

```powershell
# 通用 Agent (~/.agents/skills/cad)
powershell -ExecutionPolicy Bypass -File .\deploy.ps1 -Target Agents -InstallDeps

# Antigravity (~/.gemini/config/skills/cad)
powershell -ExecutionPolicy Bypass -File .\deploy.ps1 -Target Antigravity -InstallDeps

# Codex (~/.codex/skills/cad)
powershell -ExecutionPolicy Bypass -File .\deploy.ps1 -Target Codex -InstallDeps

# Claude Code (~/.claude/skills/cad)
powershell -ExecutionPolicy Bypass -File .\deploy.ps1 -Target Claude -InstallDeps
```

装完新开会话，直接输入 `/cad`（Codex 输 `$cad`）或直接发电气图纸需求即可调用！

---

## 📦 仓库结构

```text
autocad-electrical-schematic-skill/
├── README.md                                        # 中文说明文档（主站）
├── README.en.md                                     # English Documentation
├── AGENT_AUTO_DEPLOY.md                             # 给 AI Agent 的全自动部署指令书
├── PROMPTS.md                                       # 中英实战出图 / 改图 / 柜体布局提示词模板
├── deploy.ps1                                       # 多 Agent 安全一键部署与体检脚本
├── LICENSE                                          # MIT License
└── skills/cad/
    ├── SKILL.md                                     # 核心技能规程（11 条工程红线 + 四道门控）
    ├── references/
    │   ├── three-track-workflows.md                 # 三轨详细 SOP（新建 / 改造 / 柜体与底图叠加）
    │   ├── headless-engine-and-versions.md          # 无头引擎架构、2020–2027 兼容、.NET 规范与 ACADE 边界
    │   ├── electrical-rules-and-pitfalls.md         # GB/IEC 电气硬规则 + 20+ 项目 8 大返工坑库
    │   └── verification-and-delivery.md             # 四道门控验收清单、净包卫生与工程师沟通话术
    ├── scripts/
    │   ├── doctor.py                                # 全版本 AutoCAD/ACADE 环境自动体检
    │   ├── cad_core.py                              # 无头执行内核（Crash-Marker 哨兵 / 降存 / 出图）
    │   ├── probe_symbols.py                         # GB2 / IEC-60617 符号引脚坐标实测探针
    │   ├── acade_sheet_engine.py                    # 轨道 1 原生原理图 + WDP 批量生成引擎
    │   ├── normalize_imv.py                         # 轨道 2 客户 IMV/MIV 清单标准化工具
    │   ├── finalize_dxf_to_dwg.py                   # 轨道 3 DXF 固化正版 TrustedDWG + 刷中文缓存
    │   └── audit_and_diff.py                        # 几何碰撞 / WDP / 语义 Diff / 净包与 PNG 渲染审查
    └── templates/
        ├── project_profile.example.json             # 项目配置模板
        └── acade_dotnet_headless.csproj.tmpl        # AutoCAD 无头 .NET 插件跨版本模板
```

---

## 🔍 适用场景与检索关键词

- **适用对象**：自动化电气工程师、成套配电柜厂设计师、工控集成商、高校电气自动化课程/毕业设计、构建工业 AI Agent 工作流的开发者。
- **典型任务**：AutoCAD 电气原理图自动生成（PLC/伺服/变频/电机控制/安全回路/主接线）、AutoCAD Electrical (ACADE) 模板工程与 WDP 批量改图、控制柜外形/安装板/门板开孔图（1:1 原厂图块）、建筑底图强弱电/消防叠加、DWG 全版本降存（2007 AC1021）、DWG 语义比对与碰撞自审、原生矢量 PDF 出图与净包交付。
- **Keywords**: `AutoCAD Electrical AI Skill`, `ACADE Headless`, `accoreconsole`, `GB/T 4728`, `IEC 60617`, `ezdxf TrustedDWG`, `DWG 2007 AC1021`, `Electrical Schematic Automation`, `Cabinet Layout CAD`, `Claude Code CAD Skill`, `Codex AutoCAD Skill`, `Cursor CAD Agent`, `Antigravity Skill`, `AutoCAD 电气图纸 AI`, `CAD 无头出图`, `电气一次二次原理图`.

---

## 🌐 工业自动化 AI 开源生态全家桶（`jkdodin2003`）

| 开源项目 | 领域与核心能力 |
| :--- | :--- |
| **[`autocad-electrical-schematic-skill`](https://github.com/jkdodin2003/autocad-electrical-schematic-skill)**（本仓库） | AutoCAD / ACADE（2020–2027+）无头电气原理图、改图与柜体布局技能 |
| **[`eplan-electrical-schematic-skill`](https://github.com/jkdodin2003/eplan-electrical-schematic-skill)** | EPLAN Electric P8（2.7–2.9 & 2022–2027）原生 API 电气图纸与老图改造技能 |
| **[`inovance-autoshop-mcp`](https://github.com/jkdodin2003/inovance-autoshop-mcp)** | 汇川 PLC（H5U/Easy/H3U）零界面无头 MCP + 原厂编译 + HMI 点表导出 |
| **[`xinje-automation-mcp`](https://github.com/jkdodin2003/xinje-automation-mcp)** | 信捷 PLC（XDPPro 梯形图/C/ST）与 TouchWin 触摸屏（`.txp`）无头双 MCP |
| **[`proface-gpproex-mcp`](https://github.com/jkdodin2003/proface-gpproex-mcp)** | 普洛菲斯 Pro-face GP-Pro EX（`.prx`/`.prxe`）231 机型无头 HMI MCP |
| **[`ai-ics-guide`](https://github.com/jkdodin2003/ai-ics-guide)** | AI 工控实战向导桌面软件：勾选上述工控 MCP/Skill 一键生成部署提示词与 SOP |

---

## 📄 开源协议

本项目基于 [MIT License](./LICENSE) 开源。欢迎 Star ⭐、Fork 或提交 Issue / PR 共同完善工业电气 AI 制图工作流！
