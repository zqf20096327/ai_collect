<p align="center">
  <a href="https://yyexee.github.io/prompt-injection/"><img src="docs/assets/banner.svg" alt="提示词注入" width="100%"></a>
</p>

<p align="center"><a href="https://yyexee.github.io/prompt-injection/"><b>⬆ 使用文档 · Documentation</b></a></p>

<div align="center">

# 提示词注入 · PromptInjection

**AI agent skills 与提示词文件的注入扫描器** — 71 条漏洞模式 / 17 类风险；静态规则 + 可选 LLM 语义分析；终端 / JSON / Markdown / SARIF 报告 + 0–100 风险评分。

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue)](LICENSE)
[![Python: 3.12–3.15](https://img.shields.io/badge/Python-3.12%E2%80%933.15-8250DF)](pyproject.toml)
[![keyword](https://img.shields.io/badge/keyword-%E6%8F%90%E7%A4%BA%E8%AF%8D%E6%B3%A8%E5%85%A5-7c3aed?style=flat-square)](https://github.com/yyexee/prompt-injection)

</div>

---

## 它是什么

`prompt_injection` 在安装 AI agent skill（Claude Code / Codex CLI / Gemini CLI 等使用的 `SKILL.md` 与提示词文件）之前先做一次安全检查：
把 prompt-injection、数据外泄、权限提升、供应链、过度授权、输出处理、系统提示泄露、记忆投毒、工具滥用、
反拒答、触发器滥用、危险代码（AST）、污点追踪、YARA 特征、MCP 最小权限、MCP 工具投毒等风险扫出来，
给出 0–100 风险分与可操作结论。

## 功能

- **多格式输入**：Git 仓库、URL、zip、目录、单文件
- **71 条漏洞模式，17 个类别**：prompt injection / data exfiltration / privilege escalation / supply chain / excessive agency / output handling / system prompt leakage / memory poisoning / tool misuse / rogue agent / anti-refusal / trigger abuse / dangerous code (AST) / taint tracking / YARA signatures / MCP least privilege / MCP tool poisoning
- **两阶段分析**：快速静态分析 + 可选 LLM 语义评估
- **实时漏洞查询**：SC4 查询 OSV.dev 的 CVE 数据（可本地快照 / 离线回退）
- **多格式输出**：Terminal / JSON / Markdown / SARIF
- **风险评分**：0–100 + 严重度标签 + 明确建议
- **基线 / 误报抑制**：glob 规则或指纹基线，重扫只看新问题（见 `docs/SUPPRESSION.md`）

## 快速开始

```bash
git clone https://github.com/yyexee/prompt-injection
cd prompt-injection
python -m pip install -e .
prompt_injection scan ./my-skill/ --no-llm
```

更多用法：

```bash
# 扫描单个提示词文件
prompt_injection scan ./my-skill/SKILL.md --no-llm

# 扫描 Git 仓库 / URL / zip
prompt_injection scan https://github.com/user/my-skill --no-llm
prompt_injection scan ./my-skill.zip --no-llm

# 输出 JSON / Markdown / SARIF
prompt_injection scan ./my-skill/ --no-llm --format json --output report.json
prompt_injection scan ./my-skill/ --no-llm --format markdown --output report.md
prompt_injection scan ./my-skill/ --no-llm --format sarif --output report.sarif

# 递归扫描目录（限制数量）
prompt_injection scan ./my-skills/ --recursive --max-skills 100 --no-llm --format json

# 使用基线跳过已知误报
prompt_injection scan ./my-skill/ --baseline .prompt_injection-baseline.yaml
```

## 文档

- [开发指南](docs/DEVELOPMENT.md)
- [分析资源边界](docs/ANALYSIS_RESOURCE_BOUNDS.md)
- [依赖来源重定向（SC10）](docs/DEPENDENCY_SOURCE_REDIRECTION.md)
- [OSV 实时漏洞查询（SC4）](docs/SC4-osv-live-vulnerability-lookups.md)
- [MCP 最小权限（LP1–LP4）](docs/B.3.1-mcp-least-privilege.md) · [MCP 工具投毒（TP1–TP4）](docs/B.3.2-mcp-tool-poisoning.md)
- [误报抑制](docs/SUPPRESSION.md)

## 常见问题

**提示词注入怎么检测？** — 静态规则（AST / 污点 / YARA / 模式）先跑一遍，可选再开 LLM 语义分析；每条 finding 带证据与风险分。

**数据会外传吗？** — 默认本地静态分析；开启 `--llm` 才会调用你配置的模型端点（`PROMPT_INJECTION_PROVIDER`）。

**能扫目录里的全部 skills 吗？** — 可以，`--recursive --max-skills N`。

## 许可与署名

Apache-2.0，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
