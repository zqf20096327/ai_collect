# dory2-metal

NVIDIA's Nemotron-Labs **Dory2.0-4B**, a reasoning model of 4 billion parameters, on the GPU of a Mac. Written in Swift and Metal for this one model,
with no dependencies beyond the Apple SDK: no Python, no MLX, no llama.cpp, no Core ML.

- **`dory`**, a command-line program: ask, chat, pipe text through it, or [start a coding agent](#use-it-with-a-coding-agent) that works with the model.
- **An API server** that speaks OpenAI (Chat Completions, Responses, Completions), Anthropic (Messages) and Ollama, with streaming, tool calls, reasoning and
  JSON Schema output. Programs that know one of them only need a different address.
- **`DoryKit`**, a Swift package, to run the model inside an app.

Dory2.0 passes each word through its middle layers one to four times. More loops take longer and make better answers, and here
**every request can choose its own number**: `dory2-4b-k1` for a quick title, `dory2-4b-k4` for a hard question, from the same 4 GB in memory.

## Start

You need a Mac with Apple silicon, macOS 14 or later, and 13 GB of free disk space while installing (4 GB stay).

```bash
brew install maralski/tap/dory2-metal
```

(Without Homebrew, take the signed program from the [latest release](https://github.com/maralski/dory2-metal/releases/latest).)

```bash
dory pull
```

`dory pull` downloads the original model from Hugging Face (8.2 GB), checks it, and converts it in about 15 seconds. Then:

```bash
dory "How much do 14 pencils cost at 3 for 45 cents?"
```

```bash
dory serve
```

<details><summary>Build it yourself</summary>

With Xcode 26 or later:

```bash
git clone https://github.com/maralski/dory2-metal && cd dory2-metal && swift build -c release
```

The program is then `.build/release/dory`.
</details>

## Chat in the terminal

`dory chat` starts a conversation, with the 8-bit weights and normal reasoning unless you ask for something else:

```bash
dory chat --weights 4bit --brief --stats
```

```
  ╭───╮    dory2-metal 0.3.0
──┤ ◉ ├──  Dory2.0-4B · 4-bit weights · 4 loops · short reasoning
  ╰───╯    ~/.dory2/dory2-4b-4bit

❯ what is the meaning of life

○ Reasoned for 4 s · ctrl+o shows it

◉ There is no single, objectively proven answer to the meaning of life.

  • Philosophically: Existentialists like Sartre and Camus argued life has no built-in meaning.
  • Practically: Many people find meaning in relationships, creativity, work and learning.

  261 tokens at 45/s · 30 read in 0.35 s · 4 loops · 4-bit weights
```

Bold text, lists, tables, code and formulas look as they should, also while they are being written. The first lines, and the one below the input, say what answers: the weights
that were really loaded, not the ones that were asked for, the number of loops, and how much the model reasons. `--stats` adds the last line.

- **Keys.** The input knows the keys of a shell: Control-A, E, W, U, K, Y and R, words with Alt, earlier questions with the arrow up. `?` lists them. A `\` before Enter starts a new line, and so does Shift-Enter if the terminal passes it on.
- **Commands.** `/` lists them: `/new` starts over with a clear screen, `/copy` copies the last answer, `/loops 2` and `/think short` change how the next one is made, `/stats` shows the speed.
- **While it answers,** you can type the next question, which waits for its turn. Esc stops the answer. Control-O shows all of the reasoning, not only its last lines.

Your questions are kept in `~/.dory2/history`, on this Mac only, in a file that other users cannot read. One that begins with a space is not kept. Through a pipe, or with `--plain`, the chat is mere text.

## Use it with a coding agent

One command starts an agent that you have, in the folder where you are, with the model on this Mac:

```bash
dory launch pi
```

![In a terminal, pi reads the rules of a racing game and writes it with Dory2.0-4B. Then the game is played: a turquoise racing car overtakes others on a winding road through a desert at dusk](docs/mesa-sprint.webp)

Here pi gets one sentence and [a page of rules](docs/mesa-sprint.md), and Dory2.0-4B writes a racing game with them. All 243 lines are the model's own. On an M3 Max they took 47 seconds, which pass ten times faster in the film. The race runs at its real speed.
To try it, put the rules into an empty folder, start this there, and open `racer.html`. The arrow keys drive.

```bash
dory launch --temperature 0 pi --thinking off "Read mesa-sprint.md and write the game it describes."
```

How often this works, and with which settings, is in [docs/clients.md](docs/clients.md#without-reasoning).

It knows [opencode](https://opencode.ai), [pi](https://pi.dev), [Claude Code](https://claude.com/product/claude-code) (`claude`), [Codex](https://developers.openai.com/codex), [goose](https://goose-docs.ai),
[Qwen Code](https://github.com/QwenLM/qwen-code) (`qwen`), [aider](https://aider.chat), [Claw](https://github.com/ultraworkers/claw-code) and [mini-swe-agent](https://mini-swe-agent.com). `dory launch` lists them and says which are installed.

- **Nothing to set up, and nothing changed.** The agent learns the address, the model and how long a conversation may be for this one run. Its own settings stay as they are, so without `dory` it works as before. The server ends together with the agent.
- **What stands after the name goes to the agent,** as in `dory launch codex exec "Fix the failing test"`. Options for the model stand before it: `dory launch --weights 4bit --brief claude`.
- **To do it by hand,** `dory launch --show pi` prints the command and the settings, and starts nothing. More about each agent is in [docs/clients.md](docs/clients.md).

The model has 4 billion parameters, so give it small, clear tasks. [Tested with agents](#tested-with-agents) shows what it could repair.

## Use it from other programs

`dory serve` listens on `http://127.0.0.1:8427`. No key is needed; where a program insists on one, type anything.

| A program that knows | Address | Also |
|---|---|---|
| OpenAI | `http://127.0.0.1:8427/v1` | Chat Completions, Responses, Completions |
| Anthropic | `http://127.0.0.1:8427` | Messages, token counting |
| Ollama | `http://127.0.0.1:8427` | chat, generate, tags, show, ps |

The model is called `dory2-4b`. `dory2-4b-k1` to `dory2-4b-k4` fix the number of loops.

```bash
curl http://127.0.0.1:8427/v1/chat/completions -H "Content-Type: application/json" -d '{"model": "dory2-4b-k2", "messages": [{"role": "user", "content": "Why is the sky blue?"}]}'
```

```python
from openai import OpenAI
client = OpenAI(base_url="http://127.0.0.1:8427/v1", api_key="none")
answer = client.chat.completions.create(model="dory2-4b", messages=[{"role": "user", "content": "Why is the sky blue?"}])
```

[docs/api.md](docs/api.md) lists what each API supports and what it does not. [docs/clients.md](docs/clients.md) has settings for Codex, Claude Code, opencode, goose, pi, Qwen Code, aider and others.
[Fabric](https://github.com/danielmiessler/Fabric), [DeepChat](https://github.com/ThinkInAIXYZ/deepchat), [claude-mem](https://github.com/thedotmack/claude-mem) and [MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) list dory2-metal among their own providers. [Which versions](docs/clients.md#programs-that-know-dory2-metal) you need is in the same file.

## Speed

Tokens per second on a MacBook Pro with M3 Max (40 GPU cores), 8-bit weights, measured with `dory bench`:

| | 1 loop | 2 loops | 3 loops | 4 loops |
|---|---|---|---|---|
| Writing prose | 107 | 87 | 78 | 66 |
| Writing code | 129 | 103 | 98 | 92 |
| Changing a given text | 290 | 202 | 157 | 125 |
| Reading | 1509 | 1032 | 780 | 630 |

Other programs were using this Mac at the same time, so a quiet one should do a little better. The server uses about 3 GB of memory, more with a long conversation, and at most an eighth of the Mac's memory for earlier ones;
the weights are mapped from the file and can be dropped by the system at any time. `--small` saves 1 to 3 GB. Loading takes about a second.

### Compared with MLX

The same Mac, prompts and settings, with 8-bit weights on both sides: dory2-metal 0.1.9 and [netprojects' MLX version](https://huggingface.co/netprojects/Nemotron-Labs-Dory2.0-4B-MLX-8bit) of the model (mlx-lm 0.32.2, MLX 0.33.0). Tokens per second, dory2-metal / MLX:

| | 1 loop | 2 loops | 4 loops |
|---|---|---|---|
| Writing prose | **107** / 76 | **87** / 53 | **66** / 33 |
| Writing code | **129** / 76 | **103** / 53 | **92** / 32 |
| Changing a given text | **290** / 76 | **202** / 52 | **125** / 31 |
| Reading | **1509** / 1367 | **1032** / 880 | **630** / 521 |

dory2-metal writes faster. It [guesses ahead](#how-it-works), which the MLX version did not do here. It also read the prompt faster, but part of that lead may come from the other programs on this Mac:
in a calmer comparison earlier that day, MLX read about a tenth faster with 2 and 4 loops (968 and 583) than in this one.

These and the numbers above are medians of eight rounds on 27 December 2026, in which the two programs took turns, with up to 400 tokens per answer, without reasoning, and with a pause before each run to let the Mac cool down.
Other programs used about a quarter to a third of the processor most of the time, and more in the first two rounds; no run was left out. Only the speed was compared, not the answers.

## Accuracy

Compared with the exact 16-bit model on 976 tokens of text and answers, eight tokens per call. "Loss" says how badly a version predicts the text, so
lower is better. It is a small sample, enough to find mistakes in the engine and to compare the two sets of weights, not to rank models.

| | 1 loop | 2 loops | 3 loops | 4 loops |
|---|---|---|---|---|
| Same first choice as the exact model, 8-bit | 98.9 % | 98.1 % | 98.6 % | 99.1 % |
| Same first choice, 4-bit | 94.1 % | 94.0 % | 93.9 % | 93.5 % |
| Loss, exact model | 0.416 | 0.349 | 0.359 | 0.387 |
| Loss, 8-bit | 0.419 | 0.351 | 0.358 | 0.390 |
| Loss, 4-bit | 0.429 | 0.361 | 0.368 | 0.406 |

The texts for 1 to 3 loops and for 4 loops differ, so compare within a column.

Long prompts make no difference: after a prompt of 9,784 tokens, the 8-bit version with 4 loops has the same first choice as the exact model in 98.3 % of the
6,730 positions of four answers, and a loss of 0.554 against 0.556.

[BENCHMARKS.md](BENCHMARKS.md) shows how well the model does on public benchmarks when dory2-metal runs it: with 4 loops it repairs 152 of the 164 Python functions of HumanEvalFix and solves 55 of the 60 AIME problems of 2024 and 2025.

## Tested with agents

[Harbor](https://github.com/harbor-framework/harbor) runs agents in containers and checks what they did. Its `hello-world` task, in which an agent has to create a file with its own tools, passes with `dory2-4b` through
ten of them: Terminus 2, Codex, Claude Code, opencode, goose, OpenHands, pi, Qwen Code, aider and mini-swe-agent. That shows that the APIs work, not how clever the model is.

QuixBugs says more about the model: 40 small Python programs with one bug each, which the agent has to find and repair. Terminus 2 tried each of them once, with twice the usual time limit:

| | 1 loop | 4 loops |
|---|---|---|
| Repaired | 10 of 40 | 28 of 40 |
| Tokens written per task (median) | 8,242 | 3,149 |
| Turns per task (median) | 11 | 5 |

So use 4 loops for work with an agent. One loop writes faster, but here it needed more attempts and solved less. With a single try per task, a difference of a few tasks would mean nothing; this one is large.

## In an app

```swift
.package(url: "https://github.com/maralski/dory2-metal", from: "0.1.0")
```

```swift
import DoryKit

try await Library.install()                                             // once: downloads and converts the model
let dory = try await Assistant(folder: Library.folder(.bits8))
for try await piece in dory.answer("Why is the sky blue?") { print(piece, terminator: "") }

var request = Assistant.Request([Message(.user, "Describe Lyon.")])     // everything the server can do
request.loops = 2; request.think = false; request.format = .schema(["type": "object", "properties": ["country": ["type": "string"]], "required": ["country"]])
for try await output in dory.respond(to: request) { if case .text(let s) = output { print(s, terminator: "") } }
```

The model works on a thread of its own. To stop an answer, stop reading it or cancel the task. A follow-up question continues from what the model has
already read. `DoryServer` is a product too, to offer the APIs from your app. The code builds for iOS 17, but I have not run it on an iPhone or iPad.

## How it works

- **One file, used where it is.** `dory pull` turns the checkpoint into one file with 8 bits per weight. It is mapped into memory, and the GPU reads the weights from there.
- **Several tokens per call.** The weights are read once for all tokens of a call, so eight take about two to three times as long as one, not eight times. Long prompts are read 128 tokens at a time.
- **Guessing ahead.** With 2 to 4 loops, the same weights run with one loop to write a few words ahead, and the full model checks them in one call. Text that
  repeats, such as code being edited, is looked up instead. The full model still picks every word itself.
- **Silent neurons are skipped.** In the loop, only about one neuron in seven is active. The matrix behind them is stored by neuron, and only the active rows are read.
- **Little is read twice.** Conversations that start the same, for example with an agent's long system message, continue from a snapshot of the model's state. So do agents that end every prompt with notes and replace them in the next one. Four conversations are remembered, and the one that is quickest to read again makes room for a new one. A new question changes how the turn before it is written down; the model reads that again right after its answer, while nobody is waiting.
- **JSON that must fit.** With a schema, words that would break it are ruled out while the model writes. The same goes for [tool calls](docs/api.md#the-form-of-tool-calls).

## Limits

- Text only: no images, no audio, no embeddings.
- English is the only language that [NVIDIA's card](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16) lists as supported. About 5 % of the training text was in eleven others: Arabic, Chinese, French, German, Hebrew, Hindi, Italian,
  Japanese, Korean, Portuguese and Spanish. The model writes them, but with more mistakes: of 60 simple subtitles translated from English into German, Chinese, Japanese, Spanish and French with reasoning off, 10 contained a mistake.
- One answer at a time. Further requests wait their turn.
- It was only tested on an M3 Max with macOS 27. If something looks wrong on another Mac, `swift test` checks the GPU programs with the real weights; please open an issue with the result.
- It runs this model only. For others, use [llama.cpp](https://github.com/ggml-org/llama.cpp), [Ollama](https://github.com/ollama/ollama) or [MLX](https://github.com/ml-explore/mlx-lm).

## Development

`swift test` runs all tests. Those that need the weights skip themselves where `dory pull` has not run. `dory-check` measures the speed and accuracy of the engine, and
[Verification/](Verification) has the exact reference model and a check with the official client libraries. Large parts of the code were written with Claude Code.

## Licence

The code is under the [Apache License 2.0](LICENSE). The weights are NVIDIA's, under the [OpenMDW License 1.1](https://openmdw.ai/license/1-1/), and are not part of this repository.
This project is not affiliated with NVIDIA or Apple.
