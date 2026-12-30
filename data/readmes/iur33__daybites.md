<p align="center">
  <img src="public/icon-192.png" width="80" alt="食迹图标">
</p>

<h1 align="center">食迹 · DayBites</h1>

<p align="center">用中文对话记餐，随时补充份量，确认后再入账。</p>

<p align="center">
  <a href="https://daybites.rzhou.dpdns.org/">在线版（申请注册）</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#一条消息如何变成账本记录">系统架构</a> ·
  <a href="android/README.md">Android</a> ·
  <a href="LICENSE">MIT</a>
</p>

食迹是一个支持文字、照片和语音的开源饮食记录 Agent。你可以拍下餐前和餐后的盘子，补一句「米饭只吃了一半」，核对食物、份量和营养估算，再把这顿饭记进账本。网页和 Android 客户端连接同一服务时共享账号和账本。

![食迹操作指南，涵盖记餐、补记、确认、查账、食品库和用量](public/guides/features.png)

## 已经记错了，怎么改？

假设午餐已经记了一碗 400 克的面。连续更正两次，账本只需要改一次。

| 你说或做的事 | 食迹显示的结果 | 账本里的份量 |
| --- | --- | --- |
| 「刚才那碗面剩了 100 克」 | 预览 400 − 100 = 300 克 | 400 克 |
| 「看错了，只剩 80 克」 | 从原记录重算为 320 克，上一版预览失效 | 400 克 |
| 确认最新预览 | 核对原记录，保存修改并返回回执 | **320 克** |

用日常说法也可以更正。比如「能不能把午餐的面调到 280 克？」会尝试给出预览，「如果调到 280 克，热量差多少？」只做试算。

如果当天有两碗同名的面，先选要改的那一碗。中途可以问「今天吃了多少？」，再回复「后面那份」。已经说过的目标份量会随追问保留。若另一台设备已修改这笔记录，确认时要重新核对。[查看多轮更正示例和判断规则](docs/refactor/ROUTING.md)

<details>
<summary><strong>更多用法 · 拍照、语音、合餐分摊、跨日补记和食品库</strong></summary>

| 场景 | 操作和结果 |
| --- | --- |
| 拍照记餐 | 一次最多添加 3 张照片，发送前可以裁剪。可组合餐前、餐后照片和文字说明，核对实际吃下的份量。 |
| 语音输入 | 最长录制 60 秒，转写后可以编辑，再由用户发送。需要配置语音服务。 |
| 多人合餐 | 按账单分项估算，补充“我吃了 15% 到 20%”时复用整单估值。结果是估计值。 |
| 补记与更正 | 可以补记昨天的午餐、修改草稿或预览已入账记录的变化。同名菜品可按餐次或序号区分。 |
| 查账与目标 | 按日期查看每餐明细和六项营养，查看热量与蛋白质目标进度，追问营养来源。 |
| 食品库与习惯 | 导入包装营养表，确认常用份量换算、固定做法或饮食习惯。 |

### 食品库与个人记忆

- **营养库**支持上传包装营养表或粘贴文字。对话里识别到可用的营养标签或官网标准份，会单独询问是否入库。拒绝不影响本次记餐。比如一袋 120 克、共 6 块，下次输入食品名和「两块」就能按 40 克换算。
- **菜名词表**在草稿中选择仅记本餐、加入词表或加入并固定做法。固定后可按每 100 克参考值复用。
- **饮食习惯**由你确认后记住。某一餐吃法不同，可以直接在对话里说明。

</details>

## 申请注册与名单管理

官方站和自建站的账号、登录码与账本相互独立。自建站默认关闭申请，可用服务器本地命令创建账号。

1. 在开放审批的站点登录页选择 **申请注册**，填昵称和简短说明。请勿提交敏感信息。
2. 提交后立即保存随机生成的登录码。它只展示一次，管理员也看不到明文。审批期间可用它查询进度，批准后用同一个码登录。原邀请码继续有效。
3. 管理员登录后进入 **我的 → 注册审批与成员名单**。可修改批准昵称、通过或拒绝申请，也可按原名或当前昵称搜索成员、改显示昵称、停用或恢复账号。停用会注销服务端会话并保留账本。管理员账号不在可编辑名单中。

### 自建站与旧版本升级

在下方快速开始的 Python 环境中，从 `backend/` 目录执行管理员命令。新站只需初始化一次，保存终端返回的登录码。管理员权限绑定到账号的固定标识，改昵称不会改变权限。默认每天 20 次识别，初始化时可用 `--limit` 指定 1 至 100 次，或 `--unlimited` 取消上限。

