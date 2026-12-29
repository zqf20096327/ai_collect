<div align="center">

<img src="resources/logo/AppIcon.png" width="140" alt="WaLi-Skydive Logo"/>

# WaLi-Skydive

**你说一句，Mac 照做。**

![platform](https://img.shields.io/badge/macOS%2015%2B-Apple%20Silicon-black)
![rust](https://img.shields.io/badge/Rust-1.95%20%2F%202024%20edition-orange)
![license](https://img.shields.io/badge/license-MIT-green)
![version](https://img.shields.io/badge/version-0.8.0-blue)

**语言：[简体中文](README.md) · [English](README.en.md) · [日本語](README.ja.md)**

</div>

WaLi-Skydive 是一个 macOS 原生的 AI 桌面智能体：悬浮岛常驻屏幕一角，用一句话或一段语音描述目标，它就会观察窗口、点击控件、读取网页、生成 Office 文档，并在每一步核验结果后才继续。带哪个模型的 API Key 都行——OpenAI、DeepSeek、智谱 GLM 或任意 OpenAI 兼容网关；语音、历史与诊断数据默认不出本机。

> 由 Rust 单进程实现（AppKit UI + 智能体运行时），作者：[小傅哥](https://bugstack.cn)。基于 [MIT License](LICENSE) 开源。当前为本地签名、未公证的实验版本。

## 快速开始

| 项目 | 要求 |
|---|---|
| 系统 | macOS 15 或更高（Apple 语音识别需 macOS 26+） |
| 硬件 | Apple Silicon |
| 构建 | Rust 1.95、Xcode 命令行工具 |
| 权限 | 辅助功能、麦克风、屏幕录制（按需授予，应用内有「电脑权限」面板） |

```sh
git clone git@github.com:fuzhengwei/wali-skydive.git
cd wali-skydive

./scripts/build.sh            # 首次需联网下载语音资源（SHA-256 校验后缓存）
./scripts/build.sh --offline  # 缓存齐备后的离线构建

codesign --verify --strict --deep dist/WaLi-Skydive.app   # 安装校验
open dist/WaLi-Skydive.app
```

首次启动后：在「设置 → 内容模型」填一个 API Key（见 [配置模型](#配置模型)），按「电脑权限」面板提示授予系统权限，就可以开始对话了。

> 构建脚本会优先使用钥匙串中的 Developer ID / Apple Development 证书稳定签名，避免每次重新构建后丢失系统授权。

## 一分钟试用

1. 展开悬浮岛 → 新对话 → 点「试试桌面操作」，面板会填入「勾选 自动保存，然后点击 预览，然后等待 预览完成」。
2. 点「发送」，观察浮层：勾选与预览依次完成并自动核对。
3. 执行期间按「停止」，核对剩余步骤没有发生点击。

练习只驱动内置控件，**不需要** API Key、辅助功能或屏幕录制权限——适合在授权之前先看看它如何工作。

## 工作原理

1. 你的请求与当前窗口上下文一起交给模型。
2. 模型决定回答、追问澄清，或调用一个工具（打开应用、浏览器搜索、写 Excel、点击控件……）。
3. 每个动作先过安全护栏（窗口绑定、确认闸门、接管保护），再由执行层提交给 macOS。
4. 执行结果读回屏幕核验后作为观察交回模型，循环直到任务收尾，给出唯一终态。

## 核心特性

- **对话与执行并行。** 任务执行中可以继续提问、补充信息、改口更正；独立问题走只读并行对话，新任务自动排队。回复按 SSE 流式增量显示，底部标注耗时、模型与 token 用量。
- **安全的桌面执行。** 任务绑定到具体窗口，切换文档或同名歧义即拒绝动作；删除、覆盖、发送、发布等高影响动作统一拦截，回复「确认」只放行一次完全相同的调用。
- **随时接管。** 智能体操作期间移动鼠标或敲键盘即终止执行；「暂停」保留进度快照，「继续」先重新观察再规划。
- **Office 产物。** 新建 Excel 图表、编辑工作簿（单元格/公式/格式）、生成 PPT 与 Word——全部另存副本、写后重开核验，原文件不覆盖；产物登记进清单，「打开刚才的文件」直接指向真实文件。
- **浏览器与整理。** 打开搜索页、读取网页正文（可访问文字优先，OCR 回退）、多标签页逐来源核对；数值冲突标注「需人工核实」，结果可一键生成表格。
- **每步核验。** 带预期结果的按键直接等待结果条件；控件身份、文字匹配、窗口状态逐项校验，不能证明完成就不报完成。

## 常用指令示例

| 你说 | WaLi 做 |
|---|---|
| 「打开 excel 做个漂亮的图表」 | 新建带示例数据的工作簿与图表，写后读回核对再打开 |
| 「用 Excel 做折线图，周一 12，周二 18，周三 15」 | 按指定分类和数值生成折线图 |
| 「打开百度搜索 X，之后整理到桌面」 | 浏览器搜索 → 读取网页 → 生成桌面文件，保存回执才算完成 |
| 「打开计算器计算 888*199+4」 | 调用计算器工具，输入算式并读回显示值 |
| 「圈出 订单乙右侧的查看」 | 本地 OCR 定位并显示屏幕标注，不点击 |
| 「只指给我看 预览按钮」 | 只标注不点击；随后说「你来点」即可接续执行 |
| 「停止任务」「暂停」「继续」 | 取消并清空队列 / 暂停保留快照 / 重新观察后续作 |
| 「查看数据流」「导出诊断」 | 本机数据去向清单与脱敏诊断导出 |

## 语音对话

在「设置 → 语音对话」选择引擎：

| 引擎 | 说明 |
|---|---|
| **本地听写**（默认） | Vosk 实时预览 + Apple 整句重识别（macOS 26+）/ SenseVoice 回退；音频不出本机 |
| **豆包双工**（可选） | Seeduplex `1.2.6.1` 全双工，边听边说、即插即打断；密钥存本机钥匙串，[火山引擎控制台](https://console.volcengine.com/speech/new/experience/asr?projectName=default)开通，新用户 100 万 token 免费，之后约 ¥0.5/分钟 |

**分句朗读**：断句清理 + 双 TTS 线程并行预取 + 流式播放，首音约 2 秒；朗读中直接开口即可打断。「停止任务」「别读了」始终即时生效，无需唤醒词。

## 安全

- 普通按钮回执只表示系统接受了动作，不能证明业务已完成；每个任务收尾给出唯一终态（完成 / 部分完成 / 等待处理 / 待核验 / 已接管 / 未完成）。
- 看屏循环连续两次相同动作且内容不变时停止重试；看屏调用预算按任务累计，成功不返还。
- 启动应用、打开网页与保存文件走已校验路径，不开放任意命令执行；删除文件暂不支持，待二次确认与撤销机制就绪后启用。
- 请勿用于支付、发送、删除等敏感操作；智能体操作期间触摸鼠标或键盘即终止执行。

## 数据去向

| 数据 | 默认去向 | 控制方式 |
|---|---|---|
| 麦克风音频 | 本机识别引擎 | 不开麦克风则不采集；本地听写不上传 |
| 屏幕画面 / OCR | 仅在显式开启屏幕感知后发给所选模型 | 默认关闭 |
| 对话历史 | 本机明文 SQLite | 「临时对话」不落盘 |
| 模型 API Key | 本机钥匙串 | 不写入配置文件 |
| 豆包语音密钥 | 本机钥匙串（`cn.xiaofuge.ai` / `doubao-voice`） | 与主模型密钥分开 |
| 诊断导出 | 按构造排除密钥、正文、截图与音频 | 「导出诊断」一键脱敏 |

完整 8 条数据流清单可在应用内或 `--show-data-flows` 查看；历史库位于 `~/Library/Application Support/WaLi-Skydive/`，`WALI_DATA_DIR` 可指向隔离位置。

## 配置模型

「设置 → 内容模型」支持 OpenAI、DeepSeek、智谱 GLM、本地网关预设或自定义：

| 字段 | 本地网关示例 |
|---|---|
| API Host | `http://127.0.0.1:8777/v1` |
| API Key | 网关密钥，写入系统钥匙串 |
| Model | `deepseek-flash` |

支持根地址、版本路径或完整 Chat Completions 地址；明文 HTTP 仅限本机回环地址。「拉取模型」可搜索模型列表，「测试模型连接」发送一条 Hello!（可能计费）。推理强度按接口和模型分别保存。

## 如何测试

```sh
cargo fmt --check && cargo test --locked && cargo clippy --locked --all-targets -- -D warnings  # 约 500 个单元测试
dist/WaLi-Skydive.app/Contents/MacOS/wali-skydive --smoke            # 打包自检
dist/WaLi-Skydive.app/Contents/MacOS/wali-skydive --check-ui-loop    # 计算器与 Chrome 焦点
dist/WaLi-Skydive.app/Contents/MacOS/wali-skydive --check-doubao <API Key>  # 豆包语音闭环
python3 scripts/acceptance.py    # 统一验收：20 条固定场景 → acceptance-report.json
```

其余专项检查（窗口绑定、视觉目标、浏览器来源、中文适配、数据流生命周期、朗读流式等）与完整命令清单见 [docs/](docs/)。

## 仓库结构

| 路径 | 内容 |
|---|---|
| `src/` | Rust 单进程：智能体循环、执行层、安全护栏、视觉通道、语音通道、AppKit 悬浮岛 UI |
| `docs/` | 23 篇设计、体验与各版本发布文档 |
| `scripts/` | `build.sh` 打包、`acceptance.py` 验收等脚本 |
| `resources/` | 图标、Info.plist 等资源 |

## 项目文档

| 文档 | 内容 |
|---|---|
| [docs/23-agent-runtime.md](docs/23-agent-runtime.md) | 智能体运行时：模块与验证边界 |
| [docs/22-skydive-performance-plan.md](docs/22-skydive-performance-plan.md) | 执行速度优化：分析与方案 |
| [docs/21-skydive-experience.md](docs/21-skydive-experience.md) | 体验改进记录、阶段计划与验收标准 |
| [docs/17-release-0.8.md](docs/17-release-0.8.md) | 0.8 发布说明 |
| [docs/](docs/) | 完整目录 |

## 许可证

本项目基于 [MIT License](LICENSE) 开源发布：可自由使用、复制、修改、合并与再分发，须保留版权声明与许可声明。软件按「现状」提供，不含任何担保。

## 免责声明

本项目为本地签名、未公证的实验版本，尚未证实达到官方 Skydive 性能；真实模型、第三方辅助功能、麦克风与 SCStream 性能需另行真机验收。请勿用于支付、发送、删除等敏感操作，由此产生的风险由使用者自行承担，商用请自行评估合规性。
