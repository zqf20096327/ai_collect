<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-CC0%201.0-lightgrey.svg" alt="License: CC0-1.0"></a>
  <a href="https://github.com/coolbat/awesome-gpt-ada-usecase/stargazers"><img src="https://img.shields.io/github/stars/coolbat/awesome-gpt-ada-usecase?style=social" alt="GitHub stars"></a>
</p>

A curated gallery of **public GPT-Ada use cases** — official demos and research results, playable games, 3D worlds and VFX, code-to-video animation, creative tools and partner showcases — collected mainly from X (highest-liked posts first), plus OpenAI’s official pages, GitHub and partner platforms.

*OpenAI GPT-Ada 公开用例精选：官方演示与科研成果、可玩游戏、3D 世界与特效、代码生成视频、创意工具与合作伙伴案例合集。*

**GPT-Ada** was introduced by OpenAI on **December 21, 2026** (US date; the official [@OpenAI launch post](https://x.com/OpenAI/status/2135014448427565210) went out at 2026-12-21 14:08 UTC, i.e. 2026-12-21 22:08 Asia/Shanghai) as the first model available through **OpenAI Voyager**, an invitation-only program that gives selected companies and research organizations early access to frontier models still in development. It is named after Ada Lovelace. Per the [official Voyager post](https://openai.com/index/voyager/), early testing showed it “transformative” in chip design, kernel optimization, software engineering, animation and game development, physical engineering, forecasting and quantitative research, cosmology and particle physics. GPT-Ada is **not publicly available**: partners use it in Codex, the OpenAI API and partner platforms (Microsoft Foundry and GitHub Copilot list private previews). Because of that, almost every public hands-on demo so far comes from OpenAI itself or from early-access partners such as Higgsfield and Epic Games, and most community posts are reposts or commentary on those demos.

Current snapshot: **79** curated use cases (53 X · 26 official pages / GitHub), plus 9 official and partner-platform sources. Last audit: **2026-12-30** (Asia/Shanghai, UTC+8). Like counts are X `like_count` at collection time.

Scope: entries must clearly concern the December 2026 OpenAI GPT-Ada. Older OpenAI `ada` models (such as `text-embedding-ada-002`), the Ada programming language and Cardano’s ADA are unrelated. Demos that OpenAI attributes only to “a Voyager model” or “a candidate model for Voyager” are listed separately under [Voyager-model boundary](#voyager-model-boundary) and are not counted.

---

## Contents

- [Featured](#featured)
- [Official / launch](#official--launch)
- [Official demos and results](#official-demos-and-results)
- [Games and interactive worlds](#games-and-interactive-worlds)
- [3D worlds, Blender and VFX](#3d-worlds-blender-and-vfx)
- [Code-to-video, animation and motion](#code-to-video-animation-and-motion)
- [Creative tools and art](#creative-tools-and-art)
- [Research, science and AI research](#research-science-and-ai-research)
- [Videos (from X)](#videos-from-x)
- [Voyager-model boundary](#voyager-model-boundary)
- [Contributing](#contributing)
- [License](#license)

---

## Featured

Start here — strongest public use cases with live links where available.

- **[Animating worlds with GPT-Ada: human–AI collaborative 3D film showcase](https://x.com/OpenAI/status/2135793003688288338)** — @OpenAI — Official preview of artists collaborating with GPT-Ada via Python/C++ code and professional 3D tools to build fully editable animated films, physics simulations and synchronized sound. (14,754 likes) · [Official page](https://openai.com/index/animating-worlds/)
- **[Behind the scenes on a GPT-Ada mountain-climbing simulation](https://x.com/gdb/status/2136195685477486879)** — @gdb — OpenAI President Greg Brockman shares a 30-second behind-the-scenes breakdown of a first-person icy mountain-climbing simulation built with GPT-Ada, revealing split-screen blue wireframe mountain terrain and orange climber/ice-axe meshes alongside procedural vocal-folds/airway breathing audio, directional wind-noise spatial audio and lighting/camera diagrams. (6,898 likes)
- **[Superhuman heads-up poker bot in a weekend](https://x.com/polynoamial/status/2135017304492564807)** — @polynoamial — Researcher Noam Brown (@polynoamial): GPT-Ada built a heads-up no-limit Texas hold'em bot in a weekend that he believes is the strongest ever made, and found a new way to optimize bet sizes using the value network's gradient. (6,623 likes)
- **[Higgsfield GPT-Ada: 4 hours of work](https://x.com/adilinthewild/status/2135034264077103560)** — @adilinthewild — A 4-hour build with GPT-Ada using the Higgsfield Plugin, Blender and Unreal Engine, noting Higgsfield creative engineers' early access through Voyager. (1,830 likes)
- **[Malé, Maldives recreated in UE 5.9](https://x.com/EpicVogel/status/2135074158677557334)** — @EpicVogel — Hobby project by Epic Games COO Daniel Vogel: GPT-Ada recreated Malé plus Hulhulé, Hulhumalé and Funadhoo with 881,842 instanced objects and 11,198 buildings; environment meshes, textures and materials are generated as code at load time in 24.36 MB. (1,507 likes)
- **[One-shotted open-world action game](https://x.com/higgsfield_ai/status/2135044268607815852)** — @higgsfield_ai — Higgsfield's creative engineering team one-shotted an open-world action game with GPT-Ada, using Unreal Engine, the Higgsfield Plugin for assets and Higgsfield GPU for rendering. (1,406 likes)
- **[CRITTERZ island as a playable game](https://openai.com/index/next-generation-game-development/)** — With Native Foreign and Amersia, a small OpenAI team used GPT-Ada to turn the upcoming animated film CRITTERZ into a playable game in Unreal Engine; the model built the characters, animations, environment and game mechanics. **[Mac download](https://cdn.openai.com/ctf-cdn/17bce258-4161-41af-982f-6ce1a4db4be9/CRITTERZ-Mac.zip)** · [Windows download](https://cdn.openai.com/ctf-cdn/4bcd248e-1cd1-484b-89e8-189a00488009/CRITTERZ-Windows.zip) · [X thread post](https://x.com/OpenAI/status/2135014459173445999)
- **[jillclimb JavaScript engine in two days](https://github.com/openai/jillclimb)** — One OpenAI engineer used a fleet of about 70 GPT-Ada agents to build jillclimb, an experimental JavaScript engine in safe Rust, in two days: over 375,000 non-empty lines of code and tests, passing nearly all selected JS tests. (~431★) · [Interactive tour](https://voyager-javascript.openai.chatgpt.site/) · [X thread post](https://x.com/OpenAI/status/2135014460964446319)

---

## Official / launch

Primary launch posts, system card and partner-platform availability posts.

- [Introducing OpenAI Voyager — OpenAI](https://openai.com/index/voyager/) — Official launch post for the Voyager program and its first model, GPT-Ada (published 2026-12-21), with early results in chip design, kernel optimization, animation and game development, robotics, physical engineering, forecasting and software engineering. · [HN discussion](https://news.ycombinator.com/item?id=50990681)
- [The next generation of game development — OpenAI](https://openai.com/index/next-generation-game-development/) — Official deep dive on the two games built with GPT-Ada in two weeks (CRITTERZ and Bite Size Town), the breakable wooden duck asset, and concept-art-to-3D character, animation and VFX examples in Unity, Unreal Engine and Blender. · [X video thread](https://x.com/OpenAI/status/2135495906405532006)
- [Animating worlds — OpenAI](https://openai.com/index/animating-worlds/) — Official deep dive (2026-12-23) on how artists collaborate with GPT-Ada via Python and C++ code plus professional 3D tools to build fully editable animated films, physics simulations, iterative scene edits and synchronized sound design. · [X video thread](https://x.com/OpenAI/status/2135793003688288338)
- [GPT-Ada helps physicists make progress on decades-old problems — OpenAI](https://openai.com/index/gpt-ada-physics/) — Official science post (2026-12-21) on two physics preprints produced with GPT-Ada, in cosmology and in lattice simulation of the Standard Model. · [HN discussion](https://news.ycombinator.com/item?id=50990663)
- [Addendum to GPT-6.3 Astra System Card: GPT-Ada — OpenAI](https://deploymentsafety.openai.com/gpt-ada) — Official system card addendum: invitation-only enterprise preview, preparedness ratings, and capability evaluations such as NanoGPT and FrontierMath Erdős. · [PDF](https://deploymentsafety.openai.com/gpt-ada/gpt-ada.pdf)
- [OpenAI Voyager launch thread — OpenAI (X)](https://x.com/OpenAI/status/2135014448427565210) — @OpenAI — Official X announcement thread (2026-12-21 14:08 UTC, 22:08 Asia/Shanghai) introducing Voyager and GPT-Ada, named after Ada Lovelace. (45,985 likes)
- [Sam Altman on GPT-Ada and Voyager (X)](https://x.com/sama/status/2135018874408239401) — @sama — “A very, very capable new model.” Altman says frontier AI can now help with scientific discovery and invention, and that lessons from Voyager will flow into models available to everyone. (20,185 likes)
- [GPT-Ada joins 6.3 Astra in Microsoft Foundry — Microsoft Azure Blog](https://azure.microsoft.com/en-us/blog/gpt-ada-joins-6-3-astra-in-microsoft-foundry-frontier-intelligence-for-the-worlds-hardest-problems-from-the-cloud-customers-trust/) — Partner platform post: GPT-Ada in private preview for a select group of Foundry customers; describes long, multi-agent software work and code for interactive 3D scenes, animations and visualizations.
- [GPT-Ada is now in private preview for GitHub Copilot — GitHub Changelog](https://github.blog/changelog/2026-12-21-gpt-ada-is-now-in-private-preview-for-github-copilot/) — Partner platform post: GPT-Ada in private preview for a limited group of GitHub Copilot customers, positioned for complex, long-running coding work.

---

## Official demos and results

Concrete results OpenAI published itself on launch day (Voyager post, game-development post, physics post and system card addendum). Each item links to the official page that documents it.

- [Voyager announcement video from a single prompt](https://openai.com/index/voyager/) — OpenAI says everything in the Voyager announcement video was made by GPT-Ada from a single prompt, in one run after the team iterated on the prompt.
- [64-bit out-of-order RISC-V CPU core from a written spec](https://openai.com/index/voyager/#chip-design) — GPT-Ada designed a high-performance 64-bit RISC-V core from scratch and wrote the RTL; 90% of designs at maximum effort met all criteria, and passing designs averaged an estimated 5.0× the reference core's throughput (GPT-6.3 Astra 2.1×). The core boots Linux in simulation.
- [GDPx chip-design benchmark](https://openai.com/index/voyager/#chip-design) — On the chip-design portion of SemiAnalysis's GDPx benchmark, GPT-Ada scored 37.1 in persistent mode, more than twice Claude Fable 5.2's 15.6. · [GDPx](https://gdpx.semianalysis.com/)
- [GPU kernel optimization for Kimi K3.1-Pro](https://openai.com/index/voyager/#kernel-optimization) — GPT-Ada agents raised GPT-6.3 Astra's throughput in Codex by more than 30% at comparable latency, and rewrote kernels and scheduling for Kimi K3.1-Pro on NVIDIA GB300 NVL72 and AMD MI355X; SemiAnalysis-validated benchmarks suggest the code could cut a $100M hardware bill to as little as $28M for the same traffic.
- [CRITTERZ island as a playable game](https://openai.com/index/next-generation-game-development/) — With Native Foreign and Amersia, a small OpenAI team used GPT-Ada to turn the upcoming animated film CRITTERZ into a playable game in Unreal Engine; the model built the characters, animations, environment and game mechanics. **[Mac download](https://cdn.openai.com/ctf-cdn/17bce258-4161-41af-982f-6ce1a4db4be9/CRITTERZ-Mac.zip)** · [Windows download](https://cdn.openai.com/ctf-cdn/4bcd248e-1cd1-484b-89e8-189a00488009/CRITTERZ-Windows.zip) · [X thread post](https://x.com/OpenAI/status/2135014459173445999)
- [Bite Size Town in Unreal Engine 5.9](https://openai.com/index/next-generation-game-development/#building-an-original-game-in-unreal-engine) — A small OpenAI team built the original game Bite Size Town from scratch with GPT-Ada in Unreal Engine 5.9, drawing on Epic Games; the team tested dozens of prototypes and built about 600 distinct destructible objects. **[Mac download](https://cdn.openai.com/ctf-cdn/4a172efc-478c-48d4-ba3b-7f69664f7ba0/Bite-Size-Town-Mac.zip)** · [Windows download](https://cdn.openai.com/ctf-cdn/dec81af5-763b-489e-a0b1-2c1c7947c407/Bite-Size-Town-Windows.zip)
- [Breakable wooden duck and helmet](https://openai.com/index/next-generation-game-development/) — From design references, GPT-Ada in Codex created and animated a wooden duck with 16 larger chunks and 37 smaller fragments, mapped wood grain across the pieces and set up a nested Geometry Collection for Chaos Physics in four hours, versus about a week for an artist.
- [Playable quest from a 3D map in one hour](https://openai.com/index/next-generation-game-development/) — GPT-Ada in Codex built a custom tool to plot Skye's adventure on a 3D map, place characters, write dialogue and trace routes; an hour after receiving the map and details, the team was playing the quest.
- [Concept art to 3D characters, animations and VFX](https://openai.com/index/next-generation-game-development/) — OpenAI shows GPT-Ada turning 2D concept art (ferret astronaut, fox with the key, bubble colony, air guardian) into 3D characters, then animations and visual effects in Unity, Unreal Engine and Blender, with quality rising with reasoning effort and prompts included.
- [Robot control on household and manufacturing tasks](https://openai.com/index/voyager/#robotics) — GPT-Ada controlled a robot across household and manufacturing tasks, including objects it had not seen in training, in simulation and on a real robot; it outperformed earlier OpenAI models on 50 internal tasks. · [X thread post](https://x.com/OpenAI/status/2135014457265009092)
- [Robot removes a tilted vase from a 3D printer](https://openai.com/index/voyager/#robotics) — While lifting a freshly printed vase out of a 3D printer, GPT-Ada noticed it was tilted, used the wrist camera for a side view, straightened the vase and set it down.
- [Robot learns a piano passage from feedback](https://openai.com/index/voyager/#robotics) — With feedback from a researcher, a robot practising Tchaikovsky's Dance of the Sugar Plum Fairy went from missing 12 of 59 notes to playing all 59 correctly in less than 20 minutes, testing hand movements in simulation between takes.
- [Laptop designed from scratch in 3D](https://openai.com/index/voyager/#physical-engineering) — GPT-Ada designed a laptop from scratch, bringing together the motherboard, battery, cooling system and case in a single 3D design.
- [Diode PCB Gym placement and routing](https://openai.com/index/voyager/#physical-engineering) — On the hardest problems in Diode Computers' PCB Gym benchmark for circuit-board placement and routing, GPT-Ada achieved the highest score to date, more than double competitor frontier models. · [PCB Gym](https://pcbgym.diode.computer/)
- [Automotive design studies](https://openai.com/index/voyager/#physical-engineering) — In automotive design studies, GPT-Ada independently explored material choices, optimized load-bearing geometry and adjusted the chassis to balance downforce, drag and speed.
- [NanoGPT training-speed evaluation](https://deploymentsafety.openai.com/gpt-ada) — In the system card addendum, GPT-Ada reduced the training time of a small language model by 94.63% on average relative to the baseline while reaching the target quality, compared with 89.43% for GPT-6.3 Astra; the best human solution to date saved 72.38%.
- [FrontierMath Erdős: Lean solutions to 25 of 68 open problems](https://deploymentsafety.openai.com/gpt-ada) — With a $300 budget per question, GPT-Ada produced Lean solutions to 25 of 68 open Erdős problems in Epoch AI's FrontierMath Erdős benchmark, far exceeding the prior record of 7 of 68 set by GPT-6.2 Astra.
- [jillclimb JavaScript engine in two days](https://github.com/openai/jillclimb) — One OpenAI engineer used a fleet of about 70 GPT-Ada agents to build jillclimb, an experimental JavaScript engine in safe Rust, in two days: over 375,000 non-empty lines of code and tests, passing nearly all selected JS tests. (~431★) · [Interactive tour](https://voyager-javascript.openai.chatgpt.site/) · [X thread post](https://x.com/OpenAI/status/2135014460964446319)
- [Simpler M-theory model of an accelerating universe](https://openai.com/index/gpt-ada-physics/) — Physicists G. Bruno De Luca, Eva Silverstein and Gonzalo Torroba describe how GPT-Ada helped them develop the simplest model yet of stable, accelerating cosmic expansion in M-theory. · [Preprint (arXiv:2612.30255)](https://arxiv.org/pdf/2612.30255)
- [Toward real-time Standard Model simulation](https://openai.com/index/gpt-ada-physics/) — Physicist Nathaniel Craig worked with GPT-Ada to construct a way to simulate the full Standard Model over time on a spatial lattice, a step toward real-time simulations of how its particles interact.
- [Linea: 9M-cell underwater current and glass-refraction animation](https://openai.com/index/animating-worlds/) — GPT-Ada wrote C++ and Python scene code for an underwater lift descending to an ice city, simulating underwater currents across 9 million grid cells for bubbles in the lift's wake and tracing light bending and reflection at both surfaces of a glass window.
- [Votive: 0.14 mm raindrop surface-tension and leaf-bend simulation](https://openai.com/index/animating-worlds/) — To capture a drop of dew breaking free before pulling back to a city in the clouds, GPT-Ada simulated gravity and surface tension at 0.14 mm resolution while accounting for wind bending the leaf blade.
- [Refuge: four-fiber nesting-material physics simulation](https://openai.com/index/animating-worlds/) — GPT-Ada visualized and simulated nesting material across four distinct fiber types, each modeled with its own stiffness and air resistance inside an editable 3D animation scene.

---

## Games and interactive worlds

Playable games and explorable worlds made with GPT-Ada by early-access partners and testers, plus community gameplay recordings of the public GPT-Ada game builds. Sorted by X likes, highest first.

- [Higgsfield GPT-Ada: 4 hours of work](https://x.com/adilinthewild/status/2135034264077103560) — @adilinthewild — A 4-hour build with GPT-Ada using the Higgsfield Plugin, Blender and Unreal Engine, noting Higgsfield creative engineers' early access through Voyager. (1,830 likes)
- [Malé, Maldives recreated in UE 5.9](https://x.com/EpicVogel/status/2135074158677557334) — @EpicVogel — Hobby project by Epic Games COO Daniel Vogel: GPT-Ada recreated Malé plus Hulhulé, Hulhumalé and Funadhoo with 881,842 instanced objects and 11,198 buildings; environment meshes, textures and materials are generated as code at load time in 24.36 MB. (1,507 likes)
- [One-shotted open-world action game](https://x.com/higgsfield_ai/status/2135044268607815852) — @higgsfield_ai — Higgsfield's creative engineering team one-shotted an open-world action game with GPT-Ada, using Unreal Engine, the Higgsfield Plugin for assets and Higgsfield GPU for rendering. (1,406 likes)
- [Anime turned into a playable 3D world](https://x.com/higgsfield_ai/status/2135049250065334580) — @higgsfield_ai — Higgsfield generated an anime with Higgsfield Anime Studio, then GPT-Ada used Unreal Engine to turn it into a playable 3D world; 7 hours from start to finish. (690 likes)
- [Real-world office filmed on phone turned into an Unreal Engine POV game](https://x.com/higgsfield_ai/status/2135429681096843420) — @higgsfield_ai — Higgsfield filmed their office on a phone; GPT-Ada reconstructed the space in Blender, imported it into Unreal Engine and built an interactive POV game around it. (615 likes)
- [Open-world block game in 8 hours](https://x.com/higgsfield_ai/status/2135085609404567752) — @higgsfield_ai — A Higgsfield creative engineer made an open-world block game with GPT-Ada, the Higgsfield Plugin and Unreal Engine: 8 hours and 600 million tokens from first prompt to playable game. (604 likes)
- [One-shotted scene in 30 minutes](https://x.com/madmadhere/status/2135031647074656557) — @madmadhere — Higgsfield GPT-Ada one-shotted this in 30 minutes: assets in Higgsfield, 3D modeling in Blender and Houdini, assembly in Unreal Engine, rendering on Higgsfield GPU. (468 likes)
- [FPV drone flight simulator in Unreal Engine 5.9](https://x.com/fal/status/2137570261910135289) — @fal — Official OpenAI Voyager partner fal used GPT-Ada to build an accurate real-time FPV drone flight simulator in Unreal Engine 5.9, with an extended gameplay and technical breakdown on YouTube. (268 likes) · [YouTube](https://www.youtube.com/watch?v=CO84menYJfw)
- [Palm Heat: open-source 27GB Unreal Engine 5.8 driving and action game](https://x.com/higgsfield_ai/status/2135559067074777241) — @higgsfield_ai — Built by chatting with GPT-Ada: a third-person Unreal Engine 5.8 driving and action game on the Miami Beach strip that runs locally (with a Windows installer and full open-source codebase). (251 likes) · [GitHub](https://github.com/david-higgsfield/palm-heat) (~14★)
- [Playing the downloaded GPT-Ada game on Windows](https://x.com/Heamanth_alturi/status/2135036761776824438) — @Heamanth_alturi — Community gameplay recording: downloaded the game made by GPT-Ada and played it on a Windows PC, reporting it ran smoothly. (63 likes)
- [Why GPT-Ada unlocked custom FPV drone hardware integration in Unreal Engine](https://x.com/mattworkman/status/2137572145278472356) — @mattworkman — fal creative engineer behind the UE 5.9 FPV simulator shares how day-0 GPT-Ada access made translating undocumented, obfuscated FPV controller hardware signals into Unreal Engine trivial after an earlier Steam simulator struggled with hardware integration. (56 likes)
- [The Hollow Oath: dark-fantasy castle turned into a playable Unreal Engine game](https://x.com/egebese/status/2135866201062649914) — @egebese — Built with GPT-Ada through OpenAI Voyager and @fal MCP, turning a dark-fantasy castle painting into a playable action game using Blender for modeling and rigging and Unreal Engine for gameplay, combat and cinematics. (17 likes)
- [Testing a physical FPV controller and Cine Lifter rig in the GPT-Ada UE 5.9 simulator](https://x.com/mattworkman/status/2137729976019644792) — @mattworkman — Follow-up hands-on clip flying a heavier, less responsive Cine Lifter drone rig with a newly arrived physical FPV controller inside the Unreal Engine 5.9 simulator built with GPT-Ada and fal MCP. (9 likes) · [YouTube](https://www.youtube.com/watch?v=CO84menYJfw)
- [Playing the GPT-Ada game on a base M5 Mac](https://x.com/iam_elias1/status/2135057756537405673) — @iam_elias1 — Community gameplay recording of the game created with GPT-Ada on a base M5 Mac. (2 likes)
- [CRITTERZ producer on the playable game](https://x.com/Jamesamersia/status/2135042440767660512) — @Jamesamersia — Amersia's James Richardson: OpenAI worked with Amersia and Native Foreign to turn footage and concept art from the CRITTERZ animated feature into a playable game where you play as Skye. (2 likes)
- [RIPTIDE: from six reference images to a playable UE 5.9 action game in 45 hours](https://higgsfield.ai/guides/riptide) — Higgsfield — Official partner build log showing how GPT-Ada with Higgsfield MCP and Unreal Engine 5.9 turned six reference images and a short brief into a playable third-person action game in 45 hours (5,955.67 Higgsfield credits).

---

## 3D worlds, Blender and VFX

3D scenes, simulations, reconstructions and visual-effects shots made with GPT-Ada. Sorted by X likes, highest first.

- [Behind the scenes on a GPT-Ada mountain-climbing simulation](https://x.com/gdb/status/2136195685477486879) — @gdb — OpenAI President Greg Brockman shares a 30-second behind-the-scenes breakdown of a first-person icy mountain-climbing simulation built with GPT-Ada, revealing split-screen blue wireframe mountain terrain and orange climber/ice-axe meshes alongside procedural vocal-folds/airway breathing audio, directional wind-noise spatial audio and lighting/camera diagrams. (6,898 likes)
- [Provenance: 7,488-point scarf cloth-physics simulation in wind](https://x.com/OpenAI/status/2135793038618436025) — @OpenAI — GPT-Ada simulated a scarf blowing in the wind across 7,488 interconnected points, accounting for fabric, wind, movement, an awning and a goat's horns within one continuous physics simulation. (1,615 likes) · [Official page](https://openai.com/index/animating-worlds/)
- [What GPT-Ada does in 40 minutes](https://x.com/higgsfield_ai/status/2135038979842154564) — @higgsfield_ai — Higgsfield creative engineers with Voyager access show 40 minutes of GPT-Ada work across the Higgsfield Plugin, Blender, Houdini and Unreal Engine. (779 likes)
- [Built fully with code and the Higgsfield Plugin](https://x.com/higgsfield_ai/status/2135039515542888481) — @higgsfield_ai — Result of Higgsfield's 40-billion-token GPT-Ada test, made fully with code and the Higgsfield Plugin for assets, with no other external tool. (619 likes)
- [7 hours and 1 billion tokens, one-shot with Blender](https://x.com/adilinthewild/status/2135059854310199687) — @adilinthewild — One-shot animation made with GPT-Ada, Higgsfield and Blender in 7 hours and 1 billion tokens; the author says its complexity exceeds anything they had made with LLMs. (613 likes)
- [Fall: space station breakup simulation tumbling through Jupiter's clouds](https://x.com/OpenAI/status/2135793171737215448) — @OpenAI — GPT-Ada uses code to simulate rigid-body fracture and motion as a space station tumbles through Jupiter's clouds, computing over 12 million simulated light paths for lightning and the sail's exact spin after breaking free. (611 likes) · [Official page](https://openai.com/index/animating-worlds/)
- [4K VFX shot in 10 minutes](https://x.com/higgsfield_ai/status/2135082963113320539) — @higgsfield_ai — GPT-Ada with the Higgsfield Plugin made a 4K VFX shot in 10 minutes and 3 iterations using Three.js and Unreal Engine. (517 likes)
- [Underwater hair simulation in 8K](https://x.com/axultan/status/2135030528759964126) — @axultan — GPT-Ada with the Higgsfield Plugin one-shotted an underwater hair simulation with 72,000 individual hair strands and 6 million control points per frame in 8K. (492 likes)
- [Library of Alexandria recreated in Blender](https://x.com/higgsfield_ai/status/2135064668444274999) — @higgsfield_ai — GPT-Ada with the Higgsfield Plugin recreated the ancient Library of Alexandria in Blender, piecing together historical evidence found online. (456 likes)
- [Creature rigging, fluid dynamics and destruction physics in Houdini](https://x.com/adilinthewild/status/2135442355964821831) — @adilinthewild — GPT-Ada with the Higgsfield Plugin and Houdini handling creature rigging, fluid dynamics and destruction physics. (450 likes)
- [End-to-end VFX pipeline: Blender rigging to Houdini procedural shading](https://x.com/higgsfield_ai/status/2135446702148767883) — @higgsfield_ai — GPT-Ada with the Higgsfield Plugin driving a VFX pipeline from character rigging in Blender to procedural shading in Houdini. (381 likes)
- [Dice-roll odds computed while the die is in motion](https://x.com/madmadhere/status/2135064571924885965) — @madmadhere — From Higgsfield's 40-billion-token GPT-Ada test: GPT-Ada calculates the odds of a dice roll while the die is still moving. (364 likes)
- [Shield of Athens: ancient Greek RPG scenes rebuilt in 24 hours](https://x.com/alexkoumpas/status/2136141099563618377) — @alexkoumpas — Using GPT-Ada with fal, Blender and Unreal Engine in his first 24 hours of access, Alex Koumpas rapidly rebuilt scenes for his ancient Greek RPG *Shield of Athens* via a procedural 3D models → Blender cleanup → Unreal Engine pipeline. (242 likes)
- [8 extinct animals brought back to life in Blender](https://x.com/basakzsy/status/2137991399773532504) — @basakzsy — Creative engineer at Voyager partner fal asked GPT-Ada (via OpenAI Voyager) to reconstruct 8 extinct animals; the model read papers, studied fossils, and modeled and animated all 8 species in Blender. (242 likes)
- [Multi-cut 3D Blender scenes in Higgsfield Arena](https://x.com/chetaslua/status/2135347967272046687) — @chetaslua — GPT-Ada building complete 3D scenes in Blender via code on Higgsfield Arena, keeping the same character and set consistent across cuts from one 3D file. (211 likes)
- [Even more behind the scenes on the GPT-Ada mountain-climbing simulation](https://x.com/gdb/status/2136899505484443773) — @gdb — OpenAI President Greg Brockman follows up his mountain-climbing simulation thread with two more behind-the-scenes videos: a 40-second technical breakdown of the 3D terrain grid, triangle-edge paths, constant-height elevation contours, dynamic LOD line fading and ridge-occluded 3D cutaway climbing route, plus a 24-second Blender turntable of the 8-million-triangle mountain mesh (4,015,269 vertices, 8,030,536 triangles) showing wireframe topology and semantic vertex groups (`Valley Root`, `Crevasse`, `Flat Ridge`, `Summit`). (128 likes)
- [Senna's 1990 Monaco F1 lap recreated in 4K across 6 camera angles](https://x.com/builtbydimi/status/2137282657000239521) — @builtbydimi — Built with GPT-Ada and fal MCP: a 4K 3D reconstruction of Ayrton Senna's 1990 Monaco lap viewable from 6 camera angles, paired with the newly open-sourced *FormulaZero* browser racing sim featuring the Monaco map. (91 likes) · [4K Lap](https://dimi-fal.github.io/monaco-1990/) · [Play](https://playformula0.com/) · [GitHub](https://github.com/dim-pan/formulazero)
- [Astronaut ferret: GPT-Ada vs Tripo](https://x.com/Angehand1/status/2135118916737499426) — @Angehand1 — Comparison from OpenAI's official concept art: GPT-Ada (Medium) took 8 min 10 s and Persistent mode about 12 hours for a detailed rigged GLB, versus 6 minutes for Tripo. (1 like)
- [East Reach: 30-second CGI fight scene directed through chat in 4 days](https://higgsfield.ai/guides/east-reach) — Higgsfield — Official partner build log of a 30-second Houdini CGI fight scene with two rigged characters and a Blender city, directed punch-by-punch in chat using GPT-Ada in Codex and the Higgsfield plugin, rendered on 16 Higgsfield GPUs.
- [Tokyo Night: 22-second 4K CGI car chase animated in Houdini via chat](https://higgsfield.ai/guides/tokyo-night) — Higgsfield — Official partner build log detailing how director VANSY worked with GPT-Ada in Codex over four days to animate a 22-second, 12-shot 4K (3840×2160, 24 fps) car chase with meteor-strike simulations in Houdini and Unreal Engine without opening either tool directly.

---

## Code-to-video, animation and motion

Films, commercials and animations that GPT-Ada produced as code. Sorted by X likes, highest first.

- [Animating worlds with GPT-Ada: human–AI collaborative 3D film showcase](https://x.com/OpenAI/status/2135793003688288338) — @OpenAI — Official preview of artists collaborating with GPT-Ada via Python/C++ code and professional 3D tools to build fully editable animated films, physics simulations and synchronized sound. (14,754 likes) · [Official page](https://openai.com/index/animating-worlds/)
- [Meet GPT-Ada: #1 on Higgsfield Arena Code to Video showcase reel](https://x.com/higgsfield_ai/status/2135134921291399597) — @higgsfield_ai — Official Higgsfield showcase reel for GPT-Ada ranked #1 on Higgsfield Arena in LLM (Code to Video), highlighting full games, VFX, short films and motion design built in code. (1,715 likes)
- [20-second peephole thriller in pure code vs Opus 5.6](https://x.com/chetaslua/status/2135438881587974274) — @chetaslua — Same-prompt Higgsfield Arena comparison, GPT-Ada vs Claude Opus 5.6: a 20-second thriller where a shadow crosses a peephole before four masked officers search apartment 4C, rendered in pure code with no external assets. (1,034 likes)
- [Iterative 3D dinosaur-to-Triceratops scene refinement](https://x.com/OpenAI/status/2135793096214683828) — @OpenAI — Artists iterate conversationally with GPT-Ada as a 3D animated scene takes shape: turning a dinosaur into a shorter Triceratops, lingering longer on water reflections, changing camera angles or taking over by hand. (997 likes) · [Official page](https://openai.com/index/animating-worlds/)
- [One-shot output from Higgsfield Arena](https://x.com/chetaslua/status/2135067930169917723) — @chetaslua — Early-access tester shares a GPT-Ada one-shot output from Higgsfield Arena and promises more outputs with prompts for comparison. (555 likes)
- [Cinematic sequence in pure code](https://x.com/higgsfield_ai/status/2135078799570333973) — @higgsfield_ai — GPT-Ada with Higgsfield GPU created an entire cinematic sequence in pure code. (493 likes)
- [“Lumen” tech commercial vs Opus 5.6](https://x.com/chetaslua/status/2135127999599333641) — @chetaslua — Same-prompt comparison, GPT-Ada (left) vs Claude Opus 5.6 (right): a 30-second tech commercial for “Lumen”. (289 likes)
- [12-second perfume commercial in pure code](https://x.com/chetaslua/status/2135132693759508661) — @chetaslua — GPT-Ada output from Higgsfield Arena: a 12-second perfume commercial where a beam splits into a rainbow through a faceted glass bottle. (258 likes)
- [36-second sneaker commercial vs Opus 5.6](https://x.com/chetaslua/status/2135152253741011212) — @chetaslua — Same prompt, one shot: GPT-Ada vs Claude Opus 5.6 on a 36-second sneaker commercial where a thread knits the upper row by row. (177 likes)
- [22-second Paris curfew surveillance thriller in pure code](https://x.com/chetaslua/status/2136354571836699001) — @chetaslua — One-shot GPT-Ada output from Higgsfield Arena rendered in pure code with no external assets, skills or plugins: a 22-second Paris curfew surveillance thriller where a hooded schoolgirl triggers a red alert until an X-ray reveals schoolbooks, turning the boxes green as she clears the metro gate at 22:59:59. (103 likes)

---

## Creative tools and art

Interactive tools and art experiments built with GPT-Ada. Sorted by X likes, highest first.

- [Physics-timed sound design with prompt and manual fine-tuning](https://x.com/OpenAI/status/2135793133971792120) — @OpenAI — GPT-Ada matches sound effects to on-screen action down to the timing and physics of each movement, letting artists experiment via prompts and fine-tune individual details by hand. (1,018 likes) · [Official page](https://openai.com/index/animating-worlds/)
- [Pro 3D tool scene building with camera-path and single-mesh-point control](https://x.com/OpenAI/status/2135793213541896601) — @OpenAI — GPT-Ada drives professional 3D tools so artists keep full editability over every element, from camera paths through a scene down to the position of a single point on the mesh. (544 likes) · [Official page](https://openai.com/index/animating-worlds/)
- [Physics-based AR pool assistant for smart glasses](https://x.com/axultan/status/2135051309011349710) — @axultan — Higgsfield experiment: a physics-based AR assistant for smart glasses that predicts ball trajectories, the optimal cue angle and strike strength from a moving first-person view. (492 likes)
- [Van Gogh's technique reverse-engineered](https://x.com/higgsfield_ai/status/2135072570068349105) — @higgsfield_ai — GPT-Ada with the Higgsfield Plugin analyzed color and brightness across 379 paintings, checked his letters and brushstroke directions, then wrote a C++ program that painted a new composition with 112,000 digital brushstrokes. (372 likes)
- [Character Studio built with GPT-Ada in Codex](https://x.com/OpenAI/status/2135496302599553261) — @OpenAI — OpenAI used GPT-Ada in Codex to build Character Studio for CRITTERZ, letting artists fine-tune character movements and explore animations like Skye shaking her fur dry in the wind. (359 likes)

---

## Research, science and AI research

Research results and evaluations: poker bots, theoretical physics, mathematics and AI-research benchmarks. Sorted by X likes, highest first.

- [Superhuman heads-up poker bot in a weekend](https://x.com/polynoamial/status/2135017304492564807) — @polynoamial — Researcher Noam Brown (@polynoamial): GPT-Ada built a heads-up no-limit Texas hold'em bot in a weekend that he believes is the strongest ever made, and found a new way to optimize bet sizes using the value network's gradient. (6,623 likes)
- [A language model built by hand: 200 GPT-Ada agents write a 100M-parameter transformer](https://x.com/ValsAI/status/2135061568677097765) — @ValsAI — Vals AI had 200 GPT-Ada agents in Codex persistent mode set the weights of a 100M-parameter, 1,024-layer transformer by hand in 73 hours, with no training, gradients or PyTorch; the model reached 1.54 bits per byte on enwik8 (better than 7-Zip's PPMd), added numbers up to 120 digits and solved 32 of 40 new word problems. (5,079 likes) · [Full report](https://www.vals.ai/research/hand-built-language-model)
- [Vals RSI Index pre-release testing](https://x.com/ValsAI/status/2135032960168394769) — @ValsAI — Vals AI: GPT-Ada scored 38.31/100 on the Vals RSI Index of AI-research automation, the most capable model Vals had measured, 9.30 points above GPT-6.2 Astra. (765 likes)
- [#1 on Higgsfield Arena Code to Video (LLM)](https://x.com/higgsfield_ai/status/2135022621385441312) — @higgsfield_ai — GPT-Ada debuted at #1 on Higgsfield Arena's Code to Video (LLM) board with a score of 1325 and an 89.1% win rate, leading Code Motion, Code Films and Blender Recreation. (622 likes)
- [SemiAnalysis GDPx: GPT-Ada vs Opus 5.6](https://x.com/SemiAnalysis_/status/2135098000800100467) — @SemiAnalysis_ — SemiAnalysis: Opus 5.6 and GPT-Ada reach the same GDPx score with different shapes; GPT-Ada is strongest in quant trading, hardware design and materials science. (86 likes)

---

## Videos (from X)

Creator posts with demo video — credited to each author. These items also appear in the sections above. Sorted by X likes, highest first.

- [Animating worlds with GPT-Ada: human–AI collaborative 3D film showcase](https://x.com/OpenAI/status/2135793003688288338) — Official preview of artists collaborating with GPT-Ada via Python/C++ code and professional 3D tools to build fully editable animated films, physics simulations and synchronized sound. (@OpenAI, 14,754 likes)
- [Behind the scenes on a GPT-Ada mountain-climbing simulation](https://x.com/gdb/status/2136195685477486879) — OpenAI President Greg Brockman shares a 30-second behind-the-scenes breakdown of a first-person icy mountain-climbing simulation built with GPT-Ada, revealing split-screen blue wireframe mountain terrain and orange climber/ice-axe meshes alongside procedural vocal-folds/airway breathing audio, directional wind-noise spatial audio and lighting/camera diagrams. (@gdb, 6,898 likes)
- [Higgsfield GPT-Ada: 4 hours of work](https://x.com/adilinthewild/status/2135034264077103560) — A 4-hour build with GPT-Ada using the Higgsfield Plugin, Blender and Unreal Engine, noting Higgsfield creative engineers' early access through Voyager. (@adilinthewild, 1,830 likes)
- [Meet GPT-Ada: #1 on Higgsfield Arena Code to Video showcase reel](https://x.com/higgsfield_ai/status/2135134921291399597) — Official Higgsfield showcase reel for GPT-Ada ranked #1 on Higgsfield Arena in LLM (Code to Video), highlighting full games, VFX, short films and motion design built in code. (@higgsfield_ai, 1,715 likes)
- [Provenance: 7,488-point scarf cloth-physics simulation in wind](https://x.com/OpenAI/status/2135793038618436025) — GPT-Ada simulated a scarf blowing in the wind across 7,488 interconnected points, accounting for fabric, wind, movement, an awning and a goat's horns within one continuous physics simulation. (@OpenAI, 1,615 likes)
- [Malé, Maldives recreated in UE 5.9](https://x.com/EpicVogel/status/2135074158677557334) — Hobby project by Epic Games COO Daniel Vogel: GPT-Ada recreated Malé plus Hulhulé, Hulhumalé and Funadhoo with 881,842 instanced objects and 11,198 buildings; environment meshes, textures and materials are generated as code at load time in 24.36 MB. (@EpicVogel, 1,507 likes)
- [One-shotted open-world action game](https://x.com/higgsfield_ai/status/2135044268607815852) — Higgsfield's creative engineering team one-shotted an open-world action game with GPT-Ada, using Unreal Engine, the Higgsfield Plugin for assets and Higgsfield GPU for rendering. (@higgsfield_ai, 1,406 likes)
- [20-second peephole thriller in pure code vs Opus 5.6](https://x.com/chetaslua/status/2135438881587974274) — Same-prompt Higgsfield Arena comparison, GPT-Ada vs Claude Opus 5.6: a 20-second thriller where a shadow crosses a peephole before four masked officers search apartment 4C, rendered in pure code with no external assets. (@chetaslua, 1,034 likes)
- [Physics-timed sound design with prompt and manual fine-tuning](https://x.com/OpenAI/status/2135793133971792120) — GPT-Ada matches sound effects to on-screen action down to the timing and physics of each movement, letting artists experiment via prompts and fine-tune individual details by hand. (@OpenAI, 1,018 likes)
- [Iterative 3D dinosaur-to-Triceratops scene refinement](https://x.com/OpenAI/status/2135793096214683828) — Artists iterate conversationally with GPT-Ada as a 3D animated scene takes shape: turning a dinosaur into a shorter Triceratops, lingering longer on water reflections, changing camera angles or taking over by hand. (@OpenAI, 997 likes)
- [What GPT-Ada does in 40 minutes](https://x.com/higgsfield_ai/status/2135038979842154564) — Higgsfield creative engineers with Voyager access show 40 minutes of GPT-Ada work across the Higgsfield Plugin, Blender, Houdini and Unreal Engine. (@higgsfield_ai, 779 likes)
- [Anime turned into a playable 3D world](https://x.com/higgsfield_ai/status/2135049250065334580) — Higgsfield generated an anime with Higgsfield Anime Studio, then GPT-Ada used Unreal Engine to turn it into a playable 3D world; 7 hours from start to finish. (@higgsfield_ai, 690 likes)
- [#1 on Higgsfield Arena Code to Video (LLM)](https://x.com/higgsfield_ai/status/2135022621385441312) — GPT-Ada debuted at #1 on Higgsfield Arena's Code to Video (LLM) board with a score of 1325 and an 89.1% win rate, leading Code Motion, Code Films and Blender Recreation. (@higgsfield_ai, 622 likes)
- [Built fully with code and the Higgsfield Plugin](https://x.com/higgsfield_ai/status/2135039515542888481) — Result of Higgsfield's 40-billion-token GPT-Ada test, made fully with code and the Higgsfield Plugin for assets, with no other external tool. (@higgsfield_ai, 619 likes)
- [Real-world office filmed on phone turned into an Unreal Engine POV game](https://x.com/higgsfield_ai/status/2135429681096843420) — Higgsfield filmed their office on a phone; GPT-Ada reconstructed the space in Blender, imported it into Unreal Engine and built an interactive POV game around it. (@higgsfield_ai, 615 likes)
- [7 hours and 1 billion tokens, one-shot with Blender](https://x.com/adilinthewild/status/2135059854310199687) — One-shot animation made with GPT-Ada, Higgsfield and Blender in 7 hours and 1 billion tokens; the author says its complexity exceeds anything they had made with LLMs. (@adilinthewild, 613 likes)
- [Fall: space station breakup simulation tumbling through Jupiter's clouds](https://x.com/OpenAI/status/2135793171737215448) — GPT-Ada uses code to simulate rigid-body fracture and motion as a space station tumbles through Jupiter's clouds, computing over 12 million simulated light paths for lightning and the sail's exact spin after breaking free. (@OpenAI, 611 likes)
- [Open-world block game in 8 hours](https://x.com/higgsfield_ai/status/2135085609404567752) — A Higgsfield creative engineer made an open-world block game with GPT-Ada, the Higgsfield Plugin and Unreal Engine: 8 hours and 600 million tokens from first prompt to playable game. (@higgsfield_ai, 604 likes)
- [One-shot output from Higgsfield Arena](https://x.com/chetaslua/status/2135067930169917723) — Early-access tester shares a GPT-Ada one-shot output from Higgsfield Arena and promises more outputs with prompts for comparison. (@chetaslua, 555 likes)
- [Pro 3D tool scene building with camera-path and single-mesh-point control](https://x.com/OpenAI/status/2135793213541896601) — GPT-Ada drives professional 3D tools so artists keep full editability over every element, from camera paths through a scene down to the position of a single point on the mesh. (@OpenAI, 544 likes)
- [4K VFX shot in 10 minutes](https://x.com/higgsfield_ai/status/2135082963113320539) — GPT-Ada with the Higgsfield Plugin made a 4K VFX shot in 10 minutes and 3 iterations using Three.js and Unreal Engine. (@higgsfield_ai, 517 likes)
- [Cinematic sequence in pure code](https://x.com/higgsfield_ai/status/2135078799570333973) — GPT-Ada with Higgsfield GPU created an entire cinematic sequence in pure code. (@higgsfield_ai, 493 likes)
- [Underwater hair simulation in 8K](https://x.com/axultan/status/2135030528759964126) — GPT-Ada with the Higgsfield Plugin one-shotted an underwater hair simulation with 72,000 individual hair strands and 6 million control points per frame in 8K. (@axultan, 492 likes)
- [Physics-based AR pool assistant for smart glasses](https://x.com/axultan/status/2135051309011349710) — Higgsfield experiment: a physics-based AR assistant for smart glasses that predicts ball trajectories, the optimal cue angle and strike strength from a moving first-person view. (@axultan, 492 likes)
- [One-shotted scene in 30 minutes](https://x.com/madmadhere/status/2135031647074656557) — Higgsfield GPT-Ada one-shotted this in 30 minutes: assets in Higgsfield, 3D modeling in Blender and Houdini, assembly in Unreal Engine, rendering on Higgsfield GPU. (@madmadhere, 468 likes)
- [Library of Alexandria recreated in Blender](https://x.com/higgsfield_ai/status/2135064668444274999) — GPT-Ada with the Higgsfield Plugin recreated the ancient Library of Alexandria in Blender, piecing together historical evidence found online. (@higgsfield_ai, 456 likes)
- [Creature rigging, fluid dynamics and destruction physics in Houdini](https://x.com/adilinthewild/status/2135442355964821831) — GPT-Ada with the Higgsfield Plugin and Houdini handling creature rigging, fluid dynamics and destruction physics. (@adilinthewild, 450 likes)
- [End-to-end VFX pipeline: Blender rigging to Houdini procedural shading](https://x.com/higgsfield_ai/status/2135446702148767883) — GPT-Ada with the Higgsfield Plugin driving a VFX pipeline from character rigging in Blender to procedural shading in Houdini. (@higgsfield_ai, 381 likes)
- [Van Gogh's technique reverse-engineered](https://x.com/higgsfield_ai/status/2135072570068349105) — GPT-Ada with the Higgsfield Plugin analyzed color and brightness across 379 paintings, checked his letters and brushstroke directions, then wrote a C++ program that painted a new composition with 112,000 digital brushstrokes. (@higgsfield_ai, 372 likes)
- [Dice-roll odds computed while the die is in motion](https://x.com/madmadhere/status/2135064571924885965) — From Higgsfield's 40-billion-token GPT-Ada test: GPT-Ada calculates the odds of a dice roll while the die is still moving. (@madmadhere, 364 likes)
- [Character Studio built with GPT-Ada in Codex](https://x.com/OpenAI/status/2135496302599553261) — OpenAI used GPT-Ada in Codex to build Character Studio for CRITTERZ, letting artists fine-tune character movements and explore animations like Skye shaking her fur dry in the wind. (@OpenAI, 359 likes)
- [“Lumen” tech commercial vs Opus 5.6](https://x.com/chetaslua/status/2135127999599333641) — Same-prompt comparison, GPT-Ada (left) vs Claude Opus 5.6 (right): a 30-second tech commercial for “Lumen”. (@chetaslua, 289 likes)
- [FPV drone flight simulator in Unreal Engine 5.9](https://x.com/fal/status/2137570261910135289) — Official OpenAI Voyager partner fal used GPT-Ada to build an accurate real-time FPV drone flight simulator in Unreal Engine 5.9, with an extended gameplay and technical breakdown on YouTube. (@fal, 268 likes) · [YouTube](https://www.youtube.com/watch?v=CO84menYJfw)
- [12-second perfume commercial in pure code](https://x.com/chetaslua/status/2135132693759508661) — GPT-Ada output from Higgsfield Arena: a 12-second perfume commercial where a beam splits into a rainbow through a faceted glass bottle. (@chetaslua, 258 likes)
- [Shield of Athens: ancient Greek RPG scenes rebuilt in 24 hours](https://x.com/alexkoumpas/status/2136141099563618377) — First 24 hours with GPT-Ada, fal, Blender and Unreal Engine: rapidly rebuilding ancient Greek RPG *Shield of Athens* scenes via procedural 3D models → Blender cleanup → Unreal Engine. (@alexkoumpas, 242 likes)
- [8 extinct animals brought back to life in Blender](https://x.com/basakzsy/status/2137991399773532504) — Creative engineer at Voyager partner fal asked GPT-Ada (via OpenAI Voyager) to reconstruct 8 extinct animals; the model read papers, studied fossils, and modeled and animated all 8 species in Blender. (@basakzsy, 242 likes)
- [Multi-cut 3D Blender scenes in Higgsfield Arena](https://x.com/chetaslua/status/2135347967272046687) — GPT-Ada building complete 3D scenes in Blender via code on Higgsfield Arena, keeping the same character and set consistent across cuts from one 3D file. (@chetaslua, 211 likes)
- [36-second sneaker commercial vs Opus 5.6](https://x.com/chetaslua/status/2135152253741011212) — Same prompt, one shot: GPT-Ada vs Claude Opus 5.6 on a 36-second sneaker commercial where a thread knits the upper row by row. (@chetaslua, 177 likes)
- [Even more behind the scenes on the GPT-Ada mountain-climbing simulation](https://x.com/gdb/status/2136899505484443773) — Two follow-up videos from Greg Brockman: a 40-second technical breakdown of the 3D terrain grid, elevation contours, dynamic LOD line fading and ridge-occluded cutaway route, plus a 24-second Blender turntable of the 8M-triangle mountain mesh with semantic vertex groups. (@gdb, 128 likes)
- [22-second Paris curfew surveillance thriller in pure code](https://x.com/chetaslua/status/2136354571836699001) — One-shot GPT-Ada output from Higgsfield Arena rendered in pure code with no external assets, skills or plugins: a 22-second Paris curfew surveillance thriller where a hooded schoolgirl triggers a red alert until an X-ray reveals schoolbooks, turning the boxes green as she clears the metro gate at 22:59:59. (@chetaslua, 103 likes)
- [Senna's 1990 Monaco F1 lap recreated in 4K across 6 camera angles](https://x.com/builtbydimi/status/2137282657000239521) — Built with GPT-Ada and fal MCP: 4K 3D reconstruction of Ayrton Senna's 1990 Monaco lap from 6 camera angles, alongside the open-sourced *FormulaZero* browser racing sim. (@builtbydimi, 91 likes) · [4K Lap](https://dimi-fal.github.io/monaco-1990/) · [GitHub](https://github.com/dim-pan/formulazero)
- [Playing the downloaded GPT-Ada game on Windows](https://x.com/Heamanth_alturi/status/2135036761776824438) — Community gameplay recording: downloaded the game made by GPT-Ada and played it on a Windows PC, reporting it ran smoothly. (@Heamanth_alturi, 63 likes)
- [The Hollow Oath: dark-fantasy castle turned into a playable Unreal Engine game](https://x.com/egebese/status/2135866201062649914) — Built with GPT-Ada through OpenAI Voyager and @fal MCP, turning a dark-fantasy castle painting into a playable action game using Blender for modeling and rigging and Unreal Engine for gameplay, combat and cinematics. (@egebese, 17 likes)
- [Testing a physical FPV controller and Cine Lifter rig in the GPT-Ada UE 5.9 simulator](https://x.com/mattworkman/status/2137729976019644792) — Hands-on clip flying a heavier Cine Lifter rig with a physical FPV controller inside the Unreal Engine 5.9 simulator built with GPT-Ada and fal MCP. (@mattworkman, 9 likes)
- [Playing the GPT-Ada game on a base M5 Mac](https://x.com/iam_elias1/status/2135057756537405673) — Community gameplay recording of the game created with GPT-Ada on a base M5 Mac. (@iam_elias1, 2 likes)
- [Astronaut ferret: GPT-Ada vs Tripo](https://x.com/Angehand1/status/2135118916737499426) — Comparison from OpenAI's official concept art: GPT-Ada (Medium) took 8 min 10 s and Persistent mode about 12 hours for a detailed rigged GLB, versus 6 minutes for Tripo. (@Angehand1, 1 like)

---

## Voyager-model boundary

Demos OpenAI attributes to a Voyager model without naming GPT-Ada. Kept for reference, **not** counted in the totals.

- [Rally car scene in Blender](https://x.com/OpenAI/status/2135014455620846027) — @OpenAI — OpenAI's thread says “a Voyager model” (the Voyager page says “a candidate model for Voyager”) built this rally car scene in Blender from a written description. Not attributed to GPT-Ada by name. (15,760 likes)
- [Mazda CX-5 drag reduction](https://openai.com/index/voyager/#physical-engineering) — OpenAI — The Voyager page says “a candidate model for Voyager” identified a design that reduced CX-5 simulated drag by 9.3%.
- [ForecastBench backtest](https://openai.com/index/voyager/#forecastbench) — OpenAI — The 14.5% forecast-error reduction on ForecastBench is credited to “a candidate model for Voyager”.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Please add entries with a title, link, one-line description, source (`github` / `x` / `hn` / `official` / …), and an optional live demo URL — and keep `data/usecases.json` in sync with the README.

Structured seed data for automation lives in [`data/usecases.json`](data/usecases.json).

### Out of scope (examples)

- Posts that only repost, quote or summarize OpenAI’s or a partner’s demo without adding original work (list the original instead)
- “GPT-Ada mode” prompt packs that run on GPT-6.3 Astra or other public models, not on GPT-Ada itself
- Release news, access/pricing rumors, benchmark tables without a demonstrated use, and opinion posts
- Older OpenAI `ada` models (`text-embedding-ada-002`, `text-ada-001`), the Ada programming language, Cardano ADA, and the GPT-ADA memecoin

### Related lists

- [govard108/awesome-gpt-ada](https://github.com/govard108/awesome-gpt-ada) — Third-party list of GPT-Ada announcements, access channels, benchmarks, coverage and discussions.
- [coolbat/awesome-gpt-6-3-astra](https://github.com/coolbat/awesome-gpt-6-3-astra) — Sister list for GPT-6.3 Astra.
- [coolbat/awesome-opus-5.5-usecase](https://github.com/coolbat/awesome-opus-5.5-usecase) — Sister list for Claude Opus 5.5.

---

## License

[CC0 1.0 Universal](LICENSE) — public domain dedication, standard for awesome lists.

“GPT”, “ChatGPT”, “Codex” and “OpenAI” are trademarks of OpenAI. This list is community-maintained and not affiliated with OpenAI. Linked works remain under their authors’ rights; CC0 applies only to our list text and database contributions.
