<p align="center">
  <a href="https://bharinosha.github.io/voice-clone/"><img src="docs/assets/banner.svg" alt="声音克隆" width="100%"></a>
</p>

<p align="center"><a href="https://bharinosha.github.io/voice-clone/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# 声音克隆 · VoiceClone（本地 AI 语音工作室）

**本地优先的开源语音工作室** — 克隆 / 设计 / 配音 / 听写 / 转录 / 有声书，646 种语言，跑在你的笔记本、台式机、服务器、手机和平板上。

[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](LICENSE)
[![Languages](https://img.shields.io/badge/languages-646-7c3aed?style=flat-square)](https://bharinosha.github.io/voice-clone/)
[![keyword](https://img.shields.io/badge/keyword-voice--clone-7c3aed?style=flat-square)](https://github.com/bharinosha/voice-clone)

</div>

---

## 它是什么

一个本地优先的 AI 语音工作室：**克隆声音、设计音色、配音、听写、转录、有声书**，支持 646 种语言。
Electron 桌面前端 + Python 后端（FastAPI）+ 推理引擎 + CLI + MCP server。

## 功能

- **声音克隆**：短样本克隆音色
- **音色设计**：用描述生成新音色
- **配音 / 有声书**：长文本分段合成与导出
- **听写 / 转录**：语音 ↔ 文字
- **646 种语言**：多语言 TTS
- **多端**：桌面（Electron）、服务器、手机 / 平板
- **本地优先**：默认本机推理，可选 GPU 加速

## 快速开始

```bash
git clone https://github.com/bharinosha/voice-clone
cd voice-clone

# 后端依赖
python -m venv .venv && . .venv/bin/activate
python -m pip install -r requirements.txt
# 前端 / 桌面
bun install
bun run dev
```

详见 `docs/`。

## 目录

| 路径 | 作用 |
|---|---|
| `backend/` | FastAPI 后端：api / core / engines / services / speech_client |
| `electron/` | 桌面前端（Electron + TS） |
| `cli/` | 命令行（`voiceclone_cli`） |
| `docs/` | 文档 |
| `deploy/` · `Dockerfile` | 部署 |
| `backend/mcp_server.py` | MCP server |

## 常见问题

**声音克隆 是什么？** — 用短样本克隆音色，再用它合成语音。

**支持多少语言？** — 646 种。

**能本地跑吗？** — 能，本地优先，默认本机推理。

## 许可

AGPL-3.0，见 [LICENSE](LICENSE)、`LICENSE-NOTICE.md` 与 [NOTICE](NOTICE)。
