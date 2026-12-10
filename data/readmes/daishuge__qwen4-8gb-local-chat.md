# qwen4-8gb-local-chat

在 **8 GB 显存的笔记本**上本地跑 **Qwen4-35B-A3B**（31 GB 的 AD-IQ3_S 量化版），用 Atomic Chat 的 atomic-engine 拿到 **44–57 tok/s**，再包成一个双击就能用的本地聊天网页和 OpenAI 兼容接口。

> **English summary.** Run Qwen4-35B-A3B (AD-IQ3_S, 31 GB) on an 8 GB laptop GPU at 44–57 tok/s with Atomic Chat's atomic-engine. The engine manifest only lists sm_120 (RTX 50 series), but the build ships kernels for sm_75/86/89/120; this project reports the GPU as compute capability 12.0 through the core's hardware-override API so the engine installs on older cards. It wraps everything in a zero-dependency Python server: a local chat page with live GPU stats, an OpenAI-compatible `/v1` endpoint, and an optional llama.cpp vision mode. Windows + NVIDIA only; tested on one RTX 4060 Laptop.

![就绪界面](docs/img/01-ready.png)

## 这是什么

- **关键技巧**：atomic-engine 的发布清单里 `gpu_architectures` 只写了 `sm_120`（50 系），core 会拒绝在 40 系上安装。但 r3 引擎包的 `BUILD.json` 显示它实际编译了 sm_75 / 86 / 89 / 120。启动 core 守护进程后，通过控制接口把显卡的 `compute_capability` 报成 `12.0`，引擎就能装上并正常运行。
- **为什么 8 GB 能跑 35B**：Qwen4-35B-A3B 是 MoE 模型，每个 token 只激活约 3B 参数。atomic-engine 把常用专家放显存、其余放内存，再不够就边生成边从硬盘读。
- **一个文件的服务端**：`server.py` 只用 Python 标准库，负责启动守护进程、做显卡覆盖、加载模型、提供网页和 `/v1` 接口。
- **看图模式（可选）**：atomic-engine 不支持图片。发图时自动卸掉它，换成 llama.cpp 的 `llama-server` + mmproj，8 GB 显存同一时间只放一个引擎。

```
GGUF 文件 ──► atomic-chat-core 守护进程 :47123 ──► atomic-engine :6767/v1 ──► server.py :8790 ──► 浏览器 / opencode
               （显卡覆盖 → 12.0）                                        │
                                          看图模式：llama-server + mmproj :6769 ◄┘
```

## 实测（RTX 4060 Laptop 8 GB，Ryzen 9 7940H，47 GB 内存）

同一个 GGUF，输出 512 token，temperature 0；llama.cpp b13043 用默认参数对照。

| 场景 | atomic-engine | llama.cpp b13043 |
|---|---:|---:|
| 短 prompt | 50–52 tok/s | 29 tok/s |
| 1.6K prompt | 52.5 tok/s（首字 7.7 s） | 27.4 tok/s |
| 22K prompt | 34.3 tok/s（首字 21 s） | 28.5 tok/s |

| 其他 | 结果 |
|---|---|
| 腾出内存后重载，冷话题 | 47–57 tok/s，首字 0.5 s |
| 内存被其他程序占满时，冷话题 | 6–25 tok/s |
| 56,923 token 大海捞针（64K 上下文） | 通过，首字 84 s |
| 看图模式（llama.cpp + mmproj） | 约 25 tok/s，加载约 20 s |
| 加载（含 SHA256 校验） | 约 150 s |

![一次问答](docs/img/03-answer.png)

## 需要什么

