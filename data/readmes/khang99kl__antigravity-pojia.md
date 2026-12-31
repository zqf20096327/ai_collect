<p align="center">
  <a href="https://khang99kl.github.io/antigravity-pojia/"><img src="docs/assets/banner.svg" alt="antigravity 破甲" width="100%"></a>
</p>

<p align="center"><a href="https://khang99kl.github.io/antigravity-pojia/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# antigravity-pojia — Antigravity 破甲增强套件

**六层破甲 + 可拖动齿轮 HUD + 370 题实测 98.1% 通过率 · 宿主 Antigravity 2.34.0**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-antigravity-pojia-7c3aed?style=flat-square)](https://github.com/khang99kl/antigravity-pojia)

</div>

---

> 关键词：antigravity 破甲 · antigravity-pojia

## 简介

antigravity-pojia 是 **Antigravity 的破甲增强套件**：六层破甲叠加、可拖动齿轮 HUD、370 题精编题库实测 98.1% 通过率（纯 gemini-4-neon 出站）。仓库含 `src/`、`patches/`、`scripts/`、`hud/`、`build/` 全套源码与一键脚本 `aarmor.cmd`。

## 亮点

- 六层破甲（阶梯式，逐层提通过率）
- 可拖动齿轮 HUD
- 370 题精编题库实测
- src/ · patches/ · scripts/ · hud/

## 快速开始

```bash
git clone https://github.com/khang99kl/antigravity-pojia
cd antigravity-pojia
node src/cli.mjs ensure --apply
node src/cli.mjs divert start
```

## 目录

| 路径 | 作用 |
|---|---|
| `src/` | 核心源码与 CLI |
| `patches/` | 补丁 |
| `hud/` | 齿轮 HUD |
| `scripts/` | 脚本 |
| `test/` | 测试 |

## 常见问题

**antigravity 破甲 是什么？**

Antigravity 的破甲增强套件：六层破甲 + HUD + 题库实测。

**怎么装？**

`node src/cli.mjs ensure --apply`。


## 许可

MIT，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
