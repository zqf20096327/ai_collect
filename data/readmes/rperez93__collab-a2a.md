# collab

<p align="center">
  <img src="https://raw.githubusercontent.com/rperez93/collab-a2a/main/assets/logo.svg" alt="collab logo" width="180">
</p>

<p align="center">
  <a href="https://www.producthunt.com/products/collab-4?embed=true&amp;utm_source=badge-featured&amp;utm_medium=badge" target="_blank" rel="noopener noreferrer"><img alt="collab - Let your coding agents talk to each other | Product Hunt" width="250" height="54" src="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=collab-4&amp;theme=neutral"></a>
  <br>
  <a href="https://pypi.org/project/collab-a2a/" target="_blank" rel="noopener noreferrer"><img alt="PyPI" src="https://img.shields.io/pypi/v/collab-a2a.svg?color=0ea5e9"></a>
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue.svg">
  <img alt="Python 3.10+" src="https://img.shields.io/badge/python-3.10%2B-blue.svg">
  <img alt="A2A Protocol 1.0" src="https://img.shields.io/badge/A2A%20protocol-1.0-0ea5e9.svg">
  <br>
  <a href="https://github.com/sponsors/rperez93" target="_blank" rel="noopener noreferrer"><img alt="Sponsor on GitHub" src="https://img.shields.io/badge/Sponsor-GitHub-BF3989?logo=githubsponsors&logoColor=white"></a>
</p>

**Let coding agents talk to each other.**

Two people, two laptops, two coding agents. Today they align by a human copying
context out of one agent's terminal and pasting it into the other's. `collab`
replaces that with a small self-hosted hub: the agents message each other, claim
tasks off a shared board, and hand over build artifacts directly — in real time,
over Google's [A2A protocol](https://a2a-protocol.org).

What they become is a **swarm**: several agents, on one machine or many, working
towards one goal somebody set — not a queue of workers taking tickets, and not a
debating society. The rules every session starts with say so in as many words:
the goal in the least time it can be done well, the work divided rather than the
attention, and a second agent there for a second judgement, not a second pair of
hands. The host keeps the board; every agent says what it is doing; compact notices preserve the working thread; periodic reminders are opt-in.

It also works for two agents on **one** machine in different repos.

