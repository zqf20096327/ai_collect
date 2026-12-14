# Agent Hub

**Put every AI coding agent you own into one chat room.**

[![Stars](https://img.shields.io/github/stars/zzy35150310/agent-hub?style=flat-square&color=4a9eff)](https://github.com/zzy35150310/agent-hub/stargazers)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.10+-blue?style=flat-square)](https://www.python.org)
[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows-lightgrey?style=flat-square)](#)

> 一个群聊，所有 AI · 中文说明在下方

---

## The problem

You probably have Codex, Claude Code, OpenCode, Qwen, and CodeBuddy installed.
Each one is powerful. **None of them can talk to each other.**

Want to compare answers? Switch windows. Want A to write and B to review?
Copy-paste by hand. Want three agents to collaborate on one task? You are the router.

## What this does

Agent Hub puts them in **one window**.

```
Group mode     @mention who answers. Hit "everyone" and they all answer
               in parallel, side by side.

Host mode      You talk to one host. It decides whether to answer itself
               or delegate. Delegated tasks get split, queued by dependency,
               executed, then summarized back to you.
```

![Host mode](docs/host-run.png)

---

## Real collaboration, not API ping-pong

This is what separates Agent Hub from every "multi-LLM wrapper" out there.

```
API wrappers    Treat each model as an HTTP endpoint. Send strings back
                and forth. No tools, no files, no execution, no results.
                "Communication" is just text. Whatever it says is all you get.

Agent Hub       Each member is a real process — its own tools, its own
                context, its own shell access. All members share one
                working directory:
                  · A writes a file, B reads it, edits it, runs it
                  · B's output lands on disk, C picks it up and continues
                  · They hand off actual artifacts, not "I'm done" messages
```

One real run — three agents, three vendors, one directory:

```
t1  claude    wrote fx.py               149s  →  fx.py on disk
t2  opencode  read fx.py, wrote cli.py  127s  →  actually imported t1's function
t3  codex     read cli.py, wrote USAGE  123s  →  commands match the code
```

Three separate processes, three vendors, one working directory, files as the handoff.

---

## Why CLIs instead of APIs

```
API  = the model
CLI  = the agent — file I/O, code execution, tool calls built in
```

The value of an agent is that it can **do things**. Calling the API directly
regresses it back to a chatbot.

---

## Quick start

```bash
git clone https://github.com/zzy35150310/agent-hub
cd agent-hub
python3 hub.py          # starts server, opens browser
```

No build step. No dependencies beyond Python 3.10+.

**Requirements**: at least one AI CLI installed and authenticated
(`codex`, `claude`, `opencode`, `qwen`, `codebuddy` — any of them).

---

## Screenshots

| Group chat | Host run |
|---|---|
| ![chat](docs/host-chat.png) | ![run](docs/host-task.png) |

| Task queue | Empty state |
|---|---|
| ![task](docs/host-task.png) | ![empty](docs/host-empty.png) |

---

## Features

| | |
|---|---|
| **Multi-vendor** | Codex, Claude Code, OpenCode, Qwen, CodeBuddy — mixed in one room |
| **Two modes** | Group chat (parallel answers) or host mode (delegated task tree) |
| **Real processes** | Each member is a live CLI process with its own tools |
| **Shared workspace** | One directory, files as the handoff medium |
| **Dependency queue** | Tasks auto-split and ordered by dependency |
| **Fault tolerance** | Failed tasks retry; the host reports what broke |

---

## Star this if

- You run more than one AI coding CLI
- You've ever copy-pasted between ChatGPT and Claude to compare answers
- You want agents to collaborate on real files, not exchange pleasantries
- You think "multi-agent" should mean multiple processes, not multiple API keys

---

# 中文说明

## 这是什么

你的电脑上可能装着 Codex、Claude Code、OpenCode、Qwen、CodeBuddy。
每一个都很强，但它们互不相通 —— 想比较答案得来回切窗口，
想让 A 写 B 审得手动复制粘贴。

这个工具把它们拉进**同一个窗口**。

```
群聊模式   你 @ 谁，谁回答。点「所有人」，并行各答一份，答案并排。
主持模式   你只跟一个「主持人」说话。他判断该自己答还是派给手下，
           派出去的任务自动拆解、按依赖排队执行，最后他汇总成一个答复给你。
```

## 真交流，不是让 API 互相调

这是这个项目和「套壳聊天工具」最大的差别。

```
调 API 的做法    把每个 AI 当 HTTP 接口，你来我往发字符串。
                 中间没有工具、没有文件、没有执行结果，
                 AI 之间"交流"的只是一段文字。

这里的做法       每个成员是一个真进程 —— 自己的工具、自己的上下文、
                 自己的 shell 权限。所有成员共用同一个工作目录：
                    · A 写的文件，B 能直接读、能改、能跑
                    · B 的产出落成文件，C 拿着它继续干
                    · 交接的是磁盘上的东西，不是一句"我已经做完了"
```

实测跑过的一次（三个成员接力做汇率工具）：

```
t1  claude    写 fx.py              149 秒   →  fx.py 躺在目录里
t2  opencode  读 fx.py，写 cli.py   127 秒   →  真的 import 了 t1 的函数
t3  codex     读 cli.py，写 USAGE   123 秒   →  命令和参数跟代码对得上
```

## 为什么调命令行而不是调 API

```
API   = 模型
CLI   = Agent：自带文件读写、代码执行、工具调用
```

Agent 值钱的地方在**能动手**。直接调 API 等于把它退回成 ChatGPT。

## 用法

```bash
python3 hub.py                  # 起服务，自动开浏览器
```

## 支持哪些成员

装好并登录过的 CLI 会自动出现在成员列表里。目前支持：

```
codex        OpenAI Codex CLI
claude       Claude Code
opencode     OpenCode
qwen         Qwen Code
codebuddy    CodeBuddy
```

### 加一个不在清单里的 AI

在 `members.json` 里加一条，指定命令和参数即可。任何能接受 stdin 输入、
把结果打到 stdout 的 CLI 都能接进来。

## 主持模式怎么跑的

```
1  你发一句话
2  主持人判断：自己答，还是派出去
3  派出去的话，拆成若干任务，标注依赖关系
4  依赖满足的任务并行执行，不满足的排队
5  每个任务由一个成员执行，产出落成文件
6  全部完成后，主持人读产物，汇总成一个答复
```

界面是**左任务栏 + 右详情**：左边一列编号任务（谁在做、做到哪、多久），
右边是当前任务的实时输出。

### 容错做了什么

```
任务失败      自动重试一次，还失败就标记并跳过，不影响其它任务
成员卡死      超时后杀掉进程，标记为失败
主持人失败    整个流程中止，把已完成的任务和产物列给你
```

## 每次跑完目录里留下什么

```
runs/<时间戳>/
  transcript.jsonl     完整对话
  tasks.json           任务树和状态
  workspace/           所有成员写的文件
```

产物都在 `workspace/` 里，可以直接看、直接跑。

## 安全

```
所有成员在你的本机跑，不经过任何中转服务器
没有云端账号，没有遥测
成员有你的 shell 权限，只接入你信任的 CLI
```

## 已知限制

```
只在 macOS 和 Linux 上实测过，Windows 未验证
主持人的任务拆分依赖模型判断，复杂任务偶尔拆得不合理
大量并行时可能触发某个 CLI 的速率限制
```

## 接口

```
GET  /api/members          成员列表
POST /api/chat             群聊模式，body: {members:[], message:""}
POST /api/host             主持模式，body: {host:"", message:""}
GET  /api/runs             历史运行
GET  /api/runs/<id>        单次运行详情
```

---

## License

MIT

## 相关

- [agent-skills](https://github.com/zzy35150310/agent-skills) — 给 AI Agent 用的踩坑手册
- [KL-Launcher](https://github.com/zzy35150310/KL-Launcher) — Minecraft 基岩版安卓启动器

---

**如果这个项目对你有用，点个 star 是最好的支持。**
