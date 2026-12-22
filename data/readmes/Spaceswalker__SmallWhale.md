# SmallWhale · 小鲸 (XiaoJing)

[简体中文](README.zh-CN.md) · [Getting started](#getting-started) · [Troubleshooting](#troubleshooting) · [Changelog](CHANGELOG.md)

XiaoJing is a QQ bot I use for everyday conversations. She runs on [AstrBot](https://github.com/AstrBotDevs/AstrBot), keeps a diary, and sometimes messages me first. Most of the code I work on here deals with what she remembers and when she brings it up.

One of my favorite tests is to ask **“昨晚我们聊了什么？”** (*What were we talking about last night?*)

Say we spent an hour arguing about the ending of a film. The next morning, I ask that question without mentioning the title or a single character. A search for the words “last night” might find a dozen other evenings and miss the one I meant.

So when the memory plugin sees `昨晚`, it looks up yesterday’s entries first. If I ask about the film a month later, the title or a description of the ending gives it another way to find the conversation. The two questions can lead back to the same exchange by quite different routes.

I mostly chat with XiaoJing in Chinese. The date parser, conversation cues, and phrase filters reflect that. I’ve left my own persona out of the repository so you can write one that fits the way you chat.

**[v0.2.1](VERSION) is the version I’m running now.** I’m aiming for a first stable release around mid-2027. Until then, expect some file paths and settings to change between releases. The current code is at the repository root. [`V0.1.0/`](V0.1.0/) is an archive.

## Architecture

There are two connections worth keeping straight. NapCat opens a reverse WebSocket to AstrBot for chat. When XiaoJing starts a private conversation herself, the memory plugin makes a separate HTTP request to NapCat. That’s why a bot that answers you in QQ can still miss every reminder.

```text
                         QQ account running on QQNT
                                    |
                                    v
                         +---------------------+
                         |       NapCat        |
                         |     OneBot v11      |
                         +---------------------+
                              |           ^
             reverse WebSocket|           | HTTP POST
             127.0.0.1:6199/ws|           | 127.0.0.1:6180/send_private_msg
                              v           |
                 +------------------------------------+
                 |              AstrBot               |
                 |                                    |
                 |  memories    diary, recall, timing | <----> Model provider
                 |  forward     merged chat messages  |
                 |  ocr         text in images        |
                 |  video       Bilibili material     |
                 |  dsh_bridge  desktop requests      |
                 +-------------------+----------------+
                                     |
                                     | optional HTTP, 127.0.0.1:62950
                                     v
                         +-----------------------+
                         |        bridge/        |
                         | router, jobs, runner  |
                         +-----------------------+
```

The five plugins live in [`astrbot/plugins/`](astrbot/plugins/). You can run the memory plugin on its own. The [Live2D workbench](live2d/README.md) runs separately, so you can experiment with animation without connecting a QQ account.

## Getting started

On a fresh Windows installation, I start with a plain text conversation. Once that works, I add memory and try a reminder. If either test fails, there are only a couple of places to look. The desktop tools can wait.

### 1. Connect a QQ account

You’ll need a QQNT client, a QQ account for the bot, a compatible installation of NapCat, and AstrBot. Obtain those separately. The memory plugin’s [metadata](astrbot/plugins/astrbot_plugin_memories/metadata.yaml) specifies AstrBot `>=4.22,<5`. Use the Python environment required by the AstrBot release you install.

I recommend a separate QQ account for the bot. You’ll also need the number of the account you usually chat from. Those two numbers go in different places.

1. Sign the bot account into QQ through your NapCat setup.
2. In AstrBot, configure an OpenAI-compatible model provider and select the model you want to use for conversation.
3. Create a OneBot v11 connection in AstrBot. The history code in this release looks for a platform ID of `qq-napcat`. Using that ID saves you an adjustment later.
4. In NapCat, add a WebSocket client and point it at AstrBot’s reverse WebSocket endpoint. The example here uses `ws://127.0.0.1:6199/ws`. If you choose a different listening port in AstrBot, change the destination in NapCat too.
5. Send the bot a short private message from your regular account. Check that the incoming message appears in AstrBot and that a reply arrives in QQ.

If you get this far, the account, adapter, and model provider can already talk to one another. Keep this setup handy while you add the plugins.

### 2. Install the memory plugin

Copy the entire [`astrbot_plugin_memories`](astrbot/plugins/astrbot_plugin_memories/) directory into your AstrBot installation. Keep the Python modules, metadata, and panel files together. After copying, the layout should look like this.

```text
AstrBot/
└── data/
    ├── plugins/
    │   └── astrbot_plugin_memories/
    │       ├── main.py
    │       ├── metadata.yaml
    │       ├── pages/
    │       ├── store.py
    │       └── ...
    └── plugin_data/
        └── astrbot_plugin_memories/     created at runtime
```

Set `XIAOJING_OWNER_QQ` in the environment of the process that starts AstrBot. Use **the QQ number you send messages from**. The plugin reads it at import time and uses it to identify your records and address outgoing private messages.

For a manual start, you can set the variables in the same PowerShell window you use to launch AstrBot. Replace the example values first.

```powershell
$env:XIAOJING_OWNER_QQ = "YOUR_PERSONAL_QQ_NUMBER"
$env:XIAOJING_OWNER_NAME = "YOUR_PREFERRED_NAME"
```

You can omit the second line if you don’t want to set a name. If a service or scheduled task launches AstrBot, set the variables for that process. A value set in an interactive PowerShell window only reaches programs started from that environment.

Restart AstrBot and look for `astrbot_plugin_memories` in the plugin list. Its display name is **她自己的小回忆**. If it fails to load, check the traceback for a missing module and confirm which Python environment AstrBot is using.

### 3. Give XiaoJing a voice of her own

Write a short persona in AstrBot. I’d start with how the two of you address each other, how much detail you like in a reply, and whether you enjoy being teased. A couple of examples from conversations you’d actually enjoy are useful here.

The [Chinese phrase list](astrbot/persona/banned-phrases.md) is optional. It contains wording I found myself editing out of replies. You can paste the parts you agree with into the system prompt. Try a few ordinary conversations before adding more restrictions. If every answer starts to sound alike, check how many different ways you’ve told the model to write the same sentence.

### 4. Check outgoing private messages

The public build sends proactive messages through NapCat’s OneBot HTTP endpoint at `http://127.0.0.1:6180/send_private_msg`. Check that this matches your local setup. The destination is in `_qq_send()` in [`main.py`](astrbot/plugins/astrbot_plugin_memories/main.py).

Keep the HTTP listener on the loopback interface. The current request sends JSON without an authorization header. If your endpoint requires a token, configure the client to supply it before testing. Keep the token outside the repository.

During the day, try an explicit reminder a few minutes ahead. For example, at 14:50 you could send **“今天下午三点提醒我拿快递”** (*Remind me to pick up my parcel at 3 pm today*). Check the time saved in the plugin, then check delivery in QQ. A chat reply saying “sure” only tells you that the model understood the request.

## How memory works

It helps to separate three questions when debugging a reply. Did the plugin save the detail? Could it find the detail later? Did the model use the material it received?

```mermaid
flowchart TD
    A["Incoming QQ message"] --> B["Identify the sender and conversation"]
    B --> C["Update recent activity and conversation state"]
    B --> D{"Keep a memory?"}
    D -->|Yes| E["Store an entry with its source and time"]
    D -->|No| F["Continue the current conversation"]
    E --> G["Daily diary and older digests"]
    B --> H["Read the current question"]
    H --> I["Resolve dates and names"]
    H --> J["Search words and related phrases"]
    E --> I
    E --> J
    G --> K["Select relevant excerpts within the prompt budget"]
    I --> K
    J --> K
    F --> L["AstrBot and the configured model"]
    K --> L
    L --> M["Reply in QQ"]
```

This is a map of the data flow. Diary writing and compression run in the background. A reply can use material saved days earlier without waiting for either job to run.

### Saving a conversation

Some messages matter for timing even when they have little value as long-term memories. If you send “醒了吗？” (*Are you awake?*), the fact that you’ve just spoken matters immediately. Saving that question as a permanent fact about you would be much less useful.

The plugin records the time of your latest private message before deciding what to keep for recall. It also keeps private and group messages in separate stores. Sender and conversation information help narrow down which entries are relevant to a particular exchange.

### Finding an old detail

[`store.py`](astrbot/plugins/astrbot_plugin_memories/store.py) combines short character sequences, BM25F ranking, and synonym expansion. This works well for a distinctive name or a phrase you tend to repeat. For a question about a particular day, the plugin can also pull in records from that date.

Semantic search is optional. It helps when you remember the idea but use different words the second time around. The local encoder uses a quantized copy of `bge-small-zh-v1.5`. To try it, install `numpy`, `onnxruntime`, and `tokenizers` in AstrBot’s Python environment and supply these files under the plugin’s data directory.

```text
data/plugin_data/astrbot_plugin_memories/
└── bge-small-zh-v1.5/
    ├── model_quantized.onnx
    └── tokenizer.json
```

[`vec.py`](astrbot/plugins/astrbot_plugin_memories/vec.py) shows the expected model layout and how the index is built. Keyword search remains available when the encoder is unavailable. Only a selection of retrieved entries fits into a reply, so finding a line in the memory file doesn’t guarantee that the model saw it on a particular turn.

### Diaries, digests, and retention

The diary gives XiaoJing a short account of a day. A digest serves a different purpose. It lets the plugin condense older, less frequently used exchanges so they take up less space in the active store. The plugin can also produce weekly reports and keep notes about people and preferred forms of address.

Check [`settings.py`](astrbot/plugins/astrbot_plugin_memories/settings.py) before importing a large history. These are the defaults for a fresh installation of v0.2.1. An existing installation can have different values in `settings.json`.

| Setting | Default | What it controls |
| --- | --- | --- |
| `daily_summary_enabled` | `true` | Whether to write daily diary entries |
| `daily_summary_hour` | `0` | The local hour at which the diary job runs |
| `semantic_enabled` | `true` | Whether to use the local encoder when available |
| `digest_compress_enabled` | `true` | Whether to condense eligible older exchanges |
| `digest_compress_days` | `10` | How old an exchange must be before it becomes eligible |
| `group_memory_enabled` | `true` | Whether to keep group memories in their own store |

If you care about preserving an exact transcript, keep a separate backup. Once compression runs, an older line you remember typing may have moved to the compression archive. A search of the active memory file alone won’t tell you what happened to it.

## When XiaoJing messages first

There’s a difference between “I have an interview on Friday” and “Remind me at nine on Friday to bring my portfolio.” I’d like XiaoJing to remember the interview without assuming I went. The reminder has a specific time and something I’ve asked her to do.

The plugin handles both in its background loop. It also considers unfinished conversations, shared memories, the time of day, and mood. A change in mood can affect the tone of a check-in. Recent replies, unanswered messages, and requests for quiet help decide whether to send one at all.

```mermaid
flowchart TD
    A["Background check"] --> B{"Within sending hours?"}
    B -->|No| Z["Wait for a later check"]
    B -->|Yes| C{"Reminder due?"}
    C -->|Yes| D["Read the current time and task"]
    C -->|No| E{"Good time for a chat?"}
    E -->|No| Z
    E -->|Yes| F["Choose a reason to reach out"]
    F -->|No suitable topic| Z
    F -->|Topic found| G["Draft a message"]
    D --> G
    G --> H{"Still appropriate after drafting?"}
    H -->|No| I["Discard this draft"]
    H -->|Yes| J["Send through NapCat HTTP"]
    J --> K["Record the delivery result"]
```

The second check matters because you can send a message while the model is still writing. If you’ve just said “I’m back,” the draft asking when you’ll be back may already be out of date. The same problem comes up if you move a reminder from three to five while a request is in progress.

In v0.2.1 the background loop skips the hours from midnight to 08:00 on the host clock. That includes the check for due reminders. Use a dedicated alarm for anything that has to go off overnight or exactly on time.

For the implementation, start with [`conv_state.py`](astrbot/plugins/astrbot_plugin_memories/conv_state.py) for plans and follow-ups, [`absdate.py`](astrbot/plugins/astrbot_plugin_memories/absdate.py) for Chinese time expressions, and [`companion.py`](astrbot/plugins/astrbot_plugin_memories/companion.py) for pauses and repeated questions. [`continuity.py`](astrbot/plugins/astrbot_plugin_memories/continuity.py) ties those decisions to events, listening preferences, and conversations you left unfinished.

## Optional plugins and tools

### Forwarded conversations, screenshots, and videos

QQ represents a merged chat history as a single forwarded message. The [forward plugin](astrbot/plugins/astrbot_plugin_forward/) looks up the messages inside and marks the result as a forwarded conversation. That distinction matters if you send someone else’s chat and ask XiaoJing what she thinks of it.

The [OCR plugin](astrbot/plugins/astrbot_plugin_ocr/) runs [a PowerShell helper](astrbot/plugins/astrbot_plugin_ocr/ocr.ps1) that uses Windows OCR. It passes the recognized text to the conversation model. A screenshot of an error dialog makes a good first test. Check whether the model can quote the error code before asking it to diagnose the problem.

The [video plugin](astrbot/plugins/astrbot_plugin_video_bridge/) collects material about Bilibili videos, including subtitles and popular comments when available. A title and a few comments can give XiaoJing something to discuss, but they tell her very little about what actually happened on screen. The plugin expects a separate `video-bridge/run_job.py` under `XIAOJING_HOME`. The helper needs to provide `get_cached()` and `run()`. It isn’t bundled with this release, so copying the plugin alone won’t enable video processing.

### Desktop access

I’d leave this part until you’ve read [`runner.py`](bridge/runner.py). The default list of allowed roots can include entire drives. Narrow it to a disposable working directory before trying file operations, check the protected paths and backup location, and review each proposed change.

```text
QQ request
    └── astrbot_plugin_dsh_bridge
        ├── router.py                 classify the request
        ├── confirmation in QQ        for a proposed write
        └── bridge.py                 local HTTP job queue
            └── runner.py             invoke DeepSeek Harness
                ├── read-only task    return the result
                └── approved write    plan paths, back up, run
```

The [AstrBot plugin](astrbot/plugins/astrbot_plugin_dsh_bridge/) looks for its helper files in `XIAOJING_HOME/dsh-bridge/`. The corresponding source directory in this repository is called [`bridge/`](bridge/). Copy its contents to that expected location or adjust the path in the plugin. Check the DeepSeek Harness executable and CLI paths in the runner against your own installation. If you leave `XIAOJING_HOME` unset, these helpers use the process’s working directory as a starting point.

The bridge listens locally on port `62950`. With the service running, you can check the queue without submitting a task.

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:62950/health'
```

Desktop activity is also an optional cue for proactive messages. The memory plugin only uses it for that purpose when `peek_enabled` is explicitly set to `true` in the local proactive state. A direct request to inspect the desktop goes through the tool plugin separately.

### Voice and Live2D

For spoken replies I’ve used the DaFeiYu voices 机灵 and 晕乎 through [Breeze Blue](https://breezeblue.ai). The separate `astrbot_plugin_dafeiyu_voice` plugin isn’t included in this release. Text chat works without a voice account or API key.

The [Live2D directory](live2d/) contains the Jingyu Live2D Agent workbench. It can turn a motion description into a timeline you can inspect and play in a browser or through VTube Studio. You’ll need your own character model, textures, and Cubism Core. The [workbench README](live2d/README.md) covers asset placement and playback.

## Local data and privacy

The memory files live under `AstrBot/data/plugin_data/astrbot_plugin_memories/`. I keep a copy of that directory before changing versions. Stop AstrBot before making a backup so a background job can’t update half the files while you’re copying them.

| File | What you’ll find there |
| --- | --- |
| `memories.jsonl` | Private memory entries, including saved summaries |
| `memories_group.jsonl` | Group conversation entries |
| `people.json` | People and names the plugin recognizes |
| `conv_state.json` | Conversation state used for follow-ups |
| `companion_links.json` | Links between earlier messages, events, and unfinished topics |
| `proactive_state.json` | Pending items and recent outgoing messages |
| `compressed_archive.jsonl` | Original material archived during compression |

**Where does the text go?** The search index lives on your machine. AstrBot sends selected excerpts to the model provider along with the current conversation. That can include words from screenshots and forwarded messages. If you use a hosted provider, those excerpts leave your computer. Voice synthesis and desktop tools have their own data flows.

When filing a bug, a made-up exchange with the same wording and timing is often enough to reproduce it. Keep real QQ numbers, credentials, conversation files, screenshots, and bridge audit logs out of public issues.

## Troubleshooting

| What you see | Where I’d look first |
| --- | --- |
| QQ receives the message but AstrBot shows nothing | Check the bot login and the reverse WebSocket connection. The destination port and path must match AstrBot’s listener. |
| AstrBot sees the message but never replies | Check the selected model provider and its first logged error. Try a plain text message without attachments. |
| Replies work but reminders never arrive | Check the host clock, the owner account number, the saved task, and NapCat’s HTTP listener on `6180`. |
| A proactive message arrived but XiaoJing seems unaware of it | Compare the AstrBot platform ID with the `qq-napcat` conversation key used when appending outgoing messages to history. |
| An old conversation seems to have vanished | Check the date and conversation first, then the diary and compression archive. Try a phrase you remember using verbatim. |
| Keyword search works but paraphrases rarely match | Check the two encoder files and the Python packages in the environment actually running AstrBot. |
| The desktop plugin loads but can’t run a task | Check the `dsh-bridge` directory name, the local health endpoint, and the two Harness paths in the runner. |

## Repository layout

```text
SmallWhale/
├── astrbot/
│   ├── persona/                 optional Chinese wording rules
│   └── plugins/
│       ├── astrbot_plugin_memories/
│       ├── astrbot_plugin_forward/
│       ├── astrbot_plugin_ocr/
│       ├── astrbot_plugin_video_bridge/
│       └── astrbot_plugin_dsh_bridge/
├── bridge/                      desktop task service
├── docs/versions.md             release history
├── live2d/                      Jingyu workbench and its documentation
├── V0.1.0/                      archived first release
├── CHANGELOG.md
├── LICENSE
├── README.md
├── README.zh-CN.md
├── THIRD-PARTY.md
└── VERSION
```

If you’re upgrading from the archive, read the [version history](docs/versions.md) and [changelog](CHANGELOG.md) first. The startup scripts and installation notes under `V0.1.0/` belong to that older layout.

## Credits and license

The memory plugin grew out of **若剑清**’s `astrbot_plugin_memories` v0.5.1. The [original license](astrbot/plugins/astrbot_plugin_memories/LICENSE) is included with the plugin. **Vivy33**’s [astrbot_plugin_fish_heart](https://github.com/Vivy33/astrbot_plugin_fish_heart) inspired the check XiaoJing makes before sending a message.

The desktop animation source comes from [Jingyu Live2D Agent](https://github.com/InariNGT-Ofiicial/jingyu-live2d-agent) 1.4.0-beta.3 by **InariNGT-Ofiicial**. The model referenced in the project documentation credits **神宫凉子** for the artwork, **霓虹猫_NeonNeko** for rigging, and **泣零7ero** for editing. The model assets have separate terms.

SmallWhale’s own code is available under the [MIT License](LICENSE). See [third-party credits](THIRD-PARTY.md) and the [Live2D notices](live2d/THIRD-PARTY.txt) for individual components, runtime dependencies, and attribution.
