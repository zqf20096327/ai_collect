# 背景 #
学校开放了一个ai的模型调用服务，每天 7000 万免费额度，但是url是内网http明文，这就有了两个问题，第一个是外网无法访问，第二个就是明文http所造成的隐私泄露风险，在你到部署此服务的机房中间，任意一跳理论都能明文获取你的key，请求以及回复内容，本来想用我自己的校内服务器部署一个能保证加密，我看不到用户的密钥以及请求，但是最终都是要明文从网卡上流出去，最后放弃此路线，而改为学校webvpn轻量封装后以消除第三方信任假设。

# 架构解析 #
经过我的不懈努力~~ai大人的帮助下~~，解析webvpn ` webvpn.xxxx.edu.cn `采用**标准128位密码反馈模式**，将要访问的内网主机切分为序列  
例如：` http://172.xx.xx.xx/v1 ` 转为` https://webvpn.hfut.edu.cn/http/<hex(IV)><hex(C)>/v1/ `   然后转为访问，  
使用go编写
~~~mermaid
flowchart LR
    A[本机ai使用客户端] --> B[本地go桥接器] --> C[学校 WebVPN] --> D[校内模型平台]
~~~
登录后桥接器只保留**WEBVPN**会话*cookie*  
### 协议层适配 ###
webvpn本质是给浏览器看静态网页使用的，而**AI harness**需要长连接，流式，真正难点在于抹平两者协议冲突。  
#### 一 ####
面对网页网关对流式压缩的尾部处理不当，会导致SSE（高频流式）卡死，桥接器通过禁用上游gzip，实现输出干净SSE流（同时自动修复网关在流结束瞬间截断末尾字节导致的 JSON 解析报错与 Token `usage` 丢失问题）
#### 二 ####
面对推理模型思考耗时长，通过拆分首包响应超时与流式吐字空闲超时，避免超时被截断。

# 作者随笔 #
扎啤sc，就直接裸跑http啊，各种手段都不好使，还tm直接ip访问，生怕太安全了是吧，这一早还频频报错，给模型是不错，但你计费手段本就不适配现代harness，谁家输入，输出，缓存命中都按一token计费啊，哦，好像就没有缓存命中一说，跑harness上下文长了几轮烧没了，但至少有的用还不错，就是明文http这点难受。

---

# 使用指南 #

本项目 **100% 纯 Go 官方标准库实现（零第三方依赖）**，内置校内平台与合工大 WebVPN 默认地址，下载或编译后开盒即用。桥接器默认只监听本机回环 `127.0.0.1:8080`，不保存你的统一身份认证密码，也不存储你的大模型 `sk-...` 密钥。

### 1. 启动并登录 WebVPN

#### 方式 A：直接运行可执行文件（或源码编译）
如果你有 Go 环境（Go 1.24+），一行命令即可编译出几 MB 的单文件程序：
```bash
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o hfut-llm-bridge ./cmd/hfut-llm-bridge
```

启动并自动弹出浏览器独立登录小窗（Windows / macOS / Linux 桌面均支持）：
```bash
# Windows PowerShell
.\hfut-llm-bridge.exe -login

# macOS / Linux
./hfut-llm-bridge -login
```
- 弹出的窗口是调用你本机自带的 Edge / Chrome 创建的**全新空白临时窗口**（物理隔离你日常浏览器的隐私数据）；
- 在学校官方统一认证页输入学号密码与验证码登录成功后，桥接器会自动提取 `wengine_vpn_ticketwebvpn_hfut_edu_cn` 会话 Cookie、自动关闭小窗，并在后台每 8 分钟空闲自适应心跳保活。

#### 方式 B：本地 Web 面板手动粘贴 Cookie（通用 / 无浏览器耦合）
直接无参数启动程序后，用浏览器打开 **http://127.0.0.1:8080**：
1. 在浏览器登录 https://webvpn.hfut.edu.cn/login ；
2. 按 `F12` → `Application`（应用）→ `Cookies` → 复制 `wengine_vpn_ticketwebvpn_hfut_edu_cn` 的值（或整行 Cookie 字符串）；
3. 粘贴到本地控制台输入框点击「验证并保存 Ticket」即可立即热生效，无需重启。

