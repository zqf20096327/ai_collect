<div align="center">

<p><img src="docs/images/ai-craft.png" alt="戴贝雷帽的小狗和「纯天然 AI 绘制」字样" width="222" height="178"><br>
<strong>百分之百AI匠心制作</strong></p>

<h1>🌉 Bridge Studio <sub>V0.33.1</sub></h1>

<p><strong>面向 ComfyUI 的本地创作工作台</strong><br>
离线写提示词、排分镜、整理原图。连接自己的 ComfyUI 后，预检工作流、提交任务，在图库复用出图参数。</p>

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Version 0.33.1](https://img.shields.io/badge/version-0.33.1-2ea44f?style=flat-square)](CHANGELOG.md)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/license-CC%20BY--NC%204.0-orange?style=flat-square&logo=creativecommons&logoColor=white)](LICENSE)
[![tests: 1294 Python · 391 JS](https://img.shields.io/badge/tests-1294%20Python%20%C2%B7%20391%20JS-6f42c1?style=flat-square)](tests/run_release.py)
[![34 plugins](https://img.shields.io/badge/plugins-34-8b5cf6?style=flat-square)](docs/features.md)
[![Windows setup + portable | Web UI](https://img.shields.io/badge/Windows-setup%20%2B%20portable%20%7C%20Web%20UI-0078D6?style=flat-square&logo=windows&logoColor=white)](docs/quickstart.md)
[![Download v0.33.1](https://img.shields.io/badge/download-v0.33.1-0969DA?style=flat-square&logo=github)](https://github.com/LeafOwO/BridgeStudio/releases/tag/v0.33.1)

[下载与启动](#quickstart) · [看图与出图](#features) · [创作示例](#why) · [工作流](#workflow-import) · [插件](#plugins) · [文档](#docs)

</div>

**[Windows x64 安装包](https://github.com/LeafOwO/BridgeStudio/releases/download/v0.33.1/BridgeStudio-v0.33.1-win64-setup.exe)**　[便携版、源码与 SHA256SUMS](https://github.com/LeafOwO/BridgeStudio/releases/tag/v0.33.1)　[从旧版升级](docs/upgrade.md)　[变更记录](CHANGELOG.md)

![创作中心的夜班列车示例。左侧为系列与设定，中间编辑分段提示词，右侧为 AI 助手。](docs/images/studio.png)

> **⚠️ 许可证与来源标注要求（CC BY-NC 4.0）**：本项目自身原创代码自许可证变更提交起采用 **[CC BY-NC 4.0](LICENSE)**（© 2026 LeafOwO）。**严禁商业使用**（不得用于商业产品、收费服务或以营利为主要目的的场景）。**拉取、复制、修改或再分发本仓库代码及其衍生作品，必须显著标注来源与署名**：写明作者 **LeafOwO**、来源仓库 `https://github.com/LeafOwO/BridgeStudio`、许可证 **CC BY-NC 4.0**（附许可证链接）以及是否修改，并保留版权与许可声明。第三方组件继续按其各自许可证授权（见 [THIRD_PARTY.md](THIRD_PARTY.md)）。此前已按 MIT 公开的历史提交与旧 Release 附件仍以当时发布的 MIT 条款为准。

<a id="quickstart"></a>
## 第一次打开 Studio

从同一发行页取得附件和 `SHA256SUMS`，用 PowerShell 的 `Get-FileHash -Algorithm SHA256` 核对文件。共享电脑或使用反向代理时，请在首次启动前按[登录设置](docs/quickstart.md)关闭本机自动登录。

| 使用方式 | 启动步骤 |
|---|---|
| Windows 安装版 | 双击 `-win64-setup.exe`，点「立即安装」，从开始菜单打开。升级便携版前先[停机备份](docs/maintenance.md)，再选择原 `Bridge Studio.exe` 所在目录。 |
| Windows 便携版 | 将 `-win64.zip` 完整解压到新的本机 NTFS 目录。双击 `Bridge Studio.exe` 使用桌面窗口，或运行 `启动面板.cmd` 使用浏览器。 |
| 源码 | 准备 Python 3.10+，在仓库根或 `-source.zip` 内的 `agent-bridge` 目录按下方命令启动。 |

```powershell
python -m venv .venv
$py = '.\.venv\Scripts\python.exe'
& $py -m pip install -r requirements.txt
& $py -I -B -X utf8 py/main.py web --host 127.0.0.1 --open
```

Windows 安装器和桌面程序需要 .NET Framework 4.8，桌面窗口还需要 WebView2。Studio 默认地址为 `http://127.0.0.1:8196/`。ComfyUI 通常在 `http://127.0.0.1:8188/`，请另行准备生成服务、模型及节点。仅整理素材、写词和构图时可以离线使用。

<a id="features"></a>
## 0.33.1 测试中心与素材中心

从「素材 → 素材中心」导入画师、角色、服装和姿势，选择标签或参考图送到「测试中心」。在随机搭配里锁定要保留的字段，重抽其余内容。沿用原提示词工作台的词库、配方和历史。

在「底模对照」里选两款模型，打开 Y 轴，填入三档步数。预览六个任务，确认后再提交。选中结果可回填参数、保存拼图或存入实测档案。[测试中心](docs/features.md) · [素材导入](plugins/tag_library/README.md) · [实验档案](plugins/lora_hub/README.md)

## 从一张图开始

1. **查看**。把原图拖进「图库」，或点「••• → 临时查看」。8 MiB 以内的单图会直接打开，多张图从缩略图中选择。点「自动解析」核对正反向词、底模、LoRA 和种子。画风库和已上传的图片可从「••• → 库内图片」查找。
2. **保存或复用**。点「选择入库目标」，选提示词库或画风库，再点「确认入库」。想复用参数时，先选好目标工作流，再从详情点「填入创作台」。要上传图像到 `LoadImage` 等输入，点「用作参考图」并选槽位。[图库操作、双图对比与拖出](docs/user.md)
3. **试出一张**。在「创作 → 出图参数」核对当前实例、模型、提示词、参考图和种子。次数和每批张数都设为 1，依次点「预检」「生成」。记下任务号，到「任务中心」核对结果。回执不明时先查原任务，再决定是否重跑。

**在 ComfyUI 里拖图**时，Image Meta Inspector 面板读取图片内的参数。执行工作流时，节点再查本机 LoRA 与底模清单，给出本地路径、缺项和完整报告。Studio 图库与入库按自己的清单核对。安装过节点的用户请单独更新外部副本。[安装与核对输出](companions/ComfyUI-Image-Meta-Inspector/README.md)

<a id="why"></a>
## 从文稿到多格分镜

在「创作中心」把《夜班列车》拆成候车、进站、启程三页。系列画风记录共同色调，人物和环境分段写。锁定人物外貌，让助手只修订背景，逐条比较原文和建议。需要另一种结局时，从旧版本继续写，原分支仍可回看。

点「构图」调整机位、人偶和光源。点「提取镜头」把镜头描述写回本页，或点「转区域」把投影转为可编辑框。[构图预演](docs/previz.md)

![创作中心的构图预演，可调整相机和区域。](docs/images/composition.png)

选分格模板，逐格填写景别、动作和台词。锁住满意的格子后，导出 PNG 参考稿或把每格转成一页。在底部「工作流」选择工作流和 LoRA，回填草稿或确认选页提交。页面记录提交时的文稿、参数和任务编号。[创作中心操作指南](plugins/creative_studio/README.md)

![夜班列车的四格分镜，示例包含站姿、跑步、坐姿和挥手。](docs/images/storyboard.png)

<a id="workflow-import"></a>
## 选择或导入工作流

- **使用内置模板**。`moss`、`anima`、`krea2` 和 `mimi_moss_k2_native` 使用 ComfyUI 核心节点。`mimi_moss_k2` 还需 KJNodes 和 Easy Use。按本机实际文件名选择模型，再预检。
- **导入自己的工作流**。在工作流工具台选择或拖入 JSON。API 图可离线分析，UI 画布图需要从目标 ComfyUI 读取 `/object_info`。先预览，核对节点、文字段、图片输入和多阶段种子，确认后再写入。已有登记可改名导入副本做对照。[导入与诊断](plugins/toolflow/README.md) · [第三方节点适配](docs/workflow-adaptation.md)
- **使用专属控制台**。本机管理员在「工作流 → 工作流工具台」拖入一张图片即可反查参数。点「调整布局」移动和缩放模块，点「创作中心」把草稿送去编辑。可把 LoRA 组合存到指定空槽，或绑定本机 Agent 辅助调整界面。先预检，确认后再生成。[画风管理、AI 对话与布局](docs/workflow-adaptation.md)
- **比较 LoRA 权重**。在当前组启用一项 LoRA，点「权重对照」，给出 2 至 8 个不同的模型权重。核对预览后再整批预检并提交。可选两张比较，或选 2 至 4 张保存带标注的拼图。[操作与限制](docs/user.md)

<a id="plugins"></a>
## 34 个插件与配套组件

[插件速查](docs/features.md)列出 15 个核心模块与 19 个扩展。首次设置、工作流、预检、队列、环境和节点管理由核心模块提供。扩展可按任务查找。

| 任务 | 入口 |
|---|---|
| 随机搭配、换画风或对照参数 | [测试中心](docs/features.md) · [LoRA 实测档案](plugins/lora_hub/README.md) |
| 挑选画师、服装、姿势和提示词 | [素材中心](plugins/tag_library/README.md) · [画风库与提示词库](plugins/intake/README.md) |
| 保存生成设置 | [工作流配方](plugins/style/README.md) · [LoRA 模型库](plugins/lora_hub/README.md) · [模型回收站](docs/user.md) |
| 归档在线素材 | [Civitai 中心](plugins/civitai_hub/README.md) · [群聊采集器](plugins/qqcollect/README.md) · [AstrBot 采集箱](plugins/qqinbox/README.md) |
| 管理或扩展插件 | [启停与恢复](docs/plugin-management.md) · [API 2 开发示例](docs/plugin-dev.md) · [独立进程](docs/workers.md) |

ComfyUI 节点和 [AstrBot 适配器](companions/astrbot_plugin_studio_inbox/README.md)各自在目标程序中安装。

<a id="architecture"></a>
## 架构与数据流

```mermaid
flowchart LR
    subgraph Clients["客户端"]
        Browser["浏览器 / 手机 Web UI"]
        Desktop["Windows 桌面壳<br/>Bridge Studio.exe · WebView2"]
        Agent["本地 Agent CLI<br/>bin/agent.cmd"]
    end

    subgraph Instance["Bridge Studio 本机实例"]
        Web["Web 服务<br/>127.0.0.1:8196 · Python stdlib"]
        Bus["Plugin Bus<br/>34 plugins · registry<br/>capability · workflow_store"]
        Local["本地数据<br/>.state · 图库索引 · 提示词/画风库<br/>工作流 · 配置"]
    end

    Comfy["ComfyUI<br/>127.0.0.1:8188"]
    Sites["外部站点<br/>Civitai / Hugging Face 等"]
    Assets["本地素材目录 / 外置资源库"]
    QQ["AstrBot 同机适配器<br/>QQ 群事件"]

    Browser -->|"HTTP + 会话"| Web
    Desktop -->|"本机回环"| Web
    Agent -->|"JSON / JSONL 标准流<br/>stdin / stdout"| Bus
    Web --> Bus
    Bus --> Local
    Bus -->|"节点查询 / 预检 / 队列 / 提交"| Comfy
    Bus -->|"按配置查询或同步"| Sites
    Bus --> Assets
    QQ -->|"本机 HMAC 接口"| Bus
```

<a id="security"></a>
## 访问和分享

- 桌面窗口与浏览器连接本机 Python 服务。默认回环直连且 Host 和端口匹配时，网页自动建立管理员会话。关闭窗口后检查托盘，维护前退出后台。[登录、局域网与数据保护](SECURITY.md)
- 上传参考图、生成、翻译、外部 AI、站点查询和群聊接收都涉及其他服务。操作前核对目标和发送内容。配置、`.state`、提示词、原图、工作流、日志与账号资料应留在私有环境。
- 分享前检查图片和元数据。「无数据」导出静态 PNG。BridgeShare 使用公开的仓库共享密钥，接收者可以读取完整配方，含节点输入及备注。[分享与接收](docs/bridge-share.md)

<a id="agent"></a>
## 本机助手

在应用根目录通过标准流查询。先列出允许调用的能力，再按需读取。

```powershell
.\bin\agent.cmd --help
.\bin\agent.cmd --list

# 查询已加载插件清单（只读）
'{"id":"plugins-1","op":"call","provider":"meta","name":"system.plugins","payload":{}}' | .\bin\agent.cmd

# 分页查询最近输出作品（只读）
'{"id":"gallery-1","op":"call","provider":"gallery","name":"gallery.list","payload":{"limit":8}}' | .\bin\agent.cmd
```

非读取操作需要明确授权，协议要求在请求顶层提供 `"confirm":true`。写入或提交中断后，先核对已有记录。[AI 操作约定](FOR_AI.md) · [协议、批量语义与错误码](docs/agent-gateway.md)

<a id="docs"></a>
## 使用与维护文档

- [全部文档](docs/README.md) · [安装与登录](docs/quickstart.md) · [用户手册](docs/user.md) · [排障与反馈](docs/troubleshooting.md)
- [停机、备份和迁移](docs/maintenance.md) · [升级、回退和保留数据卸载](docs/upgrade.md) · [Windows 桌面](companions/desktop/README.md)
- 包根的 [离线手册](00-使用与维护手册.html) 可直接用浏览器打开，按 Ctrl + F 查找。给本地助手使用[纯文本指南](01-给AI的操作与维护指南.txt)。

<a id="development"></a>
## 开发与测试

`py/agentbridge/` 负责宿主、配置、工作流和能力注册，`web/` 提供标准库 HTTP 服务和界面。插件位于 `plugins/`，外部组件位于 `companions/`。从独立开发副本运行下列检查，完整标准回归还需要 Node.js。

```powershell
python -I -B -X utf8 tools/build_manual.py
python -I -B -X utf8 tools/source_release.py --check
python -I -B -X utf8 tests/run_release.py
```

提交行为变更前先写能重现问题的测试。涉及外部服务时用合成数据和模拟接口，记录成功、拒绝、中断与恢复的可观察结果。新增文件或插件需核对公开白名单，更新文档后重新生成阅读版。[开发约束](docs/plugin-dev.md) · [构建与验收](docs/release.md) · [版本同步](docs/ai-upgrade.md)

<a id="contributing"></a>
## 贡献、许可与致谢

欢迎提交可复现的问题、文档修正和聚焦的 Pull Request。安全问题请按[私密报告方式](SECURITY.md)反馈。再分发时可在 README 顶部使用以下署名格式。

```text
本项目基于 Bridge Studio 修改/引用（或部分代码来源于 Bridge Studio）：
原始项目：https://github.com/LeafOwO/BridgeStudio
原作者：LeafOwO
许可证：CC BY-NC 4.0（禁止商业使用）https://creativecommons.org/licenses/by-nc/4.0/
修改说明：已修改（或：未修改）
```

便携运行时、Python 依赖、WebView2 SDK、Lucide 图标与 AstrBot 适配器等第三方组件仍按各自许可证分发（包括其原有的 MIT / Apache-2.0 / BSD / ISC 等许可），完整清单见 [THIRD_PARTY.md](THIRD_PARTY.md) 与各目录许可文件。历史已按 MIT 公开的提交与旧 Release 附件仍以原 MIT 许可为准。

感谢 ComfyUI、AstrBot 与所有开源依赖的维护者；界面使用 [Lucide 图标](plugins/creative_studio/LUCIDE-LICENSE.txt)。构图预演内含 Frustum 3D 能力，可选外部姿势参考库仅做本地登记不随包分发（其素材版权以原作者条款为准）。
