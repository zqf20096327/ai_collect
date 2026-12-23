# Bragi

Bragi 是一个在本机运行的中文互动故事书房。给出一句设定或留空，先读一段引子，再决定主角下一步做什么。故事可以跨回合保留人物关系、地点、事件和之前的选择，也可以在同一个世界里换一位主角。

## 选择创作引擎

| 引擎 | 使用条件 | 适用场景 |
| --- | --- | --- |
| Codex（网页默认） | 安装 Codex CLI 并使用 ChatGPT 登录 | 通过本机的 `codex exec` 创作，使用账号额度 |
| DeepSeek API | 设置服务端环境变量 `DEEPSEEK_API_KEY` | 可选 `deepseek-flash` 或 `deepseek-v4-pro`，使用 DeepSeek API 余额 |
| Demo（命令行） | 无需账号和密钥 | 使用固定示例离线检查流程 |

每篇新故事单独选择引擎。续写时沿用该篇故事保存的引擎和模型。创建世界需要分阶段生成背景、场景、人物和引子，可能产生多次请求。Codex 和 DeepSeek 都需要联网，所选服务会收到本次生成所需的故事上下文。

## 安装

需要 Git 和 Python 3.10 或更高版本。在项目根目录执行后续命令。

```sh
git clone https://github.com/wailers9/bragi.git
cd bragi
```

### Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e .
```

### macOS 与 Linux

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
```

## 配置引擎

### Codex

