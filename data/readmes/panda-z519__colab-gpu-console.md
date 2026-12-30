<div align="center">

# Colab GPU Console

[![Release](https://img.shields.io/github/v/release/panda-z519/colab-gpu-console?style=flat-square&color=2563eb)](https://github.com/panda-z519/colab-gpu-console/releases)
[![License](https://img.shields.io/badge/License-MIT-10b981?style=flat-square)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-Compose_Ready-0db7ed?style=flat-square&logo=docker&logoColor=white)](docker-compose.yml)

**面向 Google Colab GPU 算力实例的多账号并发调度、按机器独立自检、大语言/生图/生视频多模态异构部署、统一 OpenAI 路由网关、按账号 CU 算力止损保护、两级阶段耗时持久化统计、双保险保活与全链路可观测网页控制台（v6.6）**

如果这个控制台帮你省下了守着抢卡和防回收的时间，欢迎点一颗 ⭐ **Star** 支持开源！

</div>

> [!WARNING]
> **合规与免责声明（重要）**
> 本项目仅供个人学习、科研测试及在合法合规的计算额度范围内管理自有 Google Colab 算力实例使用。
> 使用本项目前，请确保您已阅读并严格遵守 [Google Colab 服务条款](https://research.google.com/colaboratory/faq.html)、Google Drive 及 Hugging Face 的平台使用规范。自动化资源申请、保活、端口转发等行为可能受平台风控策略限制并产生算力单元（CU）费用，**一切账号状态、额度消耗与合规风险均由使用者自行承担**，项目作者不对任何直接或间接损失负责。

## 核心特性

- **6 机型池与严格显存匹配**：支持 `G4`（96GB）、`H100`（80GB）、`A100-80GB`、`A100-40GB`、`L4`（24GB）、`T4`（16GB）多机型并行或单选池；部署前自动核验显存与引擎兼容性，杜绝降级换模型与盲目烧卡。
- **四引擎多模态推理 + Hugging Face 模态定位筛选**：支持文本/视觉 LLM（`llama.cpp` `.gguf`、`NInfer` `.ninfer`）以及生图/生视频引擎（`stable-diffusion.cpp` GGUF 出图、`vLLM-Omni` Diffusers 生图与生视频，均经单测与本地网关验证）；内置 HF 三层模态分类器（💬 文本 / 👁️ 视觉 / 🎨 图片 / 🎬 视频）、陷阱仓（纯 LoRA/缺伴生件）自动识别置灰与可选 `HF_TOKEN` 门控仓库解锁。
- **多账号池编排（1 账号 1 台机器 · 最多 5 账号 = 5 台机器）+ 统一多模态 OpenAI 网关**：每个新增 Google 账号独立隔离 `HOME` 沙箱（会话/keyring/SSH 密钥/独立 GCP Project ID 互不串号），内置账号准入 L1–L6 预检、账号独立连通自检，硬拦截同账号多开与云端已有/未认领实例占坑；统一 `/v1` 入口聚合全部在线机器，按 `model` 自动流式路由 `/v1/chat/completions`、`/v1/images/*` 及异步 `/v1/videos/*`（支持 64 MiB 媒体上传与 `video_id` 亲和路由），同名模型自动轮询负载均衡。
- **按机器独立自检、互不阻塞开抢与配置自动保存（v6.4）**：首屏采用「集群指挥条 + 共享资源影响范围 + 宽屏等高机器卡」设计，每台机器独立检查「账号授权 / 账号准入 / 模型与显卡 / 模型来源」4 项并提供就地修复按钮；共享云盘仅影响真正依赖它的机器；主按钮「开抢 N 台就绪机器」与定时开抢自动跳过待处理与「云端管理中」的机器并在提示中列出原因；配置修改支持 400ms 防抖自动原子落盘（带保存状态徽章与弹窗脏关闭拦截），外部孤儿机「暂不处理」状态持久化到本地。
- **零命令行网页配置向导**：启动后直接在网页「账号与云盘」弹窗完成 **Colab 登录授权**、**Google Drive 一键 OAuth 授权**与**访问入口切换**，无需手工编辑配置文件。
- **三种访问入口灵活适配**：
  - **模式 A · 免 VPS 本机直连（默认）**：无需域名与服务器，上线后自动提供 `http://127.0.0.1:18080/v1`。
  - **模式 B · 反代控制台同域名 `/v1` 无端口直连（推荐有域名者）**：直接反代控制台 `18888` 端口即可同时提供网页管理与 `https://<你的域名>/v1` 推理接口，无需部署 FRP 或开放额外端口。
  - **模式 C · 自建 VPS + FRP 公网穿透**：支持多机共享 FRP 负载均衡组与公网 `/health` 探活。
- **原生 Google Drive API v3 缓存加速（零 `rclone` 入 Colab）**：本地容器仅提取短效 `access_token` 与文件清单，远端 Colab 容器纯 `curl` 直连 Drive API v3 拉取与后台异步回传模型缓存，不在 Colab 内安装或运行 `rclone`。
- **双保险保活、已有实例纳管与热重启零释放**：支持内核 `colab exec` + 短命 CUDA 微计算双保险保活；自动识别云端已有或未纳管 `[?]` 孤儿实例，支持逐台接管保活、复用部署或止损释放；控制台热重启可无感接管运行中实例，并实时统计本轮算力消耗。
- **按账号算力（CU）自动止损与定时启停**：支持设置「本轮最大消耗 CU 上限」与「账号最低剩余 CU 保底」，提供按账号隔离的前置开抢拦截、后台每 15 秒监测与二次强制实时复查余额防误杀机制，命中即精准停止并释放触发账号对应显卡（不误杀其他余额充裕账号）并推送 Webhook。
- **两级阶段耗时追踪、SQLite 历史持久化与可配置 TTL 清理（v6.6）**：机器卡片 3 步进度条定格前序阶段耗时并支持展开 5 个部署子阶段（配置上传 / 环境依赖 / 权重拉取 / 引擎准备 / 显存探活）甘特明细，自动扣除手动暂停时长；零新增依赖基于 Python 标准库 SQLite `WAL`（`private/acquire-history.db`、`0600` 权限）跨重启持久化每轮记录，提供独立「抢占耗时历史」弹窗（按机型均值与上线率对比、筛选分页、脱敏 JSON 导出）、可配置保留天数/条数上限（默认 30 天 / 1000 条）与 `dry_run` 清理预演（强制保护运行中活跃记录）。
- **手机端 Apple HIG（iOS）原生适配与底部可拖动灵动岛（v6.5）**：移动端（`<= 768px`）提供 4-Tab 互斥分舱（算力 / 日志 / 网关 / 账号）、悬浮毛玻璃底栏与浅/深双主题高对比适配；桌面端不遮挡背景页的悬浮状态岛支持自由拖动、位置记忆、定时自动展开、快捷复制入口与实时保活心跳；内置白名单路由、写接口同源校验、控制台令牌（`COLAB_CONSOLE_AUTH_TOKEN`）、同端口 `/v1` Fail-Closed 鉴权、Webhook 防内网 SSRF、前后端统一日志脱敏与非 root 容器运行。
- **在线版本检测与安全远程热更新**：后台定时检查 GitHub Releases 新版本，在顶栏与顶部横幅主动提醒；支持网页一键（或开启空闲自动）拉取官方归档、执行路径安全校验与语法预检、自动备份旧版并完成**不释放运行中 GPU 的原地热重启**，失败自动回滚。

---

## 界面预览

> 以下截图均由本地全脱敏演示环境基于 `v6.6.0` 实时采集（示例节点 ID `m-s-demo00000001` / `m-s-demo00000002`、示例邮箱与余额、公开模型名称，不含任何真实账号、域名、IP 或密钥）。

<div align="center">
  <img src="docs/images/dashboard-dark-island.png" alt="主控驾驶舱（深色主题）与展开灵动状态岛" width="92%" /><br />
  <sub><b>运行态主驾驶舱（深色）+ 展开悬浮灵动状态岛</b>：集群指挥条、双账号独立算力红线、实时计时、CU 消耗、双保险保活心跳与统一路由快捷复制</sub>
</div>

<br />

<details>
<summary>点击展开查看更多界面截图（浅色模式 / 抢占耗时历史 / 显存严格匹配 / 按账号 CU 止损 / 在线热更新 / 手机端 Apple HIG 适配）</summary>

<br />

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/dashboard-light.png" alt="主控驾驶舱（浅色主题）" /><br />
      <sub><b>主控驾驶舱（浅色）</b>：集群指挥条、按账号算力与策略卡、共享资源与多机任务编排</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/timing-history-modal.png" alt="抢占耗时历史与 5 步部署子阶段甘特明细" /><br />
      <sub><b>抢占耗时历史（v6.6）</b>：SQLite WAL 持久化、按机型均值与上线率对比、5 步部署子阶段甘特明细</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/config-drawer.png" alt="模型与显卡显存严格匹配抽屉" /><br />
      <sub><b>模型与显卡配置抽屉</b>：6 机型显存水位严格核算、自动禁选显存不足机型与错峰轮转提示</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/settings-cu-guard.png" alt="高级设置与按账号 CU 算力自动止损保护" /><br />
      <sub><b>设置中心 · 按账号 CU 止损</b>：多账号独立最低剩余保底、本轮限耗上限与每日定时自动开抢</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/update-modal.png" alt="在线版本检测与安全远程热更新弹窗" /><br />
      <sub><b>在线版本检查与热更新</b>：格式化发布说明与不释放运行中 GPU 的原地热重启</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/mobile-dashboard.png" alt="手机端 Apple HIG 原生 4-Tab 自适应" width="230" /><br />
      <sub><b>手机端（390px）Apple HIG 适配</b>：底部 4-Tab 悬浮毛玻璃导航、灵动胶囊与零横向溢出卡片</sub>
    </td>
  </tr>
</table>

</details>

---

## 使用前准备

| 项目 | 是否必需 | 说明 |
| --- | --- | --- |
| **Docker & Docker Compose** | 推荐必需 | 一键容器化运行，内置 Python 3.12、`google-colab-cli`、校验版 `rclone` 与 `ssh`，宿主机零依赖。 |
| **Google Colab 账号** | 必需 | 需能正常分配 Colab 运行时；高显存机型（G4 / H100 / A100）需要 Colab 付费算力单元（CU），免费账号通常仅限部分 T4 额度。首次调用官方 Colab API 需账号下存在可用 GCP 项目（程序会自动检测并尝试启用 `colaboratory.googleapis.com`）。 |
| **Google Drive 空间** | 可选（推荐） | 开启后可缓存已下载模型与预编译运行时，大幅缩短二次启动耗时；不配置时也可直接从 Hugging Face 公开源拉取。 |
| **公网域名 / VPS** | 可选 | 仅本机使用时完全不需要；跨设备访问可选择反代控制台同域名 `/v1` 或自建 VPS + FRP。 |

---

## 快速开始（5 分钟保姆级教程 · Docker Compose）

### 第 1 步：克隆并启动控制台

```bash
git clone https://github.com/panda-z519/colab-gpu-console.git
cd colab-gpu-console

# 可选：按需在 .env 中设置时区（默认 UTC）或控制台访问令牌
# echo "TZ=Asia/Shanghai" > .env

docker compose up -d --build
```

启动后在浏览器打开：`http://127.0.0.1:18888/`

> [!TIP]
> 本机使用时无需提前手写 `ninfer.env` 或 `rclone.conf`，也无需手动进容器登录——下一步直接在网页向导中点几下即可完成全部绑定。

### 第 2 步：在网页向导完成「账号与云盘」配置

点击控制台右上角 **「账号与云盘」**，按顺序完成 3 个标签页：

1. **① 登录 Colab 账号池（必做，支持最多 5 个账号）**
   - 点击 **「生成授权链接」** 并在浏览器打开 Google 官方授权页，登录你的主 Colab 账号并点击允许；
   - 复制页面返回的授权码（以 `4/0...` 开头）粘贴回网页并点击绑定，**无需重启立即生效**；
   - **需要同时开多台机器？** 受 Google Colab 个人账号并发配额及本控制台「1 账号 1 台机器」硬约束，请点击 **「+ 添加账号」** 新增第 2～5 个账号并分别完成授权，再为每台机器绑定不同账号（共用同一份可选 Google Drive 缓存，所有机器统一聚合到单一 `/v1` 网关）。
   - *备用 CLI 方式*：也可在终端运行 `docker compose run --rm colab-gpu-console colab sessions` 完成主账号交互登录，令牌持久化在 Docker 命名卷 `colab-cli-keyring` 中。

2. **② 绑定 Google Drive 缓存（可选，强烈推荐）**
   - **方式一（最简单 · 一键官方授权）**：点击一键生成 Google Drive 授权页 → 浏览器点「允许」。
     > 若使用 Docker 或远程服务器访问，点完「允许」后浏览器跳转到 `http://127.0.0.1:53682/?state=...&code=...` 并提示**“无法访问此网站”属于完全正常现象**——只需将此时浏览器地址栏的**整段链接**复制粘贴回网页第 ② 步输入框，点绑定即可完成！
   - **方式二（导入已有配置）**：将已有包含 `[gdrive]` 段的 `rclone.conf` 内容直接粘贴导入，或手动放到 `private/credentials/rclone.conf`（权限 `chmod 600`）。
   - **方式三（自建 Google Cloud OAuth 凭据）**：网页向导内置了 4 步图文指引与回调地址一键复制，适合希望使用自有 OAuth 应用的用户（注意在 OAuth 同意屏幕的 **测试用户** 中添加自己的 Gmail，否则会报 `403`）。

3. **③ 设置访问入口（默认免 VPS 开箱即用）**
   - **免 VPS 本机直连**：保持默认即可，可按需自定义本地推理端口（默认 `18080`）与 `API_TOKEN`（留空会自动生成并保存到 `private/credentials/local-api.token`）。
   - **自建 VPS + FRP 模式**：切换到 VPS 模式，依次填入 `VPS_HOST`、`LLM_SUBDOMAIN`、`FRP_TOKEN` 与 `API_TOKEN` 并保存。

### 第 3 步：选模型、配机器并一键启动

1. 在主界面 **「多机任务编排」** 中点击选择模型：
   - 可从 **Drive 已缓存模型** 秒选，或在 **Hugging Face 检索框** 按模态图标（💬 文本 / 👁️ 视觉 / 🎨 图片 / 🎬 视频）筛选公开或门控（可配可选 `HF_TOKEN`）仓库一键部署；
   - 系统会自动核算所需显存并勾选兼容的 GPU 机型池，显存不足、纯 LoRA 陷阱仓或引擎不兼容的机型会自动禁用并给出原因。
2. 如需同时运行多台机器（最多 5 台），先在「账号与云盘」新增并授权其他 Google 账号（支持手填独立 GCP Project ID 并一键重检验机），再点击 **「＋ 添加机器」** 为每台机器绑定不同账号、独立模型与 GPU 池；若某账号云端已存在运行中或未认领外部实例，对应机器卡片会自动置灰显示 **「云端管理中」** 并提供快捷跳转，互不阻塞其他就绪机器。
3. 每台机器卡片自带 **4 项就绪检查**（账号授权 / 账号准入 / 模型与显卡 / 模型来源），未通过项旁边直接提供修复按钮；点击顶部 **「开抢 N 台就绪机器」** 或单卡 **「单独申请此台」** 即可自动放行就绪机器、跳过待处理或云端管理中的机器，并通过底部 **灵动状态岛** 与单卡 3 段进度轨实时查看抢卡、缓存恢复、服务就绪与双保险保活心跳。

### 第 4 步：接入 AI 客户端与接口验证

服务就绪后，点击顶栏或灵动岛上的 **路由入口药丸** 即可一键复制 OpenAI Base URL，并在任意兼容 OpenAI 接口的客户端中填入：

| 客户端配置项 | 填写内容 |
| --- | --- |
| **Base URL / API 地址** | 模式 A：`http://127.0.0.1:18080/v1`<br>模式 B：`https://<你的控制台域名>/v1`<br>模式 C：`https://<LLM_SUBDOMAIN>/v1` |
| **API Key** | 你在网页向导中设置的 `API_TOKEN`；未手动设置时取本机自动生成的 `cat private/credentials/local-api.token` |
| **模型名（Model ID）** | 页面展示的当前运行 `model_id`（可先请求 `/v1/models` 查看）；多机异构模式下，网关会根据请求里的 `model` 字段自动路由到对应机器 |

适用于 **Cherry Studio、Open WebUI、Cursor、Continue、Chatbox、OpenAI Python SDK** 等所有标准 OpenAI 客户端。也可以直接用 `curl` 验证：

```bash
API_KEY="$(cat private/credentials/local-api.token)"

# 1. 查看当前在线模型列表
curl -sS http://127.0.0.1:18080/v1/models \
  -H "Authorization: Bearer ${API_KEY}"

# 2. 发送一条测试对话（将 MODEL_ID 替换为上一步返回的模型 ID）
curl -sS http://127.0.0.1:18080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${API_KEY}" \
  -d '{
    "model": "MODEL_ID",
    "messages": [{"role": "user", "content": "你好，请用一句话自我介绍"}],
    "stream": false
  }'
```

---

## 三种访问模式与公网安全部署

| 模式 | 所需条件 | 推理入口地址 | 适用场景 |
| --- | --- | --- | --- |
| **模式 A：免 VPS 本机直连** | 无额外依赖 | `http://127.0.0.1:18080/v1` | 个人本机使用、零运维成本 |
| **模式 B：反代控制台同域名 `/v1`** | 仅需反代 `18888` 端口 | `https://<控制台域名>/v1` | 已有 Nginx/Caddy 反代，不想部署 `frps` 或多开端口 |
| **模式 C：自建 VPS + FRP** | 自建 `frps` + 域名 | `https://<LLM_SUBDOMAIN>/v1` | 控制台与公网出口分离、跨机器多节点 FRP 负载均衡 |

### 公网反代必做安全配置（模式 B / 外网访问控制台）

如需将控制台暴露到局域网或公网域名，请务必在项目根目录创建 `.env`（已被 `.gitignore` 忽略）：

```dotenv
TZ=Asia/Shanghai
# 强随机控制台管理口令（打开网页时会自动弹窗要求输入）
COLAB_CONSOLE_AUTH_TOKEN=请替换为至少32位强随机字符串
# 当反代与控制台不在同一回环网卡（如宿主机 Nginx 反代 Docker）时开启，用于正确识别 HTTPS 域名与同源校验
COLAB_TRUST_PROXY_HEADERS=1
```

然后参考 [docs/nginx-proxy.conf.example](docs/nginx-proxy.conf.example)（内含**方案一同域名反代**与**方案二 VPS+FRP 反代**两套完整配置），重新执行 `docker compose up -d` 生效。

> [!IMPORTANT]
> 开启 `COLAB_CONSOLE_AUTH_TOKEN` 后，若尚未配置任何推理 `API_TOKEN`，控制台同端口 `/v1/*` 代理会自动执行 **Fail-Closed** 策略拒绝匿名推理请求，防止公网裸奔。请务必在网页向导中设置或确认已生成 `API_TOKEN`。

---

## 常用环境变量

可在 `.env`（供 Docker Compose 注入）或 `private/credentials/ninfer.env` 中配置：

| 变量名 | 默认值 | 说明 |
| --- | --- | --- |
| `COLAB_CONSOLE_PORT` | `18888` | 宿主机监听的控制台 Web 端口（默认仅绑定 `127.0.0.1`） |
| `COLAB_LOCAL_LLM_PORT` | `18080` | 宿主机监听的免 VPS 本地 OpenAI 统一路由端口 |
| `COLAB_CONSOLE_AUTH_TOKEN` | 空（关闭） | 设置后对所有 `/api/*` 请求强制启用令牌认证（浏览器自动弹窗，支持 `X-Console-Token` / `Bearer` / Cookie） |
| `COLAB_TRUST_PROXY_HEADERS` | 空（仅信任回环） | 设为 `1` 时信任反代传入的 `X-Forwarded-Host` / `X-Forwarded-Proto`，用于同域名 `/v1` 展示与同源校验 |
| `TZ` | `UTC` | 容器时区（如 `Asia/Shanghai`），影响定时启停与日志时间戳 |
| `DRIVE_MODELS_DIR` | `LLM_Models` | Google Drive 根目录下的模型缓存文件夹名 |
| `VPS_HOST` / `LLM_SUBDOMAIN` / `FRP_TOKEN` / `API_TOKEN` | 空 | 模式 C（VPS + FRP）需要；前三项留空时自动使用本机/同域名模式，可在网页向导中直接保存 |
| `FRP_SERVER_PORT` / `FRP_REMOTE_PORT` | `7000` / `28080` | 自建 `frps` 服务端口与远端转发端口 |
| `LOCAL_FORWARD_BIND` | `127.0.0.1`（容器内 `0.0.0.0`） | 本机端口转发与统一网关监听地址；宿主机直跑默认仅回环 |
| `VISION_MEMORY_BUDGET` | `1GiB` | NInfer 视觉模块显存预算（支持 `MiB` / `GiB`） |
| `COLAB_API_PROJECT` | 空（自动发现） | 可选，显式指定调用官方 Colab API 时使用的 GCP 项目 ID |
| `COLAB_UPDATE_REPO` | `panda-z519/colab-gpu-console` | 在线检查更新与远程拉取的 GitHub 仓库（`owner/repo`） |
| `COLAB_UPDATE_CHECK_DISABLED` | 空（开启检查） | 设为 `1` 可彻底关闭远程版本检查与在线更新接口（适合离线或强隐私环境） |
| `COLAB_AUTO_UPDATE` | 空（关闭） | 设为 `1`（或在网页更新弹窗打开开关）后，在无抢卡/部署且依赖未变更时自动远程热更新 |

---

## 常见问题排查（FAQ）

1. **网页里做 Google Drive 一键授权时，点完「允许」浏览器显示 `127.0.0.1:53682` 无法访问？**
   这是容器或远程部署时的正常现象。不要关页面，直接把此时浏览器地址栏里的完整链接（形如 `http://127.0.0.1:53682/?state=...&code=...`）复制粘贴回网页向导的第 ② 步框里点绑定即可。
2. **自建 Google OAuth 凭据授权时提示 `403: access_denied`？**
   需要在 Google Cloud 控制台的 **OAuth 同意屏幕 → 测试用户（Test users）** 里把你当前登录的 Gmail 邮箱加进去。
3. **抢卡一直提示 `NO_RUNTIMES` 或 `HTTP 429`？**
   `NO_RUNTIMES` 表示所选 GPU 机型当前区域暂时缺货，建议在机型池多勾选兼容机型（如同时勾选 `G4`、`H100`、`A100-80GB`）；出现 `429` 时调度器会自动触发进程间限流与指数退避，无需手动狂点重启。
4. **反代控制台后访问 `https://<域名>/v1/models` 返回 `401` 或地址仍显示 `:18080`？**
   - 返回 **JSON `401`**：确认请求头携带真实 `Authorization: Bearer <API_TOKEN>`（注意替换 `<API_TOKEN>` 占位符），且已在网页向导或 `ninfer.env` 中配置 `API_TOKEN`；
   - 返回 **Nginx 原生 HTML `401 Authorization Required`**：说明请求在到达后端前就被 VPS 的 Nginx `if ($api_authed = 0)` 拦截，请核对 VPS Nginx 站点配置中的 `YOUR_API_TOKEN` 是否与控制台 `API_TOKEN` 完全一致，并执行 `sudo nginx -t && sudo systemctl reload nginx`；
   - 地址仍显示 `:18080`：确认 Nginx 已传递 `X-Forwarded-Proto` 与 `X-Forwarded-Host`，并在 `.env` 中开启 `COLAB_TRUST_PROXY_HEADERS=1`。
5. **调用 `POST /v1/videos` 报 `400 body.prompt: Field required` 或生成的视频只有 1 帧？**
   - vLLM-Omni 按 OpenAI Videos API 规范要求使用 `multipart/form-data`（`curl -F`），不能直接发送 `Content-Type: application/json`（通过控制台统一多模态网关 `:18080` 转发时已自动兼容 JSON 转表单，直连 VPS 单机隧道时请使用 `curl -F`）；
   - Wan2.2 等视频模型默认不传帧数参数时可能仅输出 `1` 帧，请显式传入 `-F "width=832" -F "height=480" -F "num_frames=33" -F "fps=16"`（`num_frames` 需满足 `4k+1`，如 `33` / `49` / `81`）。
6. **如何复用已经在 Colab 运行中的机器，避免重新抢卡？**
   只要云端存在运行中的 Colab 实例，控制台会自动弹出 **「云端已有实例」** 面板，可直接对单台实例执行 **接管保活**、**复用部署新模型** 或 **一键释放止损**。

---

## 本地开发与运行测试（非 Docker）

如不走 Docker 直接在宿主机开发/运行，需提前安装系统依赖与 Python 环境：

- **系统依赖**：Python `3.11+`、`openssh-client`、`curl`；如需使用 Google Drive 缓存扫描/一键授权还需安装 `rclone`；运行全套自动化测试还需 `zstd` 与 Node.js（校验前端脚本语法与状态机）。

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 推荐使用本地隔离调试脚本（独立端口 18889/18081 + ./private-dev + 禁热更新，绝不碰正式数据）
bash scripts/dev-local.sh start

# 或直接启动默认端口（默认仅监听 127.0.0.1:18888）
python3 -B app/server.py
```

运行全套自动化测试、契约守卫与脚本校验（对齐 CI）：

```bash
# 一键全量校验（Shell/Python/内联 JS 语法 + 契约守卫 + 全量单元测试）
bash scripts/check.sh

# 改码过程快速自检（<1s）
bash scripts/check.sh --fast
```

---

## 目录结构

```text
colab-gpu-console/
├── app/
│   ├── server.py               纯标准库 HTTP 服务、按机器前置门禁、网页向导 API、历史接口与同端口 /v1 代理
│   ├── account_pool.py         多账号隔离沙箱、原子凭据管理与 1 账号 1 机准入状态存储
│   ├── timing_history.py       纯标准库 SQLite WAL 阶段耗时持久化、双源部署子阶段解析与 TTL 自动清理引擎
│   ├── gateway.py              单端口统一 OpenAI 模型路由网关（按 model 路由与同名轮询负载均衡）
│   ├── updater.py              在线版本检测（GitHub Releases）、归档安全校验与原地热更新回滚引擎
│   └── model_catalog.py        6 机型显存匹配、Drive 异步索引扫描与 Hugging Face 公开检索
├── web/
│   └── index.html              单页控制台前端（集群指挥条、机器卡两级耗时、耗时历史弹窗、iOS 移动端与灵动岛）
├── scripts/
│   ├── check.sh                一键全量校验脚本（语法、契约守卫与全量单元测试，对齐 CI）
│   ├── dev-local.sh            本地完全隔离调试脚本（独立端口与 ./private-dev 沙箱）
│   └── ninfer/                 抢卡、统一部署、原生 Drive API 缓存、多槽调度、上下文兼容代理与保活脚本
├── docs/
│   ├── images/                 脱敏展示截图（桌面深浅色、配置抽屉、CU 止损设置、热更新弹窗与移动端）
│   ├── architecture.md         v6.6 系统架构、统一路由、缓存、保活与阶段耗时持久化机制深度说明
│   └── nginx-proxy.conf.example 通用 Nginx 反代模板（含同域名 /v1 直连与 VPS+FRP 双方案）
├── tests/                      主服务端、网关、前端状态机与安全回归测试
├── Dockerfile                  非 root + tini + 校验版 rclone 镜像构建定义
└── docker-compose.yml          最小权限开箱部署配置
```

## 第三方依赖与许可说明

本项目源代码基于 **MIT License** 开源，运行时及远端脚本可能涉及以下第三方组件与模型（均遵循各自原项目许可证）：

- [google-colab-cli](https://pypi.org/project/google-colab-cli/)（Apache-2.0）
- [rclone](https://rclone.org/)（MIT，容器镜像构建时锁定官方版本与 SHA-256）
- [frp / frpc](https://github.com/fatedier/frp)（Apache-2.0，远端部署锁定官方版本与 SHA-256）
- [llama.cpp](https://github.com/ggml-org/llama.cpp)（MIT）与 [NInfer](https://github.com/Neroued/ninfer)（遵循上游仓库协议）
- 所有通过 Hugging Face 检索或预置示例引用的开源大模型权重均归属各自原作者并受对应模型协议约束；内置模型条目仅为社区公开演示样例，可在网页任意替换为官方或其他公开模型。

更多架构原理请查阅 [docs/architecture.md](docs/architecture.md)，安全披露规范与信任边界请查阅 [SECURITY.md](SECURITY.md)，版本演进请查阅 [CHANGELOG.md](CHANGELOG.md)。

---

<div align="center">

### 开源社区与交流

[![LINUX DO 社区](https://img.shields.io/badge/LINUX_DO-开源分享-1c1c1e?style=for-the-badge&logo=linux&logoColor=ffffff)](https://linux.do)

**真诚 · 友善 · 团结 · 专业**

本项目开源分享于 [**LINUX DO 社区（linux.do）**](https://linux.do)，欢迎各位佬友免费自部署，在 [GitHub Issues](https://github.com/panda-z519/colab-gpu-console/issues) 反馈交流或提交 PR 共建。

</div>
