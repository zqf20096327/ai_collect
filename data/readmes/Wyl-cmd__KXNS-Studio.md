# KXNS 智能视频工坊 · KXNS AI Video Studio

一句话生成带立体声的视频 —— 面向普通用户的 MiniMax-H3 本地桌面软件。

> 基于开源项目 [h3-ncnn-vulkan](https://github.com/nihui/h3-ncnn-vulkan)（作者 nihui）与 MiniMax-H3 模型。
> 所有计算都在本机完成，不上传任何内容。

![界面截图](docs/screenshot.png)

## 下载

到 [Releases](https://github.com/Wyl-cmd/KXNS-Studio/releases/latest) 下载便携包：

| 文件 | 内容 |
|---|---|
| `KXNS-Studio-1.0.3-win64.zip` | 只有软件本体（约 13 MB） |
| `KXNS-Studio-1.0.3-win64-with-engine.zip` | 软件 + 生成引擎及其许可文件（约 26 MB，推荐） |

两个包都**不含模型**（206 GB，受模型许可约束，需自行下载，见下文）和 `ffmpeg.exe`（GPLv3，可选）。

## 功能

- **三种创作方式**：文字生成（T2VA）、首尾帧（FL2VA）、参考创作（图片/视频/音频，Ref2VA）
- **中文提示词**：一键给引擎打 UTF-8 清单补丁，自动备份官方原版，可还原
- **素材自动转码**：MP4/MOV/AVI/FLV/TS 等视频、BMP/GIF/TIFF/HEIC 等图片、MP3/M4A/FLAC 等音频，上传后自动转成引擎需要的格式（需要可选的 `ffmpeg.exe`）
- **硬件自适应**：读取本机内存和显存，自动给出安全预算；权重优先放在内存和显存，只有不足时才用磁盘
- **便携版**：解压即用，不写注册表、不装系统服务、不依赖 Python
- **作品库**：自动归档生成的视频和参数元数据

## 运行要求

| 项目 | 要求 |
|---|---|
| 系统 | Windows 10 / 11 x64 |
| 显卡 | 支持 Vulkan 的独立显卡；**建议 8 GB 显存以上**（12 GB 实测） |
| 内存 | 16 GB 起步，**建议 64 GB 以上**（大模型权重要常驻内存） |
| 磁盘 | 完整模型 206 GB；仅文字生成约 128 GB |
| 运行库 | WebView2（Windows 10/11 一般已自带） |

> 集成显卡（如 Intel UHD）无法用于生成，软件会自动选择独立显卡。

## 快速开始

1. 下载 **h3-ncnn-vulkan** 官方 Windows 发布包，把 `h3-ncnn-vulkan.exe` 放到本软件同一目录：
   <https://github.com/nihui/h3-ncnn-vulkan/releases>
2. 下载模型到 `models/`（默认读取 `models/h3`）：
   - HuggingFace：<https://huggingface.co/nihui-szyl/h3-ncnn>
   - ModelScope：<https://www.modelscope.cn/models/nihuisyzl/h3-ncnn>
   - 完整模型约 206 GB；只想文字生成可只下 T2VA 部分（约 128 GB），下载清单见上游 README。
3. （可选）下载 **ffmpeg** 放到软件目录，用于 MP4/MOV 等素材自动转码：
   <https://www.gyan.dev/ffmpeg/builds/>（选 essentials，解压后把 `ffmpeg.exe` 提出来）
4. 双击 `KXNS-Studio.exe`。第一次到「设置 → 中文提示词」点「启用中文提示词」。
5. 回到「创作」，写一句中文描述，点「生成视频」。

模型如果是目录链接（junction）也可以，例如把 `models` 链接到更快的固态硬盘。

## 从源码运行 / 打包

```bat
python -m venv .venv
.venv\Scripts\pip install flask pywebview pyinstaller
.venv\Scripts\python desktop.py
```

打包成单文件 exe：

```bat
build.bat
```

## 性能参考（RTX 4070 Ti 12 GB / 128 GB 内存 / NVMe）

| 模式 | 参数 | 实测耗时 |
|---|---|---|
| 文字生成 | 640×352 / 124 帧 / 50 步 | 约 21 分钟 |
| 文字生成 | 832×480 / 124 帧 / 50 步 | 约 41 分钟 |
| 文字生成 | 640×352 / 56 帧 / 50 步 | 约 10 分钟 |
| 极速预览 | 320×192 / 22 帧 / 17 步 | 约 6 分钟（首次含约 1.5 分钟加速缓存） |
| 参考创作 | 832×480 / 56 帧 / 40 步 | 约 19 分钟 |
| 参考创作 | 288×512 / 345 帧 / 50 步 | 约 2 小时 |

每次生成都会把约 100 GB 权重从磁盘读入内存，模型放在 NVMe 上能显著缩短加载时间。

## 已知限制

- 单段视频最长 345 帧（14.4 秒）；12 GB 显存下“参考创作”建议 640×352/124 帧以内。
- 参考视频只提供动作参考，**动作要在提示词里按顺序写清楚**，否则模型会自由发挥。
- 参考图长宽比必须在 1:4–4:1 之间；短边过大（超过约 1000）会超出 Vulkan 单缓冲上限，软件默认压到 768。
- 参考创作不是逐帧复刻，动作相似度受分辨率、帧数和提示词影响。

## 许可

- 本软件代码：**MIT**，见 [LICENSE](LICENSE)
- 推理引擎 h3-ncnn-vulkan：**Apache-2.0**（本软件通过命令行调用，并对 exe 的清单加过 UTF-8 声明）
- 模型权重：**MiniMax H3 Community License**，需从官方渠道下载并遵守其条款，本仓库不包含模型
- 可选组件 ffmpeg：**GPLv3**，本仓库不包含，请自行下载
- 其他第三方组件与许可：见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

---

**KXNS 科技团队 · KXNS Tech Team** —— 让每个人都能做视频。
