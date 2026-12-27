<h1 align="center"><img src="pictures/mark.svg" width="44" align="center" alt=""> Karyo</h1>

<p align="center"><b>The agent loop, as a library.</b><br>For Python, TypeScript and JavaScript, Rust and C. Written in Rust.</p>

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="pictures/board-tall-dark.svg">
  <source media="(max-width: 600px)" srcset="pictures/board-tall-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="pictures/board-dark.svg">
  <img src="pictures/board-light.svg" width="100%" alt="Events go into Karyo from you, from a timer of yours or from another agent. It asks the model, your rules and your tools, and gets words, a decision and results back. With a session, every step goes to the disk.">
</picture>
</p>

Karyo is a library that directs the loop of an agent: ask the model, run the tool calls it makes, send the results back, ask again.

Your code calls the model and runs the tools; Karyo never does. It gives your code one request at a time, called a **want** (*ask the model*, *may this call run*, *run this tool*, *the turn is over*), and takes care of what makes the loop hard: the order of the calls, stopping, messages that arrive while a tool runs, branches of the conversation, and a record on disk to go on from.

<p align="center">
  <a href="https://pypi.org/project/karyo/"><img src="https://img.shields.io/pypi/v/karyo?color=5a4fcf&amp;labelColor=4a4038" alt="Latest version on PyPI"></a>
  <a href="https://www.npmjs.com/package/@kohaku-lab/karyo"><img src="https://img.shields.io/npm/v/%40kohaku-lab%2Fkaryo?color=0f52ba&amp;labelColor=4a4038" alt="Latest version on npm"></a>
  <a href="https://crates.io/crates/karyo"><img src="https://img.shields.io/crates/v/karyo?color=966200&amp;labelColor=4a4038" alt="Latest version on crates.io"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-1b6b5a?labelColor=4a4038" alt="License: Apache 2.0"></a>
</p>

<p align="center">English · <a href="README.zh-TW.md">繁體中文</a></p>

## Your language

| Language and install | Runs on |
|---|---|
| [**Python**](python/examples/1_smallest.py)<br>`pip install karyo` | 3.10 and newer: Linux, Windows, macOS, Android |
| [**TypeScript, JavaScript**](wasm)<br>`npm install @kohaku-lab/karyo` | Node, Deno, browsers (WebAssembly) |
| [**Rust**](rust)<br>`cargo add karyo` | Rust 1.89 and newer, no dependencies |
| [**C**, and what can call C](c/include/karyo.h): Go, Java, C#, Swift …<br>the library from a [release](https://github.com/Kohaku-Lab/Karyo/releases) | Linux, Windows, macOS |

Python, TypeScript and Rust come with the loop, `Kernel`. `FileStorage` keeps a session in one file, which Python, Rust and Node read from each other; in a browser `PageStorage` keeps it. From C you call `step` yourself, and Karyo hands you the rows of the session.

## The smallest agent

You write the function that calls your model, and the tools; their names and schemas go into your request to the model. Then you answer each want: `want.start(tools)` runs the tool that the model named, and in Rust a `match` on the name does. The programs below are the same agent with a stand-in for the model. Each is a file of this repository, run by its tests, and each prints:

```text
user      How is the fern?
assistant (tool call: look)
tool      dry
assistant It is dry.
```

<details>
<summary><b>TypeScript</b></summary>

Save this as `smallest.mts` in an empty folder:

