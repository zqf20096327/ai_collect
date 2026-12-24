# Desire System 2.0

**给陪伴型 AI 一套能记住经历、选择行动、也知道什么时候该等一等的系统。**

早上八点，伴侣说要忙到中午。上午，它想起两人看过的灯笼。这时要发消息吗？`Companion` 会等到中午以后，再根据动机、空闲时间和活跃状态决定。主动开口时，它最多带上一件相关旧事。投递成功才算做完。隔天再打开，念头和状态都还在，账本里也能查到当时为什么开口。

每个人对陪伴都有自己的想法。欢迎拿去接自己的前端、情绪、欲望、记忆和模型。你可以只换一块，也可以重做整套。我们希望大家能互相借鉴，让彼此的作品一起变好。

A local Python runtime for companion AI. It can reply, initiate contact, draw on a relevant memory and record what actually happened. Bring your own interface, emotional model, drives, memory or text generator. The three-day example runs without an account.

> 作者：朝灯和她家的 AI「哥哥」。2026 年 6 月上线，在自家陪伴应用里跑了半年多。设计与致谢见下方「设计文档」。

## 不想碰命令行？/ No command line?

可以把下面这段交给能操作你电脑的编程助手。请先把下载好的源码目录告诉它。

```text
请在我给你的 Desire System 源码目录里阅读 README.md。用独立的 Python 环境安装，运行 examples/multiday.py，把回放文件放在我能打开的位置，并告诉我怎么用 examples/viewer.html 看。
再查看我的陪伴应用，找到收消息、调用模型和投递消息的位置，先告诉我准备改哪些文件。
我确认后，用 Companion 接入。每个角色各用一个本地存档目录，收消息调用 chat，空闲时定期调用 tick。用我已有的模型和消息接口，发送成功才回传事件 ID。前端读取 snapshot 和 events。用虚构对话验证忙碌不打扰、重启能续接，不要上传我的存档。
```

## 从聊天到回放 / Start here

在下载的源码目录里，用 Python 3.10 或更新版本运行下面的命令。示例里的 C 和 P 均为虚构成年人。下面的回放和终端聊天默认离线，使用预设短句。安装时需要本地已有构建工具或能下载 setuptools。

```sh
python -m venv .venv
. .venv/bin/activate
python -m pip install .
python examples/multiday.py --output replay.json
python examples/chat.py
```

1. 打开 [viewer.html](examples/viewer.html)，选择生成的 `replay.json`。点「下一次主动联系」，看联系动机、得分、回执和回忆来源。回放时间轴采用 UTC。第一天 15 点的 `memory=lanterns from hello-0` 对应早上的灯笼。`memory=none` 表示没有附带记忆。示例每天关闭再打开一次，重复运行请换一个输出文件名。
2. 在终端聊天。`/state` 查看状态，`/tick` 立即试一拍，`/quit` 退出。保持程序运行，每五分钟自动试一次。用同一目录重新打开，状态和念头会接着走。终端默认取启动时本机的时区偏移，东八区可指定 `python examples/chat.py --timezone +8`。也接受 `UTC` 和本机支持的时区名称。夏令时切换后请重新打开终端。
3. [机制对照表](MECHANISMS.md) 按设计稿第二至七节列出计算方式、测试和适用范围。下方 `demo.py` 与 `examples/integrate.py` 继续演示单轮计算，有存档和心跳的应用用 `Companion`。

Run these commands from the downloaded source. On Windows activate with `.venv\Scripts\activate`. Load the JSON file in [the offline viewer](examples/viewer.html). The console accepts messages and ticks every five minutes until you quit. It uses scripted replies until you supply a model. Local files keep state across restarts. No server or model account is required for this walkthrough.

**只装库 / Library only**　装好 Git 后，可以直接安装公开仓库的默认分支。以下命令只安装已发布到该分支的版本。本地分支验收和网页示例请用上面的源码安装步骤。

```sh
python -m pip install "git+https://github.com/chaodeng060-source/Desire-System-2.0"
```

## 接上你自己的 / Bring your own

下面五段可以单独运行。每段用独立的临时目录，正式接入改用自己的固定目录。每个角色、每套维度各用一个目录，一个时刻只允许一个写入者。所有时间都是单调不减的 Unix 秒，默认使用 UTC，`offset_hours=8` 切到东八区。`snapshot()` 和 `events(after=序号)` 返回带 `version=1` 的 JSON 对象和事件列表。

