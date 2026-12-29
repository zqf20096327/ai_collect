# YumiBot v3

YumiBot 是面向小团队的自托管 AI 云电脑。每位用户有独立的 Linux 桌面、浏览器、工作区和多条会话，可以在网页里交给 Agent 执行任务，也可以通过 noVNC 接管桌面。管理员集中管理模型账号、访问策略和额度。

一台 Linux 服务器就能运行完整服务。内置的 `gatewayd` 直接连接模型供应商，无需 `new-api`、个人电脑上的 CLI 登录态、外部数据库或出口代理。实际使用模型需要可用的供应商账号和网络连接。

原生支持五种引擎：**Claude Code**、**Codex**、**Grok**、**Antigravity**（隔离的 ACP worker 运行订阅会话，也支持 Gemini API Key）和 **DeepSeek / dsh**。

## 阿里云 ECS / VPS 公网 HTTPS 部署

使用专用 Linux x86-64 主机，安装 Docker Engine（rootful、iptables 后端）、支持 `dockerfile_inline` 的 Docker Compose、OpenSSL、curl、iptables、flock 和 Caddy。当前用户需能运行 `docker info`，创建宿主机目录时需要 sudo。构建需要访问镜像仓库、Go 模块、npm、系统软件源和 Chrome 下载站。

1. 把域名的 A 记录指向服务器。安全组允许 TCP 80 用于证书验证和 HTTPS 跳转。**首次注册前，TCP 443 只允许管理员的来源 IP**，SSH 也只授权给运维人员。不要公开 8090、8091、9090、9091 或桌面端口。
2. 在仓库根目录初始化并启动服务。脚本创建数据和技能目录，生成权限为 `0600` 的 `.env`，再验证 Compose 配置。已有部署请保留原密钥，跳过初始化。

   ```bash
   ./scripts/init-prod.sh
   docker compose up -d --build
   docker compose ps -a
   ./deploy/aliyun-firewall.sh --dry-run
   sudo ./deploy/aliyun-firewall.sh
   ./scripts/smoke-check.sh
   ```

   `sandbox-image` 和 `acp-worker` 是镜像构建服务，正常完成后显示 `Exited (0)`。等 `sandboxd` 启动后再运行检查。