<!-- code: wasm/examples/smallest.ts -->
```ts
/** The smallest whole agent: a model, one tool, one message. */
import { Kernel, ToolCall } from "@kohaku-lab/karyo";
import type { Message } from "@kohaku-lab/karyo";

/** Your model service goes here. This one calls the tool, then answers. */
async function* model(messages: Message[]) {
  if (messages.at(-1)!.role === "user") {
    yield new ToolCall("a", "look", { at: "fern" });
  } else {
    yield "It is dry.";
  }
}

const tools = {
  look: async (_: { at: string }) => "dry",
};

const kernel = await Kernel.open();
kernel.put("How is the fern?");
for await (const want of kernel) {
  if (want.type === "ask_model") want.start(() => model(want.messages));
  if (want.type === "may_call") want.run(); // may this call run? yes
  if (want.type === "call_tool") want.start(tools);
  if (want.type === "turn_over") break;
}
for (const message of kernel.line) {
  const text = message.content ?? "(tool call: look)";
  console.log(message.role.padEnd(10) + text);
}
```

Then, in that folder, with Node 24 or newer:

<!-- run: typescript -->
```sh
npm init -y
npm install @kohaku-lab/karyo
node smallest.mts
```

</details>

<details>
<summary><b>Rust</b></summary>

<!-- code: rust/examples/smallest.rs -->
```rust
//! The smallest whole agent: a model, one tool, one message.

use karyo::creature::conversation::Role;
use karyo::creature::kernel::{AskModel, CallTool, Failed};
use karyo::creature::vocab::{Named, ToolCall};
use karyo::creature::{Kernel, Want};

/// Your model service goes here. This one calls the tool, then answers.
fn model(want: AskModel) -> Result<(), Failed> {
    let last = want.messages().last().expect("a message").role;
    if last == Role::User {
        want.answer(ToolCall::new("a", "look", "fern".into()));
    } else {
        want.answer("It is dry.");
    }
    Ok(())
}

/// What goes wrong in here is told to the model.
fn tool(want: CallTool) -> Result<String, String> {
    match want.name.as_str() {
        "look" => Ok("dry".into()),
        other => Err(format!("there is no tool {other}")),
    }
}

fn main() {
    let kernel = Kernel::new();
    kernel.put("How is the fern?");
    for want in &kernel {
        match want {
            Want::AskModel(want) => want.start_thread(model),
            Want::MayCall(want) => want.run(), // may this call run? yes
            Want::CallTool(want) => want.start_thread(tool),
            Want::TurnOver(_) => break,
            _ => {}
        }
    }
    for message in kernel.line().messages() {
        let text = message.content().map_or("(tool call: look)", |one| one);
        println!("{:10}{text}", message.role.name());
    }
}
```

</details>

<details open>
<summary><b>Python</b></summary>

<!-- code: python/examples/1_smallest.py -->
```python
"""The smallest whole agent: a model, one tool, one message."""

import asyncio

from karyo.creature import (
    AskModel,
    CallTool,
    Kernel,
    MayCall,
    ToolCall,
    TurnOver,
)


async def model(messages):
    """Your model service goes here. This one calls the tool, then answers."""
    if messages[-1].role == "user":
        yield ToolCall("a", "look", {"at": "fern"})
    else:
        yield "It is dry."


async def look(at):
    return "dry"


async def main():
    kernel = Kernel()
    kernel.put("How is the fern?")
    async for want in kernel:
        match want:
            case AskModel(messages):
                want.start(want.answer_all(model(messages)))
            case MayCall():  # may this call run? yes
                want.run()
            case CallTool():
                want.start({"look": look})
            case TurnOver():
                break
    for message in kernel.line:  # the conversation
        print(f"{message.role:10}{message.content or '(tool call: look)'}")


asyncio.run(main())
```

</details>

## What it takes off you

