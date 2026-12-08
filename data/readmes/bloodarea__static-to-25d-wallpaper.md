# Static-to-2.5D Wallpaper Skill

将静态二次元插画转化为**高帧率（60fps）、无缝循环、硬解兼容的 16:9 多档 MP4 动态壁纸**（4K / 2K / 1080p）的自动化 Agent Skill 与脚本工具集。

---

## 这个 Skill 是什么、有什么用？

- **定位**：一套面向 AI Agent Harness 与本地 ComfyUI 工作流的端到端动态壁纸生成技能。
- **解决什么问题**：
  - 原图比例不是 16:9（如 3:2 / 4:3）→ 自动用 `FLUX.1 Fill` 两段式无痕扩图补全至标准 16:9，并用 5 层金字塔回贴保住原图中心像素锐度。
  - 首尾同帧视频模型容易重绘五官、晃动刚性建筑或出现慢眨/张嘴 → 用三档物理分层提示词锁死主体与刚性物，并通过 `CFGGuider` + 锚点 `Guide` 原生生成自然眨眼。
  - 单靠视频模型难以驱动大面积定向水流、垂枝摆动与横向落瓣 → 在 1K 阶段串接周期无缝闭合的确定性动效叠加层。
  - 直接用高分/高刷节点易踩坑（线稿糊化、节点静默空转、`yuv444p` 硬解失败）→ 锁定 `RealESRGAN_x4plus_anime_6B`、`rife_direct.py` 与动态 H.264 Level 配方，输出即插即用的 4K / 2K / 1080p MP4。

---

## 效果展示

> 左：非 16:9 原始静态插画（3:2 近比）；右：经本管线扩图、原生眨眼、确定性动效层、4× 动漫超分、RIFE 插帧与 MP4 编码输出的动态效果预览。

| 原始静态插画（Input） | 2.5D 动态壁纸效果（Output Preview） |
| :---: | :---: |
| ![原始静态插画](assets/demo/input.png) | ![2.5D 动态壁纸效果预览](assets/demo/preview.gif) |

---

## 工作流概览

![Static-to-2.5D Wallpaper 工作流思维导图](assets/demo/pipeline-mindmap.svg)

---

## 核心特性

- **非 16:9 无痕扩图**：`FLUX.1 Fill [dev]` 两段式扩图 + 安全区金字塔回贴 + CIELAB 接缝梯度比 `R` 验收。
- **主体高保真 + 原生眨眼**：MiniMax-H3 首尾同帧（FLF2V）配合三档分层锁死神态与刚性物；睁眼主体默认做原生单/三锚点眨眼。
- **确定性动效层**：为大面积水流、垂枝花帘与横向落瓣提供周期无缝闭合的叠加脚本，兼顾刚性前景保护。
- **动漫线稿保留 + 60fps 硬解交付**：`RealESRGAN_x4plus_anime_6B` 4× 超分 + `RIFE v4.25` 独立插帧，最终输出 `H.264 High + yuv420p + 60fps` 三档 MP4 并做分区量化验收。

---

## 文档导航

| 文档 | 内容 |
| :--- | :--- |
| [`SKILL.md`](SKILL.md) | Agent 执行规范、阶段顺序与强制红线 |
| [`docs/setup-and-models.md`](docs/setup-and-models.md) | **环境部署、ComfyUI 插件、模型权重清单与 HuggingFace 下载链接** |
| [`docs/quickstart.md`](docs/quickstart.md) | **完整命令行执行步骤与常见避坑速查** |
| [`references/hardware-and-models.md`](references/hardware-and-models.md) | 模型配对约束、量化选型、显存预算与 `.gguf` 排查 |
| [`references/outpainting-16x9.md`](references/outpainting-16x9.md) | 阶段 ⓪：FLUX.1 Fill 两段式扩图、安全区回贴与 `R` 验收 |
| [`references/pipeline-stages.md`](references/pipeline-stages.md) | ComfyUI 节点拓扑、生成参数与尺寸规范 |
| [`references/motion-and-prompt-rules.md`](references/motion-and-prompt-rules.md) | 动/不动三档分层、五档提示词模板、确定性动效与验收门槛 |
| [`references/blink-generation.md`](references/blink-generation.md) | H3 原生眨眼（单/三锚点 Guide、判据陷阱、白熊效应） |
| [`references/postprocess-and-interpolation.md`](references/postprocess-and-interpolation.md) | 超分裁切、RIFE 流式插帧与量化验证脚本 |
| [`references/delivery-and-encoding.md`](references/delivery-and-encoding.md) | MP4 编码规格、动态 H.264 Level 推导与壁纸软件格式兼容 |
| [`references/troubleshooting.md`](references/troubleshooting.md) | 故障现象、根因分析与模型行为陷阱 |

---

## 许可与声明

- 本仓库脚本与文档采用 [MIT License](LICENSE) 开源；涉及的上游模型（FLUX.1 Fill [dev]、MiniMax-H3、Real-ESRGAN、RIFE、RMBG）均遵循其各自的开源或模型使用许可，商业使用或二次分发前请自行核对上游许可证。