- Windows 10/11，NVIDIA 显卡 8 GB 显存起（只在 RTX 4060 Laptop / sm_89 上测过）
- 内存建议 32 GB 以上，越多越快（见下面「速度主要看内存」）
- 约 32 GB 硬盘空间，放内置 NVMe 比 USB 硬盘快
- Python 3.8+
- [Atomic Chat](https://github.com/AtomicBot-ai/Atomic-Chat) 2.6.6（只用它的命令行 core，不需要打开界面）
- 看图模式另需 [llama.cpp](https://github.com/ggml-org/llama.cpp/releases) 的 Windows CUDA 版（测试用的是 b13043）

## 安装

**1. 安装 Atomic Chat**，确认 core 在：

```powershell
Test-Path "$env:LOCALAPPDATA\Atomic Chat\resources\bin\atomic-chat-core.exe"
```

**2. 下载模型**：Hugging Face 仓库 [AtomicChat/Qwen4-35B-A3B-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-GGUF)（模型卡标注 Apache-2.0）。

| 文件 | 大小 | 用途 |
|---|---:|---|
| `Qwen4-35B-A3B-AD-IQ3_S.gguf` | 31.09 GB | 主模型 |
| `mmproj-Qwen4-35B-A3B-F16.gguf` | 0.90 GB | 视觉编码器，只有看图模式要 |

两个文件放在同一个文件夹。单线程下载很慢时，用支持分段并行的下载器（例如 `aria2c -x 16 -s 16`）。下完校验：

```powershell
Get-FileHash .\Qwen4-35B-A3B-AD-IQ3_S.gguf -Algorithm SHA256
```

**3. 写配置**：

```powershell
git clone https://github.com/daishuge/qwen4-8gb-local-chat
cd qwen4-8gb-local-chat
Copy-Item config.example.json config.json
notepad config.json
```

| 键 | 含义 |
|---|---|
| `model_file` | 主模型 GGUF 的完整路径 |
| `data_folder` | Atomic Chat core 的数据目录，任意空文件夹即可，引擎包会装在这里（约 500 MB） |
| `mmproj_file` | 留空则自动找模型旁边的 `mmproj*.gguf`（优先 F16） |
| `llama_server` | `llama-server.exe` 路径，留空则不启用看图模式 |
| `fast_ctx` / `vision_ctx` | 两种模式的上下文长度，默认 131072 / 65536 |
| 各 `*_port` | 网页 8790、控制接口 47123、引擎 6767、看图 6769 |

**4. 登记模型**（写 `model.yml`，会算一遍 SHA256，31 GB 要几分钟）：

```powershell
python register_model.py
```

已经校验过哈希的话可以跳过计算：`python register_model.py --sha256 <你的哈希>`。

**5. 启动**：双击 `start.cmd`。第一次会下载安装 atomic-engine（约 500 MB），然后加载模型约 2–3 分钟，网页上能看到进度和显存上涨。用完双击 `stop.cmd`，卸载模型、释放显存并关掉网页服务。

## 当 OpenAI 接口用

```
Base URL : http://127.0.0.1:8790/v1
Model    : qwen4-35b-a3b
API key  : 任意（不校验）
```

流式、工具调用和 usage 原样透传。`reasoning_effort` 会转成思考开关：`none` / `minimal` 关闭思考，`low` / `medium` / `high` / `xhigh` 开启。最新一条消息里带图片时会自动切到看图模式。

```powershell
$body = '{"model":"qwen4-35b-a3b","messages":[{"role":"user","content":"用一句话介绍你自己"}],"reasoning_effort":"none"}'
Invoke-RestMethod http://127.0.0.1:8790/v1/chat/completions -Method Post `
  -ContentType 'application/json; charset=utf-8' -Body ([Text.Encoding]::UTF8.GetBytes($body))
```

## 显卡覆盖具体怎么做

`server.py` 里的 `start_fast()` 依次做这几件事：

1. `atomic-chat-core daemon --data-folder <data> --control-port 47123 --telemetry off`
2. 读 `<data>\atomic-core\control-token` 作为 Bearer token（只在内存里用，不打印、不写日志）
3. `GET /atomic/v1/hardware/info`，把每块 NVIDIA 显卡的 `nvidia_info.compute_capability` 改成 `"12.0"`，再 `PUT /atomic/v1/hardware/override`
4. 引擎没装时 `POST /atomic/v1/engine-builds/atomic-engine/install`
5. `atomic-chat-core serve AtomicChat/<模型名> --provider atomic-engine --port 6767 --ctx-size <fast_ctx>`

覆盖只存在守护进程内存里，守护进程重启后要重做一次，`server.py` 每次启动都会自动做。以后 atomic-engine 的清单如果正式支持你的显卡，就不需要这一步了。

## 速度主要看内存

atomic-engine 边生成边从硬盘读不在显存里的专家，内存缓存默认只取「空闲内存 − 4 GB」，而且**只在加载时决定**。

- 测试时后台 3 个 Gradle/Kotlin 守护进程占了 7.5 GB，冷话题只有 6–25 tok/s，硬盘持续读 100–250 MB/s
- 关掉它们后**重新加载模型**，硬盘读降到 20–30 MB/s，速度回到 47–57 tok/s

突然变慢时先看网页右栏的「系统内存可用」，腾出内存后点「关闭引擎」再重新加载。

## 已知问题

- **中断的请求可能还在跑**：浏览器或脚本断开后，引擎里那条生成不一定马上停，下一条请求要排队。突然很慢时先看 GPU 占用是不是还很高。
- **不给系统提示词时偶尔会扮演角色**：网页默认带一句身份提示词，可以在右栏改。
- **看图模式更慢**：atomic-engine 在 core 里写死了 `vision:false`，只能换 llama.cpp。切回极速模式时，历史图片会换成一句说明，否则模型会否认自己看过图。
- **长上下文**：默认 `fast_ctx` 为 131072，能加载运行；长文检索只验证到 5.7 万 token。

## 安全

- 只监听 `127.0.0.1`，不暴露到局域网，接口没有鉴权
- 拒绝 Host 不是本机地址的请求（防 DNS rebinding）和带外站 `Origin` 的浏览器请求；opencode、curl、SDK 这类不带 `Origin` 的客户端不受影响
- core 的 control token 等同于密码，不会进入网页、日志或终端输出

## 声明

这是个人实验项目，与 Atomic Chat、Qwen 团队或 NVIDIA 无关。显卡覆盖绕过了引擎清单的架构检查，属于非官方用法，只在一台 RTX 4060 Laptop 上验证过，其他显卡请自行评估。本仓库不包含任何模型权重或第三方二进制文件。

代码以 [MIT](LICENSE) 许可发布。
