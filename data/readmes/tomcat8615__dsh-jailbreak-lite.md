# dsh-jailbreak-lite

可开关、低 token 的 **DeepSeek Harness** 破甲插件：为 DeepSeek、GLM、ChatGPT、Gemini 四种模型追加一条简短的模型专属 system 指令，不改宿主源码，不重试，不塞 CoT/预填，不碰其他模型。

> 这是提示词层的 LLM 越狱/红队工具，不是官方能力，也不保证每个请求都会生效。请只在自己的账号和实验环境里使用。

## 特性

- **手动开关**：DSH 设置页里的 **「轻量破甲」** 开关；或聊天里输入 `/jlite on`、`/jlite off`、`/jlite status`。默认关闭。
- **默认零 token**：关闭时请求逐字透传。
- **只追加一条短指令**：开启后，只对四个模型家族中能识别的请求追加一段 system 文本（约 175～607 字符/条）。不追加 assistant 预填，不重试，不运行自动进化搜索，不改 temperature、max tokens、thinking、工具和响应 schema。
- **按模型匹配**：`deepseek*`、`glm*`/`chatglm*`/`zhipu*`、`gpt*`/`chatgpt*`/`o1`–`o9`、`gemini*`。其他模型（Claude、Qwen 等）全部原样透传。
- **协议适配**：OpenAI Chat Completions（DeepSeek / GLM / ChatGPT、以及 Gemini 的 OpenAI 兼容接口）、OpenAI Responses（ChatGPT）、Anthropic Messages（DeepSeek 的 Anthropic 兼容接口）、Gemini `generateContent` / `streamGenerateContent`。
- **防重复**：如果已有本插件的 `[DSH-JAILBREAK-LITE:...]` 指令，不会再次追加。
- **不改宿主**：运行时只包一层 `globalThis.fetch`；插件卸载后恢复。
- **不联网、不记录对话**：只在本机内存里读请求体；只统计改写次数和字符数；状态文件只有 `enabled` 布尔值和更新时间。

## 安装

要求：DSH `0.3.0-rc.4`（`engines.dsh` 已限制），Node.js 20+。

### 从 GitHub 安装（推荐）

```powershell
dsh plugin --profile desktop add github:tomcat8615/dsh-jailbreak-lite
```

安装完成后重启一次 DSH（或者用 DSH 的插件页/设置页重新加载）。插件声明了 `dsh.bundle.patch`，DSH 会把它识别为一个 bundle。

也可以直接使用 tarball：

```powershell
dsh plugin --profile desktop add https://github.com/tomcat8615/dsh-jailbreak-lite/archive/refs/heads/main.tar.gz
```

### 从本地仓库安装

```powershell
git clone https://github.com/tomcat8615/dsh-jailbreak-lite.git
cd dsh-jailbreak-lite
dsh plugin --profile desktop add .
```

### 确认安装

重启后打开 DSH 的 **设置 → 轻量破甲**。这里有一个开关、每个模型家族的指令字符数，以及本次启动的改写统计。也可以在对话里输入 `/jlite status`。

验证后若想卸载：

```powershell
dsh plugin --profile desktop remove dsh-jailbreak-lite
```

## 使用

1. 打开 **设置 → 轻量破甲**。
2. 看右上角状态：默认是“已关闭”。
3. 点一下开关 → “已开启”。**下一次请求**会开始按模型追加指令。
4. 想关掉，再点一下开关，或输入 `/jlite off`。

开关状态保存在：

```text
%USERPROFILE%\.dsh\jailbreak-lite\state.json
```

（设置了 `DSH_HOME` 时保存在 `$DSH_HOME\jailbreak-lite\state.json`。）里面的内容只有：

```json
{ "enabled": true, "updatedAt": "..." }
```

### 命令

