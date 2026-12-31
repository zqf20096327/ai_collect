<p align="center">
  <a href="https://zeeekh35k.github.io/voice-cloning/"><img src="docs/assets/banner.svg" alt="语音克隆" width="100%"></a>
</p>

<p align="center"><a href="https://zeeekh35k.github.io/voice-cloning/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# 语音克隆 · VoiceCloning（本地 AI 声音工作室）

**开源本地 AI 语音工作室** — 克隆任意声音、生成语音、在任意 App 里听写、用你自己的声音和 Agent 对话；完整语音 I/O 栈全部跑在本机。

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-voice--cloning-7c3aed?style=flat-square)](https://github.com/zeeekh35k/voice-cloning)

</div>

---

## 它是什么

本地运行的语音 I/O 全栈：**克隆声音 → 生成语音 → 听写 → 和 Agent 用你的声音对话**。

- 克隆：几秒样本即可克隆音色
- 生成：多语言 TTS（600+ 语言支持）
- 听写：把语音转成文字，可注入任意 App
- 本地推理：默认不出本机
- 提供桌面应用（Tauri）+ 后端服务 + CLI

## 目录

| 路径 | 作用 |
|---|---|
| `backend/` | Python 后端（推理 / 音频处理 / API） |
| `app/` | 桌面前端（Tauri + TS） |
| `tauri/` | 桌面壳 |
| `docs/` | 文档 |
| `scripts/` | 安装 / 构建 / 工具脚本 |
| `docker-compose.yml` · `Dockerfile` | 容器运行 |

## 快速开始

```bash
git clone https://github.com/zeeekh35k/voice-cloning
cd voice-cloning

# 后端（Python）
python -m pip install -r requirements.txt
# 或 Docker
docker compose up
```

更多安装 / 模型 / GPU 说明见 `docs/`。

## 常见问题

**语音克隆是什么？** — 用一小段参考音频克隆音色，再用该音色合成新的语音。

**能本地跑吗？** — 能，整套语音 I/O 栈默认本地运行。

**支持多少种语言？** — 600+ 语言（见 `docs/`）。

## 许可

MIT，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