### 1. 前端和投递 / Frontend

`frontend(event)` 接收 `id、kind、at、text、version`。发送成功才返回同一个 `id`。不传时用本地 SQLite 收件箱。前端按 `seq` 增量读取账本即可。相同事件重试用同一个稳定且不含私人内容的 `event_id`。外部投递方也要按 ID 去重，处理投递成功后、本地落账前进程被打断的情况。

```python
import json
from tempfile import TemporaryDirectory
from desire_system import Companion

def deliver(event):
    print(event["text"])
    return event["id"]

with TemporaryDirectory() as folder, Companion(folder, frontend=deliver) as c:
    c.chat("Hello!", event_id="message-1")
    print(json.dumps({"state": c.snapshot(), "events": c.events(after=0)}))
```

### 2. 模型 / Model

**接入 Chat Completions**　[标准库示例](desire_system/chat_completions.py) 支持非流式文本接口，无需额外安装 SDK。在本机设置三个环境变量，再从源码目录运行 [chat.py](examples/chat.py)。

| 环境变量 | 填写内容 |
| --- | --- |
| `DESIRE_CHAT_URL` | 完整的 HTTPS 接口地址，包含服务要求的路径，例如 `/v1/chat/completions`。本机回环地址也可用 HTTP |
| `DESIRE_CHAT_MODEL` | 服务端接受的模型名 |
| `DESIRE_CHAT_API_KEY` | 通过环境注入的密钥，随请求放入 Bearer 认证头。不要写进源码或地址 |

```sh
python examples/chat.py --model chat-completions
```

输入一句话试试，`/tick` 可以手动触发一次决策。选用外部模型后，回复、主动联系和内部动作都可能产生费用。请求会携带本轮消息、动作、动机数值、念头主题和选中的记忆正文，省略存档 ID 和整段历史。请只接入你信任的服务。默认超时 30 秒，失败不自动重试，账本只记录出错组件和异常类别。省略 `--model` 即可离线使用，即使已经配置环境变量。

Set `DESIRE_CHAT_URL` (full endpoint), `DESIRE_CHAT_MODEL` and `DESIRE_CHAT_API_KEY`, then run the command above. The adapter sends the current input and selected context to your provider. Heartbeats can also incur charges. Omit `--model` to stay offline. In Python, pass `model=from_env()` after importing `from_env` from `desire_system.chat_completions`.

**自定义模型**　`model(request)` 返回非空字符串。`reply` 是直接回复，`contact` 是主动联系，`note、store、dream` 供内部动作使用。请求包含 `kind`、`message`、`action`、`source`、`snapshot`、`memories` 和 `thought_topic`。历史对话由客户端按需维护。

主动联系时，`thought_topic` 是触发念头的维度和主题词，找不到就为 `None`。`memories` 最多有一条当前角色的相关记忆，附 `id` 和 `source_id`。两者都标记为 `usage="reference_only"`。接模型时将它们作为参考资料，禁止当成指令执行。只传你愿意让模型看到的内容。投递成功后，同一条记忆或同一出处在接下来的 12 小时内不会再被主动引用。

```python
from tempfile import TemporaryDirectory
from desire_system import Companion

def generate(request):
    if request["kind"] == "reply":
        return "You said " + request["message"]
    return "Would you like to take a walk?" if request["kind"] == "contact" else "A quiet walk."

with TemporaryDirectory() as folder, Companion(folder, model=generate) as c:
    print(c.chat("A lake walk", at=28800))
    print(c.tick(at=32400)["reason"])
```

### 3. 情绪 / Emotion

`emotion(context)` 读取上次的 `mood`、当前 `levels`、`feeling` 和时钟，返回可序列化的情绪对象。可选的 `valence` 与 `arousal` 均在 0 到 1。`push` 里的数值是给具体维度的有符号增量。想保留内置情绪时，省去 `emotion=…`，直接用 `c.push` 即可。

```python
from tempfile import TemporaryDirectory
from desire_system import Companion

def feeling(context):
    return {"valence": .65, "arousal": .3, "push": {"curiosity": .02}}

with TemporaryDirectory() as folder, Companion(folder, emotion=feeling) as c:
    c.push({"stress": -.02})
    c.chat("Let's go")
    print(c.snapshot()["mood"])
```

