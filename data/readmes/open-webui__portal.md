## Portal

**Turn any device into a physical interface for your AI agents.**

<a href="https://github.com/open-webui/portal/blob/main/examples/README.md"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/open-webui/portal/main/.github/demo-dark.webp"><img src="https://raw.githubusercontent.com/open-webui/portal/main/.github/demo.webp" width="100%" alt="A home with Portal running in four rooms. Each request is typed into a prompt bar, then the camera glides to the screen that answers it: a morning briefing on the kitchen tablet, a project board on the office TV, train departures by the front door and an alarm clock on the bedside phone."></picture></a>

Most rooms already have a phone, tablet, laptop, or TV that can run Portal. No dedicated hardware or native app required. Chromecasts, e-ink displays and ESP32 screens [work too](GUIDE.md#screens-without-a-browser). Just tell your agent what you want and where you want it.

Finally, a job for that old tablet in your drawer. We have JARVIS at home.

Open Portal on any screen, then just ask.

> Show my morning briefing in the kitchen.<br>
> Put live departures by the front door.<br>
> Turn this chat into a live project board on the office TV.

That artifact you made in chat? It’s 65 inches now.

[Why Portal?](WHY.md) · [Browse examples](examples/README.md) · [Getting started](GUIDE.md)

### Try Portal

Run this demo only on an isolated network. For everyday use, [set your own keys](GUIDE.md#server-keys).

Paste this into an agent that can run terminal commands.

```text
Set up Portal for me using https://raw.githubusercontent.com/open-webui/portal/main/SETUP.md
```

Open the link your agent sends you and reply with the six-digit code. Once the world clock appears, you can [go fullscreen](GUIDE.md#fullscreen-and-installation) and [keep the screen awake](GUIDE.md#keep-the-screen-awake).

<details>
<summary><strong>Set it up yourself</strong></summary>

```sh
uvx oportal@latest --host 0.0.0.0 --admin-api-key open-sesame --api-key agent-007
```

1. Scan the terminal QR code with a phone on the same Wi-Fi, or open [Portal](http://localhost:8000) on your computer. Leave the six-digit code on screen.
2. On the computer, open [Admin](http://localhost:8000/admin) in a new tab and sign in with `open-sesame`.
3. Under **Devices**, find the matching code, name the browser `Kitchen` and click **Approve**.

</details>

### Connect your agent

If your agent can make HTTP requests, just point it at your Portal URL and give it an [agent API key](GUIDE.md#api-keys). Try this with the local demo.

```text
Use Portal at http://localhost:8000 to show a world clock on Kitchen.
Read /openapi.json and send agent-007 in the X-API-Key header.
```

**[MCP](GUIDE.md#mcp)** is also available by default. In Open WebUI or another MCP client, choose **Streamable HTTP**, append `/mcp` to your Portal URL, and use your agent key as the bearer token.

<details>
<summary><strong>Try six more prompts</strong></summary>

Paste any of these into your connected agent. Swap `Kitchen` for the name of your screen.

**Airport departures**

```text
Turn Kitchen into a split-flap departure board for Tokyo Haneda.
Show the next eight flights in local time with destination, flight
number, gate and status. Make boarding calls glow amber and delays
stand out in red. Use a live feed if available. Otherwise, label
the board “Simulation” and animate the flights as they depart.
```

**Live train arrivals**

```text
Show me the next trains at Rosslyn on Kitchen. Use Portal’s transit
board with its 3D map and live arrivals. Fetch the HTML below and
send it as the screen content, keeping the live feeds intact.
https://raw.githubusercontent.com/open-webui/portal/main/examples/transit-board/index.html
```

**A project board from this chat**

```text
Turn what we’ve discussed into a project board on Kitchen. Group
the work into Next, In progress and Done. Highlight the next
decision you need from me. Update the board as we work.
```

**Game night scoreboard**

```text
Make Kitchen a scoreboard for two teams. Let me tap either team’s
name to rename it and tap its score to add a point. Give me an Undo
button and celebrate the first team to reach 11 with confetti.
```

**Pick a design on the screen**

```text
Show me three clock designs side by side on Kitchen. Try a retro
flip clock, a Swiss railway clock and a neon digital clock. Wait
for me to tap one, then make my pick fill the screen and tell me
in this chat which one I chose.
```

**A quick announcement**

```text
Flash “Movie starts in 5 minutes” across the top of Kitchen for
10 seconds. Use an overlay so the screen underneath keeps running.
```

</details>

[Portal guide](GUIDE.md) · [Examples](examples/README.md) · [API keys](GUIDE.md#api-keys) · [Browser API](GUIDE.md#browser-api) · [API reference](http://localhost:8000/docs) · [Changelog](CHANGELOG.md)

[AGPL-3.0-only](LICENSE) © 2026 Open WebUI, Inc.
