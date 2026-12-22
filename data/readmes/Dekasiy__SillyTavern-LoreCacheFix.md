# Lore Cache Fix for SillyTavern

Lorebook entries can make a local model reread the whole chat before it answers. This SillyTavern extension keeps the lorebook part of the prompt steady, so KoboldCpp and other backends that cache the prompt can reuse what they have already read.

![Lore Cache Fix settings in the SillyTavern Extensions panel](docs/settings.png)

## Why replies get slow

The backend reuses its cache only up to the first difference from the previous prompt. Entries placed before or after the character definitions sit above the chat history, so a change there means the model rereads everything below it.

Two things change that part of the prompt:

1. Entries that trigger each other can swap places. When several entries have the same Order value, SillyTavern puts them in the order they were triggered, and that depends on which keyword came up first.
2. An entry disappears a few messages after its keyword was last mentioned, then comes back with the next mention.

## What the extension does

| Setting | Default | Effect |
|---|---|---|
| Keep lorebook entries in a fixed order | on | Entries with the same Order value always come out in UID order within a lorebook. Different Order values work as before |
| Keep triggered entries active longer | off | A triggered entry stays in the prompt for a set number of messages, 20 by default |

The second setting changes what the model sees. An entry about a tavern is still in the prompt after the characters have left for the forest, and it counts toward the lorebook budget. SillyTavern fills the budget with active Sticky entries first, so in a nearly full budget they can push out other entries. Turn on Ignore budget for entries that must always be there.

Your lorebook files are never edited. The extension adjusts copies of the entries for each generation.

## Results

I ran the same scripted chats through SillyTavern 1.19.1 and KoboldCpp 1.124.2, with a prompt of about 7,000 tokens, a 26B MoE model (Q6_K) and an RTX 5070. SmartCache was off. The first turn is left out because it always reads everything.

| Chat | Without | With |
|---|---|---|
| Three entries that trigger each other, 4 turns | 4 full rereads, 14.6 s of prompt reading | 0 full rereads, 0.8 s |
| Two separate entries with Keep active on, 6 turns | 3 full rereads | 1 full reread |

A turn that reused the cache took under 0.3 s to read the prompt, and a full reread took 3 to 4 s. Longer chats and slower hardware make that gap bigger. If your entries never swap places or drop out, you won't see a difference.

## KoboldCpp settings

| Setting | Why |
|---|---|
| Fast Forwarding on | Required. This is the prompt reuse itself, and it is on by default. Don't start KoboldCpp with `--nofastforward` |
| `--smartcache 4` | Optional. Keeps up to 4 snapshots of earlier prompts in RAM, which helps with summaries and other requests between replies. In the test above each snapshot took about 300 MB, and longer chats need more. Try 2 if you are short on RAM |
| `--batchsize 1024` | Optional. Makes a full reread faster when one does happen. The default is 512. It uses more VRAM, so go back to 512 if the model no longer fits |
| `--contextsize` | Should be at least as large as Context (tokens) in SillyTavern. Otherwise KoboldCpp trims the prompt itself |

Example, with your own model file and context size:

```
koboldcpp.exe --model your-model.gguf --usecuda --contextsize 16384 --smartcache 4 --batchsize 1024
```

SmartCache and this extension work together. In the first chat above, SmartCache alone still left 2 full rereads, and with the extension there were none.

## Install

1. In SillyTavern, open Extensions and press Install extension.
2. Paste `https://github.com/Dekasiy/SillyTavern-LoreCacheFix` and confirm.
3. Open Lore Cache Fix in the Extensions panel to change the settings.

Tested with SillyTavern 1.19.1.

## Common questions

### Will every reply be fast now?

No. The model still rereads the chat when a new entry is triggered for the first time, when old messages are trimmed or summarized, and when another extension changes the top of the prompt.

### Which entries stay active longer?

Keyword entries placed before or after the character definitions. Entries with their own Sticky, Cooldown or Delay, an inclusion group, a probability below 100% or the Non-recursable or Delay until recursion option keep their own rules.

### Does it work with Vector Storage?

Yes. Vector Storage can make the chat look shorter during the lorebook scan, which normally ends Sticky early. The extension prevents that for the entries it keeps active.

### My Sticky or Cooldown entries stopped early

SillyTavern recognizes a running timer by the entry's contents, including its order. Installing the extension or switching the fixed order on or off changes that, so timers that are already running stop working, and those entries can't start a new one until the old timer would have ended. Entries triggered after that are not affected.

### Does it send anything anywhere?

No. It makes no network requests. Its settings are saved with your other SillyTavern settings.

## Development

The logic is in `lore.js`. Run the tests with `node --test`.

## License

[MIT](LICENSE)
