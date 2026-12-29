# Comfyui-MOSS-Editorial

> [!CAUTION]
> **⛔ 未经许可禁止商用 · 禁止二次包装分发** —— 版权所有 © 2026 灵冻不冻（lingdongbudong），保留所有权利。
> 本仓库自 **2026-12-29** 起采用 **[PolyForm Strict License 1.0.0](LICENSE)**。
>
> - **❌ 禁止商业使用** —— 未经书面许可，不得将本插件（含源码、词库、场景库、角色库、服装库、内置深度图库、预设数据及任何衍生物）用于任何商业目的：付费分发、捆绑销售、代跑收费、商业课程、以本插件作为商业服务的技术底座等。
> - **❌ 禁止二次包装与再分发** —— 不得重新打包、改名、套壳、二次封装发布，不得上传至第三方整合包、网盘合集、资源站或任何分发渠道，**无论是否修改**。
> - **❌ 禁止移除或篡改**本声明、作者署名、来源链接与第三方致谢。
> - **✅ 允许** —— 个人非商业使用（研究、学习、爱好、自己出图）、修改源码自用；保留完整署名与本声明的前提下引用截图／录屏做非商业分享（如 B 站教程）。
>
> **商业 / 二次开发 / 转载授权** → [B 站私信作者](https://space.bilibili.com/516891894) 取得书面许可。
> 完整条款与来源声明见 **[NOTICE.md](NOTICE.md)**。

---

**MOSS-Image 官方规范中文提示词、可视化画框布局与姿势深度图一体化装配节点** —— 103 条精选场景母题 × 2,515 位动漫角色 × 320 套中文映射服装 × 1,439 套内置姿势深度图 × 9 档画面风格，开箱即用、纯本地离线运行，直接输出符合 MOSS-Image 官方 `abs_centralized / yxyx` 规范的单行紧凑 JSON 提示词与自动对齐画框的深度图。

![ComfyUI](https://img.shields.io/badge/ComfyUI-0.42%2B-2f6f4e?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776ab?style=flat-square)
![License](https://img.shields.io/badge/license-PolyForm%20Strict%201.0.0-red?style=flat-square)
![Offline](https://img.shields.io/badge/runtime-100%25%20offline-informational?style=flat-square)
![MOSS-Image](https://img.shields.io/badge/model-MOSS--Image--SFT-5b6ee1?style=flat-square)

> ⚠️ **使用边界与素材声明**：
> 1. 本插件仅负责本地组装 **MOSS-Image 提示词** 与 **姿势深度图**，不内置大模型、不上传任何用户数据；所有图像由你本地的 ComfyUI 与模型生成，请自行确认生成内容符合所在地法律法规与平台规范。
> 2. **内置深度图库归属**：`poses_cache/` 中内置的 1,439 套姿势深度图（共 2,878 张缩略图与完整图）来源于 **Gia (@giaaibusi)** 的公开项目 **[POSE-DB-02](https://ai-pose-depth-gallery.pages.dev/)**，版权归原作者所有，仅作个人学习与创作参考，禁止单独提取转售、商用或二次分发；若原作者提出调整或下架要求将第一时间配合移除。
> 3. **场景母题归属**：预设场景提示词与预览图由 **辞雪沐春** 大佬提供，版权归原作者所有，禁止单独提取商用或二次分发。
> 4. **角色 IP 声明**：内置角色名与作品名（初音未来、原神、崩坏：星穹铁道、蔚蓝档案、明日方舟、碧蓝航线、鸣潮、绝区零等）归各自权利人所有，仅作提示词描述标识。服装库包含泳装/日常/礼服等常见二次元服饰条目，请按合规场景自行选用。

## 作者与致谢

| 角色 | 作者 | 主页 / 来源 |
| --- | --- | --- |
| 插件作者 | **灵冻不冻（lingdongbudong）** | [B 站主页（含使用教学视频）](https://space.bilibili.com/516891894) · [GitHub](https://github.com/lingdongbudong) |
| 场景母题创作者 | **辞雪沐春** | [B 站主页](https://space.bilibili.com/1522948414) |
| 内置深度图原作者 | **Gia（@giaaibusi）** | [POSE-DB-02 全站姿势深度图库](https://ai-pose-depth-gallery.pages.dev/) |

> **教学与更新**：插件安装、8 步加速与 25 步原版双轨切换、写实/二次元双超分、画框编辑与姿势深度图联动教学请前往作者 B 站空间查看；本插件与同作者的 [Comfyui-K2-Editorial](https://github.com/lingdongbudong/Comfyui-K2-Editorial) 命名空间完全隔离，可零冲突共存。

## 目录

- [作者与致谢](#作者与致谢)
- [这是什么](#这是什么)
- [节点与用法链路](#节点与用法链路)
- [安装与模型准备](#安装与模型准备)
- [快速上手](#快速上手)
- [参数速查](#参数速查)
- [示例工作流](#示例工作流)
- [常见问题](#常见问题)
- [文档索引](#文档索引)
- [兼容性与已知限制](#兼容性与已知限制)
- [署名与来源](#署名与来源)
- [许可证](#许可证)

## 这是什么

**MOSS-Image**（基于 Qwen3.5-9B 文本编码器与 5B 单流 DiT）原生支持高质量中文长文描写与 `abs_centralized / yxyx` 结构化画框 JSON 控制，但手工编写中心化像素坐标、管理上千位角色外貌锚点以及配平姿势深度图门槛极高。本插件将这些流程整合进 **五页一体可视化面板**，让你像搭积木一样一键出题、出框、出深度图。

| 核心特性 | 说明 |
| --- | --- |
| **完全对齐官方规范** | 最终输出严格遵循 MOSS-Image 官方 4 根字段（`summary` / `items` / `bbox_coord_space` / `bbox_format`）的单行紧凑 JSON、画风独立首句、单人物单框与纯正向无否定词表述 |
| **103 条精选场景母题** | 覆盖 K2 精选构图、潮流海报、电影横幅、圣堂典藏、东方美学、人物参考图（正面全身/四视图）等，每条自带缩略图与推荐画幅 |
| **2,515 位动漫角色** | 保留英文原名 + 作品名并自动转译发色、发型、瞳色、泪痣、异色瞳等高辨识锚点；自动识别原作气质（不把御姐或男角色强行幼态化）；装有 Anima 词库时实时同步 |
| **320 套中文服装 + 8 版型** | 英文服装标签自动转译为流畅中文，自动按半身/全身景别过滤下装，支持角色官方预设锁定与「LORA 服装触发词模式」 |
| **1,439 套内置姿势深度图** | 全站离线内置 POSE-DB-02（缩略图 + 完整图共 2,878 张），支持「精准深度 / 宽松深度 / 仅转画框」三档控制，与场景母题一键自动互斥切换 |
| **可视化中文画框编辑器** | 第 ④ 页签支持等比画布拖拽移动、缩放人物/物体/文字框、实时中文二次编辑，自动换算为真实画布像素中心坐标 |
| **9 档画面风格一键切换** | 含真人 Cosplay 写实摄影、日系胶片 Cosplay、2.5D CG、精致赛璐珞、高光厚涂、90 年代复古动画、水彩油画艺术插画、跟随母题及交给风格 LoRA |
| **25 步 + 8 步双轨超分工作流** | 开箱内置双轨切换工作流：日常 8 步极速抽卡，终稿 25 步原版精修，搭配写实（OmniSR 2x）与二次元（AnimeJaNai 2x）双路超分 |

## 节点与用法链路

```text
                       ┌──提示词 (STRING)──────▶ CLIP Text Encode (positive)
[ResolutionSelector]   │                                    │
  ├─宽度──▶ [★ MOSS 提示词 · 场景换装] ──姿势深度图 (IMAGE)─┼─▶ [MOSSImageControl] ──▶ [KSampler] ──▶ [VAEDecode]
  └─高度──▶ (MOSSEditorialBuilder)     ──姿势强度 (FLOAT)───┘       (未选姿势时强度=0自动旁路)
                       ├──自检报告 (STRING)────▶ 预览排查（可选）
                       └──元数据 (STRING)──────▶ 归档记录（可选）
```

- **节点位置**：右键菜单 → `MOSS/提示词` → **★ MOSS 提示词 · 场景换装**（类名 `MOSSEditorialBuilder`）。
- **画布紧凑显示**：节点仅在画布上展示 2 行中文摘要（角色 · 画幅 · 服装 / 当前场景或深度图 · 种子）、随机种子开关与「⚙ 打开设置面板」按钮，其余 21 项设置全部折叠进五页交互面板，不占画布空间。
- **场景母题 ↔ 深度图无缝互切**：在 **③ 场景** 点选任意场景卡片即自动切回场景母题（姿势强度归 `0.0`）；在 **⑤ 姿势参考** 点选任意深度图即切换为深度图模式；右侧预览区顶部提供 `[场景母题 | 深度图]` 快捷开关随时秒切。

## 安装与模型准备

### 环境要求
- ComfyUI **0.42+**（兼容老 Canvas 模式与新版 Vue 现代节点）
- Python **≥ 3.10**（使用 ComfyUI 内置 Python 即可，无需额外 `pip install` 第三方包）

### 方式一：git clone（推荐）

```bash
cd <ComfyUI>/custom_nodes
git clone https://github.com/lingdongbudong/Comfyui-MOSS-Editorial.git
```

### 方式二：下载 ZIP 压缩包

在仓库页点击 `Code → Download ZIP`（或使用作者发布的内置深度图分享压缩包），解压到 `<ComfyUI>/custom_nodes/Comfyui-MOSS-Editorial/`（确保外层文件夹名保持为 `Comfyui-MOSS-Editorial`，不要套两层同名目录）。

安装完成后**重启 ComfyUI**，终端日志出现下面这行即表示加载成功：

```text
[MOSS-Editorial] v0.1.0 已加载：['MOSSEditorialBuilder']
```

### 双轨工作流所需模型与存放目录

如果你使用内置主力工作流 `MOSS-Image_双轨切换(8步加速+25步原版+纯超分).json`，请将对应模型放入 ComfyUI 的 `models/` 目录（详见 [docs/USAGE.md](docs/USAGE.md#工作流模型路径清单)）：

| 类别 | 文件名 | 标准存放目录（相对 `ComfyUI/`） | 适用分组 |
| --- | --- | --- | --- |
| 主模型 UNET | `moss_image_sft_bf16.safetensors` | `models/diffusion_models/MOSS/` | ①② 共用 |
| 文本编码器 CLIP | `qwen3.5_9b_int8_convrot.safetensors` | `models/text_encoders/MOSS/` | ①② 共用 |
| 解码器 VAE | `flux2-vae_small.safetensors` | `models/vae/MOOS/` | ①② 共用 |
| 深度控制 LoRA | `moss_image_color_depth_control.safetensors` | `models/loras/MOSS/` | ①② 共用 |
| 8 步加速 LoRA | `MOSS-Image-SFT-8-steps.safetensors` | `models/loras/MOSS/` | 仅 ① 8 步加速版 |
| 二次元风格 LoRA（可选） | `Sonsp_Moss_Style_v3_10000.safetensors` | `models/loras/MOSS/` | 仅 ① 组（拍写实需关闭） |
| 写实超分 2x | `OmniSR_X4_DIV2K.safetensors` | `models/upscale_models/` | ③ 写实/胶片/2.5D 超分 |
| 二次元超分 2x | `2x_AnimeJaNai_HD_V3_Compact.pth` | `models/upscale_models/` | ④ 动漫/厚涂/插画超分 |

## 快速上手

1. 将 `workflows/MOSS-Image_双轨切换(8步加速+25步原版+纯超分).json` 拖入 ComfyUI 画布。
2. 点击 **★ MOSS 提示词 · 场景换装** 节点上的 **⚙ 打开设置面板**：
   - **① 角色** 选角色 → **② 服装** 选官方服装或单品 → **③ 场景** 选场景母题（或去 **⑤ 姿势参考** 选内置深度图）→ 顶部下拉框挑 **画面风格**。
3. 关掉面板，在左侧「忽略多框」里开启 `① MOSS 8步加速版`（抽卡）或 `② MOSS 25步原版` + 对应超分组（终稿 4K），点击运行即可出图。

## 参数速查

仅列出最常用参数，**完整 22 项参数与 5 个输出端口详解见 [docs/USAGE.md](docs/USAGE.md#二主要功能与参数说明)**。

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `随机种子` / `每次重随机` | `0` / `True` | 直接露在节点上；关闭「每次重随机」可固定同种子对比不同风格 |
| `角色` / `母题` / `画幅` | `miku` / 首条 / `9:16` | 在面板 ①③ 页与顶部画幅栏选择，选场景会自动同步推荐画幅 |
| `服装` / `单品` | `自动（跟随母题）` / 空 | 支持角色官方服装锁定、8 套版型与 320 套中文映射单品 |
| `输出模式` | `MOSS画框JSON` | 支持官方单行紧凑 JSON 画框模式与「中文自然语言」模式 |
| `姿势参考` / `姿势模式` | 空 / `精准深度` | 内置 1,439 套深度图；三档控制：`精准深度` / `宽松深度` / `仅转画框` |
| `画面风格` | `跟随母题（默认）` | 9 档风格，自动将画风作为首句输出，支持真人 Cosplay 与交给风格 LoRA |
| `画布宽度` / `画布高度` | `0` / `0` | 建议连接 `ResolutionSelector` 宽高，用于画框像素坐标精确换算 |

## 示例工作流

所有工作流均位于 `workflows/` 目录，可直接拖入 ComfyUI 使用：

| 文件 | 用途 | 额外常见节点依赖 |
| --- | --- | --- |
| `workflows/MOSS-Image_双轨切换(8步加速+25步原版+纯超分).json` | **主力推荐**：8 步抽卡 + 25 步原版精修 + 写实/二次元双超分一键切换 | `rgthree`、`LoraManager`、`ComfyUI-Easy-Use`、`ResolutionSelector`、MOSS 官方节点 |
| `workflows/MOSS-Image_双轨切换_使用说明.txt` | 双轨工作流分组开关、超分倍率与防冲突速查说明 | 无 |
| `workflows/MOSS-Image_双轨切换(8步加速+25步原版+1.4x二采).json` | 双轨 + 1.4x 潜空间二次采样精修版 | 同主力工作流 |
| `workflows/MOSS-Image_双轨切换(8步加速+25步原版).json` | 不含超分组的轻量双轨版 | 同主力工作流 |
| `workflows/MOSS-Image-SFT_画框+姿势+LoRA管理.json` | 单轨标准版（含画框、深度图控制与 LoRA 触发词联动） | `LoraManager`、MOSS 官方节点 |
| `workflows/MOSS-Image-SFT_画框+姿势深度控制.json` | 极简画框 + 深度控制测试工作流 | MOSS 官方节点 |
| `workflows/MOSS-Image-SFT_出题节点已接线.json` | 最小纯文生图接线示例 | MOSS 官方节点 |

## 常见问题

更多问题（共 22 条分类解答）请见 **[docs/USAGE.md](docs/USAGE.md#四常见问题-faq)**。

1. **为什么选了场景后还是显示姿势深度图？**
   已在最新版彻底解决：在 **③ 场景** 点选任意场景卡片（哪怕重选同一场景）都会立刻切回场景母题并归零深度强度；若之前没更新前端缓存，请按 **`Ctrl + F5`** 强制刷新浏览器。
2. **拍「真人 Cosplay · 写实摄影」时为什么偏二次元？**
   请检查工作流里的 LoRA 管理器，关闭二次元画风 LoRA（如 `Sonsp_Moss_Style_v3_10000`），且终稿建议切到 **② MOSS 25步原版** + **③ 写实超分（OmniSR）**。
3. **用了姿势深度图后人物身材变得像 3D 人偶怎么办？**
   在 **⑤ 姿势参考** 顶部把「控制模式」切为 **「仅转画框（零深度·不锁身材）」**（自动归零深度强度）或 **「宽松深度」**（并把 `MOSSImageControl` 的 `end_percent` 调到 `0.25~0.35`）。
4. **为什么加载旧工作流时节点卡片拉得很长？**
   新版面板已自动锁定摘要区最大高度并在新建/加载工作流时自动收紧节点到紧凑高度（~320px），按 `Ctrl + F5` 强刷即可恢复。
5. **怎样验证插件自身运行正常？**
   在插件目录执行 `python tests/test_mossed.py`，看到 `=== ALL TESTS PASSED ===` 即表示后端装配、103 条母题、2,515 位角色桥接与 1,439 套深度图索引全部健康。

## 文档索引

| 文档 | 内容 |
| --- | --- |
| [README.md](README.md) | 项目门面：核心特性、安装与模型路径、快速上手与速查 |
| [docs/USAGE.md](docs/USAGE.md) | 完整使用说明：三步安装验证、全量参数表、5 大典型示例、22 条 FAQ 与合规注意事项 |
| [docs/MAINTAINERS.md](docs/MAINTAINERS.md) | 维护者指南：目录架构、MOSS 官方提示词规范红线、测试基线与工具脚本清单 |
| [NOTICE.md](NOTICE.md) | 完整中英双语使用条款、商业授权联系与第三方素材归属声明 |
| [LICENSE](LICENSE) | PolyForm Strict License 1.0.0 许可证正文与附加来源声明 |

## 兼容性与已知限制

- **ComfyUI 版本**：在 ComfyUI 0.42+（含 Vue 现代节点模式与传统 Canvas 模式）实测通过。
- **共存隔离**：节点类名（`MOSSEditorialBuilder`）、后端路由前缀（`/mossed`）与元数据字段（`mossed_prompt`）完全独立，与 `Comfyui-K2-Editorial` 同装零冲突。
- **已知限制**：画框 JSON 依赖真实输出宽高计算中心化像素坐标，请务必将 `ResolutionSelector`（或与 `EmptyLatentImage` 一致的宽高）接入节点；复杂手势、镜面反射与极小字号文字仍受限于底层模型能力。

## 署名与来源

- **插件设计、代码与工作流**：**灵冻不冻（lingdongbudong）** · [B 站主页](https://space.bilibili.com/516891894) · [GitHub](https://github.com/lingdongbudong)
- **预设场景母题提示词与预览图**：**辞雪沐春** · [B 站主页](https://space.bilibili.com/1522948414)
- **内置姿势深度图库（POSE-DB-02）**：**Gia（@giaaibusi）** · [ai-pose-depth-gallery.pages.dev](https://ai-pose-depth-gallery.pages.dev/)
- **角色与服装词库**：衍生自同作者维护的 Anima / K2-Editorial 词库体系；角色名与作品名版权归各自 IP 方所有。

## 许可证

本仓库采用 **[PolyForm Strict License 1.0.0](LICENSE)**（版权所有 © 2026 灵冻不冻）。
仅限个人非商业研究、学习与创作使用，**未经书面许可禁止商用，禁止二次包装、整合包收录与再分发**。完整条款与第三方素材权利归属见 **[NOTICE.md](NOTICE.md)**。
