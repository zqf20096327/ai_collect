# GPT Pool Studio

> **别人画一张图的钱，够你用 GPT Pool Studio 画 10 张——单张低至 ¥0.01，开源自部署 GPT 号池与 OpenAI 兼容网关。**

**简体中文** | [English](README_EN.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Node.js >= 20.11](https://img.shields.io/badge/Node.js-%3E%3D20.11-339933.svg)](https://nodejs.org/)
[![Python 3.13](https://img.shields.io/badge/Python-3.13-3776AB.svg)](https://www.python.org/)
[![Docker Multi-Arch](https://img.shields.io/badge/Docker-amd64%20%7C%20arm64-2496ED.svg)](Dockerfile)
[![GHCR](https://img.shields.io/badge/GHCR-gpt--pool--studio-181717.svg?logo=github)](https://github.com/sineom-1/gpt-pool-studio/pkgs/container/gpt-pool-studio)

面向多账号 / GPT 普号池的开箱即用 **OpenAI 兼容 API 网关与可视化管理控制台**。支持本机零 Docker 运行与 Docker Compose 一键部署，内置多格式普号批量导入、凭证自动恢复、文生图 / 改图 / GIF 工作台、7 天定时自动清理，以及 Cherry Studio / New-API / One-API / Open WebUI 一键接入模板。

默认使用石墨灰与青绿色暗色主题，右上角（及登录页）可随时切换浅色主题；同时深度适配**手机与平板移动端**（自动切换底部导航栏、卡片式列表与底部抽屉弹窗）。

![暗色管理页面预览（示例数据）](docs/images/dark-theme-overview.png)

### 核心特性

- **桌面 & 移动端全适配控制台**：精简为 6 大核心页面，统一线性 SVG 图标、站内主题确认弹窗与全局 Toast 反馈；移动端（`<= 680px`）自动启用底部固定导航、零横滚卡片式表格、底部抽屉弹窗及 iOS 安全区/防自动缩放适配。
- **普号批量导入零摩擦**：统一「导入账号」三标签弹窗（Access Token / 邮箱 TXT 批量 / 高级 JSON·CPA·sub2api）；自动识别 `----` / `---` / `|` / Tab / `,`（CSV） / `:` 分隔符并跳过表头，支持拖拽上传 `.txt/.csv/.json`、导入前实时解析预览与失败邮箱一键复制。
- **高效号池管理与自动恢复**：支持邮箱实时搜索、状态胶囊与 `0 额度` 一键筛选、勾选后动态弹出上下文批量操作条；失效/限流账号原位保留，支持 Refresh Token 自动续期与加密暂存自动重新登录。
- **标准 OpenAI 兼容接口**：提供 `/v1/models`、`/v1/chat/completions`、`/v1/responses`、`/v1/images/generations`、`/v1/images/edits`，支持独立用户 API Key、10 秒在线连通测试与 Cherry Studio / New-API / Open WebUI / cURL 一键复制模板（默认密钥占位防泄漏，可按需勾选代入）。
- **文生图 / 改图 / GIF 工作台**：内置画幅比例快捷按钮（`1:1` / `16:9` / `9:16` / `4:3` / `3:4`）、参考图拖拽上传（最多 4 张，支持缩略图预览与逐张移除）及历史参数一键沿用。
- **定期自动清理防爆盘**：默认自动清理 7 天以前生成的图片、缩略图、预览文件及已结束历史记录，支持在「运行设置」自定义天数（1–365 天）与间隔，也可随时立即清理。
- **多形态部署**：支持 macOS / Linux / Windows 本地运行、Docker 多架构镜像（GHCR）30 秒启动、1Panel / Nginx 反代动态域名自适应（`CHATGPT2API_WEB_ORIGIN=auto`）及 GitHub Actions 自动化部署。

### 为什么自建号池？（生图成本对比）

市面上按量调用 GPT 生图普遍在 **¥0.03 – ¥0.10 / 张**；采用本项目自部署普号池，单个账号成本约 **¥0.05**，账号自带 **5 / 25 / 125** 等多档额度（大多数为 5 额度保底），折合单张成本直降 **67% – 90%+**：

| 方案 | 单次投入 | 单号可生图额度 | 折合单张成本 | 同样花 ¥10 能出多少张 |
| :--- | :--- | :--- | :--- | :--- |
| 市面付费生图 / 中转 API | 按量计费 | — | **¥0.03 – ¥0.10 / 张** | 100 – 333 张 |
| **自部署 · 主流普号（5 额度）** | **¥0.05 / 号** | **5 张（主流保底）** | **¥0.01 / 张（直降 67%–90%）** | **1,000 张** |
| **自部署 · 中高档号（25 额度）** | **¥0.05 / 号** | **25 张** | **¥0.002 / 张（2 厘/张）** | **5,000 张** |
| **自部署 · 高额号（125 额度）** | **¥0.05 / 号** | **125 张** | **¥0.0004 / 张（近乎免费）** | **25,000 张** |

> [!TIP]
> **号池快速扩容（推荐普号渠道）**：如需快速补充可用于批量导入的 ChatGPT 普号，可前往 [推荐普号获取渠道](https://wzyp.cn/item/7in3jt)（支持常见 `邮箱----密码----2FA` 等格式，直接复制或拖拽 `.txt` 即可在「号池管理 → 导入账号」一键批量入池）。

## 免责声明

本项目仅供学习、技术研究与交流使用。请遵守适用法律法规及相关平台的服务条款，仅使用本人拥有或已获授权的账号，不得用于违法违规用途。

## 第一次使用

默认支持在本机直接运行，也支持使用 [Docker Compose](#docker-compose-部署) 部署。

### 1. 安装 Node.js

从 [Node.js 官网](https://nodejs.org/en/download)下载安装适合自己系统的 **LTS 版本**，要求 **20.11 或更高版本**。

安装完成后，重新打开终端。你只需要手动安装 Node.js，不需要先运行 `npm install`，也不用安装 Docker。

**程序仍然需要 Python 来运行后端，但启动脚本会自动准备，无需你手动安装。** Node.js 负责启动程序和管理页面；Python 负责账号池及实际接口服务。首次启动时，会优先使用电脑上已有的兼容 Python；如果没有，则自动下载 Python 3.13，并在程序的数据目录中安装所需依赖。以后启动会复用这个环境，因此首次启动需要联网。

### 2. 解压整个项目

把项目完整解压到一个固定文件夹。不要在压缩包里直接启动，也不要只复制启动脚本。

### 3. 启动程序

| 系统 | 启动方式 |
| --- | --- |
| macOS / Linux | 在项目文件夹打开终端，运行 `sh ./start.sh`（[查看脚本](start.sh)） |
| Windows | 双击 [start-windows.bat](start-windows.bat) |

脚本会检查 Node.js、准备管理页面、检查 Python 环境，然后启动服务并自动打开浏览器。macOS、Linux 和 Windows 都会执行相同的 Python 检查。**启动后请保留终端窗口。**

启动时，终端会显示 Python 的版本、路径和检查结果：

| Python 检查提示 | 含义与后续操作 |
| --- | --- |
| 已有环境可用 | 已保存的 Python 可以运行，关键依赖文件齐全，继续复用 |
| 检测到兼容的 Python | 找到了 Python 3.13 或更高的 3.x 版本，程序会用它创建隔离环境并安装依赖 |
| 未检测到兼容的 Python | 没有安装、版本太旧或无法运行；程序会在需要时自动下载 Python 3.13，无需手动安装 |
| 已有环境需要修复 | 已保存的解释器或依赖文件有问题，程序会在后续启动中自动修复或重建 |

这些检查提示用于说明当前环境；看到「号池运行中」才表示后端已经启动成功。

第一次运行需要联网下载后端程序和 Python 运行环境，通常比后续启动慢。可以在管理页面和终端查看进度；看到「号池运行中」后即可使用。以后用同样的方式运行脚本，会复用已经准备好的环境。

<details>
<summary>macOS / Linux 的其他启动方式</summary>

使用 `sh ./start.sh` 无需设置执行权限。如果希望直接执行，可以在项目文件夹运行：

```sh
chmod +x start.sh
./start.sh
```

macOS 也可以打开「终端」，输入 `sh`，后面留一个空格，把 `start.sh` 拖进去，再按回车。脚本会自动找到项目目录。

</details>

### 4. 导入账号

进入「号池管理」，点击「导入账号」即可在统一弹窗中切换三种方式：

- **已有 Access Token**：粘贴到「Access Token」，点击「导入并检测」。
- **邮箱账号或 TXT / CSV 文件**：切换到「邮箱 / TXT 批量导入」，直接粘贴文本或**拖拽上传 `.txt / .csv` 文件**，确认实时解析预览无误后点击「导入并授权入池」。
- **JSON、CPA、sub2api 来源**：切换到弹窗内的「高级导入（JSON / CPA / sub2api）」标签，支持拖拽上传 JSON 文件或保存远程连接后批量选择导入。

请只导入自己有权使用的账号。导入完成后，账号会显示在「可用 Token 号池」中。还没有批量测试普号？可参考 [推荐普号获取渠道](https://wzyp.cn/item/7in3jt)，拿到 `邮箱----密码----2FA` 文本后直接粘贴或拖拽导入即可。

## 日常可以做什么？

| 页面 | 用途 |
| --- | --- |
| 总览 | 查看服务状态、账号数量与剩余额度、最近任务与待处理事项；支持 3 步快速上手与一键 10 秒连通测试 |
| 号池管理 | 三合一弹窗导入账号、邮箱实时搜索、状态胶囊与 `0 额度` 一键筛选、分页查看、勾选后批量删除/刷新/重登、刷新全部额度 |
| API 接入 | 10 秒对话连通测试、主流客户端一键接入模板（Cherry Studio / New-API / Open WebUI / cURL），以及独立用户 API Key 创建与管理 |
| 图片生成 | 输入提示词、快捷选择画幅比例（`1:1` / `16:9` / `9:16` / `4:3` / `3:4`）、拖拽最多 4 张参考图并预览/移除，生成图片或 GIF |
| 历史任务 | 查看图片、GIF、账号授权、额度刷新、重新登录及第三方 API 请求记录，支持筛选、详情预览、下载与参数沿用 |
| 运行设置 | 配置账号凭证恢复与定期自动清理（默认 7 天）、一键复制当前 API 地址，并在折叠速查区查看运维命令与排查提示 |

号池列表的表头勾选框（移动端为顶部「全选本页账号」栏）只选择当前页，切换分页、搜索或筛选后仍保留已选账号；勾选任意账号后会自动弹出上下文批量操作条，点击「批量删除」前请核对选中数量。

勾选账号后，可点击「刷新选中」重新查询状态和额度，或点击「重新登录选中」使用保存的邮箱、密码和二次验证资料更新凭证。选择会跨分页和状态筛选保留，每次最多处理 200 个账号。异常和禁用账号也可手动重试；重新登录成功并核验通过后恢复可用状态，失败则保留账号。任务提交后可在「历史任务」查看进度及成功、失败、跳过数量。

账号登录凭据失效或额度耗尽时，托管号池会保留账号记录并标记状态。默认开启自动凭证恢复，可在「运行设置」→「账号凭证恢复」关闭：有 Refresh Token 时优先自动续期；凭据失效后使用已保存的邮箱、密码和二次验证密钥尝试重新登录，成功后原位更新凭据和额度。重新登录失败后至少等待 30 分钟再自动重试，同时最多执行 2 个重新登录任务。缺少登录资料、需要邮箱验证码或遇到额外验证时，需手动处理。已被旧版本删除的账号仍需重新导入。

图片任务可以保存默认模型和分辨率；实际可用模型和生成结果取决于账号与上游服务。GIF 为实验功能，只有支持相应能力的账号和模型才可使用。

「历史任务」支持筛选、分页、查看详情，页面图片任务还支持下载结果和沿用参数。**关闭网页或切换页面后，管理页面已提交的后台任务仍会继续执行。** 如果退出了整个程序，尚未完成的任务会在下次启动时显示「已中断 / 结果未知」，需要核对结果后手动重试。删除任务记录会保留图片文件。

第三方软件向本应用托管后端发起的对话、Responses、图片生成和图片编辑请求也会自动记录，可筛选「API 请求」查看接口、模型、请求文本摘要、状态、耗时和上游返回的 Token 用量。已采集的生图结果支持预览和下载，图片以独立文件保存；请求记录不保存密钥、完整对话、原始响应或图片 Base64，也不能从记录直接重发。旧记录不会自动补齐图片，外部自行部署的后端不采集。详细规则见 [历史任务说明](docs/history-tasks-design.md)。

更新后需重启托管的 Python 后端以启用采集；仅刷新网页或接管仍在运行的旧后端不会生效。

## 连接 Cherry Studio 等软件

先在「API 接入」创建一个用户 API Key，也可直接点击「10 秒对话连通测试」在线验证号池是否可用；再通过页面内置的 **Cherry Studio / New-API / One-API / Open WebUI / cURL** 一键模板复制配置填入客户端：

```text
API 地址 / Base URL：http://127.0.0.1:38650/v1（反代域名部署时页面会自动显示为 https://<你的域名>/v1）
API Key：在「API 接入」中创建的密钥
```

管理页面和 API 地址用途不同，请不要填反：

| 地址 | 用途 |
| --- | --- |
| `http://127.0.0.1:38651` | 在浏览器里管理账号 |
| `http://127.0.0.1:38650/v1` | 填入第三方软件的 API 地址 |

启动终端里的「本机登录链接」用于打开管理页面，**不能当作 API Key**。第三方软件应使用你在页面中创建的密钥。

## 停止、重启和备份

**停止程序：**在启动它的终端窗口按 `Ctrl+C`，等程序退出后再关闭窗口。只关闭浏览器不会停止服务。

Windows 如果询问「终止批处理作业吗（Y/N）」，输入 `Y` 并按回车。

**重新启动：**先停止旧程序，再按上面的方式运行启动脚本。更新代码后也请这样重启，避免新页面连接到旧服务。

**数据保存位置：**

| 系统 | 默认数据目录 |
| --- | --- |
| macOS / Linux | `~/.chatgpt2api/` |
| Windows | `%USERPROFILE%\.chatgpt2api\` |

账号、密钥、历史任务、图片和运行环境都保存在这个目录，后端日志是其中的 `backend.log`。换电脑或升级前，先停止程序，再备份**整个数据目录**。备份包含账号凭据和密钥，请妥善保管。

macOS 可在 Finder 按 `Command+Shift+G`，输入上述路径；Windows 可把路径粘贴到资源管理器地址栏打开。

## Docker Compose 部署

项目提供 [Dockerfile](Dockerfile)、[docker-compose.yml](docker-compose.yml)、[docker-compose.ghcr.yml](docker-compose.ghcr.yml) 和 [.env.example](.env.example)，适合在已有 Docker / Docker Compose 环境中长期运行。镜像内置 Node.js 22 与 Python 3.13，首次启动会在持久化数据卷 `/data` 中自动准备固定版本后端源码及 Python 依赖。

### 1. 启动服务

#### 方式 A：30 秒直接拉取 GHCR 多架构预构建镜像（推荐）

```bash
cp .env.example .env
docker compose -f docker-compose.ghcr.yml up -d
```

#### 方式 B：本地源码构建

```bash
# 可选：按需复制并修改端口、代理或远程访问配置
cp .env.example .env

# 构建镜像并在后台启动
docker compose up -d --build
```

> 推送 `v*` 标签（如 `git tag v1.0.0 && git push origin v1.0.0`）或在 GitHub Actions 手动运行 [publish-image.yml](.github/workflows/publish-image.yml) 即可自动发布 `linux/amd64` + `linux/arm64` 多架构镜像至 `ghcr.io/sineom-1/gpt-pool-studio`。

### 2. 获取管理页登录链接

默认每次启动容器都会生成新的随机管理登录口令，通过日志查看：

```bash
docker compose logs -f
```

在输出中找到「本机登录链接」（形如 `http://127.0.0.1:38651/#token=...`），复制到浏览器打开即可；看到 `[ready]` 日志后即可通过 `http://127.0.0.1:38650/v1` 接入 Cherry Studio 等客户端。

#### 1Panel / OpenResty / Nginx 单域名反代模板（推荐）

在 `.env`（或服务端 `~/gpt-pool-studio/app.env`）中设置：

```env
CHATGPT2API_WEB_ORIGIN=auto
CHATGPT2API_WEB_TOKEN=<通过 openssl rand -hex 24 生成的固定口令>
```

在站点反代配置中同时路由 `/v1/`（API）、`/images/`（生图直链）与 `/`（管理页），之后更换任何域名均无需修改容器配置，页面也会自动识别当前域名展示 `https://<你的域名>/v1`：

```nginx
location ^~ /v1/ {
    proxy_pass http://127.0.0.1:38650;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_http_version 1.1;
    proxy_buffering off;
    proxy_read_timeout 300s;
}

location ^~ /images/ {
    proxy_pass http://127.0.0.1:38650;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
}

location ^~ / {
    proxy_pass http://127.0.0.1:38651;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_http_version 1.1;
}
```

### 3. 常用配置（`.env`）

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `CHATGPT2API_BIND_IP` | `127.0.0.1` | 宿主机端口绑定地址；默认仅本机可访问，仅在可信局域网或反向代理下改为 `0.0.0.0` |
| `CHATGPT2API_WEB_PORT` | `38651` | 管理页面端口（宿主机与容器保持一致） |
| `CHATGPT2API_PORT` | `38650` | OpenAI 兼容 API 端口（宿主机与容器保持一致） |
| `CHATGPT2API_WEB_ORIGIN` | 留空 | 通过局域网 IP、域名或 HTTPS 反向代理访问管理页时填写完整 Origin（如 `https://pool.example.com`），或在受信任反代（如 1Panel/Nginx）后填 `auto` 自动跟随当前访问域名（换域名无需改配置） |
| `CHATGPT2API_WEB_TOKEN` | 留空 | 可选固定登录口令（32–256 位不含空白的 ASCII 字符，不能与 `admin-key` 相同）；留空则每次启动随机生成 |
| `CHATGPT2API_DOWNLOAD_PROXY` | 留空 | 首次启动下载环境所用代理；若代理运行在宿主机，填写 `http://host.docker.internal:7897` |
| `CHATGPT2API_CLEANUP_ENABLED` | `true` | 是否开启定期自动清理（清理过期图片、缩略图、历史预览文件与已结束任务记录）；页面「运行设置」保存后的 `cleanup-settings.json` 优先于环境变量，关闭时会同步将上游图片保留天数调整为 `3650` 天避免误删 |
| `CHATGPT2API_CLEANUP_DAYS` | `7` | 自动清理保留天数（1–365，默认清理 7 天以前的数据）；页面「立即执行一次清理」会按当前输入框天数立即执行 |
| `CHATGPT2API_CLEANUP_INTERVAL_MINUTES` | `60` | 定期清理检查间隔（10–1440 分钟） |

> **使用宿主机代理提示**：容器内 `127.0.0.1` 指向容器自身。`docker-compose.yml` 已配置 `host.docker.internal`，无论是 `.env` 中的 `CHATGPT2API_DOWNLOAD_PROXY`，还是管理页面「号池管理」→「代理与额度」里的代理地址，访问宿主机代理都应使用 `http://host.docker.internal:<端口>`（并确保宿主机代理允许局域网/容器访问）。

### 4. 数据持久化、维护与更新

账号数据库、用户 API Key、内部密钥、历史任务、图片和后端运行环境都保存在 Docker 命名卷 `chatgpt2api-data`（挂载至容器 `/data`），升级或重建镜像不会丢失数据。如需改为宿主机目录挂载，可将 `volumes` 改为 `./data:/data`（Linux 宿主机需确保目录归容器用户 `10001:10001` 可写）。

```bash
# 查看运行状态与健康检查
docker compose exec chatgpt2api npm run status
docker compose exec chatgpt2api npm run check

# 查看后端日志 / 修复 Python 运行环境（修复前建议先停掉主进程或单独运行一次性容器）
docker compose exec chatgpt2api npm run diagnose
docker compose run --rm chatgpt2api npm run repair

# 更新代码后重新构建并重启
docker compose up -d --build

# 停止并移除容器（保留 chatgpt2api-data 数据卷）
docker compose down
```

### 5. 自动化部署（GitHub Actions）

项目提供两套 GitHub Actions 工作流与远程发布脚本，支持推送到 `main` 分支后自动完成测试、镜像构建、SSH 传输加载、容器平滑替换、健康检查与失败自动回滚：

- [.github/workflows/ci.yml](.github/workflows/ci.yml)：在 `push` 与 `pull_request` 时执行前端构建、脚本语法校验、Node.js 与 Python 单元测试。
- [.github/workflows/deploy.yml](.github/workflows/deploy.yml)：提供手动触发（`workflow_dispatch`）的 SSH 远程部署模板，配置好服务器 Secrets 后可在 Actions 页面一键触发测试、构建、上传与容器平滑替换（含 60 秒健康检查与失败自动回滚）。

#### 1) 在部署服务器准备环境文件

参考 [deploy/app.env.example](deploy/app.env.example) 创建 `~/gpt-pool-studio/app.env`（不要给值加引号）：

```bash
mkdir -p ~/gpt-pool-studio
# 按需填写 CHATGPT2API_WEB_ORIGIN、CHATGPT2API_WEB_TOKEN（建议用 openssl rand -hex 24 生成）等
nano ~/gpt-pool-studio/app.env
chmod 600 ~/gpt-pool-studio/app.env
```

> 账号数据、密钥和后端 Python 环境持久化在 Docker 命名卷 `chatgpt2api-data`（可通过 `CHATGPT2API_DATA_VOLUME` 自定义），每次自动部署不会丢失数据。若通过 1Panel / OpenResty / Nginx 反向代理，建议配置 `CHATGPT2API_WEB_ORIGIN=auto`（或固定 `https://<你的域名>`）与固定 `CHATGPT2API_WEB_TOKEN`，并将 `DEPLOY_DOCKER_NETWORK` 设为对应的共享网络（如 `1panel-network`）。

#### 2) 在 GitHub 仓库配置 Secrets 与 Variables

在仓库 `Settings → Secrets and variables → Actions` 中添加：

| 类型 | 名称 | 必填 | 说明 |
| --- | --- | --- | --- |
| Secret | `DEPLOY_HOST` | 是 | 服务器 IP 或域名 |
| Secret | `DEPLOY_USER` | 是 | SSH 登录用户（需有执行 `docker` 的权限） |
| Secret | `DEPLOY_SSH_KEY` | 是 | 用于登录服务器的 SSH 私钥 |
| Secret | `DEPLOY_KNOWN_HOSTS` | 是 | 服务器 SSH 主机公钥（`ssh-keyscan -H <host>` 获取） |
| Secret | `DEPLOY_PORT` | 否 | SSH 端口，默认 `22` |
| Variable | `DEPLOY_DOCKER_NETWORK` | 否 | 容器需加入的已有 Docker 网络（例如 `1panel-network`） |
| Variable | `DEPLOY_PLATFORM` | 否 | 镜像目标架构，默认 `linux/amd64` |

配置完成后，推送代码到 `main` 或在 GitHub Actions 页面手动触发 `Deploy` 工作流即可完成发布。若新镜像在 60 秒内未通过 `scripts/healthcheck.mjs` 健康检查，脚本会自动输出脱敏后的容器日志并回滚至上一个可用镜像，同时保留最近 3 个镜像便于手动回滚。

## 常见问题

### 提示找不到 Node.js，或版本太旧

安装或更新 Node.js 后，打开新终端，再重新运行启动脚本。如果仍然报错，运行 `node -v`，检查是否能显示版本号，且不低于 `v20.11.0`。

### 第一次启动一直在下载

首次启动需要下载程序和运行环境，请先查看终端是否仍有进度。若明确提示网络失败，检查网络连接后，在管理页面点击「重试启动后端」。需要下载代理时，可使用文末的命令示例。

### 提示没有兼容的 Python，或 Python 环境需要修复

这类提示会触发自动准备环境，通常不需要你手动安装 Python。请保持联网，等待终端和页面的后续进度。Python 3.12 及更早版本不能用于当前后端，但可以继续保留，程序会另行准备兼容版本。

首次创建环境时，如果你通过 `--python` 指定了解释器，无法运行或版本过旧时会提示该路径未被采用，并继续自动查找。已有环境可用时会优先复用。只有实际准备失败时才需要处理：先按 `Ctrl+C` 停止程序，再运行 `npm run repair`，完成后重新启动。使用自定义数据目录时，修复命令也要带上同一个 `--data-dir`。

### 自动下载 Python 会影响已有环境吗？

默认不会覆盖、升级或卸载已有 Python，也不会向其全局环境安装项目依赖。已有兼容 Python 只用于创建应用自己的虚拟环境；自动下载的 Python 保存在数据目录的 `python/`，依赖保存在 `source/.venv/`。下载时不会创建用户级 Python 命令入口、修改 PATH 或注册 Windows Python，外部 uv 环境变量也不能把依赖安装位置改到其他项目。用户配置的下载代理、镜像和证书仍可使用。

此保护从更新后的启动脚本生效；旧版可能已创建的命令入口或注册表记录不会自动删除，以免影响其他工具。

### 浏览器没有自动打开，或提示管理会话失效

- **本机随机口令模式**：在启动终端找到「本机登录链接」，复制完整链接到浏览器打开。每次重启后请使用**本次启动**打印的新链接，不要把完整登录链接分享给别人。
- **容器 / 固定口令模式**：直接访问管理页域名或端口，在登录页输入环境变量 `CHATGPT2API_WEB_TOKEN` 对应的管理员口令（登录页支持明文显示切换与明暗主题切换）。

### 历史任务提示「未授权的管理操作或接口路径」

通常是页面已更新，但终端里仍运行着旧版本服务。在原启动终端按 `Ctrl+C` 停止程序，再运行启动脚本，使用新打印的登录链接打开。只刷新网页不会更新后台服务。

### 提示端口已被占用

先检查是否已经启动过本程序；若有，在原终端按 `Ctrl+C` 停止后再启动。如果需要与其他程序同时运行，可以按下方示例更换端口。更换 API 端口后，也要同步修改第三方软件里的 API 地址。

### 账号已导入，但额度为 0，或生成图片失败

在「号池管理」点击「代理与额度」，填写自己代理软件实际使用的本机地址，测试连通性并保存，再点击「刷新全部额度」。能登录不代表一定有额度；还需要检查账号权限以及上游服务返回的错误。

## 可选：用命令启动和排查问题

以下命令均在**项目文件夹**里打开终端后执行。日常使用按上面的系统启动方式操作即可。

<details>
<summary>启动参数、下载代理和维护命令</summary>

也可以直接运行公共启动器：

```bash
node scripts/launch.mjs
```

不自动打开浏览器，或更换端口：

```bash
node scripts/launch.mjs --no-open
node scripts/launch.mjs --web-port 38661 --port 38660
```

指定数据目录，例如把数据放到其他磁盘：

```bash
node scripts/launch.mjs --data-dir "/你的/数据目录"
```

下载代理只用于准备运行环境。将下面的 `7897` 换成自己代理软件的实际端口，并保持代理软件运行：

```bash
# macOS / Linux 终端
CHATGPT2API_DOWNLOAD_PROXY=http://127.0.0.1:7897 node scripts/launch.mjs
```

```powershell
# Windows PowerShell
$env:CHATGPT2API_DOWNLOAD_PROXY = "http://127.0.0.1:7897"
node scripts/launch.mjs
```

账号登录、额度查询和图片生成使用的代理，在「号池管理」→「代理与额度」中设置。

检查和修复环境：

```bash
npm run status    # 查看环境与服务状态
npm run check     # 检查运行环境
npm run diagnose  # 查看后端日志
npm run repair    # 修复运行环境，请先停止程序
```

使用自定义数据目录时，维护命令也要指定相同目录，例如：

```bash
npm run repair -- --data-dir "/你的/数据目录"
```

开发时可运行 `npm run build` 生成管理页面，运行 `npm test` 执行本地测试。各系统上的完整启动、真实账号登录和生图仍需在对应环境验证。

</details>

管理页和 API 默认只供本机使用。更多安全说明见 [SECURITY.md](SECURITY.md)。

## 致谢与开源协议

- 致谢上游项目 [VisualLex/chatgpt2api-app](https://github.com/VisualLex/chatgpt2api-app) 与 `chatgpt2api` 后端。
- 欢迎通过 GitHub Issues / Discussions 反馈问题、分享使用技巧或提交 PR。
- 本项目采用 [MIT License](LICENSE) 开源协议。
