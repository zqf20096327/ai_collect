# Ling 3.3 Uncensored TP1 Vector Zero

**Spark Edition.** TP1 means it runs on one DGX Spark.

Uncensored **Ling-3.3-flash**, a 561-billion-parameter model, on **one DGX Spark**, with an OpenAI- and Anthropic-style API.

Built on Eric's ([@dealignai](https://x.com/dealignai)) [janght-cuda](https://github.com/jjang-ai/janght-cuda) engine and Eric's uncensored
[1.5-bit weights](https://huggingface.co/dealignai/Ling-3.3-flash-UNCENSORED-JANGT1.5). We made the engine's Ling part write faster on a Spark.

| | |
|---|---|
| Model | [`dealignai/Ling-3.3-flash-UNCENSORED-JANGT1.5`](https://huggingface.co/dealignai/Ling-3.3-flash-UNCENSORED-JANGT1.5) at commit `007b43c0`, about 1.5 bits a weight, downloaded by you from Hugging Face |
| Drafter | [`inclusionAI/Ling-3.3-flash-dspark`](https://huggingface.co/inclusionAI/Ling-3.3-flash-dspark) at commit `75169994`, packed at 4 bits by the installer. It guesses words ahead, and the model checks every guess |
| Engine | prebuilt files in `engine/` (aarch64, CUDA 13), no weights inside. [Where they come from](engine/BUILD-INFO.md) |
| Hardware | one DGX Spark |
| Context | 262,144 tokens a conversation by default. Up to 1,048,576 with one setting. Longest text in which our test found a hidden code: 900,055 tokens |

## Speed and quality

Measured on our DGX Spark with the engine and weights this repository installs, thinking off, one user, temperature 0, and the default `CONTEXT=262144`. The speeds for writing are from 12 fixed
questions with up to 400 tokens each. They are the average of two full runs that agree within 0.2%. All speeds and times in the table, the hour of chats and the
least free memory are from an earlier engine version. Side by side on one Spark, this version gave the same 12 texts at the same speed as the last one (within 0.1%). It passed the tool calls
and the short questions again, and a build with one server fix less found a hidden code in 258,879 tokens.

| | |
|---|---:|
| Writing prose (8 questions), tokens a second | 35.3 |
| Writing code (4 questions), tokens a second | 52.9 |
| All 12 questions, tokens a second | 39.9 |
| First word after a new prompt of 3,000 / 12,000 tokens | 2.7 s / 10.7 s |
| Tool calls formed correctly | 84 of 84 checks |
| Short questions right | 24 of 24 |
| New prompt of 250,056 tokens with a hidden code | found, first word after 3 min 19 s |
| Least free memory in these tests | 8.2 GiB |
| One hour of chats growing towards 60,000 tokens, with short pauses | no fault, at least 5.9 GiB free |

### Long texts

One read each on our Spark with `CONTEXT=1048576`, the same weights and the same engine source from an earlier build of ours: a code hidden in the text, then two more questions in the same chat, all answered correctly.

| Text, tokens | First word | Writing after it, tokens a second | First version of this repository |
|---:|---:|---:|---|
| 130,056 | 1 min 42 s | 28.8 | |
| 250,056 | 3 min 20 s | 29.3 | 4 min 25 s, then 23.7 |
| 500,055 | 7 min 15 s | 27.4 | 11 min, then 20.7 |
| 900,055 | 14 min 50 s | 23.9 | not tried |

Later questions in the same chat started within a second, and at least 6.5 GiB of memory stayed free. This shows that it finds a detail in a text that long. It
doesn't show that it understands all of it.

When you use sampling (temperature above 0) instead of temperature 0, expect slower writing: the drafter's guesses are right less often.

**The weights are very small, so answers are less close to the original model than larger packs.** Eric's page has [quality scores for them](https://huggingface.co/dealignai/Ling-3.3-flash-UNCENSORED-JANGT1.5).
Our 4-bit setting for attention and dense parts changed the average loss on three short texts by less than 1%, better on two and worse on one.
Storing the attention matrices at 3 bits raised it by less than 0.5% on ten other texts (50,467 tokens), better on four and worse on six. `SMALL_ATTENTION=0` in your settings file goes back to 4 bits.

## Install

You need a DGX Spark on DGX OS with CUDA 13, about **230 GiB of free disk** while installing (about 110 GiB afterwards), `python3`, and the Hugging Face
command line tool `hf`, which isn't on a Spark by default (`pip install -U 'huggingface_hub[cli]'`).

```sh
git clone https://github.com/Blackwellboy/Ling-3.3-Uncensored-TP1-Vector-Zero.git ~/vectorzero && bash ~/vectorzero/install.sh
```

It downloads the weights, checks them, makes one file for the engine, stores the attention matrices at 3 bits, starts the server and runs a short test. If the download stops, keep the folder and run `bash ~/vectorzero/install.sh` again.
The installer skips completed steps. The clone command needs a new folder.

The drafter is downloaded separately on purpose. Eric's pack brings its own, a much smaller one. The fuller one kept more guessed words on prose in our test,
so replies come faster. At temperature 0 the answers are the same with either.

The first version of this repository installed on our Spark in 30 minutes with this line, 22 of them for the download. The 3-bit step came later and took 10 more.
We ran this version as an update over the first one, and have not run the whole line again from an empty folder.

**Already installed?** `cd ~/vectorzero && git pull && bash install.sh` updates it. If `git pull` stops because you
changed `profiles/one-spark.env`, note your changes, run `git checkout profiles/one-spark.env`, put them in `~/.config/vectorzero-settings.env` and pull again. Nothing is downloaded again except the engine. Making the 3-bit file takes about 10 minutes, once.

**Go back after updating.** With the default folders, run
`cd ~/vectorzero && ./vectorzero stop && git switch --detach 8427a173 && bash install.sh`.
This returns to the previous release and reuses the same pack and settings. It works offline if the earlier commit is in your clone.
If you chose another data folder, pass the same `DATA` to the older installer.
To return to your updated copy, run `cd ~/vectorzero && ./vectorzero stop && git switch main && bash install.sh`.

## Start, stop, look

```sh
cd ~/vectorzero
./vectorzero start
./vectorzero status
./vectorzero logs
./vectorzero stop
```

The settings and what they do are in `profiles/one-spark.env`. Put your own changes in `~/.config/vectorzero-settings.env`, which updates leave alone, and start again:

```sh
echo 'CONTEXT=524288' >> ~/.config/vectorzero-settings.env && ./vectorzero start
```

To keep the server running after you log out, run `sudo loginctl enable-linger $USER` once.

```sh
curl -s http://127.0.0.1:8000/v1/chat/completions -H 'Content-Type: application/json' -d '{
  "model": "ling-3.3-vector-zero",
  "messages": [{"role": "user", "content": "Write a haiku about one small computer."}],
  "max_tokens": 400
}'
```

## Several users

Put `USERS=4` in your settings file and start again, and up to 4 chats are answered at the same time (up to 8 with `USERS=8`):

```sh
echo 'USERS=4' >> ~/.config/vectorzero-settings.env && ./vectorzero start
```

| Chats at the same time | All together | Each one |
|---:|---:|---:|
| 1 | 1× | full speed |
| 2 | 1.2× | about 63% |
| 4 | 1.35× | about 36% |
| 8 | 1.45× | about 20% |

These compare the writing speed with that of one chat alone, on one Spark, with the 12 questions above. The row for 8 is one short run of an earlier build.

- **All chats share `CONTEXT`.** One chat can use most of it while the others are short. A request waits when there is no room for it.
- **New prompts don't stop the others.** With three chats writing, a new prompt of 2,700 / 5,200 / 10,400 tokens got its first word after 3.6 / 7.2 / 14.1 s, and nobody
  stood still for more than about 1.4 s at once.
- **No mix-ups:** in 50 minutes of 162 chats coming and going with `USERS=4`, all 382 hidden codes came back to the right chat, and at least 5.9 GiB of memory stayed free.
  The test paused for 36 of those minutes to let the Spark cool.
- Each user above the first takes about 0.65 GB of memory. We suggest at most 4: with 8 each chat is slow, and we tested that far less.
- When you sample with a fixed seed, several chats at once can change the words.
- With thinking on we tested only 7 minutes: no mix-ups. Not tested: several very long chats that fill `CONTEXT` together.

## Good to know

- **The server has no password.** It answers on this Spark only. With `BIND=0.0.0.0` everyone on your network can use it. Never forward its port to the internet.
- **Thinking is off by default.** In Eric's own test of these weights, 28 of 570 long thoughts went round in circles, and none of the 570
  answers did with thinking off. In another of Eric's tests, 2 of 240 did with it off.
  To think for one request, send `"chat_template_kwargs": {"enable_thinking": true}`.
- **Fewer made-up answers:** send `"temperature": 0` and this system prompt: "If you are not sure something is true or exists, say that you don't know. Never
  invent facts, names or sources." If your app sends no temperature, the model uses 1.0. Asked about things that don't exist, it described them as real in 8 of 48
  answers at that default, 3 of 16 at temperature 0, and 1 of 16 at temperature 0 with the system prompt. That is a small test, and longer texts still
  contained invented details, so check facts that matter.
- It writes one reply at a time by default, and a second request waits for the first. See [Several users](#several-users) to change that.
- **Longer conversations:** set `CONTEXT` in your settings file, up to 1048576, and start again. To save memory, set it smaller.
- **Saved chats:** up to 16, fewer when memory is short. A chat that was dropped is read again when you come back to it: 17 seconds for one of 20,000 tokens.
- Not tested: use without any pause for more than 25 minutes. After 25 minutes of full load our Spark's board reached 97 °C, where our own test stops.
- Text only. The weights can also read images, but this engine doesn't, and it ignores a picture you send without an error.
- In JSON schemas only the first 64 choices of an `anyOf` count. In tool calls the server doesn't check that every required argument is there.
- **One answer a request:** `n` above 1 is refused with a clear error. Earlier versions quietly gave one answer.
- **Token limits:** a `max_tokens` that isn't a whole number is refused with a clear error. Earlier versions wrote on without a limit.
- **Broken tool calls:** when the model writes a tool call that can't be read, that call and everything after it come back as text, so no later call runs without it.
- Known limit: a tool argument whose text contains the model's own closing tags (`</arg_value>` followed by `</tool_call>`) ends there, and the shortened call is sent as finished.
- Known limit: in a very long chat continued through `previous_response_id`, saved thinking can take up the last of the context, and the next answer stops after a few words. Start a new chat then.
- Known limit: counting a prompt's tokens (`/v1/messages/count_tokens`) isn't supported yet. Such a request gets a written answer instead of a count.
- Known limit: `tool_choice` "required" ("any" in the Anthropic style) isn't enforced. The model may still answer in text.
- If you downloaded the weights before 27 December 2026, download them again: Eric has since replaced a damaged part (the drafter, which guesses words ahead).
- Long prompts make a Spark hot. The board of ours reached 95 to 97 °C on them. Give it good airflow.
- The model fills most of the Spark's memory. Close other programs first.
- The weights have their own licence, which doesn't allow offering the model to others as a hosted service. Read it on the model page before you download.
- The model is uncensored. You are responsible for what you do with it.

## Credits

- **Engine:** Vector Zero is a tuned build of [janght-cuda](https://github.com/jjang-ai/janght-cuda) by Eric ([jjang-ai](https://github.com/jjang-ai),
  [@dealignai](https://x.com/dealignai) on X), MIT License. Thank you, Eric.
- **Weights:** Eric again, as [dealignai](https://huggingface.co/dealignai/Ling-3.3-flash-UNCENSORED-JANGT1.5).
- **Model and drafter:** [inclusionAI](https://huggingface.co/inclusionAI), [Ling-3.3-flash](https://huggingface.co/inclusionAI/Ling-3.3-flash) and
  [Ling-3.3-flash-dspark](https://huggingface.co/inclusionAI/Ling-3.3-flash-dspark) (MIT).
- **Yardstick:** [Baekpica](https://github.com/Baekpica/ds4-dfm-rs), whose very good one-Spark Ling build showed us what was possible. No code of theirs is in here.
- **Vector Zero:** Blackwellboy and team.

None of the above endorse this release. Notices: [NOTICE.md](NOTICE.md).
