# Ketupa-EDA-Lite-1.5B

[English](README.en.md) · [模型下载](https://github.com/Shallot-2009/Ketupa-EDA-Lite-1.5B/releases/tag/v2026.12.16) · [部署与平台接入](DEPLOYMENT.md) · [模型卡](MODEL_CARD.md) · [KetupaMK-AI-Fabric](https://github.com/Shallot-2009/KetupaMK-AI-Fabric)

**Ketupa-EDA-Lite-1.5B** 是由 **Asenjo.HB（hongbo.li）** 定制的工程 AI 助手，基于 [Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct) 微调，配合 **KetupaMK-AI-Fabric** 使用，为工程问题梳理、CIR 草稿和工作流输入准备提供辅助。也可以在自己的电脑上独立对话，或作为其他智能体的只读参谋。

[KetupaMK-AI-Fabric](https://github.com/Shallot-2009/KetupaMK-AI-Fabric) 是面向**模拟 IC、信道算法、先进封装、Interposer 中介层，以及信号完整性与电源完整性（SI/PI）**的 CIR 工程自动化平台，连接 PCB、封装与互连工作流、Touchstone 信道分析和 AI 辅助输入准备。本模型为这些流程提供文本建议，实际工程执行与结果校验由平台及调用侧负责。

## 能做什么

- **模拟 IC 与信道算法**：梳理电路或链路问题，整理设计目标、参数假设、分析步骤与待核实项。
- **先进封装与 Interposer**：辅助描述芯片、封装、PCB 和中介层的互连关系，准备叠层、材料、端口与约束检查清单。
- **SI/PI 与 Touchstone**：解释阻抗、S 参数、TDR 和信道分析概念，给出数据检查与仿真准备建议。
- **CIR 网表与工作流**：起草 CIR 网表、整理工程结构和参数，标出需要按当前 KetupaMK 版本核对的语法与选项。
- **协助主智能体**：接收明确的版本、目标和已知输入，返回建议、草稿与验证计划，供主智能体审核后继续处理。

以上为目标辅助范围。数值结论与工程结果应通过实际数据、工具和对应版本的工作流验证。

## 配合 KetupaMK-AI-Fabric 使用

1. 按[平台安装说明](https://github.com/Shallot-2009/KetupaMK-AI-Fabric/blob/main/docs/installation/README.md)准备所需运行环境与授权，确认当前版本和工程输入。
2. 把设计目标、已知参数和待解决问题交给本模型，获取输入清单、CIR 草稿或分析建议。
3. 审核草稿与版本匹配性，再交由平台执行相应工作流。
4. 根据实际日志、产物和分析结果完成复核；需要时将有权提供的结果摘要交给模型继续讨论。

平台职责与使用范围见[产品说明](https://github.com/Shallot-2009/KetupaMK-AI-Fabric/blob/main/docs/product/README.md)。本仓库的模型可独立运行；实际工程流程需要相应平台组件、输入和许可。

## 下载模型

在 [GitHub Releases](https://github.com/Shallot-2009/Ketupa-EDA-Lite-1.5B/releases/tag/v2026.12.16) 下载四个 `Ketupa-EDA-Lite-1.5B-F16-0000*-of-00004.gguf` 和 `GGUF-SHA256SUMS`。四片合计约 **3.09 GB**，保留原文件名并放在同一目录；llama.cpp 从第一片自动加载其余分片，无需手动合并。

装有 GitHub CLI 时，可一次下载：

```sh
gh release download v2026.12.16 --repo Shallot-2009/Ketupa-EDA-Lite-1.5B --pattern "*-of-00004.gguf" --pattern "GGUF-SHA256SUMS"
```

也可使用[官方单文件 GGUF](https://asen-tech.com/v1/product/model)，将后续命令的 `-m` 改为单文件路径。完整校验步骤见[部署手册](DEPLOYMENT.md#1-下载与校验)。

## 快速开始

先获取适合自己系统与硬件的 [llama.cpp](https://github.com/ggml-org/llama.cpp/releases)。以下命令假定其程序已加入 PATH；Windows 在程序目录运行时使用 `.\llama-cli.exe` 或 `.\llama-server.exe`。

独立对话：

```sh
llama-cli -m Ketupa-EDA-Lite-1.5B-F16-00001-of-00004.gguf -cnv -c 4096 -n 512
```

作为平台或主智能体的参谋，启动本机 OpenAI 兼容接口：

```sh
llama-server -m Ketupa-EDA-Lite-1.5B-F16-00001-of-00004.gguf --alias Ketupa-EDA-Lite-1.5b --host 127.0.0.1 --port 8088 -c 4096
```

使用 Base URL `http://127.0.0.1:8088/v1`、模型 ID `Ketupa-EDA-Lite-1.5b`。示例使用独立端口 8088，便于与平台服务并行；端口被占用时同时调整服务端口和调用地址。

```sh
python examples/chat.py "请列出模拟电路与先进封装互连项目的 CIR 输入准备清单，区分已知参数与待确认项。" --base-url http://127.0.0.1:8088/v1
```

Windows/Linux、GPU 选项、平台协作和公网 API 的具体步骤见[部署手册](DEPLOYMENT.md)。模型无需 Key 或联网激活；实际建模与仿真遵循所用平台组件及求解软件的许可要求。

## 许可与工程边界

公开权重与示例采用 [Apache-2.0](LICENSE)，保留 [NOTICE](NOTICE) 中的上游署名与修改说明。本仓库不包含私有训练语料、检索库、生产配置、Ketupa Runtime 或求解器。模型生成的是建议与草稿，工程执行、数值验证和签核需依据真实产物完成。

引用时请注明模型版本，并保留相关上游来源：[Qwen2.5 Technical Report](https://arxiv.org/abs/2412.15115)。

## 作者与联系

**Asenjo.HB（hongbo.li）**

项目需求、技术合作与使用反馈：[asenjoaupa@gmail.com](mailto:asenjoaupa@gmail.com) · [3405802009@qq.com](mailto:3405802009@qq.com)。公开 Issue 请提供可复现信息，并移除客户数据、凭据与私有授权内容。
