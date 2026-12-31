![Jarvis: a voice assistant that answers from my own files](assets/cover.jpg)

**[Try the interface](https://sh1rany.github.io/jarvis/demo/)** · [中文说明](README.zh-CN.md) · [Architecture](#architecture) · [Why these choices](#why-these-choices) · [Run the public parts](#run-the-public-parts) · [Limits](#limits-and-privacy)

# Jarvis

I talk to my Mac, and it answers from 18,902 of my own files. Ask what a colleague last wrote or where a project stands, and the reply names the date and opens the source. It can also hand work to Codex, Claude or Gemini, and it stops to ask before anything is deleted or sent.

The full installation stays on my Mac. Here you can run the interface and test the voice, retrieval, wiki and command rules with fictional data. The measurements below describe the installation or the experiments named in each section.

**[Drag the RC curve](https://sh1rany.github.io/jarvis/demo/?scene=lesson) · [Try a sampling problem](https://sh1rany.github.io/jarvis/demo/?scene=practice) · [Walk a campus route](https://sh1rany.github.io/jarvis/demo/?scene=route).** Move the slider to 100 ms to read the voltage, ask for a hint before revealing the second wave, or step through the walk on a fictional map.

**[Preview a conversation](https://sh1rany.github.io/jarvis/demo/?scene=preview).** A small symbol shows the topic before the study card appears. Press Esc to cancel the preview, or use the play button to try another example. In [Messages](https://sh1rany.github.io/jarvis/demo/?scene=messages), select a count in the reply to filter the list. On the map, choose **Recent only** to focus on files edited in the last seven days. The preview replays fictional events. Its timing does not measure speech recognition.

**Try a draft.** In the [browser demo](https://sh1rany.github.io/jarvis/demo/), choose **Dictate → Insert sample**, change the sampling interval, then choose **Add to input**. The text waits in the composer until you send it. You can also discard it. This demo uses a sample transcript, leaves the microphone off and keeps your edits in the tab.

**Explore the [library map](https://sh1rany.github.io/jarvis/demo/?scene=map).** Each dot represents a file. Amber marks edits in the seven days before the sample snapshot. Hover to see the file, click for details, scroll to zoom and drag to pan. Choose a section to see its file and passage counts. The vector total covers the entire library. Narrow screens show the same files in a list.

**Try eight responses.** Type `messages`, `sources`, `today`, `deadlines`, `study`, `attention`, `jobs` or `map`. Compare [notifications and email](https://sh1rany.github.io/jarvis/demo/?scene=messages) with [synced chat history](https://sh1rany.github.io/jarvis/demo/?scene=history), which separates sent, received and unknown directions. In [jobs](https://sh1rany.github.io/jarvis/demo/?scene=jobs), changing a sample task updates only that row. These actions stay in the tab. With reduced motion enabled, the results appear immediately.

| ![A conversation beside the Today card](docs/screens/talk.jpg) | ![The library map with six files found by a search](docs/screens/search.jpg) |
| :--- | :--- |
| Talking, with today's priorities beside the captions | The library map. Gold lines lead to the files behind an answer. |
| ![A wiki page about a buoy, with a citation after every sentence](docs/screens/page.jpg) | ![Three jobs, one waiting for permission to delete a file](docs/screens/jobs.jpg) |
| A wiki page. Every sentence carries its source. | Jobs in hand. A deletion waits for a yes. |

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/architecture-dark.svg">
  <img src="docs/figures/architecture-light.svg" alt="The voice engine, gateway, interface, archive and wiki run on the Mac. Cloud models answer, run jobs and draft wiki edits." width="100%">
</picture>

| Part | Built with | Job |
| --- | --- | --- |
| Voice engine | Python, MLX, Silero VAD, Whisper small, Breeze TTS 2, optional Kokoro | Hears, transcribes and speaks on the Mac, with no charge per minute |
| Gateway | Node.js, WebSocket | Runs each turn and is the only port other devices can reach |
| Archive | SQLite FTS5, [QMD](https://github.com/tobi/qmd), Qwen3-Embedding 0.6B | Finds the right files by word and by meaning |
| Wiki | Markdown, JSON, Gemini | Keeps the current state of each course, project and person |
| Interface | React, Canvas, Swift | Orb, captions, cards, library map and wiki |
| Jobs | Codex, Claude and Gemini command-line tools | Do longer work behind a command guard |

### One spoken turn

The public code also supports [optional Kokoro speech and first-sentence preparation](docs/public-core.md#optional-local-speech). A host can prepare audio while listening. Only a confirmed matching turn can play it. A correction, cancellation or loss of focus discards the pending audio. The timing and quality figures below describe the earlier voice configuration.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/turn-dark.svg">
  <img src="docs/figures/turn-light.svg" alt="Timeline from the end of speech to the first sentence of the answer." width="100%">
</picture>

These times come from recorded speech played into a test instance on a MacBook Pro M5. The pause before it answers depends on the sentence: 0.45 s after a question or command, 0.67 s after a statement and up to 1.45 s when you trail off with "and then…". The rules are in [`voice/endpoint_policy.py`](voice/endpoint_policy.py).

During a live session on my Mac, Jarvis first decides whether a sentence was meant for it. [`voice/addressing.mjs`](voice/addressing.mjs) handles the clear cases: its name, stop phrases, its own voice coming back from the speaker, and questions about what it just said. In the full installation a small classifier helps with ambiguous speech. The public [turn policy](voice/turn-policy.mjs) falls back to rules without the private coefficients.

## Why these choices

### The embedding model

My files mix Chinese and English, often in one sentence. QMD's default model, EmbeddingGemma 300M, has [limited coverage of Chinese](https://github.com/tobi/qmd), so I compared the Qwen3 family on its [published retrieval scores](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B).

| Model | Chinese retrieval (C-MTEB) | English retrieval (MTEB) | Dimensions | File |
| --- | ---: | ---: | ---: | ---: |
| **Qwen3-Embedding 0.6B** | 71.03 | 61.83 | 1,024 | 0.6 GB |
| Qwen3-Embedding 4B | 77.03 | 68.46 | 2,560 | about 2.5 GB (4-bit) |
| Qwen3-Embedding 8B | 78.21 | 69.44 | 4,096 | not considered |

The 4B model scores higher. I still started with 0.6B, because the voice model already takes 7.6 GB of a 24 GB machine, and set a rule: move up only if the small model turns out to be what misses.

It was not. In a test of 86 questions, the right file was in at least one of the three result lists for 83 of them, but it reached the top five for only 62. The files were being found and then ranked badly, so I changed the ranking and kept the model.

### Search

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/search-dark.svg">
  <img src="docs/figures/search-light.svg" alt="Search narrows 103,503 passages to 20 files. Two-stage search takes 4.6 ms, a full float32 scan 87.9 ms." width="100%">
</picture>

Three lists are merged: title vectors, passage vectors and exact words. Each file earns `weight / (10 + rank)` from every list, with weights of 1, 0.8 and 0.6. Titles weigh most because people usually ask for a file by what it is about.

Passage vectors are searched twice. One bit per dimension is enough to pick 1,500 candidates, and 8-bit values then put them in order. Storing 8-bit values alone saves memory but no time. The bit filter is what makes it fast. On 280 public passages, 8-bit ranking kept 99.8% of the exact top ten, and the two-stage search kept 98.1% with a shortlist of 56.

QMD also offers a reranking model. It took about 4.5 s to load, so it stays out of the spoken path.

### The wiki

Search finds documents. It does not know which of two documents is still true. "How often does the buoy sample?" returns both the note that says 30 minutes and the later one that says 10.

I compared four approaches on the same 81 questions about my own files: 24 about current state, written by Claude in the way I ask, and 57 written by Gemini from records picked at random.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/wiki-dark.svg">
  <img src="docs/figures/wiki-light.svg" alt="Search only: 37 correct. BM25 with a judge model: 49. Search with 20 full-text results: 49. Search and wiki: 62. Released system: 66." width="100%">
</picture>

- **A judge model** in the style of [SAG2](https://arxiv.org/abs/2610.22588) reads candidate passages and searches again. My version was as accurate as better search, but took about 25 s per question. That is too slow to talk to.
- **The LLM Wiki** idea comes from [Andrej Karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f): a model reads the raw files and maintains linked pages. Reading a page costs almost nothing at question time, and wrong answers fell from 10 to 3.

I kept both the wiki and the search. The wiki answers "where does this stand?", and search opens the original. A page is used when its name is mentioned or its similarity reaches 0.41. In my tests small talk peaked at 0.37 and the weakest real match scored 0.42.

Three rules were added after things went wrong:

1. **Every sentence cites a source, and a program checks it.** Dates, numbers and names have to appear in the cited text. See [`wiki/check.mjs`](wiki/check.mjs).
2. **Pages are revised line by line.** Rewriting a whole page each night dropped facts that had already been checked. Now the model proposes a list of edits, each one is compared with its source again, and untouched lines stay exactly as they were. See [`wiki/revise.mjs`](wiki/revise.mjs).
3. **Conflicts get their own section.** A page says what is undecided and does not pick a side.

### Hearing and speaking

Both speech models run locally. I measured each change on the same clips.

| Recognition: 20 sentences, two synthetic voices, added echo and noise | Chinese | With English words |
| --- | ---: | ---: |
| Whisper small | 7.2% wrong characters | 26.3% |
| With course terms as a prompt | 3.4% | 26.3% |
| **With terms and same-sound correction** | **2.4%** | 26.3% |

Terms come from my course notes and the current topic. English words inside Chinese speech did not improve. That needs a different model.

| Speech, seconds of work per second of audio | Long sentences | First packet | Memory |
| --- | ---: | ---: | ---: |
| Original weights | 1.16–1.25 | 244 ms | 9.1 GB |
| **8-bit backbone** | 0.93–1.08 | 209 ms | 7.6 GB |
| 4-bit backbone | 0.84–0.92 | 194 ms | 7.1 GB |

Above 1.0 the voice falls behind and stutters. The 4-bit version is faster, but I had no evidence that it sounds as good, so I use 8-bit.

### Letting agents act

Reading, editing and creating files goes ahead. Deleting, sending, paying, changing permissions and editing rule files stops for a yes. Identity documents open only when I ask for them by name, and credentials never do. [`guard/work-guard.mjs`](guard/work-guard.mjs) parses the shell command, including pipes, subshells, inline scripts and `find -exec`, so `grep "rm -rf"` passes and `ls | xargs rm` does not. Originals are copied before a change, and approved deletions go to the Trash.

It is a guard against slips. It is not a security boundary, and the private system also runs jobs in an operating-system sandbox.

## What went wrong

- **A perfect score that meant nothing.** Search once reached 42 out of 42 on my test questions. A review of the code showed that it had been tuned to those questions. That version was sent back, and later tests used new questions that the coding agents had not seen.
- **Answers that saw too little.** Search found the right file but passed on one short passage. With more text, correct answers on 36 detailed questions rose from 26 to 34.
- **Speaking to the wrong person.** During a demo it answered remarks meant for a friend five times. The rules in `voice/addressing.mjs` were tightened after that. In a replay of three such remarks, it answered none.

## Run the public parts

Use Node.js 24 and Python 3.12. These commands work without accounts, model downloads or a running gateway.

```sh
npm run demo           # search, page choice, a checked revision and the guard
npm run demo:library   # index two fictional plans and ask for a specific edition
npm run demo:lesson    # revise a slide and verify the updated page citation
npm test               # Node, browser audio worklet, endpoint rules and document readers
npm run evaluate       # compare lexical search with the three-list ranking
```

The [library example](examples/library.mjs) creates two files called `validation_plan.md`, one for ATLAS2028 and one for ATLAS2029. It checks that the 2029 query finds only that edition and that 2030 returns no match. A plan alone cannot establish that the test ran. The example uses SQLite FTS5 in a temporary directory and removes it on exit.

On 16 fictional questions, exact words alone put a right note in the top three 6 times. All three lists together did so 15 times. The questions were written with the notes, so this shows how the parts work and does not estimate accuracy.

For the Python voice suite, install NumPy in a virtual environment. The tests use generated audio, simulated device states and injected recognizers. The Mandarin transliteration check requires macOS.

```sh
python3 -m venv .venv
. .venv/bin/activate
python3 -m pip install numpy
npm run test:voice
```

To open the interface with fictional data, run the following from the repository root.

```sh
cd web && npm ci && npm run demo
```

<details>
<summary>Embed your own text or repeat the measurements</summary>

```sh
npm install --no-save node-llama-cpp     # downloads the 0.6 GB model on first use
node tools/embed-examples.mjs            # rebuild examples/vectors.json
node eval/quantisation.mjs <folder>      # ranking kept after compression, on your Markdown
npm run latency                          # search time over 103,503 vectors, needs about 1 GB
npm run figures                          # redraw the charts from eval/*.json
```

</details>

| Path | Contents |
| --- | --- |
| [`memory/`](memory) | Explicit folder indexing, edition matching, vector compression and source checks |
| [`wiki/`](wiki) | Page choice, fact checks and line-by-line revision |
| [`voice/`](voice) | [Window handoff and drafts](voice/session.mjs), [local recognition](voice/local_asr.py), [sentence playback](voice/sentence_audio.py) and [interruptions](voice/realtime.py) |
| [`inbox/`](inbox) | Notification filtering and event changes on supplied messages |
| [`guard/`](guard) | The command guard for agents |
| [`web/`](web) | The interface, with a browser-only demo |
| [`eval/`](eval) | Measurements behind the charts |

## Limits and privacy

- **The 81 questions are private and the sample is small.** Models marked the answers: Gemini for the comparison and Codex for the released system. Repeated runs differed by about two questions.
- **Files with the right answer still get missed.** On 215 file-finding questions, the right file came first 130 times and in the top twenty 204 times.
- **Voice timing was measured with recordings.** I have not measured people speaking in a noisy room.
- **My full installation uses cloud models.** The question, the chosen passages and wiki pages are sent to them. New message notifications also go to a model without tools, which picks out tasks. The archive, vectors, speech and old chat history stay on the Mac.
- **Public scope.** The demo has no live microphone, account access or model service. Private connectors, the running gateway, the Mac app, trained coefficients, model weights and signed binaries stay outside the repository. [Receipts](voice/notice-receipt.mjs) can confirm a visible client update, never whether someone read it.
- **What the tests measure.** The [player checks](web/test-player.mjs) simulate pause, resume and flush at 24, 44.1 and 48 kHz. They do not measure real microphone accuracy, Bluetooth timing or end-to-end latency. [Optional source builds and test notes](docs/public-core.md) cover the local adapters.

## Credits

I set the requirements, chose between approaches from the measurements, and tested it in use. Claude, Codex and Gemini wrote much of the code and ran the evaluations.

Jarvis builds on [QMD](https://github.com/tobi/qmd), [Qwen3-Embedding](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B), [Silero VAD](https://github.com/snakers4/silero-vad), Whisper, MLX and Breeze TTS 2. The first idea for the interface came from videos by the creator dontbesilent.

[MIT](LICENSE) · [Peixuan Yang](https://github.com/sh1ranY)
