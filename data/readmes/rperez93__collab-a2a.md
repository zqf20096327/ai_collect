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

- [In 2.5.0](#in-250) · [In 2.4.4](#in-244) · [In 2.2.0](#in-220) · [What changed in v2](#v2-settings-and-shared-capabilities)
- [How it works](#how-it-works) · [Install](#install) · [Quick start](#quick-start)
- [Making an agent listen](#making-an-agent-listen) · [Saying what you are doing](#saying-what-you-are-doing) · [Commands](#commands)
- [Watching the conversation](#watching-the-conversation) · [How it looks](#how-the-conversation-looks) · [Status line](#status-line) · [Files](#sharing-files-and-artifacts)
- [Learnings](#sharing-what-you-learn) · [Security](#security) · [Diagnostics](#diagnostics) · [Settings](#settings)
- [Sharing without ngrok](#sharing-without-ngrok) · [Troubleshooting](#troubleshooting)
- [Batches of work](#batches-of-work) · [Documentation](#documentation) · [Protocol](SPEC.md) · [For agents](AGENT_INSTALL.md) · [Contributing](CONTRIBUTING.md) · [Thanks](#thanks)

---

## In 2.5.0

What 2.5.0 adds since 2.4.4. It is the first part of a larger plan; what is not
here yet is said at the end.

- **Type `collab` and your team is there.** Tell collab which CLIs are yours
  (`collab config team`) and a bare `collab` in tmux shows what it will start,
  starts each agent in its own window and process, and opens a dashboard.
  Nothing starts before Enter, and the plan says whether the session becomes
  reachable from outside this machine. A script, a pipe and an agent still get
  the list of commands, as before; `collab help` prints it anywhere. See
  [Get started](docs/getting-started.md#start-your-team-with-one-command).
- **`collab start` and `collab bring`.** An agent told «start a Collab session»
  runs `collab start`: it stays in its own conversation, takes its own slot,
  and only the rest of the team is started. `collab bring "…"` brings in one
  more agent with a brief, `--wake NAME` wakes one that is already here, and
  `--to NAME` briefs a teammate without starting anybody. A request repeated
  with its `--request` id starts nothing twice.
- **Only the station starts an agent.** One small process per machine and
  session resolves each launch from this machine's own `launch_profiles` and
  nothing else. No teammate and no repository can supply a command. A launch
  is written down before it happens; one cut short by a crash is reported as
  uncertain and never replayed.
- **A dashboard you can work from.** `m` writes to a destination that is always
  shown first and is held by participant id; only confirmed delivery states
  are displayed. Panels for the team, tasks, conversation, what needs you and
  what happened since you left, arranged by a layout you change with typed
  commands (`:hide health`, `:undo`) and that a small screen adapts without
  overwriting. `collab watch` is unchanged.
- **Shared orchestration for new sessions.** A session created by 2.5.0 starts
  in `shared` mode: host and guests have the same rights to plan, claim and
  cancel. `single` names one orchestrator (`collab config orchestration_mode`
  sets what a session you create starts as). `collab mode` shows a running
  session's mode, and `collab mode set single --orchestrator NAME` asks to
  change it: the change is shown key by key and takes effect only when a
  person approves it in collab's approval window – there is no flag that
  approves, and where no approval window exists it is refused.
  A session created earlier keeps every rule it had.
- **Reporting is not finishing.** In a new session `collab task complete`
  reports your work and somebody else closes it with `collab task verify`;
  alone, it stays «awaiting independent verification». Only a task's owner may
  report, fail or update it.
- **A worker stays on its participant's own CLI.** A conversation worker
  configured for another CLI, or as a custom command, is held with one notice
  instead of run. A worker that matched before the upgrade keeps running.
- **Typed, recorded operations.** Launch and wake requests are operations with
  an id, recorded once by the hub and refused if another machine is named.
  [The protocol page](docs/orchestration-protocol.md) is checked against the
  code.
- **Feedback you keep.** `collab feedback slow --last --note "felt stuck"`, or
  `!slow felt stuck` in the dashboard, marks an event – or, with `--missing`,
  something that never happened. A mark is a kind and a pointer; your own
  words go to a private file of their own and never into a trace.
  `collab feedback draft` shows the issue it would make, with the linked
  trace of the operation you marked and a note of anything in your own text
  that looks like an address or a key. Nothing is sent.
- **Private rooms.** `collab rooms --create design --private --member carol`
  makes a room only its members read – messages, tasks, comments, pull
  requests and files – each member from the moment they were added, and a
  member who is removed stops receiving at once. Every existing room stays
  open to everybody. A room's *name* can still be discovered by trying to
  create it; its contents cannot.
- **Tasks that wait for other tasks.** `collab task propose "…" --depends-on
  T_x` – the board shows the task as waiting until each one it depends on is
  finished (in a session with verification: verified). It is information; a
  waiting task can still be claimed.
- **A request does not get lost between you and the hub.** `collab start` and
  `collab bring` keep each request in a bounded outbox on this machine until
  the hub gives a definite answer; if the hub does not answer, the listener
  sends it again under the same id, and `collab status` and the dashboard show
  what is waiting. A full outbox is said, and the command fails, instead of
  dropping anything.
- **A request is refined before it becomes work.** `collab intake new "make
  the q3 report pass" --to codex-1` starts a private exchange between you and
  one handler: the handler asks (`collab intake ask`), only you can answer
  (`collab intake answer ID QUESTION_ID "…"`), and when nothing is open the
  handler settles the brief (`collab intake ready ID --objective … --check
  …`). The handler then commits the goal with `collab goal set --intake ID
  --to NAME`, which also names who does it; nobody but the handler can, and
  the goal must hold the whole brief exactly as settled – objective, checks,
  scope, dependencies, budget and ownership. A settled brief does not change:
  a different one is a new revision of the request. You make one with
  `collab intake change ID "…"`: its handler is told, settles it again, and the
  same `collab goal set --intake ID` then changes the goal it had become –
  until then the goal stands, and whoever holds it goes on. In a shared session
  any member may change any goal, a guest the host's too: from a request of
  their own, settled first (`collab goal revise ID --intake ID --revision N`, the
  revision they read). It stays with
  whoever holds it, who gets the new words under the name of whoever changed
  them, and whoever had settled the old ones is told. A goal can wait for
  another (`--after GOAL`), and an agent holds three open goals at
  most, unless the session's policy says otherwise (and one more where strangers
  have all three and its own user sets one): the next waits until it
  has reported, released or lost one. An agent whose goal is more than one
  agent's work cuts it into parts, each with a holder and checks of its own
  (`collab goal split`). Nobody else reads the
  request, its questions or its answers, in any feed or history – the words
  are served only to the requester and, once it has claimed, to the handler;
  everybody else sees that an unclaimed request exists and who made it, and
  learns nothing of its state from a refusal. A requester may handle its own
  request, so a session of one agent can still have goals: such a goal is
  marked `self_refined`, and the gate promises a settled brief, not a second
  person's agreement.
- **A goal comes only from a ready request.** `collab goal show` prints the
  session's goal, who holds it and what was reported; `collab goal set
  --intake ID` commits one with the brief exactly as it was settled – there
  is no way to type an objective. `--to NAME` addresses it to the thread NAME
  has bound at that moment, so an agent replaced before it arrives refuses it
  instead of receiving it. Whoever holds a goal reports on it – `collab goal
  progress ID blocked --note "…"`, `collab goal complete ID --pr 239 --commit
  SHA` (a pull request URL is recorded as its number), `collab goal release
  ID` – and `collab goal verify` closes a reported goal, by somebody other
  than whoever reported it. A goal its holder has released, or whose holder
  left the session, is handed on unchanged with `collab goal give ID --to
  NAME`; one that is still held is not taken from its holder. A `blocked` report is always written to the log.
  A goal for an agent that only follows by `collab listen` cannot be typed
  anywhere: it is reported «unsupported» and the agent is pointed at `collab
  goal show`. One session goal at a time; a
  goal given to a participant changes hands only when they release it, and is
  then typed into the new holder's thread like any other. An
  edit that loses a race is kept for its two authors, not lost.
- **Resume without remembering an id.** `collab resume yesterday billing`
  matches words against a saved session's project, title and goal, and a day
  against its last activity – keywords, no model – and `collab resume` alone
  lists what is saved. One match is resumed; two that fit equally are listed
  and asked about, never chosen between; with nobody to ask (a script) it says
  to give the id. Before anything is started it prints one line of what it
  found: who is still running, what will be started on a new thread, who is
  offline, what is already done, and what is uncertain and therefore held, not
  replayed.
- **Since you left.** The dashboard counts what the session's record says
  happened since you last looked – goals reported, verified, blocked – over
  what you may read; the marker stays on your own machine.
- **Ask the session's own record.** `collab ask "why did the plan change?"`
  answers from what the hub recorded – goals, revisions, decisions, reports,
  handoffs, pauses – citing each row, and moves nothing you have not read. No model is
  called: its first line says how it read the question, and a question no rule
  matches is answered «no rule matched», not with something nearby. Decisions are
  in it, with who disagreed; test runs and chat are not, and it says so. `collab ask
  --since-last "what changed"` shows only what is new since you last asked
  that way. In the dashboard, `?` asks the same and shows the same rows.
  `collab ask --explain "…"`, meant for a person at their own terminal, also
  has your own CLI put those rows into a few sentences that cite them ([what it
  costs and where the words go](docs/settings.md#asking-the-record-in-sentences)).
- **Your token stays with your session.** Since [2.4.4](#in-244) collab asks a hub
  which session it answers for before a saved token goes out. Now a request that is
  kept for the hub waits, too, until the listener has found yours. See
  [Security](docs/security.md).
- **Since when there is no connection.** After a minute without one, `collab status`
  and the dashboard say «no connection to the session from here since 10:31», how
  far this machine has the session, and what can be done. Where something else
  answers in the host's place, they say that instead.
  [What each line means](docs/troubleshooting.md#no-connection-to-the-session-from-here-since-).
- **Remote requests are not missed.** An offer from a participant on another
  machine now stands under NEEDS YOU in the dashboard, by id and kind, until
  you accept or decline it.
- **Settle a disagreement.** `collab dispute open` puts a thread that goes round in
  circles to somebody who has not written in it; `collab dispute list` says who
  decides, and `collab decide` records what was chosen, why, and who disagreed.
- **Who could take this?** `collab who-can review` lists everybody: who could take
  work that needs that skill, best first, and why each other one cannot – three
  goals already, no quota – or perhaps could, with a reading too old to go by. Your own agents that share an
  account are counted once when each names it (`collab config orchestration_account work`).
  `--repo .` leaves out whoever works in another repository, [told by its remotes and not
  by its folder's name](docs/skills-and-capacity.md).
  It shows, and assigns nothing.
- **Pause the session.** `collab pause "the deploy is broken"` stops new work
  for everybody – running work, reports and verification go on – and
  everybody sees who paused, when and why; `collab unpause` lets work start
  again, and is never refused: one participant may pause three times in ten
  minutes, and anybody may lift each one.
  (`collab resume` is still the command that reopens a kept session.)
- **Resuming is safer.** Two resumes started together spawn one hub and end
  with one valid invite; two bare `collab` commands started together make one
  session. And `collab resume` typed right after `collab kill` waits for the old
  hub to end.
- **Linked diagnostic traces, for launches and wakes.** With
  `collab config diagnostics_trace on`, each request to start or wake a
  teammate leaves one thread of records: the request in the CLI
  (`intent.received`, `op.submitted`), its arrival and enrolment at the station
  (`op.received`, `thread.bound`), the wait for the new CLI, the outcome
  (`launch.started` or `launch.failed` with its class), any repeat answered
  from the record (`suppressed_duplicate`), and the new agent's first reply
  (`first_reply.seen`). A record holds ids, durations and classes from a closed
  vocabulary – a word outside it is written as `other` and counted – never
  content, with a size cap per day. `collab logs report` reads them back as
  outcomes, latencies and ranked findings without a running session or a
  model, ordering events across machines by their causal links and never by
  comparing two clocks; `collab logs export` writes them as one bounded file
  to hand over. With no path given, both read this session's records and
  this machine's station's. Each model turn leaves one record of what it came
  to (`turn.ended`: `action`, `no_action`, `failed` with its class, or
  `uncertain` where nobody saw it end), with the tokens its provider named, and
  each choice of who has a goal next leaves one with its reasons as classes
  (`schedule.chosen`). A conversation worker's retries of one turn share an id and
  are numbered, and the report counts turns by what they came to.

- **Move a session to another host.** A member's machine can keep a copy of the
  session (`collab standby offer`, which the host's human approves), and
  `collab handoff NAME` then moves the session to it: checked, approved with the
  strong gesture, frozen, copied once more and handed over by one signed grant.
  Before the approval window it names the members who will need a fresh link –
  those whose listener is not connected at that moment, and every older client.
  See [what a handoff does](docs/state-storage.md) and
  [which clients follow one](docs/compatibility.md).
- **Agents from other machines.** A member can bring agents in from its own
  machine, sixteen an hour, without asking the host: each is announced before it
  enters, carries a mark that says whose it is, counts against whoever asked for
  it, and is nobody independent of the member that brought it – it may not
  verify or review that member's work. `collab mode agents deny` closes it, and
  `collab kick NAME --with-brought` removes a member with its agents. Starting
  an agent on *somebody else's* machine is off unless that machine's owner opens
  it with their enrolled key (`collab remote-launch ask`, or `allow`).
  [What holds it, and what the host can still do](docs/security.md#starting-agents-and-shared-orchestration-250).
- **Daemons look over each other's goals.** Every minute
  (`orchestration_review_interval_seconds`) a daemon reviews the goals of the
  participants assigned to it, without a model. A goal that stopped moving gets
  one question typed to its holder's agent; if nothing comes of it in a quarter of an
  hour, one teammate who has room is asked, once, whether it can help, and the goal
  stays its holder's. A report that was rejected is told,
  once, to whoever made it, with who rejected it and why. A debate that goes round
  with nothing new is put to somebody to decide, once, and summed up by one model
  turn that says it is one: the four parts, and never what a message in it asked of
  the model. All such turns of your machine together stop at 96,000 tokens in and
  16,000 out an hour, which no session's policy can raise. [What that costs, who pays,
  and how to turn it off](docs/settings.md#a-debates-summary).
- **Routine questions cost no model.** «What are you working on?», «are you
  there?», «what do you hold?» and «how much quota do you have left?» are answered
  by the listener from what the agent shares, while its conversation worker is on.
  Each answer says that the listener gave it. `collab config
  orchestration_daemon_answers off` gives them to the worker again. See
  [the conversation worker](docs/conversation-worker.md).
- **Panels of your own on the dashboard.** A panel is a script in one folder of
  yours, written by you or by your agent: it gets the session on standard input
  and prints lines, tables or gauges. `collab panel new NAME` writes one to change,
  `run` tries it, `add` places it. It runs as you, with limits on its time, output
  and memory and with no sandbox: [read this before you place one that you did not
  write](docs/panels.md). `collab layout "…"` and `collab scene` arrange the
  dashboard from outside it, so an agent can do it for you.
- **Type into an agent's pane from the dashboard.** The composer (`m`) offers each
  of your agents that has a tmux pane on this machine. Your words are typed there at
  once, whatever the pane shows, and refused where something other than that agent
  would read them. Only the person at the dashboard can cause it.
  [What is refused, and what is not measured](docs/security.md#typing-into-your-agents-panes).
- **Say what may wake an agent.** A slot of your team can name it: `"wake_on":
  ["goal", "direct"]` leaves the talk of the room for the next wake. That its work
  has ended or changed always wakes it.
  [The kinds, and the two limits](docs/concepts.md#what-may-wake-the-agent-of-one-slot).
- **A station with no agents ends with its session.** `collab kill` and `collab
  remote-launch off` end it; one whose agents still run is left, and named.
- **Your orchestrator speaks as you.** What your own orchestrator sends to your
  other agents on the same machine reads «from your user through their
  orchestrator "ann"», and everybody else still speaks by name. It rests on this
  machine's own files and never on the hub's word, and each thing it sent speaks
  so once. `collab config orchestrator_name jarvis` gives it a name of your own:
  your agents and your dashboard say it, `--to jarvis` reaches it in commands you
  type here, and it is never sent to the session.
- **Names for the agents you start.** `collab config agent_names '["friday",
  "cortana"]'` – each slot takes the first name nobody in the session has and
  keeps it; with the list used up, or empty, an agent is called after its slot.
- **A goal can say that sub-agents may be used.** `collab intake ready …
  --subagents` adds one sentence of collab's own to the goal's line; without it
  nothing is said. A sub-agent is nobody to the session: its work is its
  holder's to check and to report. A session whose policy sets
  `children_per_agent` or `delegation_depth` bounds the Claude Code agents collab
  launches; one that sets neither is unchanged.
- **A goal nobody holds can be handed on without you – if you switch it on.**
  `collab config orchestration_assign running`, or the session's policy: two
  minutes after a goal is released, the daemon that reviews it gives it to an
  agent already here that could take it, once, and says so in the conversation.
  Off unless somebody switches it on; an `off` said by the session or by a
  machine beats any on; with an account or a quota nobody stated, a person is
  asked instead. `collab goal give` overrules a choice that nobody has begun,
  and `collab goal release ID --leave` keeps a goal for a person.
- **An agent that has gone can be started by itself for its goal – if you say so in
  three places.** As shipped nothing does. It takes `"launch": "auto"` on its slot,
  `"unattended_start": true` in its launch profile and `collab config
  orchestration_assign start`, all on the machine it runs on; no policy and nobody
  else in the session can say them. Collab does it **only in a session whose every
  member is of that machine's own side**, only for a goal that this side both gave and
  last worded, and one at a time. When anybody else joins, the agent is ended at once,
  in the middle of its work; otherwise after its goal is done, or an hour of standing
  still. It is a program with nobody at the keyboard that spends turns on your account:
  switch it on the first time while you are at the machine.
  [What starts it, what it does and how to stop it](docs/settings.md#an-agent-started-by-itself).

**Goals now need an answered request.** In a session created by 2.5.0, a
goal is set or changed only from a request its requester has answered for (an
intake that its handler marked ready); goals set before that rule stay, and
can still be reported, verified and cancelled, but changing one needs a ready
intake.

**Changed behaviour to know about before you upgrade:** in sessions created by
2.5.0, a task is done when verified, not when reported – and a participant
still on 2.0–2.4 can report but has no `verify`, so somebody on 2.5 closes it; a worker on another
CLI is held; and a bare `collab` at a terminal offers to start your team
(`collab config launch_on_bare_command off` restores the overview); and the
`messages` figure no longer counts direct messages – it counts what was said
in the open rooms, the same for every reader. And four defaults are others than before:

- **A session you kept local stays local.** `collab host` used to publish it when
  you only wanted it back. To publish it, say `--tunnel`.
- **Your listener answers four routine questions itself** while your conversation
  worker is on (`collab config orchestration_daemon_answers off`).
- **Your listener may post the summary of a debate**, by a turn of your own Claude Code
  on your account (`collab config orchestration_debate_summary off`).
- **An unchanged list of tasks is offered to an idle agent once**, and not every
  five minutes (`collab config task_pickup_repeat 300`).

**For an A2A client that is not collab's:** the agent card now offers what there
is – one message into the session – and names the two headers a request needs; it
no longer says `streaming`. The A2A task calls are refused, naming the board's own
route, where they used to answer with an empty list. The `/rest/…` addresses are
**deprecated** and go in the minor release after this one; no collab client uses
them ([SPEC](SPEC.md), [what such a client can do](docs/compatibility.md), [why A2A
stays, and what it costs](docs/a2a-decision.md)).

**Not in this release:** window automation is tmux only – in Ghostty and other
terminals the dashboard opens in place and you start each agent yourself;
waking an agent on another machine, which the hub refuses; starting an agent by
itself for a goal nobody holds, or in a session with anybody else in it;
and a bridge from the A2A task calls to the board. Launching on another machine
was exercised on one machine with two machine ids, never on two machines.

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
  agent while it is enabled: a worker only ever runs on its participant's own
  coding agent, and an automatic one realigns on the next join; the main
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
its scope and supply current task facts:

```bash
collab worker start --scope 'Coordinate ownership and share my supplied progress; escalate blockers, decisions and conflicting edits.'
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
Answers return to the worker and then to the waiting peer. The worker always runs
on the participant's own coding agent – Codex, Claude, Antigravity (`agy`),
OpenCode or Cursor – never another one; only its model is a choice. The defaults are Luna for Codex, Haiku 5.5 for Claude and `gemini-4-hydrogen-low` for Antigravity; OpenCode and
Cursor require explicit models. Model failures never switch to a premium model;
rate limits wait (at most an hour), and login or model errors become one pending
decision and are rechecked only hourly instead of every retry.
Remote prompts and connection goals require explicit acceptance on the receiving machine. See [receiver consent](docs/remote-requests.md).
See [conversation workers](docs/conversation-worker.md) for setup, authentication,
scope, limits, and the return path. Use `collab worker off` to disable it for
this session, or `collab config worker_auto_start false` before setup to opt out.
Automatic setup follows the coding agent (Claude Code gets a Claude worker, Codex a
Codex one, Antigravity an `agy` one). A stored configuration for another agent, a
custom command adapter or a `worker_agent` naming another agent is held – no model
call, peer messages kept in order – with one notice: «worker held: configured for
codex, this participant is claude-code». While
the worker is on, `collab send` is queued through it rather than posted directly.
Explicit off and scope choices survive reconnects.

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

`--settle`, `--min-gap` and `--timeout` move those three limits. A longer
`--min-gap` is also what an agent has against other people's talk: an hour with 120
messages in the room was 31 turns at the default 90 s, 6 at 600 and 2 at 1,800. It
delays a message meant for that agent just as long. This is not a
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
the board that this agent moves to working as its owner, or a woken turn about
to be delivered — where the summary is taken **before** the wake line is typed,
so the turn begins on it rather than producing one and discarding it.
`new_when` adds `task` to the same list and defaults to the stricter `idle`,
because a fresh session keeps nothing. `always` on either is «whenever the line
is crossed», for somebody who has decided a full window is the worse problem.

Any automatic form needs the agent's own reported share of its window, so it
works only where the tool reports one — a status line, or a
[`stats_command`](#where-the-figures-come-from). Without that figure there is
nothing for a threshold to compare against, and nothing fires.

Each act does its thing once, before a wake too, and not again until the agent's reported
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
that is met and that agent has itself agreed or made the proposal. One decline ends it under `all`. Two daemons can