3. 将 [Caddy 配置示例](deploy/Caddyfile.example) 里的 `your-domain.example.com` 换成实际域名，合并到宿主机 Caddyfile 后执行 `sudo systemctl reload caddy`。[Caddy 自动申请和续期证书](https://caddyserver.com/docs/automatic-https)，并转发 WebSocket。已有证书的 Nginx 用户可改用 [Nginx 示例](deploy/nginx.conf.example)。从允许访问的电脑执行 `BASE_URL=https://your-domain.example.com ./scripts/smoke-check.sh`。
4. 打开 HTTPS 域名，**首位用户无需邀请码，注册后自动成为管理员**。确认管理员身份后再放开团队访问。后续注册仅限邀请码，管理员在 **Settings → Users & quotas** 为队友创建邀请码并设置额度。
5. 在 **Settings → Providers** 配置账号池并通过 **Test** 检查连通性。API Key 账号需设置正数的单次预留额度，例如 500000 微美元等于 0.50 美元。在 **Settings → Runtime** 设置 Auto 优先顺序，选择 **Wake** 检查桌面，再创建会话发送消息。

### 网桥防火墙

[防火墙脚本](deploy/aliyun-firewall.sh) 作用于本机所有 `br-*` 和 `docker0` 网桥的 IPv4 流量。它放行已有连接、Docker 网桥上的 C3（TCP 9090）和 C4（TCP 8091），拦截[阿里云实例元数据](https://www.alibabacloud.com/help/en/ecs/user-guide/view-instance-metadata)、`169.254.169.254`、`100.64.0.0/10` 和 RFC1918 私网，公网访问沿用原有规则。[DOCKER-USER](https://docs.docker.com/engine/network/firewall-iptables/) 处理转发及已转换地址的流量，[INPUT](https://man7.org/linux/man-pages/man8/iptables.8.html) 处理发往宿主机的流量。若启用 IPv6，需单独配置相应策略。

- 默认从 Docker 默认网桥读取地址。手动指定时用 `sudo DOCKER_BRIDGE_IP=172.17.0.1 ./deploy/aliyun-firewall.sh`，地址应与 `.env` 一致。
- 如需私网出口代理，在 Compose 启动后执行 `sudo OUTBOUND_PROXY_HOST=10.1.2.3 OUTBOUND_PROXY_PORT=3128 ./deploy/aliyun-firewall.sh`，只为网关网桥放行该 TCP 目标，再在下方网络设置中填写代理。
- 规则可重复应用。主机重启、防火墙重载或重建代理所用的网桥后，在开放桌面访问前重新应用。执行 `sudo ./deploy/aliyun-firewall.sh --remove` 可撤销。

### 本机 HTTP 调试

仅限回环地址。首次安装用 `./scripts/init-prod.sh --local-http`，再执行 `docker compose up -d --build`，访问 [http://127.0.0.1:8090](http://127.0.0.1:8090)。切换到公网 HTTPS 前将 `.env` 的 `SECURE_COOKIES` 改为 `true` 并执行 `docker compose up -d sandboxd`。

### 订阅授权与网络

- 如果访问供应商需要代理，先在 **Settings → Network → Outbound proxy** 填写网关容器可达的地址和端口，例如 `http://proxy.example.com:3128`。容器中的 `127.0.0.1` 指向容器自身。网关不会自动读取宿主机代理，且需要在本地将供应商域名解析到公网地址。
- 在 **Providers → Connect → Subscription** 发起浏览器授权。批准后，浏览器跳转到 `localhost` 或 `127.0.0.1` 时可能显示连接被拒绝。直接将地址栏的完整网址粘贴到原对话框，Claude 也可粘贴完整的 `code#state`。请勿分享回调网址、授权码或密钥。网络错误可在会话过期前重试，授权码失效时选择 **Start over**。
- 可在 **Advanced** 填写配套的 Client ID 和 Client Secret，也可在网关设置 `GATEWAY_<ENGINE>_CLIENT_ID` 和 `GATEWAY_<ENGINE>_CLIENT_SECRET`（`CLAUDE`、`CODEX`、`GROK`）。环境中的密钥只用于对应的客户端和令牌端点。修改 Compose 环境后执行 `docker compose up -d gatewayd`，再重新授权。
- Antigravity 订阅通过 `antigravity acp --login` 授权。将浏览器返回的授权码粘贴到对话框。网关为订阅请求启动隔离的 ACP worker，只挂载对应账号的登录目录。也可以在 Antigravity 下配置 Gemini API Key，使用 `https://generativelanguage.googleapis.com`。

### 部署变量

| 变量 | 用途 |
| --- | --- |
| `GATEWAY_MASTER_KEY` | 32 个随机字节的标准 Base64 编码。仅注入网关，恢复账号库时必须使用原密钥。 |
| `GATEWAY_CONTROL_SECRET` | 至少 32 字节，独立生成。仅控制面和网关共享，用于认证 C1。 |
| `SECURE_COOKIES` | Compose 和初始化脚本默认 `true`。仅 `--local-http` 设为 `false`。 |
| `DOCKER_GID` | 宿主机 Docker socket 的数字组 ID。 |
| `DOCKER_BRIDGE_IP` | Docker 默认网桥的 IPv4 网关地址，应与 `host-gateway` 一致。用于 C3 和 C4。 |
| `SANDBOXD_ADDR` | Web 监听地址，默认 `127.0.0.1:8090`。 |

## 架构与隔离

| 组件 | 职责与边界 |
| --- | --- |
| `sandboxd` | 托管构建好的 Web UI、REST、WebSocket 和 noVNC，管理会话、权限、短期票据和桌面。独占 `/srv/yumibot/data/yumibot.db`。使用主机网络连接只绑定主机回环的动态 C2 与 VNC 端口。 |
| `gatewayd` | 独占 `gateway-db` 卷里的 `gateway.db`，负责账号凭证加密、OAuth、账号轮换、限额与用量。独立网桥允许访问上游 HTTPS。C1 只监听网关容器内的 `127.0.0.1:9091`，由 `control-socket` 在同一网络命名空间转接到私有 Unix socket。 |
| 用户桌面 | 每人单独的 Docker 网络、XFCE、Chrome 和 `turn-runner`。五种引擎通过各自的适配器使用短期票据访问 C3（网桥端口 9090）。协作开启后，持有对应票据的任务可以访问 C4（网桥端口 8091）的 `delegate_task`。 |

- 默认每个桌面 4096 MiB、2 CPU。空闲 10 分钟暂停，累计空闲 60 分钟停止。运行中的任务和已连接的 VNC 会话保持活跃。管理员修改休眠时间后下一轮扫描生效，资源和挂载在下次冷启动或 Reset 时生效。Reset 保留 `/workspace` 和 `/home/ubuntu` 两个持久化目录。
- 可在宿主机的 `/srv/yumibot/skills` 下放置公开给所有桌面的技能文件。在设置中填写该目录或其子目录的绝对路径，即可只读挂载到 `/opt/yumibot/skills`。留空关闭。容器与宿主机使用相同的绝对路径，便于 Docker 正确解析绑定挂载。
- Auto 默认依次检查 Claude Code、Codex、Grok、Antigravity、DeepSeek，优先选择有健康账号且账号不在冷却期的已注册引擎。修改顺序后，下次选择立即生效。如果两秒内无法获取账号列表，或没有符合条件的引擎，Auto 会按相同顺序选择第一个已注册的引擎。账号轮换由网关在同一引擎内完成。三个全局策略分别控制手动选模型、执行细节和多 Agent 协作。
- `sandboxd` 和 `gatewayd` 都挂载 Docker socket，分别管理用户桌面和隔离的 ACP worker。该权限等同宿主机管理权限，请保护管理员账号、宿主机和 `.env`。桌面无 Docker socket 或供应商登录目录。工作区文件操作经 `internal/fsroot`，对话历史和实时事件统一经 `internal/policy.Project`。
- 每用户网络和容器隔离不能替代防火墙。部署前限制桌面对宿主机管理服务、内网和云元数据地址的访问，仅放行必要的网关、协作端点和公共网络。Docker 共享宿主机内核，建议在专用节点上为受信任团队运行。

详见[架构与边界](docs/architecture.md)和[组件契约](docs/implementation-plan.md)。

## 运维与迁移

通过 `docker compose logs --tail=100 sandboxd gatewayd control-socket` 排查启动问题。升级代码后执行 `docker compose up -d --build`。用户桌面由控制面单独管理，Compose 停机后仍可能运行。

升级后，Auto 顺序中的旧名称 `gemini` 会自动映射到 `antigravity`，重复项只保留第一次出现的位置。旧版 Gemini 账号需在 Antigravity 下重新配置。

迁移前先结束任务，停止服务和用户桌面，确认没有进程写入数据目录。备份整个 `/srv/yumibot/data`、技能目录和 `yumibot_gateway-db` 卷，并单独安全保管 `.env`。不要使用 `docker compose down -v` 删除持久卷。在新服务器恢复数据及文件所有权，使用原主密钥，重新获取 Docker 组 ID 和网桥地址，再按上面的命令启动。

## 开发与 CI

使用 Go 1.27、Node.js 24 和支持 CGO 的 C 编译器。以下命令与仓库 CI 的检查范围一致。

```bash
npm --prefix web ci
npm --prefix web run build
node --test web/tests/*.test.mjs
export CGO_ENABLED=0
go test -v ./internal/archcheck/...
go test -v ./internal/server -run TestAllHarnessesEndToEndMatrix
go test ./...
CGO_ENABLED=1 go test -race ./...
go vet ./...
for cmd in sandboxd gatewayd turn-runner; do
  go build -o "/tmp/$cmd" "./cmd/$cmd"
done
```
