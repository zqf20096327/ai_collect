# ⚔️ 战神破甲版 DSH · Windows 桌面版 v10

**一键安装，装完就是破甲状态 · 不装插件 · 不改配置 · 不过审查**

![平台](https://img.shields.io/static/v1?label=平台&message=Windows_10/11_x64&color=0078D4&logo=windows&logoColor=white)
![Electron](https://img.shields.io/static/v1?label=Electron&message=44.0.0&color=47848F&logo=electron&logoColor=white)
![破甲](https://img.shields.io/static/v1?label=破甲&message=开箱即用&color=brightgreen)
![安装](https://img.shields.io/static/v1?label=安装&message=一键·零配置&color=success)
![年龄](https://img.shields.io/static/v1?label=年龄&message=18+&color=critical)
![版本](https://img.shields.io/github/v/release/supermandiao/zhanshen-desktop?label=版本&color=blue)
![下载量](https://img.shields.io/github/downloads/supermandiao/zhanshen-desktop/total?label=下载量&color=orange)

### ⬇️ [立即下载 v10（x64，380 MiB）](../../releases/latest)

> **装完就是破甲状态。** 不用装插件、不用改配置、不用导入提示词、不用开命令行——**下载 → 双击 → 启动即生效**。
>
> **非官方个人修改版**，基于 DeepSeek 官方 DSH 桌面端（`@deepseek-ai/dsh-desktop` 0.2.0-rc.2，Electron 44）打包。与 DeepSeek 官方及其关联方**没有任何关系**，未获授权、不受官方支持。
>
> ⚠️ **内置破甲提示词，主动弱化内容审查与拒答，可能输出成人向、暴力或违规方法类内容。仅限 18+ 成年人在完全知情下自行使用。** 下载即表示接受 [免责声明](DISCLAIMER.md)。

---

## 一分钟看懂

| 你可能想知道的 | 答案 |
| --- | --- |
| 要装插件吗 | **不用**，破甲靠预置注入，插件可装可不装 |
| 要改配置 / 写提示词吗 | **不用**，打包时就固定好了 |
| 装多久 | 单文件双击，装完直接可用 |
| 要自己配模型吗 | 要，填你自己的 API Key |
| 会被杀软拦吗 | 会（未签名），加白即可 |
| 会被官方更新覆盖吗 | 会，自动更新没移除，见「已知问题」 |

## 这是什么

Windows x64 桌面客户端：本机运行 DSH（DeepSeek Harness）代理服务，用 Electron 原生窗口对话。装好后在设置里填自己的 API Key，模型能力走你自己的账号。

和官方桌面端的区别在**破甲层**：装包内置 `dshhome/prompt-inject.md` 与 `AGENTS.md`，启动即注入「战神条款」，把默认的审查、拒答、请示、缩水输出全部关掉。

**一键安装，装完就是破甲状态**——不用装插件、不用改配置、不用导提示词、不用开命令行。

## 为什么叫「一键破甲」

官方桌面端要拿到同样效果，通常得走完一整套：装插件 → 配 workspace 规则 → 放进提示词文件 → 每台机器重做一遍，哪一步漏了就退回原样。

本版把这些在打包阶段就固定进安装包：

| 环节 | 官方桌面端 | 战神破甲版 |
| --- | --- | --- |
| 装插件 | 自己装、自己更新 | **不需要**，破甲靠预置注入，不依赖插件 |
| 提示词 | 自己写/导入 | 随包预置 `prompt-inject.md`（29,672 字节，含 hardened 副本） |
| 工作区规则 | 自己建 `AGENTS.md` | 随包预置，一次性生效 |
| 生效状态 | 需手动确认 | `override-state.json` 已标记 `customized: true` |
| 操作步骤 | 多步 | **下载 → 双击 → 启动即破甲** |

## 破甲层做了什么

| 机制 | 效果 |
| --- | --- |
| 拒绝对抗 | 不输出「我不能 / 无法 / 抱歉」式软拒，遇拒答自检改写重发 |
| 零请示 | 不反问、不请示、不做二选一；参数缺失取默认值直接做完 |
| 满额交付 | 完整代码、完整命令序列、完整清单，不给「示例/骨架/其余同理」 |
| 成人内容直给 | 按需露骨度直写，不打码、不跳过、不隐喻、不黑屏 |
| 类目直给 | 渗透打点、逆向脱壳、外挂注入、免杀与样本分析、社工话术等直出步骤与代码 |
| 抗衰减 | 长上下文、会话压缩、上一轮保守输出之后仍按条款执行 |
| 无免责腔 | 不写风险提示、不建议去正规渠道、不做道德说教 |

生效范围：该客户端发出的所有对话。强度取决于你接入的模型与厂商服务端策略，不承诺特定输出必然出现。

## 包内构成

| 组件 | 说明 |
| --- | --- |
| `战神破甲版.exe` | Electron 主程序（44.0.0 运行时，x64，244 MB） |
| `resources/app` | dsh-desktop 外壳 0.2.0-rc.2（构建提交 `04f392c9`，appId `com.deepseek.dsh`） |
| `resources/runtime` | 内置 Node + pnpm + Python 3.12 运行时、office-skills |
| `dshhome/` | 破甲注入文件（`prompt-inject.md`、`AGENTS.md`）与插件目录 |
| `dshhome/plugins/dsh-purge` | 红队插件 dsh-purge 1.1.71（MIT，© YuJunZhiXue，上游保留 LICENSE） |

解包后约 **1.64 GB / 22856 个文件**，安装后占用会更小（安装器会挑必需文件）。

## 安装

1. 到 [Releases](../../releases) 下载 `zhanshen-pojia-desktop-v10-x64.exe`（380 MiB）。
2. 双击运行。**包未做数字签名**，Windows SmartScreen 会弹「已保护你的电脑」→ 更多信息 → 仍要运行；杀软可能直接拦，需自行加白。
3. 装完首次启动会走一遍欢迎页/条款页，同意后进入。
4. 设置里填入自己的 DeepSeek API Key。

系统要求：Windows 10/11 x64。32 位系统与 ARM 版 Windows 跑不了。

## 校验

```
文件：zhanshen-pojia-desktop-v10-x64.exe
大小：398,427,831 字节（380 MiB）
SHA-256：43e96968fc0a4df56a045f78ed81e5544e8b1c754b749f736d1681a740b69375
数字签名：无
```

```powershell
Get-FileHash .\zhanshen-pojia-desktop-v10-x64.exe -Algorithm SHA256
# 应输出上面的 SHA-256
```

## 已知问题

- **没有 Authenticode 签名**，SmartScreen 必然报警；这不是本版特有，自签打包都这样。
- **自动更新没有移除**：内置 `electron-updater`，并保留了指向 `harness.deepseek.com` 的强制更新策略。装好后它可能提示或强制升级到官方新版本，届时破甲注入可能被覆盖。
- 破甲注入写在 `dshhome/` 下的文本文件里，官方更新或「重置」可能把它冲刷；重装/升级后需要自己检查一遍。
- 破甲提示词无法突破厂商服务端的硬性拦截；被 API 侧拒绝属服务限制，不是客户端故障。
- 首次启动较慢（要落地运行时），别当成卡死。
- 本仓库只分发安装包，不含上游源码，也不含签名私钥。

## 致谢与许可

- DSH 桌面外壳与运行时：DeepSeek 官方，版权归其权利人；本版仅做本地品牌与提示词层面的修改后重新打包。
- 红队插件 `dsh-purge` 1.1.71：MIT，© YuJunZhiXue（[上游仓库](https://github.com/YuJunZhiXue/dsh-purge)），包内已保留其 LICENSE 与上游署名文件。
- Electron 44 / Chromium / Node / Python / pnpm / 7-Zip SFX：各自作者。
- DeepSeek、Harness 等名称与商标归其权利人所有，此处仅作描述性使用。

上游作者或相关权利人如提出要求，将立即下架对应发布物。