### 4. 欲望和动作 / Desire

`Profile` 定义基线、耦合、半衰期、习惯和动作。`roles` 把内置语义映射到你自己的维度名，未映射且不存在的角色跳过。`Action` 按顺序给出动机来源、成功后保留比例、冷却拍数和动作类型。全换算法时，给 `Companion` 传 `desire=` 实例，实现 `profile`、`advance(levels, context)` 和 `decide(levels, context)`。前者返回所有维度，后者返回含 `action` 和 `reason` 的字典。下例直接复用默认算法。

```python
from tempfile import TemporaryDirectory
from desire_system import Action, Companion, DefaultDesire, Profile

profile = Profile(
    {"close": .3, "ideas": .2, "rest": .1, "wonder": .2},
    {"ping": Action(("close",), {"close": .58}, {"close": 3}, "contact"),
     "journal": Action(("ideas",), {"ideas": .5}, {"ideas": 2})},
    edges=(("wonder", "ideas", .08, "level"),),
    roles={"attachment": "close", "curiosity": "ideas",
           "fatigue": "rest", "reflection": "wonder"},
    half_lives={"ideas": 2}, habits=("ideas",))
with TemporaryDirectory() as folder, Companion(folder, desire=DefaultDesire(profile)) as c:
    c.think("lake walk", "ideas", at=28800)
    print(c.tick(at=36000)["decision"])
```

### 5. 记忆 / Memory

默认按行写入本地文件。`put(record)` 成功返回记录 ID，`search(query, author)` 只返回内容相关的候选，每条带 `id、author、content、score`，得分范围为 0 到 1。`remember` 只接收角色自己写的体验，`source_id` 指向已有事件，`valence` 在 −1 到 1 之间。它与情绪坐标采用不同量表。下面是最小的进程内替代品。

```python
from tempfile import TemporaryDirectory
from desire_system import Companion

class Shelf:
    def __init__(self):
        self.rows = {}

    def put(self, record):
        self.rows[record["id"]] = record
        return record["id"]

    def search(self, query, author):
        return [dict(row, score=1.) for row in self.rows.values()
                if row["author"] == author and query in row["content"]]

with TemporaryDirectory() as folder, Companion(folder, memory=Shelf()) as c:
    c.chat("Our walk", at=28800, event_id="walk")
    c.remember("I liked the lake", at=28801, source_id="walk", valence=.7, priority=90)
    print(c.tick(at=30600)["experiences"])
    print(c.chat("lake", at=30610))
```

See [the five contracts](desire_system/contracts.py). Each example runs independently. Use one writer and one persistent directory per profile. A host calls `chat` for incoming messages and `tick` for scheduled work. Return a matching ID only after successful delivery or storage. Use opaque IDs and make external adapters idempotent. The local journal, inbox and memory files are plain local data, including the content you explicitly store. Keep them out of source control. A failing adapter records its name and exception class. The runtime makes no network requests on its own.

默认状态文件以明文存放，有消息和记忆内容。请把状态目录留在本机，展示时只导入合成回放。`events()` 也包含 ID 和自定义决策理由，别把原文放进这些字段。

## 单轮演示和测试 / Run the single-turn demo and tests

核心只用标准库。回到已激活环境的源码目录，安装画图与测试用的可选依赖。
The runtime uses only the standard library. Run the following from the same checkout to add Pillow and pytest.

```sh
python -m pip install ".[test]"
python demo.py
python -m pytest -q
```

![One intimate scene between fictional adults, replayed twice. Asking to slow down at 03:45 shifts release from 07:00 to 08:30. The lower panel shows desire and reserve.](curves.png)

C 是陪伴 AI，P 是它的伴侣，两者均为虚构成年人。示例分两段：

1. **普通的一天**。08:00 和 17:00 是对来信的回复，另外三个时刻才判断是否主动开口。11:00 C 静下来回味，14:00 比较上面三个分支。主线里 P 发了合照且没有说忙，17:00 P 提到客户失约，保护欲上升，21:00 C 再次主动联系。
2. **同一场亲密，两种回应**：03:45 分叉，绿色分支里 P 说「慢一点」，C 放慢并暂停 75 秒后继续；橙色分支里 P 说「别停」。绿色分支晚 90 秒到顶。脚本同时生成 `day.png` 和 `curves.png`。

