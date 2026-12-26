<p align="center"><img src="docs/banner.jpg" width="100%" alt="XR, CONNECT AI LAB"></p>

<p align="center">
  <b>CONNECT AI LAB</b> · AI education for everyone<br>
  <a href="https://www.youtube.com/@CONNECT-AI-LAB">YouTube</a> · <a href="https://www.aicitybuilders.com/vibecoding">Course: Visual Vibe Coding</a> · <a href="README.ko.md">한국어</a>
</p>

# connect-ai-xr

**Say one sentence to your coding agent. Get an XR app that opens on Meta Quest, and in 3D on any computer or phone.**

```bash
npx --allow-git=root github:wonseokjung/connect-ai-xr install-skill
```

This line downloads from GitHub, so it needs [Git](https://git-scm.com).

Paste that line into Claude Code, Codex, Antigravity or Cursor and ask it to install. Then say: "Make me an XR app for my Quest, a showroom for my product." Needs [Node.js](https://nodejs.org) 18+. No API key, no game engine.

Free textbook (AI Night School XR, 7 prompts, in Korean): https://www.aicitybuilders.com/yahak/xr/

<p align="center">
  <img src="skill/assets/mascot/greet.gif" width="68" alt="XR Craftsman · Greet">&nbsp;
  <img src="skill/assets/mascot/build.gif" width="68" alt="XR Craftsman · Build">&nbsp;
  <img src="skill/assets/mascot/check.gif" width="68" alt="XR Craftsman · Check">&nbsp;
  <img src="skill/assets/mascot/done.gif" width="68" alt="XR Craftsman · Done"><br>
  <sub><b>Jang Yeong-sil · XR Craftsman</b> (CONNECT AI HQ PixelCrew) — gently animated pixel portrait that switches expression as it greets, designs, verifies, and launches your WebXR world.</sub>
</p>

<p align="center"><img src="docs/demo.gif" width="100%" alt="The orrery and xr-room apps running in a browser"></p>

## Five apps to start from

All drawn in code, no image or model files. Shown here on a laptop, no headset.

<table>
<tr>
<td width="50%" valign="top"><img src="docs/shots/orrery.jpg" width="100%" alt="Orrery"><br><b>orrery</b><br><sub>Planets turn on a wooden table. Pinch one and it plays its note.</sub></td>
<td width="50%" valign="top"><img src="docs/shots/xr-room.jpg" width="100%" alt="XR Room"><br><b>xr-room</b><br><sub>A glass panel turns the room to day, dusk or night.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/shots/product-showroom.jpg" width="100%" alt="Product Showroom"><br><b>product-showroom</b><br><sub>Your product's .glb or photo on a pedestal you can walk around.</sub></td>
<td width="50%" valign="top"><img src="docs/shots/ar-desk.jpg" width="100%" alt="AR Desk"><br><b>ar-desk</b><br><sub>Quest 3 / 3S: pinch a monitor, a plant or a clock onto your real desk.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/shots/gallery.jpg" width="100%" alt="Gallery"><br><b>gallery</b><br><sub>Hang your photos and walk through. Pinch the floor to jump there.</sub></td>
<td width="50%" valign="top"><b>It adapts to the device</b><br><sub>Quest 3 / 3S: AR and VR. Quest 2: VR. Computers and phones: the same scene in 3D.</sub></td>
</tr>
</table>

## Open it on Meta Quest in 3 steps

1. On your computer, same Wi-Fi as the headset:
   ```bash
   npx --allow-git=root github:wonseokjung/connect-ai-xr demo
   ```
2. In the Meta Quest Browser, type the `https://192.168...` address it prints (with the s). The first time, tap Advanced, then Proceed: it's your own computer.
3. Press Enter VR or Enter AR. Thumb and index finger together is a click.

If your computer asks about the firewall the first time, allow it.

## How your agent works with it

Your agent types the commands. You just talk.

1. Picks the app closest to what you asked and makes a new folder. `new`
2. Changes it the way you asked. Your photos and models just go in the folder.
3. Opens and tests it before you put the headset on: errors, whether it's light enough for a Quest, and a screenshot. `check`
4. Makes the address for your Quest. `serve`

Made a 3D page somewhere else, like Google AI Studio? Bring it in and your agent moves it onto this setup so it opens on the Quest.

<!-- team:start -->
## CONNECT AI LAB's AI Agent Team (14) · ELDO Browser

I build AI agents in the open, one by one. Grab the one you need, or browse and hire all 14 with [ELDO Browser](https://eldobrowser.com) and [`wonseokjung/eldo`](https://github.com/wonseokjung/eldo) (`npx --allow-git=root github:wonseokjung/eldo`).

<table>
<tr><td width="34%" valign="top"><b>ELDO Browser · Open-Source Hub</b><br><a href="https://eldobrowser.com"><code>eldobrowser.com</code></a> · <a href="https://github.com/wonseokjung/eldo"><code>eldo</code></a></td><td valign="top">The free Browser for AI Agents (Apple Notarized macOS &amp; Windows). Sign in once; AI agents work in isolated gold spaces and hand off auth and payments to you.</td></tr>
<tr><td width="34%" valign="top"><b>AI autonomous company HQ</b><br><code>connect-ai-autonomous-company</code></td><td valign="top">Local AI company OS connecting your life, AI agents, automations, and ELDO browser.</td></tr>
<tr><td width="34%" valign="top"><b>AI Developer Agent</b><br><a href="https://github.com/wonseokjung/connect-ai-developer"><code>connect-ai-developer</code></a></td><td valign="top">One sentence in, a service with sign-up, database, test payments, GitHub and deploy plans out.</td></tr>
<tr><td width="34%" valign="top"><b>AI Accounting Agent</b><br><a href="https://github.com/wonseokjung/connect-ai-accountant"><code>connect-ai-accountant</code></a></td><td valign="top">Receipts, 홈택스, card and bank in. A monthly sheet and a package for your tax accountant out.</td></tr>
<tr><td width="34%" valign="top"><b>AI Marketing Agent</b><br><a href="https://github.com/wonseokjung/connect-ai-marketer"><code>connect-ai-marketer</code></a></td><td valign="top">8 AI teammates handling replies, social listening and YouTube uploads 24/7 in your browser.</td></tr>
<tr><td width="34%" valign="top"><b>AI Writing Agent</b><br><a href="https://github.com/wonseokjung/connect-ai-writer"><code>connect-ai-writer</code></a></td><td valign="top">Give it one video or topic; it researches and writes platform posts in your voice, with pictures.</td></tr>
<tr><td width="34%" valign="top"><b>AI Business Analysis Agent</b><br><a href="https://github.com/wonseokjung/reversebusiness"><code>reversebusiness</code></a></td><td valign="top">Give it a website URL, and it breaks down how that business makes money and designs your version.</td></tr>
<tr><td width="34%" valign="top"><b>AI Image Agent</b><br><a href="https://github.com/wonseokjung/connect-ai-image"><code>connect-ai-image</code></a></td><td valign="top">Free-first local ComfyUI + FLUX or logged-in browser image series for every platform.</td></tr>
<tr><td width="34%" valign="top"><b>AI Presentation Agent</b><br><a href="https://github.com/wonseokjung/connect-ai-slides-web"><code>connect-ai-slides-web</code></a></td><td valign="top">Turn a few lines or an old PPT into a motion-first 3D web deck and a real PowerPoint (.pptx) file.</td></tr>
<tr><td width="34%" valign="top"><b>AI Web 3D Agent</b><br><a href="https://github.com/wonseokjung/connect-ai-three"><code>connect-ai-three</code></a></td><td valign="top">Say it, get an interactive Three.js 3D web page and a frame-exact film from one spec.</td></tr>
<tr><td width="34%" valign="top"><b>AI Motion Graphics Agent</b><br><a href="https://github.com/wonseokjung/connect-ai-motion"><code>connect-ai-motion</code></a></td><td valign="top">Give it a few lines of text, and it makes a 16:9 and 9:16 motion graphics video. No footage needed.</td></tr>
<tr><td width="34%" valign="top"><b>AI Video Editing Agent</b><br><a href="https://github.com/wonseokjung/connect-ai-video-motion"><code>connect-ai-video-motion</code></a></td><td valign="top">Give it your video, and it puts 80 body-aware motion graphics in the empty space around you.</td></tr>
<tr><td width="34%" valign="top"><b>AI XR Agent</b> · <b>this one</b><br><a href="https://github.com/wonseokjung/connect-ai-xr"><code>connect-ai-xr</code></a></td><td valign="top">Give it one sentence, and it makes a WebXR app for Meta Quest passthrough AR, VR, and desktop.</td></tr>
<tr><td width="34%" valign="top"><b>AI Product Photo Agent</b><br><a href="https://github.com/wonseokjung/connect-ai-product-photo"><code>connect-ai-product-photo</code></a></td><td valign="top">Drop phone product photos in a folder and get platform-ready studio shots keeping real sharp labels.</td></tr>
<tr><td width="34%" valign="top"><b>AI Localization Agent</b><br><a href="https://github.com/wonseokjung/connect-ai-localizer"><code>connect-ai-localizer</code></a></td><td valign="top">Rewrite your Korean post or subtitles natively for English, Japanese and Spanish in your own voice.</td></tr>
</table>
<!-- team:end -->

---

All commands: `npx --allow-git=root github:wonseokjung/connect-ai-xr help`. To see what your computer has: `doctor`.

License: MIT + Commons Clause. The code is open to read (source available) but not for resale. Use it, change it and share it for your own business and channel; the XR apps you make with it are yours. The one thing you can't do: sell this tool itself, or sell a paid service or course whose value comes entirely or mostly from it. The bundled three.js stays under its own MIT license. Details in [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).

How to build tools like this with your own AI agent: [Visual Vibe Coding](https://www.aicitybuilders.com/vibecoding).

<table><tr>
<td width="140" valign="top"><img src="docs/brand/jay.jpg" width="128" alt="AI Mentor Jay"></td>
<td valign="top"><b>Made by AI Mentor Jay</b> · CONNECT AI LAB<br>
I'll keep releasing AI agents as open source, one by one, and show how each one is built on YouTube and in the course.<br>
<a href="https://www.youtube.com/@CONNECT-AI-LAB">YouTube</a> · <a href="https://www.aicitybuilders.com/vibecoding">Visual Vibe Coding</a> · <a href="https://github.com/wonseokjung">More open source</a></td>
</tr></table>
