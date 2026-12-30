# TriDrake

**Run a 35B local LLM on your Snapdragon laptop.** Tested on the ASUS Zenbook A16 with the Snapdragon X2 Elite Extreme and 48 GB.

<a href="https://youtu.be/uTiZtlNRibM"><img src="https://i.ytimg.com/vi/uTiZtlNRibM/maxresdefault.jpg" width="480" alt="Watch TriDrake run Qwen4 35B on a Snapdragon laptop on YouTube"></a>

**[Watch the 1-minute demo on YouTube](https://youtu.be/uTiZtlNRibM)** · [Jump to setup (0:35)](https://youtu.be/uTiZtlNRibM?t=35)

An inference engine currently optimized for one model on one family of chips: **Qwen4-35B-A3B on the Snapdragon X2 Elite** and above, under Windows 11 ARM64.

The engine utilizes the three brains of the platform, NPU, GPU and CPU, together on one copy of the weights and the conversation to maximize the performance. It also uses a draft model to improve the writing speed. When the CPU writes, the text is exactly the one the model would write without drafts; when the GPU writes, a word can differ now and then.  In addition, the engine targets to support consistent performance at up to 512K context window to better support the real world the agentic and coding use cases.

**Status: experimental.** It works and is tested on one laptop. The formats, commands and code will still change.

**Download:** [Releases](https://github.com/kylezhu88/TriDrake/releases). Reports from other laptops are very welcome, see [Testers wanted](#testers-wanted).

If TriDrake is useful to you, please give it a star. Updates: [@KylezResearch on X](https://x.com/KylezResearch).

## Recommended models

| | File | Size |
|---|---|---:|
| **Model** | [Qwen4-35B-A3B-Q4_0-QAT-Pure-Q4_0.gguf](https://huggingface.co/Tiiny/Qwen4-35B-A3B-Q4_0-QAT-GGUF), trained for 4 bits by Tiiny | 42 GB, of which 20 GB go into memory |
| **Draft model** | [Qwen4-35B-A3B-DFlash2-Q4_K_M.gguf](https://huggingface.co/gufo-org/Qwen4-35B-A3B-DFlash2-GGUF) | 0.24 GB |
| For pictures, optional | [mmproj-Qwen4-35B-A3B-Q4_0-QAT-Q8_0.gguf](https://huggingface.co/Tiiny/Qwen4-35B-A3B-Q4_0-QAT-GGUF) | 0.6 GB |

`get-models.ps1` downloads all three. Most other GGUF files of this model work too: [docs/MODELS.md](docs/MODELS.md) compares them.

## Speed

All numbers were measured with the recommended model and draft model, on one laptop (Snapdragon X2 Elite Extreme X2E-94-100, 48 GB, plugged in).

| | Default, `--mode quiet`: the GPU writes | `--mode long-context`: the CPU writes |
|---|---:|---:|
| **Reading** 3,300 tokens | 4.0 s (820 tokens/s) | 3.2 s (1,030 tokens/s) |
| 32,900 tokens | 39 s (850 tokens/s) | 26 s (1,260 tokens/s) |
| 65,500 tokens | 1 min 13 s (900 tokens/s) | 51 s (1,290 tokens/s) |
| 130,100 tokens | 2 min 19 s (940 tokens/s) | 1 min 54 s (1,140 tokens/s) |
| 261,000 tokens | 5 min 19 s (820 tokens/s) | 4 min 23 s (990 tokens/s) |
| 502,900 tokens | 20 min 49 s (400 tokens/s) | 13 min 39 s (610 tokens/s) |
| **Writing,** average of 12 questions of different kinds | **75 tokens/s** | **65 tokens/s** |
| slowest to fastest question | 49 to 128 tokens/s | 50 to 96 tokens/s |
| after 32,900 tokens of text, with `--greedy` | 58 tokens/s | 60 tokens/s |
| **Power** of the whole laptop while writing | about 45 W | about 92 W |

- **How we measured writing:** the speed depends on the text, because the draft model guesses code and JSON more easily than stories or plans. A single question would say little, so we used 12 of different kinds and let TriDrake write up to 256 tokens for each, several times, at the default temperature of 1.0:
  - **Code and data,** 5 questions: a bash script, a C++ class, a Python function with bugs, an SQL query, and notes turned into JSON. In the quiet mode they average 97 tokens/s; JSON is the fastest with 128.
  - **Everyday text,** 7 questions: an email, a short story, a travel plan, a comparison of cars, an explanation for a teenager, a translation, and an answer in Chinese. They average 59 tokens/s; the translation is the slowest with 49. Only the travel plan is answered with thinking.
  - **With `--greedy`,** which always takes the likeliest word, the draft model guesses right more often: 80 tokens/s on average in the quiet mode and 67 in the long-context mode. Use it to compare TriDrake with other programs, because the same question then gives nearly the same answer every time.
- **Power** is a rough figure: the median of 72 answers in each mode. Single answers took 38 to 63 W in the quiet mode and 84 to 117 W in the long-context mode.
- **Which mode:** the quiet one is the default for contexts of up to 262,144 tokens. With a longer `--ctx` TriDrake switches to the long-context mode, because it reads very long texts about 1.5 times as fast and leaves more memory free. On processors with 6 fast cores the quiet mode stays the default. `--mode` gives the option for you to choose yourself.
- **Reading** can be 15% faster or slower from one hour to the next. It nearly stops while Windows Hello looks for a face on the lock screen, because both use the NPU.

**Why the quiet mode reads more slowly: a bug in Windows or Qualcomm's NPU/GPU driver.** TriDrake uses NPU and GPU together to achieve the maximum reading speed. Memory that the NPU and the GPU share is counted twice towards the limit of about 32 GB. In the quiet mode the GPU needs the whole model for writing, so there is not enough room left for the NPU's best share of the reading, 27 of the 40 layers: it usually gets about 19. For texts of more than about 60,000 tokens TriDrake works around this: it hands layers to the NPU while it reads and takes them back before it writes, which takes 12 seconds for 65,500 tokens and 36 for 261,000. The times above include that.

**Once the bug is fixed, both modes should read equally fast,** because NPU and GPU can then share the reading in the same way in both. This is what we expect; it cannot be measured before.

**Accuracy.** The CPU engine predicts text as well as llama.cpp does with the same model file: -0.11 ± 0.19% perplexity over 16,384 tokens of four texts. Whether the CPU or NPU and GPU have read a text makes no measurable difference: -0.11 ± 0.73% perplexity over 1,024 tokens. Texts of up to 261,000 tokens were checked with another version of the model, with the same result ([docs/NPU.md](docs/NPU.md#accuracy-up-to-261000-tokens-m)).

[DESIGN.md](DESIGN.md) has the measurements behind the engine, including what did not work.

## What you need

- A laptop with a Snapdragon X2 Elite Extreme and 48 GB of memory, of which about 27 GB must be free, or 30 GB for contexts of 512K, 33 GB in the quiet mode. **Snapdragon X2 Elite with 64 GB: should work, nobody has tried it yet. [Testers wanted](#testers-wanted)**
- Windows 11 on Arm
- Adreno graphics driver 32.0.187.1 or newer. Version 32.0.181.0 is reported to make AI on the GPU much slower.
- The [recommended models](#recommended-models), 43 GB on the SSD. For the download 46 GB must be free

## Start

1. Download the file `tridrake-<version>-windows-arm64.zip` of the newest version from the [Releases page](https://github.com/kylezhu88/TriDrake/releases). Unpack all of it into a folder of its own. Nothing is installed. The ZIP already contains all the libraries that TriDrake needs, including those for the NPU and the GPU ([where they come from](third_party/README.md)).
2. Open PowerShell in the unpacked folder, where `tridrake.exe` and the DLLs lie, and download the models into its `models` folder:

   ```powershell
   powershell -ExecutionPolicy Bypass -File get-models.ps1
   ```

   **What this script downloads:** three files from Hugging Face, 43 GB in total, and no programs or libraries. It lists them and asks before it starts, continues an interrupted download when you start it again, and compares every file with its known checksum.

   | File | Size | From |
   |---|---:|---|
   | The model | 42.3 GB | [Tiiny](https://huggingface.co/Tiiny/Qwen4-35B-A3B-Q4_0-QAT-GGUF) |
   | The draft model, for faster writing | 0.2 GB | [Gufo](https://huggingface.co/gufo-org/Qwen4-35B-A3B-DFlash2-GGUF) |
   | The picture encoder; `-NoPictures` leaves it out | 0.6 GB | [Tiiny](https://huggingface.co/Tiiny/Qwen4-35B-A3B-Q4_0-QAT-GGUF) |

3. Start the server with the model and the draft model:

   ```powershell
   .\tridrake.exe --serve --port 8484 `
       --model models\Qwen4-35B-A3B-Q4_0-QAT-Pure-Q4_0.gguf `
       --draft models\Qwen4-35B-A3B-DFlash2-Q4_K_M.gguf
   ```

After about 8 seconds it is ready:

| | Address |
|---|---|
| **Chat page,** in your browser, with [web search](docs/SERVER.md#web-search) if you turn it on | `http://127.0.0.1:8484` |
| **OpenAI API,** for chat programs and coding tools | `http://127.0.0.1:8484/v1` |
| **Anthropic API,** for example for Claude Code | `http://127.0.0.1:8484` |

The API key can be any text. 8484 is the default port, so `--port` can be left out. [docs/SERVER.md](docs/SERVER.md) says how to set up VS Code, Claude Code, Codex and others.

In the first minute the CPU works alone, which is slow for long texts; then NPU and GPU join.

**From other machines:** at first only programs on this computer can reach the server. With `--host 0.0.0.0 --api-key <your key>` others in your network can use it too, chat page included, once Windows' firewall lets them in. The connection is not encrypted, so never open the port to the internet: [docs/SERVER.md](docs/SERVER.md#from-other-machines).

### If Windows says that a DLL was not found

`tridrake.exe` needs the DLLs that lie next to it in the unpacked folder.

- **With the ZIP file:** unpack all of it, and start `tridrake.exe` in that folder. Do not copy `tridrake.exe` alone to another place.
- **With your own build:** `build\tridrake.exe` has no DLLs next to it and cannot be started directly. In the project's folder, start this script instead. It takes the same options and finds the DLLs and the models through `tridrake.local.json` ([docs/BUILDING.md](docs/BUILDING.md)):

  ```powershell
  powershell -ExecutionPolicy Bypass -File scripts\tridrake.ps1 --serve
  ```

  The script for the models lies in `scripts` there too: `powershell -ExecutionPolicy Bypass -File scripts\get-models.ps1 -Folder data\models` downloads them, and their names then go into `tridrake.local.json`.

### Shorter commands

`get-models.ps1` also writes the names of the models into the file `tridrake.json`, so you need not type them:

```powershell
.\tridrake.exe --serve                                  # the same server
.\tridrake.exe --serve --mode long-context              # the CPU writes: long texts are read faster, for about twice the power
.\tridrake.exe                                          # a conversation in the terminal
.\tridrake.exe "Why is the sky blue?"                   # one question
.\tridrake.exe --file report.txt "Summarize this."      # about a text file
.\tridrake.exe --image chart.png "Which day was best?"  # about a picture
.\tridrake.exe --help                                   # everything else
```

If your models are somewhere else, write the file yourself. Every option can stand in it, without the dashes; the command line wins.

```json
{ "model": "C:/models/model.gguf", "draft": "C:/models/draft.gguf", "mmproj": "C:/models/mmproj.gguf", "port": 8484, "temp": 0.7 }
```

**Temperature** says how freely the model chooses its words. The default is 1.0, with top-k 20 and top-p 0.95. Change it with `--temp 0.7`, or with `"temp": 0.7` in `tridrake.json`; `--greedy` always takes the likeliest word. Programs that send a temperature of their own get that one.

TriDrake reads and writes with the GPU, so other programs that need it may slow down; `--npu` leaves it free, and the CPU writes. To build TriDrake yourself, see [docs/BUILDING.md](docs/BUILDING.md).

## Limits

- Contexts up to 524,288 tokens are tested: texts of 130,106 and 502,892 tokens were read, and all three codes hidden in each were found. Beyond 261,000 tokens the accuracy is not measured.
- In the long-context mode NPU and GPU together take contexts up to 262,144 tokens; with longer ones the NPU reads alone. `--mode quiet` works with 512K too, but uses more memory: while it read 502,900 tokens, about 6 GB of 48 stayed free for other programs, against 10 GB in the long-context mode.
- When memory runs low, the NPU stops reading and the CPU takes over, slowly.
- One answer at a time. It takes text and pictures and writes text; no sound, no videos. The server keeps several conversations in memory; in the terminal there is one.
- Other models and other kinds of chips do not work. Laptops with 32 GB do not have enough memory for this model yet.
- After the end, a second process without a window needs up to a minute, or two if it had not finished starting, to give back the memory of the NPU. Closing the window is safe at any time. Only do not end that second `tridrake.exe` in Task Manager: the NPU can then stay unusable until Windows restarts.

## Testers wanted

TriDrake was made and tested on one laptop, with the X2E-94-100 and 48 GB. It takes the number of cores and the memory limits from Windows, and on chips with 6 fast cores the GPU writes. Whether that works well, only owners of such laptops can find out. `.\tridrake.exe --check` tests in two to four minutes whether NPU and GPU compute correctly there and how fast they are, and prints a report without personal data. Please post it as an issue ([Report from another laptop](https://github.com/kylezhu88/TriDrake/issues/new?template=laptop-report.yml)), whether it says "Everything works" or not.

## Documents

| | |
|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | The parts, who owns what, and the rules that hold everywhere. Read this before changing code |
| [docs/ROADMAP.md](docs/ROADMAP.md) | What works, known problems, and what may come next |
| [docs/NPU.md](docs/NPU.md), [docs/GPU.md](docs/GPU.md) | How the two readers work, and what they were measured to do |
| [docs/BUILDING.md](docs/BUILDING.md) | Libraries, paths and building |
| [docs/MODELS.md](docs/MODELS.md) | Which versions of the model run, and how fast |
| [docs/SERVER.md](docs/SERVER.md) | The local server for chat programs, coding tools and scripts |
| [docs/TESTING.md](docs/TESTING.md) | Unit tests, accuracy checks and measurements |
| [third_party/README.md](third_party/README.md) | What comes from others, and under which terms |
| [DESIGN.md](DESIGN.md) | Why it is built this way: measurements, estimates and sources |

## License

MIT, see [LICENSE](LICENSE). The models and libraries TriDrake uses are not part of this repository and have their own terms: see [third_party/README.md](third_party/README.md).

### A note to Qualcomm

Ready-made packages of TriDrake will contain the NPU libraries of [GenieX v0.14.0](https://github.com/qualcomm/GenieX/releases/tag/v0.14.0), unchanged and with your signature, so that people can use their NPU without collecting files first. Windows runs no other NPU code than such signed libraries. We understand GenieX's BSD 3-Clause licence to allow this. If you see it differently, please open an issue: we will take the files out, and TriDrake will send its users to your website to download them there.
