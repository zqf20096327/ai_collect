# popup-video

Remember VH1's *Pop-Up Video*? This is that, for the films on your media server and the games you recorded.

**Trivia bubbles over whatever is playing on your TV.** A local LLM reads up on the film (or the two teams),
writes the bubbles, and a tiny overlay app on an Android TV box shows each one at the right second. No spoilers,
by design.

<!-- PHOTO: a real photo or short GIF of the TV goes here -->

<p align="center"><img src="docs/interstellar.jpg" width="820" alt="A scene from Interstellar with a trivia bubble about how its waves were made"></p>
<p align="center"><sub>Interstellar (2014), with a bubble the pipeline wrote for this scene. Rendered from the film file with the
bubble laid over it. This speech-bubble look and the tagged one further down are two styles being added as options;
the app today draws the plain dark box in the drawings below. Shots from a real TV are on the way.</sub></p>

It started as "wouldn't it be fun if films had those old music-video fact bubbles" and got out of hand over a few
evenings of watching films. It is one person's living-room setup, made public as it is. Expect to tinker.

## What it does

- **Trivia for films.** How a stunt was shot, what the real event was like, who almost got the part. Each bubble
  is pinned to a line of dialogue, so it shows up when it is relevant.
- **Trivia for recorded games**, and a **"Heads-up: big play coming"** a few seconds before the moments you
  would hate to miss. See [Game night](#game-night).
- **"Long take coming up."** Six seconds before a shot that runs a minute or more without a cut. Measured from
  the video itself.
- **Works over any app** that tells Android what it is playing (Plex, Jellyfin, ...). The bubbles are a system
  overlay, not part of a player.
- **Automatic.** Start a film that has no bubbles yet and they get made while you watch; the first ones arrive
  after about five minutes.

<p align="center"><img src="docs/interstellar-2.jpg" width="820" alt="The wormhole scene from Interstellar with a dark trivia bubble that carries a small TRIVIA tag"></p>

<p align="center">
<img src="docs/bubble.png" width="49%" alt="A solid trivia bubble over the black bar of a letterboxed film">
<img src="docs/see-through.png" width="49%" alt="A see-through bubble over a full-height picture">
</p>

Left: over a black letterbox bar the bubble is solid. Right: where it would cover the picture it goes see-through.

<sub>* Not actual frames. The bubbles are drawn to the overlay app's real measurements; the films were drawn by
someone who has only read about them.</sub>

## Game night

For a game you recorded and watch later, the same bubbles do two jobs.

<p align="center">
<img src="docs/game-trivia.png" width="49%" alt="A trivia bubble over a football broadcast">
<img src="docs/big-play.png" width="49%" alt="The big-play heads-up with a frame around the screen">
</p>

- **Trivia** (left). The teams, the rivalry, the stadium, and the people the commentators keep naming. History
  and background only: every source sentence about this season is deleted before the model sees it, so a bubble
  cannot tell you how the game, or the season, turns out.
- **Heads-ups** (right). About 15 seconds before something out of the ordinary, a bubble says "Heads-up: big play
  coming" and a frame blinks around the screen. Look up from your phone. A big play here is a turnover, a long
  bomb, a trick play, a fight, a call everyone will argue about; not the routine score at the end of a long
  drive. It never says what is coming.
- **Team tint.** The frame's yellow leans slightly towards the colour of the team the play is good for. Whether a
  person can be trained to feel that before reading anything is an open experiment (`PLAY_TINT`, 0 = plain yellow).

- **Formation labels** (experimental). While the teams are lined up, two short labels pop up near the middle of
  the screen, each on its team's side of the ball, and fade out by the snap. The offense's says the personnel and
  the set: "11 personnel · 3 WR / Shotgun · trips near side" (11 = one back, one tight end). The defense's says the
  base scheme, the package and the count: "3-4 · nickel / 6 in box · 1 deep". Now and then a normal bubble explains
  a term the first time it comes up, or says what this offense has done so far from the same look. Nothing ever
  says what the play turns out to be. Where public data exists it replaces the picture: the official play-by-play
  for shotgun and no-huddle, depth charts for the base defense, rosters for who is a tight end. The player shows
  the labels from `cues/formations/<game>.json`; the tool that writes that file is not in the repo yet. Finding the
  moment before each snap works with a local vision model; reading the formation still needs a stronger one.

Trivia and heads-ups come from the broadcast's caption track: the model reads what the commentators said. With the automatic
runner on, a game recorded by [Sportarr](https://github.com/Sportarr/Sportarr) gets its bubbles the first time you
play it.

## How it works

<p align="center"><img src="docs/how-it-works.png" width="820" alt="Pipeline diagram"></p>

1. **Subtitles** give the timeline: the film's own text track, or a downloaded one that is checked against the
   timings of the film's image subtitles.
2. **Research:** the LLM gets Wikipedia and a private web search (SearXNG) as tools and collects source text. It
   also reads the dialogue for real things the film mentions (a trick, a ship, a person) and looks those up.
3. **Writing:** about 45 bubbles, each tied to a subtitle line and each with a word-for-word quote from a source.
4. **Checks** throw out a third to a half of them. See below.
5. **Playing:** a small script on the server asks the TV box every second or two what is playing and where
   (`adb`, read-only), and posts the next bubble to the overlay app. The app draws it and goes away again.

Once a cue file exists, the model can go to bed. The file is plain JSON, so you can fix a bubble or write your own:

```json
{"title": "Apollo 13", "match": ["Apollo 13"],
 "cues": [{"t": 708.0, "text": "The weightless scenes were filmed for real, aboard a NASA training jet."}]}
```

## The spoiler checks

A trivia bubble that tells you how the film ends is worse than no bubble. An early version gave away a
character's name half an hour before the film did, inside a perfectly accurate fact about casting. So now three
things stand in the way:

- **Evidence.** A bubble whose quote is not literally in the gathered sources is dropped. So is anything that
  says more than its quote.
- **Review.** A second pass asks, per bubble: which story event is this about, and when has the film finished
  showing it? Too early: the bubble is moved to after that moment, or dropped.
- **What the viewer knows.** For automatic runs, one more pass per bubble, and this is the important one: the
  judge sees the dialogue *up to that second and nothing after it*. Anything in the bubble that the film has not
  made known by then is cut. A character's name is held back until the film has said it.

It errs on the side of dropping, and it is still a model's judgement, not a guarantee. For games the rule is
blunter: every source sentence that mentions the season of the game, or anything later, is deleted before the
model sees it.

## What you need

- An **Android TV box** with network debugging on. Built and tested on one Nvidia Shield.
- A **server** on the same network with Docker (the scripts are Python, standard library only).
- A **local LLM** behind an OpenAI-compatible endpoint with tool calling. Built with a 27B model on a home GPU
  box; smaller models have not been tried. The model is local, but its research goes out to Wikipedia, public
  search engines and other websites.
- For the full pipeline, a **Jellyfin** library (the scripts borrow its ffmpeg and read `movie.nfo`). The player
  itself works with any app; films from streaming services can be added by title.
- Android SDK build tools and a JDK, once, to build the overlay app. No Gradle.

## Quick start

```bash
git clone https://github.com/yourzero/popup-video && cd popup-video
cp .env.example .env && chmod 600 .env        # fill in: TV address, LLM endpoint, Jellyfin, media folder

# 1. the overlay app (once)
cp overlay-app/senders.example.txt overlay-app/senders.txt     # who may post bubbles: your server's address
bash overlay-app/build.sh
adb install -r overlay-app/popup-overlay.apk
adb shell appops set home.popup.overlay SYSTEM_ALERT_WINDOW allow
adb shell am start-foreground-service -n home.popup.overlay/.OverlayService
curl -H 'Content-Type: application/json' http://<tv address>:5001/notify \
     -d '{"message":"The director of this test bubble also did the catering."}'       # a bubble on the TV? good

# 2. the player
mkdir -p cues work state
docker compose up -d
cp examples/apollo-13-1995.json cues/          # a few sample bubbles, to see it work before any LLM is involved

# 3. web search for the research step, then bubbles for a film
(cd searxng && docker compose -p searxng up -d)
bash add_film.sh "/srv/media/movies/Apollo 13 (1995)"

# 4. optional: make them automatically when a film without bubbles starts
docker compose -f docker-compose.auto.yml up -d
```

`docker logs popup-video` shows what it sees and what it posts.

## Making bubbles

```bash
bash add_film.sh "<film folder>"                       # a film in the library, about 5 minutes
bash add_film.sh --title "Heat" 1995                   # a film you watch on a streaming service
bash add_film.sh --focus "how the magic tricks are really done" "<film folder>"    # steer the research
bash add_takes.sh "<film folder>"                      # long takes only (reads the whole video once)
```

A recorded game needs its caption track as an `.srt`. The automatic runner does all of this for games that
Sportarr recorded; by hand:

```bash
python3 gen_sports.py --title "Chicago Bears vs Green Bay Packers" --league NFL --date 2026-12-25 \
        --srt work/game/subs.srt --out work/game           # trivia, then copy work/game/cues.json to cues/
python3 find_plays.py --title "Chicago Bears vs Green Bay Packers" --league NFL \
        --srt work/game/subs.srt --out cues/plays/<same name as the cue file>.json
```

## Settings

Everything is in `.env` (see `.env.example`). The ones you may want to play with:

| Setting | Default | What it does |
|---|---|---|
| `OVER_SHARE` | `0.60` | Share of a bubble over the picture from which it is drawn see-through |
| `PLAY_FLASH` | `2` | How often the frame blinks for a big play (0 = off, up to 20) |
| `PLAY_FLASH_MS` | `800` | How long one blink takes, in ms (350 at the fastest) |
| `PLAY_FLASH_DP` | `9` | How thick the blinking frame is |
| `LINEUP_Y` | `0.36` | Formation labels: how far down the screen they sit (0 = top, 1 = bottom) |
| `LINEUP_DX` | `0.19` | Formation labels: how far left and right of the middle |
| `PLAY_TINT` | `0.1` | How far the frame's yellow moves towards the team colour (0 = plain yellow) |
| `AUTO_PER_DAY` | `8` | Most films the automatic runner makes bubbles for in a day |
| `JELLYFIN_DEVICES` | `shield` | Only Jellyfin sessions on a device with this in its name count as "the TV" |

Bubble size, corner and colours are constants at the top of `popup.py`. A film whose bubbles all come early
or late: add `"offset": -3` (seconds) at the top of its cue file. Cue files are re-read every 30 seconds.

## For player apps

A player that would rather draw the bubbles itself can ask the cue service
(`GET :8765/v1/cues?jellyfinId=<item id>&draws=1&kinds=trivia,take,play,formation,lineup`). The overlay then leaves the
kinds the app asked for to the app and keeps drawing only the others, so nothing shows twice and a kind the app has
not learned yet still appears. The contract is in the docstring of `cue_server.py`.

## Rough edges

- Tested on one TV box, one Jellyfin server, one model. Paths and assumptions from that setup are surely still in
  here.
- The checks cost bubbles: of about 45 written, 20 to 40 survive, and some of the dropped ones were true.
- The link between a fact and the line it is pinned to is the model's choice, and sometimes loose.
- Long takes: a dissolve is not seen as a cut, and a whip pan can look like one.
- Big plays: two runs over the same game agreed on 12 of 18. Apparently even the machine has opinions about
  football. The game side was built during one NFL game and has seen little else; the prompt is written for
  American football.
- Generated trivia can be wrong. Cue files keep the evidence and the rejected bubbles for inspection; do not read
  one before you have seen the film.
- Streaming apps: bubbles can be made for any film by title, but how well each app reports its position is
  untested. TV episodes are not handled. Live TV has no stable timeline.
- The overlay app has no settings screen and plain-HTTP control. Keep it on your home network.

## Related projects

- [Factrack](https://github.com/cmgfender/factrack): the closest neighbour. Sourced film notes pinned to subtitle
  lines, as a subtitle file or in an Apple TV app.
- [TvOverlay](https://github.com/gugutab/TvOverlay): a general notification overlay for Android TV. The first
  version of this used it; the player still falls back to its format if that is what answers on the port.
- And, of course, VH1's *Pop-Up Video*.

## Built with

Written with [Claude Code](https://claude.com/claude-code) over a few days, mostly from the couch: watch a film,
notice what is wrong or missing, say so, watch the fix arrive a few scenes later.

## Licence

MIT. The bubbles themselves are generated from Wikipedia and other public pages; the sample in `examples/` is
there to show the format. The film still at the top belongs to the film's makers and is shown only to illustrate
what the tool does.
