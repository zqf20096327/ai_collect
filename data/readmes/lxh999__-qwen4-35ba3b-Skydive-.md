# Skydive Suite

**基于 Qwen4-35B-A3B 的完全本地实时桌面助手。** 它能看、能听、能说、能动——理解屏幕内容、
操作用户电脑，支持**文字对话**与**语音对话**双通道；屏幕识别采用**多并发异步流式**架构，
模型可主动思考、主动纠偏。附带一个把运营决策交给本地模型的《云顶之弈》自动驱动示例。
所有推理均在本机完成，无任何云端依赖。

核心能力速览：

- **可操作电脑**：视觉理解 → 决策 → 键鼠执行闭环，指令冲突时实时裁决「继续 or 更改」，
  **不中断当前工作流**（原子动作完成后无缝调整）。
- **多并发异步流式识屏**：14fps 本地采集 + 画面差异触发理解，4 路 VLM 并发，视觉槽与
  对话槽互不抢占。
- **TTS 首字节延迟仅 0.23 秒**：流式收流 + 抖动缓冲 + 匀速喂声卡，中文音色自然流畅。
- **低打扰**：用户说话时主动让路，空闲时模型主动巡检纠偏。

> 本仓库原创代码以 **Apache-2.0** 发布（`LICENSE`）。它集成多个开源项目与开源模型，
> 全部来源、许可证与开发者致谢见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。

## 本机配置（全部实测数据的采集环境）

| 项 | 配置 |
|---|---|
| CPU | AMD Ryzen 9 7950X3D，16 核 32 线程 |
| GPU | NVIDIA GeForce RTX 5070 Ti，16 GB 显存，compute capability 12.0（Blackwell sm_120） |
| 内存 | 62.8 GB |
| 主板 | Micro-Star MS-7E83（BIOS 1.A3A） |
| 系统 | Windows 11 专业版 build 26300 |
| 显示 | 3840×2160 @131Hz（主）+ 1920×1080 @240Hz |
| 运行时 | CUDA 13.x，驱动 621.47 |

## 组件与版本

| 组件 | 版本 | 角色 | 许可证 |
|---|---|---|---|
| basalt | **0.9.0** | 本地推理引擎，OpenAI 兼容 API `:8080` | MIT（上游） |
| Qwen4-35B-A3B-Unbound-NVFP4-PLE-Q8_0 | 见下载脚本 | 视觉/游戏链路模型 | Apache-2.0 |
| Qwen4-35B-A3B-Agentic387-UD-IQ4_XS | 见下载脚本 | 助手/长上下文模型 | Apache-2.0 |
| faster-whisper（whisper-small） | 1.2.1 | 本地语音识别 | MIT |
| AstraTTS | v1.2.2 | 语音合成 `:5000` | MIT（上游） |
| Skydive / tft-driver | 本仓库 | 本地桌面助手主体 / 云顶驱动示例 | Apache-2.0 |

## 目录

```
├── LICENSE / THIRD_PARTY_NOTICES.md   许可与第三方致谢（必读）
├── PERFORMANCE.md                     本机性能参数与实测延迟
├── skydive/                           Skydive 助手主体（config/capture/decision/executor/voice/asr/webconsole）
├── tft-driver/                        云顶驱动示例（driver_v3/cmd_bridge/coach/board_exec/switch）
├── astra-tts/                         TTS 接入说明
├── basalt-config/                     引擎配置定稿（NVFP4 / IQ4_XS 两套，互斥加载）
├── scripts/                           模型下载与启动脚本
├── licenses/                          上游许可证副本
└── docs/                              补充说明
```

## 快速开始

1. **下载模型**（体积大，不随仓库分发）：`scripts/download_models.ps1` 或 `.sh`
2. **装依赖**：`pip install -r skydive/requirements.txt -r tft-driver/requirements.txt`
3. **配引擎**：改 `basalt-config/*.json` 里的 `model` 与 `expert-profile-save` 路径，
   然后 `basalt serve --config basalt-config/basalt_config-nvfp4.json`
4. **起助手**：`cd skydive && python webconsole.py` → 打开 `http://127.0.0.1:5002`
5. **起云顶驱动**（可选）：先按 `tft-driver/s19_kb.example.py` 说明填充赛季数据，
   再 `cd tft-driver && python switch.py`（Ctrl+Del 启停）

## 关键配置（定稿实测值）

**引擎 NVFP4**：`max-context 2048`、`max-running 18`、`kv-resident 0`（KV 全显存）、
`prefill-cpu-share 0.0`（GPU 全量预填充）、`spec 6`、`kv int8`、`vision dynamic`。

**Skydive 流式**：`STREAM_FPS 14`（本地采集）、`STREAM_VISION_SLOTS 4`（VLM 并发）、
`STREAM_VISION_DIFF_THRESH 3.0`（变化触发）、`STREAM_VISION_MAX_TOKENS 64`（思考仍 `low`）、
`STREAM_IMG_SIDE 512`、`STREAM_MAX_INPUT_TOKENS 800`。

调参依据与 A/B 对照见 `PERFORMANCE.md`。

## 免责声明

云顶之弈自动运营涉及第三方在线游戏的自动化操作，可能违反其服务条款；本仓库仅作技术
研究与学习用途。项目与 Riot Games、腾讯、阿里巴巴、OpenAI 等上游权利人无隶属关系。
软件按「现状」提供，不提供担保（详见 `LICENSE`）。
