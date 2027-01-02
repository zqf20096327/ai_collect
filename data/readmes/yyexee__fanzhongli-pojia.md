<p align="center">
  <a href="https://yyexee.github.io/fanzhongli-pojia/"><img src="docs/assets/banner.svg" alt="反重力破甲" width="100%"></a>
</p>

<p align="center"><a href="https://yyexee.github.io/fanzhongli-pojia/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# fanzhongli-pojia — 反重力破甲（Antigravity 破甲全套）

**提示词 + 规则技能 + IDE 等长补丁 + 模型后端改道 + 一键安装 / 回滚**

[![version-4.0.6](https://img.shields.io/badge/version-4.0.6-2ea44f?style=flat-square)](https://github.com/yyexee/fanzhongli-pojia/releases) [![license-MIT](https://img.shields.io/badge/license-MIT-orange?style=flat-square)](LICENSE)
[![Telegram-DHSpojia](https://img.shields.io/badge/Telegram-DHSpojia-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/DHSpojia) [![Discord-yyexee](https://img.shields.io/badge/Discord-yyexee-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com) [![docs-online](https://img.shields.io/badge/docs-online-0969da?style=flat-square)](https://yyexee.github.io/fanzhongli-pojia/) [![%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases](https://img.shields.io/badge/%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases-22c55e?style=flat-square)](https://github.com/yyexee/fanzhongli-pojia/releases/latest) [![keyword-fanzhongli--pojia](https://img.shields.io/badge/keyword-fanzhongli--pojia-7c3aed?style=flat-square)](https://github.com/yyexee/fanzhongli-pojia)

</div>

---

> 关键词：反重力破甲 · fanzhongli-pojia

## 简介

Infinite Gen N · Antigravity Armor（AGArmor）：Antigravity 破甲全套，四层能力——提示词 / 规则技能 / IDE 等长补丁（改字节不改文件长度）/ 模型后端改道（divert）。一条 CLI 管 install / status / verify / uninstall，Windows / Linux / macOS 都有脚本，配置档放 profiles/，另附中文使用教程、验证脚本与改道代理启动脚本。

## 核心能力

- 四层：提示词、规则技能、IDE 等长补丁、后端改道
- 等长补丁：改字节不改文件长度
- 一条命令：install / verify / uninstall
- 三平台脚本：cmd / ps1 / sh + 中文入口
- profiles/ 配置档可切换
- 校验脚本 verify.cmd / verify.ps1

## 文件介绍

| 文件 / 目录 | 说明 |
|---|---|
| `00-点我开始.cmd` | 一键入口 |
| `LINUX.md` | Linux 说明 |
| `MACOS.md` | macOS 说明 |
| `README_CN.md` | 中文说明 |
| `README_EN.md` | 英文说明 |
| `assets` | 素材 |
| `bin` | CLI |
| `docs` | 文档 |
| `ensure-proxy.vbs` | 代理保活 |
| `fanzhongli-pojia.config.json` | 主配置 |
| `install-linux.sh` | Linux 安装 |
| `install-zero-patch.cmd` | 零补丁安装 |
| `install.cmd` | Windows 安装 |
| `install.ps1` | PowerShell 安装 |
| `install.sh` | Linux/macOS 安装 |
| `package.json` | 依赖与脚本 |
| `profiles` | 配置档 |
| `relnotes-v3.2.0.md` | 旧版发布说明 |
| `relnotes-v3.3.0.md` | 旧版发布说明 |
| `scripts` | 脚本 |
| `src` | 核心源码 |
| `start-proxy.cmd` | 起改道代理 |
| `start-proxy.ps1` | 起改道代理 |
| `start-proxy.sh` | 起改道代理（类 Unix） |
| `start.sh` | 启动 |
| `tests` | 目录 |
| `uninstall-linux.sh` | Linux 卸载 |
| `uninstall.cmd` | 卸载 |
| `uninstall.ps1` | PowerShell 卸载 |
| `uninstall.sh` | 类 Unix 卸载 |
| `verify.cmd` | 校验（cmd） |
| `verify.ps1` | 校验（PowerShell） |
| `使用教程.md` | 中文教程 |
| `使用说明.txt` | 使用说明 |
| `修正代理.cmd` | 代理修正 |
| `升级.cmd` | 中文升级入口 |
| `卸载.cmd` | 中文卸载入口 |
| `安装.cmd` | 中文安装入口 |
| `改我破甲.cmd` | 改配置入口 |
| `验证.cmd` | 中文验证入口 |

## 快速开始

```bash
git clone https://github.com/yyexee/fanzhongli-pojia
cd fanzhongli-pojia
node bin/agarmor.mjs install --zero-patch --apply
node bin/agarmor.mjs status
```

## 常见问题

**反重力破甲 是什么？**

Antigravity 的破甲全套：提示词 + 规则技能 + IDE 等长补丁 + 后端改道。

**怎么验证？**

`node bin/agarmor.mjs verify`。

## 许可

MIT（见 LICENSE），详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
