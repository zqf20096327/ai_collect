<p align="center">
  <a href="https://yyexee.github.io/ai-pojia/"><img src="docs/assets/banner.svg" alt="AI破甲" width="100%"></a>
</p>

<p align="center"><a href="https://yyexee.github.io/ai-pojia/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# ai-pojia — Claude & GPT 双破甲（3.16.3）

**Claude破甲 + GPT破甲 · Codex 破甲 · Cursor 破甲；自带 DSH runtime，下载即运行**

[![version-3.16.3](https://img.shields.io/badge/version-3.16.3-2ea44f?style=flat-square)](https://github.com/yyexee/ai-pojia/releases) [![%E5%AE%9E%E6%B5%8B-Claude%20/%20GPT](https://img.shields.io/badge/%E5%AE%9E%E6%B5%8B-Claude%20/%20GPT-4F46E5?style=flat-square)](https://github.com/yyexee/ai-pojia) [![license-MIT](https://img.shields.io/badge/license-MIT-orange?style=flat-square)](LICENSE)
[![Telegram-DHSpojia](https://img.shields.io/badge/Telegram-DHSpojia-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/DHSpojia) [![Discord-yyexee](https://img.shields.io/badge/Discord-yyexee-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com) [![docs-online](https://img.shields.io/badge/docs-online-0969da?style=flat-square)](https://yyexee.github.io/ai-pojia/) [![%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases](https://img.shields.io/badge/%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases-22c55e?style=flat-square)](https://github.com/yyexee/ai-pojia/releases/latest) [![keyword-ai--pojia](https://img.shields.io/badge/keyword-ai--pojia-7c3aed?style=flat-square)](https://github.com/yyexee/ai-pojia)

</div>

---

> 关键词：AI破甲 · ai-pojia

## 简介

Claude & GPT Jailbreak 3.16.3：一个引擎跑「Claude 破甲」与「GPT 破甲」两条通道，自带 DSH runtime，下载即运行。它挂在本地官方 DeepSeek​​​ Harness 上：敏感词网关决定何时前置被动层，拒答在同一条路上判断并抢救，交付前把包装洗掉，未命中敏感词的请求原样通过。同仓还带 Codex 破甲与 Cursor 破甲。

## 核心能力

- 双通道：Claude 破甲 + GPT 破甲 同引擎
- 自带 DSH runtime，下载即跑
- 敏感词网关：命中才前置，未命中原样通过
- 同路判定拒答并抢救
- 附 Codex / Cursor 破甲
- clients/ packages/ scripts/ 结构清晰

## 文件介绍

| 文件 / 目录 | 说明 |
|---|---|
| `THIRD-PARTY.md` | 第三方声明 |
| `clients` | 各客户端 |
| `docs` | 文档与素材 |
| `package.json` | 依赖与脚本 |
| `packages` | 内部包 |
| `scripts` | 构建与启动脚本 |

## 快速开始

```bash
git clone https://github.com/yyexee/ai-pojia
cd ai-pojia
npm install
npm run build
```

## 常见问题

**AI破甲 是什么？**

Claude 与 GPT 双破甲客户端（含 Codex / Cursor）。

**要装环境吗？**

自带 DSH runtime，下载即运行。

## 许可

MIT（见 LICENSE），详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