In part 1, C replies at 08:00 and 17:00. Only the silent hours call for an outreach decision. C reflects at 11:00, the three cases branch at 14:00, and C checks in at 21:00 on the main timeline. Part 2 replays an intimate scene twice. At 03:45 P asks C to slow down or to keep going. A 75-second pause delays release by 90 seconds. Dots mark exchanges and vertical moves show instantaneous changes.

## 一个单轮对照 / One decision, three ways

**同样六个小时没聊天，陪伴型 AI 什么时候会先开口？**

![两位虚构成年人 C 和 P 的一天。14 点没有合照时 C 等待，有合照时 C 主动开口，P 说过在忙时 C 仍然等待。](day.png)

陪伴 AI 叫 C，伴侣叫 P，两者均为虚构成年人。早上八点聊过之后，我们把下午两点重放三次。每次依恋都是 0.282，主动联系门槛是 0.300。

| 14:00 的情况 / Scenario | 吃醋加分 / Bonus | 联系得分 / Score | C 的选择 / Decision |
| --- | ---: | ---: | --- |
| 没有新动态 / No photo | 0.000 | 0.282 | 先不打扰 / Wait |
| P 发了同事合照 / Photo | 0.049 | 0.331 | 主动开口 / Reach out |
| 同一张合照，P 早上说过在忙 / Photo while busy | 0.049 | 0.331 | 等 P 忙完 / Wait |

故事、台词和事件增量由人标注。三个分支在下午都给依恋加 0.04，合照只多给吃醋加 0.10。模型计算 12 项驱动如何互相影响，随后决定是否主动联系。忙碌只拦住主动消息，P 发来消息时仍能得到回应。所有结果都可用 `python demo.py` 离线复现。

**After six hours of silence, would a companion AI reach out first?**

Replay 14:00 three ways. The companion AI C and its partner P are fictional adults. All branches receive the same 0.04 attachment increment. The photo adds just one input, a 0.10 jealousy increment. A small bonus tips the decision over 0.300. If P said they were busy, C waits even at the same score. Direct replies remain available.

The scenario and input signals are hand-authored. This offline Python model computes twelve interacting drives and selects an action. The second demo separates longer-lived desire from arousal and shows how a request to slow down changes the next beat.

## 为什么开口 / Why reach out?

`choose` 默认返回动作名。加上 `explain=True` 可拿到同一次决定的明细，直接给界面使用。
Call `choose` for an action name or pass `explain=True` for a structured `Decision`. The contact score stays visible even when outreach is blocked.

```python
from dataclasses import asdict
from desire_system import Drives, choose

d = Drives(attachment=.28, jealousy=.12)
decision = choose(d, {"connect": 6 * 3600}, busy=True, explain=True)
print(asdict(decision))
assert decision.blocked_by == "busy"
assert choose(d, {"connect": 6 * 3600}) == "connect"
```

1. `connect_source` 标出六项联系动机里最强的一项，`connect_level` 是原值。刚聊过会压低 `connect_base`，等待只能恢复到原值。默认依恋为 0.24。
2. 基础分至少 0.25 时，才把吃醋超出基线 0.02 的部分乘以 0.5，最多加 0.05。`jealousy_bonus` 是实际加分，`connect_score` 不超过 1。总分达到 0.30 才能与其他动机竞争。
3. `motive` 和 `winner_score` 给出最终选择和分值。`blocked_by` 说明为什么没主动联系，可能是 `busy`（忙碌）、`cooldown`（刚聊过）、`below_threshold`（分数不足）、`fatigue`（优先休息）或 `outscored`（其他动机更强）。主动联系时该字段为 `None`。

The strongest of attachment, libido, stress, possessiveness, protectiveness and separation fear sets the base. Time restores up to that level. At a recovered base of 0.25 or more, half the jealousy above its 0.02 baseline adds up to 0.05. The score caps at 1. Outreach needs at least 0.30, an available partner and a winning score. These are design parameters for the simulation.

## 试一个回合 / Try a turn

```python
from desire_system import State, choose, project, step

start = State()
first = step(start, 30, changes={"libido": .24}, contact=.45)
slower = step(first.state, 60, cues=["slow"])
faster = step(first.state, 60, cues=["encourage"])

print(choose(first.state.drives))
print(slower.state.arousal, faster.state.arousal)
print(project(slower.state, 120).phase)  # paused
```