按 [Codex CLI 安装说明](https://developers.openai.com/codex/cli/) 安装命令行工具。在运行 Bragi 的账号下完成登录。

```sh
codex login
codex login status
```

选择 ChatGPT 登录。Bragi 在临时目录中用只读模式和 JSON Schema 启动独立任务。故事连续性来自本地存档，其他 Codex 聊天不会自动带入。若提示找不到命令，请确认运行服务的终端可以执行 `codex exec --help`。

### DeepSeek

在 [DeepSeek 开放平台](https://platform.deepseek.com/) 创建密钥。下面的命令会隐藏键入的内容。启动服务前，在同一终端设置环境变量。如果已有 Bragi 实例，请先停止旧实例。

Windows PowerShell

```powershell
$secret = Read-Host "DeepSeek API Key" -AsSecureString
$env:DEEPSEEK_API_KEY = [System.Net.NetworkCredential]::new("", $secret).Password
Remove-Variable secret
.\Start-Bragi.cmd
```

macOS 与 Linux（Bash）

```bash
read -rsp "DeepSeek API Key: " DEEPSEEK_API_KEY
echo
export DEEPSEEK_API_KEY
python -m story_world.web
```

在创建世界或新故事时选择 **DeepSeek API** 和模型。密钥仅从服务进程的环境变量读取，无需填写在网页、命令行参数或配置文件中。项目使用 [DeepSeek 官方接口](https://api-docs.deepseek.com/) 的 [JSON 输出模式](https://api-docs.deepseek.com/guides/json_mode)，收到响应后校验结构。遇到 HTTP 401 请检查密钥，402 请检查余额，429 请稍后重试。

## 使用网页

Windows 双击 `Start-Bragi.cmd` 启动并打开浏览器，双击 `Stop-Bragi.cmd` 停止。使用临时环境变量时，请从设置变量的 PowerShell 中启动。其他平台在激活虚拟环境后运行以下命令，按 Ctrl+C 停止。

```sh
python -m story_world.web
```

打开 [本地书房](http://127.0.0.1:8765/)。

1. 选择「创建世界」，或从书架选中已有世界后点击「新故事」。第一次建议选小型世界。
2. 留空时随机选择风格。同一次服务运行中，连续随机抽取会避开上一种风格。也可在「更多创作要求」里指定偏好。
3. 查看当前生成阶段和耗时。服务运行期间刷新网页可重新查看进度，同一时间只接受一个生成任务。
4. 引子默认约 150 至 220 字。点击「开始正文」后，每次以约 300 至 450 字推进一件事。字数是写作目标，实际输出会有差异。
5. 输入主角的下一步行动，或直接点「续写」。可切换章节、查看快速回顾和人物手记、调整字号或开启夜读。已保存选择后若正文生成失败，重试会接着该回合生成。

## 自定义世界与故事

创建时可以只填感兴趣的选项。留空的部分由所选引擎补全。

| 页面 | 可设置的内容 | 作用范围 |
| --- | --- | --- |
| 世界 | 名称、规模、时代与地点、世界规则 | 该世界内的全部故事 |
| 人物 | 主角的身份、性格、能力与弱点，配角及其关系 | 新故事的初始人物 |
| 写法 | 故事名称、长度、风格、叙事视角、每段最低字数、时空变化频率、结局倾向、主角目标、避免出现的内容和补充要求 | 当前故事 |

### 世界规则

- **自动生成**会让引擎设计最多三条特殊规则。
- **遵循现实常识**会保存空规则列表，并要求引擎避免超自然机制。
- **自定义规则**支持 1 到 12 条，每条最多 240 字。每行填写一条，点击「添加规则」继续。填写的规则按顺序原样保存，并传给后续的场景、人物、正文和结尾生成。

例如，可以设定「每说一次谎，手表就会停一分钟」和「只有说出真相，手表才能重新走动」。给主角一个具体目标，如「在末班车开走前找回失物」。规则描述越明确，故事越容易保持一致。

已有世界的新故事沿用原规则。要尝试另一套规则，打开「故事手记 → 世界规则 → 复制设定并修改」，或在「新故事 → 世界」里复制。复制会预填原世界的提示词、规模和规则，提交后生成独立世界，原故事、人物和事件留在原处。

### 调整续写

阅读时点击「续写设置」，可以修改故事名、视角、每段最低字数（100 到 3000）、时空变化频率、结局倾向、目标和内容偏好。保存后下次生成生效，不会重写已经生成的段落，也不会影响同一世界的其他故事。已完结或等待重试的故事暂时无法编辑。

时空变化频率控制切换时间与地点的概率。持续连载模式不自动触发结尾。字数、叙事视角和内容偏好通过提示词引导模型，实际输出可能有偏差。

## 命令行

以下示例使用激活虚拟环境后的 `python`。在未激活的 Windows PowerShell 中，可替换为 `.\.venv\Scripts\python.exe`。

```sh
python -m story_world.cli play --agent demo --prompt "住在树上的小镇" --once
python -m story_world.cli play --agent codex --prompt "一名修理工收到来自明天的订单" --once
python -m story_world.cli play --agent deepseek --model deepseek-flash --prompt "一座每周搬家一次的城市" --once
```

记录输出中的 `session_id`，将下方的 `SESSION_ID` 换成实际值。交互模式下直接回车推进，输入 `q` 退出。

```sh
python -m story_world.cli play --session-id SESSION_ID
python -m story_world.cli story-choose --session-id SESSION_ID --choice-text "先去车站找目击者"
python -m story_world.cli --help
```

## 存档与隐私

- 世界、人物、故事、事件和用量保存在 `runtime/worlds/`。备份时先等待生成结束，再复制整个目录。删除世界会同时删除其下的故事。
- `config/worldgen.json` 和 `config/worldgen.example.json` 属于公开配置。个人设置可复制到 `config/worldgen.local.json`，通过 `python -m story_world.web --config config/worldgen.local.json` 指定。
- `runtime/`、虚拟环境、日志、`.env` 和本地配置已加入 Git 忽略规则。程序不会自动读取 `.env`。不要把密钥、生成内容或包含个人信息的截图提交到仓库。
- 服务默认只监听本机。网页没有账号认证，请勿直接暴露到公网。调试参数 `--full` 和 `--print-story-agent-input` 可能输出完整故事上下文。

## 开发与测试

```sh
python -m pip install pytest
python -m pytest -q
```

测试使用临时存档和模拟的模型响应，无需真实密钥。更多模块说明见 [项目架构](docs/ARCHITECTURE.md)。
