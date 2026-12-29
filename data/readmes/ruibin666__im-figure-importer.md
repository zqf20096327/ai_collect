# IM Figure Importer

**简体中文** · [English](README.en.md)

[![Version](https://img.shields.io/badge/version-1.16.0-blue)](https://github.com/ruibin666/im-figure-importer/releases/tag/v1.16.0)
[![Blender](https://img.shields.io/badge/Blender-5.3%2B-orange)](https://www.blender.org/)
[![Figures](https://img.shields.io/badge/Figures-G8%20%7C%20G8.1%20%7C%20G9-6f42c1)](#支持素体)
[![MCP](https://img.shields.io/badge/Built--in%20MCP-37%20Tools-2ea44f)](#内置-mcp-与-ai-agent-接入)
[![License](https://img.shields.io/badge/License-GPL--3.0--or--later-lightgrey)](LICENSE)

![IM Figure Importer v1.16.0 在 Blender 中实时调整角色腰宽，服装同步跟随](docs/media/hero-banner-zh.png)

面向 **Blender 5.3+** 的原生扩展：直接从本地原始 IM ZIP 导入 **Genesis 8 / 8.1（男女）** 与 **Genesis 9** 角色，支持实时 Morph 塑形、DUF 预设与头身独立混合、**1–4 级实时 HD 与 GPU 预览**，以及**一键接入的内置 MCP 服务**，让 AI Agent 可直接参与测量、塑形、评估与版本回退。

**[⬇ 下载安装包 1.16.0（im_figure_importer.zip）](https://github.com/ruibin666/im-figure-importer/releases/download/v1.16.0/im_figure_importer.zip)** · [版本说明](https://github.com/ruibin666/im-figure-importer/releases/tag/v1.16.0) · [SHA-256 校验](https://github.com/ruibin666/im-figure-importer/releases/download/v1.16.0/SHA256SUMS) · [操作指南](docs/guide.md) · [从源码构建](docs/build.md)

<p align="center">
  <a href="https://github.com/ruibin666/im-figure-importer/releases/download/v1.4.0/quick-tour.zh-CN.mp4"><img src="docs/media/quick-tour-zh.gif" width="800" alt="功能速览，演示实时塑形、全装跟随、DUF 混合、MCP 与原包导入"></a>
</p>

> 点击封面查看 [16.7 秒功能速览](https://github.com/ruibin666/im-figure-importer/releases/download/v1.4.0/quick-tour.zh-CN.mp4) 或 [完整操作演示](https://github.com/ruibin666/im-figure-importer/releases/download/v1.4.0/full-demo.zh-CN.mp4)（核心塑形、预设与混合工作流演示）。

---

## 核心特性

![原始 IM ZIP 直读、全装实时跟随、DUF 头身独立混合与四级 HD 预览](docs/media/features-bento-zh.png)

- **多代际原包直读**：直接读取自己有权使用的原始 IM ZIP（支持 G8F / G8.1F / G8M / G8.1M / G9），自动去重入库并建立通道索引，无需外部导出中转。
- **实时参数塑形与全装跟随**：在 3D 视口侧栏实时拖动 Morph 滑块，支持 ERC 联动、搜索/部位/状态筛选、收藏与单项回退；支持服装、毛发与饰品的「全装实时」跟随，以及 G9 表情、关节修正（JCM）与服装防穿插。
- **DUF 预设与头身独立混合**：将当前造型保存为全身或局部 DUF 预设，或将多个 DUF 加入混合器，按百分比独立调节头部、身体与跨部位权重，支持一键与快捷键（`Ctrl + Shift + Alt + M`）对比原造型。
- **1–4 级实时 HD 与 GPU 预览**：面向 G8M / G8.1M 提供 1–4 级实时 HD（4 级达 415 万顶点）、姿态驱动皮肤褶皱，以及基于 Metal / Vulkan 的「GPU 四级预览」，兼顾高精度细节与流畅交互。
- **内置 MCP 与 AI Agent 一键接入**：在插件偏好设置中一键接入 Codex、Claude Desktop、Claude Code 或 Cursor，自动发现本机端口、直接使用 Blender 自带 Python（无需 `pip`）。内置 **37 个工具** 与英文 Agent 手册，支持人体尺寸测量、目标容差评估、六视图定焦审阅与命名检查点回退。
- **中英文双语界面**：跟随 Blender「偏好设置 → 界面 → 翻译」自动或手动切换简体中文 / English，切换时不丢失当前造型、收藏和混合预览。

---

## 支持素体

| 素体 | 需要导入的基础包 | 核心能力 |
| --- | --- | --- |
| **G8F / G8.1F** | Genesis 8 Female Starter Essentials | 实时 Morph 塑形、DUF 角色与预设、头身独立混合、全装实时跟随 |
| **G8M / G8.1M** | Genesis 8 Male Starter Essentials | 基础与兼容形变、ERC 联动、关节修正、1–4 级实时 HD、姿态褶皱与 GPU 四级预览 |
| **G9** | Genesis 9 Starter Essentials 全部三个分包 | 原包直读角色与服装、表情与 JCM 联动、睫毛/泪线跟随、服装防穿插、可选 `G9Fit.dsa` 补充贴合 |

> **素材声明**：插件仅包含软件代码，不附带任何人物模型、变形包、服装或贴图，请使用自己有权使用的原始 IM ZIP。

---

## 快速上手

### 1. 安装插件（Blender 5.3+）

1. 下载最新发行包 **[im_figure_importer.zip（1.16.0）](https://github.com/ruibin666/im-figure-importer/releases/download/v1.16.0/im_figure_importer.zip)**（保持 ZIP 原样，勿解压；GitHub 的 Source code / Download ZIP 为仓库源码而非安装包）。
2. 在 Blender 中打开 **偏好设置 → 插件**，点击右上角菜单 **从磁盘安装**，选择 `im_figure_importer.zip` 并启用。

> 如需自行从源码打包，详见[从源码构建](docs/build.md)。

### 2. 导入资产与创建角色

1. **导入资产**：在物体模式下，将鼠标移入 3D 视口按 **N**，进入 **DSON → 角色管理 → 资产管理**。点击 **导入资产** 选择原始 IM ZIP，或用 **导入文件夹** 批量导入。先导入对应基础包，再添加兼容的变形包（插件会复制原包至本机用户库，请预留磁盘空间）。
2. **创建角色**：在 **新建角色** 选择已导入基础包对应的素体并点击 **创建素体**；已有 DUF 角色时可直接 **导入 DUF 角色** 并查看依赖报告。
3. **实时塑形与混合**：选中人体或骨架，打开 **角色塑形 → 塑形** 拖动滑块，点击右侧回退按钮可恢复单项初始值；在 **预设** 中保存/应用 DUF，或点击 **加入混合** 分别调节头部与身体比例。

**切换界面语言**：在 **偏好设置 → 界面 → 翻译** 开启界面翻译，语言选 **自动** 即可跟随系统，或手动选择简体中文 / 英文（第三方资产名和文件名可能保留原文）。

---

## 实时 HD 与 GPU 四级预览

- **1–4 级实时 HD（G8M / G8.1M）**：物体模式下选中原人物，在 DSON 面板点击 **生成实时 HD**（默认 2 级约 26 万顶点；3 级约 104 万顶点；4 级约 415 万顶点），随原人物 Morph 滑块与骨架姿态同步更新，并支持由姿态驱动的皮肤折痕与褶皱控制。
- **GPU 四级预览**：在实体着色（Solid）下保持一个四级实时 HD 网格可见，点击 **GPU 四级预览** 即可在独立灰模上实时预览完整四级顶点。已验证 **Metal** 与 **Vulkan**；在 RTX 4060 测试视口中，同时调整滑块和姿态时平均可达 **45.8–47.6 FPS**（实际表现取决于硬件与场景复杂度）。
- **渲染与保存**：保存、撤销或切换着色模式时会自动退出 GPU 预览；最终渲染始终使用原生网格与节点。

---

## 内置 MCP 与 AI Agent 接入

![四种客户端通过本机 MCP 桥接，在 Blender 中循环测量、塑形、审阅与回退](docs/media/mcp-workflow-zh.png)

无需安装 MCP SDK，也无需手动配置端口或外部 Python 环境：

1. 打开 **偏好设置 → 插件 → IM Figure Importer**。
2. 选择 **Codex**、**Claude Desktop**、**Claude Code** 或 **Cursor**，点击 **接入**，并可点 **测试** 验证本机通信。
3. 重启客户端，让 Agent 调用 `im_status` 确认连接。图形界面启动时插件自动开启本机回环桥接（后台模式不监听），内置服务直接使用 Blender 自带 Python 并自动发现端口。

<p align="center">
  <a href="https://github.com/ruibin666/im-figure-importer/releases/download/v1.4.0/mcp.zh-CN.mp4"><img src="docs/media/mcp-demo-zh.gif" width="800" alt="MCP 演示，Agent 调整腰宽与肩膀大小并核对结果"></a>
</p>

| 工具类别 | 代表工具与能力 |
| --- | --- |
| **会话与资产管理** | `im_instances` / `im_use_instance` 多实例切换、`im_workspace`、`im_library`、`im_inspect_assets`、`im_import_assets`、`im_package` |
| **角色与实时塑形** | `im_create`、`im_import_duf`、`im_search`、`im_preview_shape`（先预览 ERC 联动）、`im_shape`（批量原子写入） |
| **预设与分部混合** | `im_presets`、`im_preset`、`im_weights`（头/身/跨部位权重）、`im_finish`、`im_export_preset` |
| **测量与视觉审阅** | `im_measure`（模型空间毫米级身高/围度/关节跨度）、`im_assess`（目标容差与网格偏差对比）、`im_review`（50–85 mm 定焦六视图对照 PNG） |
| **检查点与历史** | `im_checkpoint`、`im_history`（保留最近 60 条自动记录 + 命名里程碑）、`im_diff`、`im_restore_shape`（支持预演与分部位回退） |
| **姿态、HD 与手册** | `im_joints`、`im_pose`、`im_hd`、`im_guide`（按主题或工具名返回完整输入契约、示例与工作流提示） |

> **安全提示**：仅接入可信客户端。已授权的 Agent 可以修改角色、管理共享资产库并写入 DUF 预设，操作前请先保存工程。详见 [英文 Agent 手册（37 个工具）](extension/AGENT_GUIDE.md) 与 [接入与权限说明](mcp/README.md)。

---

## 工作流演示与文档

| 演示片段 | 面板入口 |
| --- | --- |
| [手动导入 ZIP](https://github.com/ruibin666/im-figure-importer/releases/download/v1.4.0/import.zh-CN.mp4) · [批量管理资产](https://github.com/ruibin666/im-figure-importer/releases/download/v1.4.0/assets.zh-CN.mp4) | 角色管理 → 资产管理 |
| [创建素体或导入 DUF 角色](https://github.com/ruibin666/im-figure-importer/releases/download/v1.4.0/create.zh-CN.mp4) | 角色管理 → 新建角色 |
| [实时塑形](https://github.com/ruibin666/im-figure-importer/releases/download/v1.4.0/shaping.zh-CN.mp4) · [全装跟随](https://github.com/ruibin666/im-figure-importer/releases/download/v1.4.0/live-fit.zh-CN.mp4) | 角色塑形 → 塑形（全装实时 / 原始精度切换） |
| [保存和应用 DUF 预设](https://github.com/ruibin666/im-figure-importer/releases/download/v1.4.0/presets.zh-CN.mp4) | 角色塑形 → 预设 |
| [独立混合头部和身体](https://github.com/ruibin666/im-figure-importer/releases/download/v1.4.0/blending.zh-CN.mp4) | 预设 → 加入混合 |
| [通过 MCP 自动化塑形](https://github.com/ruibin666/im-figure-importer/releases/download/v1.4.0/mcp.zh-CN.mp4) | 偏好设置 → 插件 → Agent 接入 |

- [角色操作指南](docs/guide.md)（[DUF 入口选择](docs/guide.md#duf) · [头身混合示例](docs/guide.md#mix) · [服装与附件](docs/guide.md#attachments) · [资产库与排查](docs/guide.md#library)）
- [从源码构建与发布校验](docs/build.md) · [随包详细手册](extension/README.md) · [英文 Agent 手册](extension/AGENT_GUIDE.md) · [MCP 接入说明](mcp/README.md)

---

## 测试范围与已知限制

- **双平台回归**：在 macOS 和 Windows 的 **Blender 5.3.1** 上，使用同一组 31 个原包验证了 G8F、G8.1F、G8M、G8.1M 与 G9 五款素体的离线安装、导入、塑形、保存重开与卸载重装（保存重开及卸载重装后逐顶点偏差为 0 mm）。
- **G9 贴合细节**：部分 G9 角色闭眼时泪线与睫毛仍可能存在细微偏差，可使用随包可选脚本 [G9Fit.dsa](extension/G9Fit.dsa) 从 DAZ Studio 补充本地贴合数据。
- **第三方资产差异**：部分第三方自定义形变、专有材质着色器及 dForce 动态布料模拟可能与 DAZ Studio 原始效果存在差异，详见[随包手册](extension/README.md)。

---

## 反馈与许可

[反馈问题](https://github.com/ruibin666/im-figure-importer/issues/new) 时，请附上操作系统、Blender 与插件版本、复现步骤、预期与实际结果；请隐去本机路径与凭据，勿附商业资产、缓存或受限工程文件。

[扩展源码](extension/) · [构建与验证](docs/build.md) · [修改声明](extension/README.md#software-license-and-changes) · [GPL-3.0-or-later](LICENSE)

Copyright © 2026 IM Figure Importer contributors. 软件按原样提供，不作担保。本项目独立开发，未获 Daz 3D 或 Blender Foundation 官方背书。软件许可证仅覆盖软件本身；使用或分享第三方内容前，请核对 [Daz EULA](https://www.daz3d.com/eula) 及具体产品许可条款。