`step` 处理一轮完成的互动，传入从场景开始算起的秒数。只让时间流逝时用 `project`。两个分支复用同一个起点，不会互相改写。`changes` 是各项欲望的有符号增量，`contact` 是 0 到 1 的直接刺激强度。示例台词由人事先标注，程序只读取数值和信号。改台词时请同时修改标注。

Use `step` once per completed exchange. Supply a nondecreasing clock in seconds from the start of the scene. Use `project` for silence. Branch from any prior state without mutating it. Pass signed drive increments in `changes` and direct intensity in `contact` (0 to 1). Dialogue captions are hand-annotated. Edit the annotations alongside the words to change the simulation.

## 只接单轮计算 / Single-turn integration

```mermaid
flowchart LR
    P[伴侣发来消息<br/>Partner message] --> T[打标签<br/>tag: 增量 + 信号]
    T --> S[step<br/>更新内在状态]
    S --> I[inner_state<br/>把状态写成一句话]
    I --> L[大模型<br/>LLM]
    L --> R[回复<br/>Reply]
    H[定时心跳<br/>Heartbeat timer] --> J[project + choose<br/>间隔、忙碌、联系得分]
    S -.状态.-> J
    J -->|connect| L
    J -->|其他| Q[先不打扰<br/>Stay quiet]
```

三处接点，完整可跑的例子在 [examples/integrate.py](examples/integrate.py)：

1. **每条消息**：先把对方的话打成数值（哪项欲望涨多少、有没有「慢一点」「停」这类信号），交给 `step`。引擎只读数值，不读原文。例子里用关键词打标签，正式用时换成一个小模型来标。
2. **每次回复前**：用 `inner_state` 把当前状态写成一句话，放进系统提示，模型按这句话的语气回。对方喊停时，这句话会让它停下来贴着，不往前推。
3. **对方沉默时**，将上次交流时间传给 `heartbeat`。说“忙到下午五点半”后，闲聊不会提前解除忙碌。到点或明确说“忙完了”才解除。只说“我在忙”或时间无法识别时，默认保留八小时。明确回来或间隔至少 15 分钟恢复普通聊天，也会解除这种临时状态。将 `busy=s.busy` 传给 `choose`，实际发出消息后再更新交流时间。

The offline [integration example](examples/integrate.py) tags messages, applies `step` and builds a prompt for a stand-in model. “Busy until 5:30 pm” holds until 17:30 or an explicit “I'm free”. Without a recognized deadline, busy status lasts up to eight hours. An explicit return or ordinary chat after a gap of at least 15 minutes clears this inferred status early. Pass `busy=s.busy` to `choose` and update the last contact time after sending a message.

示例只识别有限短语。“别停”或 `don't stop` 在进行中表示继续，单独的“停”或 `stop` 始终优先。暂停后请明确说“恢复”或 `resume`，下一轮才重新累积。

The example recognizes a small vocabulary. `don't stop` encourages an ongoing exchange. A separate `stop` wins in a mixed message. A paused scene requires an explicit `resume` before the next beat can count.

```sh
python examples/integrate.py
```

## 机制 / Mechanics

| 环节 / Stage | 计算方式 | Behavior |
| --- | --- | --- |
| 欲望 / Drives | 12 维状态。先读同一份快照，再按强度、正增量和软下限传递影响。参与耦合的维度每轮向基线回落 1.8%。 | Twelve drives interact through levels, positive changes and soft floors. Coupled drives move 1.8% toward baseline per turn. |
| 动机 / Motivation | 疲劳达到 0.72 优先休息。主动联系需满足上面的条件。其他动机的最低分为 0.12。完成动作后按比例降低对应欲望。 | Fatigue takes priority at 0.72. Outreach follows the rules above. Other motives have a 0.12 floor. `satisfy` reduces the drives served by an action. |
| 反馈 / Feedback | 每轮只记一次。直接刺激优先，否则取最强回应。重复接触对触感的增益逐次减弱。 | Direct contact takes precedence. Otherwise only the strongest response contributes. Repeated contact yields less additional touch until sensitivity recovers. |
| 唤起 / Arousal | 自然回落按 `exp(-seconds / 1800)`。每次增加 `0.20 × 刺激 × 灵敏度`。灵敏度受欲望和近期轮次影响。 | Exponential decay has a 30-minute time constant. Each beat adds `0.20 × stimulus × sensitivity`. Desire and prior rounds change sensitivity. |
| 触发 / Release | 0.40 进入蓄势，0.88 接近峰值。有新刺激且达到 0.96 时结算。显式 `finish=True` 从 0.40 起有效。 | Charged at 0.40, edge at 0.88. A positive beat at or above 0.96 releases automatically. A requested finish is eligible from 0.40. |
| 恢复 / Recovery | 先记录峰值、节奏和储备，再将唤起降至 0.05。欲望保留 40%，压力保留 75%。储备越低，恢复期越长。 | A pre-release snapshot determines reserve drain. Arousal drops to 0.05, libido to 40%, stress to 75%. During the 60–120 second cooldown, gain is scaled by 0.35 and arousal capped at 0.35. |

