# SOOJOY.AI · AI 自动化渗透测试平台｜AI Agent 渗透测试 · 容器化 Kali · 九章客户报告 · 内网横向 · 反弹 Shell · 无障碍模式｜Windows / 飞牛 fnOS 一键部署 · 开源自托管

SOOJOY.AI 是一套开源自托管的 **AI 渗透测试平台**（AI pentest platform）：把已授权目标交给 AI Agent，它会自动完成信息收集、漏洞扫描、nmap / sqlmap / ffuf / nuclei / hydra 等工具编排、漏洞验证与九章客户报告撰写。提供终端式 Web 控制台与无障碍对话模式（支持语音输入），覆盖内网横向渗透、反弹 Shell 会话管理、攻防技能库扩展、白名单授权护栏、邮件与电话报告通知、在线 OTA 热更；Windows 一行命令安装（轻量版免 Docker，全量版 WSL2 + Docker），也可在飞牛 fnOS 上用 Docker Compose 部署。

<details>
<summary>多语言标题 / Multilingual titles</summary>

| 语言 | 标题 |
| --- | --- |
| 简中 | SOOJOY.AI · AI 自动化渗透测试平台｜AI Agent 编排 · 容器化 Kali · 九章客户报告 · 内网横向 · Windows/fnOS 一键部署 |
| 繁中 | SOOJOY.AI · AI 自動化滲透測試平台｜AI Agent 編排 · 容器化 Kali · 九章客戶報告 · 內網橫向 · Windows/fnOS 一鍵部署 |
| 英 | SOOJOY.AI · AI-Orchestrated Penetration Testing Platform — Containerized Kali, Automated 9-Chapter Reports, Lateral Movement, One-Click Windows/NAS Deploy |
| 日 | SOOJOY.AI · AI 自律型ペネトレーションテスト基盤｜コンテナ型 Kali・9章レポート自動生成・横展開・Windows/NAS ワンクリック導入 |
| 韓 | SOOJOY.AI · AI 자동 침투 테스트 플랫폼｜컨테이너 Kali · 9장 보고서 자동 생성 · 내부 횡적 이동 · Windows/NAS 원클릭 배포 |
| 西 | SOOJOY.AI · Plataforma de pentest orquestada por IA｜Kali en contenedor · Informes de 9 capítulos · Movimiento lateral · Despliegue en un clic Windows/NAS |

</details>

- 当前版本：`20261229d344`
- 形态：两个 Docker 容器（`soojoy-pt-orch` 编排器 / `soojoy-pt-kali` 执行机）+ 数据目录（默认 `./data`，也可用命名卷）
- 前端：原生 HTML/CSS/JS，**无需构建**；后端：Python 3.12 + FastAPI

