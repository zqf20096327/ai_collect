<p align="center">
  <a href="https://joranemla.github.io/automated-pentest/"><img src="docs/assets/banner.svg" alt="自动化渗透" width="100%"></a>
</p>

<p align="center"><a href="https://joranemla.github.io/automated-pentest/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# 自动化渗透 · Automated Pentest Skills Router

**自动化渗透工作流 · 技能路由包** — 把「侦察 → 探测 → 验证 → 报告」整条链拆成一堆可被 Agent 直接路由的技能，覆盖 Web / API / 云 / K8s / 固件 / 逆向 / 取证 / AD / 移动端等 60+ 主题，含 CTF 沙箱编排器、Kali 与 burp-mcp 集成。

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-automated--pentest-7c3aed?style=flat-square)](https://github.com/joranemla/automated-pentest)

</div>

---

## 它是什么

一套给 AI Agent（Claude Code / Codex / Cursor / 等）用的**渗透测试技能路由包**：
每个主题一个 `skills/<name>/SKILL.md`（触发条件、步骤、工具、验证），
Agent 按任务自动路由到对应技能；配 `CTF-Sandbox-Orchestrator`、`kali/`、`burp-mcp-full/`、`docker/` 可直接跑。

## 目录

| 路径 | 作用 |
|---|---|
| `skills/` | 60+ 主题技能（api-security / attack-chain / code-audit / cloud-k8s / firmware-pentest / edr-bypass-re / windows-ad …） |
| `CTF-Sandbox-Orchestrator/` | CTF 沙箱编排器（136 个文件，按题型分派） |
| `burp-mcp-full/` | Burp MCP 集成 |
| `kali/` · `docker/` | Kali 工具链与容器环境 |
| `docs/` | 使用文档 |
| `RULES.md` · `RULES_zh.md` | 路由规则 |
| `examples/` | 示例 |

## 快速开始

```bash
git clone https://github.com/joranemla/automated-pentest
cd automated-pentest

# 看技能清单
ls skills/

# 给 Claude Code / Codex 用：把 skills/ 加入 skill 目录后直接说需求
# 例：「帮我对这个 API 做一轮自动化渗透」
```

## 常见问题

**自动化渗透怎么用？** — 把仓库当 skill 包放入 Claude Code / Codex 的 skills 目录，或按 `skills/<name>/SKILL.md` 的步骤手工执行。

**覆盖哪些方向？** — api-security、attack-chain、code-audit、cloud-k8s、database-security、digital-forensics、edr-bypass-re、email-security、firmware-pentest、ghidra-reverse、hardware-security、windows-ad 等 60+ 主题，另有 136 个 CTF 沙箱编排技能。

## 许可

MIT，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
