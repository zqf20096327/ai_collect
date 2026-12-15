# CoverDrive · 实时语音 Agent

**坐席正在查保单，你插话了。该停的是播报，还是后台查询？**

CoverDrive 把实时语音和后台任务分开处理。你可以随时打断坐席，已经开始调用工具的独立任务仍能继续执行。这里用一段中文车险续保对话，演示如何查历史保单、改方案、重新报价，并在后台核对结果。

**[免登录在线试用](https://coverdrive.icecream.xin)**　·　[看完整演示](#演示视频)　·　[本地启动](#本地启动)　·　[工作原理](#工作原理)　·　[English](#english-quickstart)

![语音和后台任务的执行时序示意。用户插话，坐席停止播报，已启动的独立工具任务继续执行，结果返回后择机回复。](frontend/docs/voice-timeline.svg)

## 在线体验

1. 用 Chrome 或 Edge 打开[语音体验](https://coverdrive.icecream.xin)，点击 **拨号** 并允许麦克风。扮演演示客户，跟随开场确认身份和是否方便沟通。
2. 先说 **“按去年方案算一下今年的保费。”** 等坐席报出第一份保费，再插话说 **“等一下，三者险改成两百万，再算一次。只报价，先不下单。”** 如果原保额就是两百万，换一档试试。
3. 打开 **查看过程 → 工具执行**，展开核价记录，核对实际请求的险种、保额和工具返回值。也可以打开[保险演示后台](https://cdbackend.icecream.xin)查看演示数据。

> 在线体验免登录、无需自备 Key。浏览器通过麦克风和 WebSocket 传输语音，不接入真实电话网络（PSTN/SIP）。请只用合成资料，勿提供个人身份、车牌或联系方式。

<details>
<summary>演示数据、下单范围和自动挂断规则</summary>

体验环境提供 501 条合成客户资料。身份和沟通意愿确认后，坐席可按上年保障明细查询险种、保额和单位，再调用工具计算今年的保费。若资料缺失，坐席会补问。历史保费与新车价仅作示例输入，报价以工具结果为准。

共享环境会保留客户状态和到期日期的变化。只有当前选定的合成客户在确认方案并明确同意后，才允许写入隔离后台并返回演示保单回执。拒绝、禁联、已出单或资料不匹配时不办理。语音退保和批改等其他写操作保持关闭。演示记录不具备合同效力。

你可以用文字入口提交任务。手动挂断会关闭收音，已启动的任务可能继续。连续 50 秒未说话或输入有效文字会收到提醒，60 秒时自动挂断。静音时继续计时，心跳、静音音频和坐席播报不会延长时限。自动挂断会停止收音、播放和当前连接的后台任务。重新拨号即可再次体验。

站点可能因维护或供应商配置暂时不可用。页面可访问不代表所有模型服务都已通过端到端验证。

</details>

## 演示视频

看一次从询价、临时加保到核对后台记录的完整对话。也可以[在 B 站观看](https://www.bilibili.com/video/BV1cKyYzWE5C/)。

https://github.com/user-attachments/assets/ca541197-b3ef-4ce0-a747-68b1470182df

## 工作原理

| 想弄清的问题 | 实现 | 从哪里读起 |
| --- | --- | --- |
| 插话时怎样停止播放？ | 浏览器采集和播放音频，实时会话管理语音轮次与打断。 | [浏览器音频](frontend/src/ksa.js) · [实时会话](backend/voice_agent/realtime.py) |
| 查询为什么可以继续？ | Deep Agents 委派任务真正开始调用工具后，任务管理器将它转入后台。工具启动前的推理可以随当前轮取消。 | [工具事件](backend/voice_agent/agent.py) · [任务管理](backend/voice_agent/background.py) · [打断测试](backend/tests_ksa/test_realtime_background.py) |
| 改需求时，旧任务怎么办？ | 更新同一个尚未交付的方案时，可以用 `replaces_task_id` 替换旧任务。单纯插话不会撤销已启动的独立任务。 | [替换逻辑](backend/voice_agent/background.py) · [替换测试](backend/tests_ksa/test_realtime_replacement.py) |
| 如何区分报价和下单？ | MCP 适配器加载业务工具。写入前检查权限和本轮最终输入，演示出单还会核对选定客户的身份。 | [MCP 接入](backend/voice_agent/business_tools.py) · [授权与错误处理](backend/voice_agent/insurance.py) · [授权测试](backend/tests_ksa/test_insurance_authorization.py) |

想换一个业务场景，可以先读上表最后一行，再按业务替换工具、权限规则、[开场选客](backend/voice_agent/outbound.py)和提示词。保留实时对话与任务管理的测试，给新工具补上失败、取消和越权调用用例。

如果这段实现对你有用，欢迎点 **Star**。发现打断或报价异常时，欢迎[提交 Issue](https://github.com/IcecreamAgent/CoverDrive/issues/new)，附上浏览器版本、复现步骤和脱敏后的执行记录。

## 本地启动

**只想验证打断和任务逻辑，可以先跑下面的离线测试。** 自建语音需要自己的模型配置，完整复现选客与报价还需要[保险 MCP 服务](#保险业务工具)。

需要 Python 3.11+、Node.js 22.12+ 和 npm。浏览器推荐近期 Chrome / Edge，麦克风需 localhost 或 HTTPS 安全上下文。

```bash
git clone https://github.com/IcecreamAgent/CoverDrive.git
cd CoverDrive

python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r backend/requirements.txt
npm --prefix frontend ci

cp .env.example .env
```

安装依赖后，可以在没有 Key 和 MCP 服务的情况下测试插话、取消和业务写入限制。测试使用隔离的工具和语音事件。

```bash
python -m pytest -q -c backend/pytest.ini backend/tests_ksa/test_realtime_background.py backend/tests_ksa/test_insurance_authorization.py
```

### 配置模型和 Key

**本仓库不提供 API Key、模型账号或已配置模型。运行网页前需填写以下两组独立配置：**

| 用途 | 必须由你提供 |
| --- | --- |
| 端到端实时语音：连续对话、语音输入和输出 | `SEEDUPLEX_URL`、`SEEDUPLEX_MODEL`、`SEEDUPLEX_SPEAKER`、`SEEDUPLEX_API_KEY` |
| LLM：Deep Agents 任务推理、工具调用 | `LLM_BASE_URL`、`LLM_MODEL_ID`、`LLM_API_KEY` |

用编辑器打开上一步创建的 `.env`，填入你自己的配置。

- `LLM_BASE_URL` 填支持 **OpenAI Chat Completions 流式输出与工具调用**的 API 基地址；`LLM_MODEL_ID` 填该服务支持的模型 ID。
- 当前端到端适配器实现 **Seeduplex 原生 JSON WebSocket 协议**，支持工具调用、16 kHz PCM 输入及 24 kHz PCM16 输出。请选择兼容此协议的模型、地址和音色，并确认账号已有对应权限。它不是通用的任意语音供应商适配器；更换协议需要实现新的 provider。
- 端到端语音 Key 与 LLM Key 分别申请、分别填写，即使两个服务来自同一平台也不要假设凭据可通用。模型费用由你与自己的服务商结算。
- 若使用语音服务的旧版应用凭据认证，可将 `SEEDUPLEX_API_KEY` 留空，填写你自己的 `SEEDUPLEX_APP_ID`、`SEEDUPLEX_ACCESS_KEY`、`SEEDUPLEX_APP_KEY` 和服务要求的 `SEEDUPLEX_RESOURCE_ID`。优先推荐 API Key 方式。
- `.env` 仅保存在本机，已加入 `.gitignore`。不要将 Key 写入前端、源码、截图、日志或提交记录。

缺少配置时，页面会提示填写本地 `.env`；语音及任务请求失败关闭。补齐配置后重启后端，再开启语音。`/api/health` 只报告缺少的变量名及模型角色，不返回 Key 或具体模型 ID。

### 启动服务

在项目根目录打开两个终端。第一个终端运行后端。

```bash
npm run dev:backend
```

第二个终端运行前端。

```bash
npm run dev:frontend
```

打开 Vite 输出的本地地址（默认 `http://localhost:5173`），允许麦克风后开启语音。网页中的键盘输入同样需要上述两组配置。如果只有 LLM 配置，可以单独调用后端的 [`POST /api/text`](backend/app/main.py) 接口。

可检查后端状态：

```bash
curl -fsS http://127.0.0.1:8000/api/health
```

`ok: true` 表示进程可用；还需 `configured: true` 才代表必填配置齐全。配置检查不验证账号授权、余额、模型可用性或网络。供应商失败时界面保留错误反馈与重试入口，不会伪造成功结果。

## 保险业务工具

保险 MCP 是外部依赖，**仓库不附带保险服务、客户数据库或现成报价**。示例默认 `INSURANCE_TOOLS_ENABLED=false`、`INSURANCE_WRITES_ENABLED=false`，建议先用键盘输入验证 LLM 任务。

需要选客、查询、核价或保单相关演示时，先自行部署兼容的 MCP 服务，再填写 `INSURANCE_MCP_URL` 并开启 `INSURANCE_TOOLS_ENABLED=true`。工具不可用或无数据时会失败关闭；金额、折扣、报价、保单和风险结果必须来自工具，不使用模拟结果。当前页面的拨号按钮开启语音后会尝试查询一位续保客户。未配置 MCP 或关闭保险工具时，会显示“无法查询可联系客户”的错误，不会生成客户或报价；语音连接保留，你仍可继续说话。完整的选客与销售开场演示必须先配置可用的 MCP；修复后清空对话并重新拨号。

自动续保选客向 MCP 传递 `include_expired=false`，仅接受尚未过期的保单；服务端还会复核返回的到期日期。日期缺失、无效或已过期时不会播报销售开场。自建保险 MCP 请支持该过滤参数。

`INSURANCE_WRITE_SCOPE=all` 保持自建环境原有工具范围；`selected_customer_issue` 仅允许有当前选客的出单，不替代外部保险服务的数据隔离与身份校验。

业务写入默认关闭。启用前须自行完成鉴权、数据授权与测试，客户明确同意后才可出单；明确拒绝后停止推销。浏览器拨号不授权业务写入。

## 安全与部署边界

- Key 只由后端读取，前端仅通过同源 `/api`、`/ws` 访问后端。仓库不包含作者的私密配置、运行记录或具体部署模型。
- 本地默认无访问令牌，仅监听回环地址。任何非本机使用前配置 `VOICE_AUTH_TOKEN`（页面提供令牌输入），并配置 HTTPS、`ALLOWED_ORIGINS` 和 `FRONTEND_ORIGIN`，另外完成部署与安全评估。访问令牌不是服务商 API Key。
- 不建议直接公开开发服务器。本演示不提供生产用户系统、持久化多实例会话、真实电话网关或生产部署保证。
- 历史兼容 ASR/TTS 路径保留在源码中；当前默认原生端到端语音不需要单独 ASR/TTS Key。

## 离线验证

安装依赖后在根目录运行：

```bash
npm run verify
node scripts/check-public.mjs
```

测试使用 fake / 隔离 fixture，不需要真实模型 Key，不调用付费模型、真实客户或业务系统。`verify` 包括后端、前端、构建及本地交付合同测试；这些通过不代表真实模型兼容性、真人语音体验或远端 CI 已验证。

## 代码入口

- `backend/app/main.py`：FastAPI HTTP / WebSocket。
- `backend/voice_agent/`：原生语音协议、Deep Agents、独立任务、工具授权、打断与交付。
- `frontend/src/`、`frontend/public/`：界面、音频采集与播放。
- `backend/tests/`、`backend/tests_ksa/`、`frontend/tests/`：离线测试。
- `AGENTS.md`、`PROJECT_PROFILE.md`、`scripts/agent/`：项目约束与本地交付工具。

## English quickstart

CoverDrive is an open-source, browser-based voice agent for Mandarin auto insurance renewals. Interrupt the agent mid-sentence and inspect the background tool call. The browser uses a microphone and WebSocket. There is no PSTN or SIP connection.

- **[Try the hosted demo](https://coverdrive.icecream.xin)** without signing in or providing API keys. Click **拨号** (start), allow microphone access and answer the opening questions in Mandarin. Use only the provided synthetic data.
- Ask **“按去年方案算一下今年的保费”** (quote last year's coverage). After you hear the first price, interrupt with **“三者险改成两百万，只报价，先不下单”** (change third-party liability coverage to two million yuan, quote only). Open **查看过程 → 工具执行** to inspect tool activity. [Watch the walkthrough](https://www.bilibili.com/video/BV1cKyYzWE5C/) if you prefer to skip the microphone.
- **Run locally** with Python 3.11+ and Node.js 22.12+. Follow the [setup commands](#本地启动) and edit the copied [environment file](.env.example). Supply a Seeduplex-compatible realtime voice service and an OpenAI Chat Completions endpoint with streaming and tool calling. Start `npm run dev:backend` and `npm run dev:frontend` in separate terminals.
- **Business tools** require a separate insurance MCP server. The repository includes the adapter. You supply the customer database and pricing service. Writes are off by default. Run `npm run verify` for offline tests without paid services.

## 许可证

本项目采用 [MIT](LICENSE) 许可证。第三方依赖和模型资源遵循各自许可，见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
