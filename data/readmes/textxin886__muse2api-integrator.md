# 北晨工作台

[![GitHub stars](https://img.shields.io/github/stars/textxin886/muse2api-integrator?style=social)](https://github.com/textxin886/muse2api-integrator/stargazers)
[![Release](https://img.shields.io/github/v/release/textxin886/muse2api-integrator)](https://github.com/textxin886/muse2api-integrator/releases/latest)
[![Build](https://github.com/textxin886/muse2api-integrator/actions/workflows/build.yml/badge.svg)](https://github.com/textxin886/muse2api-integrator/actions/workflows/build.yml)

**北晨工作台：Muse 账号池 + 北晨创作画布 + OpenAI 兼容接口，
服务器 / exe 双形态。**

把多个 Muse 账号汇成一个账号池，对外提供 OpenAI 兼容 API
（聊天 / 生图 / 生视频），同时自带一个节点式创作画布：
在画布里拖节点、连线、生成，生成走自家账号池或你接入的
第三方 API 渠道。后端 Fastify + TypeScript 单进程，
协议直连内核（Noise 加密 WebSocket 真会话，不开无头浏览器），
本地数据存 SQLite。

> ⭐ 觉得有用欢迎点个 Star，方便以后在自己的 Star 列表里找到本项目。

## 功能

### 北晨创作（首页）

- 登录后直接进创作页：Agent / 图片 / 视频 / 音频四种模式，
  提示词卡片、创作框、模型下拉，描述任务即可生成。
- **节点画布**：新建画布项目，文本 / 图片 / 视频 / 音频 / 组节点
  拖拽连线，底部工具栏、小地图、撤销重做，项目自动保存。
- **资产 / 素材**：生成结果进资产库；素材页是提示词库，
  按角色 / 场景 / 道具 / 风格筛选，点选填入创作。
- **创作对话 / 画布历史**：历史对话与画布项目一键回看续作。
- **小助理 · 写提示词**：画布右上抽屉，生图 / 生视频 / 扩写优化
  三种模式，模型从模型池选，结果可编辑、复制，或一键写入
  画布文本节点。
- 单侧边栏（创作 / 画布 / 资产 / 素材 / 创作对话 / 画布历史 +
  管理入口），可展开折叠，折叠状态记住。

### 账号池与调度

- 多 Muse 账号汇池：cookie 导入、账号登录器 exe 同步、
  启停、删除、导出 / 导入 JSON。
- 调度板：额度水位、健康状态、在途并发、调度分，5 秒刷新；
  生成自动选号，额度不足冷却换号重试。
- 每账号单独代理或全局代理（SOCKS5 / HTTP），先测连通，
  不静默直连。
- 额度页、任务记录页：余额总览与生成任务全记录。

### 统一模型池与 API 渠道

- 设置页「模型池」：Muse 内置模型与外部 API 模型同一列表管理——
  来源、能力（聊天 / 生图 / 生视频）、启停、轮询顺序、
  扩展参数表单（温度 / 尺寸 / 时长等，留空不设）。
- 设置页「API 渠道」：添加多个 OpenAI 兼容渠道（名称、Base URL、
  多 Key 池、多个模型），配置卡管理，支持启停、编辑、删除、
  测试连接；多 Key 按权重与健康度轮询，失败自动换 Key。
- 外部模型与 Muse 模型不冲突：创作页、小助理、画布、对外
  `/v1/models` 同取模型池；自动轮询 `ext:auto:chat|image|video`，
  指定模型 `ext:<渠道id>:<上游模型id>` 直达。详见
  [docs/EXTERNAL-CHANNELS.md](docs/EXTERNAL-CHANNELS.md)。

### OpenAI 兼容接口

接口地址 `http://127.0.0.1:18610/v1`（部署服务器换你的域名），
密钥填管理密钥，Trae / Codex / Cherry Studio 等客户端直接接：

| 接口 | 说明 |
|---|---|
| `GET /v1/models` | 模型列表（模型池启用模型） |
| `POST /v1/chat/completions` | 对话补全（OpenAI 格式），模型 `muse-spark` |
| `POST /v1/responses` | Responses 格式（Codex） |
| `POST /v1/messages` | Anthropic 格式 |
| `POST /v1/images/generations` | 生图，模型 `muse-image` |
| `POST /v1/images/edits` | 图生图 |
| `POST /v1/videos` | 创建生视频任务，模型 `muse-video` |
| `GET /v1/videos/{id}` | 查询视频任务 |
| `GET /v1/videos/{id}/content` | 取视频结果 |

工作台「接口 / MCP」页有每个接口的参数、示例与在线调试，
左侧二级栏点选直达。另有 MCP 服务 `POST /mcp`
（Bearer 管理密钥），供 Agent 查账号 / 额度、聊天、生图生视频。

### 其它

- **管理密码**：首次进工作台设置，记住 30 天免登录；
  只拦工作台页面，`/v1` 调用用管理密钥不受影响。
- **热更新**：设置页「版本更新」检查 GitHub 新版，
  服务器版一键热更新（拉取、构建、重启，保留 `.env` / `data/`，
  构建失败自动回滚）；exe 版检查 Release 新版并下载替换。
- 代理、清理任务、并发 / 超时等系统设置都在侧边栏管理区。

## 下载与运行

到 [Releases](https://github.com/textxin886/muse2api-integrator/releases/latest)
下载最新版：

| 文件 | 说明 |
|---|---|
| `beichen-workbench.exe` | 北晨工作台桌面版 exe（与绿色包同目录运行） |
| `muse2api-green-windows.zip` | Windows 绿色包：解压双击 `北晨工作台.exe`，含账号登录器 |
| `muse2api-green-linux.tar.gz` | Linux 绿色包：解压运行启动器 |

绿色包自带 Node 运行时与画布，不用自己装环境；依赖都在包目录内，
删文件夹即卸载。首次运行生成 `.env` 与随机管理密钥，
控制台打印管理密钥与工作台地址（默认 http://127.0.0.1:18610 ）。
首次打开工作台设置通用管理密码后进入。

上号：运行绿色包内的账号登录器 exe，填服务地址、API Key
（管理密钥）、账号标签，登录 muse.ai 后自动同步到账号池；
也可在工作台账号池页粘贴 cookie 导入。

### 源码运行

```bash
git clone https://github.com/textxin886/muse2api-integrator.git
cd muse2api-integrator
npm run start   # 首跑自动构建后端、现装画布，生成 .env，守护后端+画布
```

需要 Node >= 22。

### 服务器部署

宝塔面板加 Node 项目：目录填工程根，启动命令 `npm run start`，
端口 `18610`（只绑 127.0.0.1），域名经 nginx 反代并开 HTTPS。
画布本体只绑 127.0.0.1:17372 对内服务，**不要对外开放画布端口**。
细节见 [docs/DEPLOY-NODE.md](docs/DEPLOY-NODE.md)。

Docker：

```bash
docker compose up -d
```

打开 http://127.0.0.1:18610 ，管理密钥看首次运行日志。

## 架构

```text
backend-node/  Fastify 后端：协议直连内核、账号池、模型池、/v1 接口、MCP
shell/web/     北晨工作台前端（Vue 3 + Element Plus，本地 vendor）
launcher/      启动器（守护后端+画布）、账号登录器、桌面版 exe
packaging/     绿色包组装、画布安装/检测、部署打包
vendor/        北晨创作画布本体（构建/部署时现装，不进 git）
data/          运行时数据：SQLite、账号、画布项目、密钥（不进 git，更新不覆盖）
```

工作台与 API 同端口 `18610` 单进程；公网部署用域名 + HTTPS 反代，
不要直接暴露端口。

## FAQ

**管理密钥在哪？**
首次运行控制台打印；之后在项目目录 `.env` 的 `MUSE2API_KEY=` 一行，
或工作台设置页输入管理密码查看 / 重置。登录器与客户端填的都是它。

**忘记管理密码？**
只能在本机重置：`node launcher/reset-password.mjs`。

**怎么更新？**
设置页「版本更新」一键热更新（服务器版）或下载新版 exe 替换
（桌面版）；账号、配置、数据全部保留，失败自动回滚。

**外部渠道视频为什么不通？**
渠道只认 OpenAI 格式接口；非 OpenAI 视频格式（如任务式 API）
的渠道聊天 / 生图可用，视频不通。外部模型不走
`/v1/responses` 与 `/v1/messages`。

**能部署到公网吗？**
可以，域名 + HTTPS 反代 18610，管理密钥与管理密码用强口令。

## 开发

开发看 [开发说明.md](开发说明.md)，扩展看 [扩展说明.md](扩展说明.md)。
只维护一套代码，编译全走 GitHub Actions：push main 编译验证，
打 `v*` tag 自动发 Release（exe + 双平台绿色包）。

## 免责声明

本项目为非官方社区工具，与 Meta / Muse 官方无关。账号会话 cookie
等同登录凭据，请妥善保管、勿公开分享；部署到公网时务必使用强管理
密钥并开启 HTTPS。使用本项目产生的账号、额度与合规风险由使用者
自行承担，请遵守相关服务条款。