```sh
.venv/bin/python -m daybites.web.admin init admin
.venv/bin/python -m daybites.web.admin status
```

**已有站点升级**时先暂停写入，备份数据目录、配置与密钥。原管理员名为「本人」的旧站在启动新版本前执行下面两条命令，核对返回的管理员与预期相符。重复迁移会保留已有绑定。没有旧管理员时用 `set-admin` 指定已有账号的原始名称。该命令也会转交已有管理权限，旧管理员将失去权限。旧版本按名称授权，转交后不可直接降级。

```sh
.venv/bin/python -m daybites.web.admin migrate-legacy
.venv/bin/python -m daybites.web.admin status
```

后端启动时读取以下变量，修改后重启。**原本开放申请的站点升级时请显式设置** `DAYBITES_REGISTRATION_MODE=approval`。

| 后端配置 | 行为 |
| --- | --- |
| `DAYBITES_REGISTRATION_MODE=closed`（默认） | 关闭新申请，保留登录、待审申请和成员管理 |
| `DAYBITES_REGISTRATION_MODE=approval` | 有有效管理员时接受新申请。管理员缺失或停用时暂停收件 |
| `DAYBITES_OFFICIAL_URL=off` | 隐藏关闭申请时的官方站链接。也可以设置 HTTPS 地址 |