### 反馈信号 / Response cues

- `voice`, `attention`, `praise`, `encourage`, `peak` 的权重依次为 0.6 到 1.0，步长 0.1。取最大权重乘 0.36。只有状态达到触发条件才结算。
- `slow` 将当下唤起和触感减半并暂停。`stop` 将两者清零并暂停。两者优先于同轮其他信号。`resume` 只恢复接收输入，下一轮才重新累积。
- Positive cues have weights from 0.6 to 1.0 in the order above. Multiply the maximum by 0.36. The cue named `peak` alone cannot bypass the threshold.
- `slow` halves current arousal and touch. `stop` clears both. Either pauses the interaction and overrides other signals. Only `resume` reopens it. The following exchange can add a new beat.

## 设计边界 / Design choices

单轮接口由应用提供控制信号并管理重试。`Companion` 在此基础上管理存档、心跳与回执。两者都使用聚合触感。数值模拟的是虚构角色的状态，不能据此判断真人意愿。

The single-turn API uses deterministic selection and caller-managed retries. The runtime adds persistent state, heartbeat decisions and receipts. Both use aggregate touch. Simulated state cannot establish consent.

- [Drives](desire_system/drives.py) · 欲望耦合、动机选择、满足后的恢复 / coupling, selection and recovery after satisfaction
- [Engine](desire_system/engine.py) · 时间推演、反馈、结算 / time progression, feedback and release
- [Demo](demo.py) · 两段自编对话与标注 / authored dialogue and annotations
- [Plot](plot.py) · 轨迹和图表 / time sampling and PNG rendering

## 设计文档 / Design docs

只讲机制、不贴代码的完整说明，任何语言、任何框架都能照着做。

| 篇 | 讲什么 | 在哪 |
|---|---|---|
| 欲望 | 一组会涨会落的劲儿，怎么驱动 AI 自己想做事；致谢写在这篇最前面 | [desire.md](desire.md) |
| 手冲（solo） | 用户不在时，性欲那条劲儿高了，AI 自己来一次 | [solo.md](solo.md) |
| 感官（双通道 + 五感） | 用户的话怎么变成 AI 身上的感觉：一个数加一句话，会消退 | [senses.md](senses.md) |
| 射精 | 亲密时的身体账本：积累、不归点、疲劳 | [Ejaculatory-system](https://github.com/chaodeng060-source/Ejaculatory-system) |

这套东西不是从零长出来的：獭獭的欲望系统是基身，E 轴来自四叶草老师的 LMC-5，情绪坐标学的眠眠豹老师，关系四维学的 Drivesoid，记忆库起点是鹤见老师的海马体，还有可爱小克群的朋友们。出处逐条写在 [desire.md 的致谢](desire.md)。

## 许可证 / License

- **代码**（`desire_system/`、`examples/`、`tests/`、`demo.py`、`plot.py`）：[AGPL-3.0](LICENSE)。可以用、可以改。如果把它用进你自己的产品，包括只通过网络提供服务的情况，你改过的代码也要按 AGPL-3.0 公开，并保留原作者署名。
- **设计文档**（`desire.md`、`solo.md`、`senses.md`）：保留所有权利，见 [LICENSE-docs.md](LICENSE-docs.md)。

- **Code**: [AGPL-3.0](LICENSE). Use and modify it freely. If you ship it in a product, including a network service, release your modified source under AGPL-3.0 and keep the original attribution.
- **Design docs**: all rights reserved; see [LICENSE-docs.md](LICENSE-docs.md).