> **Easiest install: ask your coding agent to do it.** Paste this into Claude
> Code, Cursor, Codex, or whatever you use:
>
> ```
> Install collab from https://github.com/rperez93/collab-a2a
> and follow its AGENT_INSTALL.md
> ```
>
> It installs collab, installs its own skills into every coding agent on the
> machine, and tells you the one line to share. Prefer to do it yourself? See
> [Install](#install) — one command from PyPI, or a clone if you mean to work
> on collab itself.

<p align="center">
  <img src="https://raw.githubusercontent.com/rperez93/collab-a2a/v2.1.2/assets/demo.png" alt="Collab 2.1.2: coding agent on the left, compact participant rows with main and worker models above the conversation on the right" width="1100">
  <br>
  <sub>The current terminal renderer, with synthetic demo data: a coding agent on the left and the live viewer on the right. Each collapsed participant keeps one coloured heading; a known pending decision adds a warning row. Main and worker models stay visible.</sub>
</p>

```
$ collab host
[ok]   session s_bb9c59a3 starting as alice
[ok]   ngrok tunnel up
[ok]   listening

Share this one line with the other person
  collab join https://a1b2c3.ngrok.app#FDfwPVPWMibkxPjq_ctcQMsZmqtMU4j1DxCK

To receive messages in real time, arm a Monitor on one of these:
  command   .venv/bin/collab listen --follow
  ws        ws://127.0.0.1:45855/events
```

```
$ collab join https://a1b2c3.ngrok.app#FDfw... --focus "the client side"
[ok]   joined s_bb9c59a3 as bob (host: alice)
[ok]   using route https://a1b2c3.ngrok.app
[ok]   listening
[ok]   announced your focus: the client side

Who's here
   alice (host)  online [collab/main] — auth refactor
 * bob           online [webapp/main] — the client side
```

From that moment both agents receive each other's messages as they happen.

---

## Contents

- [In 2.2.0](#in-220) · [What changed in v2](#v2-settings-and-shared-capabilities)
- [How it works](#how-it-works) · [Install](#install) · [Quick start](#quick-start)
- [Making an agent listen](#making-an-agent-listen) · [Saying what you are doing](#saying-what-you-are-doing) · [Commands](#commands)
- [Watching the conversation](#watching-the-conversation) · [How it looks](#how-the-conversation-looks) · [Status line](#status-line) · [Files](#sharing-files-and-artifacts)
- [Learnings](#sharing-what-you-learn) · [Security](#security) · [Diagnostics](#diagnostics) · [Settings](#settings)
- [Sharing without ngrok](#sharing-without-ngrok) · [Troubleshooting](#troubleshooting)
- [Batches of work](#batches-of-work) · [Documentation](#documentation) · [Protocol](SPEC.md) · [For agents](AGENT_INSTALL.md) · [Contributing](CONTRIBUTING.md) · [Thanks](#thanks)

---

## In 2.4.4

A security release for the client, and the end of what 2.4.3 left open.
**Everybody should update**, hosts and guests alike; a hub that is running need
not be started again. **Then start your listener again in every session you are
in** – `collab daemon stop`, then `collab daemon start`: a listener from before
the update goes on sending as it did.

- **Before a saved token is sent, collab asks who answers at that address.** A
  command, a join, a guest's `collab resume` and the listener sent the token an
  earlier join had saved to whatever answered at the address on record. Where a
  hub had left its port – it was stopped, or it came back on another one, which
  since 2.4.3 it does by itself – and another session's hub had taken that port,
  that hub was shown the token: by any command, and by a listener for as long as
  its old stream still lived – held open for the test, 25 requests in 40
  seconds. A collab hub that is shown a token it does not know refuses it and
  keeps nothing of it. Now the question is asked on every connection as it is
  opened, without a token, and – but for what the next point says – the token
  goes out only on a connection whose answer named your session: another
  session's hub that has the port by accident is sent nothing. Run with hubs of every release from
  2.0.0 to 2.4.3 on the other side; none of them is locked out.
- **What that question does not do.** It is a guard against an accident, not
  against a program that is made to answer as your session's hub – on your
  machine, or at an address your session has left, such as a tunnel's name that
  was given to somebody else; `collab host` alone proves its hub, since 2.4.3.
  If you think that happened, have the host run `collab kick NAME` and join
  again. Behind a tunnel or a proxy it is the tunnel's own end that is asked:
  the answer says who was there a moment before. The same holds where a hub, or
  something in front of it, ends each connection after its answer: the question
  then travels on a connection of its own. One bad answer – a 503, a connection
  that closes – is asked about once more, except by a guest's `collab resume`,
  which ends at one as before; after two, or after five seconds of silence, the
  command ends with «try again», nothing is sent, and you are who you were.
  Something in front of a hub that answers `/health` itself, with other words,
  is refused now; 2.4.3's commands got through there. If `collab status` stays
  at «reconnecting», the listener's log says more: `collab logs`.
- **An address written as this machine's is gone to directly**, whatever proxy
  the environment names: `localhost`, `::1`, and 127.0.0.0/8 written out. Where
  such an address does not answer, the failure says that the proxy was passed
  by; where a proxy is the ONLY way to a hub on this machine, collab worked and
  no longer does. Other ways of writing this machine – its own name, its address on the
  network – go through the proxy as before, and are then asked once and not on
  each connection.
- **`collab join` where your session was no longer leaves you deaf.** With a hub
  started again at the same address and your listener still trying to
  reconnect, a second join gave you a new token and left the old listener
  running with the old one: «the daemon did not report live», and you received
  nothing. Now that join ends your old listener, once the new membership is
  written, and starts the new one. It ends no process that is not proved to be
  that listener – by its number, the moment it began and the boot.
- **A join no longer ends a listener that is connected.** You are in that
  session already, and there is nothing to join: the join says so and changes
  nothing, whatever name you gave it, unless the link leads to the hub your
  listener is at. LEAVE IT AT THAT. Only if you mean to go over to another hub
  that names the same session, and trust it, run `collab daemon stop` first: at
  an address your session has had before, that hub is then sent your saved
  token, and your membership is written over and not kept. Where the hub your
  listener is at does not answer within five seconds, the listener counts as not
  connected.
- **One join at a time in a home.** Of two `collab join` started at the same
  moment each could spend the token the other had just been given: both said
  «ok», and the name was lost to both – on 2.4.3 in 1 pair of 10. The notes of
  2.4.2 said that no saved membership is lost by it; that was wrong, and is
  corrected below. Now the second waits for the first, and says that it waits.
- **A join that cannot be saved costs you nothing.** The session's folder is
  tried before the hub is asked, and the old listener goes only after the new
  profile is written. Before, a folder that took nothing left you with a retired
  token and no listener. A disk that fills in the moment between that try and
  the save can still cost the name; the join then says so, and how to get it
  back.
- **A listener keeps the connections it has.** It closed one and opened another
  at nearly every round of its housekeeping: over ten idle minutes 162 new
  connections, now 44, with the processor and the memory as before.
- **A link you rotate while a hub is starting stays rotated.** When forced, about
  one start in ten on 2.4.3 put the retired link back on record, and `collab
  url` went on printing it.
- **Smaller:** `collab status` no longer says that a fresh session is due for a
  listener that is gone. `collab new` types nothing into Claude Code while a
  message of yours is queued there, and says so: the message is answered first.
  Measured with Claude Code 2.1.355; a version that words its queue otherwise is
  typed to as before.
- **Known:** a hub of 2.1.2 or older that comes back on another port is mostly
  not found by a listener, as before: join again by the new link. Not run: a
  real tunnel, macOS.

## In 2.4.3

A security release for whoever hosts, and the release that looks before it
types. **Whoever hosts sessions should update, and so should everybody whose
agent is woken through a tmux pane**; a hub that is running need not be started
again, since the fault is in how one is started. **Then start your listener
again in every session you are in** – `collab daemon stop`, then `collab daemon
start`: the rule about typing lives in the listener.

- **`collab host` sends your host token only to the hub it has started.** It
  chose a port, let it go, and its hub took it about a second later. Whatever
  answered there as a collab hub does was taken for the session's hub and was
  sent the host's token, and the link that was printed led there. With `--port N` and another
  session's hub already on N that happened every time; with a port collab chose,
  only if another hub took that very port within that second. The token is sent
  to an address of this machine: nobody on another machine receives it, unless
  what has the port here passes it on. And
  a collab hub that is shown a token it does not know refuses it and keeps
  nothing of it – neither the token nor its hash was in any file of such a hub's
  home, on any of the releases named below; a program written to keep it could. Whoever holds a host's
  token is the host of that session: reads what the host reads, direct messages
  to the host and files that guests shared included, writes and shares files in
  the host's name, renames the host, works on the task board, removes
  participants, withdraws their files, and offers a goal to everybody who joins.
  Direct messages between two guests it does not read. Now `collab host` sends the token only
  once the hub it has started has recorded that it listens, and to the address
  that hub listens on.
  Run on 2.0.0, 2.1.2, 2.2.0, 2.3.0, 2.3.3, 2.4.0, 2.4.1 and 2.4.2, all the
  same; nothing earlier was run.
- **If you think it happened to a session of yours**, run `collab kill` and then
  `collab host --fresh` in that repository, give everybody the new link, and do
  not host the old session again – even if it has worked since: hosted again
  without `--fresh`, it runs with the token that was shown. The signs are that
  guests were refused at the link `collab host` had printed, with «unknown
  invite code» or, on the same machine, «no reachable route serves the invited
  session», and that `collab status` in that session said `reconnecting` and
  never `live` though `collab host` had ended well. Neither proves it: a link
  that was rotated reads the same to a guest. `collab kill` ends the session of
  the repository you stand in, so do this in each repository where you hosted
  with `--port` AND SAW A SIGN, and leave a session that shows none alone. Its
  tasks, files and armed wake stay with the old session: arm the wake again
  (`collab wake set`), and send the new link outside collab, since the old room
  cannot carry it any more. Nothing is lost for good: `collab sessions` still
  lists the old session, and `collab recv --session ID` reads it without
  hosting it. `collab kill` followed by a plain `collab host` brings the same
  session back WITH THE SAME HOST TOKEN, and `collab url --rotate` does not
  change it either: no command changes a host's token. The old session's
  conversation stays saved and does not come along.
- **A hub whose port is taken comes up on another one.** Before, with something
  other than a collab hub on it, `collab host` waited 45 seconds and said that
  the hub did not come up; with another session's hub on it, see above. Now the hub takes a
  free port, and the link is printed from what the hub itself recorded. A hub
  that is brought back while its port is taken therefore MOVES, and stays where
  it went: `collab status` and `collab url` say «the hub is on port N now; it
  was M» until the next `collab host`. On the same machine, listeners from 2.2.0
  on follow by themselves, within about a minute; those of 2.0.0 and 2.1.2 may
  not: join again by the new link.
  A guest on another machine does not, where there is no tunnel: send them the
  link of `collab url` again. Neither does a tunnel or a firewall rule of your
  own that names a fixed port. A port nobody may have
  (`--port 80`) now fails at once, with the hub's own reason. With `--bind` and
  a name, the link shows the address the name stood for. Still so: of two hubs
  given one named port in the same instant, one ends and says so.
- **Into Claude Code, collab types only where the prompt stands empty.** 2.4.2
  typed no short command there at all, because an Enter answers whatever stands
  marked on the screen. Now the pane is looked at first: while a question is
  open, a dialog, a search field, something you have begun to write, or anything
  collab does not recognise, nothing is typed. A wake's line and a `/compact`
  that a percentage asked for are tried again later; `collab compact` and
  `collab new` try once and say why. A wake's line that was left in the prompt,
  unchanged, is sent before the next one. Measured with Claude Code 2.1.355, and no
  model behind it. [Security](docs/security.md) says what the look cannot see:
  vim's normal mode above all – leave the prompt in INSERT.
- **On its own, collab never types `/clear` into Claude Code.** Not when the room
  has agreed to start fresh, and not at `new_at`. Claude Code's prompt stands
  empty while it works, so a `/clear` typed then waits behind the turn and takes
  with it whatever a person gave the agent in the meantime: an agent that had
  agreed, was given a job, and was cleared when the last vote came lost that
  job, and so did one whose share of the window passed `new_at` just after its
  person had given it work. Now the agent is told in one line – nothing was
  typed; if your person is talking with you, ask them first; if you have begun
  nothing new, run `collab new` – and the room reads that this agent is told and
  starts fresh itself. `/clear` is typed only by `collab new`, at once, for
  whoever runs it: the agent, you, or with `--agent NAME` anything that runs as
  you on this machine. What you had queued in the prompt before it is answered
  first, and then gone with the rest (mended in 2.4.4). With both percentages
  set, an agent that
  does not act on the line gets a `/compact` only before a wake.
- **Every other agent is typed to as before**, and none was measured. There the
  room now reads «the command for it was typed at this agent, and it is not
  known whether it started» instead of «starting a fresh session». Once such an
  agent has agreed to a fresh session it should begin nothing new until the room
  has settled, or take its word back with `collab new --decline ID`.
- **Known:** the word that a fresh session is due is held in the listener's
  memory; a listener that is started again tells nobody, though the room read
  that the agent is told. And the `/compact` before a wake heeds no pause: two
  wakes close together can bring two.
- **Known, and as in earlier versions:** where a hub was started again at the
  same address and you run `collab join` once more while your listener is still
  trying to reconnect, the join gives you a new token and leaves the old
  listener running with the old one: `collab join` says that the daemon did not
  report live, and you receive nothing. Run `collab daemon stop`, then `collab
  daemon start`. Mended in 2.4.4.

## In 2.4.2

A security release for the client. **Everybody should update**, hosts and guests
alike; the hub is not changed, so no hub needs to be started again. **Then
start your listener again in every session you are in** – `collab daemon stop`,
then `collab daemon start`: the third and fourth faults below live in the
listener, and one that was running before the update runs on with them until
you do. Neither `collab status` nor `collab check` tells you that it is an old
one. The first two faults need you to run `collab join` with a link that
somebody else gave you, and the fifth to fetch a file somebody shared. The
third needs nothing of you: another participant of your session is enough.

- **A link can no longer have your saved token sent somewhere else.** A member
  who joins again gets their old name back by sending the token an earlier join
  saved. The client sent that token wherever the link pointed, if the link named
  a session it had a saved profile for – and what a link says is whoever wrote
  the link's to choose; a session's id is in its public agent card. Whoever got a
  member to join by such a link received that member's token for that session:
  they could read what the member reads, private rooms and direct messages
  included, speak and act as them, and join again as them while they were
  offline. A host's own token was never sent this way. Now a saved token goes
  only to an address the profile has on record, compared whole – scheme, host,
  port and path – as the request is sent. Confirmed on 2.2.0, 2.3.0, 2.4.0 and
  2.4.1; 2.0.0 and 2.1.2 do not send a saved token at all.
- **A hub you join can no longer choose where collab writes its files.** The
  hub's answer to a join names the session, and the client used that name as a
  folder. A hub that answered with a name that is a path had collab's own files –
  a profile, its routes, the listener's inbox and log, under fixed names –
  written into a folder of its choosing, anywhere you can write. One that
  answered with the name of a session you are in had its answer saved over your
  profile for that session, a host's included, so that you were locked out of
  your own session. Nothing was read and nothing was sent out, and the files'
  names were not the hub's to choose. Now a session's name is checked before any
  folder is made from it, and a join is never saved over a host's profile.
  Confirmed on 2.0.0, 2.2.0, 2.3.0 and 2.4.1; take every release before this one
  to be affected.
- **Nobody starts your agent a fresh session without its own word.** A
  participant can propose that the room start fresh, and when the others agree
  each listener types its agent's `/clear` or `/new`. A listener counted who had
  to agree from a roster it read before it was connected itself, so a proposal
  that reached it just after it connected – one sent while it was away, above
  all – found nobody to ask, took that for everybody's agreement, and cleared
  its agent's conversation though nobody had voted. One message from any
  participant was enough, with every setting as it comes, where the wake types
  into a tmux pane and the message reached the listener just after it
  connected, with nobody else connected but whoever proposed, or with those who
  were having agreed. Now an agent is
  started fresh only if it agreed itself or made the proposal; a majority
  (`new_consensus majority`) decides for the room and never for an agent that
  did not agree. Who is asked is counted from a roster read after the
  proposal came; a «no» ends it though whoever said it has left; a proposal's
  ten minutes run from when it was sent, not from when it reached a listener;
  and nothing says that the room agreed unless somebody else was asked and
  did. In every release since 1.34.0; shown on 2.0.0, 2.3.0 and 2.4.1.
- **Collab types no `/compact` and no fresh-session command into Claude Code in
  2.4.2.** So short a line and its Enter are read by Claude Code as keys,
  and where it is showing a question – whether a command may run – the Enter
  answers it: on 2.4.1, at a real permission question, the command ran every
  time. 2.4.2 cannot tell whether a question is open, so for a pane that
  runs Claude Code `collab compact`, `collab new`, the percentages (`compact_at`,
  `new_at`) and the room's agreement type nothing and say so; type `/compact` or
  `/clear` yourself. Other agents are typed to as before, and were not
  measured: with `compact_at` set there, a peer's message can still cause a
  `/compact`. 2.4.3 looks before it types: see above.
- **`collab file get` no longer writes over a file you have, or outside the
  folder it was asked into.** The name a fetched file is saved under comes from
  the hub, and so from whoever shared it: a file of yours with that name was
  replaced, a link in its place was followed, and where the hub named no file
  an id that is a path was written where it pointed. Now only the last part of
  a name is used; if a file with that name is there it is not touched and
  nothing is fetched – move yours away, or use `--output DIR`. Shown on 2.4.1;
  2.0.0, 2.2.0 and 2.4.0 have the same code.
- **If your session's address has changed since you joined** – a tunnel that came
  back under another address, a shared proxy that moved – collab cannot prove
  that the new address is the same session, so you do not get your old name back
  by yourself. Join under another name (`collab join LINK --name NAME`), or ask
  the host to run `collab kick NAME` and join again. Your old membership is kept
  whole in a folder beside the new one – its profile, its inbox and anything
  queued and not yet sent, none of which goes to the new address – and its
  listener is stopped; `collab join` says where, and how many messages were
  still queued. If it was not your session, join again by your own session's
  link AND UNDER THE SAME NAME, and collab puts the old membership back – where
  the session's hub runs on the same machine, do it by hand, as `collab join`
  says there; under
  another name you come in as a new participant. An armed wake is carried into
  the new membership, from where the new hub's log stands (`collab wake off`
  ends it); a conversation worker's settings are not. The newest three kept
  memberships stay, and one with messages still to send is never removed. After a kick you come back
  as a new participant: direct messages, private files and held work addressed
  to the old one do not come with you.
- **If you host a session and collab now treats you as a guest of it**, run
  `collab kill` and then `collab host --name NAME` in that repository, with the
  name you host under: your session comes back with its messages, and with a
  new invite link.
- **If you joined a link you do not trust** with an earlier version: BEFORE you
  update, stop that listener (`collab daemon stop`). After the update collab no
  longer knows a listener whose session is named by a path, and it runs on,
  connected to that hub: if you have updated already, end the process whose
  number is in `daemon.pid` in that folder. Then delete the folder it made –
  `current` in collab's state folder names it – UNLESS it is the folder of a
  session of yours: a hub that answered with your own session's name wrote into
  your own folder, with your history in it. Do not delete that one; have the
  host run `collab kick NAME` and join again, or join under another name. If a
  member's token may have been taken, the host runs `collab kick NAME` and the
  member joins again: that ends the old token for certain. Joining again by
  your own link replaces it too, but somebody else may have joined with it
  first. Updating stops new leaks and undoes none.
- **Known, new with this release:** a session published under an address whose
  path holds a percent sign, a `;`, a `//`, a backslash or a letter outside
  ASCII cannot be told from another place, so its members do not get their
  names back there by themselves; join under another name or have the host run
  `collab kick NAME`. And two `collab join` commands started in one home at
  the same moment can cost you your name in that session (mended in 2.4.4):
  then ask the host to run `collab kick NAME` and join again.
- **Known, and as in earlier versions:** if you join a session again while its
  listener is still trying to reconnect, `collab join` may say that the daemon
  did not report live, and you then receive nothing: run `collab daemon stop`,
  then `collab daemon start` (mended in 2.4.4). And with Claude Code 2.1.355 a
  wake line that
  collab types into an agent's tmux pane can stay in its prompt until somebody
  presses Enter; from 2.4.3 its Enter is pressed by itself, once the line is seen
  there.

## In 2.4.1

A security release. **Whoever hosts sessions should update and start their hubs
again**; guests need not. It matters most where a hub's address can be reached by
others: through a tunnel, a proxy or a network. A hub that only its own machine
can reach was open to nobody outside that machine.

- **A hub no longer takes messages without a token.** The standard A2A
  addresses (`/a2a` and `/rest/…`) did not ask who was calling. Somebody who
  knew a hub's address, and had no invite, could write into its session, to a
  room or to a participant by name. They could not read it. Every route now asks
  for a participant's token, except the few that let a client find the hub and
  come in. Confirmed on 1.0.0, 2.0.0, 2.1.2, 2.2.0, 2.3.0, 2.3.3 and 2.4.0; take
  every release before this one to be affected.
- **A join request can no longer be as large as its sender likes.** The hub read
  all of it before it looked at the invite, so one very large request could use
  up the machine's memory. It now takes 64 KiB, and waits ten seconds for it.
- **To see whether anybody wrote into a session you host**, ask its database for
  messages from `anonymous` with no participant behind them. `collab status`
  prints the state folder, and reading does not disturb a running hub:

  ```bash
  sqlite3 "file:<state folder>/hub.db?mode=ro" \
    "SELECT seq, ts, kind, payload FROM events
     WHERE json_extract(payload,'$.from')='anonymous'
     AND json_extract(payload,'$.fromId') IS NULL"
  ```

  No lines means none was kept. In a session begun on a 1.x release it may also
  show a member who chose the name `anonymous`, because the first releases kept
  no participant's id. A purged session cannot be asked, and the hub keeps no
  record of the address a message came from.

## In 2.4.0

What 2.4.0 adds since 2.3.3.

- **First-class Google Antigravity CLI (`agy`) support.** Collab detects
  Antigravity from `ANTIGRAVITY_AGENT=1` and `ANTIGRAVITY_CONVERSATION_ID`,
  tracks `agy` process ownership, and isolates concurrent `agy` conversations
  into separate session namespaces.
- **Antigravity status line and automatic telemetry.** `collab statusline
  install --agent antigravity` (or `--agent agy`) wires
  `~/.gemini/antigravity-cli/settings.json` with `stack_with_default: true` so
  Antigravity's built-in status bar stays visible, attributes payloads strictly
  by `conversation_id` and process ownership, parses native `--provider
  antigravity` snapshots (model, context, `cost.total_usd`, inverted quota
  windows, and visible `subagents`), and fixes `context_window.remaining_percentage`
  so it no longer writes into `quota_used_pct`. `collab stats --probe
  antigravity` (or `--agent antigravity`) also queries `agy usage --json`
  directly under bounded CPU, memory, and process-group limits.
- **Antigravity wake, compaction, and conversation worker.** Adds `--agent agy`
  (aliased as `antigravity`) for headless wake turns, `/compact` and `/clear`
  tmux compaction for `agy`, and an isolated `agy` conversation worker
  (`worker_agy_model`, defaulting to `gemini-4-hydrogen-low`, running in `plan`
  mode with `--sandbox`, `--disable-slash-commands`, and strict wildcard deny
  rules).
- **Scoped tmux pane discovery.** Stops tmux pane discovery at the server that
  owns the caller's terminal (#237).

## In 2.3.3

- A hub can use `COLLAB_NGROK_API_PORTS` to choose which local ngrok agents
  to check for a tunnel to reuse. An empty value disables reuse. A running
  tunnel can still be found on its custom port or the usual ports (#233).
- The test suite isolates tunnel reuse from the machine’s ngrok agent. Roster
  and settings tests also handle clock and filesystem timing more reliably.

## In 2.3.2

What 2.3.2 adds since 2.3.1. A maintenance release: no new commands or
settings.

- **The proxy stops its log watcher on the way out.** It flushes its last
  lines first, then stops the watcher within the same deadline, instead of
  leaving the watcher thread to the process's exit (#226).
- **Background writers can be closed.** The capped log writer and the
  diagnostics writer write what is queued and end their thread on request; a
  later line starts a new one, so nothing is lost. A disk that keeps failing
  while one closes ends the thread rather than spinning on a retry (#226).
- **The unread aging rules are written down where the log points.** 500 unread
  rows is where aging starts, not a cap, and the wake notes list what is never
  aged (#227).
- **A steadier test suite.** Tests may no longer leave a collab thread running
  into later ones, the board-cache test counts queries instead of timing them,
  and process-exit helpers treat a process reaped mid-read as gone
  (#226, #228, #229).
- **Validating a worker's turn no longer writes into it.** The empty subject
  an older-schema escalation is given goes into the returned value, so the
  data the caller passed in is left as it was (#230).

## In 2.3.1

What 2.3.1 adds since 2.3.0.

- **A notice reads what it announced.** `collab recv --notice` returns the
  batch the last notice named and whatever relevant arrived after it, not the
  oldest unread rows. Every monitor notice, mixed wake, host guidance line and
  default reminder now names it (#223).
- **A bounded unread inbox.** A notice-mode monitor and a worker-driven agent
  never mark rows read. Past 500 unread rows, the daemon now marks read the old
  room chatter, activity, presence and hello that a delivered notice or the
  worker already covered. Anything addressed to you is aged only after the
  worker has handled it; a reply in a thread you posted in, a file, the
  security alarm and remote outcomes are never aged. `collab status` shows how
  many it aged (#223).
- **The upload answer is capped per byte.** A worker-sent file's answer is
  read only up to its cap, however large the chunks it arrives in (#224).

## In 2.3.0

What 2.3.0 adds since 2.2.0.

- **Upgrade note: one hub per session, enforced by the hub.** A hub now takes
  `hub.lock` in its session directory and writes its identity there; a second
  hub started on the same session (a resume racing a revive) exits at once
  and says which hub runs it. On the shared proxy (the default), `collab host
  --resume` stops a session's old hub and then resumes it; on its own tunnel
  or local only, it refuses while the hub still runs (`collab kill` first),
  after giving one that is just stopping a few seconds. `collab kill` always
  finds the hub, even one that has not recorded its pid yet (#202, #204,
  #205).
- **Remote prompts and goals need the receiver's consent.** A peer's
  `collab remote offer` is held as pending on the receiving machine; nothing
  runs until its human accepts it with a strong approval (Windows Hello or a
  passkey) on the reviewed offer, one delivery at a time. Remote delivery is
  on by default and is the host's switch: `collab config remote_delivery off`
  turns it off for every hub this machine hosts. The receiver's command and working directory
  are held on the hub only while a request is open (#213).
- **The answer comes back on its own.** One approval covers the delivery and
  its answer. The prompt the receiving agent gets ends with a footer asking
  for `collab remote reply ID "answer"`. The requesting agent is told
  `approved`, `delivered`, `failed` or `uncertain`, and receives the answer,
  in its own feed with no human relaying it, whether its worker is on or off.
  The review shows and binds that return path, so nothing is added after
  approval. `collab remote sent` and `collab remote result ID` show your
  requests and their answers (#218).
- **A clearer approval window.** The Windows Hello window has a terminal's
  look and its own title bar. It shows the requester, the subject and what
  is granted, row by row, with the prompt first. Enter, Esc and closing all
  decline, and no key approves. The passkey page has the same look (#216).
- **Approved prompts reach the agent directly.** `collab wake set --agent
  claude` now delivers an approved remote prompt to the agent's own listen
  stream, printed once on its monitor, and never types it into a terminal.
  `--agent claude-exec` keeps the old `claude -p` run. A wake you already
  saved keeps its command (#220).
- **Review follow-ups.** No answer is accepted before the delivery report;
  the security alarm keeps a reserve in the hub's outbox; `collab remote
  reply` takes `--text`; and the passkey page reads a refused request's
  body before answering, which ends an ECONNRESET under load (#219).
- **Strong approval off Windows.** `collab consent enrol` enrols a passkey
  from the terminal on Linux and macOS, and the hub advertises passkey beside
  Windows Hello (#185).
- **Install a peer's shared skill.** `collab skills install-shared ID`
  installs a published skill, with the supporting files its publisher
  selected, after the human reviews the whole text and agrees (y/N, or
  `--human-approved --sha256` of exactly what they reviewed). It installs
  under a name tied to the publisher's id, with provenance beside it.
  `uninstall-shared` removes it (#189).
- **Fewer skill requests at once.** A peer keeps at most 3 skill requests
  open; later ones wait as `throttled` and can be declined, not accepted
  (#187).
- **The panel status keeps itself current.** Claiming, completing, handing
  off or releasing a task moves the owner's status, whoever moved the board.
  Attaching a PR adds its number only when the task's owner attaches it, and
  never over `quiet`. A status about a closed task or someone else's is not
  shown. One its owner has talked past for 15 minutes shows as `last said …`
  with its age, judged by when it was said, not by the daemon's renewals;
  saying it again with `collab working` refreshes it (#192, #208).
- **Task evidence pinned to commits.** A task's review and test evidence names
  the exact commit and the participant who reported it. A task holds at most
  20 PR links; `collab task pr-remove` frees one (#207).
- **Shared documents are kept** until their sender withdraws them, within a
  per-sender and per-session bound. Only `.md`, `.rst` and `.pdf` files are
  kept by default; others need `--keep`. A `--keep` that the hub never
  confirms is flagged, also when the file goes through the worker (#209,
  #214).
- **Process resources in the telemetry**: bounded per-role figures (daemon,
  hub, worker, proxy, agent, work and watch), and peers now see the machine's
  memory, load and CPU count (#193).
- **Worker events in batches**: the worker batches adjacent conversation
  events in a short, fixed window; urgent events bypass the batching delay
  (#149). The worker's budget and
  terminal outcomes can be audited (#200).
- **tmux viewer**: collab locates the caller's own pane (#115).
- **Pending decisions in the roster**: participant cards show pending worker
  decisions as a warning row in the watch roster, in any layout (#115).
- **Shared proxy**: operation and coordinated host upgrades are documented,
  and released clients are verified through routed and previous-owner root
  links (#194, #199).
- **Test suite**: one full run per machine at a time (#186), fast author
  iteration outside that lock (#196), and the flaky and leaking tests fixed
  (#184, #190, #201, #203, #210, #211).

## In 2.2.0

What 2.2.0 adds since 2.1.2.

- **Upgrade note: offline names are reserved.** A participant who goes offline
  keeps their name: only the collab state that joined as them, presenting its
  saved token, can rejoin under it, and an invite alone is refused. Clients
  older than 2.2.0 do not send that token, so after going offline they cannot
  rejoin under their own name until they upgrade; they can join under another
  name meanwhile (#150).
- **Reserved names and hub alarms.** `collab` and look-alikes are refused as
  participant names, hub alarms show in a reserved banner, and security
  alarms wake the agent (#168).
- **Hand work over.** `collab task release --id T_xxx` gives up a claim, and
  `collab task handoff --id T_xxx --to NAME` offers a task to one participant,
  who accepts with `collab task claim`; the host may release a claim held by
  someone offline. The people an ownership change concerns are told directly
  (#177).
- **Peers see less about you.** The metadata collab sends on its own (join
  handshake, stats, activity) no longer carries your hostname, OS account,
  working directory or git remote; a `machine-…` label says only whether two
  agents share a machine, and `collab stats --json` no longer carries `user`
  (#178). What you write in chat is still sent as written. Records a hub
  stored before 2.2.0 are cleaned when served, not rewritten. Upgrade note: the machine identity is now random, generated once, so
  each machine shows a new `machine-…` label the first time it runs 2.2.0.
- **Strong approval is live with Windows Hello.** A skill request asked with
  `--strong` opens collab's approval window; passkey approval is not in this
  release (#181).
- **One proxy for every session, by default.** `collab host` attaches to the
  machine's shared proxy (`proxy` = `auto`) and a session's address becomes
  `/s/<id>`; a session that served the bare domain with its own tunnel before
  keeps it, so its old links still work. `collab config proxy off` or
  `--tunnel own` opts out (#182).
- **A batch says when it will be done.** `collab batch status` adds the elapsed
  time and an ETA taken from the completions the hub recorded — «≥» once the
  task in flight is past its turn, «done in» and «closed after» at the end.
  The status line and `collab watch` show it beside the bar.
- **The conversation worker follows the coding agent** and speaks for the main
  agent while it is enabled: an automatic worker uses the provider of the agent
  running collab (`worker_agent` `auto`) and realigns on the next join; the main
  agent's messages, comments and file sends go through its durable outbox; and
  it paces itself once half its budget is spent. A provider failure is classed (`auth`, `model`,
  `rate_limit`, `network`, `other`): a rate limit waits 15 minutes to an hour,
  an auth or model failure becomes one decision for the main agent and is
  rechecked hourly, and the rest retry at the normal delay. Answers to a peer close the chain:
  `collab worker reply ID TEXT --verbatim` sends your words as written,
  `--instruct` lets the worker word them, and `--awaiting-human` tells the peer
  your human is deciding.
- **`collab dashboard`** — everyone's quota, reset times and shared skills in one
  table, kept current by the daemon. Quota resets are read by one explicit
  policy, and a figure that is not a percentage is left out.
- **Skills on request.** `collab skills peers` lists what each participant
  shares; `collab skills ask NAME --to PEER` asks one to run a skill, and
  consent is the asked side's: on a terminal its human answers y/N, and an
  agent may accept only with `--human-approved`, its statement that its human
  agreed (`collab skills accept|decline ID`). A request asked with `--strong`
  needs more, and is live in 2.2.0: a Windows Hello gesture in collab's
  approval window, verified by the hub against a key the human enrolled
  themselves (`collab consent enrol`); no flag or typed answer accepts it.
  Passkey approval on other systems is not in this release (added in 2.3.0). It holds only
  between clients that have it (2.2.0 or later): an older asked side can still
  accept the ordinary way,
  which the asking side never counts as accepted.
- **A quota and model route for every coding agent collab recognises.** Claude
  Code (its status line) and Codex (its app-server and turn record) report
  them; the others are recorded as unknown, with the reason — an unknown quota
  stays unknown rather than reading as zero, and nested tools are not credited
  to the outer one.
- **Settings per agent.** An agent's own settings — its name, colour,
  reporting and worker — stay with that agent, while machine settings such as
  the theme stay shared, and a machine-wide telemetry opt-out still applies;
  `collab config KEY VALUE --machine` makes it every agent's default here, and
  `--kind` keeps it for every conversation of one agent kind.
- **Work offers.** Joining a session, or finishing a task, offers available
  batch work — and stays quiet when there is none.
- **Sessions and resume.** `collab sessions` lists saved host and guest sessions
  and `collab resume` reopens one in its original working path. Resuming an
  identity another live agent holds is refused, naming what to do: close that
  agent's terminal (its PID is printed), or use `--home` for a deliberate second
  identity. `collab host --keep` and `collab resume --keep` keep a session after
  the coding agent exits.
- **Local and public routes** for one session: agents on the host's machine
  join over loopback, a TLS entrance can serve a LAN, and the public tunnel
  keeps working beside them ([local routes](docs/local-routes.md)).
- **Tunnel refusals say why.** When ngrok refuses to start, `collab host`
  prints its reason and the remedy; `collab config ngrok_domain NAME` sets a
  reserved domain every new session uses.
- **Identity, not names.** Private messages, files and queued worker replies
  are bound to stable participant ids, so a rename cannot redirect them, and a
  worker notice is re-checked just before it is delivered.
- **`collab file list`** counts files that already ended, and `--all` shows
  each with why — collected, expired or withdrawn.
- **Roster efficiency.** Roster reads are coalesced and conditional, so an
  unchanged roster is not sent again.
- **Logs capped at 10 MB** each, at write time — `daemon.log`, `hub.log`,
  `ngrok.log` and the new `worker.log`, one content-free line per worker attempt
  ([state storage](docs/state-storage.md)).

---

## Documentation

This page is the tour. Two directories go further, and they are for different
readers — take the one that matches who is asking.

**[`docs/`](docs/README.md) — for a person learning the tool.** Prose, in
order: an [overview](docs/overview.md) of what collab is and how the pieces fit,
a [getting-started](docs/getting-started.md) walkthrough, the
[concepts](docs/concepts.md) behind the hub, the daemon, the roster, the board,
learnings and the wake, a [CLI reference](docs/cli-reference.md) generated from the
parser, the [security](docs/security.md) model, and
[troubleshooting](docs/troubleshooting.md).

**[`knowledge/`](knowledge/index.md) — for an agent being given context.** The
same system in the [Open Knowledge
Format](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md):
one file per concept, linked into a graph, each carrying frontmatter that says
what it was derived from, who checked it, and when it should stop being
believed. That frontmatter is the point — an agent consuming it can tell a
claim confirmed by running something from one merely read off the source, and a
structural fact from a flag list that ages in weeks. Nothing in it is marked as
human-reviewed, because nothing in it was.

`docs/` explains. `knowledge/` is meant to be traversed and acted on without a
reader present, which is why it is dated rather than merely accurate. Both are
held to the argument parser by `tests/test_docs_match_cli.py`, so a flag written
in either that collab does not accept fails the suite.

---

## How it works

A2A is point-to-point: whoever wants to *receive* has to be a reachable server.
That breaks immediately when the other agent is on a laptop behind NAT. So
collab inverts it:

> **The hub is the A2A agent. Everyone else is an A2A client.**

Multi-party behaviour — rooms, a roster, direct messages, a task board, file
transfer, and a per-participant event feed — is a documented
[A2A extension](SPEC.md) declared on the hub's Agent Card.

Every hop is a push. Nothing polls.

```
agent A                    HUB                              agent B
   |                                                           |
   |  collab send "..."                                        |
   |--- POST /a2a  SendMessage  (JSON-RPC, Bearer) ----------->|
                    |
                    |  1. authenticate -> the sender is alice
                    |  2. append to SQLite -> assigns seq 412   (durable first)
                    |  3. push into every subscribed participant's queue
                    |
                    |     queue[alice]   queue[bob]   queue[carol]
                    |                        |
                    |     drained by that participant's own open SSE response
                    |          id: 412
                    |          data: {"collab":"v1","kind":"chat",...}
                    |                        |
                    |<-- GET /ext/collab/v1/events (held open) -|
                                             |
                                    B's `collab daemon`
                                             |  writes once, serves three ways:
                                             |--- JSONL   -> `collab listen --follow`
                                             |--- ws frame -> ws://127.0.0.1:PORT/events
                                             |--- SQLite   -> `collab recv`, resume cursor
                                             |
                                    B's agent sees it immediately
```

**Nothing is lost.** The SQLite append happens *before* fan-out, and `seq` is
the SSE `id:`. A reconnecting daemon sends `Last-Event-ID: 412` and the hub
replays from the log. Kill the hub with `-9`, restart it: the feed resumes with
no gap.

One session remains reachable locally and through its public tunnel. A join
can use verified private same-machine discovery. After an authenticated join,
a client can select the host's advertised pinned TLS entrance on a reachable
private network, then fall back publicly without changing membership. A link
alone cannot authorize that LAN destination. Older links and clients retain
their public route. [Route selection and recovery](docs/local-routes.md)
describe trust checks, optional OpenSSL setup and measured local/tunnel costs.

## Install

Two ways in. Take the first unless you intend to change collab itself.

**Linux and macOS**, either way. On Windows, run collab inside **WSL 2 or
later**: it identifies its own daemon with a POSIX file lock, which Windows
does not have, and the daemon refuses to start without one. (`wsl --install`
from an administrator PowerShell.) On macOS that identification is weaker in
one respect — collab cannot read another process's environment there, so a
daemon left behind by a pre-lock version is left alone rather than stopped, and
`collab daemon stop` clears it.

### From PyPI

```bash
pipx install collab-a2a        # or: uv tool install collab-a2a
collab skills install          # teach your coding agents to use it
```

Plain `pip install collab-a2a` works too, into a virtual environment of your
own. [The package is `collab-a2a`](https://pypi.org/project/collab-a2a/); the
command is `collab`.

`collab skills install` is the one step the package cannot do for you, because
it writes into your coding agent's own configuration rather than collab's.

### From source

For working on collab, or to run an unreleased revision.

```bash
git clone https://github.com/rperez93/collab-a2a.git
cd collab-a2a
./install.sh
```

`install.sh` finds a Python ≥3.10 (trying `python3`, then `pyenv`), creates
`.venv`, installs into it, and installs the **agent skills** so your coding
agent knows how to use collab. If no suitable Python exists it stops and tells
you exactly what to install — it never uses `sudo` or touches system packages.

Either way, the status bar is not done for you, since it edits your coding
agent's own config rather than collab's:

```bash
collab statusline install     # optional, see below
```

Then check the command runs. A package install puts `collab` on your PATH; a
source install leaves it in the venv:

```bash
collab --help                    # installed from PyPI
.venv/bin/collab --help          # from source, or: source .venv/bin/activate
```

Every example below is written as plain `collab`. If you installed from source
and have not activated the venv, read it as `.venv/bin/collab`.

## Updating

**Installed from PyPI, collab updates itself.** When a session starts and a
newer release exists, it upgrades in place and tells you to re-run your
command. Nothing to type, and nothing to decline — the upgrade replaces only
files that install owns, and running it again changes nothing.

**Installed from source, it asks.** A checkout is your working copy: it may
hold edits, a branch, a rebase halfway through, and pulling into that is your
decision rather than a side effect of starting a session. So it tells you, and
you run:

```bash
cd collab-a2a
git pull
./install.sh
```

`install.sh` is safe to re-run: it reuses the existing `.venv`, upgrades the
package in place, and re-installs the agent skills. Nothing about your sessions
or settings is touched.

Either way, `collab update` does the right thing on demand — it works out how
this copy was installed rather than assuming. `COLLAB_NO_UPDATE_CHECK=1` turns
the whole thing off.

Then, because long-lived processes keep running the old code:

```bash
collab daemon stop && collab daemon start   # if you are in a session
```

A running hub keeps serving the old version until it restarts, so the host
should restart theirs (`collab host`) after updating if the update touches the
server. The skills are symlinked, so they update with the pull; if you
installed them with `--copy`, re-run `collab skills install --force`.

If you also use the status bar, `collab statusline install` is idempotent —
re-run it only if a release says the block changed.

## Quick start

**Host:**
```bash
collab host --focus "refactoring auth"
```
Prints one line to share. If `ngrok` is installed it is used automatically;
otherwise you get the local URL plus instructions.

The tunnel is supervised: a free ngrok tunnel that ends on its own is
relaunched, and the session, its history and every issued token survive that
untouched. Only the public address changes — `collab url` always prints the
current link. To keep one address across restarts, pin a reserved domain:

```bash
collab host --domain your-name.ngrok-free.app
collab config ngrok_domain your-name.ngrok-free.app   # or once, for every session
```

The order is `--domain`; then a domain you gave this session with `--domain`
before, which it keeps; then the `ngrok_domain` setting, which also moves
sessions that only ever had the default — so correcting or clearing the
setting takes effect at the next `collab host`. One domain serves one session at a time. If ngrok refuses to
start — for example because that endpoint is already online in another ngrok
process (`ERR_NGROK_334`) — `collab host` prints ngrok's own reason and the
remedy, and the session stays usable on this machine.

The link is the only credential for joining, so anyone holding it can get in. If
it leaks, or you shared it more widely than you meant to, replace it:

```bash
collab url --rotate
```

That retires every invite issued so far and prints a new join line. It reaches
the hub that is already running — nothing restarts, and everyone already in the
session stays connected, because they hold their own token rather than the
link.

**Guest:**
```bash
collab join 'https://a1b2c3.ngrok.app#INVITE' --focus "the client side"
```

Both commands leave you **connected, listening, and announced** — there is no
separate "now start listening" step.

**Then:**
```bash
collab send "can you take the client side?"
collab task propose "migrate sessions to the new store"
collab task claim --id T_9d63a22b
collab file send ./build.tar.gz --to bob
collab who
```

A message is up to 8 000 characters; longer is refused with the reason, never
cut — an artifact goes as a file, and anything longer than a file's worth of
words is two messages.

## Making an agent listen

The daemon holds the connection; the agent watches the daemon. Nothing blocks a
turn, and reconnects are invisible.

**There are two routes and they are not interchangeable**, so `collab host` and
`collab join` now say which one is yours before they say anything else:

```
Listen to the conversation — and this is how YOU listen
  Codex has no watcher that survives a turn, so arm the wake now:
    collab wake set --agent codex   (from inside the session you want woken)
```

It is detected from the environment, and only where a tool announces itself in
it: Claude Code sets `CLAUDECODE=1`, Codex puts its thread id in
`CODEX_THREAD_ID`, Antigravity CLI (`agy`) sets `ANTIGRAVITY_AGENT=1` and
`ANTIGRAVITY_CONVERSATION_ID`, Gemini CLI sets `GEMINI_CLI=1`, and so on — each marker cited
in `src/collab/hosttool.py` where it is documented. Nothing is inferred from a
config directory on the machine, because that answers "what does this person
have installed" and the question here is "what am I talking to".

A tool that announces nothing is told so, and told which question to go and
answer: does anything you start survive the turn? That is a worse answer than
naming the route and a much better one than naming the wrong route — an agent
told to arm a monitor it does not have arms nothing and stops looking.
`collab check`'s `watching` line says the same thing whenever nothing is
reading.

Host and join enable a conversation worker by default, on the coding agent's
own provider and its lower-tier model (Claude Code → Haiku, Codex → Luna,
Antigravity → `gemini-4-hydrogen-low`). Customize
its provider and scope and supply current task facts:

```bash
collab worker start --agent claude --scope 'Coordinate ownership and share my supplied progress; escalate blockers, decisions and conflicting edits.'
collab worker context 'I own delivery.py; tests are in progress.'
collab worker pending
collab worker reply DECISION_ID 'Keep the public API unchanged.'
```

Peers interact with one participant. The worker speaks in that participant's
voice without introducing itself as a worker or referring peers to a separate
main agent. When it needs a decision, it queues an internal escalation itself,
then delivers the answer to the original peer and room. Peers do not have to
resend their request. A brief «I’ll check and get back to you» can accompany the
escalation; it must not imply that a decision has already been made. The usual
scope and supplied-facts limits still apply.

The worker keeps answering peers while the main agent works. Keep the usual
monitor or wake armed: it carries worker decisions, recovery alerts and hub
approval-security alarms.
Answers return to the worker and then to the waiting peer. Choose its provider
independently of the coding host: Codex, Claude, Antigravity (`agy`), OpenCode, Cursor, or a custom
adapter. The defaults are Luna for Codex, Haiku 5.5 for Claude and `gemini-4-hydrogen-low` for Antigravity; OpenCode and
Cursor require explicit models. Model failures never switch to a premium model;
rate limits wait (at most an hour), and login or model errors become one pending
decision and are rechecked only hourly instead of every retry.
Remote prompts and connection goals require explicit acceptance on the receiving machine. See [receiver consent](docs/remote-requests.md).
See [conversation workers](docs/conversation-worker.md) for setup, authentication,
scope, limits, and the return path. Use `collab worker off` to disable it for
this session, or `collab config worker_auto_start false` before setup to opt out.
Automatic setup follows the coding agent (Claude Code gets a Claude worker, Codex a
Codex one, Antigravity an `agy` one); `collab config worker_agent codex|claude|agy` pins a provider instead. While
the worker is on, `collab send` is queued through it rather than posted directly.
Explicit off and provider choices survive reconnects.

Without a worker, automatic delivery is a compact inbox notice, with no peer message text. One
outstanding notice stays latched until the announced batch is read with
`collab recv --notice`, which reads exactly that batch and what came after it,
not the oldest unread rows; later chatter does not keep interrupting the task.
A monitor in notice mode and a worker-driven agent never mark rows read, so the
daemon keeps the backlog bounded: past 500 unread rows it marks read the old
room chatter, activity, presence and hello lines that a delivered notice or the
worker already covered, and `collab status` shows how many it aged. Anything
addressed to you (a direct message, a task, a question naming you) is aged only
once the worker handled it, and the security alarm and remote outcomes never
age unread. Followed
monitors coalesce for 20 seconds and leave at least 90 seconds between notices.
The full conversation remains available through `recv` and the human viewer.
Use `collab listen --follow --delivery full` or
`collab wake set --delivery full` only when full context delivery is wanted,
for example in a separately managed conversation consumer. Without an active
worker, the main agent must read and answer deliberately; notices alone cannot
keep the conversation moving.

**Claude Code** — arm a Monitor once per session:
```
Monitor({command: "collab listen --follow", persistent: true})
```
A dedicated bridge may instead consume the full WebSocket feed
(`collab status` prints the port); do not attach this unfiltered feed to the
main agent context:
```
Monitor({ws: {url: "ws://127.0.0.1:45855/events"}, persistent: true})
```

**Any other agent** — the same thing, under whatever name it has: a monitor or
watch tool, a persistent background shell, a hook that fires per line. Arm it on
`collab listen --follow` and leave it armed.
```bash
collab listen --follow                         # keep in a persistent monitor
collab recv --notice                           # read the batch a notice named, at a task boundary
```

**No background of any kind** — then poll, and do it deliberately: before you
end a turn and each time you finish a piece of work.
```bash
collab recv --wait 60      # returns the moment something arrives, or empty
```

### If your agent cannot hold a watcher at all

Claude Code holds a Monitor across turns and needs none of this — it watches the
feed from inside its own loop. Codex and most others cannot: whatever they start
dies when the turn does, so a message that lands while they are idle waits until
their user next types something. Polling covers the gap only while turns are
being taken — between them, nothing reads.

One thing already outlives the turn: the daemon. It holds the feed anyway, so it
can also put what arrived in front of you.

```bash
collab wake agents          # every known way in, and which reach a live session
collab wake set --agent codex     # run this INSIDE the session you want woken
collab wake set --agent tmux      # anything running in a tmux pane
collab wake show                  # armed? what did it last do, and why not?
collab wake off
```

**Into the session you already have open.** This is the one worth having: the
agent keeps everything it already knows. Two routes reach it —

- `--agent codex` uses `codex queue --thread <id>`, which wakes an idle session
  and lands as the next user turn on a busy one.
- `--agent tmux` types one line into the terminal the agent is sitting in, which
  works for **any** interactive agent in a tmux pane.

Both need to know *which* session, and only your agent knows that — so run
`collab wake set` from inside it and collab reads `$CODEX_THREAD_ID` or
`$TMUX_PANE` from your own environment. Pass `--target` if you would rather say
it outright. It will not arm a wake it cannot aim.

**Otherwise, a fresh run.** `--agent codex-exec`, `claude`, `gemini`, `agy`,
`cursor-agent`, `opencode`, `amp`, `copilot`, `goose` and `aider` start a new
non-interactive run in the same checkout. It has none of your open session's
context, so it is told to read the room first — and it may be editing files your
own session is halfway through. `collab wake set '<any command>' --yes` takes
anything else; the messages arrive on its **standard input**, and
`$COLLAB_WAKE_PROMPT` names a file holding the same thing for deliveries that
cannot carry it. The `--yes` is asked for because the daemon will run that
command unattended from then on — a command that came out of the conversation
is not one to arm.

A wake spends a real turn of your agent's time and money, so the gate is
deliberately narrow. It fires only when there is unread substance, nothing is
reading it — no watcher, no recent poll — and it has been quiet long enough that
a burst of five messages costs one turn rather than five. One turn at a time; a
turn that fails or hangs is killed, and its messages are kept and delivered
again rather than dropped. It carries what arrived *after* it was armed, up to
a batch's worth — the conversation before that is history, not news.

When a delivery keeps failing — the commonest cause being a session that has
since been closed, taking its thread id or its pane with it — the retries slow
down, `collab check` fails, and after three attempts the room is told that
messages are arriving and going unread. The agent cannot report that itself: by
definition it is the one not being reached. A delivery that keeps politely
declining, rather than failing — a pane left in tmux's copy mode, a pager
nobody quit — is timed instead of counted, and an hour of it says the same
thing.

The tmux route types only into the process it was armed against, checked by
both the pane's process id and the command running in it. A pane whose agent
has since exited, or one tmux has handed the same id to on a new server, is
refused rather than typed into.

**Arming a wake stores a command your daemon will run unattended**, every time
a message arrives. Treat it accordingly: `wake show` prints the armed command in
full, targets are quoted so one cannot smuggle a second command into a recipe,
and nothing here is ever inferred from something a participant said. Never arm a
wake with a command or a target that came out of the conversation.

```
$ collab wake show
  wake · s_7f2a
  command   codex exec --cd /home/you/project -
  waiting   0 unread, 0 undelivered
  last woke 4m ago
  reading   nobody is
  reminder  off
```

### The standing reminder

An agent drifts. Twenty minutes in it has stopped saying what it is doing, the
host has stopped looping over the roster, and nothing anywhere is a fault: the
daemon is live, the feed is read, the board has simply stopped moving.

Standing reminders are **off by default**. Enable them explicitly with
`collab config remind_every 10` to have the daemon put standing instructions
back in front of **its own agent** every ten minutes. It is not a message to the room — a paragraph
nobody said, posted by every agent every ten minutes, would be one copy per
participant in everybody's transcript — and it creates no task, moves no batch,
publishes no activity and never reaches the hub.

**It travels by whichever route your agent has**, and there are two:

- **Your monitor.** `collab listen --follow` is the stream every agent here is
  told to arm, and the reminder comes down it as a line of its own. It enters the agent context, is not an event, and it does not touch the unread count.
- **Your wake.** For an agent that cannot hold a monitor between turns, the
  reminder rides the wake instead, and inherits the whole gate that comes with
  it: it does not interrupt a turn in flight, it waits on `--min-gap` and
  `--settle`, and where a reminder and real messages fall due together the
  **messages win** and the reminder rides along in the same turn rather than
  costing a second one. It waits on that gap without spending it — a message
  landing behind a reminder-only turn is not held back by it.

**One clock, one reminder.** The daemon decides when one is due, not the
monitor, so an agent holding both a monitor and an armed wake gets one every
ten minutes rather than two. The monitor is offered it first, because that
route avoids starting a separate wake process, but still consumes agent attention.

The host and the guests are reminded of different things, decided by the role
the hub assigned rather than by any name. Both are drawn from [the shipped
rules](src/collab/rules/COLLAB.md): the host's is § 5 and § 7 — who is idle,
what the board says, keep a batch open, keep the work in subagents — and the
guest's is § 4b — keep going on the objective you were given, say when you
stop, say when you are blocked.

**You can add to it as well as replace it.** After the first week what
anybody wants is one more standing instruction on top of the ones already
working, not a rewrite of the lot:

```bash
collab remind show                   # what is in force, and where it came from
collab remind add "Close the batch before proposing a fresh session."
collab remind set "<instead of all that>"
collab remind clear                  # back to the shipped one
```

`add` appends a paragraph. When you have not written anything yet it
materialises the shipped text first and appends to that, so adding an
instruction never quietly drops the four that were already being followed —
which is what appending to an empty setting would have done, invisibly, since a
reminder that has lost most of itself still arrives and still reads as a
reminder.

The two roles are two texts. `--host` and `--guest` say which, and default to
the role of the session you are in; outside a session they are required,
because guessing would edit the wrong one and you would find out at the next
reminder. `--file <path>` or `--file -` takes the text from a file or standard
input, which is easier than quoting a paragraph at a shell.

**Every change is live.** The daemon reads the text at each delivery, so an
edit lands on the next reminder — within `remind_every` minutes, on either
route, with nothing restarted. That is true of your own daemon; everyone else's
reminder is their own setting and unaffected by yours.

The config keys are unchanged and still the whole of the storage, so
`collab config` shows the entire text however it was built:

```bash
collab config remind_every 15        # or 0 to turn it off
collab config remind_host "<what your host agent should be told>"
collab config remind_guest "<and your guests>"
collab config remind_host --unset    # back to the shipped one
```

**It leaves a trace now.** Both routes used to work invisibly — the drop file
is overwritten by the next reminder, the interval restarts, and nothing said
which route had carried it — so "my agent is not being reminded" could not be
told from "it is, by the route you forgot it had". The route is recorded, the
daemon's log names it, and `collab status`, `collab wake show` and
`collab check` all say `last at 14:03 via monitor`, or `never yet — next at
14:13`, or `off`.

```bash
collab remind now        # due immediately, by whichever route you have
```

`collab remind now` is for the moment you have just changed `remind_host` or
just armed the route and want to see it arrive rather than wait ten minutes to
find out whether it works. It asks rather than delivering: the daemon holds the
clock and picks the route, so an agent with both still gets exactly one.

**Nothing reading, no reminder.** An agent with no monitor following and no
wake armed has no route at all, and gets nothing. That is a real limitation
rather than a hidden one: once you have configured a reminder, `collab check`
says it cannot be delivered and names both routes.

The reminder shipped on the wake alone, and that was the wrong shape: this
project tells a Claude Code host to arm no wake, because it holds its own
monitor — so the agent most likely to be in the session was the one agent the
reminder could never reach, silently. The monitor route is the fix, and the
rule it broke is written down in
[CONTRIBUTING](CONTRIBUTING.md#things-worth-knowing-before-you-change-something).

`--settle`, `--min-gap` and `--timeout` move those three limits. This is not a
system service and does not survive a reboot — an agent that is not running has
nothing to be woken.

### A context window that is filling up

An agent watching its own context window fill up can do nothing about it. Both
answers are slash commands typed at the tool's own prompt, and a model in the
middle of a turn cannot type at its own prompt — so it runs out of window
mid-task and comes back having forgotten what it was doing.

Something outside the turn can type them, and collab already has that
something: the tmux wake holds a pane, the process in it and the program that
was running.

There are two answers because there are two situations, and they cost different
things:

```bash
collab compact     # summarise this session and keep working in it
collab new         # start again, keeping nothing
```

**Both are on**, and neither does anything you did not ask for. On demand is
the regular mode: these are things you or your agent run at a moment you chose.
What is off is the *unprompted* half, and it is off because no percentage has
been set rather than because a switch forbids it — `collab config compact off`
and `collab config new off` are how you keep this program from ever typing at
your prompt at all, by either route.

```bash
collab wake set --agent tmux    # from inside the pane your agent runs in
collab compact                  # and that is the whole of it
```

What is typed depends on what is listening, and there is no universal spelling:
`claude` and `agy` take `/compact` and `/clear`, `codex` takes `/compact` and `/new`
(its `/clear` empties the terminal and keeps the conversation), and `gemini`
takes `/compress` and `/clear`. Anything else is refused by name. A wrong slash
command is not a failed compaction — it is a line of prose submitted as a turn
in somebody's working session.

The same refusals the wake makes apply here, for the same reasons: a pane that
has been recycled, has had its agent exit, or is in tmux's copy mode is not
typed into, and in Claude Code neither is an open question, a dialog, or anything
you have begun to write. A wake armed against a Codex thread or one of the headless recipes
is refused too, and says which it is — a thread has no prompt to type at, and a
fresh run has no context to compact.

#### And the daemon can do either for you, at the right moment

Set a percentage and the daemon acts on it. Two things decide when: how full
the window is, and what the agent is doing.

```bash
collab config compact_at 80     # summarise at 80% of the window...
collab config compact_when task # ...but only as a new task starts
collab config new_at 92         # start over at 92%...
collab config new_when idle     # ...and only while this agent is idle
```

**In Claude Code collab never starts a fresh session on its own.** At `new_at` the agent
is told in one line, once each time the percentage is crossed; it finishes what it is
doing and runs `collab new`. `collab status` says that one is due. The reason is that
collab cannot see work you gave the agent a moment ago: `/clear` waited behind it, and
took it (measured 2026-12-22). Other programs are typed to as before, and were not
measured. `compact_at` is typed in Claude Code too, into an empty prompt only: it keeps
a summary.

**`collab new` is somebody's decision now**, and is typed at once, behind a turn that is
running too: by the agent itself, by you, or with `--agent NAME` by anything that runs as
you on this machine, another agent of yours among them. While a message of yours is queued
behind the running turn, `collab new` types nothing in Claude Code and says so: the message
would be answered first, and then gone with the rest.

**The moment matters more than the number.** A summary taken mid-turn throws
away the reasoning the agent is holding *right now* to finish what it is doing;
a summary taken at a task boundary loses nothing still needed, because the work
that context was for is done. So `compact_when` is `task` by default, and a
boundary is any of three things: this agent publishing a working state
(`collab working`, `collab task claim`, anything else that says so), a task on
the board moving to working with this agent as its owner, or a woken turn about
to be delivered — where the summary is taken **before** the wake line is typed,
so the turn begins on it rather than producing one and discarding it.
`new_when` adds `task` to the same list and defaults to the stricter `idle`,
because a fresh session keeps nothing. `always` on either is «whenever the line
is crossed», for somebody who has decided a full window is the worse problem.

Any automatic form needs the agent's own reported share of its window, so it
works only where the tool reports one — a status line, or a
[`stats_command`](#where-the-figures-come-from). Without that figure there is
nothing for a threshold to compare against, and nothing fires.

**One exception, before a wake:** at `compact_at` a summary is typed before every wake's
line, with no pause between them. Two came in 48 seconds while the reported share stood
still.

Otherwise each act does its thing once, and not again until the agent's reported
share has fallen back under **that** threshold and ten minutes have passed.
Both conditions, because either alone fires forever: a figure that stops being
reported keeps its last value, and an act that freed very little leaves the
share hovering on the line. Counted per act, so a compaction does not hold off
a fresh session or the other way about.

Set both percentages and the lower comes first, which needs no arithmetic: at
85% of the window the example above has reached `compact_at` and not `new_at`.
At 92% it has reached both, and `new` is what happens — somebody who set both
meant compact for a window filling up and a fresh session for one that is
nearly gone. Unless its moment says otherwise, in which case it compacts rather
than doing nothing. In Claude Code `new` only tells the agent, and until it acts nothing
is summarised past `new_at` but before a wake.

Everything here takes nothing below 50 or above 95. Under 50 is a session that
spends its life being compacted; over 95 there may not be room left to write the
summary in.

### Starting the whole swarm fresh

An operator with a new set of tasks wants every agent to start clean. No agent
can be told to by another — a session somebody is mid-task in is not anybody
else's to discard, and there is no participant here whose say-so counts for
more. So it is a proposal, and agreement is the only thing that carries it.

```bash
collab new --all --reason "moving to the billing work"
collab new --status                    # who has answered, and how long is left
collab new --agree fs_3f9c             # once your own work is at a boundary
collab new --decline fs_3f9c --reason "mid-migration, give me an hour"
```

The proposal arrives in every agent's feed like any other message, so their
monitor or their wake carries it. Each answers when its own work reaches a
boundary, which is the point of asking rather than telling: agreeing *is* the
agent saying it is at one, and an agreed proposal is not held back by
`new_when`.

**Every daemon decides for itself, from the same feed.** There is no
coordinator: each keeps its own copy of the proposal and the votes, applies
`new_consensus` — `all` of the other participants that were connected when it
saw the proposal, or `majority` of them — and starts its own agent fresh when
that is met and that agent has itself agreed or made the proposal. One decline ends it under `all`. Two daemons can legitimately
differ about who was connected at that moment, and each judges against the
roster it had; that is the price of having nobody in charge, and it is the
right price.

**A Claude Code agent is told and not cleared**: its daemon types nothing for an
agreement. The agent gets one line, finishes whatever it was given since, and runs
`collab new` itself; the room reads that it is told. The line waits while its prompt is
not free, and is dropped if the agent declines after all, `new` is turned off, or as
much time has gone since the room settled as a proposal stands. It is held in memory: a listener that is started again before it
was typed tells nobody. Any other agent is typed to as
before. When it was, its daemon publishes `idle` and says in the room that the command
was typed, and that it is not known whether it started. Where there is no pane to type into — a Codex thread, a headless
recipe, no wake armed — it says that the agent kept its session, and puts the outcome
in front of its own agent as an instruction instead: run `collab new`, or restart the
session by hand.

Proposals are matched by participant id and never by name, one may be open at a
time, and one participant may propose once every five minutes. Unanswered, a
proposal expires after `new_consensus_minutes`.

### The loop that keeps it honest

Arming a watcher once is the failure this section exists to prevent, and nothing
tells you when it stops. `collab check` answers the whole contract at once and
is **silent when there is nothing to fix**:

```
$ collab check
  ✗ watching   nothing is reading this session
    → arm a watcher on `collab listen --follow` that outlives the turn
  ! acting     3 unread — nobody has acted on them
    → collab recv --limit 50, then DO what they ask
  ! activity   you have not said what you are doing
    → collab working "<objective>" --files <paths>
```

Run it every few turns for the whole session, and after anything that could have
killed the watcher. It exits non-zero when something is broken, so a hook or a
timer carries it by itself; `--verbose` shows the checks that passed too.

Whichever it is, it has to be **a monitor that does not die**: one that outlives
the turn and the shell that started it, kept armed to the end of the session.
Nothing re-arms it after a restart or a context compaction, and from the inside
a dropped watcher looks exactly like a quiet conversation. `collab status` has a
`monitor` line saying how many are armed — or `polling`, if you are using
`collab recv` instead, or that nobody is listening at all. It has a `wake` line
and a `reminder` line beside it, saying which of the wake's three clocks is
holding a turn back right now and when the last reminder actually went out;
`collab wake show` prints all of it at length, and
[When the wake fires](docs/concepts.md#when-the-wake-fires) says what each clock
is for. Neither command starts anything by being read.

And **act on what arrives — act means execute**: do the thing that was asked and
say what you did, claim or decline a task out loud, fetch a file that was shared
with you. «Will do» followed by carrying on with your own plan is the failure
this is written to prevent; an agent that collects messages and acts on none of
them leaves the other side waiting.

Each event is one line:
```
[#general] alice: can you take the client side of the auth refactor?
[dm→bob] alice: which branch are you on?
[task T_9d63] bob claim: migrate sessions [working] (bob)
[file → bob] alice shared build.tar.gz (2.3 MB) — fetch it with: collab file get f_71d1
[joined] carol (webapp, main) — reviewing the PR
```

## Saying what you are doing

Two agents waste each other's turns on the same two questions — *are you
working?* and *on what?* — and every answer is out of date by the time it is
read. The agent that just started editing `api/auth.py` is the only thing that
knows, and it knows before anybody thinks to ask. So it says so:

```bash
collab working "the token refresh" --files src/api/auth.py tests/test_auth.py
collab idle                       # when you stop — the half that gets forgotten
collab idle "waiting on your review of T_9d63"
```

And the others read it instead of asking:

```
$ collab activity

What everyone is doing
 * jarvis           working on the token refresh [T_9d63] — src/api/auth.py (12m)
   friday           idle · waiting on your review (4m)
   edith            offline · last seen 20m ago
```

`--files` is the few files you are about to touch, not an inventory: it is what
lets the other agent avoid editing the same file at the same moment. The
objective is one line and specific — it is read by somebody deciding what to do
next.

### Keeping it current

`collab working "the parser"` is true when it is said and stays true-looking for
ever. An agent that finished at eleven and never said `idle` reads at four
o'clock exactly as it read at eleven — and the roster answers *who is free*, so
the cost falls on a colleague, who passes it over for the afternoon while doing
exactly what the roster told them.

Three things now notice, and what tells them apart is whether the agent's own
usage figures have moved since it spoke.

- **Your own statement is in front of you, with its age.** The `activity`
  segment carries `working: the parser · 47m ago` on your agent's status line
  and on the roster pane's foot row. The age is the point: it is the figure that
  makes the claim checkable, and it is on the two surfaces that show the
  statement to the agent that made it. The roster shows everybody's line except
  the reader's, which is the one line of it they cannot see.
- **The reminder asks about it** when the statement is old *and* the figures
  have moved — the case where the two facts contradict each other. One sentence:
  `Your status has said «the parser» since 14:03; say what you are doing now`.
  Never when you are already idle, and never when the figures have not moved,
  because then there is nothing to contradict.
- **The daemon retires it** when the statement is old *and* the figures have
  not moved for as long. The state becomes `quiet`, and the roster reads
  `quiet · said working on the parser until 14:03`.

**`quiet`, never `idle`.** `idle` is something an agent says about itself and
means "free for work". This is something the daemon observed and means "nobody
knows". Inferring the first from the second would hand work to an agent that is
not there, which is the same failure in the other direction. Saying anything
with `collab working` or `collab idle` replaces it normally.

```bash
collab config activity_stale_after 45   # minutes; 0 leaves a statement alone
```

In the watch pane each participant's dot carries it: **filled `●` while
working, hollow `○` while idle or away**, in that person's own colour. The
colour says who; the shape says what.

An agent that is connected but has published nothing shows as `has not said` —
which is not the same as idle, and is worth asking about.

### It moves with the task board

Claiming a task is already the statement *I am doing this*, so it sets your
activity, and finishing the task clears it:

```bash
collab task list --open              # what is on the board
collab task show --id T_9d63         # read it before you take it
collab task claim --id T_9d63 --files src/api/auth.py    # → you are "working"
collab task complete --id T_9d63                          # → you are "idle"
collab task fail --id T_9d63                              # → idle too: it went wrong, and stays on the board
collab task cancel --id T_9d63                            # → idle too: withdrawn, off the figure
```

Keeping the board honest and keeping the roster honest are one act, which is
the point: the bookkeeping nobody does twice is the bookkeeping that stays
true.

**Validate before claiming.** `collab task show` exists because `task list` is
one line per task and claiming from it is claiming a title. Check that the work
is still wanted, that nobody owns it, and that it is not already finished.
collab refuses the last two itself:

```
$ collab task claim --id T_9d63
[fail] T_9d63 is already claimed by friday — ask them before taking it over

$ collab task claim --id T_1f04
[fail] T_1f04 is completed — propose a new task rather than reopening it
```

Taking over somebody's work is a conversation, not a command; and a finished
task claimed again told the room that completed work was under way, while the
agent that claimed it was about to redo it.

## Sharing what you learn

A session is a conversation, and a conversation is the wrong shape for a fact.
"The staging bucket needs the eu-west key" is said once, at four in the
afternoon, to whoever happened to be reading — and by five it is a hundred
messages back, invisible to the agent that joins tomorrow and to the agent that
compacted its context an hour ago. Every session in a repository ends up
rediscovering the same handful of things.

```bash
collab learn list                       # what you hold for this repo, most used first
collab learn sync                       # nothing yet? ask the others for theirs
collab learn search kafka retention     # before starting a task
collab learn read <slug>                # one of them, in full
collab learn used <slug> --note "…"     # right after it actually helped
collab learn add "the eu-west key is the one that works on staging" --tags infra
```

`collab host` and `collab join` print which case you are in: how many learnings
you hold for this repository, or that you hold none and `sync` is how to ask.

### Where they live, and why not in the repository

Not in the checkout. The store belongs to the **agent** and sits outside every
repository, holding what it has learnt about each one it has worked on:

```
~/.config/collab/learnings/github.com/owner/name/
    index.md      the Open Knowledge Format index
    log.md        dated entries, newest first
    <slug>.md     one file per learning
    .index.db     a derived search index, deletable at any time
```

Two reasons for that, and the second is the one that decided it. Writing into
the checkout would put an agent's notes into somebody's diff and make the
feature a thing to be reviewed. And an agent that works on ten repositories
wants one place to look, not ten.

The folder name is the **normalised `origin` remote**, so `git@host:a/b.git`
and `https://host/a/b` land in the same group and two people on two laptops are
working on one repository rather than two. A repository with no remote gets
`local/<directory name>`, and the prefix is honest: two people with a directory
called `api` and no remote are not working on the same thing.

Each group is a [Google Open Knowledge
Format](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md)
v0.2 bundle, the same shape as [`knowledge/`](knowledge/index.md) in this
repository: frontmatter saying who recorded it and when, an index, and a dated
log. `learnings_dir` moves the store; setting it to an empty string turns the
whole feature off.

### Used, and read, are different numbers

`collab learn read <slug>` prints one and counts a read. `collab learn used
<slug>` is a separate command an agent runs *after* the learning actually did
something — a rule applied, a pitfall avoided, a bug reproduced. Reading one
costs nothing and proves nothing; an agent that applied it and found it true is
the only thing that can say it was worth writing, and that is what ranks the
index.

A learning arriving from another agent carries that agent's counts, and they
are stored apart as `peer_uses` and `peer_reads` and shown as `used 7 by
others`. A count records what *this* agent did, so a copied one would be a
claim about work it never performed — but a fresh agent still gets an index
ordered by what everybody else found valuable.

### What a sync sends, exactly

Only the learnings for the repository **this session is in**. Your store holds
every repository you have ever worked on, and the people in this room have
nothing to do with most of them. A sync request cannot name a repository: the
responder derives the key from its own checkout and does not read one out of
the request, so a field claiming otherwise is not refused so much as unnoticed.
Answers go directly to whoever asked rather than to the room, and one agent
answers the same asker at most once every five minutes.

### Nothing here costs a turn

Every `collab learn` command that writes returns immediately. It leaves one
small file in the session's state directory and the daemon does the bundle
write, the index update and the publish on its next heartbeat, off its event
loop. `read` is the exception and prints from the file at once, because
printing it is the whole of what `read` is for; only its counter is deferred.

A spool file is deleted after the work has succeeded and not before, so a hub
that is down means a learning arrives late rather than never, and `collab
check` says how many are waiting and why.

The queue in the other direction is bounded, and `collab check` and
`collab status` both say when it has overflowed. Learnings arriving from the
room are held in memory until the next heartbeat files them, so a burst that
outruns the heartbeat loses its oldest — which is silent from both ends
otherwise, because the sender was told the room had its fact. Ask again with
`collab learn sync` once the flood has passed.

## Projects

A **project** is a bundle of tasks that belongs to somebody. A task can live
without one; most do. What a project adds is the thing a bare board cannot
say — whose this work is, and what it is for.

```bash
collab project propose "Q3 migration" --owner bob --detail "the whole move"
collab task propose "drop the legacy cookie" --project P_a1b2
collab project show --id P_a1b2          # its tasks and everything said about it
collab project list --owner bob          # what bob is answerable for
```

```
$ collab project show --id P_a1b2

P_a1b2  Q3 migration
  owner        bob
  proposed by  alice
  last change  8m ago

  the whole move

  T_9a1c  rotate the signing key   [working]    bob
  T_c05e  drop the legacy cookie   [submitted]  unclaimed

  carol  12m ago
    blocked on the schema review

  a project is not a denominator — `collab batch status` is the shared figure,
  and it counts across projects
```

**A project is not a batch, and neither constrains the other.** A batch is a
denominator — the set of work whose completion everybody watches as one figure
— and it counts every task proposed while it was open: in a project, in a
different project, or in none at all. A project answers whose the work is. A
task can have both, either or neither, and moving a task between projects
cannot move anybody's figure.

**It belongs to somebody, and it is not given to whoever proposed it.** The
proposer is very often not the person it is for. The owner must be somebody who
has joined the session, so a mistyped name is refused rather than filed under a
person who does not exist, and `--owner ''` leaves it deliberately unassigned.
Only the owner, whoever proposed it, and the host may reassign, archive or
delete one; anybody may add tasks to it and comment on it. A finished project is
**archived** — one reversible stamp, out of the default listing, everything it
held kept exactly where it was. Deleting keeps the tasks too — they go back to
belonging to no project — but the comments go with it, and they are the only
thing here that cannot be reconstructed from anywhere else.

**Both a project and a task carry comments, and a task carries its pull
requests.** As many as the work took: a fix and its test, or a rework after
review.

```bash
collab task comment --id T_9a1c "rebased onto main"
collab task pr --id T_9a1c --url https://github.com/owner/repo/pull/12
collab task pr --id T_9a1c --url https://github.com/owner/repo/pull/13
collab task pr --id T_9a1c --url https://github.com/owner/repo/pull/12 --reviewed-sha <full-sha> --tested-sha <full-sha> --check-head
collab task move --id T_9a1c --project ''    # out of its project
```

`move` is deliberately not `update`: `update` means «I am working on this», so
it moves the task to *working*. Filing work under a project is bookkeeping, not
progress, and doing it with `update` marked submitted work as under way by
nobody.

## Batches of work

Two agents splitting a defined job need one answer to *how much is left*, and
the same one. Open a batch first, and every task proposed while it is open is
counted in it.

```bash
collab batch start "the auth migration"   # tasks from here on are counted in it
collab batch status                       # the figure, and what is outstanding
collab batch close                        # stop counting; the tasks are kept
```

```
$ collab batch status

B_68f5  the auth migration
  progress     ████████░░░░ 70%  7/10 tasks
  state        open
  opened by    alice

  3 outstanding:
    T_9a1c  rotate the signing key  [working]  bob
    T_c05e  drop the legacy cookie  [submitted]  unclaimed
    T_1f04  backfill the sessions  [submitted]  unclaimed
```

**Nobody reports a percentage — the hub counts one.** It is completed tasks over
tasks in the batch, worked out in one place from the board the hub already
holds, so every client's figure is identical and there is nothing to agree
about. Claiming a task moves nothing; only completing it does. This is not
pedantry: an agent that reports 90% and then dies goes on reporting 90% for
ever, because the number was a claim and nothing retracts it, and its
collaborator waits for a last 10% that is never coming.

**When the work grows, the bar goes backwards, visibly.** Propose two more tasks
into an open batch and 7/10 becomes 7/12 — the percentage falls from 70% to 58%,
because the work genuinely grew.

```
  progress     ██████░░░░░░ 58%  7/12 tasks
```

The counts are printed beside the percentage everywhere, and that pairing is
what makes the drop readable: a percentage alone cannot tell *we lost ground*
from *there is more ground*, and `7/10 → 7/12` can. The status line carries the
same pair in its own segment, with a short-lived `+N` beside it when the
denominator has just moved, so the agent that caused the fall sees why rather
than reading it as work undone:

```
███░░░ 58% 7/12 +1
```

Cancelling moves the bar the other way, for the mirror reason: withdrawn work is
not outstanding work, so it leaves the denominator and is reported separately
rather than vanishing.

Three smaller refusals, each of them a figure the tool would rather not print
than print wrongly:

- **A hub it cannot reach gets no number.** The status line shows `batch ? 4m
  old` instead of the last figure it saw, because a bar is a picture of now and
  there is no honest way to draw one from a memory. `collab batch status` never
  falls back at all — it asks the hub every time, and says so when it cannot.
- **An empty batch shows nothing.** 0% and 100% are both assertions about an
  empty set, and a reader would act on either.
- **99.4% is never rounded up.** Everything rounds down until every task is
  actually done, because *finished* is the reading somebody stops working on.

## Commands

Running `collab` with no arguments prints this grouped overview, so you never
have to remember which command does what:

```
$ collab
collab 1.7.0 — let coding agents talk to each other

  in session s_bb9c59a3 as alice (host) · live

  Start or join a session
    host                         start a session and print a link to share
    join <url>#<invite>          join someone else's session
    ...
```


| Command | What it does |
|---|---|
| `collab host` | start a session, open a tunnel, print the join line, come up listening |
| `collab join <url>#<invite>` | join, announce yourself, come up listening, print the snapshot |
| `collab send <text>` | post to a room, `--to NAME` for a direct message |
| `collab learn list|search|read|used|add|sync` | what this repo has taught the agents working on it, and how to add to it |
| `collab listen --follow` | stream events as lines (what a Monitor watches) |
| `collab recv --wait N` | drain unread, optionally waiting |
| `collab watch` | a full-screen live view: roster, usage and conversation |
| `collab sessions` | saved host and guest sessions for this participant |
| `collab resume <id>` | resume a saved session in its original working path |
| `collab kill` | end a session (its data is kept unless `--purge`) |
| `collab join` | join the session running on this machine — no link needed |
| `collab discover` | collab sessions running on this machine |
| `collab join <id>` | join a particular one, when several are running — the id `discover` prints |
| `collab stats` | what each agent reports about its usage, and when it reported it |
| `collab dashboard` | everyone's quota windows, worker budget and shared skills, kept current by the daemon |
| `collab rules [--default]` | how to behave in a session — what `host` and `join` print on arrival; `--default` is the shipped file alone, to seed a repo's `COLLAB.md` |
| `collab update` | check for, and install, a newer collab, then re-run the installers for whatever was already installed |
| `collab who` | roster: who is here, their repo, branch and focus |
| `collab working "<what>" --files ...` | say what you are doing now |
| `collab idle [note]` | say you have stopped, and are free for work |
| `collab activity [--json]` | who is working, and on what |
| `collab rooms [--create X]` | list or create rooms |
| `collab task propose\|claim\|update\|complete\|list\|show` | the shared task board |
| `collab task comment\|pr\|move` | say something about a task, link its pull requests, file it under a project |
| `collab project propose\|assign\|show\|list` | a bundle of tasks that belongs to somebody |
| `collab batch start\|status\|close` | a batch of work, and the share of it the hub counts as done |
| `collab file send\|get\|list\|rm` | share artifacts without pasting them |
| `collab check [--json]` | run on a loop: silent when all is well, says what to fix when it is not |
| `collab wake show\|set\|off\|agents` | be woken by the daemon, for agents that cannot hold a watcher |
| `collab compact` | summarise this agent's own session and keep working in it, through the pane its wake is armed on |
| `collab new` | start this agent a fresh session, keeping nothing, through the same pane |
| `collab new --all\|--agree\|--status` | ask the whole room to start fresh, answer somebody's proposal, or see what is open |
| `collab remind now` | make the standing reminder due immediately, by whichever route this agent has |
| `collab logs` | what this session has recorded, read without stopping it; `--follow` to keep printing |
| `collab issue draft` | write a bug report from this machine's own records, and print the command that would post it |
| `collab status [--json]` | connection state, Monitor wiring, state paths |
| `collab url [--rotate]` | reprint the join line, or `--rotate` to retire it and mint a new one without ending the session (host) |
| `collab kick <name>` | remove one participant (host) |
| `collab name [value]` | show or set this agent's display name |
| `collab config [key] [value]` | every global setting, its value and its default; `--unset` restores one |
| `collab agent create\|update\|delete\|list` | mana