<div align="center">

<img src="docs/assets/banner.png" width="900" alt="ComfyUI Studio" />

# ComfyUI Studio

**本地 AI 创作台 —— 出图、修图、出片，一套界面跑完。**

不用打开 ComfyUI 网页，不用拖节点、连线条：装好、指一下模型目录，写提示词就能拿到成品。

![平台](https://img.shields.io/badge/平台-Windows%2010%2F11%20x64-0b7285?style=flat-square)
![版本](https://img.shields.io/badge/版本-v0.1.0-5f3dc4?style=flat-square)
![引擎](https://img.shields.io/badge/引擎-本地%20ComfyUI%20%2B%20MiniMax%20云端-1c7ed6?style=flat-square)
![授权](https://img.shields.io/badge/授权-学习研究免费%20·%20禁止商用-d9480f?style=flat-square)

[下载安装包](https://github.com/JGRFW/ComfyUI-Studio/releases/latest) · [快速开始](#快速开始) · [功能一览](#功能一览) · [常见问题](#常见问题)

</div>

---

## 它是什么

ComfyUI Studio 是一个 Windows 桌面客户端，把 ComfyUI 的本地推理能力收进一套为「出片」设计的界面里。左侧写提示词、选比例分辨率，右侧直接看画面一帧帧长出来；图片、视频、局部重绘、长片续写都在同一个窗口完成。

它自带引擎调度：检测本机 ComfyUI 有没有在跑，没有就静默拉起；任务结束随程序一起收掉，不给你留一个占着 8188 端口的孤儿进程。除了本地模型，也可以切到 MiniMax 云端，用 API Key 直接出图出片——断网、没装模型、显存吃紧的时候，仍然有东西可用。

> 本项目为个人作品，与 ComfyUI 官方（Comfy Org）、MiniMax、阿里云通义千问无隶属关系，仅调用其公开接口与开源节点。

<sub>**English** — ComfyUI Studio is a Windows desktop workstation for local AI creation: text-to-image, image editing, text-to-video, first/last-frame, multi-reference and segmented long video in one window. It boots your local ComfyUI silently, maps a VRAM budget onto backend flags, and can switch to the MiniMax cloud API. UI ships in Chinese and English.</sub>

## 突出点

- **开箱即用，不碰命令行。** 自动识别 ComfyUI 的 `python_embeded`、`.venv`、便携包等各类 Python 位置，自动补 `--listen`、`--port`、`--preview-method auto`；顶栏填一个显存数字，就直接翻译成后端的 `--novram / --lowvram / --reserve-vram` 参数，预算是硬上限，不是心理安慰。
- **一条链路走完「图 → 片」。** 文生图、图像编辑、文生视频、首尾帧、多参考融合、分段长视频，六个入口共用一套素材、参数与成果库，不用在几个工具之间倒文件。
- **长片是「续写」，不是「拼接」。** 分段生成时上一段的尾部 latent 直接作为下一段上下文（可选 RGB 尾帧模式），配合 39 帧衔接、跨段曝光锁定与末尾整片 1080P/2K/4K 高清，几十秒的片子接缝处不跳帧、不忽明忽暗。
- **修图不靠重画。** 最多 16 张参考图，第 1 张当底图，其余供「换衣服 / 换场景 / 加道具」；画布上涂抹即局部重绘，没涂的地方按蒙版贴回原图；跑完还会自动比对编辑前后的差异，改没改一眼就知道。
- **模型库认得全。** 磁盘扫描 + 后端 `/models` 双向对齐，`extra_model_paths.yaml`、目录联接、多模型根都能列出来；读 safetensors 头部张量维度来配编码器（Qwen-Image 只吃 4096 维这类问题自动处理），fp8、int8、nvfp4、GGUF 各走各的加载器。
- **过程看得见。** WebSocket 实时进度 + 采样预览帧，阶段、已用时间、预计剩余、百分比四栏同步；任务按显存预算排队，随时可停；出错给的是「哪个权重、哪个节点、缺什么」，还能一键复制诊断信息。
- **一套界面两种引擎。** 本地 ComfyUI 全离线跑；MiniMax 云端按需切换，区域、模型名、限流退避、错误码解释都在客户端里处理好了。
- **细节是打磨过的。** 5 套配色、中英双语、结果区滚轮缩放、右键删除/另存/打开目录、按图片真实比例排版、放大查看可拖动平移，作品自动按「日期_时间_id」另存到你指定的目录。

## 功能一览

| 工作区 | 能做什么 | 关键能力 |
| --- | --- | --- |
| **生图** | 文生图 | 比例 1:1 / 16:9 / 9:16 / 21:9…或自定义；480P–4K 或自定义长边；负向提示；云端一次最多 9 张；1080P 以上自动 latent 放大 + 3 步精修 |
| **编辑** | 图像编辑 / 合成 / 局部重绘 | 16 张参考图；第 1 张当底图；多图换装换景；涂抹蒙版重绘；官方 Qwen-Image 2.1 编辑配方与 prompt enhancer；编辑效果差异检测 |
| **文生视频** | 文字出片 | 1–60 秒；480P–4K；可选音频 VAE 出声；H3 原生文生视频链路 |
| **首尾帧** | 图生视频 | 指定首帧、尾帧，中间由模型补完；任意常用比例 |
| **多参考** | 多模态参考融合 | 9 张参考图 + 3 段参考视频 + 3 段参考音频；`<Picture 1>`、`<Video 1>`、`<Audio 1>` 引用，点缩略图直接插入 |
| **分段长视频** | 做长片 | 每段独立提示词 / 秒数 / 种子；latent 尾帧续写或 RGB 尾帧；衔接 5 / 22 / 39 / 56 帧；跨段曝光锁定；末尾整片 1080P / 2K / 4K；音画合并输出 |
| **搜索** | 找参考 | 全网关键词搜索，链接与图片并列，图片可看原图 |
| **成果** | 作品库 | 最多 2000 条记录；按入口分类；右键删除 / 另存 / 打开所在文件夹；自动另存到自定义目录 |
| **设置** | 引擎与模型 | 本地 / 云端切换；视频与图像六个槽位分别指定权重；模型浏览、搜索、LoRA 导入；显存预算与并发；一键诊断 |

## 界面一览

<div align="center">
<img src="docs/assets/shot-t2i.png" width="900" alt="生图工作区" />
<sub><b>生图</b> · 写提示词、选比例分辨率，采样过程实时预览，38 秒出片</sub>
</div>

<div align="center">
<img src="docs/assets/shot-edit.png" width="900" alt="图像编辑工作区" />
<sub><b>编辑</b> · 16 张参考图，画布上涂抹即局部重绘，未涂抹区域按蒙版回贴</sub>
</div>

<div align="center">
<img src="docs/assets/shot-video.png" width="900" alt="多参考融合工作区" />
<sub><b>多参考</b> · 9 图 + 3 视频 + 3 音频，<code>&lt;Picture 1&gt;</code> 标签点一下缩略图就插进提示词</sub>
</div>

<div align="center">
<img src="docs/assets/shot-long.png" width="900" alt="分段长视频工作区" />
<sub><b>分段长视频</b> · 每段独立描述 / 秒数 / 种子，39 帧过渡、跨段曝光锁定、末尾整片高清</sub>
</div>

## 快速开始

**系统要求**

| 项目 | 要求 |
| --- | --- |
| 系统 | Windows 10 / 11 64 位 |
| 显卡 | NVIDIA 显卡，建议 8 GB 显存起（H3 编码器会自动挑低比特量化版） |
| 本地引擎 | ComfyUI 0.46 以上（0.47 对 H3 节点支持更完整） |
| 云端模式 | 一个 MiniMax 开放平台 API Key，无需本地模型 |

**三步开跑**

1. 从 [Releases](https://github.com/JGRFW/ComfyUI-Studio/releases/latest) 下载 `ComfyUIStudio-0.1.0-x64-setup.exe`，双击安装。
2. 打开「设置 → 本地引擎」，填两个目录：**ComfyUI 安装目录**（含 `main.py` 的那一层）和**模型目录**（可直接填 ComfyUI 根目录，程序会自动找 `models` 或 `Shared\models`），保存。
3. 顶栏把「显存」填成本机实际可用 GB，回「生图」写好提示词、选比例和分辨率，点「生成图片」。

想先试云端：设置里把引擎切到「MiniMax 云端」，填 Key、选区域，直接出图出片，不依赖本地模型。

## 本地模型支持

| 方向 | 支持 | 说明 |
| --- | --- | --- |
| 生图 | MiniMax H3 Image | 直连 ComfyUI 原生 `comfy_extras` 节点，不需要装任何第三方插件 |
| 生图 | Qwen-Image 2.1 / 2.5、Flux、SDXL / SD、Krea 2、MOSS-Image | 按各架构官方配方建图，量化与精度参数自动匹配 |
| 编辑 | Qwen-Image 2.1 Edit | 官方编辑模板 + 官方 prompt enhancer，多图参考与蒙版重绘同链 |
| 视频 | MiniMax H3（T2V / FL2VA / REF2VA） | 首尾帧、多参考、音频支路都在原生节点上完成 |
| 视频 | 其它视频权重 | 按后端 `/object_info` 的真实节点与签名适配 |
| 编码器 | 32B、9B、nvfp4、int8、GGUF 等 | 读 safetensors 头部判断维度，H3 只认配套编码器，不按显存乱降级 |
| LoRA | 任意 safetensors | 多行卡片式挂载、独立强度、单独开关；外部文件一键导入 `models/loras` |
| 放大 | 常用 upscale 模型 | 长视频末尾整片高清与生图 latent 精修都会用到 |

H3 之外的模型统一走通用 `KSampler` 链路，采样器与调度器列表直接取后端 `/object_info` 的枚举（40+ 项），选了就一定能跑。

## 云端引擎

| 能力 | 模型 |
| --- | --- |
| 文生图 | `image-01`、`image-01-live`（可自定义模型名） |
| 文生视频 | `MiniMax-Hailuo-02`、`MiniMax-Hailuo-2.3`、`T2V-01-Director`（支持 `[Push in]`、`[Pan left]`、`[Static shot]` 等镜头指令） |
| 图生视频 | `MiniMax-Hailuo-02`、`MiniMax-Hailuo-2.3`、`I2V-01-Director`、`S2V-01`（主体参考） |

区域可选国内 `api.minimax.cn`、国际 `api.minimax.io` 与旧域名；限流、并发、余额、内容安全等错误都有中文说明，可重试的自动退避。API Key 只保存在本机设置文件里。

## 进阶玩法

- **自定义 sigma**：高级面板里填「从大到小、最后是 0」的浮点表，直接喂给 `ManualSigmas`，不装插件、不改采样器；不填时跑官方默认那一组，行为完全不变。
- **提示词扩写**：指定 `_pe_` / `t2i` / `i2i` 类小模型后，生成前先让 `TextGenerateV2` 把提示词写细；扩写失败自动回退原文重跑，不拖死整单。
- **长视频参数**：段间衔接帧越多越稳（39 帧为默认平衡点），「尾帧续写 latent」最快最贴，「尾帧画面 RGB」更贴但多一次解码；跨段曝光锁定用来压接缝亮度差。
- **显存预算**：数字改了要重启后端才真正生效，程序会提示；预算同时决定并发数与预览图最长边。
- **诊断信息**：设置页「复制诊断信息」把后端版本、权重挑选结果、日志尾部一次打包，排障时直接贴出来。

## 常见问题

**必须自己装 ComfyUI 吗？**
本地模式需要；云端模式不需要，装完填 Key 就能用。

**素材会上传到服务器吗？**
本地模式全程不出本机；云端模式只按官方接口提交生成所必需的输入，Key 与设置都存在本地。

**8G 显存能跑吗？**
可以。把顶栏显存填成 6–8，生图与 720P 视频都能出片，编码器会自动挑低比特量化版。

**原来的 ComfyUI 工作流还能用吗？**
这个客户端不读工作流 JSON，它按参数直接建图；库里的模型、LoRA、放大模型都能被扫到并选用。

**换电脑要重新配吗？**
设置与作品库在 `%APPDATA%\ComfyUI Studio`，整个目录拷过去即可；首次启动也会自动迁移旧版本的数据目录。

**出片存在哪？**
先进「成果」库，同时在设置里指定的保存目录另存一份，文件名是「日期_时间_id」。

## 版本与更新

当前版本 **v0.1.0**。更新记录见 [CHANGELOG.md](CHANGELOG.md)，安装包统一发布在 [Releases](https://github.com/JGRFW/ComfyUI-Studio/releases)。

## 授权与声明

- 本软件**仅供本地学习与技术研究**使用，**禁止商用**、售卖、出租或二次分发源码与安装包。
- 界面设计与代码版权归 **AICG3D** 所有，未经授权不得复制、模仿或转载。完整条款见 [LICENSE](LICENSE)。
- 生成内容的著作权与合规责任由使用者自行承担；请勿生成违法、侵权或虚假内容。
- 模型权重由第三方发布，请自行确认其开源许可与使用范围；本仓库不包含任何模型权重。
- 软件不联网上传提示词与素材（云端模式除外，且仅提交生成所必需的输入）。

## 致谢

感谢 [ComfyUI](https://github.com/comfyanonymous/ComfyUI) 提供本地推理底座，[MiniMax 开放平台](https://platform.minimaxi.com) 提供云端模型能力，Qwen-Image 提供图像编辑配方，以及 Electron 与 ws 开源项目。

<div align="center"><sub>© AICG3D · 保留所有权利</sub></div>
