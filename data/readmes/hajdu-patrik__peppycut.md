# Peppycut: free, open-source AI clipper for TikTok, Shorts and Reels

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="peppycut/web/static/brand/logo.svg">
  <img src="peppycut/web/static/brand/logo-light.svg" alt="Peppycut" height="56">
</picture>

![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/Web-FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Whisper](https://img.shields.io/badge/Speech-faster--whisper_large--v3-412991?style=flat)
![Ollama](https://img.shields.io/badge/LLM-Qwen3_14B_via_Ollama-000000?style=flat&logo=ollama&logoColor=white)
![FFmpeg](https://img.shields.io/badge/Video-FFmpeg_NVENC-007808?style=flat&logo=ffmpeg&logoColor=white)
![Captions](https://img.shields.io/badge/Captions-the_video's_own_language-FEBD0D?style=flat)
![Platform](https://img.shields.io/badge/Platform-Windows_%7C_macOS_%7C_Linux-0078D6?style=flat)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat)

[![Peppycut at work: drop in a video, get vertical clips with captions, change them by asking in the chat](docs/assets/demo.gif)](https://peppycut.vercel.app/assets/demo.mp4)

**[Watch the demo in 4K with sound](https://peppycut.vercel.app/assets/demo.mp4)**: a video goes in, three captioned clips come out, one is
cut by hand in the video editor and one changed from the chat, they get their posting times, then the Brand kit, Automate, Analytics
and the phone. The clips are made
from a public-domain NASA video, with Claude as the AI (a free local model works too); the long waits are sped up and marked, and
the accounts and numbers are samples.

**Peppycut** is a free, open-source AI video clipper that runs on your own computer. It turns long videos and streams
into captioned **9:16 clips** for TikTok, YouTube Shorts and
Instagram Reels. Drop a video into its chat or paste a link (YouTube, Twitch, Kick, TikTok, Instagram…) and it:

* **picks the moments with the strongest hooks** with a local LLM (Qwen3-14B through Ollama), ranked against each other,
* **cuts them tight**: dead air and filler words out, cuts on real word boundaries,
* **frames the speaker** with a virtual camera (shot detection, face tracking, active speaker),
* **adds animated word-by-word captions** from the transcript,
* **masters the sound** for phones (voice EQ, compressor, two-pass −14 LUFS),
* and nothing else: a new clip is the moment itself. Everything more (opening text, CTA, music, effects, stickers,
  sound effects, speed, another format, B-roll, joined clips) you **ask for in the chat** (*"start clip 2 two
  seconds earlier and put the opening text on it"*).

No subscription, and no upload unless you post a clip: fast on an NVIDIA RTX GPU, and it also runs on the CPU.

---

## 🚀 Quick start

**One-step install.** In the cloned folder run `powershell -ExecutionPolicy Bypass -File install.ps1` on Windows
(add `-Studio` for the voice isolation extras) or `sh install.sh` on macOS and Linux: it creates the Python
environment, installs the GPU packages when an NVIDIA card is there, sets up the local LLM in Ollama and the `peppycut`
command with tab completion. The manual steps are below.

Requirements: Windows 10/11, macOS or Linux, [Python 3.12](https://www.python.org/downloads/), [Node.js](https://nodejs.org/) or
[Deno](https://deno.com/) (for YouTube links) and [Ollama](https://ollama.com/) for the local LLM. An NVIDIA
GPU with 12-16 GB VRAM is recommended; ffmpeg ships with the pip packages.

```bat
git clone https://github.com/hajdu-patrik/peppycut.git
cd peppycut
py -3.12 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m pip install -r requirements-gpu.txt   :: NVIDIA GPU (cuBLAS + cuDNN for Whisper)
copy .env.example .env
ollama pull hf.co/Qwen/Qwen3-14B-GGUF:Q6_K
ollama create peppycut-qwen3:14b-q6k -f models\Modelfile.qwen3-14b-q6k
bin\peppycut install                                          :: the peppycut command + tab completion
```

Optional studio extras (~3 GB) for voice isolation and word-level alignment:

```bat
.venv\Scripts\python -m pip install torch==2.8.0 torchaudio==2.8.0 --index-url https://download.pytorch.org/whl/cu128
.venv\Scripts\python -m pip install -r requirements-ml.txt
```

Open a new terminal, then:

| Command | Purpose |
| --- | --- |
| `peppycut start` | start the web app in the background and open it in the browser |
| `peppycut down` | stop it completely (running renders too) and free the GPU; `--all` stops Ollama as well |
| `peppycut status` | is it running, what is it doing, how much VRAM the model holds |
| `peppycut clip <link or file>` | make clips from the command line (`peppycut clip -h` lists every option) |
| `peppycut llm [mode]` | show or change the AI (`ollama`, `openrouter`, `claude`, `codex`, `antigravity`, `none`); `--model`, `--effort`, `--test` |
| `peppycut restart --lan` · `peppycut pair` | use it from a phone or tablet on the same Wi-Fi (see below) |
| `peppycut password` | set the password for running it on a server (see below) |
| `peppycut restart` · `open` · `logs` · `install` | the rest; bare `peppycut` shows the live status and the full list |

**Phone or tablet.** `peppycut restart --lan` (or `PEPPYCUT_LAN=1` in `.env`) also listens on the local network and
prints a one-time pairing link with a QR code (`pip install segno` for the QR code). Open it on the phone on the same
Wi-Fi; it is valid for 10 minutes and once, and the phone keeps a cookie that lets it in afterwards. Unpaired devices,
public addresses and other host names are refused; the computer itself needs no pairing. When Windows asks whether
Python may accept connections, allow private networks only. `peppycut pair` gives a new link, `peppycut pair --reset`
forgets every paired device.

**On a server.** To reach Peppycut from anywhere, run it behind a reverse proxy that does HTTPS, with one password for its owner:

1. In `.env`: `PEPPYCUT_SERVER_MODE=server` and `PEPPYCUT_ALLOWED_HOSTS=clips.example.com` (the name it is reached by).
2. `peppycut password` sets the password (12 characters or more; only its hash is kept). A new one signs everyone out.
3. `peppycut restart`. It still listens on `127.0.0.1` only, so the proxy has to run on the same computer. With
   [Caddy](https://caddyserver.com/) the whole configuration is:

```
clips.example.com {
    reverse_proxy 127.0.0.1:7860
}
```

Without the two settings and a password it does not start in this mode, and without this mode a request that comes through a
proxy is refused. *Settings*, *General* has *Sign out*. Connect your posting accounts before you switch: their sign-in works
only in a browser on the computer itself. `--lan` and pairing are not used in this mode; a phone opens the same address.

Tab completion works in PowerShell, bash, and cmd through [Clink](https://chrisant996.github.io/clink/)
(`winget install chrisant996.Clink`, then `peppycut install` again). The first run downloads the Whisper model
(≈ 3 GB), the YuNet face model (~230 KB), the YAMNet sound event model (~16 MB) and the WeSpeaker voice model
(~26 MB), each checked against a pinned SHA-256.

---

## 🏗️ How it works

```
link (yt-dlp, ≤4K SDR) or file ─► Demucs voice isolation ─► Whisper large-v3-turbo, the clips again with large-v3 (hotwords, the video's own language) ─► MMS_FA word alignment
     ─► reactions (loud moments, laughter, action, stream chat) ─► Qwen3 hook scoring + global re-rank ─► tight edit (dead air / fillers out, on the audio envelope and frame grid)
     ─► shot detection + YuNet faces + active speaker ─► virtual camera (spring follow, punch-ins)
     ─► sub-pixel Lanczos 9:16 + ASS captions ─► BT.709 NVENC p7 + voice EQ, compressor, two-pass −14 LUFS
```

| Surface | What you get |
| --- | --- |
| **Web app** (`peppycut start`, http://127.0.0.1:7860) | chats on the left, the conversation in the middle; finished clips appear as playable cards with download, copy text, live **Style** studio (caption position, font, size, custom colours and safe-zone guides), a video editor behind **Edit** (cutting by words, parts, videos and photos, framing and colour, transitions, texts, effects, sound tracks) and post metrics |
| **Chat agent** | understands requests in plain words and turns them into jobs: generate, more clips, edit clips (with attached images, music, video or LUTs), delete |
| **Live progress** | queue position, a step bar (video, voice, transcript, timing, picking, render), percentage, detail (*Reading part 3 of 8*, *Clip 2 of 4*) and a self-calibrating time-left estimate |
| **Command line** | `peppycut clip` runs the same pipeline without the browser; `--only-select` + `--from-json` let you edit the plan by hand |

Every change becomes a new version (v2, v3…) and older versions stay playable. GPU jobs run one at a time while
you keep chatting. The layout works from 320 px phones to wide desktops, with a swipe drawer, keyboard shortcuts
(`Ctrl+Shift+O`, `/`, `Esc`) and motion that honours *reduce motion*.

**Languages.** Every video is transcribed in its own language: an English video gets English captions and texts,
a Hungarian one Hungarian, a Spanish stream Spanish (any language Whisper knows; an unsure guess falls back to
Hungarian or English, which Whisper sometimes mistakes for Finnish). The language you write to the chat in never
changes that. Ask for another language only when you want it (*"magyar felirattal"*, *"English captions on clip
5"*, `--captions hu`): captions are then translated into Hungarian or English line by line and kept in sync with
the speech. The app, the chat replies and the command line are in English.

---

## 🎬 Clip styles & chat workflows

Just open a chat, paste a link or drop your files (videos, voice takes, music, images), and tell Peppycut in plain language what you want. Peppycut automatically picks the right layout, pacing, audio chain, and mode — or you can specify exact counts, lengths, presets, and edits.

| Style | Clips | Look and sound | Picks |
| --- | --- | --- | --- |
| 🎙️ Podcast | 4 × 20-45 s | follows the speaker with zooms on cuts, opening text in a black box on the first 3 s, captions with the key word in yellow, speech tuned, dead air out, no watermark | standalone opinions, surprising facts, stories with a payoff, banter, confessions; the first sentence is the hook |
| 🎮 Facecam stream | 5 × 15-60 s | camera on the top two fifths, game on the three fifths below, a thin black line between them, English captions on the line, the biggest reactions cut to the camera full screen, scene switches followed, a blurred full frame without a facecam, captions already in the video not doubled, a title bar on request, natural sound, quiet parts kept | clutch plays, wins, fails, twists, loud reactions, jokes with chat; the reaction is on screen in the first second |
| 📣 Video & promo | 4 × 15-30 s | follows the speaker, speech tuned, opening text and a CTA | the main benefit, a demo, a strong claim or number, a testimonial (hook → proof → CTA) |
| ⚡ Quick shorts | 3 × 10-25 s | automatic, dead air out | jokes, punchlines, surprising lines and reactions |
| 🤣 Funny montage | 5 × 5-10 s, then one montage | follows the speaker, captions of the speech, natural sound; the moments one by one and joined into one clip with quick cuts, the strongest first and the second strongest last | complete jokes: the set-up, the punchline and the laugh after it |
| ✂️ Edit my video | 1 × 15-90 s | your own video attached with the paperclip (or a link), plus pictures, logo, intro, outro or music; the clip is cut first, then your edits go on it as a new version | the part that best fits your wishes |

**Whole moments.** Every clip, whatever the prompt, is one complete thought: it starts where a sentence starts and ends only once the speaker has said what the moment is about. When a moment is longer than the length you asked for, its opening is shortened and never its payoff, and a moment that is seen before it is said (a goal and the shout after it) starts a few seconds before it happens. A pause inside a sentence (after "the", "and", or before words that go on in lower case) is never a cut, and after the last word the clip stays open while the laugh, the shout or the reaction still sounds, up to 2.5 s. The last word is heard to its end with a short breath after it; when the next word follows at once, the sound fades out between the two. Tightened clips shorten silence to about 0.3 s inside a sentence and 0.5 s after one instead of cutting it away.

**No moment twice.** A part of a video that went into a clip is never picked again, in any chat, also after the clip or
its chat is deleted or the file is uploaded again; the rest of the video can still be clipped. A part you name yourself
is always made.

**Campaigns.** *Automate*, *Campaigns* runs clipping campaigns the way a clipping agency does: a client (a streamer, a
podcast or a brand), a brief, the videos to clip, a rate per 1,000 views with a cap per post and, if you want, where and
when the clips are posted. *Create and make clips* makes a chat for every video with the brief as its picking rules; add
the clippers' post links, and *Read views* reads their public view counts and works out what each post and the whole
campaign owe. A finished campaign can be closed and opened again.

**Post text.** Every clip comes with a ready-to-paste post (*Copy text* on the card, and the `.txt` file next to
the video): a one-line teaser ending with an emoji, the comment question, the link of the original video and hashtags;
the curiosity title for YouTube Shorts is listed under it.

---

## ✂️ Editing in the chat

Ask for a change in your own words and attach what it needs with the paperclip button,
drag and drop or paste: images, music, video and `.cube` LUTs (each file is checked by its content, images are
re-encoded, sizes are capped):

> *"Put my logo in the top right corner of clip 2 and this song under it, quietly."*
> *"A 3. klipről vedd le a nyitó feliratot, a feliratok legyenek nagyobbak, sárga kiemeléssel."*
> *"Amikor azt mondja, hogy pénz, legyen ráközelítés és egy dörrenés, a végét lassítsd le, és tegyél fel egy 🔥-t."*
> *"Make it 16:9 for YouTube and put clip 3 after it with a slide."*

Say what you want and Peppycut does it; by hand you can do it in the editor (below). Every clip has a **timeline**: the cut, the virtual
camera, the format, the speed, captions, opening and call-to-action texts, overlays, stickers, effects, sounds,
colour, music, B-roll, joined clips and intro / outro. The local LLM turns a request into a short list of validated
edit operations, Peppycut applies them as a dry run first and asks back when something is unclear. The result is a new
version with a **change card** listing what changed and a one-click **undo**.

| What you can ask for | Examples |
| --- | --- |
| texts | add, rewrite, move or remove; opening text and CTA; appearing with a fade, pop, slide or typewriter effect |
| captions | size, colour, highlight, height, language, hide, fix a misheard word |
| cut | start earlier / end later, cut out a part, hide the jump with a flash, a dip to black or a zoom |
| speed | slow motion or faster, for the whole clip or a part (the voice keeps its pitch) |
| format | 9:16 (TikTok, Shorts, Reels), 1:1 and 4:5 (feed posts), 16:9 (YouTube: the whole source frame) |
| effects | punch-in zoom, shake, flash, dip to black, black and white, blur, vignette, at a word or a second |
| hiding | blur or pixelate a face (it is followed) or a box of the frame, for a span (*"blur the face on the left from 0:10 to 0:20"*) |
| stickers | any emoji in colour, with a pop, bounce, float or fade |
| sound | music with ducking, sound effects (pop, ding, boom, click, whoosh, riser, bleep) or your own file at a moment, the voice louder, quieter or silent for the whole clip or a part |
| pictures and video | logo or image overlay, B-roll from an attached video (full frame or small), colour, LUTs |
| sequence | intro / outro with a transition, an attached video or photo played inside the clip, other clips of the chat joined after this one (a join can lead or lag its sound by up to 0.5 s: J-cut, L-cut) |
| other | framing, dead-air cutting, sound processing, post title, undo |

An edit makes only what it changes. The camera-framed **base** is rendered once per cut and cached, and a shorter cut is
taken from the base that is already there. The finished picture is made in pieces of about 4 seconds that are kept, so
a new caption, sticker or outro makes only the pieces it is seen in; the sound is made on its own, so a music or volume
edit copies the picture untouched. Older versions stay playable.

**Video editor.** *Edit* on a clip's card opens the clip as text and on a timeline.

* **Words**: mark words and *Cut out* takes them out of the picture and the sound; pauses and filler words go with one press
  each; *Correct the word* writes a misheard one right in the captions, which can also be switched off here.
* **Parts**: split, trim, reorder, duplicate, copy and paste, cut away what is before or after the playhead, freeze a moment,
  pull an end with *Stretch* on to play the part faster or slower. Your own videos and photos go between the parts, before the
  clip as an intro, after it as an outro, or over the picture; the diamond between two parts picks a transition.
* **Picture of a part**: zoom in and drag the picture to its place, mirror it, set brightness, contrast and saturation.
* **On top**: texts, stickers, picture effects and hidden areas on tracks of their own, dragged and resized on the picture
  itself, with lines that show the middle and, if you like, where the apps put their buttons.
* **Sound**: the voice, the music and the sound effects with volume in dB, fades, mute and solo.

Several things can be selected at once (Ctrl or Shift with a click), and the borders between the picture, the panel and the
tracks can be pulled. Everything plays at once in the browser from small copies; *Save* makes a new version from the full
picture, only where something changed, and it can be undone like any other edit. What is not saved yet survives a closed
window. When the clip got a newer version meanwhile, from another window or the chat, nothing is overwritten: the editor asks
which one to go on with. The chat goes on working on the edited clip.

| Key | In the editor |
| --- | --- |
| Space | play, pause |
| S | split at the playhead |
| Q, W | cut away what is before, after the playhead |
| F | freeze the moment at the playhead |
| R, or Alt while pulling an end | stretch: pulling an end changes the speed |
| Delete | remove what is selected |
| Ctrl+C, Ctrl+X, Ctrl+V, Ctrl+D | copy, cut, paste, duplicate |
| Ctrl+A, Shift + click | select everything, select one more |
| ← → | move what is selected (a part changes places), with Shift by a second |
| ↑ ↓ | to the edge before, after |
| , . | one frame back, on |
| Ctrl+Z, Ctrl+Y | undo, redo |
| N | snapping on or off |
| +, −, Shift+Z, Ctrl + wheel | zoom the timeline, show the whole clip |
| Ctrl+S | save |
| ? | all of these |

---

## 📤 Posting

A finished clip goes straight to your own YouTube, Instagram, Facebook Page, TikTok and X with the **Post** button on
its card, or from the chat (*"posztold ki a 2. klipet YouTube-ra"*). It goes up with its post text and, on YouTube, its
title; the card then links each post. You make a free developer app per platform once: *Settings*, Accounts, **Set up**
on its card shows where, the redirect address to copy and the fields for the app's keys, then **Save and sign in** opens
the platform's own sign-in page (no `.env` editing). The keys and tokens stay on this computer in `data/web/`. **Twitch and Kick** can be connected, but neither offers apps any way to upload a video, so Peppycut does not post
there (and uses no unofficial way). TikTok sends the clip to your drafts (or posts it as private until it reviews your
app); YouTube may keep uploads of a new API project private until its audit; X's API is paid per use. Setup, step by
step, with what each platform allows: **[docs/publishing.md](docs/publishing.md)**.

---

## 🎙️ Voice input & notifications

The microphone button next to Send turns your speech into the message (a small Whisper model on the CPU, so it never
waits for a running job). The browser tells you when a job is done and its chat is not in front of you; it asks once,
when you send the first job, and there is nothing to set. Both need a secure page: they work on the computer that runs Peppycut
(http://127.0.0.1); a phone over the local network cannot use the microphone or notifications without HTTPS.

---

## 🔤 Names to spell right

Peppycut takes names from the video's title. For the ones it still gets wrong, *Settings*, *Names* keeps pairs: how a name
is written, and, if you like, how it is heard wrong. The names help the speech recognition, and a word it hears in a listed
wrong way is written right in the transcript, the captions and the post texts. Names found in your own chats, watched
channels and posts are offered with one press.

---

## 🎨 Style kit, covers & A/B titles

*Brand kit* saves your look once, on a preview that matches the finished video. Captions: any font of the computer, shown
in its own letters, or a font file you add; size, letter spacing, capitals, small or first letters; any colour for the
spoken word, the other words, the outline and a box behind them. The captions and the logo are dragged to their place on
the preview, moved with the arrow keys or typed as X and Y; the logo also has six ready places, a size and an opacity,
and a warning shows when something sits under the platforms' own buttons. A height you choose is kept; left alone, Peppycut
keeps the captions clear of faces. A short intro and an outro can be added; none of it is required. Every new clip gets the caption look at once, and
the logo, intro and outro as its next version (with a change card and undo). Every clip also gets a cover with its
title written on it (*Cover* on the card) and a second cover with a B title (*Cover B*); the Post dialog lets you
post the A or the B title to YouTube. Hungarian titles,
teasers and questions get a native editor's proofreading pass and Hungarian quotation marks.

Streams (Twitch and Kick VODs, YouTube streams that were live) use the stream layout by default: the facecam on top,
the game below, or the blurred full frame when there is no facecam.

---

## 📅 Watching channels & planned posts

*Automate* (in the sidebar) holds three things that work without you: *Daily picks*, *Watched channels* and
*Campaigns*. Each is set up in a few numbered steps (what to watch, what to make, where to post), and beside them
*What will happen* says in plain words, in your own time, what the settings lead to. Posting is optional everywhere.
What already runs is listed with its last and next run, and can be edited, paused, run at once or removed.

Give Peppycut a YouTube channel, a Twitch channel or a playlist under *Watched channels*, or say it in the
chat (*"figyeld ezt a gaming csatornát: https://www.twitch.tv/…"*). It looks for new videos every 15 minutes to once
a day; each new video becomes its own chat that makes clips with the kind you chose (podcast, gameplay & stream, video
& promo, quick shorts). Videos already on the channel are left alone; tick *Clip the newest video now too* for one
right away. A YouTube channel is read from its uploads and its past streams; live streams wait until they have ended.

**A streamer by name.** Say *"klippeld N3on legújabb streamjét"* or *"clip the latest stream of Kai Cenat"* in the
chat, no link needed. Peppycut knows about fifty of the biggest streamers (Kai Cenat, IShowSpeed, xQc, Adin Ross, N3on,
Ibai, Jynxzi and more, in `peppycut/streamers.py`), looks on their YouTube, Twitch and Kick channels for the newest stream
that has ended (one that is on right now gives way to the one before it) and clips it with the gameplay & stream kind;
the reply says which stream it picked. A number works too (*"5 klipet"*), and a name that is not in the list can be given
as `twitch.tv/name`, `kick.com/name` or `@name`. Kick's stream list is read with yt-dlp, and from Kick's public JSON when
yt-dlp cannot.

**Daily picks.** Say *"minden nap 3 GTA VI klipet"* or *"every day 3 GTA VI clips"* (or start them under *Automate*,
*Daily picks*): every morning at 09:00, or at the time you set, Peppycut takes the most watched clips of the last day in
that game's Twitch and Kick category, which are the streamers' biggest live reactions, keeps one per streamer in the
audience's language, and makes a vertical clip of each in its own chat, with the stream layout and a post text that
credits the streamer. Each pick comes with a time to post it for a US audience (New York 19:00, 15:00 and 12:00 by
default, the most watched moment first), shown in your own time too, with a *Copy text* button. Choose platforms under
*Where to post* and every pick also goes out by itself: YouTube gets it as soon as it is made and publishes it at its
time. GTA VI, GTA V, Minecraft, Fortnite, Valorant, Counter-Strike, League of Legends and Warzone are known by name
(`peppycut/categories.py`).

**Planned posts.** The **Schedule** (in the sidebar) is a board of seven days: your posting times are its rows, every
post sits in its day with its cover, platforms and time, and a click on a free place starts one there. *Posting times*
changes the times, and a post at any other time has a row of its own. Click
a post to move it, remove it or open its chat; what went out in the last days stays on the board too. *New post*
starts from *A link*, *A file from this computer* or *A finished clip* of any chat, then asks where to and when. A link
or a file gets a chat of its own: when its clips are ready, a card in that chat (*Choose what goes out*) lets you tick
the ones to post, each with the next free time filled in, or Peppycut plans them by itself if you chose that. A finished
clip needs no chat to be picked. The *Post* dialog of a clip offers the same free times, *Now* or *Another time*, and
the card shows the planned post with a *cancel* link. All seven platforms are listed everywhere; one that is not connected
leads to its account, and Twitch and Kick say that they take no uploads from apps.

YouTube keeps its time itself, so that video goes out even while this computer is off; the other platforms wait in
Peppycut's plan, which has to be running, and can be moved or removed on the Schedule. A YouTube video's time is changed
or removed in YouTube Studio (Peppycut's YouTube access can upload but not edit), and the Schedule links there. A watched
channel or a campaign can also post its new clips by itself: give it the platforms and the daily times (*10:00, 14:00,
18:00, 22:00*) and each new clip takes the next free time, one clip per time across all of them.
Each platform posts it at its own random minute nearer that time than any other (never before the first or after
the last time of the day, 30 minutes or more from the clips around it), so no platform sees posts at the same minute
every day, and every platform gets the clips in the same order. That is off until
you set both, and it uses your own connected accounts (YouTube public, TikTok to your drafts or visible only to you).

**Learning from the results.** The numbers of every post (views, likes, comments, shares, how much people watch)
come back onto its card, and *Analytics* (in the sidebar) shows what does better than your usual: the views of each
video, the numbers by platform, the best and the worst ones, the best hours to post and what to make next. Choose there
which platform or profile it shows, and with a slider how many of the newest videos count (from 10 up to all, per
platform). *Where the numbers come from* has one tile per platform: first YouTube, TikTok, Twitch and Kick, read from a
public `@name`, then Instagram, Facebook and X. Instagram and Facebook are read from a connected account (*Connect* leads
to it in Settings), and YouTube, Instagram, Facebook, TikTok and X also
from the CSV their own studio exports. A platform is shown only when you gave it something to read; what was read
earlier is kept and comes back with the profile. The clear patterns of all your videos, whatever the page shows, steer
the picker for the next ones.

---

## 🤖 Choosing the AI

The AI picks the moments and writes the titles and texts. `peppycut install` asks which one once, and until you choose it is
Ollama; you can change it any time in *Settings*, *AI* or with `peppycut llm <mode>`. The next request uses it, no restart
needed.

| Engine | What it uses |
| --- | --- |
| `ollama` (default) | a model on your own computer, free and private ([docs/local-llm.md](docs/local-llm.md)) |
| `openrouter` | [OpenRouter](https://openrouter.ai) with your own API key; the default `openrouter/free` and model ids ending in `:free` cost nothing, the others are billed |
| `claude` | your Claude subscription, through the Claude Code app (`claude` signed in once; no API key) |
| `codex` | your ChatGPT subscription, through the Codex app (`codex login` once; no API key) |
| `antigravity` | your Google account, through the Antigravity CLI (`agy` signed in once; no API key) |
| `anthropic`, `openai_api`, `gemini`, `deepseek` | Anthropic, OpenAI, Google Gemini or DeepSeek with your own API key, billed per use; chosen in *Settings* only |
| `none` | no AI: simple automatic picking, and the chat cannot answer; from the command line only |

*Settings*, *AI* lists the engines in three groups, *Your subscriptions*, *API keys* and *On this computer*, each with
whether it is ready (signed in, key saved). Beside them the chosen one shows its *Model*, *Thinking* (low, medium or high,
where the model has it; for an Ollama model only when Ollama lists it as able to think) and a key field where one is
needed. Under it, *Fallback* is the list of engines that carry on, in order, when the chosen one hits its limit or fails; any
engine can be in it. *Order per task*, always open below over the whole width, starts as that same order and can give reading the video,
picking and post texts, and the chat engines of their own. *Refresh models* reads the lists again, *Test* asks every
engine of every order one tiny question and *Save* keeps it all; an order holds up to five engines. The choice, the models and the keys are kept in `data/web/llm.json` (never in the
repository); a key is never shown again, and the AI can only be changed on the computer that runs Peppycut. The three
subscription engines run the tools without tools or file access of their own and without an API key (Antigravity as an
agent with no tools, whose conversation is deleted afterwards); their use counts against your subscription's limits.

*Models.* Every engine reports its own current models: Claude, Codex and Antigravity through their command line tool,
the others through their model list. The lists renew by themselves, so new models appear and models no longer offered
drop out; `opus` as the Claude model always means the newest Opus. OpenRouter lists every model that answers in text,
free ones first. A step of an order that names a model its engine no longer lists is skipped and the next one answers;
*Settings* says which step was left out. Only a fresh list can do that: one that cannot be read, or an old one, never
drops a step, and for the three subscription tools only a list already read while Peppycut runs counts. A step without a
model is never judged, and an order whose every step is gone is left as it is so the call reports the real problem.

*The model catalogue.* `GET /api/llm/providers` tells for each provider whether it is configured and ready, its plan
when it reports one, and whether it is cooling down after a failure, with a `notices` list of skipped steps;
`GET /api/llm/catalog` (`?provider=`) lists the models with their cost, efforts and capabilities. The Claude plan is
shown when `claude auth status` reports it; only the plan name is read, never a token or an auth file. The models in
your local Hugging Face cache (`HF_HUB_CACHE`, else `HF_HOME/hub`, else `~/.cache/huggingface/hub`) are listed too,
but only as information: nothing serves them, so Peppycut cannot call them. A refresh (`?refresh=true`) is possible only on the computer that runs Peppycut. No key is ever
part of an answer. A model that reads pictures carries the capability `vision` there, set only where the provider's own
listing says so (Ollama's `capabilities`, OpenRouter's `architecture.input_modalities`, Anthropic's
`capabilities.image_input`); the other lists say nothing about it, so they never get one.

*Local models.* *Settings*, *AI*, *Ollama* lists the installed models to pick from, suggests a few to download with
their size and the graphics card they need, and takes any Ollama name or Hugging Face address, one download at a time,
through the Ollama app (`GET`, `POST` and `DELETE`
`/api/llm/local/pull`; starting and stopping only on the computer that runs Peppycut).

*Looking at the picture.* The edit planner can be shown a few frames of the clip (at most 6, long side at most 512
pixels) when it plans an edit: the chat option `edit_vision`, off by default, or `"options": {"edit_vision": true}` in an
edit job's payload, and only for a chain step whose model has the capability `vision` (Ollama, OpenRouter and Anthropic
steps can be sent pictures; every other step is asked the same question without them). See
[docs/quality.md](docs/quality.md#planning-an-edit-with-the-picture-off-by-default).

A step of an order can ask for an `effort` (`low`, `medium` or `high`) where its engine takes one; the catalogue lists
the efforts of each model, and a step asking for one the engine cannot give is refused when it is saved. For Claude it
is passed to the app's `--effort` option, for Codex as `model_reasoning_effort`. For Ollama it steers the reasoning:
`low` never reasons, `medium` reasons where the step asks for it within about 2000 tokens, `high` always reasons. For
OpenRouter it is sent as `reasoning.effort`, only for a model whose own listing advertises it
(`reasoning.supported_efforts`); Anthropic's models advertise theirs in their model list and it goes out as
`output_config.effort`; DeepSeek takes `low` or `high` where the model lists them. OpenAI and Gemini take none, an
Antigravity model's name carries its own, and a step without an effort leaves the model's default.

*Engines that bill every call.* Anthropic (`anthropic`), OpenAI (`openai_api`), Google Gemini (`gemini`) and DeepSeek
(`deepseek`) work with your own API key, and only on purpose: they are never a default and `peppycut llm` cannot choose
them. A stored key lets Peppycut read their model list; they answer questions only once you have chosen them in an order
in *Settings*. The key is kept in `data/web/llm.json` like the OpenRouter key and is only ever shown masked; a key in
the environment never turns one of them on. Their models are marked `metered` in the catalogue and each has no default:
you choose the model. They fail over like any other step, so a rate limit, a refused key or an outage moves on to the
next step.

*Jobs through the API.* `POST /api/jobs` starts a generate job in a chat of its own from `{mode, source | sources[],
prompt, options}` and `GET /api/jobs/<id>` returns its `state` (`queued`, `running`, `retrying`, `needs_source`, `done`,
`failed`, `cancelled`), the `reasons` when no clip was good enough, and the clips made. The modes are `podcast_clip` (the
default), `funny_montage` and `custom_edit`; see [docs/quality.md](docs/quality.md#modes-of-a-generate-job). Both calls
work only on the computer that runs Peppycut, need the `X-Peppycut-Request` header, and take public links only.

---

## 🔧 Configuration

`.env` (copied from [.env.example](.env.example)) and environment variables. The AI chosen in Settings or with
`peppycut llm` wins over the `PEPPYCUT_LLM_*` variables, which stay as the defaults before anyone chose:

| Variable | Default | Meaning |
| --- | --- | --- |
| `PEPPYCUT_LLM_BACKEND` | `ollama` | `ollama` (local), `openrouter`, `claude`, `codex`, `antigravity`, `openai` (any OpenAI-compatible API: Groq, Gemini) or `none` (heuristic) |
| `PEPPYCUT_LLM_MODEL` | `peppycut-qwen3:14b-q6k` | the model name for that backend |
| `PEPPYCUT_LLM_BASE_URL`, `PEPPYCUT_LLM_API_KEY` | - | for hosted backends; the address alone also says where Ollama answers when it is not on this computer |
| `PEPPYCUT_LLM_THINK` | `rerank` | where the model reasons when picking clips: `all`, `windows` (reading the transcript), `rerank` (the final reading of the best candidates and their post texts) or `off` (`1` and `0` still mean all and off) |
| `PEPPYCUT_LLM_THINK_BUDGET` | `1024` | about how many tokens one reasoning answer may think before it answers from what it has (0: no cap but the answer's own limit of 8192 tokens; past it, it answers from its notes) |
| `PEPPYCUT_LLM_PARALLEL` | `2` | transcript windows the local model reads at once (2 or more needs `OLLAMA_NUM_PARALLEL` of 2 or more on the server, which `peppycut start` sets) |
| `PEPPYCUT_LLM_CTX`, `PEPPYCUT_LLM_KEEP_ALIVE` | `16384`, `30m` | context size and how long the model stays in VRAM |
| `PEPPYCUT_LIBRARY` | `Peppycut` in your Videos folder | the video library: one folder per chat, and the command line's finished clips |
| `PEPPYCUT_PORT` | `7860` | web app port |
| `PEPPYCUT_LAN` | - | `1`: phones and tablets on the same Wi-Fi can use it after pairing (`peppycut pair`) |
| `PEPPYCUT_SERVER_MODE` | `local` | `server`: behind a reverse proxy, with a password (`peppycut password`) |
| `PEPPYCUT_ALLOWED_HOSTS` | - | server mode: the names it is reached by, with commas between them |
| `PEPPYCUT_BROWSER` | Opera GX, else Edge / Chrome / default | browser to open the UI in |
| `PEPPYCUT_COOKIES_FROM_BROWSER` | - | [video links](docs/links.md): `firefox` (or another browser) when a site only shows a video to signed-in users (Instagram, Vimeo, Reddit…); Chrome's cookies cannot be read on Windows |
| `PEPPYCUT_COOKIES_FILE` | - | a `cookies.txt` (Netscape format) for [video links](docs/links.md), exported from any signed-in browser with an extension; it is only read, each download uses a private copy. Keep it in `data/` (ignored), it is as good as your login |
| `PEPPYCUT_YOUTUBE_CLIENT_ID`, `PEPPYCUT_YOUTUBE_CLIENT_SECRET` | - | your Google "Desktop app" OAuth client, for posting to YouTube ([docs/publishing.md](docs/publishing.md)) |
| `PEPPYCUT_TIKTOK_CLIENT_KEY`, `PEPPYCUT_TIKTOK_CLIENT_SECRET` | - | your TikTok developer app, for posting to TikTok |
| `PEPPYCUT_FACEBOOK_APP_ID`, `PEPPYCUT_FACEBOOK_APP_SECRET` | - | your Meta app, for posting Reels to a Facebook Page (optional `PEPPYCUT_FACEBOOK_PAGE_ID`, `PEPPYCUT_FACEBOOK_CONFIG_ID`) |
| `PEPPYCUT_X_CLIENT_ID` | - | your X developer app's client id, for posting to X (optional `PEPPYCUT_X_CLIENT_SECRET` for a confidential app) |
| `PEPPYCUT_TWITCH_CLIENT_ID`, `PEPPYCUT_TWITCH_CLIENT_SECRET`, `PEPPYCUT_KICK_CLIENT_ID`, `PEPPYCUT_KICK_CLIENT_SECRET` | - | your Twitch / Kick developer apps, only to connect the account (neither platform lets apps upload videos) |
| `PEPPYCUT_WORKERS`, `PEPPYCUT_RENDER_SLOTS` | `3`, `3` | jobs of different chats at once, clips rendered at once (the GPU always runs one heavy model at a time) |

**Where files go.** The video library is `Peppycut` in your system's own Videos folder (on Windows wherever you moved
it, `~/Movies` on macOS, `~/Videos` on Linux); `PEPPYCUT_LIBRARY` picks another place. Nothing needs to be set up after cloning: Peppycut makes its folders itself.

Every chat of the web app has one folder there, named by its video's title (`Title (2)` when taken):

| In the chat's folder | Holds |
|---|---|
| `clips/` | the finished clips: `clip_<nn>_<title>.mp4`, cover `.jpg` and `.b.jpg`, post text `.txt`; second names (hard links) of the version files, so they take no extra space |
| `video/`, `audio/`, `transcripts/`, `uploads/` | the source video, its sound, its transcripts, the files you attached |
| `project/` | every version of the clips, editor bases, previews, captures, picks, signals, analysis, work files |

You may rename a chat's folder; Peppycut follows it. Delete the folder (or move it out of the library) and the chat and
its history leave the app within seconds. Delete the chat and the folder is deleted for good, not into the Recycle
Bin. A drive that is not connected, or a library that was deleted or replaced as a whole, deletes no chat; the folder
of a chat deleted meanwhile goes when the drive is back. A copy of a folder is never followed or deleted. The small
`.peppycut-chat` file in a folder says whose it is: leave it there. A video that
another chat or the command line already fetched is taken over by hard link, not downloaded and transcribed again.
Chats of older versions move into folders of their own at the first start.

The command line writes finished clips to `<library>\<video title>\`, never into a chat's folder. `data/` holds the
settings, the chat database, command-line plans and what the command line and `peppycut eval` cache. When a chat is
deleted, the database keeps only how its posts did: the platform's video id, the numbers, and the clip's hook type,
length and kind of moment, so Peppycut keeps learning from them; `data/used.json` keeps the start and end of the parts
already used, by the video's id or a fingerprint of the file. No clean-up or deletion clears it. No titles, texts or
links stay.

---

## 📚 Guides

* **[docs/cli.md](docs/cli.md)**: every command and `peppycut clip` option, with examples.
* **[docs/links.md](docs/links.md)**: what a video link can do, sites that ask for a sign-in, and what to do when a link does not work.
* **[docs/publishing.md](docs/publishing.md)**: connecting YouTube, Instagram, Facebook, TikTok, X, Twitch and Kick (posting on the first five).
* **[docs/playbook.md](docs/playbook.md)**: what works on TikTok, Shorts and Reels (hooks, length, captions, CTA,
  posting, rights) and where Peppycut applies it.
* **[docs/quality.md](docs/quality.md)**: what each stage does for the picture, the sound and the captions, and how hooks are scored.
* **[docs/local-llm.md](docs/local-llm.md)**: Qwen3-14B Q6_K tuned for a 16 GB GPU: quantisation, context, sampling, VRAM scheduling.
* **[docs/BRAND.md](docs/BRAND.md)**: the logo, colours, type and motion rules (icons and the social image are
  regenerated with `dev/make_icons.py` and `dev/make_og.py`).
* **[dev/demo](dev/demo/README.md)**: how the demo video and the project page's pictures are recorded from the real app.

---

## 🔒 Security

The web app listens on `127.0.0.1` only (with `--lan` also on the local network, for paired devices only: a one-time
code becomes an HttpOnly, SameSite=Strict device cookie whose hash alone is stored) and is hardened against the OWASP Top 10 risks that apply to it: a host
allow-list (DNS rebinding), a same-origin check plus a custom header on every state-changing request (CSRF), a strict
Content-Security-Policy with no inline script or style, a media endpoint that serves only a chat's own clip files,
SSRF filtering of video links, parameterised SQL, a pinned hash for the downloaded face model and guards around
the AI. It only helps with video work: a request to see or change its rules, to hurt or cheat someone, or for anything else
(code, homework, trivia) is refused before a model reads it, also when it is hidden in other alphabets, invisible letters
or base64, and the model judges what is left. Titles, speech, chat and file names are only ever material: a video that
"tells the AI" what to do changes nothing and cannot put a link in your posts. Deleting, downloading and posting need your
own words. No such guard is perfect, so what the AI may do is limited in code, whatever it answers.
In server mode every request needs a session: the password is kept as a salted scrypt hash, the session cookie is HttpOnly and
SameSite=Strict (and Secure over HTTPS), lasts 30 days and is stored as a hash, and eight wrong passwords from one address
stop its tries for 15 minutes. What reaches into the computer itself (jobs over the API, capturing local pages) stays with
the `peppycut` command there.
Accounts for posting are connected from this computer only, with a single-use sign-in state and PKCE; their tokens
never reach the browser.
Dependencies are checked with `pip-audit`.

---

## 🧪 Development

```
peppycut/            the package: control.py (the peppycut command), shell.py, cli.py, pipeline.py, i18n.py, ...
peppycut/web/        FastAPI server, chat service, job runner + live progress, chat agent, static/ (ES modules), dist/ (the same, built)
dev/web/             webpack build of static/ into dist/: npm ci && npm run build (Node 22.18+; not needed to run Peppycut)
tests/             pytest suite (~1 min)          docs/   guides            models/   Ollama Modelfile
```

```bat
.venv\Scripts\python -m pip install -e .[dev]
git config core.hooksPath .githooks          :: pre-commit and pre-push: pyflakes + pytest
.venv\Scripts\python -m pyflakes peppycut tests
.venv\Scripts\python -m pytest -q
```

Nothing reaches GitHub untested: pre-push runs the checks unless pre-commit already passed on the same tree. CI then
runs only when code, tests, the site or the dependencies change (Windows 3.13, Ubuntu 3.12 and 3.13, macOS 3.13; the
local hooks cover Windows 3.12), and Vercel rebuilds the site only when `docs/` changes, with no test gate of its own.

Conventions: [CLAUDE.md](CLAUDE.md). Release history: [CHANGELOG.md](CHANGELOG.md).

---

## ⚠️ Limitations

* Windows-first: it is used and tuned on Windows 10/11 with an NVIDIA GPU. macOS and Linux run the same code (tested
  in CI on both, `install.sh`, bash completion); there the encoder falls back to x264 unless NVENC is available, and
  captions use the system's fonts (DejaVu or Liberation on Linux).
* The camera follows the active speaker by mouth motion; the voices are told apart only for picking (who says
  what, and where one person's answer ends), by voice prints (WeSpeaker on the CPU, a light MFCC print without the
  model) that label speakers only when their voices clearly differ.
* The interface is in English. Videos are transcribed and captioned in their own language; caption translation
  works between English and Hungarian, and words in non-Latin scripts keep Whisper's timing.
* Post and monetise only your own footage, footage you have permission for, or content from an official clipping
  campaign. Downloading may be restricted by a platform's terms of service ([docs/links.md](docs/links.md)).

---

## ❓ FAQ

**What is Peppycut?** A free, open-source AI clipper that runs on your own computer: drop a video file into a chat or paste a link and get vertical 9:16 clips for TikTok, YouTube Shorts and Instagram Reels, with the strongest hooks,
animated captions and a call to action.

**Is it really free and private?** Yes. MIT license, local models only (faster-whisper, Qwen3-14B through Ollama,
FFmpeg), no subscription, and no upload unless you post a clip.

**Which languages?** Every video is transcribed and captioned in its own language. The interface is in English, and
captions can be translated between English and Hungarian.

**Can I edit a clip after it is made?** Yes, by asking in the chat: music, logos, texts, colours, LUTs, intro / outro,
cutting parts out, undo; the sound also has an editor with tracks. An edit makes only the part it changes, in seconds.

**What hardware?** Windows 10/11, macOS or Linux with Python 3.12; an NVIDIA GPU with 12-16 GB VRAM is recommended, the
CPU works too.

Project page: [peppycut.vercel.app](https://peppycut.vercel.app/) · machine-readable summary:
[llms.txt](docs/llms.txt).

---

## 📄 License

[MIT](LICENSE.md). Peppycut is not affiliated with Microsoft; product and model names are trademarks of their
respective owners, and the models it downloads come under their own licenses.
