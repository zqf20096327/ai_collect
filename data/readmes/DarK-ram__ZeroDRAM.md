> [!IMPORTANT]
> **ZeroDRAM has moved to [github.com/zerodram/zerodram](https://github.com/zerodram/zerodram).** Version 4.0 is there: for Mac, Windows and Linux, with GGUF files, documents and small programs in the chat. This page stays as it was with version 3.8.2 and gets no updates. If you have linked it, please change the link.

# ZeroDRAM

Large language models on computers with little memory. *([Italiano](README.it.md))*

**Qwen4 35B, a chat model with 35 billion weights, in 4 GB of memory, or in 2. DeepSeek V4 Flash, with 284 billion, in 4 GB.** On your own
computer, without a graphics card, without the internet after the download. On a MacBook Air, Qwen4 writes 42 tokens per second in 8 GB, 18 in 4 GB
and 5.5 in 2 GB, or about 28 in long answers with the chip kept near 60 °C, and it reads a document of 50 pages in less than a minute. It also sees
photos, charts, drawings and the figures in a PDF, and a chat can have a million tokens. DeepSeek V4 is slow in so little memory: 1.3 tokens per second in 8 GB.

**[App for the Mac](https://github.com/zerodram/zerodram/releases/latest/download/ZeroDRAM-mac.zip)** ·
**[Program for Linux](https://github.com/zerodram/zerodram/releases/latest)** ·
**[Models on Hugging Face](https://huggingface.co/zerodram)**

![The app: an answer of Qwen4 35B, and a map that shows which of its experts are in memory](docs/app.jpg)

The memory limit changes the speed and never the answer, not by one bit, except after [long texts on a Mac](#how-much-memory-how-fast). The program
is less than 5 MB of C++ without dependencies.

## The models

| model | weights | file | runs with | good for |
| --- | --- | --- | --- | --- |
| [**Qwen4 35B**](https://huggingface.co/zerodram/Qwen4-35B-A3B-ZeroDRAM) | 35 billion | 17.8 GB | 1 GB, better 6 to 8 | new: sees pictures, thinks first or answers at once, and long texts hardly slow it down |
| [**Swift Qwen4 35B**](https://huggingface.co/zerodram/Swift-Qwen4-35B-A3B-ZeroDRAM) by UkisAI | 35 billion | 51 MB more, beside Qwen4 | as Qwen4 35B | the same model, trained further to need fewer words for its thoughts |
| [**DeepSeek V4 Flash**](https://huggingface.co/zerodram/DeepSeek-V4-Flash-0731-ZeroDRAM) | 284 billion | 114 GB, or 104 | 4 GB, better 64 or more | the hardest questions, with patience or a lot of memory |
| [**gpt-oss 20B fast**](https://huggingface.co/zerodram/gpt-oss-20b-ZeroDRAM) by OpenAI | 20.9 billion | 10.5 GB | 1 GB, better 8 or more | new: reasoning, mathematics and code, about a fifth quicker than the exact file below |
| [**gpt-oss 20B**](https://huggingface.co/zerodram/gpt-oss-20b-ZeroDRAM) by OpenAI | 20.9 billion | 11.5 GB | 1 GB, better 8 | the same, hardly different from the original |
| [**Qwen3 30B**](https://huggingface.co/zerodram/Qwen3-30B-A3B-Instruct-2507-ZeroDRAM) | 30.5 billion | 10.7 GB | 1 GB, better 4 to 8 | almost everything, in many languages. Quick also with little memory, and a smaller download: a good start |
| [**DeepSeek R1 8B**](https://huggingface.co/zerodram/DeepSeek-R1-0528-Qwen3-8B-ZeroDRAM) | 8.2 billion | 3.6 GB | 4 GB | thinks before it answers: mathematics, logic |
| [**Nemotron Cascade 8B**](https://huggingface.co/zerodram/Nemotron-Cascade-8B-ZeroDRAM) by NVIDIA | 8.2 billion | 4.3 GB | 5 GB | the same, and can also answer at once |

They are the original models, compressed for this program. [How close they are to the originals](#how-close-to-the-original).

## Start

**On a Mac:** download the [app](https://github.com/zerodram/zerodram/releases/latest/download/ZeroDRAM-mac.zip), unzip it, move it to
the applications and open it. Choose a model, wait for the download, write.

The app has no paid certificate of Apple, so macOS refuses to open it the first time. Then go to System Settings → Privacy & Security and
click *Open Anyway*. Once is enough. It needs macOS 12 or newer, on an Apple chip or an Intel processor with AVX2.

**In a terminal, on a Mac or Linux:** with a C++20 compiler (on a Mac: `xcode-select --install`)

```bash
git clone https://github.com/DarK-ram/ZeroDRAM && cd ZeroDRAM && ./build.sh
python/zerodram/zerodram get qwen4-35b
python/zerodram/zerodram serve --open
```

`get` alone lists the models. A download that was interrupted goes on where it stopped, and every file is checked. On Linux there is also
a program that is ready to run, in the [releases](https://github.com/zerodram/zerodram/releases/latest).

**Files.** Drop PDFs, scans, photos, ZIP files and other archives, whole folders, or files from Word, Excel, PowerPoint, LibreOffice, Pages and Keynote on
the page, several at once if you like, and ask. Nobody waits for the last page: the model reads while you write your question, and of what it has not read yet
it gets the passages that have to do with the question. The page shows which ones. With one click it reads all of the file. It reads it only once: what it has
understood stays on the disk, so a chat about a long document goes on in less than a second, even the next day.

**Pictures.** Qwen4 sees them: photos, charts, drawings, screens, handwriting. Ask for a figure in a PDF, or for "page 5", and it looks at the page itself, not only at its text. It looks at a
picture for 0.7 to 3 seconds, while you write your question, and the memory limit stays what it was. This takes one more small file, 287 MB, that comes with the model. The other models read only
text: for them the computer recognises the words in a picture, with the text recognition of macOS, or with Tesseract on Linux. [More about pictures](docs/server.md#pictures).

**The internet, if you want it.** At first nothing leaves your computer. With the globe below the text the model may look something up: it writes
what to search for, the page asks DuckDuckGo or Wikipedia, opens the best results, and gives the passages that matter to the model. The answer names
its sources. The search engine and these sites see the search and your address, and nothing else of the chat.

**A cool Mac.** On a notebook the app keeps the chip at 55 to 60 °C. Only the first ten seconds of an answer may be hotter, up to 75 °C. It asks the sensors, and uses as many fast and slow cores as that allows,
without pauses. A MacBook Air without a fan then writes 39 tokens per second with Qwen4 35B at first and about 28 in long answers. At full power it was
37 with Qwen4 and version 3.6.1, at 77 °C ([power and heat](docs/results.md#power-and-heat)). In the panel you can also choose *full* or *cool*, in the terminal with `--power`. The answers are the same.

**Little room on the disk.** With `--disk MB`, or the size that you choose in the page, only the experts of a large model that you use most stay
on the disk. The others come from the network when an answer needs them, so it is the same answer. And DeepSeek V4 can have 104 instead
of 114 GB: the same weights, packed better by your own computer.

**Long chats.** A chat never gets full. With Qwen4 it can have 1,048,576 tokens, about 1,900 pages, in the same memory: the old part lies in a file on
the disk, and the model reads the few places in it that it needs for a word. When a chat has used 70% of its room, the model writes
notes about the old messages, by itself and while nobody waits. Then it goes on with the notes and the last messages, and what a question needs of
the old ones comes back word for word. You still see everything, can read the notes, and can undo it. The ring below the text shows how full the
chat is. Behind it is what takes the room, and a button to compress at once. [How much the model remembers](docs/server.md#long-chats).

## How much memory, how fast

Qwen4 35B on a MacBook Air (M4, 16 GB, no fan), with automatic power as in the app:

| limit | memory it takes | tokens per second | first token after | read from the SSD per token |
| --- | --- | --- | --- | --- |
| 8 GB | 8.0 GB | 40 to 46, mostly 42 | 0.5 to 1.0 s | 31 MB |
| 6 GB | 5.9 GB | 32 | 1.3 s | 59 MB |
| 4 GB | 4.0 GB | 18 | 1.6 s | 126 MB |
| 3 GB | 3.0 GB | 12 | 1.7 s | 192 MB |
| 2 GB | 2.1 GB | 5.5 | 1.7 s | 401 MB |
| 1 GB | 1.2 GB | 1.5 | 2.3 s | 1405 MB |

A server that stays open answers eight questions, in version 3.8.1, and in 3.0 at full power with the two smallest limits. The memory is what the computer gets back when the program ends, with everything: weights,
conversations, tokenizer, program. The Activity Monitor shows less, because macOS does not count the experts in memory for the program:
they are pages of the file. If other programs need memory, ZeroDRAM gives some of its own back and gets slower. Between two answers it does that at the first sign,
and when you quit it or open another model, its memory is free at once ([measured](docs/results.md#other-programs)). While another program read
large files at 2 GB per second, as a backup may do, Qwen4 wrote 7 tokens per second with 8 GB, and Qwen3 30B 16 to 31.

**It guesses its own next words.** Beside Qwen4 lies a small file, 240 MB, with a layer of the original network that guesses the next token from what the model has just
thought, trained further with answers of the smaller model: three of four guesses are right. The model checks every guess, two or more tokens in one pass, so the answers stay the same. In version 3.6.1 that was 36 tokens per second instead of 29 with 8 GB, and 29 instead of 25 with 6
([measured](docs/results.md#qwen4-35b)). With 4 GB or less the SSD decides, and it hardly helps.

**Long texts are read on the neural engine** of Macs with an Apple chip, from macOS 15 on. It multiplies five times as fast as the processor, and a
long text takes little more than a third of the energy. All of the text goes through one layer after the other, so every weight comes from the disk
once. If the limit has no room for that, the text goes in parts. In seconds, with a limit of 8 GB, and with the chip at 50 °C or less when it
begins:

| tokens | Qwen4 35B, automatic | full power | processor alone | gpt-oss 20B, automatic | full power | processor alone |
| --- | --- | --- | --- | --- | --- | --- |
| 4,096 | 6.5 | 6.5 | 25 | 4.7 | 4.6 | 13 |
| 16,384 | 23–33 | 20 | 113 | 34 | 25 | 99 |
| 26,600 | 45 | 32 | 159 | 67 | 53 | 194 |
| 65,536 | 144 | 83 | – | 422 | – | – |

The results are not the same as those of the processor bit by bit. Both round, at different places, and the neural engine is at least as close to
exact numbers as the processor ([measured](docs/results.md#long-texts)). `--no-neural` switches it off.

**A chat with Qwen4 can have a million tokens**, about 1,900 pages, in the same memory. Only an index of a long conversation stays there. The rest lies in an
encrypted file, and for every word the program reads the few hundred places in it that it needs. On the same MacBook Air 524,288 tokens were read in 19
minutes and a million in 43, once. After that an answer begins within two seconds and comes with 13 to 21 tokens per second
([measured](docs/results.md#long-texts), [how it works](docs/architecture.md#9-a-million-tokens-the-old-part-in-a-file-page-by-page)).

**Faster with little memory:** with `--prefer 1`, or the slider in the app, a token takes the experts that are in memory already, unless another
one is clearly better. With 3 GB, Qwen4 35B then writes 19 tokens per second instead of 11, and with 4 GB 21 instead of 15. The answers
change a bit, so this is off at first. [How much they change](docs/large.md#the-group-in-memory).

Qwen3 30B on the same computer:

| limit | memory it takes | tokens per second | first token after | read from the SSD per token |
| --- | --- | --- | --- | --- |
| 8 GB | 7.3 to 8.0 GB | 30 to 40 | 0.2 to 0.4 s | 10 to 19 MB |
| 4 GB | 4.0 GB | 18 to 19 | 1.4 s | 104 MB |
| 2 GB | 2.0 GB | 6.9 | 1.8 s | 304 MB |
| 1 GB | 1.0 GB | 2.9 | 1.9 s | 694 MB |

gpt-oss 20B on the same computer, with version 3.8.1 for 8 GB and 3.3 for less. Its experts are large, so it is quick with 8 GB and slow with less:

| limit | memory it takes | tokens per second | first token after | read from the SSD per token |
| --- | --- | --- | --- | --- |
| 8 GB | 7.9 GB | 19 to 44, mostly 34 | 0.5 to 1.6 s | 48 MB |
| 6 GB | 5.9 GB | 8 to 23 | 1.1 to 1.8 s | 134 MB |
| 4 GB | 4.0 GB | 4 to 9 | 1.5 to 2.1 s | 458 MB |

gpt-oss 20B fast has fewer bits for the experts that are rarely asked. With 8 GB it writes 26 to 52 tokens per second, mostly 45, with 6 GB 10 to 38, and with 4 GB 5 to 13. Without a limit, as in the app, it writes 49, and the exact file 40.

DeepSeek V4 Flash always needs 3.3 GB, and reads 10 MB for every expert that is not in memory. On a virtual machine with an Intel Xeon a token
took 0.75 seconds with a limit of 24 GB, and 0.23 with the whole file in memory. On another one with a slow disk, 250 MB per second, it took
3.6 seconds with a limit of 8 GB and 4.2 with 4 GB. On the MacBook Air it takes 0.7 to 0.8 seconds with 8 GB.

The 8B models have no experts: every token needs all weights. So they are quick only with a limit as large as their file, and otherwise about
as fast as the disk reads the rest of it.

**Small models.** [SmolLM2-135M](https://huggingface.co/zerodram/SmolLM2-ZeroDRAM) chats with a peak of 6.6 MB for the whole process, at 54 tokens per second, or without a limit at 770.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/memory-dark.svg">
  <img src="docs/memory-light.svg" width="760" alt="Peak memory with a prompt of 1,024 tokens: ZeroDRAM 9 to 42 MB, llama.cpp 135 to 284 MB">
</picture>

All measurements, on graphics cards and x86-64 processors as well, and how to repeat them: [docs/results.md](docs/results.md).

## How close to the original

*Divergence* says how far the predicted probabilities are from those of the original, on several kinds of text that no compressor has seen
(0: equal). *Exam* is the share of right answers to questions of MMLU.

| | file | divergence | exam | exam of the original |
| --- | --- | --- | --- | --- |
| **Qwen4 35B** | 17.8 GB instead of 114 | 0.213 | 76.9% | 77.7% |
| **DeepSeek V4 Flash** | 114 GB instead of 167 | 0.064 | 83.1% | 84.9% |
| **Qwen3 30B** | 10.7 GB instead of 61 | 0.054 | 77.9% | 78.8% |
| **DeepSeek R1 8B** | 3.6 GB instead of 16 | 0.096 | 69.2% | 68.9% |
| **Nemotron Cascade 8B** | 4.3 GB instead of 16 | 0.169 | 69.7% | 70.8% |

**gpt-oss 20B** (11.5 GB instead of 13.8) keeps its experts as they are, bit by bit. In the answers of 16 conversations the divergence is 0.007, and the most
likely word is the same 97 times out of 100. This is another test than the one above, and there was no exam ([results](docs/results.md#gpt-oss-20b)).

**gpt-oss 20B fast** (10.5 GB) keeps 681 of the 768 experts, and the 87 that are rarely asked have 1.6 bits per weight. We let both files write 120 small programs in Python, JavaScript and SQL and ran them all: 118 of the fast one were right, and 120 of the
other. Of 40 calculations they had 38 and 36 right ([results](docs/results.md#a-lighter-file)).

Compared with the common files of Qwen3 30B for llama.cpp, on the same texts:

| file | size | divergence | exam |
| --- | --- | --- | --- |
| Q4_K_M | 18.6 GB | 0.014 | 78.5% |
| UD-Q3_K_XL | 13.8 GB | 0.035 | 78.5% |
| **ZeroDRAM** | **10.7 GB** | **0.054** | **77.9%** |
| UD-IQ2_M | 10.8 GB | 0.072 | 76.3% |
| UD-Q2_K_XL | 11.8 GB | 0.073 | 76.7% |

The files for llama.cpp have to fit into memory as a whole to run at a normal speed.

## Why it needs so little

* **Packed weights are multiplied as they are.** A block of weights is decoded into registers and used at once. There is never an
  unpacked copy, not even of one layer.
* **Weights may stay on the disk.** A large model asks a few of its many experts for every token. These are read when they are needed, the
  next ones are foreseen, and the memory goes to those that are used most.
* **Weights that take one to four bits**, chosen block by block by what an error there does to the answers, by a compressor that was made
  for this engine.
* **Conversations are small and can leave memory too**: with 2 to 8 bits per number, or without any loss. What has no room in the limit
  goes into an unnamed temporary file, encrypted with a key that exists only in memory.
* **One pass, several tokens.** The program guesses the next tokens, from the text itself, from a table in the weight file or with a
  smaller model, and checks all of them in one pass. A wrong guess costs a little time and never changes an answer.

[docs/architecture.md](docs/architecture.md) explains the engine, [docs/large.md](docs/large.md) what is different for large models, and
[docs/compression.md](docs/compression.md) the compressor. To compress a model of your own: [large/README.md](large/README.md).

## The program

```
zerodram chat  MODEL [options]          talk in the terminal
zerodram run   MODEL [options] [TEXT]   answer once: TEXT, or what comes from standard input
zerodram serve [MODEL] [options]        chat in the browser, and an OpenAI-style server, for this computer only.
                                        The page can download models and open those of the folder. MODEL: may be a
                                        folder. Without it: the one for downloads
zerodram get   [NAME [FOLDER]]          downloads a model, or goes on with it. Without NAME: the list of models.
                                        A large one can be used before all of it is there
zerodram light MODEL COPY --size MB [--for KINDS]
                                        a lighter copy of a model with experts: those that some kinds of texts hardly
                                        need get coarser weights
zerodram bench MODEL [options]          speed and memory
zerodram info  MODEL                    what the file holds
zerodram version

MODEL             a weight file, or the name of a model that was downloaded with get

--memory MB       limit for the whole program, with the same results: weights that do not fit are read from
                  the file again and again, conversations stay in a temporary file, encrypted with a key
                  that exists only in memory. Models with experts use it only when the limit has no more room.
                  Without a limit the system keeps the weight file in its cache, or half of the memory of the
                  computer is used if the file is larger than that. On a Mac a bit more then, while it is free
--ram-only        with --memory: conversations stay in memory, on top of the limit
--gpu             large models: an NVIDIA GPU computes, with the same results. --gpu=1: the second one. With Qwen4 and
                  DeepSeek V4 it has the experts that are used most, and the processor computes the others
--gpu-memory MB   limit for what is on the GPU
--skip X          models with experts: those whose share in a result is less than X, up to 0.12, are left out.
                  Fewer weights are read, so answers are faster with little memory, but not as good. The file
                  names a share as well, and the larger one counts
--prefer X        models with experts and --memory: a token takes the group of experts that is in memory, and others
                  only if they are better by X, from 0 to 3. With 1 answers are 1.4 to 1.7 times as fast if there
                  is little memory, and change a bit, not always in the same way. All other options except --skip
                  and --local leave them as they are
--local           models of which only a part was downloaded, see --disk: nothing comes from the network. The experts that
                  are missing are not asked, the best ones of the others take their place. The answers are not those
                  of the whole model
--draft MODEL     a smaller model with the same tokens writes ahead, and MODEL checks many tokens in one pass:
                  the same answers with fewer reads of its weights. For chat, run and serve
--disk MB         get, for models with experts: at most so much of the file stays on the disk. The experts that are
                  used least are missing, and come from the network when they are needed. This happens without
                  this option, too, if the disk has not enough room for all of a file but for three quarters of it
--light MB        get, for models with experts: this computer makes a lighter copy with about so many MB while the file
                  comes from the network, and keeps nothing else. It is a whole model that needs no network. Its answers
                  are not the same as those of the file: how close they are depends on the size and on --for
--for KINDS       with --light and for light: what the copy is for, for example it,en,code. The other kinds of texts lose
                  more. it Italian, en English, eu other languages of western Europe, ru Slavic ones, zh Chinese,
                  Japanese and Korean, ar other ones, code, math
--power X         on a Mac with an Apple chip: full (as without this option), auto (full in the first seconds of an answer,
                  then as much as keeps the chip at 58 degrees Celsius) or cool (52 degrees all the time). There are
                  no pauses, and the answers are the same
--no-scout        a file MODEL.scout beside MODEL.zdram guesses the next tokens, and MODEL checks them: the same answers in
                  less time. This leaves it out
--no-sieve        a file MODEL.sieve beside MODEL.zdram finds the likely words quickly. This leaves it out
--no-eyes         a file MODEL.eyes beside MODEL.zdram lets it see pictures. This leaves it out
--image FILE      run and chat: a picture that the question is about, for models with this file. It can come more than once. On a Mac all
                  usual formats, on other computers those that ImageMagick knows, and PPM
--no-neural       on a Mac with an Apple chip: the processor alone reads long texts. That takes several times as long, but the
                  answers have the same bits as on every other computer
--threads N       threads that work on a pass (4 to 10, by the cores and the memory)
--context N       longest conversation in tokens (what the model allows)
--system TEXT     instruction for the model
--think           models that leave the choice: the answer begins with thoughts
--brief           with shorter thoughts, for all models that think
--thoughts N      after so many tokens of thoughts the answer begins (0: no limit)
--no-emoji        only the emojis that you write yourself
--temperature X   0: always the best token (0.2)      --top-p X (0.9)   --top-k N (40)
--seed N          same seed, same answer              --max-tokens N    --stop TEXT
--raw             run: continue the text instead of answering
--port N (8080)   --host ADDRESS (127.0.0.1)          --sessions N (8)  --cache MB (1024)
                  serve: conversations at once, memory for all of them. ZERODRAM_KEY: key that clients must send
--readings MB     serve: long texts that have been read stay on the disk, up to so many MB in all, so nobody waits for the same
                  one again (0, with --tied 4000)
--open            serve: opens the page in the browser
--tied            serve: ends when its standard input ends, for programs that start it
--json            run, bench, info: for programs
```

**The page.** `zerodram serve` shows it at `http://localhost:8080`. It is the same as in the app: chats that branch, up to four answers at once,
messages that wait in line, thoughts, code, tables, formulas, files, a preview of pages and pictures that a model has written, and a panel
that shows the engine at work. The memory limit and the model can be changed while it runs. It works without a network, and conversations stay in your browser. [docs/server.md](docs/server.md) has the
details.

**For programs** it answers `/v1/chat/completions`, `/v1/completions` and `/v1/models` like the OpenAI API, with streaming. It listens on
this computer only, unless you give `--host` and set a key in `ZERODRAM_KEY`.

```bash
curl http://localhost:8080/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"messages": [{"role": "user", "content": "Why is the sky blue?"}]}'
```

**For Python:** `PYTHONPATH=python` is enough after `./build.sh`, or `pip install .`

```python
import zerodram as zd

with zd.Model('compact-135m-fast.zdram', memory=20e6, flags=zd.DISK) as model, model.session(1024) as chat:
    state = chat.append(model.chat([dict(role='user', content='Name three rivers.')]))
    for _ in range(60):
        token = model.select(state)[0][0, 0]
        text = model.decode([token])
        if not text:  # a special token ends the answer
            break
        print(text, end='', flush=True)
        state = chat.append([token])
```

The C interface is [include/zerodram.h](include/zerodram.h).

## Limits

* **Only these models.** The program does not read files for llama.cpp, and models with other kinds of layers need work.
* **A compressed model is not the original**, and no model is always right.
* **With little memory the SSD decides the speed**, and it stays busy: with a limit of 2 GB Qwen4 35B reads about 400 MB
  per token. It only reads; the conversations are the only thing that is written. An external or old disk is much slower.
* **Long files take time** the first time. On the MacBook Air Qwen4 35B reads 100 pages in about two minutes, and the processor alone, as on Linux
  or a Mac with an Intel processor, needs three to four times as long. The page begins with it while you write. A conversation can have 1,048,576
  tokens with Qwen4, 131,072 with gpt-oss and 32,768 with Qwen3. With a limit of 3 GB it is 483,296 with Qwen4, with 2 GB 28,640. The chat page compresses a chat
  before that.
* **Measured** on one MacBook Air and on virtual machines with Linux. The Mac has 16 GB. The limit keeps the program within 4 GB or less there,
  but a computer that has only 8 GB was not at hand. The GPU part runs on NVIDIA GPUs only, not on that of a Mac. There is no version for
  Windows. In WSL 2 the program for Linux should work, but that was not tried.

## Tests

```bash
./build.sh && cd tests && PYTHONPATH=../python python3 -m unittest
```

They need no model: they make small random ones, compare all kernels, thread counts, limits and storages bit for bit, compare the
results with a NumPy version of the same arithmetic, damage files, interrupt calls and downloads, fill the disk, and use the program, the server
and the app like a user. The public tests run on macOS and on Linux, on arm64 and x86-64. [docs/results.md](docs/results.md) lists the
further checks with the real models.

## Licence

Apache-2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE). The models keep their own licence: Apache-2.0 for Qwen3, Qwen4 and
SmolLM2, MIT for DeepSeek, the NVIDIA Open Model License for Nemotron.