支持**专业模式**（完整终端工作台：AI 自动渗透、内网横向、Kali 工具库、任务与九章报告）与**无障碍模式**（AI 对话式自动渗透，支持语音输入）；首次启动提供六步安装向导，**开箱即用、无需配置 `.env`**。更多界面见[界面预览](#界面预览)。

> 🌐 **在线导航页（Windows 一键安装 / 修复 / 卸载 / 启动）**：<https://www.soojoy.net/pt/>
>
> Windows 普通用户无需手动安装 Docker、无需 `git clone`，在 PowerShell 执行一行命令即可按菜单安装「轻量版（免 Docker）」或「全量版（WSL2 + Docker 离线镜像）」；完整命令、菜单编号、卸载与数据备份、端口与排障见 [`windows/README.md`](windows/README.md)。

> ## ⚠️ 法律与授权声明（使用前必读）
>
> 本软件是**授权安全测试工具**，仅可用于：
>
> 1. 你自己拥有的系统、网站、设备；
> 2. 你已获得资产所有者**书面授权**的测试目标；
> 3. 合法的安全教学、实验与 CTF 环境。
>
> 未经授权对任何计算机系统进行扫描、入侵、爆破、漏洞利用、植入后门或获取数据，均可能违反《中华人民共和国网络安全法》《刑法》等法律法规，**由使用者自行承担全部法律责任**。作者不对任何滥用行为负责。
>
> 控制台默认白名单仅允许本机回环地址，主动扫描前请务必确认目标在 `ALLOWED_TARGETS` 白名单内且已获授权。

---

## 🖼️ 界面预览

**专业模式 · 终端工作台**：编号菜单覆盖自动渗透、内网横向、任务中心、报告中心、Kali 工具库与系统设置，可点击或输序号，也能直接输入命令；左侧快捷命令与 Kali 工具集随取随用。

![专业模式：终端工作台](docs/screenshots/professional-mode.png)

**无障碍模式 · AI 自动渗透测试**：把已授权目标（域名 / IP / 网址均可）发给 AI，自动加入白名单、展开旁站与 C 段并开始渗透；过程中拿到的 SSH、Webshell、反弹会话自动入库「维护列表」，支持语音输入与内网横向，全程对话式操作。

![无障碍模式：AI 自动渗透测试](docs/screenshots/accessibility-mode.png)

**首次安装向导 · 授权确认**：六步完成授权确认、登录密码、AI 模型、邮件通知、白名单 / 客户与使用模式；仅可对自有资产或已获书面授权的目标测试，白名单内目标视为已全权授权。

![安装向导第 1 步：授权确认](docs/screenshots/setup-wizard-1.png)

**安装向导 · 选择使用模式**：专业模式提供完整控制台（终端、AI 渗透、内网横向、维护列表、Kali 工具库、任务与报告），无障碍模式为对话式自动渗透；模式保存在服务端，可随时在顶栏一键切换。

![安装向导最后一步：选择使用模式](docs/screenshots/setup-wizard-2.png)

---

## ⚡ 快速开始（开箱即用，无需配置）

### 方式零：Windows 一键安装导航（推荐普通用户）

无需手动安装 Docker、无需 `git clone`，在 Windows PowerShell 执行一行命令，按菜单安装「轻量版（免 Docker）」或「全量版（WSL2 + Docker 离线镜像）」，并支持修复、卸载、备份与启动：

```powershell
irm c.soojoy.net/pt | iex
```

- 在线导航页（含界面预览与完整说明）：<https://www.soojoy.net/pt/>
- 完整命令、菜单编号、卸载 / 数据备份 / 端口 / 排障：[`windows/README.md`](windows/README.md)
- 轻量版默认端口 `12160`，全量版默认端口 `8090`；默认安装到 `D:\SOOJOY_AIPENTEST`。

> 下面的 `docker compose up -d --build` 是**从源码构建**的部署方式（默认端口 `12160`），适合开发者与自建环境；普通 Windows 用户建议直接使用上面的一键导航。

仓库已内置全部默认值，**不需要手动创建 `.env`、不需要改密码**。已安装 Docker Compose v2 后，在项目根目录执行：

```bash
docker compose up -d --build
```

- **飞牛 fnOS**：打开「Docker → Compose / 编排 → 创建项目」，选择本目录的 `docker-compose.yml` 直接部署（无需 SSH、无需先建 `.env`），完成后访问 `http://飞牛IP:12160`。
- **Windows**：双击 `启动.bat`（自动检查 Docker、首次生成 `.env` 并启动），或在项目目录执行上面的命令。
- **Linux / macOS**：直接执行上面的命令；如需自定义端口、Kali 密码、数据目录或 AI Key，再 `cp .env.example .env` 编辑。

首次打开浏览器会进入安装向导，**设置控制台登录密码**；AI Key 可在向导中填写，也可启动后在「设置 → AI 模型」配置（不填也能正常启动）。

> 默认绑定 `0.0.0.0:12160` 以便局域网访问，**仅限可信内网**，切勿做公网端口映射或 DMZ；Kali 的 SSH 仅在容器内网（`ptnet`），不映射到宿主机。若只在本机使用，可在 `.env` 设置 `WEB_BIND=127.0.0.1`。

---

## 目录

- [界面预览](#界面预览)
- [快速开始（开箱即用）](#快速开始开箱即用)
- [Windows 一键安装 / 卸载命令手册](windows/README.md)
- [功能特性](#功能特性)
- [架构与端口](#架构与端口)
- [环境要求](#环境要求)
- [快速开始（Windows）](#快速开始windows)
- [Linux / macOS 启动](#linux--macos-启动)
- [飞牛 fnOS 一键部署（NAS）](#飞牛-fnos-一键部署nas)
- [配置 AI 模型](#配置-ai-模型)
- [授权白名单与安全边界](#授权白名单与安全边界)
- [常用命令](#常用命令)
- [数据备份与恢复](#数据备份与恢复)
- [更新升级](#更新升级)
- [环境变量说明](#环境变量说明)
- [目录结构](#目录结构)
- [故障排查](#故障排查)
- [许可证](#许可证)

---

## 功能特性

- **终端式交互**：编号菜单可点击也可输序号，命令补全、历史记录、内联输入行、向导式参数收集。
- **AI 黑盒渗透**：标准 / 快速 / 深度档位，SQLi、XSS、SSRF、IDOR、RCE、弱口令、JWT 等技能定向；支持自定义打法与技能多选。
- **容器化 Kali**：精简 Kali 底座，扫描工具（nmap、ffuf、whatweb、sqlmap、hydra 等 50+）按需在容器内安装并持久化。
- **Web 终端**：浏览器内 PTY 终端，可直接在 Kali 容器中执行命令。
- **反弹 Shell**：多种 payload 生成、后台监听与会话管理（仅限授权目标）。
- **客户交付报告**：任务结束自动生成 Markdown / HTML 九章报告，包含漏洞复现、明文凭据与 Shell 信息；任务被停止也会保留已生成的报告。
- **任务观测**：实时事件流、工具调用过程、token 消耗与花费统计。
- **通知（可选）**：报告通过 SMTP 邮件发送；可选电话语音通知。
- **其他**：clock 锁屏、意见反馈、控制台内置在线更新、技能库管理。

---

## 架构与端口

```
浏览器  http://127.0.0.1:12160 （局域网用 http://主机IP:12160）
              │  默认 0.0.0.0:12160（仅可信内网；可改 127.0.0.1）
              ▼
   ┌──────────────────────┐   内网 ptnet (SSH 22)   ┌──────────────────────┐
   │ soojoy-pt-orch       │ ───────────────────────▶ │ soojoy-pt-kali       │
   │ FastAPI + AI Agent   │                         │ Kali + 扫描工具      │
   │ 端口 12161(容器内)    │                         │ SSH 22（不发布）      │
   └──────────────────────┘                         └──────────────────────┘
              └────────────── 共享数据目录 ./data（默认）/ 命名卷 soojoy-pt-data ──────────────┘
```

| 项目 | 说明 |
| --- | --- |
| 访问地址 | <http://127.0.0.1:12160>（本机）或 `http://主机IP:12160`（局域网）；端口可在 `.env` 的 `WEB_PORT` 修改 |
| 端口绑定 | 开箱默认 `0.0.0.0:12160` 允许局域网访问（首次打开必须设置登录密码，仅限可信内网）；设 `WEB_BIND=127.0.0.1` 可仅本机访问。Kali SSH 不映射到宿主机 |
| 数据存储 | 默认绑定当前目录 `./data/`：任务、报告、运行时设置、锁屏密码、Kali 工具清单；设 `DATA_VOLUME=pt-data` 时改用 Docker 命名卷 `soojoy-pt-data` |
| 容器名 | `soojoy-pt-orch`、`soojoy-pt-kali` |

---

## 环境要求

- **Docker Desktop**（Windows 10/11，需启用 WSL2 后端），或 Linux 上的 Docker Engine 24+ 与 Docker Compose v2；
- 内存建议 **4GB 以上**（Kali 按需安装工具时占用更高），磁盘预留 **10GB 以上**；
- 首次构建需要访问 Docker Hub、PyPI、Kali 软件源（compose 与 Dockerfile 已默认配置清华镜像，国内网络可直接使用，无需先创建 `.env`）；
- 一个 OpenAI 兼容的大模型 API Key（默认 DeepSeek；也可使用 Ollama 等本地模型）。**Key 可启动后在网页填写，不填也能正常启动。**

---

## 快速开始（Windows）

1. **安装并启动 Docker Desktop**，等待左下角状态变为 Running。

2. **获取代码**（任选一种）：

   ```powershell
   git clone https://github.com/kai1537/soojoy-pt.git
   cd soojoy-pt
   ```

   或在 GitHub 仓库页点击 **Code → Download ZIP**，解压后进入目录。

   > 以上仅为**首次获取代码**；后续升级统一使用控制台「设置 → 系统更新」的在线更新，无需再执行 `git pull`（见[更新升级](#更新升级)）。

3. **启动**（任选一种）：

   - **双击 `启动.bat`**：脚本会检查 Docker，首次自动从 `.env.example` 生成 `.env`，然后构建并启动容器；
   - 或在当前目录手动执行：

     ```powershell
     docker compose up -d --build
     ```

   `.env` 不是必需文件：不创建时使用 compose 内置默认值（宿主端口 `12160`、数据在 `./data`、Kali 内网密码占位 `change-me`）。只有需要修改端口、Kali 密码、数据目录或 AI Key 时，才执行 `copy .env.example .env` 并用记事本编辑。

4. **首次使用**：浏览器打开 <http://127.0.0.1:12160>（局域网其他电脑用 `http://本机IP:12160`），按首次向导设置登录密码；AI Key 可在向导填写，也可稍后在网页「设置」配置（不填也能启动）。

   首次构建需要数分钟（拉取基础镜像、安装 Python 依赖与 Kali 基础包）。

> 首次使用时 Kali 工具会按需后台安装，可在「工具」页面查看安装进度；安装清单会持久化到数据目录，容器重建后自动重装。

---

## Linux / macOS 启动

```bash
docker compose up -d --build
docker compose logs -f orchestrator   # 看到 Uvicorn running 即成功
```

无需先创建 `.env`，compose 已内置默认值。需要自定义时再：

```bash
cp .env.example .env
vi .env                 # 可选：填写 LLM_API_KEY、修改 KALI_PASSWORD / WEB_BIND / DATA_VOLUME
docker compose up -d --build
```

macOS 需安装 Docker Desktop；`host.docker.internal` 在 Docker Desktop 中可直接访问宿主机服务（如本机 Ollama）。

---

## 飞牛 fnOS 一键部署（NAS）

飞牛 fnOS 是 Debian 系 NAS 系统，自带 Docker 应用（含 Compose v2），无需制作专用应用包。**仓库版零配置**：图形界面直接选 `docker-compose.yml` 即可部署；也可用 SSH 脚本做自定义初始化。

### 方式 A：fnOS Docker 界面 Compose（推荐，免 SSH）

1. 在 fnOS「文件管理」把整个 `飞牛容器部署` 文件夹（或 GitHub 下载解压后的 `soojoy-pt` 目录）上传到例如 `/vol1/1000/docker/soojoy-pt/`，确保 `docker-compose.yml` 在该目录根部。
2. 打开 fnOS「Docker → Compose / 编排 → 创建项目」，项目目录选择该文件夹，Compose 文件选其中的 `docker-compose.yml`，确认部署。
3. Compose 使用 `build:` 本地构建 `kali/`、`orchestrator/` 两个镜像，**必须保留完整目录结构**，不能只上传 `docker-compose.yml`；首次构建数分钟到十几分钟。
4. 浏览器访问 `http://飞牛IP:12160`（例如 `http://192.168.x.x:12160`），首次按向导设置登录密码、填写 AI Key（也可稍后在「设置 → AI 模型」配置）。

> 无需手动创建 `.env`。默认局域网绑定 `0.0.0.0:12160`、数据存 `./data`、Kali 内网密码为占位 `change-me`（SSH 仅在容器内网，不映射宿主端口）。如需随机 Kali 密码或交互选择绑定 / 数据目录，用方式 B；其它自定义可复制 `.env.example` 为 `.env` 后重新部署。

### 方式 B：SSH 一键脚本（可选，随机密码 / 交互选择）

1. 在 fnOS「控制面板 → 终端与 SNMP」开启 SSH，用电脑终端登录后执行：

   ```bash
   cd /vol1/1000/docker/soojoy-pt   # 换成你实际的解压路径
   bash install.sh
   ```

2. 目录中**没有 `.env`**（GitHub 仓库版）时，脚本会从 `.env.example` 生成 `.env`，询问是否允许局域网访问（NAS 上通常选 `y`）、数据是否放到当前目录 `./data`（推荐），并自动生成随机 `KALI_PASSWORD`、拉取基础镜像、构建并启动；目录中**已有 `.env`**（如桌面发行 zip，或之前运行过脚本）时跳过初始化。
3. 完成后按脚本输出的地址访问，例如 `http://飞牛IP:12160`。

> 脚本等价于：`cp .env.example .env`（改密码/绑定/数据目录）→ `docker compose build --pull` → `docker compose up -d` → 重启 orchestrator 加载最新 `app/`。也可以不跑脚本，直接 `docker compose up -d --build` 使用内置默认值。

### 局域网访问与安全（重要）

- 控制台 **d328 起首次打开必须设置登录密码**（登录门与 clock 锁屏统一，接口需登录会话）。开箱默认绑定 `0.0.0.0:12160` 以便局域网访问；若仅需本机访问，在 `.env` 设 `WEB_BIND=127.0.0.1` 后 `docker compose up -d`。无论哪种绑定，都**仅限可信家庭/办公内网**，不要在路由器做端口映射、DMZ 或把 12160 暴露到公网。
- 更安全的远程访问：SSH 隧道 `ssh -L 12160:127.0.0.1:12160 用户名@飞牛IP`，或用 Tailscale/ZeroTier 组网，或在 fnOS 反向代理前加 HTTPS + 强认证。
- 基础镜像 `python:3.12-slim`、`kalilinux/kali-rolling` 来自 Docker Hub；若拉取超时，在 fnOS「Docker → 设置 → 镜像加速」配置可用的 registry mirror。apt/pip 已默认走清华源。
- 扫描工具（nmap、sqlmap、nuclei 等）首次使用时按需在 Kali 容器内安装，也可在网页「工具」页点「一键全量」预装；工具清单与报告都在数据目录（`./data`，或命名卷）。
- NAS 重启后容器因 `restart: unless-stopped` 自动拉起。

---

## 配置 AI 模型

支持任何 **OpenAI 兼容接口**，有两种配置方式，二选一即可：

**方式一：`.env` 文件（启动前，可选）**

```ini
LLM_API_BASE=https://api.deepseek.com
LLM_API_KEY=sk-你的Key
LLM_MODEL=deepseek-flash
LLM_TIMEOUT=120
```

使用本地 Ollama 示例：

```ini
LLM_API_BASE=http://host.docker.internal:11434/v1
LLM_API_KEY=ollama
LLM_MODEL=qwen2.5:7b
```

**方式二：网页配置（启动后，推荐）**

进入控制台「设置 → AI 模型」，填写 Base URL、API Key、模型名，支持保存多个 provider 并切换。配置保存在数据目录中，不会进入镜像。

---

## 授权白名单与安全边界

- 默认 `ALLOWED_TARGETS=127.0.0.1,localhost,::1`，**只能对本机发起扫描**。
- 新增授权目标：编辑 `.env` 的 `ALLOWED_TARGETS`（逗号分隔，支持域名 / IP / CIDR），或在网页「设置 → 白名单」中动态添加。
- 白名单内目标视为已全权授权，执行时**不再逐项弹确认**；护栏仅硬拦截对本机环境的灾难性命令（如递归删除根目录、格式化磁盘等）。
- **d328 起控制台已有登录鉴权**：首次打开强制设置密码，登录会话与 clock 锁屏统一，未登录访问接口返回 401。开箱默认绑定 `0.0.0.0` 以便局域网访问（仅限可信内网，请勿映射到公网）；若仅本机使用可设 `WEB_BIND=127.0.0.1`。忘记密码可删除数据目录下的 `auth.json` 与 `sessions.json` 后重新设置。
- 如需局域网 / 远程访问，请自行在前面加 **HTTPS 反向代理 + 强认证（Basic Auth / SSO / VPN）+ 限流**，或使用 SSH 隧道：

  ```powershell
  # 仅本机通过 SSH 隧道访问远程主机上的控制台
  ssh -L 12160:127.0.0.1:12160 用户名@服务器地址
  ```

- Kali 容器拥有 `NET_RAW` / `NET_ADMIN` 能力（用于 SYN 扫描与部分网络操作），但不使用 privileged，SSH 端口不对外发布。

---

## 常用命令

以下命令均在项目根目录（`docker-compose.yml` 所在目录）执行。

| 操作 | 命令 |
| --- | --- |
| 构建并后台启动 | `docker compose up -d --build` |
| 查看编排器日志 | `docker compose logs -f orchestrator` |
| 查看 Kali 日志 | `docker compose logs -f kali` |
| 重启编排器（改完 `app/` 代码后） | `docker compose restart orchestrator` |
| 停止 | `docker compose stop` |
| 停止并删除容器（**保留数据**） | `docker compose down` |
| 停止并删除容器与数据卷（**清空命名卷数据，不可恢复**） | `docker compose down -v` |
| 进入 Kali 容器 | `docker compose exec kali bash` |
| 进入编排器容器 | `docker compose exec orchestrator bash` |
| 查看运行状态 | `docker compose ps` |

---

## 数据备份与恢复

所有任务、报告、运行时设置、锁屏密码与 Kali 工具清单都在数据目录中。

**若使用默认 `./data` 绑定目录（开箱默认，推荐）**：停止容器后直接压缩项目根目录下的 `./data/` 文件夹即可：

```powershell
Compress-Archive -Path .\data\* -DestinationPath soojoy-data-backup.zip
```

```bash
tar czf soojoy-data-backup.tgz -C . data
```

恢复时解压覆盖回 `./data/`，再 `docker compose up -d`。

**若使用 Docker 命名卷 `soojoy-pt-data`（`DATA_VOLUME=pt-data`）**，用下面的命令备份：

**备份（PowerShell，在项目目录执行）：**

```powershell
docker run --rm -v soojoy-pt-data:/data -v "${PWD}:/backup" alpine `
  tar czf /backup/soojoy-pt-data-backup.tgz -C / data
```

**备份（Linux / macOS）：**

```bash
docker run --rm -v soojoy-pt-data:/data -v "$PWD:/backup" alpine \
  tar czf /backup/soojoy-pt-data-backup.tgz -C / data
```

**恢复：**

```powershell
docker run --rm -v soojoy-pt-data:/data -v "${PWD}:/backup" alpine `
  sh -c "cd / && tar xzf /backup/soojoy-pt-data-backup.tgz"
```

恢复后执行 `docker compose restart`。

> 忘记锁屏密码时，可删除数据目录中的 `auth.json`（建议同时删 `sessions.json`）后重新设置：
>
> 默认 `./data` 方式直接删除 `./data/auth.json`；命名卷方式执行：
>
> ```powershell
> docker run --rm -v soojoy-pt-data:/data alpine rm -f /data/auth.json
> ```

---

## 更新升级

发行版**只保留控制台内置的在线更新**，日常升级不需要使用 Git 命令：

1. 打开控制台，进入 **「设置 → 系统更新」**；
2. 点击 **检查更新**，发现新版本后按提示下载并安装；
3. 更新器会先校验整包大小与 SHA-256、逐个校验文件哈希，再自动备份当前版本，随后替换 `app/` 目录并重启编排器；
4. 若更新失败，会自动回滚到更新前的备份，服务恢复到原版本。

备份与日志位于 `app/.update-backups/`（保留最近 10 份 `app-*.zip` 与更新日志），不会参与更新包替换。

**更新范围与限制：**

- 在线更新只覆盖 `app/` 目录（后端、前端、技能库），**不会改动 `.env`、数据目录 / 数据卷、任务与报告**；
- 仅修改 `.env` 的 `WEB_PORT`（宿主机端口，如 `12160`）或 `WEB_BIND` **不影响在线更新**：更新走容器对外的 HTTPS 出站请求，且只替换 `app/`；容器内部固定监听 `12161`（由 `orchestrator/Dockerfile` 的 uvicorn 启动参数决定），compose 端口映射右侧必须与它一致。普通使用只改左侧宿主机端口即可；若要改内部端口，需同步修改 Dockerfile 的 `EXPOSE`/`CMD` 与 compose 映射并**重新构建镜像**（在线更新不覆盖 Dockerfile）。改完在 fnOS/Compose 界面重新部署（或 `docker compose up -d`）即可，数据与更新均不受影响；
- 如果 `docker-compose.yml`、`Dockerfile`、`requirements.txt`、`kali/` 等构建文件发生变化，在线更新无法覆盖，需要重新下载完整发行包，按[快速开始](#快速开始windows)重新执行 `docker compose up -d --build`；数据保留，任务、报告与配置不会丢失；
- 更新源已内置，默认指向作者维护的 `https://www.soojoy.net/pentest/pt-release/`，开箱即用；自建更新通道时，可在 `.env` 中设置 `PT_UPDATE_URL` 指向你自己的 `manifest.json` 所在目录。

---

## 环境变量说明

配置模板见 [`.env.example`](.env.example)。`.env` 为**可选文件**：不创建时使用下表默认值（已内置在 `docker-compose.yml` 中）；创建后由 Docker Compose 自动加载并覆盖默认值。

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `LLM_API_BASE` | `https://api.deepseek.com` | OpenAI 兼容接口地址 |
| `LLM_API_KEY` | 空 | API Key；也可在网页设置中配置，不填不影响启动 |
| `LLM_MODEL` | `deepseek-flash` | 模型名 |
| `LLM_TIMEOUT` | `120` | 单次请求超时（秒） |
| `KALI_HOST` / `KALI_PORT` / `KALI_USER` | `kali` / `22` / `root` | 编排器连接 Kali 的内网参数，一般不用改 |
| `KALI_PASSWORD` | `change-me`（占位） | Kali 容器 root 密码，仅 compose 内网使用、不映射宿主端口；建议用 `bash install.sh` 随机化，或在 `.env` 修改后 `docker compose up -d` |
| `KALI_SSH_TIMEOUT` | `15` | SSH 连接超时（秒） |
| `WEB_PORT` | `12160` | 宿主机访问端口（compose 端口映射左侧） |
| `ORCH_PORT` | `12161` | 容器内 uvicorn 监听 / 容器间自连端口，由镜像固定，一般不改；不要当成宿主端口 |
| `WEB_BIND` | `0.0.0.0` | 宿主机绑定地址；开箱默认 `0.0.0.0` 允许局域网访问（首次需设登录密码，仅限可信内网）；设 `127.0.0.1` 仅本机访问 |
| `DATA_VOLUME` | `./data` | `./data`=绑定当前目录，便于 NAS 文件管理 / 备份（开箱默认）；`pt-data`=Docker 命名卷 `soojoy-pt-data` |
| `TZ` | `Asia/Shanghai` | 容器时区（报告与日志时间） |
| `ALLOWED_TARGETS` | `127.0.0.1,localhost,::1` | 授权目标白名单，逗号分隔，支持 CIDR |
| `MAX_TURNS` | `200` | 单个 AI 任务最大轮次 |
| `MAX_TOOL_OUTPUT_CHARS` | `12000` | 工具输出截断字符数 |
| `TOOL_TIMEOUT` | `180` | 单次工具执行超时（秒） |
| `AGENT_TIMEOUT` | `1800` | 单个 AI 任务总超时（秒） |
| `BLOCK_DANGEROUS` | `1` | 本机灾难命令硬拦截开关 |
| `DATA_DIR` | `/data` | 容器内数据目录（挂载数据卷 / 绑定目录） |
| `APT_MIRROR` | 清华 Kali 源 | Kali apt 镜像地址（构建期） |
| `PIP_INDEX` | 清华 PyPI 源 | Python 包镜像地址（构建期） |
| `SITE_SMTP_HOST/PORT/USER/PASS/FROM` | 空 | 可选：报告邮件 SMTP 配置 |
| `SITE_TTS_APPID/TOKEN/VOICE` | 空 | 可选：电话语音通知配置 |
| `PT_UPDATE_URL` | 作者更新源 | 内置更新的 manifest 目录 |
| `PT_FEEDBACK_URL` | 作者反馈地址 | 意见反馈接收接口 |

---

## 目录结构

```text
soojoy-pt/
├─ app/                     # 编排器源码与前端（bind mount 进容器）
│  ├─ main.py               # FastAPI 路由与 SSE 事件流
│  ├─ agent.py              # AI Agent 循环与技能定向
│  ├─ runtime_settings.py   # 多 provider / 通知等运行时设置
│  ├─ scan.py               # 扫描任务编排
│  ├─ terminal.py           # Web 终端 PTY
│  ├─ kali.py               # Kali SSH / 工具安装
│  ├─ revshell.py           # 反弹 Shell payload 与监听
│  ├─ reporting.py          # 九章报告生成
│  ├─ notify.py             # 邮件 / 电话通知
│  ├─ feedback.py           # 意见反馈
│  ├─ guard.py              # 灾难命令护栏
│  ├─ auth_store.py         # 锁屏密码哈希存储（PBKDF2）
│  ├─ updater.py            # 内置在线更新
│  ├─ skills_lib.py         # 技能库加载
│  ├─ static/               # 控制台前端（原生 HTML/CSS/JS，无构建）
│  ├─ skills/               # 内置技能库（Markdown 指令 + 脚本）
│  └─ VERSION               # 当前版本号
├─ kali/
│  ├─ Dockerfile            # 精简 Kali 底座（SSH + 基础运行时）
│  └─ entrypoint-kali.sh    # sshd 启动 / 工具重装
├─ orchestrator/
│  ├─ Dockerfile            # 编排器镜像（Python 3.12）
│  └─ requirements.txt
├─ docker-compose.yml
├─ .env.example
├─ .dockerignore
├─ .gitignore
├─ .gitattributes
├─ 启动.bat                  # Windows 一键启动
├─ install.sh                # 飞牛 fnOS / Linux 一键部署
└─ README.md
```

---

## 故障排查

**1. 浏览器打不开 `http://127.0.0.1:12160`（局域网访问改用 `http://主机IP:12160`）**

- 执行 `docker compose ps` 确认 `soojoy-pt-orch` 为 `running` / `healthy`；
- 执行 `docker compose logs --tail=100 orchestrator` 查看报错；
- 若提示端口被占用，修改 `.env` 中的 `WEB_PORT`（例如 `8091`）后重新 `docker compose up -d`。

**2. Kali 容器一直 unhealthy**

- 首次启动时 Kali 会后台安装工具，健康检查只依赖 SSH，通常 1 分钟内就绪；
- 查看日志：`docker compose logs --tail=100 kali`；
- 国内网络可确认构建参数 `APT_MIRROR` 可访问；修改后需 `docker compose up -d --build kali` 重建。

**3. AI 任务报 401 / 余额不足 / 连接超时**

- 在「设置 → AI 模型」检查 Base URL、API Key、模型名，使用页面的测试连接功能；
- 本地模型需确认容器能访问宿主机：Docker Desktop 用 `host.docker.internal`；
- 超时可适当调大 `LLM_TIMEOUT` 与 `AGENT_TIMEOUT`。

**4. 构建很慢或 pip / apt 失败**

- compose 与 Dockerfile 默认使用清华镜像；如在海外网络，可改为官方源：
  `APT_MIRROR=http://http.kali.org/kali`、`PIP_INDEX=https://pypi.org/simple`；
- Windows 确认 Docker Desktop 使用 WSL2 后端，且 WSL 内存充足。

**5. 忘记锁屏密码**

见[数据备份与恢复](#数据备份与恢复)中的 `auth.json` 删除命令。

**6. 想在局域网其他电脑访问**

开箱默认已绑定 `0.0.0.0`，同一可信内网可直接用 `http://主机IP:12160` 访问；**不要**把端口直接暴露到公网——即使 d328 起已有登录密码，也可能被爆破或存在未知漏洞。远程访问请使用 SSH 隧道、VPN，或在前置反向代理上配置 HTTPS 与强认证后再暴露。

---

## 许可证

本项目基于 [MIT License](LICENSE) 开源。

`app/skills/` 中移植自社区项目的技能内容，其版权与许可归原作者所有；如相关权利人认为内容侵权，请联系维护者移除。

**再次提醒：请仅在授权范围内使用本工具。**