网页不能创建管理员。自建站使用下方本地入口，不需要官方邀请码或生产账号同步。详见[管理命令](backend/README.md#注册与审批)。

## 快速开始

以下命令适用于 macOS 和 Linux。根据你想体验的功能，选择做到哪一步。

| 想体验什么 | 所需环境 | 需要 API 密钥吗？ |
| --- | --- | --- |
| ① 在终端回放一次改餐 | Python 3.12 | 不需要，示例已包含模型响应 |
| ② 在浏览器登录、查看本地账本 | 再安装 Node.js 24 和 pnpm 11.25.0 | 不需要，本地邀请码由你自己生成 |
| ③ 自由对话、照片识别和语音转写 | 在后端配置服务商 | 需要，调用可能产生费用 |

### 1. 离线回放一条更正

```sh
git clone https://github.com/iur33/daybites.git
cd daybites/backend
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements-dev.lock
.venv/bin/python -m daybites < examples/rice.json
```

示例使用预设的模型响应，把 120 克米饭改成 100 克。输出应包含 `"action":"update"` 和 `"kcal":116.0`。这一步验证草稿更新逻辑，不会发起模型请求。

### 2. 启动本地 V2 服务

**终端 A** 继续在 `backend/` 目录执行。首次创建账号时把终端打印的邀请码保存在安全位置。它可重复登录，重启服务时跳过第一行。

```sh
.venv/bin/python -m daybites.web.storage demo
DAYBITES_PUBLIC_ORIGIN=http://127.0.0.1:3000 .venv/bin/python -m uvicorn local_v2:create_local_app --factory --host 127.0.0.1 --port 8199
```

**终端 B** 在仓库根目录执行。

```sh
pnpm install --frozen-lockfile
DAYBITES_CHAT=1 pnpm dev --webpack
```

打开 [本地首页](http://127.0.0.1:3000)，用刚才的邀请码登录。本地账号与在线版相互独立，账本保存在 `backend/.lab/`。

<details>
<summary>登录返回 403，或想更改端口？</summary>

- 浏览器地址要与后端的 `DAYBITES_PUBLIC_ORIGIN` 完全一致。`localhost` 和 `127.0.0.1` 属于不同来源。更换域名或前端端口后，同步修改此变量并重启后端。
- Next.js 会把 `/api` 请求转发到本机的 8199 端口。更换后端端口时，给前端设置相同的 `DAYBITES_API_PORT`。

</details>

### 3. 按需开启真实识别

默认关闭外部调用，网页不会自动使用回放数据。自由对话和照片识别需要在 **Python 服务进程** 中设置以下环境变量并重启。请勿把密钥放入前端、示例文件或 Git。

| 变量 | 用途 |
| --- | --- |
| `DAYBITES_PY_LIVE` | 设为 `1` 允许调用外部服务，可能产生费用 |
| `DAYBITES_PY_MODEL` | Paratera 上有访问权限的模型标识，照片识别需要视觉能力 |
| `DAYBITES_PY_KEY` | Paratera API 密钥，当前[适配器](backend/daybites/model.py)使用固定服务地址 |
| `DAYBITES_TENCENT_SECRET_ID` 和 `DAYBITES_TENCENT_SECRET_KEY` | 可选，优先使用腾讯云语音识别，未配置时走 Paratera 的 GLM 转写 |

本地入口读取 [V2 示例](backend/examples/local-v2.json)，启用查询、记餐、保存和修改。示例使用[新版对话策略](docs/refactor/ROUTING.md)，包括同名菜选择、插问和连续改口。需要对照旧接口时，将启动命令中的 `local_v2:create_local_app` 换成 `daybites.web.app:create_app`。开发服务仅供本机使用。生产部署需要独立账号、HTTPS、可信来源配置和数据库备份，仓库中的 Windows 脚本依赖特定目录结构。

## 一条消息如何变成账本记录

Next.js 提供网页和同源 API 转发。FastAPI 负责组装上下文、调用模型和校验结果。模型可以提出改动，服务端负责检查用户确认的是哪一版、原记录是否仍然有效。

```mermaid
flowchart TD
    A["网页 / Android"] --> B["FastAPI · 识别账号与目标日期"]
    B --> C["组装当天对话、草稿和目标日账本"]
    C --> D["快捷处理或模型与工具 · 理解请求、核对份量"]
    D --> E{"需要写账吗？"}
    E -->|否| F["直接回答或追问缺项"]
    E -->|是| G["展示草稿或修改预览"]
    G -->|继续更正| C
    G -->|用户确认| H["复核版本与原记录"]
    H -->|已变化| G
    H -->|一致| I[("SQLite · 保存账本和回执")]
```

| 想了解的问题 | 从哪里读起 |
| --- | --- |
| 今天补记昨天的午餐，模型会看到哪天的账本？ | [上下文组装](backend/daybites/context.py) 分开处理对话日期与目标日期，每轮重新读取已入账记录。 |
| 每轮都会重发照片吗？ | [历史照片查询](backend/daybites/infrastructure/photo_lookup.py) 优先使用解析文字，需要时再检查原图的归属和有效期。 |
| 模型可以调用哪些工具？ | [路由策略](backend/daybites/agent/routing.py) 区分查询、改账预览和新增草稿。[工具循环](backend/daybites/agent/tool_loop.py) 处理调用和重试，提交由用户确认。 |
| 确认后断网，重试会重复记账吗？ | [任务内核](backend/agent_core/runtime.py) 管理提案版本与回执。同一确认请求重试时可查回已有结果。 |

[交互架构图](docs/refactor/architecture.html) 可下载后用浏览器离线打开。想跟踪一次改账的完整过程，参阅 [V2 源码导读](docs/refactor/IMPLEMENTATION.md)。

## 数据与隐私

- 启用识别后，本轮图文以及必要的对话、草稿、习惯、账本和食品库信息可能发送给模型服务。语音转写会向所配置的语音服务发送音频。请先去除无关的个人信息。营养值和照片份量均为估算。
- “反馈今日对话”会提交当前页面当天已同步的全部问答、照片解析文字和当时的餐食明细，供维护者排查。反馈不含原图或未发送的文字。只反馈个别问题时可用“我的 → 意见反馈”。
- “我的 → 记餐样本共享”默认关闭。单独同意后，新建并确认的记餐可用于内部评测和训练，可能包括原图、原话、修正和最终营养标签。公开仓库不提供线上账本、反馈或共享样本。

## 开发与验证

[后端与离线回放](backend/README.md) · [任务协议](contracts/runtime-v1.json) · [贡献指南](CONTRIBUTING.md) · [安全问题](SECURITY.md)

在仓库根目录执行以下命令。测试使用合成数据与模拟响应，无需生产凭据。

```sh
pnpm test
pnpm typecheck
DAYBITES_CHAT=1 pnpm exec next build --webpack
(cd backend && .venv/bin/python -m pytest -q tests)
```

针对工具权限和多轮对话，可单独运行 `(cd backend && .venv/bin/python -m pytest -q tests/test_routing.py)`。更多用例和排查步骤见[路由和接续指南](docs/refactor/ROUTING.md)。

V2 将任务、提案和回执保存在 SQLite。服务中断后可查询已有结果，运行中的模型调用不会自动从任意步骤续跑。Android 目录提供 WebView 客户端源码，自建服务需修改默认域名并自行签名。

## 许可证

项目采用 [MIT 许可证](LICENSE)。第三方依赖及外部服务遵循各自的许可和使用条款。
