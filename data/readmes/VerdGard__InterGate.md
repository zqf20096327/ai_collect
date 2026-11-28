# InterGate · AI API 智能中转网关

<p>
  <img alt="version" src="https://img.shields.io/badge/version-1.1.4-4f7cff?style=flat-square">
  <img alt="python" src="https://img.shields.io/badge/python-3.10%2B-3776ab?style=flat-square">
  <img alt="license" src="https://img.shields.io/badge/license-AGPL--3.0-b4653a?style=flat-square">
  <img alt="platform" src="https://img.shields.io/badge/platform-Termux%20%7C%20Linux%20%7C%20Docker-34d399?style=flat-square">
</p>

把手上的一堆 AI 服务商 API Key 收进一个网关:统一 OpenAI 兼容接口、多 Key 负载均衡、
失败自动切换、响应缓存、限流与额度监控,并配一个可视化控制台。

ChatBox、NextChat、Open WebUI 或自己的脚本,只需要把 `base_url` 指向本网关,
就能共享这一批受管理的高可用 Key —— 换 Key、加 Key、禁用坏 Key 都在控制台点几下,
客户端配置永远不用动。

> **开发者**: 恣桐

---

## 目录

| 章节 | 说明 |
|---|---|
| [核心特性](#核心特性) | 能做什么 |
| [从 GitHub 拉取并安装](#从-github-拉取并安装) | Termux / Linux 完整安装步骤 |
| [首次配置](#首次配置) | 打开控制台、添加 Key、接入客户端 |
| [使用](#使用) | 服务地址、请求头、管理接口 |
| [进阶部署](#进阶部署) | Docker、多 Worker、反向代理与开机自启 |
| [目录结构](#目录结构) | 代码布局 |
| [安全说明](#安全说明) | 密钥如何处理、如何暴露到局域网 |
| [常见问题](#常见问题) | 安装与运行中的坑 |
| [测试](#测试) | 如何验证安装 |
| [版本历史](#版本历史) | 变更记录 |

---

## 核心特性

| 能力 | 说明 |
|---|---|
| **多提供商接入** | openai / anthropic / google / azure / opencode / custom,统一路径与鉴权适配 |
| **6 种负载均衡** | 轮询、加权轮询、优先级、最少连接、响应时间、智能评分 |
| **失败自动切换** | 连续失败自动冷却与恢复,单请求最多切换 3 个 Key |
| **模型列表同步** | 自动拉取各提供商模型并统一格式,按 `服务商-模型` 前缀隔离重名 |
| **响应缓存** | 复用幂等 2xx 响应,降低重复调用成本(响应头 `x-relay-cache` 标记命中) |
| **多维限流** | IP / 全局 / Key RPM 限流 + 自适应 TPM(按 AIMD 动态调整) |
| **额度与告警** | 每日配额、错误率监控、额度耗尽自动禁用;持续性告警按天去重 |
| **多租户 Token** | 给下游客户端发独立凭证,带日额度、RPM、模型白名单、提供商限定 |
| **Key 安全管理** | AES-256-GCM 本地加密,明文不落盘、不写日志;接口敏感字段一律脱敏 |
| **Web 控制台** | 仪表盘 / Key / 模型 / 租户 Token / 日志 / 设置(7 个子页签),5 套主题,中英双语 |

---

## 从 GitHub 拉取并安装

以下步骤按 **Termux(Android)** 与 **普通 Linux** 分别标注,两种平台的命令差异只有
包管理器那一行。全程约 3 分钟。

### 0. 准备环境

**Termux**,先确认 Termux 来自 F-Droid 或 GitHub Release(应用商店版本已停止维护):

```bash
pkg update && pkg upgrade -y
pkg install -y git python
```

**Debian / Ubuntu**:

```bash
sudo apt update
sudo apt install -y git python3 python3-venv python3-pip
```

`cryptography` 在某些平台没有预编译轮子,会退化为从源码编译(需要 Rust 工具链,
要额外几分钟)。Termux 与 Debian/Ubuntu 都提供现成二进制包,推荐用包管理器装——
注意这一步和下一步的 `pip install -r requirements.txt` **可以共存**:pip 看到同版本
已安装会直接跳过。

```bash
# Termux
pkg install -y python-cryptography
# Debian / Ubuntu
sudo apt install -y python3-cryptography
```

**Python 版本要求:3.10 及以上**。代码中大量使用 `X | None` 与内置泛型
(`list[str]`),3.9 及更早版本会在导入阶段就报 `TypeError`。

```bash
python3 --version    # 需要 >= 3.10
git --version
```

### 1. 克隆仓库

```bash
# Android 上 Termux 的可写目录是 ~/,不要放在 /sdcard(不支持 Unix 权限)
cd ~
mkdir -p ~/工作目录 && cd ~/工作目录

git clone https://github.com/VerdGard/InterGate.git
cd InterGate
```

后续所有命令都在 `~/工作目录/InterGate` 目录内执行。**更新到最新版**:

```bash
cd ~/工作目录/InterGate
git pull --ff-only
./run.sh restart          # 代码更新后必须重启
```

> `data/`(数据库与主密钥)已在 `.gitignore` 中,`git pull` 不会覆盖你的 Key 与设置。

### 2. 安装依赖

```bash
python3 -m pip install -r requirements.txt
```

`requirements.txt` 锁定了已验证的版本区间:

```
fastapi>=0.141,<0.142
uvicorn>=0.52,<0.53
httpx>=0.28,<0.29
cryptography>=50.0,<51.0
```

**Debian / Ubuntu 24.04+ 会拦截系统级 pip 安装**(PEP 668 `externally-managed-environment`)。
两种处理方式,选其一:

```bash
# 方式 A(推荐): 项目内虚拟环境,不影响系统 Python。
# 加 --system-site-packages 是为了让 venv 复用上一步 apt 装的 cryptography;
# 若上一步没装,去掉该参数,让 pip 自己装。
python3 -m venv --system-site-packages .venv
.venv/bin/pip install -r requirements.txt
```

用方式 A 时,**每次开新终端先激活环境**,再执行 `./run.sh`——`run.sh` 内部调用的是
`python3`,激活后 PATH 会优先指向 venv:

```bash
source .venv/bin/activate
./run.sh
```

```bash
# 方式 B: 沿用系统环境(理解风险再用)
python3 -m pip install --break-system-packages -r requirements.txt
```

Termux 不受该限制,直接 `python3 -m pip install -r requirements.txt` 即可。

### 3. 给启动脚本执行权限

```bash
chmod +x run.sh
```

`run.sh` 需要可执行位;`git clone` 在部分文件系统(如 FAT32 挂载的 SD 卡)上会丢失
权限位,所以这一步不能省。

### 4. 启动

```bash
./run.sh              # 后台启动(默认)
```

正常输出形如:

```
  ✔  InterGate 已启动
  进程 PID  : 2309
  网关地址  : http://127.0.0.1:51234/v1
  控制台    : http://127.0.0.1:51235
  日志输出  : intergate.log
  停止服务  : ./run.sh stop
```

其余子命令:

| 命令 | 作用 |
|---|---|
| `./run.sh` / `./run.sh start` | 后台启动(已在运行时不会重复启动) |
| `./run.sh status` | 查看运行状态与地址 |
| `./run.sh restart` | 重启(改配置或更新代码后) |
| `./run.sh stop` | 优雅停止(SIGTERM 等待落库,超时才 SIGKILL) |
| `./run.sh backup` | 打包数据库与主密钥到 `backups/intergate-<时间戳>.tgz` |

> **首次启动会在 `data/` 下自动生成 `intergate.db` 与 `.master_key`(权限 0600)。**
> `.master_key` 是解密所有上游 Key 的唯一密钥,换机迁移时 **必须** 与数据库一起带走;
> 丢了它,库里的 Key 全部作废。日常请用 `./run.sh backup` 打包两者。

---

## 首次配置

### 1. 打开控制台

浏览器访问 `http://127.0.0.1:51235`。

- **未设置管理台密码时,只有本机(`127.0.0.1`)可访问**,手机之外连不上是正常现象。
- 想让局域网内其它设备访问,先在「设置 → 安全」设置管理台密码,再 `./run.sh restart`。
  设置密码后 Web 监听地址会从 `127.0.0.1` 切到 `0.0.0.0`。

### 2. 添加上游 Key

「Key 管理」→「+ 添加 Key」,选择提供商并粘贴密钥。若该提供商需要自定义地址
(如 Azure、自建中转、opencode),在 `Base URL` 里填写,留空则用内置默认地址。

添加后可以点「批量测试」验证各 Key 的上游连通性。Key 会立即以 AES-256-GCM 加密落盘。

### 3. 同步模型(可选但推荐)

「模型」→「同步模型」。网关会向每个 Key 的上游 `/models` 拉取模型清单,统一格式并推断
能力标签(chat / vision / reasoning / tools / embedding ...)。默认每 60 分钟自动同步一次。

同步后模型对外暴露为 `服务商名-真实模型名`(例如 `日日新-deepseek-v4-flash`),不同服务商
或不同 `base_url` 的同名模型自动加序号隔离,调用时网关再回写真实模型名。

### 4. 接入客户端

在「设置 → 数据与接入」可以一键复制各客户端配置模板。核心只有两项:

```
base_url = http://<网关IP>:51234/v1
api_key  = <网关 Key>       # 未配置网关 Key 时可以随便填,配置了就必须填对
```

配置了网关 Key 后,客户端请求需带 `Authorization: Bearer <网关 Key>`。

---

## 使用

### 服务地址

| 服务 | 默认地址 | 说明 |
|---|---|---|
| 代理网关 | `http://0.0.0.0:51234` | OpenAI 兼容 API(`/v1/chat/completions`、`/v1/models`、`/v1/embeddings` …) |
| Web 控制台 | `http://127.0.0.1:51235` | 设置密码后变为 `0.0.0.0:51235` |

两个端口都可以在「设置 → 网关」里改,改完需要重启。

### 请求头扩展

| 请求头 | 作用 |
|---|---|
| `x-relay-provider: openai` | 强制指定提供商(不接受该提供商以外的 Key) |
| `x-relay-key: 名称或ID` | 强制指定某个上游 Key;越界时返回 `403` 而非静默失败 |
| `x-relay-cache` | 响应头:缓存命中返回 `HIT`,未命中 `MISS` |

### 管理接口

均需携带网关 Key:

| 路径 | 内容 |
|---|---|
| `/relay/stats` | 运行统计(Key 数量、今日请求/错误/token、缓存命中率) |
| `/relay/report` | 额度报表(各 Key 用量 + 最近告警) |
| `/relay/version` | 版本信息 |
| `/relay/cache` | 缓存统计 |
| `/relay/metrics` | Prometheus 文本格式指标,可直接接 Grafana |

> **v1.1.3 起**:未配置网关 Key 时,上述管理接口一律返回 `401`(不再匿名放行);
> 代理接口 `/v1/*` 与健康检查 `/health`、`/healthz`、`/ping` 不受影响。
> 租户 Token 只能代理调用,不能访问管理接口。
> 需要抓 `/relay/metrics` 的监控脚本,请先在「设置 → 网关」配置主网关 Key。

### 多租户

「设置 → 安全」开启「多租户 Token 体系」后,「租户Token」页可给每个下游客户端发独立凭证:

- 独立日额度(美元),超限直接 `403`;
- 独立 RPM 限流;
- 模型白名单、提供商限定;
- 用量按 Token 独立累计,可单独重置。

适合把网关共享给多人或对外提供服务时做隔离。

---

## 进阶部署

### Docker

```bash
docker compose up -d --build
```

`docker-compose.yml` 已映射两个端口,并把 `./data`(密钥与数据库)与 `./backups` 挂到容器内。

首次启动可用环境变量 `WEB_PASSWORD` 设置管理台密码:

```bash
WEB_PASSWORD='你的密码' docker compose up -d
```

> `WEB_PASSWORD` **只在库里还没有密码时生效**(首次初始化)。之后改密码请在控制台
> 「设置 → 安全」里改;想重置为环境变量值,需要先清掉 `data/intergate.db` 里的
> `user_settings`(会一并丢失其它设置)。

镜像内 `INTERGATE_DATA_DIR=/app/data`,数据落在挂载卷里,容器重建不丢。
未设置管理台密码时 Web 只监听容器内的 `127.0.0.1`,从宿主机访问不到 ——
所以容器部署**必须**设置密码。

### 多 Worker

「设置 → 网关 → Worker 进程数」调到 >1 后重启,网关端口由 N 个 worker 并行服务,
Web 控制台与模型同步仍在主进程。

多进程下各 worker 的缓存与限流计数器彼此独立,会让实际额度放大 N 倍。需要跨进程一致时,
打开「缓存与限流」里的 **共享缓存(多Worker)** 与 **共享限流(多Worker)**(基于 SQLite,
并发很高时会有写锁竞争,单进程场景无需开启)。

### 反向代理

网关本身不处理 TLS。要暴露到公网,建议用 Nginx/Caddy 反向代理并终止 TLS:

- **必须**关闭代理缓冲,否则 SSE 流式响应会被攒到最后一次性下发:
  `proxy_buffering off;`(Nginx)
- 流式响应已内置 15 秒 `: keepalive` 注释心跳,可避免中间层判定连接空闲后断开。
- 网关已忽略并剥离客户端的 `X-Forwarded-For` / `Via` 等链路头,不会透传给上游。

### 开机自启(Termux)

Termux 没有 systemd,用 `~/.termux/boot/` 脚本(需安装 `Termux:Boot` 应用):

```bash
mkdir -p ~/.termux/boot
cat > ~/.termux/boot/intergate.sh <<'EOF'
#!/data/data/com.termux/files/usr/bin/sh
termux-wake-lock
cd ~/工作目录/InterGate && ./run.sh
EOF
chmod +x ~/.termux/boot/intergate.sh
```

`termux-wake-lock` 用于防止系统休眠时挂起进程。同时建议在 Android 设置里
把 Termux 的电池优化设为「不限制」。

---

## 目录结构

```
InterGate/
├── main.py                  # 入口(同时启动网关 + Web + 后台任务)
├── run.sh                   # 一键启动/停止/状态/备份脚本
├── gateway.py               # 代理网关(路由/鉴权/缓存/限流/失败切换/SSE/用量)
├── webapp.py                # Web 管理 API
├── web/
│   ├── index.html           # 控制台单页(含 5 套主题)
│   ├── manifest.json        # PWA 清单
│   └── sw.js                # Service Worker
├── config/
│   ├── constants.py         # 常量(端口/策略/路径/提供商地址)
│   ├── settings.py          # 用户设置与敏感字段落盘策略
│   └── pricing.py           # 模型价格表与费用估算
├── crypto/aes.py            # AES-256-GCM 密钥加解密
├── db/database.py           # SQLite 存储 + 后台批量写
├── models/                  # ApiKey / ApiToken / RequestLog
├── providers/               # 提供商识别 + 上游 httpx 转发
├── services/                # key_manager / load_balancer / rate_limiter /
│                            # cache / quota / sync / token_manager / patrol …
├── data/                    # 运行时数据(自动创建):.master_key + intergate.db
├── backups/                 # ./run.sh backup 产物
├── tests/                   # pytest 套件 + 两个冒烟脚本
└── SECURITY-AUDIT-1.1.3.md  # v1.1.3 安全审计与修复报告
```

---

## 安全说明

- **API Key 加密存储**:AES-256-GCM,主密钥 `data/.master_key`(权限 0600)。
  上游 Key 明文仅在转发时临时解密,不落盘、不写日志。
- **管理台密码**:PBKDF2-SHA256 加盐哈希存储,比对用 `hmac.compare_digest`;
  登录 token 24 小时有效,登录接口 60 秒内 5 次失败即临时锁定。
- **接口脱敏**:管理 API 的敏感字段(GET 与 PUT 的响应)一律脱敏,只保留首尾各 4 字符,
  长度 ≤12 整体打码。需要明文走 `/api/settings/secret/{field}` 单独取;
  回传脱敏值不会覆盖原配置。
- **网关鉴权**:默认不鉴权(局域网内均可调用代理接口)。建议配置主网关 Key 后再暴露;
  配置后支持按权限拆分的附加网关密钥(full / readonly / 限定模型)。
- **管理接口**:`/relay/*` 必须携带有效网关 Key,匿名请求与租户 Token 均被拒绝(401)。
- **缓存隔离**:响应缓存按「租户 + 凭证 + 提供商」隔离,不同租户的相同提问不会互相命中。
- **配置导出**:导出文件里的密钥是**明文**(为了能跨机器还原,密文依赖本机主密钥),
  导出后请当作密码文件保管,用完即删。
- **升级提醒**:历史上的 `InterGate.zip` 等归档若包含 `data/.master_key` 与
  `intergate.db`,其中的上游 Key 应视为已泄露 —— 请轮换相关 API Key。
- 生产环境请做好网络访问控制,并遵守各 AI 服务商的使用条款。

---

## 常见问题

<details>
<summary><b>启动报 <code>Errno 98 address already in use</code></b></summary>

端口被别的程序占了,或者上一次的进程没退干净:

```bash
./run.sh status     # 看是本程序在跑,还是端口被别人占用
./run.sh stop       # 停掉残留进程
./run.sh            # 重新启动
```

`run.sh` 用 `connect` 而不是 `bind` 判断端口占用:51234/51235 落在 Linux 临时端口段内,
别的程序的出站连接可能恰好占用同号端口,用 `bind` 判断会把「没在运行」误判成「已在运行」。
</details>

<details>
<summary><b>执行 <code>./run.sh</code> 提示 <code>Permission denied</code></b></summary>

```bash
chmod +x run.sh
```
</details>

<details>
<summary><b>控制台在手机上打得开,局域网其它设备打不开</b></summary>

未设置管理台密码时 Web 只监听 `127.0.0.1`。到「设置 → 安全」设置管理台密码,
然后 `./run.sh restart`,监听地址会切到 `0.0.0.0`。
</details>

<details>
<summary><b>客户端报 401 / 提示未授权</b></summary>

配置了网关 Key 后,客户端必须带 `Authorization: Bearer <网关 Key>`。
带的是租户 Token 时,只能调用 `/v1/*` 代理接口,访问 `/relay/*` 会被拒。
</details>

<details>
<summary><b>返回 503 <code>没有可用的上游 Key</code></b></summary>

所有候选 Key 都不可用:可能全被停用、正在冷却,或者该模型没有对应的 Key。
到「Key 管理」看状态点颜色,并确认「模型」页里该模型处于开启状态。

若错误是 `403 密钥无权指定上游 Key`,说明请求带的 `x-relay-key` 指向了提供商边界
之外的 Key(租户限定了提供商,或请求显式带了 `x-relay-provider`)。
</details>

<details>
<summary><b>流式响应卡住 / 最后一次性返回</b></summary>

通常是反向代理开了缓冲。Nginx 需要 `proxy_buffering off;`,
其它代理请关闭响应缓冲,或直接走直连端口。
</details>

<details>
<summary><b>换手机 / 重装 Termux,Key 全没了</b></summary>

迁移时必须同时带走 `data/intergate.db` 和 `data/.master_key`。
只搬数据库会因为缺少主密钥而无法解密,库里的 Key 等同作废。
日常用 `./run.sh backup` 打包,恢复时把 `data/` 整目录放回原处。
</details>

<details>
<summary><b>装 <code>cryptography</code> 时卡在编译 Rust</b></summary>

说明 pip 在从源码构建。改用包管理器提供的二进制包:

```bash
pkg install -y python-cryptography          # Termux
sudo apt install -y python3-cryptography    # Debian / Ubuntu
python3 -m pip install -r requirements.txt  # 再补齐其余依赖
```
</details>

<details>
<summary><b>Debian / Ubuntu 报 <code>externally-managed-environment</code></b></summary>

见 [安装依赖](#2-安装依赖),用 venv 或加 `--break-system-packages`。
</details>

---

## 测试

安装完成后可以跑一遍测试确认环境正常(不需要网络,也不会污染 `data/`):

```bash
python3 -m pytest tests/ -q          # 完整套件,113 项
python3 tests/unit_smoke.py          # 纯逻辑冒烟,不依赖网络
python3 tests/gateway_smoke.py       # 网关 + Web 集成冒烟
```

测试覆盖网关请求流程、缓存、限流、负载均衡、密钥管理、租户 Token、多 Worker 共享状态,
以及主题配色对比度(`tests/test_theme_contrast.py` 直接解析 `web/index.html` 的 CSS 变量,
对每套主题逐对校验 WCAG)。

`tests/test_regressions.py` 收录了历次审计中每个缺陷的回归用例。审计详情见
[SECURITY-AUDIT-1.1.3.md](SECURITY-AUDIT-1.1.3.md)。

---

## 版本历史

### v1.1.4 (2026-11-25)

> 第二轮审计: 6 个后端缺陷 + 主题适配问题。所有修复附回归用例
> (`tests/test_regressions.py` 16–21、`tests/test_theme_contrast.py`)。

#### 安全 / 正确性修复

| # | 级别 | 问题 | 影响 |
|---|---|---|---|
| 1 | P0 | `PUT /api/settings` 回传敏感字段明文 | 每次保存设置, 网关 Key / JWT 密钥 / Webhook Secret / Telegram Token 明文进入响应体与浏览器缓存 |
| 2 | P1 | `x-relay-key` 越过提供商边界 | 限定 openai 的租户可强制命中 anthropic 等其它提供商的 Key |
| 3 | P1 | 上游 HTTP 方法被改写 | 所有 GET 被当成流式并改写成 POST, `GET /v1/models` 类上游调用 405/404 |
| 4 | P2 | `/v1/models` 泄露内部字段 | 下游可读到上游 `base_url`、Key id(`source_keys`), 可枚举上游拓扑 |
| 5 | P2 | `sw.js` / `manifest.json` 需要鉴权 | 设置管理密码后浏览器注册 SW/读取 manifest 均 401, PWA 装不上、离线缓存失效 |
| 6 | P2 | 网关密钥用 `==` 比较 | 逐字节比较可泄露密钥前缀长度, 改为 `hmac.compare_digest` |

#### 主题适配修复

- **前景/填充语义分离**: 新增 `--accent-ink` / `--accent2-ink` / `--green-ink` / `--red-ink` /
  `--yellow-ink` 文字令牌。此前高饱和填充色直接当文字色, 中文小字在浅色/羊皮纸上
  只有 2.2–3.7:1(tag、能力徽标、分区标题、链接、错误文本)。
- **主按钮对比度**: 新增 `--accent-grad-a/b` 与 `--on-accent`。原 `accent→accent2` 渐变上
  白字在墨海仅 2.1:1、羊皮纸 4.3:1、深色 3.7:1。
- **开关可见性**: 新增 `--switch-on` / `--switch-knob-on`, 并加深浅色系关闭态轨道
  (`#cbd5e1`→`#8492a6` 等)。原白滑钮在浅色轨道上只有 1.5:1。
- **状态点可辨**: 浅色/羊皮纸的 `--green`/`--red`/`--yellow` 加深, 状态点/指示灯
  从 2.2–2.8:1 提升到 4.5:1 以上。
- **图表配色**: 新增 `--chart-2`, 数据点描边改用 `--bg`。原写死的 `#f59e0b` 在浅色主题
  只有 2.1:1, 数据点描边固定 `#0b0f1a` 在浅色主题下是黑环。
- **墨海 `color-scheme`**: 墨海是深色主题但只判断了 `resolved==='dark'`, 日期选择器/
  滚动条/原生下拉面板会渲染成白底。
- **首帧主题预置**: 在 `<style>` 之前内联脚本先写 `data-theme`, 消除浅色/羊皮纸
  用户每次加载的深色闪烁(FOUC)。
- **占位文字**: 显式 `::placeholder{color:var(--muted)}`, 不再依赖浏览器按系统配色推导。
- 移除硬编码 `#fff`/`#0b0f1a` 文字与描边色, 全部收敛到令牌。

#### 主题精简

- **移除「液态玻璃」主题**: 该主题依赖 `backdrop-filter` 与半透明面板叠加,
  在低版本 Android WebView / 部分厂商浏览器上渲染不一致(模糊失效、面板发灰、
  文字对比度随背景波动), 且其半透明底色无法用静态对比度断言覆盖。
  现保留 **自动 / 浅色 / 深色 / 墨海 / 羊皮纸** 五套稳定主题。
  旧版把 `ig_theme` 存成 `glass` 的用户, 加载时自动回落到「自动」, 不会出现样式丢失。

### v1.1.3 (2026-10-31)

> 安全审计与缺陷修复版本。对整个代码库(约 8200 行 Python + 3240 行控制台)做了一轮
> 定向审计, 逐项复现并修复 15 个缺陷, 其中 4 个为 P0。所有修复均附带回归用例。

#### 新功能与界面

- **禁用自动关闭 Key(运行时开关)**: 新增设置项 `auto_disable_enabled`(默认开启, 保持原行为)。关闭后, 上游失败、认证失败、额度耗尽仅记录失败计数与告警, 不再自动将 Key 置为 ERROR/EXHAUSTED 或进入冷却; 手动停用 Key 不受影响。开关经共享 settings 注入 `KeyManager`/`QuotaMonitor`, 控制台修改即时生效, 无需重启。
- **设置页拆分为 7 个子页签**: 原 11 张卡片堆叠的单页拆分为「通用 / 网关 / 安全 / 缓存与限流 / 告警与日志 / 价格 / 数据与接入」, 页签位置记忆(localStorage), 所有卡片内容保留。
- **新增「墨海」「羊皮纸」主题**: 深邃蓝黑低刺激夜间主题与暖色护眼浅色主题, PWA 状态栏颜色分别适配。
- **全主题视觉细节打磨**: 文字选中色、键盘焦点态(`:focus-visible`)、细滚动条(webkit + Firefox)、卡片阴影过渡、按钮按压反馈。

#### 安全修复 (P0)

- **租户鉴权引用未定义变量, 限定提供商的租户请求 100% 500**: `_handle()` 中租户的
  「提供商限定」检查读取 `provider`, 而其赋值在该检查之后, 触发 `UnboundLocalError`。
  未限定提供商的租户因短路求值侥幸逃过。现将提供商解析前移到租户检查之前。
- **响应缓存跨租户串数据**: 缓存键仅由 `(method, path, body)` 构成, 不同租户发出相同
  提问会命中同一份缓存, 直接读到他人对话内容。现缓存键加入「租户 + 凭证 + 提供商」维度
  (`cache.make_key` 新增 `scope` 参数, 内存缓存与 SQLite 共享缓存同步修改)。
- **管理接口在网络内匿名可读**: 未配置主网关 Key 时 `_authorize()` 对未带凭证的请求
  返回 full 权限, 而监听地址默认 `0.0.0.0`, 局域网内任何人可读取 `/relay/report`
  (含全部 Key 名称 / base_url / 状态) 与运行统计。现匿名请求标记为 `anonymous`,
  管理接口一律拒绝; 代理接口保持开放, 不影响现有客户端。
- **流式响应被误判为流结束, 长思考模型返回空流**: 原实现在 `asyncio.wait_for(gen.__anext__(), 15)`
  超时后发送心跳并继续循环, 但 `wait_for` 超时会取消 `__anext__` 并关闭异步生成器,
  下一次调用抛 `StopAsyncIteration` 直接 `break`。o1 / deepseek-r1 等首 token 前思考
  超过 15 秒的场景必然中断, 且仍记录为成功。现改为独立读取任务 + 队列等待, 心跳不再
  终止上游流。

#### 安全修复 (P1/P2)

- **租户 Token 越权读取管理接口**: 租户 Token 被赋予 `full` 权限, 可访问 `/relay/report`
  等管理端点。现签发 `permission: proxy`, 仅允许代理调用。
- **一处开关操作导致密钥明文落盘**: `/api/gateway/toggle` 用 `to_dict()` 而非
  `to_persist_dict()` 写库, 点一次「暂停/开启网关」就把网关 Key / JWT 密钥 /
  Webhook Secret / Telegram Token 以明文写入 SQLite, 破坏「明文不落盘」的安全模型。
- **管理 API 明文回传全部敏感字段**: `/api/settings` 直接返回内存中的明文。
  现统一脱敏(仅首尾各 4 字符, 长度 ≤12 整体打码), 新增 `/api/settings/secret/{field}`
  按需取单个明文; 前端收到的脱敏值原样回传时后端会丢弃, 不会把掩码写入配置。
- **附加网关密钥被一次保存清空**: 后端 GET 只返回 `key_masked` 并删除 `key`,
  前端把整个对象回传 PUT, 后端按空串加密后被过滤, 结果点一下「启用/停用」即清空
  全部附加密钥。现回传时按 `id` / `key_masked` 复用库中旧密文。
- **配置导出/导入不对称**: 导出的是密文, 导入按明文处理 —— 换机后上游 Key 全部解密失败
  变为空, 而旧租户 Token 以密文形式仍可鉴权。现导出为明文并标注
  `format: intergate-config/2`; 旧格式密文无法解密时跳过并在 `skipped` 中报告,
  不再静默写入空值。导出同时补齐附加密钥 / 模型开关 / 价格覆盖的还原。

#### Bug 修复

- **控制台"无法连接后端"**: i18n 英文词条中遗留连续双逗号导致主脚本块整体解析失败——页面可渲染但所有 API 请求/事件绑定失效。移除多余逗号, 并经 esprima 对线上脚本做语法校验确认修复。
- **一条非法日志丢弃整批写库**: 批量写用单个 `try` 包住三类操作, 且 `model` 列
  `NOT NULL` 而无 model 的请求(如 `/v1/models`)写入 `None`, 一条记录违反约束就导致
  同批次的请求日志、日统计、Key 状态写回全部丢弃。现三类写独立提交, 整批失败时
  降级逐条重试, 只丢弃真正非法的单条。
- **在途请求成功覆盖管理动作**: `record_success()` 无条件将 Key 置为 ACTIVE,
  管理员手动停用或额度耗尽后, 一条并发中的成功请求即可将其复活。现仅
  `ERROR`(运行时冷却)可被成功请求解除。
- **自适应 TPM 限流失效**: 记账用 `tokens // (limit//60)` 的「秒当量」, 却与 token 数
  比较, 量纲不一致 —— 实测连续 20 万 token 一次未拦。现统一按 token 记账。
- **AIMD 降档按请求数触发**: 单位修正后限流真正生效, 即暴露窗口饱和期间每个请求都会
  触发一次乘性下调, 35 个超限请求即可把上限从 10 万压到 339(下限)。现降档加入 60 秒冷却,
  按「拥塞事件」而非「请求数」触发。
- **转发丢失查询串**: 路由只取 path, `?alt=sse`、`?api-version=` 等参数被静默丢弃
  (`_join_base_and_path` 中的 query 处理实为死代码)。现查询串参与转发。
- **Anthropic 上游鉴权头错误**: 统一写入 `Authorization: Bearer`, 而 Anthropic 要求
  `x-api-key`。现按提供商写入, 并在客户端未带时补 `anthropic-version`; 同时不再把
  `anthropic-version` 透传给其它上游, 也不再转发 `x-forwarded-*` / `via` 等链路头。
- **额度耗尽告警风暴**: 额度耗尽后每个后续请求都写一条告警并推送一次 webhook
  (实测 30 次请求 → 29 条告警 + 29 次推送)。现按 (类型, Key) 每自然日只告警一次。

#### 兼容性说明

- **行为变更**: 未配置网关 Key 时, 管理接口 `/relay/*` 由「匿名可读」改为 `401`。
  代理接口 `/v1/*` 与健康检查不受影响。依赖匿名抓取 `/relay/metrics` 的监控需补配网关 Key。
- **行为变更**: `/api/settings` 敏感字段改为脱敏返回, 直接读该接口取值的外部脚本需改用
  `/api/settings/secret/{field}`。
- **数据兼容**: 旧版配置导出文件仍可导入, 但其中跨机不可解密的 Key/Token 会被跳过
  并计入 `skipped`。

#### 升级提醒

`InterGate.zip` 等历史归档若包含 `data/.master_key` 与 `intergate.db`, 其中的上游 Key
应视为已泄露 —— 本次修复只阻断新的泄露路径, 不回收已外流的凭据, 请轮换相关 API Key。

### v1.1.2 (2026-08-29)

> 安全加固 + 多租户 + 可观测性大更新: 修复 P0 安全短板, 重构敏感字段落盘,
> 新增多租户 Token 额度体系、后台健康巡检、跨 Worker 共享状态、SSE 保活、
> 失败审计、Telegram 推送、配置导入导出、国际化等。

#### 安全加固 (P0)

- **管理台密码加盐哈希**: 明文改为 PBKDF2-SHA256 加盐哈希存储, 旧明文首次登录自动迁移; 比对用 `hmac.compare_digest` 防时序攻击。
- **敏感字段落盘 AES 加密**: 网关 Key、附加网关密钥、Webhook Secret、Telegram Bot Token、JWT 密钥落盘时统一 AES-256-GCM 加密(`enc$` 前缀), 内存保留明文供热路径比对, 明文不再落盘。

#### 安全修复(多租户)

- **Token 轮换后旧 Token 仍可鉴权(P0)**: `update()` 轮换 Token 时误删新 hash 而残留旧明文 hash, 旧 Token 在轮换后依然有效。现先移除旧明文 hash 再登记新 hash。
- **鉴权索引键类型不一致**: `add()` 误用密文做索引键, 而 `resolve()`/重复检查用 hash(明文), 导致重复明文检测与 O(1) 查找失效(退化为全表解密扫描)。统一为 hash(明文)。
- **删除 Token 索引残留**: `delete()` 现同步清理索引, 防止残留指向已删除的 Token。
- **重启后索引预建**: 加载 Token 时预建 hash 索引, 重启后首次鉴权不再全表解密; 解密失败的 Token 不入索引。
- **重复明文拦截**: 创建/轮换为已存在的明文 Token 时拒绝并返回 400(此前静默成功)。

#### 新功能

- **多租户 Token 体系**: 为每个下游客户端分配独立 `ig-xxx` Token, 支持独立日额度(美元)、请求限流、模型白名单、提供商限定; 按 Token 累计用量并自动拒绝超限; Web 控制台新增「租户Token」管理页。
- **后台健康巡检 + 自动熔断**: 周期探测各上游 Key 连通性, 连续失败自动冷却撤出负载池, 到期自动恢复; 控制台可查看巡检状态/手动触发。
- **JWT 网关鉴权(HS256)**: 可选配置签名密钥, 接受短期 JWT 作为访问凭证, 便于令牌轮换。
- **SSE 心跳保活**: 流式响应 15s 无数据自动发送 `: keepalive` 注释, 防止客户端/中间层误断。
- **失败请求审计**: 可选开启, 记录失败请求体摘要, 便于排查。
- **Telegram 告警推送**: 在 Webhook 之外新增 Telegram Bot 推送通道, 支持测试推送。
- **配置导入/导出**: 一键导出完整配置(设置/Key/价格覆盖/网关密钥/租户/模型开关)为 JSON, 可多端迁移导入。
- **费用导出**: 近 7/30/90 日按 Key 分组的费用 CSV 导出。

#### 架构优化

- **多 Worker 共享状态(可选)**: 新增 SQLite 共享缓存与共享限流计数, 解决多进程下缓存重复、限流额度放大问题; 单进程(默认)仍用内存实现。
- **游标分页**: 日志接口支持 `before_ts` 游标分页, 规避深翻页 OFFSET 全表扫描。
- **上限可配置**: 上游响应体/请求体上限由设置页配置。
- **Prometheus 构建信息指标**: 新增 `intergate_build_info`(版本+实例主机)。

#### Web 控制台

- **告警中心**: 仪表盘告警卡片支持「全部确认」「清空」。
- **健康巡检展示** / **配置导入导出按钮** / **费用导出按钮** / **Telegram/JWT/共享状态设置** / **中英语言切换**。

### v1.1.1 (2026-08-27)

> 面向个人使用的稳定性、可观测性与 UI 优化:清理死代码、补齐运行时缺失的
> 后台任务、增加优雅关闭与 Prometheus 指标,并优化控制台展示。

#### 优化 / 修复

- **删除未使用的死代码**:移除 `services/security.py`(JWT/自签名证书,全项目未引用且依赖未安装)与 `services/connection_pool.py`(asyncpg/aiosqlite,未引用且依赖未安装),消除误导与潜在 import 崩溃。实际鉴权由 Web 控制台的 HMAC token 承担,连接池由 httpx 承担。
- **日志自动清理生效**:新增后台 `prune_loop` 定时任务(每小时一次),按 `log_retention_days` / `max_log_entries` 裁剪 `request_logs`,修复"配置了保留策略但从未执行、请求日志表无限膨胀"的问题。
- **优雅关闭**:单进程/多进程/worker 退出时统一冲刷后台批量写队列(`flush_now`)并关闭上游连接池(`aclose`);`run.sh stop` 改为先 `SIGTERM` 等待、超时才 `SIGKILL`,避免 `kill -9` 绕过冲刷导致丢失未落库的日志/统计。
- **TPM token 估算增强**:`_estimate_tokens` 现覆盖多模态数组(取 text 片段、图片/音频按固定当量计入)与 `prompt`/`input` 字段,AIMD 限流记账更接近真实用量。
- **批量测试并发化**:「测试全部 Key」由串行改为 `asyncio.gather` 并发,Key 多时大幅提速。
- **Anthropic 模型可见**:同步时为 anthropic Key 注入内置 Claude 模型清单(Claude 无 `/models` 接口),使 Claude 模型能出现在模型列表与路由中。
- **模型能力推断增强**:`infer_capabilities` 新增 `vision`(视觉)、`reasoning`(推理)、`tools`(函数调用)标记,并扩展国产模型识别。

#### Web 控制台

- **能力徽标紧凑化**:模型列表的 `chat`/`vision`/`reasoning`/`tools` 等能力标签由长文字改为单字母彩色小图标(悬停显示全称),解决能力过多时占用大量横向空间、UI 拥挤的问题。
- **用量趋势三档切换**:趋势图改为「24小时 / 7日 / 1月」三档。24 小时按小时聚合(基于请求日志),7 日 / 1 月按日聚合。
- **趋势曲线渲染性能优化**:单次遍历完成极值与汇总计算,数据点与横轴标签按点数自适应抽稀(最多约 30 个数据点),避免点过多时 DOM 膨胀导致卡顿。
- **Key 管理按 base_url 聚合**:同一「提供商 + 地址」下的多个 Key 归为一组紧凑展示,支持组内单个 Key 独立启停、组头 `+` 快捷添加同地址 Key。较原多列大表格大幅精简。
- **设置页「使用方式」地址去重**:修复地址列表因 `clientTemplates` 误带 `addr-list` 类被批量填充、导致地址显示两遍的问题,地址容器与客户端模板容器分离。
- **日志日期输入精简**:未选择日期时隐藏浏览器默认 `mm/dd/yyyy` 占位文字(聚焦或已选时显示),减少日志筛选栏 UI 臃肿。
- **仪表盘地址卡片防重叠**:地址链接改为 `flex` 占满 + 超长省略号,复制按钮固定在右侧,不再与地址文字重叠。
- **编辑 Key 的眼睛按钮修复**:显示/隐藏密钥按钮改为 `top/bottom` 约束定位,严格包裹在输入框内部,不再超出输入框边界。
- **Key 三点菜单遮挡修复**:更多菜单打开时挂载到 `document.body` 以视口定位(脱离带 `backdrop-filter` 的祖先容器),并做边界避让,不在容器边缘被裁剪。

#### 主题

- **底部导航悬浮胶囊**:移动端底部导航由贴底通栏改为悬浮胶囊样式(左右留边距、圆角、投影 + 背景模糊),并针对深色/浅色主题分别适配 `--nav-bg` 背景色。

#### 新功能

- **Prometheus 指标端点** `/relay/metrics`:输出标准 Prometheus 文本格式(Key 总数/可用数、今日请求/错误/token、缓存命中、运行时长,以及按 Key 标签的用量),可直接接入 Prometheus + Grafana。需网关 Key 鉴权。

### v1.1 (2026-08-25)

> 相对原版的大版本更新：新增多 Worker 并发、模型服务商前缀、自适应用量控制，
> 并完成大规模性能优化与若干 Bug 修复。

#### 新功能

- **多 Worker 并发模式**：网关可多进程并行服务，显著提升并发吞吐；Web 控制台、模型同步在主进程统一管理。
- **模型对外暴露 ID 加服务商前缀**：`/v1/models` 返回的模型 ID 形如 `日日新-deepseek-v4-flash`、`DeepSeek-deepseek-v4-flash`，一眼可知来源服务商；不同服务商 / 不同 `base_url` 的模型彼此隔离，重名模型自动唯一化，互不干扰。
- **调用自动路由到对应服务商**：AI 客户端用带前缀模型名调用时，网关自动反解析并精确路由到提供该模型的那个 Key（相当于点对点隔离）；上游请求自动回写真实模型名，日志/统计/费用均按真实模型记价，不受前缀影响。
- **自适应 TPM 用量控制（AIMD）**：以"乘性减、加性增"动态调整每个 Key 的每分钟 token 上限，冷启动宽松、触发限流后自动降速并逐步收敛。
- **负载均衡轮询升级**：轮询改为按"服务商 + 端点 + 分组"维护独立游标，同名 / 同端点的多个 Key 真正轮流使用，避免一直固定选中第一个；候选 Key 增删或状态变化时自动重建游标。
- **上游连接池可配置**：连接数 / 空闲保持可调节，适配不同上游与并发规模。
- **告警持久化**：额度耗尽、错误率过高等历史告警重启后不再丢失。
- **Web 控制台一键重启**：修改端口 / 并发 / 连接池等需重启生效的设置后，页面提示并可直接一键重启服务，无需手动到终端操作。

#### 性能优化

- **后台批量异步写库**：请求日志、统计、用量写回不阻塞事件循环，攒批一次性落库，高并发下吞吐大幅提升。
- **SQLite 开启 WAL 模式**：读写并发显著改善，多进程下写锁不再相互阻塞，避免繁忙报错。
- **请求体单次解析**：模型名 / 流式标记 / token 估算复用同一份解析结果，降低大请求的 CPU 开销。
- **概览聚合走缓存**：仪表盘、健康检查的今日统计带短时缓存，不再每次全表扫描日志。
- **鉴权热路径零读库**：网关密钥校验走内存缓存，控制台改动即时生效，每请求省去一次数据库读取。
- **限流按 token 加权记账**：高 token 请求一次生效，替代原先逐条叠加。
- **负载均衡延迟记录裁剪优化**：历史样本裁剪避免无效拷贝。

#### Bug 修复

- **Key 管理页"今日用量"跨天显示错误**：昨天用过、今天还没使用时会错误显示昨日残留用量，现按天正确归零。
- **统计落库后读取不到（WAL 快照不可见）**：改用独立写连接，保证读到的始终是已落库的最新数据。
- **Key 自动恢复偶发死锁**：冷却过期的 Key 在自动恢复时不再因重复加锁而卡死。

#### 测试

- 新增完整自动化测试套件：覆盖网关请求流程、缓存、限流、负载均衡、密钥管理等，替代原先仅有的冒烟脚本。
- 适配异步批量写语义，保证行为断言可靠。
- 全量回归：`pytest` 71 项 + 冒烟 62 项全部通过。

### v1.0 (初始版本)

首次发布，基础功能：多提供商代理、6 种负载均衡策略、失败自动切换、模型同步、响应缓存、多维限流、额度告警、Key 加密管理、Web 控制台。

---

## LICENSE

本项目采用 **GNU Affero General Public License v3.0 (AGPL-3.0)**。

> **开发者**: 恣桐 (InterGate Contributors)
> **版权年份**: 2026

#### 核心版权条款（copyleft · 必须开源改版）

1. **允许使用与修改**：任何人均可自由使用、复制、修改、分发本软件。
2. **改版必须开源（强 Copyleft）**：非本项目作者发布、自行修改后的代码，必须以
   AGPL-3.0（或兼容的开源许可证）公开其改版后的完整源代码，包括通过网络/服务端
   形式对外提供的场景（详见 AGPL-3.0 第 13 条「远程网络交互」条款）。
3. **保留署名**：修改或分发时必须保留原作者（恣桐）的版权声明与署名，不得删除。
4. **禁止闭源衍生**：不得将本软件（或其修改版）用于闭源商业分发，违反者将自动
   丧失本协议授予的权利。

完整许可证全文见 [LICENSE](LICENSE)（GNU AGPL v3.0）。