- **Somebody writes while a tool runs.** The message is read at once. The running call goes on in the background: the model is told that it still runs, and gets the result when it is there. While the model itself is writing, the message waits for the end of its answer. [More](docs/messages.md)
- **The model asks for several tools in one answer.** They run side by side, or one after another where you say so. Each call gets exactly one result, and the model reads them in the order in which it asked. A tool that does not exist, or fails, is a result too. [More](docs/calls.md)
- **You stop it.** The calls are told to stop and each still gets a result, so the model service accepts the next request. Calls in the background go on, unless you stop everything. [More](docs/stop.md)
- **The model service does not answer.** With one option the request is made again, after 1 second, then 2, then 4. [More](docs/choices.md#how-a-turn-goes-on-and-ends)
- **You edit, branch or summarize.** The conversation is never changed in place: each of these makes a new one that shares the older messages. [More](docs/lines.md)
- **The program is killed.** With a session in a file, or in a browser's `PageStorage`, a call is saved before its tool begins. Opened again, the agent goes on, no call runs a second time unless you ask for it, and the model is told which ones were cut off. [More](docs/sessions.md)

These are defaults. [What Karyo decides, and how to choose otherwise](docs/choices.md).

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="pictures/turn-tall-dark.svg">
  <source media="(max-width: 600px)" srcset="pictures/turn-tall-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="pictures/turn-dark.svg">
  <img src="pictures/turn-light.svg" width="100%" alt="A turn as time goes on. You: Water the fern. The model begins to answer and calls the tool in mid-sentence. While the tool runs you ask: Are you there? The model answers at once. The tool ends, and the model tells its result.">
</picture>
</p>

## What you bring

The request to your model service, the tools and the rules about what may run.

Karyo has no plugin system: what a plugin would do is plain code between a want and your answer to it ([rules and plugins](docs/rules.md)). Its pieces, the queue of messages, the order of calls, the conversation and the record, can also be [used one at a time](docs/parts.md) in Python and Rust.

## What it is not

There is no model client in it, no tool, no prompt, no timer and no user interface. It does not make an agent clever.

If you want tools, plugins, sub-agents, teams of agents, a server and a web page ready made, use [KohakuTerrarium](https://github.com/Kohaku-Lab/KohakuTerrarium), a framework for complex agents.

## What it costs

Time spent in Karyo itself, not in your model. Measured with [`python/scripts/measure.py`](python/scripts/measure.py) on 26 December 2026, on an idle workstation with an Intel Xeon, Windows 11 and Python 3.13.

| | Takes |
|---|---:|
| One step of the loop | 0.7 to 1.5 µs |
| Passing on one piece of the model's streamed text | 0.3 µs |
| A whole turn with one call, asyncio included | 0.11 ms |
| The same with a session in memory | 0.56 ms |
| A row of 2.2 KB, written to a session file | 0.04 ms |
| A branch off a conversation of 32,000 messages | 0.8 ms |

## Examples

[Five programs](examples), each in Python, TypeScript and Rust, go from the smallest over asking the user, the order of calls and a stop to a program that is killed and goes on.

Eleven more in [`python/examples/`](python/examples) run without a key: tools, rules, a session opened again, two agents, streaming and more. One more, [`with_a_real_model.py`](python/examples/with_a_real_model.py), asks any service that speaks the API of OpenAI. Three of the eleven follow the order in which known agents handle messages, calls and stops: [pi](python/examples/in_the_way_of_pi.py) and [Claude Code](python/examples/in_the_way_of_claude_code.py), compared with pi-agent-core 1.12.0 and Claude Code 2.1.358 in the situations named at the top of each, and [agy](python/examples/in_the_way_of_agy.py), after its documentation and not compared.

There is [a page for the browser](wasm/examples/page.html), and the smallest agent with a loop of your own over `step`, in [TypeScript](wasm/examples/steps.ts), [Rust](rust/examples/steps.rs) and [C](c/examples/smallest.c).

<details>
<summary>Build it yourself</summary>

```bash
cargo test --release                  # each part alone, whole turns, random sequences of events
cd python
python scripts/build_here.py          # builds the library
PYTHONPATH=. python -m unittest discover -s tests  # the same from Python
python scripts/measure.py             # the table above, on your computer
```

[docs/building.md](docs/building.md) has the other languages.

</details>

## The name

*Káryon* is Greek for a nut, and for the stone of a fruit; biology took the word for the nucleus of a cell. Apache 2.0.
