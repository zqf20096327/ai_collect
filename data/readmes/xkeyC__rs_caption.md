<div align="center">

<img src="assets/icons/app.svg" width="96" alt="">

# RS Caption

离线实时字幕与翻译工具

中文 | [English](README.en.md)

<img src="docs/images/bar.png" width="780" alt="字幕条">

</div>

RS Caption 识别系统声音或麦克风输入，实时显示字幕和译文，也支持为音视频文件生成字幕。语音识别和翻译均在本机完成，翻译也可使用 OpenAI 兼容接口。

## 功能

- 实时字幕与翻译，支持原文、译文和双语显示
- 悬浮字幕条，支持置顶、锁定与鼠标穿透
- 为音视频文件生成 SRT、VTT、LRC、TXT
- 术语表、热词与识别纠错
- Android App，由电脑完成识别与翻译

<img src="docs/images/home.png" width="780" alt="设置窗口">

## 系统要求

| 项目 | 要求 |
|---|---|
| 操作系统 | Windows 10/11 x64，Linux x64（PipeWire） |
| GPU（推荐） | NVIDIA GTX 16 / RTX 20 系列或更新，驱动 580 及以上，可用显存 3.5 GB 以上 |
| 无 NVIDIA GPU | 支持 CPU 语音识别，翻译需使用在线接口 |

## 安装

从 [Releases](../../releases) 下载以下文件，解压到同一目录：

| 文件 | 说明 |
|---|---|
| `rs_caption-v<版本>-<系统>-x64` | 主程序 |
| `rs_caption-runtime-cuda-v<版本>-<系统>-x64` | GPU 运行库，使用 NVIDIA GPU 时需要 |

首次启动后，在「模型」页下载语音模型和翻译模型，然后在「首页」开始字幕。

## 模型

| 模型 | 用途 | 下载大小 | 显存 | 说明 |
|---|---|---|---|---|
| SenseVoice Small (GPU) | 语音识别 | 0.5 GB | 1.0 GB | 默认，速度快 |
| Fun-ASR-Nano | 语音识别 | 1.3 GB | 2.2 GB | 准确率更高，支持热词 |
| SenseVoice Small (CPU) | 语音识别 | 0.3 GB | – | 无需 GPU |
| Hy-MT2 1.8B | 翻译 | 1.1 GB | 2.1 GB | 默认，支持 33 种语言 |
| Qwen3 4B Instruct 2507 | 翻译 | 2.7 GB | 4.1 GB | 口语表达更自然，支持自定义提示词 |

## Android App

需要 Android 8.0 及以上版本，并与电脑处于同一局域网。在电脑端「移动 App」页开启「允许手机连接」，然后用手机扫描二维码。录制手机系统声音需要 Android 10 及以上版本。

## 构建

将 [local-multimodal-infra](https://github.com/mercallureAI/local-multimodal-infra) 克隆到本仓库的同级目录。

Linux（Nix）：

```bash
nix develop    # 无 NVIDIA GPU 时使用 nix develop .#cpu
cargo run --release -p rs_caption
```

Windows 及其他 Linux 发行版（Rust 1.99.1、Python 3.11+）：

```bash
python scripts/fetch_onnxruntime.py
cargo build --release -p rs_caption
python scripts/package_release.py
```

Android：

```bash
nix develop .#android -c scripts/build_android.sh --release
```

## 反馈

[Issues](../../issues) · QQ 群 1037016702

## 致谢

[local-multimodal-infra](https://github.com/mercallureAI/local-multimodal-infra)、[ONNX Runtime](https://github.com/microsoft/onnxruntime)、[Rune](https://github.com/anomalyco/rune)、[SenseVoice](https://github.com/FunAudioLLM/SenseVoice)、[Fun-ASR](https://github.com/QwenAudio/Fun-ASR)、[Hy-MT2](https://github.com/Tencent-Hunyuan/Hy-MT2)、[Qwen3](https://github.com/QwenLM/Qwen3)、[Silero VAD](https://github.com/snakers4/silero-vad)、[思源黑体](https://github.com/adobe-fonts/source-han-sans)、[Fluent UI System Icons](https://github.com/microsoft/fluentui-system-icons)

## 许可证

[AGPL-3.0](LICENSE)
