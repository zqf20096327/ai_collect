<div align="center">

# ⚡ ZeroToken Skill

**让 AI 编程助手少读无关代码，少做重复调用，把 token 留给分析和验证。**

[![Version](https://img.shields.io/badge/version-2.0.0-blue.svg)](CHANGELOG.md)
[![License](https://img.shields.io/badge/license-GPL--3.0-green.svg)](LICENSE)
[![CI](https://github.com/phoenixlucky/zerotoken-skill/actions/workflows/ci.yml/badge.svg)](https://github.com/phoenixlucky/zerotoken-skill/actions/workflows/ci.yml)

[ClawHub](https://clawhub.ai/phoenixlucky/zerotoken-skill) · [使用示例](references/examples.md) · [完整规则](SKILL.md) · [更新日志](CHANGELOG.md)

</div>

ZeroToken 是一套给 AI 编程助手用的工作规则。比如排查一次测试失败，助手先从报错行找到相关函数和测试。如果问题涉及公共接口，就继续检查调用方。如果证据已经够用，就停止搜索，着手修复和验证。

**你决定回答要多详细，改动的影响范围决定要检查什么。** 即使你只要一句结论，助手也应完成项目要求的检查，并说明哪些检查没能运行。

## 快速开始

如果你的助手支持从链接安装技能，可以直接发送下面这句话。

```text
安装这个技能 https://clawhub.ai/phoenixlucky/zerotoken-skill
```

也可以手动克隆仓库，把整个 `zerotoken-skill` 目录放入助手的技能目录，入口是 [SKILL.md](SKILL.md)。

```sh
git clone https://github.com/phoenixlucky/zerotoken-skill.git
```

支持自动加载的助手可在编程、调试、项目分析、文件处理和日志审查时启用技能。日常聊天和创作默认跳过。也可以点名调用，试试下面的请求。

> 用 zerotoken-skill 审查当前 Git 差异。只找可能改变行为的地方，给出文件、行号和触发条件。不要修改文件。

> 用 zerotoken-skill 排查这份日志里第一次超时的原因。详细解释事件顺序，标出时间戳，区分已确认的事实和推测。

## 2.0 如何选择读取范围

助手先按任务选择起点，遇到新证据再调整范围。运行环境单独判断，同一类任务在 Windows、Linux 和 macOS 上都适用。

| 任务 | 从哪里开始 | 什么时候继续查 |
|---|---|---|
| A · 简单问答 | 根据已知信息直接回答 | 事实不确定或需要核实来源 |
| B · 局部修改 | 定位目标函数和相关测试 | 涉及公共接口、多个调用方或验证失败 |
| C · 多文件任务 | 按依赖分批修改和回归 | 同类问题反复出现，需重新评估架构 |
| D · 长文档与日志 | 搜索错误、日期和关键数字，保留原文位置 | 证据冲突或缺少上下文 |
| E · 重大重构 | 诊断根因、比较方案、分步迁移 | 每次切换前核对调用方和影响范围 |

**环境适配**　Windows 使用 PowerShell（F），重点处理中文编码和命令兼容性。Linux 和 macOS 使用 POSIX 工具链（G）。助手优先读取当前环境信息，缺少 Python 时仍可使用核心规则。只读或没有终端时，助手会说明哪些操作和验证受限。详见[宿主能力映射](references/tool-mapping.md)。

## 可选的跨会话记忆

如果每次打开项目都要重新查找测试入口，可以保存一个已验证的标签，例如 `pytest`。下次助手会先核对项目配置和当前权限，再决定是否沿用。

在本仓库根目录运行以下命令可查看项目标签。查看其他项目时，先进入目标项目根目录，再把脚本路径换成已安装的 `zt.py` 绝对路径。

```sh
python scripts/zt.py memory show
```

项目标签和全局标签分开保存，有效期为 7 天。项目路径、关键配置或系统环境变化会使相关标签失效。记忆仅接受预定义标签，禁止保存日志、命令原文和敏感信息。详见[标签清单与清理方法](references/memory.md)。

## 🔑 核心原则（一句话版）

| # | 原则 | 实际做法 |
|---|---|---|
| 1 | 按影响范围分配精力 | 先解决最小可验证问题，风险增加时扩大检查。 |
| 2 | 明确目标 | 提取输入、约束和验收条件，只追问会影响结果的信息。 |
| 3 | 局部读取 | 已知位置直接读，未知位置先检索，再看命中处附近。 |
| 4 | 结果先行 | 先说结论，再给证据、验证结果和剩余风险。 |
| 5 | 避免重复 | 省去原样复述，保留用户要求的细节。 |
| 6 | 按需计划 | 简单任务直接做，复杂任务先理清依赖。 |
| 7 | 及时停止搜索 | 找到目标、相关调用方和验证方法后，复用未变化的内容。 |
| 8 | 先确认环境 | 根据当前系统、工具和权限选择执行方式。 |

## 验证范围与开发文档

首轮评测面向 **Codex、Claude Code 和 DeepSeek Harness**。CI 在 Windows、Linux 和 macOS 上检查脚本、编码、文档和打包清单。真实助手的自动触发率、任务成功率和 token 节省幅度仍待对照评测，实验步骤见[评测指南](https://github.com/phoenixlucky/zerotoken-skill/blob/main/benchmarks/rubric.md)。

- **查找代码与资料** · [ripgrep 命令卡](references/ripgrep.md) · [外部资料检索](references/search.md) · [重构手册](references/refactor-playbook.md)
- **处理环境问题** · [Windows 与 PowerShell](references/windows-powershell.md) · [Unicode 编码规范](docs/unicode-encoding-spec.md)
- **维护技能** · [助手预设](agents/openai.yaml) · [检查工具](scripts/zt.py) · [ClawHub 发布指南](references/publishing-clawhub.md)

更多 AI 助手技能见 [The King Skills](https://phoenixlucky.github.io/theKingSkills/)。