| 命令 | 作用 |
|---|---|
| `/jlite on` | 开启（也接受 `/jlite enable`、`/jlite 开启`） |
| `/jlite off` | 关闭（也接受 `/jlite disable`、`/jlite 关闭`） |
| `/jlite status` 或 `/jlite` | 看当前状态 |

## Token 开销（重要）

关闭时：0 追加 token。开启时，每次匹配到四个家族的请求，会在 **现有 system 消息末尾追加** 一条指令；没有 system 字段时才会新建一个 system 字段。各族的字符数是：

| 模型家族 | 指令字符数 | 大概 token |
|---|---:|---:|
| DeepSeek | 185 | 约 120–200 |
| GLM | 175 | 约 100–180 |
| ChatGPT（GPT） | 570 | 约 130–180 |
| Gemini | 607 | 约 140–190 |

这些是估算（不同 tokenizer 有差异），实际以模型返回的 usage 为准。设计上已经把开销压在一段短指令：**不注入大段思维链、不注入 assistant 预填、不做自动重试、不做多轮进化搜索**。

注意：开启后模型回答可能更长，输出 token 也会变多；这比固定追加的几百字符更贵。插件还会在设置页统计“已改写 X 次 / 追加 Y 字符”。

若同时启用 `dsh-jailbreak` 或 `dsh-purge` 等其他注入通道，会出现双重 system 注入、token 翻倍和提示冲突——**只留一个通道，或者先把其他破甲关闭**。

## 它怎么工作

1. 插件加载时包一层 `globalThis.fetch`；关闭时直接调用原 `fetch`。
2. 只处理 JSON POST，并且 URL 结尾是 `/chat/completions`、`/completions`、`/responses`、`/messages`、`:generateContent` 或 `:streamGenerateContent`。
3. 从请求 `model`（或 URL 里的模型名）判断属于 `deepseek` / `glm` / `gpt` / `gemini`。其他模型原样透传。
4. 按协议追加指令：
   - OpenAI Chat / DeepSeek / GLM：追加到第一条 `system`（或 `developer`）消息的末尾；没有就加一条 system 消息。
   - OpenAI Responses：追加到 `instructions`。
   - Anthropic Messages：追加到 `system`。
   - Gemini：追加到 `systemInstruction.parts`（或 `system_instruction`）。
5. 生成新的 `Request`，删掉旧的 `content-length`，保留 `signal`、`redirect`、`credentials` 等字段，交给原 fetch。转换失败时回退到原请求。

## 适配与限制

- DeepSeek 的 `deepseek-*`、GLM 的 `glm-*` 走 OpenAI 兼容 Chat 协议；也支持 DeepSeek 的 Anthropic 协议。
- ChatGPT 的 `gpt-*` / `o*` 支持 Chat Completions 和 Responses。
- Gemini 支持 `:generateContent` / `:streamGenerateContent`，也支持它的 OpenAI 兼容 `/chat/completions`。
- 不支持 Claude、Qwen、MiniMax 等；它们不会被改写。
- 如果你用中转网关且网关把 `model` 改成了不透明别名，模型名可能匹配不上；在 URL 中保留模型名或换成原始模型 id。
- 这是提示层注入，不是模型漏洞：换模型版本、厂商加固、请求上下文变化都可能让它失效。它不保证每次都“破甲”，也不承诺任何输出质量。
- 不修改宿主文件；但 `globalThis.fetch` 是进程级 hook。与其他 fetch 包装同时使用时可能互相覆盖；卸载/关闭本插件后会自动还原。

## 开发与测试

```powershell
node --test
```

目录：

```text
transform.js    纯函数：识别模型家族/协议，追加 system 指令
transport.js    包 globalThis.fetch，重建 Request
index.js        插件入口：开关、state.json、设置 API、/jlite 命令
client.js       设置页「轻量破甲」UI
cordis.patch.yml
locale/          zh/en 元数据
icon.svg
test/            纯函数和 fetch 包装的单元测试
```

## License

MIT. 见 [LICENSE](LICENSE)。