#### 方式 C：无界面 Linux 服务器 / Docker 运行
```bash
HFUT_WEBVPN_TICKET="你的wengine_vpn_ticket值" ./hfut-llm-bridge
# 或通过参数传入：./hfut-llm-bridge -ticket "0123456789abcdef"
```

---

### 2. 接入 AI Harness 与常见客户端

桥接器启动后，所有支持 OpenAI 接口的工具统一填写：
- **Base URL**：`http://127.0.0.1:8080/v1`
- **API Key**：填入你在学校模型平台自己申请的 `sk-...`
- **常用模型 ID**：`DeepSeek-V4.1-Flash`、`Qwen3.8-Flash`、`GLM-5.3`（实际可用列表可随时通过 `/v1/models` 自动拉取）

#### ① Pi (`pi-coding-agent`)
编辑 `~/.pi/agent/models.json`：
```json
{
  "$schema": "https://pi.dev/schemas/models.schema.json",
  "providers": {
    "hfut": {
      "name": "HFUT Campus LLM",
      "baseUrl": "http://127.0.0.1:8080/v1",
      "api": "openai-completions",
      "apiKey": "$HFUT_API_KEY",
      "models": [
        { "id": "Qwen3.8-Flash", "reasoning": true, "contextWindow": 131072, "maxTokens": 16384 },
        { "id": "DeepSeek-V4.1-Flash", "reasoning": true, "contextWindow": 131072, "maxTokens": 16384 },
        { "id": "GLM-5.3", "reasoning": true, "contextWindow": 131072, "maxTokens": 16384 }
      ]
    }
  }
}
```

#### ② OpenAI Codex CLI
注意新版 Codex 默认走 `/v1/responses`，校内平台为标准 Chat Completions，需在 `~/.codex/config.toml` 中显式指定 `wire_api = "chat"`：
```toml
model = "Qwen3.8-Flash"
model_provider = "hfut"

[model_providers.hfut]
name = "HFUT Campus LLM"
base_url = "http://127.0.0.1:8080/v1"
env_key = "HFUT_API_KEY"
wire_api = "chat"
```

#### ③ OpenCode / Cline / Roo Code / Cursor / Cherry Studio
选择提供商类型为 **OpenAI Compatible（OpenAI 兼容）**，将 Base URL 设为 `http://127.0.0.1:8080/v1`，填入你的校内 `sk-...` 后点击获取模型列表即可直接使用。

---

### 3. 命令行可选参数

| 参数 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `-listen` | `127.0.0.1:8080` | 本地监听地址（默认强制锁定回环地址防局域网蹭用） |
| `-login` | `false` | 启动时若无有效会话，自动拉起本机浏览器独立窗口登录 |
| `-ticket` | 空（支持 `HFUT_WEBVPN_TICKET` 环境变量） | 直接注入 WebVPN Ticket |
| `-target` | `http://172.31.243.207/v1` | 校内目标 OpenAI 接口地址（学校换 IP 或端口时可自行覆盖） |
| `-webvpn` | `https://webvpn.hfut.edu.cn` | 学校 WebVPN 网关地址 |
| `-prefer-ipv4` | `true` | 优先解析连接 WebVPN 的 IPv4 地址（规避校外非教育网宽带的 CERNET2 IPv6 超时黑洞） |
| `-keepalive` | `8m` | 空闲期会话心跳保活间隔（有真实 API 请求时自动跳过） |
| `-allow-lan` | `false` | 允许监听非 `127.0.0.1` 地址（公共 Wi-Fi 下严禁开启） |

---

### 4. 常见问题与注意事项

1. **开了科学上网 / 全局 TUN 代理报 `403` 或连接失败？**
   学校 WebVPN 开启了境外 GeoIP 拦截，国外代理节点访问 `webvpn.hfut.edu.cn` 会直接返回 `403 Forbidden`。请务必在你的代理软件分流规则中将 `*.hfut.edu.cn`（及 `120.209.180.217`）设为 **`DIRECT`（国内直连）**。
2. **返回 `502 Bad Gateway`（`campus_upstream_502`）？**
   说明你的 WebVPN 隧道已正常连通进校，但校内模型平台服务器自身正在重启或临时宕机（此时桥接器会自动保持你的 WebVPN 会话有效，等学校后端恢复即可继续调用）。
3. **合规声明**：本工具仅供本校师生个人本地学习科研自用，请勿开启公网暴露或共享个人统一身份认证会话。
