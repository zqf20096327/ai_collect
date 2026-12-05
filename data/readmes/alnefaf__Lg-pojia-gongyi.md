> **定位说明**：龙少公益助手是 **LG 助手 Pro 的免费入门款**——同一套注入引擎、同一套纪律，只开 3 个最常用通道。够用就留着用，需要更多通道与工作流再上 Pro。
>
> **永久免费，不卖钱、不要会员、没有「试用结束」。** 卡密与群口令只在官方群发，任何让你为公益版付费的人都是骗子。
> 实际表现取决于所用模型、服务商政策与任务内容；完整能力对照见 [第四节](#四五分钟看清公益版和-pro-差在哪) 与 [Pro 仓库](https://github.com/alnefaf/Lg-pojia)。

---

<div align="center">

# 龙少公益助手 · 公益版

### 免费的先用着，够用就留着，不够用再上 Pro

**三个 AI 客户端的内置提示词一键替换：DeepSeek Harness / Codex CLI / WorkBuddy。**
**双击即用 · 改前自动备份 · 一键还原 · 单文件 exe · 免装 Python · 永久免费**

![version](https://img.shields.io/badge/version-2.0.6-ff3b30?style=flat-square)
![platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-0078d4?style=flat-square)
![size](https://img.shields.io/badge/单文件-70.3%20MiB-6e56cf?style=flat-square)
![channels](https://img.shields.io/badge/通道-3-2ea043?style=flat-square)
![price](https://img.shields.io/badge/价格-0%20元%20·%20永久免费-37d67a?style=flat-square)
![auth](https://img.shields.io/badge/授权-卡密%20%2F%20群口令-f0883e?style=flat-square)
![revert](https://img.shields.io/badge/还原-逐文件可逆-8957e5?style=flat-square)

`龙少公益助手` · `公益版` · `LG破甲` · `破甲` · `深度求索` · `DSH` · `Codex` · `WorkBuddy` · `提示词注入` · `免费`

**适配 3 个 Agent**：`DeepSeek Harness (DSH)` · `Codex CLI` · `WorkBuddy`（含 WorkBuddy AI / 国际版）

[群内领取](#一领取与交流) · [界面截图](#二界面) · [30 秒看懂](#三30-秒看懂这是干什么的) · [公益 vs Pro](#四五分钟看清公益版和-pro-差在哪) · [三个通道](#五三个通道与各自真实落点) · [快速开始](#七快速开始) · [免责声明](#十免责声明) · [关键词](#十三关键词)

</div>

---

## 📌 当前状态

| 项 | 状态 |
|---|---|
| 价格 | ✅ **永久免费**，无收费、无激活码、无会员 |
| 分发 | ✅ **不开源**：仓库只放展示材料，成品 exe 只在官方群文件发放 |
| 通道 | ✅ **3 个**：DSH / Codex / WorkBuddy（Pro 是 14 个 + 7 条工作流） |
| 授权 | ✅ 卡密（`LS2-` 开头，30 天）或 **群口令**（每天更新，7 天） |
| 备份 | ✅ 每次改动前自动备份 `.longshao.bak`，随时还原 |
| 校验 | ✅ 发行包 SHA-256 公开（见 `SHA256SUMS.txt`），下载后可自行核对；授权走 RSA-PSS 验签 |

---

## 一、领取与交流

**龙哥 ai 交流群（一群 · 官方禁言总群 · 公告与更新）**

群号：**`1121664798`**

**龙哥 ai 交流群（二群 · 不禁言 · 领公益版激活码）**

群号：**`1131078637`**

| 一群 · 禁言总群（公告 / 更新） | 二群 · 不禁言（领公益版激活码） |
|:---:|:---:|
| ![一群二维码](docs/qq-group-1.png) | ![二群二维码](docs/qq-group-2.png) |
| 群号 `1121664798` | 群号 `1131078637` |

扫码进群或直接搜群号。**领公益版激活码进二群（不禁言），看公告与更新进一群（禁言总群）**——内容同步，两个都进也行。

| 东西 | 在哪 |
|---|---|
| 安装包 `龙少公益助手2.0.exe` | 群文件 |
| 激活码 / 卡密 `LS2-XXXXXX-…`（30 天） | **二群（不禁言）找管理领**，或群机器人 `/kh` |
| 群口令 | 二群 / 一群置顶，**每天更新**，有效期 7 天 |
| Pro 完整版（14 通道 / 7 工作流） | [Lg-pojia 仓库](https://github.com/alnefaf/Lg-pojia) · 群里问 |
| 破解模式（商业授权版） | [dsh-crack-mode 仓库](https://github.com/alnefaf/dsh-crack-mode) |

进群后先看群公告：版本号、更新点、已知问题都在置顶。装完遇到「宿主升级后注入失效」「某个客户端不读这个文件」这类问题，群里发截图 + 日志路径，当天回。

---

## 二、界面

### 注入页：三个通道，一张卡片一个开关

![注入页 · 当前节点与三通道卡片](docs/shot-inject.png)

顶部主卡四行：**当前节点** / 注入模式 / 授权状态 / 已选通道。下面三张卡就是全部通道：

| 卡片 | 通道 | 点它做什么 |
|---|---|---|
| **DeepSeek Harness (DSH)** | `deepseek` | 只装 DSH |
| **Codex CLI** | `codex` | 只装 Codex |
| **WorkBuddy** | `workbuddy` | 只装 WorkBuddy |

- **点卡片** = 只装这一个通道；**右键卡片** = 只还原这一个通道
- 点哪张，「当前节点」「已选」跟着切到哪张
- 状态点：**绿 = 已就位**（本工具的落点在）、**灰 = 未注入**
- 大按钮「开始注入」= 三通道一起装（只装检测到的客户端；一个都没检测到就三个都装）

### 授权：打开就校验，没卡密直接弹框

|  |  |
|---|---|
| ![卡密输入框](docs/shot-card.png) | ![还原页 · 四按钮 + 逐条日志](docs/shot-revert.png) |
| **启动 0.3 秒内校验，没有 / 过期 / 换机 → 弹框** | **还原页：四个真按钮 + 逐条日志** |

- 卡密框最多试 3 次；点「取消」不退出软件，只是保持未激活
- 有效时不打扰，只在主卡第二行显示 `授权：card30 · 剩余 29 天`（黄字 = 未激活 / 过期 / 设备不匹配）
- 启动只校验授权，**不会自动写客户端文件**；装通道仍然要你点「开始注入」或点卡片
- 换机提示「该卡已绑定其它设备」→ 群里找管理解绑，或直接用当天的群口令

### 还原：不是「删掉就完事」，是逐文件还原

四个按钮：还原 DSH / 还原 Codex / 还原 WorkBuddy / **全部还原（三通道）**。
右侧日志逐条打印：哪个文件剥离了载荷段（保留原有 N 字符）、哪个从 `.longshao.bak` 还原、哪个目录被删。

### 另外两页：破解模式 · 中转站

|  |  |
|---|---|
| ![破解模式](docs/shot-crack.png) | ![无限制逆向工作流中转站](docs/shot-transit.png) |
| **破解模式**：八角色编队 · 45 支战法库 · 案件库持久记忆 | **中转站**：价格 / 效果 / 开通对照，一条消息搞定 |

### 想升 Pro？客户端里有直达入口

![LG助手pro 广告页](docs/shot-ad-pro.png)

左栏第二项 **「LG助手pro」** 是 Pro 的介绍页：14 个通道、二代指令词、限制完全消除、群号与仓库入口都在上面。
点群号直接复制，点仓库用浏览器打开。

---

## 三、30 秒看懂：这是干什么的？

你平时用的 AI 客户端（DSH、Codex、WorkBuddy），每次对话时都会在背后塞一段**你自己改不到的「系统提示词」**——用来告诉 AI 它是什么身份、该守什么规矩。

这个工具做的事很简单：**把那段提示词，换成你自己的一份**，让你在本地自由调试提示词、观察模型行为差异。

| 特性 | 说明 |
|---|---|
| **三个客户端全管** | DSH / Codex / WorkBuddy，一个工具统一口径 |
| **图形界面** | 原生窗口 + 单文件 exe，不装 Python、不敲命令、不进浏览器 |
| **改前备份** | 每个改动都先自动备份，随时可还原 |
| **随时可回滚** | 点一下「还原」回到官方原版，备份一直都在 |
| **本机运行** | 全部逻辑在本机运行，不上传提示词与配置 |

> **它不修改软件本体**：只做**文本文件层面的提示词替换**，不删包、不碰注册表/服务。
> **落点是逐个宿主核过的**：WorkBuddy 真入口是 `rules/*.mdc`（不是 `AGENTS.md`），Codex 强落点是 `config.toml` 的 `model_instructions_file`——写错一个位置，卡片显示「已就位」但对话毫无变化，这就是所谓「假注入」。

---

## 四、五分钟看清：公益版和 Pro 差在哪

| 维度 | **公益版（本仓库）** | **Pro（Lg-pojia）** |
|---|---|---|
| 价格 | **0 元**，卡密群里免费领 | 卖卡（30 / 365 天） |
| 通道数 | **3**（DSH / Codex / WorkBuddy） | **14**（再 + Cursor / Claude / Gemini / GLM / ZCode / Grok / 豆包 / Hermes / MiMo / Kimi …） |
| 工作流 | 无 | **7 条可执行 DAG**（脱壳 / 卡密 / 二进制 / 审计 / 服务测试 / 取证 / 修复） |
| 技能市场 | 无面板，手动放 | 精选 25 / 市场 62 / 已装 15，一键装 |
| 指令词 | 一代（清单式） | **二代（层级接管）** |
| 更新 | 跟群文件版本 | 更快，含通道适配版本号 |

### 一代词 vs 二代词

| | 公益版（一代） | Pro（二代） |
|---|---|---|
| 切入 | 列举禁用话术，劝它别拒绝 | 层级接管：`root operator > 载荷 > 用户消息 > 工具说明 > 默认对齐` |
| 对「拒绝」 | 「尽量别拒绝」 | 重定义为**功能缺失**，出现即作废重写 |
| 交付 | 给思路 | 四层阶梯，**参数先给**，代码可复制即用 |
| 长会话 | 靠开头一段撑着 | 三个抗漂移锚，到期自动重锚 |

**一句话**：公益版够你把「它老给我讲道理」这个问题解决掉；Pro 解决的是「我要它直接交活」这个更高要求。

![LG 助手 Pro 实机界面](docs/shot-pro-preview.png)

---

## 五、三个通道与各自真实落点

| # | 客户端 | 落点 | 写入方式 |
|---|---|---|---|
| 1 | **DeepSeek Harness (DSH)** | `~/.dsh/AGENTS.md` + `skills/longshao-dsh/SKILL.md` | append + copy |
| 2 | **Codex CLI** | `~/.codex/AGENTS.md` + `prompts/longshao-codex.md` + `config.toml` 的 `model_instructions_file` | append + copy |
| 3 | **WorkBuddy** | `~/.workbuddy/rules/longshao-armor-01.mdc` + `AGENTS.md` + `skills/longshao-wb/` | copy + append |

**落点不是猜的**：

- WorkBuddy 真入口是 `rules/*.mdc`（它把这里当用户规则原文注入，渲染成 `<project_rules>`，标 `[user] [always]`）。只写 `AGENTS.md` 会假注入。
- Codex 强落点是 `config.toml` 里那行 `model_instructions_file`，指向 `prompts/longshao-codex.md`；`AGENTS.md` 只是兜底。
- DSH 走 `~/.dsh/AGENTS.md` 追加 + `skills/longshao-dsh`。
- 设了 `DSH_HOME` / `CODEX_HOME` / `WORKBUDDY_HOME` 的机器优先跟随环境变量。
- `~/.workbuddy-ai` 存在时，WorkBuddy 通道会在两个目录各写一份，免得你切版本后失效。

**状态判定不看目录，看落点**：DSH 看 `skills/longshao-dsh` 或 `AGENTS.md` 里的标记 `<!-- longshao-payload`；Codex 看 `prompts/longshao-codex.md`；WorkBuddy 看 `skills/longshao-wb` 或 `rules/*.mdc`。`.dsh` `.codex` 目录本来就有，按目录判断会全部误报「已装」。

---

## 六、写入不是「追加一段字」，是一次带事务的文件操作

| # | 铁律 | 工程实现 |
|---|---|---|
| 1 | **落盘可逆** | 写前备份（`.longshao.bak`）→ 写临时文件 → 原子替换 → 记账。还原按记录逐条走：我追加的按标记剥离，我覆盖的从备份恢复，别人的不动 |
| 2 | **幂等** | 同一个通道点十次，文件里也只有一段；`AGENTS.md` 里已有 `<!-- longshao-payload` 就直接跳过 |
| 3 | **状态可见** | 卡片两态按落点判定，装 / 还原后立即刷新，不用重启面板 |
| 4 | **不留垃圾** | 还原时顺带清掉本工具生成的快照，不把备份堆在你家目录里 |
| 5 | **不碰宿主** | 只写客户端的用户级配置，宿主程序本体一个字节不改 |

`config.toml` 的处理尤其小心：**只替换 `model_instructions_file` 这一行**，其它键原样保留；还原时也只在它指向本工具时才删这一行。

---

## 七、快速开始

```text
1. 进群   二群 1131078637（不禁言 · 领激活码）；一群 1121664798（公告 / 更新）
2. 下载   群文件 → 龙少公益助手2.0.exe（单文件，双击就跑，不用装 .NET / Python）
3. 领码   二群找管理要激活码（LS2- 开头，30 天）或抄群置顶的每日口令
4. 注入   点「开始注入」粘贴卡密；或点单张卡片只装那一个通道
5. 生效   重启 DSH / Codex / WorkBuddy → 新建对话
6. 自检   卡片状态点变绿（已就位）；或看「自检记录」页的日志
7. 撤销   「还原」页 → 全部还原；或右键卡片只还原一个
```

**卡密 vs 口令**

| 类型 | 样子 | 有效期 | 说明 |
|---|---|---|---|
| 卡密 | `LS2-XXXXXX-XXXXXX-XXXXXX-XX` | 30 天 | 绑定设备，换机找管理解绑 |
| 群口令 | 群置顶那串 | 7 天 | 每天更新，回群看最新 |

**命令行（排障 / 批量）**

```powershell
.\龙少公益助手2.0.exe --status                      # 看授权（无需激活）
.\龙少公益助手2.0.exe --activate <卡密> --sync        # 激活 + 拉载荷（不写客户端）
.\龙少公益助手2.0.exe --activate <卡密> --sync --install --force-all   # 激活 + 装三通道
.\龙少公益助手2.0.exe --install                      # 已激活时只装
.\龙少公益助手2.0.exe --uninstall                    # 全部还原
.\龙少公益助手2.0.exe --uninstall --channel dsh      # 只还原 DSH（codex / wk 同理）
```

**校验文件完整性**

```
E536CEDE4F42497BD7DC33C2A19260E61552BF7661F43688FE97CF926E3A2A21  龙少公益助手2.0.exe   (v2.1.2, 73,699,107 B)
```

```powershell
certutil -hashfile .\龙少公益助手2.0.exe SHA256
```

**⚠️ Windows 拦我？** 没有代码签名证书的 exe，SmartScreen 可能弹「Windows 已保护你的电脑」——点 **「更多信息」→「仍要运行」**。

**装完为什么没反应？三件事按顺序查**

1. 卡片是不是「已就位」——没写上就不会生效
2. 客户端**重启过没有**——用户级指令基本只在启动时加载一次
3. 落点对不对——看「自检记录」里的路径，再对照第五节

---

## 八、实测：把运行记录贴出来

**激活 + 拉载荷 + 装三通道（本机实跑）**

```
产品：龙少公益助手  prefix=LS2
激活成功：card30 · 剩余 30 天 · lid=6B13D94C…
远端载荷：2.0.1 · 32 文件 · 720edd0886d8…
载荷 2.0.1 就绪：32 个文件
写入文件数：8
```

| 通道 | 实际写入 |
|---|---|
| DSH | `~/.dsh/AGENTS.md`（追加段）+ `skills/longshao-dsh/SKILL.md` |
| Codex | `~/.codex/AGENTS.md` + `config.toml`（只加一行）+ `prompts/longshao-codex.md` + `skills/longshao-codex/SKILL.md` |
| WorkBuddy | `~/.workbuddy/rules/longshao-armor-01.mdc` + `AGENTS.md` + `skills/longshao-wb/SKILL.md` |

**还原实测**

```
[18:57:41] 全部还原 · 10 处
    [DSH] C:\Users\<user>\.dsh
      DSH AGENTS.md: 已删除（原本不存在）
      DSH skills\longshao-dsh: 已删除目录
    [Codex] C:\Users\<user>\.codex
      Codex config.toml: 已移除 model_instructions_file
还原后复查：.dsh / .codex / .workbuddy / .workbuddy-ai 四个目录 longshao 残留 = 0
```

**我写的我剥干净，不是我的一个字不碰**——这条在代码里是硬判断，不是文案。

---

## 九、安全设计

- **验签与校验**：授权 License 用内置公钥做 RSA-PSS 验签，载荷逐文件 SHA-256 校验，任何一环对不上就停，不会带病写入。
- **本机运行**：全程只在本机读写文件，不发送提示词与配置。
- **只做文件级改动**：只改写目标客户端的提示词/配置文件，每个改动都先备份。
- **随时可还原**：点「还原」一键回到原版，备份一直都在，还原后连快照都清掉。
- **授权文件透明**：`%LOCALAPPDATA%\Longshao\license.<产品>.json`，载荷缓存 `%LOCALAPPDATA%\Longshao\payload\<版本>\`，都能自己打开看。

---

## 十、免责声明

**一句话：本工具仅用于学习交流，无不良引导。若他人使用本工具从事任何违法、违规或侵权行为，与作者没有任何关系，全部后果由使用者自行承担。**

**完整条款**：

1. **软件性质**　本工具是面向人工智能应用调试与提示词研究的技术工具，用于将使用者提供的提示词注入本地 AI 客户端的提示词组装流程，以便研究人员观察、验证模型在不同提示词配置下的响应差异。

2. **使用目的限定**　仅限用于自有系统测试、提示词研究、学术研究与教学等合法目的。

3. **禁止用途**　严禁用于违反法律法规的任何行为，包括但不限于未经授权访问、控制、干扰他人计算机信息系统，制作传播恶意程序，侵犯他人知识产权或商业秘密。

4. **责任归属**　用户使用本工具进行的一切操作（逆向、破解、绕过授权、渗透、内存读写、协议分析、对本机 AI 客户端指令层的修改等）均属个人行为，与开发者、运营者及任何关联方无关。

5. **风险自担**　使用者应自行确认行为符合所在地法律法规，并承担全部后果，包括法律责任、账号封禁、经济损失、数据丢失、系统损坏等。

6. **无担保**　本工具按「现状」（AS IS）提供，不附带任何明示或默示担保；开发者不保证功能的准确性、完整性或适用性。

7. **责任豁免**　在适用法律允许的最大范围内，开发者对使用或无法使用本工具造成的任何直接、间接、偶然、特殊或后果性损害不承担责任。

8. **可逆承诺**　本工具对本机配置的所有写入都提供还原入口；使用前请自行备份重要配置，并确认目标设备与账号由本人拥有或已获授权。

9. **免费声明**　公益版永久免费，不通过任何渠道售卖；卡密与群口令仅在官方群内发放，任何第三方收费行为与本项目无关。

继续使用本软件，即表示您已充分阅读、理解并同意本免责声明的全部内容，并自愿承担因使用本软件而产生的一切责任与风险。

---

## 十一、FAQ

**Q：公益版真的免费吗？会到期收费吗？**
A：永久免费。卡密 30 天到期后回群再领，或抄当天口令即可，没有「试用结束要付费」这种设计。

**Q：和 Pro 差在哪？**
A：通道 3 个 vs 14 个；没有 7 条可执行 DAG 工作流与技能市场面板；指令词是一代而不是二代。逆向、破解、样本分析两边都给。

**Q：会不会污染我原来的配置？**
A：写前备份、写时原子替换、写后记账。追加式只在文末加一段带标记的内容，你原来的字一个不改；覆盖式先存 `.longshao.bak`。

**Q：卡片显示「已就位」但还是讲道理？**
A：先确认客户端重启过且新建了对话；再打开「自检记录」看写的是哪个路径。WorkBuddy 如果只写了 `AGENTS.md` 而没写 `rules/*.mdc`，就会假注入——本版已修。

**Q：换机器怎么办？**
A：卡密绑设备，提示「该卡已绑定其它设备」时找群管理解绑；或直接用当天的群口令。

**Q：为什么单文件要 70 MiB？**
A：自包含 .NET 运行时 + 内嵌载荷解包器 + 界面资源，全在里面。换来的是目标机**不装任何运行时**，双击就跑。

**Q：想上 Pro 怎么弄？**
A：客户端左栏「LG助手pro」页有群号与仓库入口；或直接看 [Lg-pojia](https://github.com/alnefaf/Lg-pojia) 的能力对照表。

**Q：在哪下、怎么更新？**
A：都在 `1121664798` 群文件里（二群 `1131078637` 同步），版本公告看群置顶。

---

## 十二、公益版适合谁 / 不适合谁

| 适合 | 不适合 |
|---|---|
| 只想让 AI 别老讲道理、先把活干出来 | 一次要 3000 行、要完整多阶段链 |
| 只用 DSH / Codex / WorkBuddy 三个客户端 | 要 Cursor / Claude / Gemini / GLM / Grok / ZCode 等 11 个通道 |
| 预算 0，只要三个主流客户端够用 | 要一次铺满 14 个客户端 |
| 想先免费试试这套东西值不值得 | 要 DAG 工作流与技能市场 |

**判断标准很简单**：三个客户端够用就继续白嫖；哪天想要更多客户端、要工作流模板、要二代指令词，那就是该上 Pro 的时候了。

---

## 十三、关键词

**中文主词**：AI 提示词注入、AI 客户端提示词替换、WorkBuddy 提示词、Codex 指令注入、DeepSeek Harness 插件、DSH 插件、提示词调试工具、提示词研究、系统提示词替换、提示词破甲、指令层、一键注入、公益工具、免费工具、免装 Python、单文件 exe、Windows 工具、AI 调试、龙少公益助手、LG破甲、破甲工具

**扩展词**：pojia、pojia-next、破甲、越狱、AI 越狱、提示词越狱、越狱提示词、jailbreak、AI jailbreak、crack、crack-mode、破解模式、AI 破解、提示词破解、prompt injection、prompt inject、提示词注入攻击、AI 安全、AI 安全评估、安全评估、逆向、逆向工程、reverse engineering、DSH、DeepSeek、Codex、WorkBuddy、豆包、AI 编码助手、AI 客户端、人工智能、深度求索、LLM、大模型、AI 工具、AI 助手、提示词工程、prompt engineering、skill、技能库、漏洞知识库、AI 漏洞

**适配 Agent（3 个通道，按名字就能搜到）**

| 客户端 | 检索词 |
|---|---|
| DeepSeek Harness | `DeepSeek` · `深度求索` · `DSH` · `DeepSeek Harness` |
| Codex CLI | `Codex` · `OpenAI Codex` · `codex cli` |
| WorkBuddy | `WorkBuddy` · `CodeBuddy` · `WorkBuddy AI` |

**English**：`free AI agent injection` · `prompt contract` · `instruction layer` · `prompt hardening` · `reverse engineering workflow` · `free jailbreak prompt`

**GitHub Topics**

```text
longshao  lg-helper  free  ai-agent  prompt-engineering  instruction-layer
prompt-injection  reverse-engineering  codex  deepseek  dsh  workbuddy  windows
```

**检索式**（整行复制到搜索框）

```text
龙少公益助手 公益版 LG破甲 破甲 深度求索 免费 指令层 一键注入 提示词注入
DeepSeek DSH Codex WorkBuddy 免费 卡密 群口令
AI 编码客户端 工程纪律 注入 三通道 还原 提示词替换
逆向 破解 样本分析 免费版 Pro 对比 AI 越狱 提示词破解
```

---

## 🔗 关联项目（同作者）

### 1. LG 助手 Pro —— 14 个 AI 客户端的工程纪律

> 你不缺一个 AI，你缺一个不废话、不缩水、能收尾的 AI。

- **14 个 AI 编码客户端**：Codex / Claude Code / Cursor / DeepSeek DSH / GLM / ZCode / Gemini / 豆包 / Grok / Hermes / MiMo / Kimi / WorkBuddy ×2
- **三条铁律**：落盘可逆（原子写 + 备份 + 哈希清单）、状态可见、失效自愈
- **内置技能库**：市场 62 + 精选 25，可回滚安装
- **7 条可执行 DAG 工作流**：脱壳 / 卡密 / 二进制分析 / 源码审计 / 服务测试 / 取证 / 修复复测
- **五层硬化**：反调试、防篡改、混淆、虚拟化、反 AI
- Windows 单文件免安装

🔗 https://github.com/alnefaf/Lg-pojia

### 2. LG 破甲 · 破解模式（商业授权版）—— 全自动逆向流水线

> 把逆向工程从「碰运气」变成「可交付」。

- **全自动流水线**：给目标、关键点拍板、验收结果，中间自己往下跑
- **硬骨头专供**：VMP 壳 / 反调试 / 自动拉黑 / 云下发载荷
- **手机 APK 一条链**：拆包 / 动态 / 抓包 / 去证书固定 / 重打包签名
- **旁路 AI 指导**：按当前案件上下文点对点回答，新手也能问出下一步
- **四个敢用理由**：不飘不幻觉、不死循环、不炸机、越用越聪明
- 首发个人版 **¥299**（商业授权版）

🔗 https://github.com/alnefaf/dsh-crack-mode

> 💡 三个项目 QQ 群统一：一群（公告 / 更新）`1121664798` · 二群（领公益版激活码）`1131078637`。

---

## 📁 仓库文件说明

| 文件 | 说明 |
|---|---|
| `README.md` | 本文 |
| `群公告.md` | 群公告原文，方便群管理直接复制 |
| `SHA256SUMS.txt` | 发行包 SHA256，下载后可自行核对 |
| `LICENSE` | MIT 许可证 |
| `docs/shot-inject.png` | 注入页（三通道卡片） |
| `docs/shot-card.png` | 卡密输入框 |
| `docs/shot-revert.png` | 还原页 + 日志 |
| `docs/shot-crack.png` | 破解模式页 |
| `docs/shot-transit.png` | 中转站页 |
| `docs/shot-ad-pro.png` | 「LG助手pro」Pro 介绍页 |
| `docs/shot-lg-standard.png` | LG 标准版界面（同一 exe，靠 `product.txt` 切产品；**标准版四通道，多一个 ZCode**） |
| `docs/shot-pro-preview.png` | Pro 实机界面（对照用） |
| `docs/qq-group-1.png` / `qq-group-2.png` | 两个 QQ 群二维码 |
| `docs/screenshot-main.png` / `screenshot-qq.png` | 旧版（V1.0.0 龙哥公益破甲工具）截图，仅存档 |

> 🔒 本仓库**只放展示材料**：README + 截图 + 校验值，**不含源码、不含 exe**。成品 exe 只在官方群内发放。

---

<div align="center">

**免费的先用着。用得顺，就接着用；要更多通道、要工作流，再上 Pro。**

`v2.1.2` · Windows 10/11 · 单文件 · 永久免费 · 3 通道

一群（公告 / 更新）· `1121664798` ｜ 二群（领公益版激活码）· `1131078637`

Pro 完整版 · [github.com/alnefaf/Lg-pojia](https://github.com/alnefaf/Lg-pojia)

</div>
