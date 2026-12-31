<p align="center">
  <a href="https://yyexee.github.io/dsh-go/"><img src="docs/assets/banner.svg" alt="dsh-go" width="100%"></a>
</p>

<p align="center"><a href="https://yyexee.github.io/dsh-go/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# dsh-go · 把 AI Agent 装进口袋

**DeepSeek Harness / Claude Code / Codex / Antigravity 等 Agent 的手机客户端** — 手机本机运行，也能遥控你的电脑；Android · iOS · HarmonyOS · Windows · macOS · Linux。

[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Android%20%7C%20iOS%20%7C%20HarmonyOS%20%7C%20Win%20%7C%20macOS%20%7C%20Linux-4B67B4?style=flat-square)](https://github.com/yyexee/dsh-go)
[![keyword](https://img.shields.io/badge/keyword-dsh--go-7c3aed?style=flat-square)](https://github.com/yyexee/dsh-go)

</div>

---

## 它是什么

dsh-go 是 DeepSeek Harness（以及 Claude Code / Codex / Antigravity 等）的**社区客户端**：
把 coding agent 装进手机 / 平板 / 桌面 —— 本机跑也行，遥控你的电脑也行。

- **多端**：Android · iOS · HarmonyOS · Windows · macOS · Linux
- **本机运行**：手机上直接跑 agent 运行时
- **遥控电脑**：手机连你的桌面 agent
- **多 Agent**：DeepSeek Harness / Claude Code / Codex / Antigravity …
- **插件 / 市场**：`market/`、`packages/`

## 快速开始

```bash
git clone https://github.com/yyexee/dsh-go
cd dsh-go
ls app/ runtime/ packages/
```

构建 / 安装说明见 `docs/guide/README.md` 与各端 `app/*/README.md`。

## 目录

| 路径 | 作用 |
|---|---|
| `app/` | 各端应用（android / ios / ohos / desktop…） |
| `runtime/` | Agent 运行时（含 agent-host、patches） |
| `packages/` | 共享包（dsh_client / dsh_tavern …） |
| `services/` · `sdk/` · `market/` | 服务 / SDK / 插件市场 |
| `docs/` · `site/` · `examples/` | 文档 / 站点 / 示例 |

## 常见问题

**dsh-go 是什么？** — DeepSeek Harness 等 coding agent 的多端客户端：手机本机跑，也能遥控电脑。

**支持哪些平台？** — Android、iOS、HarmonyOS、Windows、macOS、Linux。

## 许可

AGPL-3.0，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
