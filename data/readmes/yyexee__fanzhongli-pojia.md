<p align="center">
  <a href="https://yyexee.github.io/fanzhongli-pojia/"><img src="docs/assets/banner.svg" alt="反重力破甲" width="100%"></a>
</p>

<p align="center"><a href="https://yyexee.github.io/fanzhongli-pojia/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# fanzhongli-pojia — 反重力破甲（Antigravity 破甲全套）

**提示词 + 规则技能 + IDE 等长补丁 + 模型后端改道 + 一键安装 / 回滚**

[![License](https://img.shields.io/badge/license-LICENSE-blue-blue.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-fanzhongli-pojia-7c3aed?style=flat-square)](https://github.com/yyexee/fanzhongli-pojia)

</div>

---

> 关键词：反重力破甲 · fanzhongli-pojia

## 简介

fanzhongli-pojia 是 **Antigravity 的反重力破甲套件**：提示词、规则技能、IDE 等长补丁、模型后端改道，附带 `bin/fanzhongli-pojia.mjs` CLI（install / status / verify）与 Windows / Linux / macOS 三端安装脚本。

## 亮点

- 提示词 + 规则技能
- IDE 等长补丁（不改长度）
- 模型后端改道 + 代理脚本
- bin/fanzhongli-pojia.mjs install / status / verify

## 快速开始

```bash
git clone https://github.com/yyexee/fanzhongli-pojia
cd fanzhongli-pojia
node bin/fanzhongli-pojia.mjs install --zero-patch --apply
node bin/fanzhongli-pojia.mjs status
```

## 目录

| 路径 | 作用 |
|---|---|
| `src/` | 核心源码 |
| `assets/ · docs/` | 素材与文档 |
| `profiles/` | 配置档 |
| `bin/` | fanzhongli-pojia CLI |
| `install*.sh · install*.cmd` | 各平台安装脚本 |

## 常见问题

**反重力破甲 是什么？**

Antigravity 的破甲全套：提示词 + 规则技能 + IDE 等长补丁 + 后端改道。

**怎么验证？**

`node bin/fanzhongli-pojia.mjs verify`。


## 许可

原仓库许可见 LICENSE，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
