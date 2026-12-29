<div align="center">

<img src="artwork/exports/scinexus-256.png" width="76" alt="星航·暮蓝">

# SciNexus · 科研枢纽

**让每一位科研人都无门槛地使用上科研 Agent！**

[**全部版本与预发布**](https://github.com/Lenin19171107/scinexus-desktop/releases)　·　[稳定版 0.4.1](https://github.com/Lenin19171107/scinexus-desktop/releases/download/v0.4.1/SciNexus-0.4.1-Windows-x64.exe)　·　[下载 0.9.0-rc.3](https://github.com/Lenin19171107/scinexus-desktop/releases/download/v0.9.0-rc.3/SciNexus-0.9.0-rc.3-Windows-x64.exe)　·　[English](README.en.md)

[开始使用](docs/zh-CN/guide.md)　/　[科研工作台](docs/zh-CN/workbench.md)　/　[AI 协作](docs/zh-CN/relay.md)　/　[可选喜鹊插件](https://github.com/Lenin19171107/magpie-agent-scinexus)

</div>

上周的结论用了哪一份数据？删掉重复行，结果还成立吗？SciNexus 把**结论、原始依据、分析步骤和交付文件**放在同一个项目里。你可以自己做，也可以让接入的模型在你划定的范围内接手。

![AI 协作：左侧写目标、预览材料，右侧选择权限，底部随时接管。图中为虚构项目。](docs/images/rc/collaboration.png)

> **选择版本**　当前公开的是预发布候选版 **`v0.9.0-rc.3`**（[下载 Windows x64 安装包](https://github.com/Lenin19171107/scinexus-desktop/releases/download/v0.9.0-rc.3/SciNexus-0.9.0-rc.3-Windows-x64.exe)，未签名；截图仍来自 `0.9.0-rc.1` 虚构项目）。首次安装只需下载一个 `.exe`，不必按版本依次安装。升级前先保存工作并从托盘退出。0.4.1 仍是稳定版，不含新版科研工作台。
>
> 基于 Synthetic Sciences 的 [OpenScience 2.0.156](https://github.com/synthetic-sciences/openscience/tree/v2.0.156) 独立维护的社区衍生版，**不是上游官方产品**，与上游及同名开源项目无隶属或背书关系。[来源与商标](TRADEMARKS.md) · [隐私与费用](docs/zh-CN/privacy.md)

## 从你手头的问题开始

打开项目，按 **`Ctrl+Shift+J`**。不接模型也可以先试第一种用法。

| 我想做什么 | 从哪里开始 | 能得到什么 |
| --- | --- | --- |
| 自己核对一个数字 | **数值核对 → 打开离线试点** | 用虚构数据看重复行、分母和判断阈值如何影响结论。 |
| 请 AI 带着我做 | **AI 协作 → 不知道怎么写？让 AI 先问我** | 预览问题和材料，再由你发送。也可选中一段内容按 `Ctrl+I`。 |
| 交给 AI 做几步 | **在约定范围内推进** | 限定操作类型与有效期，随时暂停或接手。结论草稿由你采纳。 |
| 回看结果、撤回修改 | **工作回执**、**版本与回滚** | 看清谁做了什么，恢复受保护的文本文件，不用模型额度。 |

**可以直接复制到对话里：**

> 我想把这个项目继续做下去。先问我这次最想解决的问题，每次只问一个。了解现有材料后，告诉我哪些步骤我可以自己做、哪些你能代办。等我确认，再用科研工作台完成第一步。最后把已完成、待我决定和没验证的事分开列出。

<details>
<summary><strong>看一次实际操作：核对数字 → 查看回执 → 恢复文件</strong></summary>

**核对数字** · 示例里有一条重复记录。删除重复行后，实际增幅没有超过原文声称的阈值。

![内置虚构数据的复算结果](docs/images/rc/numbers.png)

**查看回执** · 只在你点击时读取统计。本次会话与喜鹊应用的用量范围不同，不要相加。价格仅供估算，缺失不代表免费。

![会话用量和工作回执](docs/images/rc/journal.png)

**恢复文件** · 受控的文本编辑先保留旧版。若你在别处改过文件，工作台不会直接覆盖。任意终端脚本和外部程序不在保护范围内。

![按文件或按运行回滚](docs/images/rc/versions.png)

</details>

## v0.9.0-rc.3 候选版重点更新（未发布）

- **任意本地文件可选择，不设固定应用层大小上限**：对话输入框的文件选择器不再按扩展名限制，可选择任意本地文件；已知类型保留对应 MIME，未知或通用二进制类型回退为 `application/octet-stream`，附件仍按原文件名与 MIME 发送，后端也不再按非文本二进制附件的 base64 传输长度误计提示词。应用不再用固定 `20 MiB` 上限拦截文件，实际可上传大小由本机内存、桌面传输能力、接口协议和所接入模型或服务商的限制决定。**附件能否被直接解析取决于所接入的模型或服务商**；允许选择和发送不等于每个模型都原生支持该格式，也不代表 SciNexus 在本地解析了所有文件。对应补丁为 [attachment-universal.patch](desktop/script/attachment-universal.patch)。
- **Model-Coop `0.17.0` 与默认关闭协作**：多智能体协作（`coop.enabled`）与本机 Codex 同步（`modelCoopSync`）均**默认关闭**。角色导入采用手动只读预览，不自动生效；不内置个人模型 ID、白名单，也不把喜鹊（Magpie）作为默认依赖。
- **上下文用量与跨模型压缩**：上下文面板按“上次实际模型”统计，显示预计触发线（开启自动压缩时取有效窗口 $90\%$ 与可用输入预算中较低者），并禁止 `title`、`summary`、`compaction` 等自动请求静默换模。
- **附件保存、PDF 读取与唤醒修复**：支持按需将当前消息原始图片保存到项目（`scinexus_save_chat_images`，不覆盖已有文件）；OpenAI 兼容接口可通过本机 Python + PyMuPDF 按页读取 PDF（`scinexus_pdf_page`），Responses 路由声明原生 PDF 输入模态。本地运行时构建默认同时应用 [context-recovery.patch](desktop/script/context-recovery.patch) 与 [attachment-universal.patch](desktop/script/attachment-universal.patch)（非严格构建失败时回退到官方预编译运行时，显式选择官方运行时也使用该包，均不含这两个补丁）；前者修复 Responses 流失败识别、超限压缩摘录和后台任务唤醒时的模型继承问题（构建说明见 [desktop/README.md](desktop/README.md)）。
- **语音目录回退与忙会话提示**：回环网关在 `/models` 未列出转写模型时回退查询 `/models?kind=transcription`；会话繁忙时提示并保留输入草稿。

## 连接模型，或先离线试用

- **手动模式**：按 `Ctrl+,` 进入教程与设置，查看 [离线示例](docs/images/examples-zh.png)。另附只用 Python 标准库即可复算的 [虚构幼苗试验](examples/seedling-trial/README.zh-CN.md)。
- **模型接入**：在 **模型与推理** 填入兼容接口与密钥，或使用支持的本地模型、订阅或转接工具。无需注册上游账号；AI 代办需要模型支持工具调用。
- **先问再做**：默认逐步询问。安装工具须单独批准，独立审查默认关闭。对话与第三方服务可能计费，可设置[用量护栏](docs/images/rc/budget.png)，它不能代替服务商的消费上限。

## 喜鹊 Agent 插件接入（v0.2.1）

不使用喜鹊也能直接运行 SciNexus。如你已有 [喜鹊（Magpie）](https://usemagpie.ai)（维护者仅基于个人使用体验推荐，与喜鹊无商业或从属关系），可通过配套插件 [`Lenin19171107/magpie-agent-scinexus`](https://github.com/Lenin19171107/magpie-agent-scinexus)（`v0.2.1`）把已授权模型同步到本地工作台：

1. **先卸载旧版插件（如曾安装 `0.1.0`）**：先在喜鹊 **Agent** 页关闭 `OpenScience-增强版` 并断开，再到 **插件** 页移除旧版，避免共用标识冲突。
2. **通过喜鹊入口或安装包添加**：打开喜鹊社区插件入口 [`https://usemagpie.ai/p/github/Lenin19171107/magpie-agent-scinexus`](https://usemagpie.ai/p/github/Lenin19171107/magpie-agent-scinexus)（由 GitHub `magpie-plugin` topic 同步的非官方插件，非喜鹊官方背书），或下载 [`magpie-agent-scinexus-0.2.1.zip`](https://github.com/Lenin19171107/magpie-agent-scinexus/releases/download/v0.2.1/magpie-agent-scinexus-0.2.1.zip) 解压后在喜鹊 **插件 → 添加插件** 选择含 `package.json` 的目录（CLI 示例：`magpie plugin add "D:\Plugins\magpie-agent-scinexus"`）。
3. **开启并核对**：正常启动一次 SciNexus 后，在喜鹊 **Agent** 页开启 **`SciNexus · 科研枢纽`**（Agent ID `openscience-enhanced`）并选择模型，确认喜鹊 **插件 → 已安装** 与 **Agent → 本机** 两处均出现该条目（仅插件已安装不算接入成功）。

- 仅将回环网关地址、专属密钥与授权模型目录写入 `~/.config/openscience-enhanced/magpie.json`（内部提供商 ID `ose-magpie`），`--user-data-dir` 隔离启动不读取；默认模型仅作用于新对话，关闭开关不删手工模型与校准，喜鹊 `0.1.7582` 将所选推理档保存在网关侧，资源库同步默认关闭。

## 上游基线与 SciNexus 原创增量

| 能力维度 | 来自上游 OpenScience 2.0.156 | SciNexus 原创与增强增量 |
| --- | --- | --- |
| 桌面与安装体验 | 核心多轮研究对话、内置工具调用与安全审批/沙箱框架 | 原创「星航·暮蓝（Starways Twilight）」图标体系、深色单窗口安装与双语启动页、简体中文优先与英文切换、托盘驻留、缩放记忆、非破坏性项目删除与受保护路径拦截 |
| 无门槛入门与复查 | 直接进入工作区对话与文件读写 | 10 节离线入门、纯教学禁工具防触发、`向 AI 许愿`模板、4 个虚构科研示例、离线幼苗复算案例、研究记录与文件元数据重查 |
| 模型、隐私与隔离 | 上游账号体系与可选 Ace 托管服务 | 默认 BYOK（隐藏 Ace）、默认过滤 324 项环境变量密钥、通用 OpenAI 兼容接入、逐模型窗口校准、上下文用量指示、喜鹊 `v0.2.1` 联动 |
| 工具、终端与协作 | 原生子体与科研计算任务框架 | PowerShell 7 统一终端（不退回 PS 5.1/cmd）、10+ Windows 科研工具检测与确认制 `.venv`/`r-library`、可选 Model-Coop `0.17.0`（含 `Ctrl+Shift+K` 与受管子体控制）及语音听写 |

- **可选外部服务边界**：用户自选的云端/本地模型 API、服务商订阅、兼容语音转写服务、PyPI/PyTorch/CRAN 软件源，以及高级选项中手动开启后的原作者 [Ace 托管服务](https://openscience.sh/docs/#/openscience/models) 均属独立外部服务，按各自条款运行和计费。

<details>
<summary>预览多智能体协作与科研工具（合成数据演示）</summary>

以下动图使用合成数据展示本地配置界面，不含真实账号、项目或实际安装记录。

![协作设置](docs/images/coop-zh.gif)
![科研工具](docs/images/tools-zh.gif)

</details>

## 免费范围、兼容与验证边界

- **免费范围**：SciNexus 桌面端、全部离线课程、虚构示例、研究记录、科研环境检测与配套喜鹊插件均基于 `Apache-2.0` 免费开源，无订阅费、无加价抽成、无遥测数据上传；对话所接第三方模型、订阅（不一定含 API 额度）、语音转写及手动开启后的 Ace 各自独立计费。
- **升级与兼容性**：新装产品名与目录叶名为 `SciNexus`，同时保留 `appId`（`org.openscienceenhanced.desktop`）、原 npm 包名 `openscience-enhanced`、数据根目录 `%APPDATA%\OpenScience Enhanced`、喜鹊配置 `~/.config/openscience-enhanced/magpie.json`（`ose-magpie`）及上游 `openscience.exe` 命令名；从旧版升级保留数据，卸载不删用户数据，不设开机自启。
- **验证范围**：此前 `0.9.0-rc.1` 已在 Windows 11 上完成从 `0.8` 的原位升级、启动检查及协作链路隔离验证（草稿采纳、项目隔离、调用上限、备份与恢复）。本轮 `0.9.0-rc.3` 源码整理完成静态文档、链接、JSON、包版本与运行时补丁配置检查，尚未重新打包发布或完成新版安装/实机端到端验证；未验证每一款第三方模型或真实账单。
- **命令与隐私提示**：若缺少沙箱后端导致命令被拒，请检查工作区隔离与审批设置（专用 POSIX 作业另需 Git Bash）；更新检查默认未配置仓库且不自动下载安装包；若主动开启上游账号并登录，使用未发表材料前请在 **自定义 → 操作权限 → 数据与隐私** 检查“共享对话轨迹”（上游登录后默认开启）。

## 文档、版本与贡献

[构建说明](desktop/README.md) · [使用教程](docs/zh-CN/guide.md) · [科研环境指南](docs/zh-CN/environment.md) · [隐私与费用](docs/zh-CN/privacy.md) · [更新日志](CHANGELOG.md) · [贡献指南](CONTRIBUTING.md) · [安全说明](SECURITY.md) · [Apache 2.0](LICENSE) · [上游及第三方声明](NOTICE) · [商标与知识产权声明](TRADEMARKS.md)

请勿在问题反馈、截图或示例中包含 API 密钥、真实科研数据或未发表手稿。
