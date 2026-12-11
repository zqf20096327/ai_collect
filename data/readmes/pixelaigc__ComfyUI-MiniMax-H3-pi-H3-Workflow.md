# ComfyUI MiniMax H3 · pi-H3 / pi-H3 1.5 Workflow

<div align="center">

**MiniMax H3 首尾帧视频生成工作流｜FL2VA · 同步音频 · 2/4 步加速｜新增 pi-H3 1.5 版**

[![ComfyUI](https://img.shields.io/badge/ComfyUI-Workflow-2ea44f?style=flat-square)](https://github.com/comfyanonymous/ComfyUI)
[![MiniMax H3](https://img.shields.io/badge/MiniMax-H3-7c3aed?style=flat-square)](https://huggingface.co/Comfy-Org/MiniMax-H3)
[![pi-H3](https://img.shields.io/badge/pi--H3-1.0-06b6d4?style=flat-square)](https://huggingface.co/Lakonik/pi-H3)
[![pi-H3 1.5](https://img.shields.io/badge/pi--H3-1.5-0ea5e9?style=flat-square)](https://huggingface.co/Lakonik/pi-H3)
[![Platform](https://img.shields.io/badge/Platform-Windows-0078d4?style=flat-square)](#windows-注意事项)

[中文](#中文说明) · [English](#english-summary)

</div>

![pi-H3 workflow overview](assets/pi-H3-Workflow.png)

## 中文说明

这是一个面向 **MiniMax H3** 的 ComfyUI **FL2VA（First/Last Frame to Video and Audio）** 工作流集合：根据提示词与首帧、尾帧生成带同步音频的视频，并通过 pi-H3 Adapter 把采样压缩到 **2 步或 4 步**。

仓库现在提供两代工作流，按需二选一导入：

| 工作流 | pi-H3 版本 | 实测环境 | 默认参数 | 适合场景 |
|---|---|---|---|---|
| [`pi-H3-DWD-3060-2.json`](pi-H3-DWD-3060-2.json) | pi-H3 1.0（2 / 4 步） | RTX 3060 12GB | 2 步 · 16:9 · 0.97 MP · 10 s | 低显存入门、快速出片、长时长测试 |
| [`pi-H3-1_5-DWD-4070-12.json`](pi-H3-1_5-DWD-4070-12.json) | **pi-H3 1.5（2 / 4 步）** | RTX 4070 系列 | 4 步 · 16:9 · 0.49 MP · 10 s | 图生视频更稳、漂移与闪烁更少 |

> [!WARNING]
> 两代工作流共用同一套 MiniMax H3 基础模型，但 **Adapter（LoRA）不通用**。1.0 用 `pi_h3_*step_dwd_adapter_*`，1.5 用 `pi_h3_1_5_*step_dwd_adapter_*`，请按下方模型表分别下载，并在 `pi-H3 Adapter` 节点里选对文件名。

### 工作流亮点

- 支持首帧、尾帧或首尾帧联合约束，视频与音频同步生成
- pi-H3 2-step / 4-step Adapter 可切换（1.0 与 1.5 两套权重）
- 使用 Sol Block Sparse Attention 加速采样，可绕过改用 Dense Attention
- 使用 DWD Decode 在最后一步直接预测像素、跳过视频 VAE，降低长视频解码压力
- 内置画幅、分辨率、时长、提示词控制；1.5 版额外提供 `noise_seed` 便于复现
- 针对 Windows + RTX 3060 12GB / RTX 4070 系列做过实测

### 3060 12GB 实测（pi-H3 1.0 工作流）

| 设置 | 耗时 / 能力 |
|---|---:|
| 768P · 8 秒 · 4 步 | 约 404 秒 |
| 768P · 8 秒 · 2 步 | 约 262 秒 |
| 480P · 2 步 | 可直接生成约 30 秒 |

> 实际速度和显存占用会受到 ComfyUI 版本、显卡驱动、显存状态、注意力实现与输出参数影响。更多 1.0 / 1.5 的实测数据见作者 [X 主页](https://x.com/PixelAigc)。

## 新增：pi-H3 1.5 工作流

文件：[`pi-H3-1_5-DWD-4070-12.json`](pi-H3-1_5-DWD-4070-12.json)

pi-H3 1.5 于 2026 年 12 月发布，是同一套 2 / 4 步蒸馏方案的重新训练版本，重点不是更快，而是让 **图生视频守住输入图像**：重新调校的 pi-Flow v2 让整段视频更贴近源图，DWD Adapter 引入自蒸馏后闪烁也明显减轻。代价是 **对提示词更敏感**——短提示词、松散格式的效果可能比 1.0 更差。

相对 1.0 工作流，本文件的主要变化：

| 项目 | pi-H3 1.0 | pi-H3 1.5 |
|---|---|---|
| Adapter | `pi_h3_2step / 4step_dwd_adapter_int8_convrot.safetensors` | `pi_h3_1_5_2step / 4step_dwd_adapter_int8_convrot.safetensors`（另有 fp16 版） |
| `pi-Flow Scheduler` | `max_raw_t` 0.93（2 步）/ 0.96（4 步），`final_step_size_scale` 0.6 | 两档统一 `max_raw_t = 1.0`、`final_step_size_scale = 0.5` |
| 随机种子 | 未暴露 | 新增 `noise_seed` 输入，可固定复现 |
| 提示词 | 常规描述即可 | 必须使用 [MiniMax H3 官方详细格式](https://huggingface.co/MiniMaxAI/MiniMax-H3#prompting-guidance)，工作流内已内置 10 秒分镜示例 |
| 稀疏注意力 | Sol-Attn 加速 | 内置 Sol-Attn 会明显降质，追求画质建议用 Spark-Attn 版工作流 |

工作流内置示例提示词为一段 10 秒、16:9 的民国酒吧双人对白戏，包含全局强制设定、场景与人物、按 2 秒切分的镜头时间码、逐镜头台词、环境音与「禁止 BGM / 字幕 / 水印」等约束，可直接作为 1.5 提示词模板改写。

> [!NOTE]
> 首帧 / 尾帧节点默认引用 `example.png`，仓库不附带示例图片，请在 ComfyUI 里换成自己的图。建议让输入图与 `aspect_ratio`、`megapixels` 输出的画幅一致，否则首帧容易被拉伸变形。

## 用图生视频模拟「参考生视频」（作者 X 主页分享）

pi-H3 目前只支持 **FL2VA 主干，没有 Ref2VA Adapter**，也就是说不能直接丢一张角色参考图让它在新镜头里复刻这个人物。作者 [@PixelAigc](https://x.com/PixelAigc) 在 X 主页分享了一条绕行思路：**用首尾帧图生视频来模拟参考生视频**。

做法是拿现成素材里的形象（例如两张表情包 GIF 中的角色）分别作为 **First frame** 与 **Last frame**，交给 pi-H3 1.5 补出两点之间连贯的动作，等于用已有形象去「引导」生成过程，而不是靠文字凭空描述角色。用作者的话说，就是「首尾帧一路下来，也可以模拟起来」。1.5 版图生视频漂移显著变小、首帧更守得住，正好让这套玩法更可用。

已知局限与作者的处理方式：

- 首帧图片比例与输出画幅不符时会变形 → 先按目标画幅裁好输入图
- 中间转场容易出现人物、场景模糊 → 属于生成环节瑕疵，作者用剪映做局部修补，而不是反复重生成
- 它不是真正的参考生视频：角色一致性靠首尾帧与详细提示词共同约束，长镜头、大动作仍可能漂移

相关推文及评论区给出的提示词细节见作者 X 主页：<https://x.com/PixelAigc>。实操时建议固定 `noise_seed`，只改提示词或步数做对比迭代。

## 快速开始

### 1. 获取工作流

下载仓库中需要的工作流文件：

- [`pi-H3-DWD-3060-2.json`](pi-H3-DWD-3060-2.json) — pi-H3 1.0（3060 12GB 实测）
- [`pi-H3-1_5-DWD-4070-12.json`](pi-H3-1_5-DWD-4070-12.json) — pi-H3 1.5（新增，4070 实测）

也可以克隆仓库：

```bash
git clone https://github.com/pixelaigc/ComfyUI-MiniMax-H3-pi-H3-Workflow.git
```

### 2. 导入 ComfyUI

1. 启动并更新到较新的 ComfyUI 版本。
2. 将对应的 `.json` 拖入 ComfyUI 画布（两个工作流不要同时导入同一个画布混用 Adapter）。
3. 如果出现缺失节点，使用 ComfyUI Manager 安装缺失的自定义节点，然后重启 ComfyUI。
4. 按下方目录放置模型文件，并刷新模型列表。

### 3. 安装必需节点

本工作流需要安装 **[ComfyUI-piFlow](https://github.com/Lakonik/ComfyUI-piFlow)**。使用 pi-H3 1.5 工作流前请务必更新到支持 1.5 的版本（1.0 的工作流在上游已移入 `workflows/legacy/`）。

推荐通过 ComfyUI Manager 搜索 `ComfyUI-piFlow` 并安装 / 更新；也可以进入 ComfyUI 的 `custom_nodes` 目录手动安装：

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/Lakonik/ComfyUI-piFlow.git
```

安装完成后请重启 ComfyUI。如果导入工作流后仍有红色节点，再通过 ComfyUI Manager 安装提示的其他缺失节点。

### 4. 下载模型

**共用模型（两代工作流都需要）**

| 类型 | 模型 | 保存位置 |
|---|---|---|
| Base model | [minimax_h3_fl2va_pruned_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors) | `models/diffusion_models/` |
| Text encoder | [qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors) | `models/text_encoders/` |
| Video VAE | [minimax_h3_video_vae_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_int8_convrot.safetensors) | `models/vae/` |
| Audio VAE | [minimax_h3_audio_vae_fp32.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors) | `models/vae/` |

> Video VAE 只负责编码首尾帧；DWD 工作流在最后一步直接预测像素，不需要它来解码视频。

**pi-H3 Adapter（按工作流版本二选一）**

| 适用工作流 | 模型 | 保存位置 |
|---|---|---|
| pi-H3 1.0 · 2 步 | [pi_h3_2step_dwd_adapter_int8_convrot.safetensors](https://huggingface.co/Lakonik/pi-H3/resolve/main/pi_h3_2step_dwd_adapter_int8_convrot.safetensors) | `models/loras/` |
| pi-H3 1.0 · 4 步 | [pi_h3_4step_dwd_adapter_int8_convrot.safetensors](https://huggingface.co/Lakonik/pi-H3/resolve/main/pi_h3_4step_dwd_adapter_int8_convrot.safetensors) | `models/loras/` |
| **pi-H3 1.5 · 2 步** | [pi_h3_1_5_2step_dwd_adapter_int8_convrot.safetensors](https://huggingface.co/Lakonik/pi-H3/resolve/main/pi_h3_1_5_2step_dwd_adapter_int8_convrot.safetensors) | `models/loras/` |
| **pi-H3 1.5 · 4 步** | [pi_h3_1_5_4step_dwd_adapter_int8_convrot.safetensors](https://huggingface.co/Lakonik/pi-H3/resolve/main/pi_h3_1_5_4step_dwd_adapter_int8_convrot.safetensors) | `models/loras/` |

模型目录结构：

```text
ComfyUI/
└── models/
    ├── diffusion_models/
    │   └── minimax_h3_fl2va_pruned_int8_convrot.safetensors
    ├── loras/
    │   ├── pi_h3_2step_dwd_adapter_int8_convrot.safetensors
    │   ├── pi_h3_4step_dwd_adapter_int8_convrot.safetensors
    │   ├── pi_h3_1_5_2step_dwd_adapter_int8_convrot.safetensors
    │   └── pi_h3_1_5_4step_dwd_adapter_int8_convrot.safetensors
    ├── text_encoders/
    │   └── qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors
    └── vae/
        ├── minimax_h3_video_vae_int8_convrot.safetensors
        └── minimax_h3_audio_vae_fp32.safetensors
```

高精度 / 非量化替代版本（保存时去掉 `int8_convrot` 后缀，例如 `pi_h3_1_5_2step_dwd_adapter.safetensors`）：

- pi-H3 1.0：[2-step full precision](https://huggingface.co/Lakonik/pi-H3/resolve/main/pi_h3_2step_dwd_adapter/diffusion_pytorch_model.safetensors) · [4-step full precision](https://huggingface.co/Lakonik/pi-H3/resolve/main/pi_h3_4step_dwd_adapter/diffusion_pytorch_model.safetensors)
- pi-H3 1.5：[2-step fp16](https://huggingface.co/Lakonik/pi-H3/resolve/main/pi_h3_1_5_2step_dwd_adapter/diffusion_pytorch_model.safetensors) · [4-step fp16](https://huggingface.co/Lakonik/pi-H3/resolve/main/pi_h3_1_5_4step_dwd_adapter/diffusion_pytorch_model.safetensors)

## 使用方法

1. 在 **First frame** 节点加载首帧。
2. 在 **Last frame** 节点加载尾帧（也可以与首帧用同一张图，只做单图驱动）。
3. 在 pi-H3 生成节点中设置：
   - `steps`：选择 2 步或 4 步模式，会切换到对应 Adapter；
   - `aspect_ratio`：输出画幅；
   - `megapixels`：目标分辨率；
   - `seconds`：视频时长；
   - `noise_seed`（仅 1.5 版）：固定随机种子，便于对比提示词与步数差异；
   - `prompt`：画面、动作、对白与声音描述。
4. 运行工作流，在预览节点检查画面、声音和时长。
5. 在 **保存视频** 节点设置文件名前缀、格式与编码器（1.0 默认 `video/pi-H3-DWD`，1.5 默认 `video/pi-H3-1_5-DWD`）。

### 2 步与 4 步

`steps` 会选择对应的 pi-H3 Adapter 及调度参数：

| 工作流 | 2 步 | 4 步 | `max_raw_t` | `final_step_size_scale` |
|---|---|---|---|---|
| pi-H3 1.0 | 更快，适合快速测试和长时长输出 | 采样更充分，耗时更长 | 0.93 / 0.96 | 0.6 |
| pi-H3 1.5 | 更快 | 质量稍好 | 统一 1.0 | 统一 0.5 |

1.5 版两档共用同一套调度参数，切换 `steps` 只换成对应 Adapter。`ModelSamplingMiniMaxH3` 在两个版本中都默认使用视频 shift `12`、音频 shift `3`。

## Windows 注意事项

> [!IMPORTANT]
> 本仓库两个 DWD 工作流默认都走 **Sol-Attn + DWD** 路线，兼容性最好。Spark-Attn 节点在部分 Windows 环境中可能报红，启用前请先在自己的环境里验证。

- **pi-H3 1.0 工作流**：Windows 下推荐 Sol-Attn + DWD，请勿启用 Spark-Attn 节点。
- **pi-H3 1.5 工作流**：内置 Sol-Attn 无需额外安装，但会**明显降低输出质量**。追求画质可改用对应显卡架构的 Spark-Attn 版工作流（SM86 / SM89 / SM120，本仓库暂未提供），或绕过 `Model Sparse Attention (Sol)` 节点改用 Dense Attention。
- DWD 用于视频解码路径，尤其适合显存有限或较长视频的场景。
- 首次运行前请确保模型名称与工作流中选择的名称一致（注意 1.0 / 1.5 的 Adapter 文件名不同）。

## 提示词建议

建议在提示词中明确写出：

- 输出时长、画幅、帧率与清晰度
- 人物、场景、动作和镜头运动
- 分镜时间段与对白
- 环境声、对白音色和背景音乐
- 首尾帧之间需要保持一致的主体特征

**pi-H3 1.5 额外要求**：请使用 [MiniMax H3 官方提示词格式](https://huggingface.co/MiniMaxAI/MiniMax-H3#prompting-guidance) 写详细提示词（全局设定 + 场景人物 + 秒级分镜 + 台词 + 声音设计），过短或格式松散的提示词效果可能不如 1.0。可参考 1.5 工作流内置的 10 秒分镜示例。

> 提示词中的规格描述不会替代工作流参数。最终画幅、分辨率和时长仍应以节点设置为准。

## English Summary

This repository provides ComfyUI FL2VA (first/last-frame to video and audio) workflows for **MiniMax H3 + pi-H3**: synchronized video and audio from a text prompt, optionally conditioned on a first frame, a last frame, or both, with sampling distilled down to **2 or 4 steps**.

Two generations of the workflow are included — pick one and import it:

| Workflow | pi-H3 | Tested on | Notes |
|---|---|---|---|
| [`pi-H3-DWD-3060-2.json`](pi-H3-DWD-3060-2.json) | 1.0 | RTX 3060 12GB | 768P 8 s: ~404 s at 4 steps / ~262 s at 2 steps; 480P 2-step can reach ~30 s |
| [`pi-H3-1_5-DWD-4070-12.json`](pi-H3-1_5-DWD-4070-12.json) | **1.5 (new)** | RTX 4070 series | Less image-to-video drift and flicker, unified `max_raw_t=1.0` / `final_step_size_scale=0.5`, extra `noise_seed` input |

Key features: first/last-frame conditioning, synchronized video+audio, switchable 2/4-step adapters, Sol block-sparse attention, DWD decoding (predicts pixels in the last step and skips the video VAE), and built-in controls for aspect ratio, resolution, duration and prompt.

> The 1.0 and 1.5 adapters are **not interchangeable** — download the matching `pi_h3_1_5_*step_dwd_adapter_int8_convrot.safetensors` (or fp16) files for the 1.5 workflow, and update ComfyUI-piFlow to a 1.5-capable version. pi-H3 1.5 is more prompt-sensitive: use the detailed [official MiniMax H3 prompt format](https://huggingface.co/MiniMaxAI/MiniMax-H3#prompting-guidance); the 1.5 workflow ships a 10-second shot-by-shot example prompt. Note that the built-in Sol-Attn path visibly degrades 1.5 quality; the Spark-Attn variants (SM86 / SM89 / SM120) are not included here.

**Simulating reference-to-video with image-to-video.** pi-H3 currently supports only the FL2VA trunk — there is **no Ref2VA adapter**, so true reference-image conditioning is unavailable. On his [X profile](https://x.com/PixelAigc), the author shares a workaround: take an existing character (e.g. two meme GIFs) as the **first and last frames** and let pi-H3 1.5 fill in the motion between them, using the existing likeness to guide generation instead of describing it from scratch ("首尾帧一路下来，也可以模拟起来"). Version 1.5's reduced I2V drift makes this practical. Known limits: mismatched input aspect ratios deform the first frame, and mid-transition shots can blur — the author patches these locally in an editor rather than re-generating. Keep input frames matched to the output aspect ratio, write a detailed prompt, and fix `noise_seed` when iterating.

Import a `.json` into ComfyUI, install any missing custom nodes, download the models listed above, select your input frames, and run. On Windows both bundled workflows default to the Sol-Attn + DWD path; see [Windows notes](#windows-注意事项) for the per-version caveats.

## Related Projects

- [ComfyUI-MiniMax-H3-Workflow](https://github.com/pixelaigc/ComfyUI-MiniMax-H3-Workflow)
- [ComfyUI-MiniMax-H3-Studio](https://github.com/pixelaigc/ComfyUI-MiniMax-H3-Studio)
- X / Twitter: [@PixelAigc](https://x.com/PixelAigc)
- Contact: [ai@pixelaigc.cc](mailto:ai@pixelaigc.cc)

## Credits & License Notice

- MiniMax H3 models: [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3)
- pi-H3 adapters & ComfyUI-piFlow: [Lakonik/pi-H3](https://huggingface.co/Lakonik/pi-H3) · [ComfyUI-piFlow](https://github.com/Lakonik/ComfyUI-piFlow)
- ComfyUI: [comfyanonymous/ComfyUI](https://github.com/comfyanonymous/ComfyUI)

模型文件不包含在本仓库中。请分别遵守 ComfyUI、MiniMax H3、pi-H3 及相关模型和自定义节点的许可证与使用条款（MiniMax H3 Community License 同样适用于 pi-H3 Adapter，商用前请自行确认）。
