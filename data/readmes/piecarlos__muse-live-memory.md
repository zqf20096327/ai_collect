![muse-live-memory](assets/banner.jpg)

# muse-live-memory

**Your Muse forgets about 37% less with this.** Measured, not promised — the
honest math is right below.

[Leia em português brasileiro](README.pt-BR.md)

## Install it in one sentence

Copy this box and paste it to your Muse:

```
Muse, install and run this for me: https://github.com/piecarlos/muse-live-memory — follow the repository instructions, run the installer, and explain to me in simple words what changes and what gets better.
```

Em português:

```
Muse, instala e roda isso aqui: https://github.com/piecarlos/muse-live-memory — segue as instruções do repositório, roda o instalador, e me explica de forma simples o que muda e melhora.
```

That is all. It downloads, installs, migrates your current memory and explains
what changed. Nothing is deleted: your original `MEMORY.md` is kept as a
backup, and undoing is copying the backup back.

## The 37%, honestly

We split forgetting into three causes and weighed each one. The database alone
fixes about **37%** of it — the part where old and new versions of the same fact
compete in context and the agent guesses which one is true. That was the
biggest single slice of our mistakes: not missing memory, but too much stale
memory.

The rest is not a tool problem. It is behavior: checking memory before
answering from the top of its head, and writing facts down the moment they are
decided. This package makes both cheap and fast, but it cannot do them for the
agent. Anyone promising you 100% is selling something.

Measured in real use, 10 queries phrased the colloquial way people actually
talk:

- Keyword search found the right item in the top 3 in **6 of 10**.
- Meaning search found it in **9 of 10**, including two where keyword search
  found nothing at all.
- Meaning search is about 40x slower (around 3 seconds, it loads a local model
  each time), so it is the fallback: keyword first, meaning when keyword fails.

## The problem this solves

The usual way, memory is a text file that only grows. Old fact and new fact sit
written at the same time, both enter the context, and Muse has to guess which
one counts. That is how it "forgets": not from lack of memory, from excess
stale memory competing. Worse if some principle pasted from somewhere says
memory must never be modified without authorization: then it only goes in,
never out, and the conflict becomes permanent.

## What changes

- The detail leaves the text file and lives in a **real SQLite database**, a
  local file of yours, standard format any viewer opens.
- `MEMORY.md` becomes a **lean index**: one line per item, title and search ID
  only. Light context in every conversation.
- A fact that changes **replaces** the old one: the old version leaves the index
  immediately and stays only in the database history. Never two truths at once.
- Search has two modes: **by keyword**, instant, and **by meaning**, which
  understands how you talk. You say "the vault thing" and it finds the record
  even if the record says something else. The model runs on your machine, no
  network, no API, nothing paid.

## What the installer does

One command (`python3 instalar.py`), no manual steps:

1. Creates `~/workspace/memoria/` and copies the script there.
2. Backs up your current `MEMORY.md`.
3. Migrates every item of your memory into the database.
4. Generates the lean index and installs it as the new `MEMORY.md`.
5. Downloads the meaning-search model (~135 MB, official source on Hugging
   Face) and its isolated runtime (~140 MB). Skip that part with
   `--sem-semantica` if you do not want it.

## Limits

- Passwords, keys and codes never go into the database.
- A conversation that never becomes a record still gets lost. Writing it down
  right away is part of the method.
- A principle pasted from a social media post enters as a suggestion to
  evaluate, never as law inside the memory.
