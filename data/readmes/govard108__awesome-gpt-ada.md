<div align="center">
  <img src="media/banner.webp" width="100%" alt="Awesome GPT-Ada: an engraving of Ada Lovelace beside the Analytical Engine, its punched card feeding a glowing neural network">
  <br>
  <br>
  <a href="https://awesome.re"><img src="https://awesome.re/badge-flat2.svg" alt="Awesome"></a>
  <a href="#access"><img src="https://img.shields.io/badge/access-invite_only-0e7a64?style=flat-square&labelColor=070f16" alt="Access is by invitation only"></a>
  <a href="contributing.md"><img src="https://img.shields.io/badge/PRs-welcome-0e7a64?style=flat-square&labelColor=070f16" alt="Pull requests welcome"></a>
  <br>
  <br>
  <a href="#official"><b>Official</b></a> ·
  <a href="#access"><b>Access</b></a> ·
  <a href="#benchmarks-and-leaderboards"><b>Benchmarks</b></a> ·
  <a href="#reported-results"><b>Results</b></a> ·
  <a href="#news-coverage"><b>News</b></a> ·
  <a href="#analysis"><b>Analysis</b></a> ·
  <a href="https://github.com/govard108/awesome-gpt-ada/issues/new?template=suggest-a-resource.yml"><b>Suggest a resource</b></a>
  <br>
  <br>
</div>

> Announcements, access channels, benchmarks, coverage and discussions about **GPT-Ada**, OpenAI's invite-only frontier model.

OpenAI introduced GPT-Ada on December 21, 2026, as the first model of **Voyager**, a program that gives selected companies and research groups early access to unreleased models. GPT-Ada is not in ChatGPT and has no public API: approved partners reach it through Codex, the OpenAI API and partner platforms. OpenAI rates it **Critical** for cybersecurity under its Preparedness Framework, the main reason given for the gated rollout.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/govard108/awesome-gpt-ada@main/media/awesome-gpt-ada-wide.mp4"><img src="media/tour.webp" width="100%" alt="Video: what OpenAI reports about GPT-Ada. Six results with one figure each"></a>
  <br>
  <sub>▶ <a href="https://cdn.jsdelivr.net/gh/govard108/awesome-gpt-ada@main/media/awesome-gpt-ada-wide.mp4">Watch the 20-second video with sound</a></sub>
</p>

- **Access:** invitation only, through Voyager. Private previews run in Microsoft Foundry, GitHub Copilot and Amazon Bedrock, and invited customers can use it on Google Cloud.
- **Launch partners named by OpenAI:** AMD, Epic Games, Shopify, Higgsfield and Diode Computers. Press reports add Mazda and Datadog.
- **Price:** not published. Press reports describe paid, usage-based deals, possibly with revenue sharing.
- **Model ID, context window, release date for everyone else:** not published.

> [!WARNING]
> The model is days old and nobody outside the partner program can test it. Every benchmark below was published by OpenAI or a partner and has not been reproduced independently.

> [!NOTE]
> GPT-Ada is unrelated to OpenAI's older `ada` models, such as `text-ada-001` and `text-embedding-ada-002`. This list covers only the December 2026 model.

<h3>What OpenAI reports</h3>

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://openai.com/index/voyager/"><img src="media/results/risc-v.webp" alt="Drawing of a chip"></a>
      <br><a href="https://openai.com/index/voyager/"><b>5.0× throughput</b></a>
      <br><sub>RISC-V cores against the reference core. GPT-6.3 Astra: 2.1×.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://openai.com/index/voyager/"><img src="media/results/kernels.webp" alt="Bar chart: 100 million dollars before, 28 million after"></a>
      <br><a href="https://openai.com/index/voyager/"><b>$100M → $28M</b></a>
      <br><sub>Hardware bill for the same traffic after new kernels, by OpenAI's estimate.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/openai/jillclimb"><img src="media/results/jillclimb.webp" alt="Grid of passed and failed tests"></a>
      <br><a href="https://github.com/openai/jillclimb"><b>98%+ of 99,162 tests</b></a>
      <br><sub>JavaScript engine in safe Rust, by about 70 agents in two days.</sub>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="https://openai.com/index/next-generation-game-development/"><img src="media/results/games.webp" alt="Drawing of a small block city"></a>
      <br><a href="https://openai.com/index/next-generation-game-development/"><b>2 games in 2 weeks</b></a>
      <br><sub>A CRITTERZ game and the Unreal Engine prototype Bite Size Town.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://www.siliconreport.com/gpt-ada-robots-real-world-test-scores"><img src="media/results/piano.webp" alt="Drawing of a piano keyboard"></a>
      <br><a href="https://www.siliconreport.com/gpt-ada-robots-real-world-test-scores"><b>59 of 59 notes</b></a>
      <br><sub>Robot at the piano after 20 minutes. It began with 12 missed.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://deploymentsafety.openai.com/gpt-ada"><img src="media/results/critical.webp" alt="Scale from low to critical"></a>
      <br><a href="https://deploymentsafety.openai.com/gpt-ada"><b>Critical</b></a>
      <br><sub>OpenAI's own cybersecurity rating, and the main reason for the closed access.</sub>
    </td>
  </tr>
</table>

<p align="right"><sub>Nobody outside OpenAI and its partners has reproduced these. All figures: <a href="#reported-results">Reported Results</a>. Drawings by this list.</sub></p>

<h3>Where to go first</h3>

<table>
  <tr><th align="left">You want to</th><th align="left">Start with</th></tr>
  <tr><td>Find out whether you can get access</td><td><a href="#access">Access</a></td></tr>
  <tr><td>Read what OpenAI says</td><td><a href="#announcements">Announcements</a> and <a href="#videos">Videos</a></td></tr>
  <tr><td>Compare it with other models</td><td><a href="#benchmarks-and-leaderboards">Benchmarks and Leaderboards</a></td></tr>
  <tr><td>Check the claims</td><td><a href="#reported-results">Reported Results</a>, then <a href="#analysis">Analysis</a></td></tr>
  <tr><td>Understand the risk rating</td><td><a href="#safety">Safety</a></td></tr>
  <tr><td>See something it built</td><td><a href="#showcases">Showcases</a></td></tr>
</table>

**Legend:** 🎖️ Official, from OpenAI. 🤝 From a launch or platform partner.

## Contents

<details>
<summary>Show all sections</summary>

- [Official](#official)
  - [Announcements](#announcements)
  - [Safety](#safety)
  - [Showcases](#showcases)
  - [Videos](#videos)
  - [Background](#background)
- [Access](#access)
- [Benchmarks and Leaderboards](#benchmarks-and-leaderboards)
- [Reported Results](#reported-results)
- [News Coverage](#news-coverage)
- [Analysis](#analysis)
- [Discussions](#discussions)

</details>

## Official

### Announcements

- [Introducing OpenAI Voyager](https://openai.com/index/voyager/) 🎖️ - Launch post for the program and GPT-Ada, with results in chip design, kernels, games, robotics, engineering, forecasting and software.
- [The next generation of game development](https://openai.com/index/next-generation-game-development/) 🎖️ - Two research-preview games built with GPT-Ada in two weeks: a CRITTERZ game and the Unreal Engine prototype Bite Size Town.
- [GPT-Ada helps physicists make progress on decades-old problems](https://openai.com/index/gpt-ada-physics/) 🎖️ - Physicists' work on long-standing open problems with the model.
- [OpenAI Developer Community announcement](https://community.openai.com/t/introducing-openai-voyager-and-gpt-ada/1444596) 🎖️ - Forum thread for questions about the launch.
- [Animating worlds](https://openai.com/index/animating-worlds/) 🎖️ - Short film studies made with GPT-Ada through code and 3D tools, with scenes that artists can refine by prompt or edit by hand.

### Safety

- [Addendum to GPT-6.3 Astra System Card: GPT-Ada](https://deploymentsafety.openai.com/gpt-ada) 🎖️ - Preparedness ratings, evaluations and safeguards: Critical for cybersecurity, High for biology, chemistry and AI self-improvement.
- [System card PDF](https://deploymentsafety.openai.com/gpt-ada/gpt-ada.pdf) 🎖️ - Same addendum as a 102-page PDF.

### Showcases

- [jillclimb](https://github.com/openai/jillclimb) 🎖️ - Experimental JavaScript and WebAssembly engine in safe Rust; OpenAI says it was built in two days by about 70 parallel agents. ([Browser demo](https://jillclimb.openai.chatgpt.site/))
- [CRITTERZ game studios](https://nativeforeign.co/) 🤝 - Native Foreign, which made the CRITTERZ game with OpenAI and [Amersia](https://amersia.ai/).
- [How jillclimb was built](https://voyager-javascript.openai.chatgpt.site/) 🎖️ - Interactive log of the conversation between the developer and the agents that built the engine.
- [A Frontier de Sitter model in M theory](https://arxiv.org/abs/2612.30255) - Preprint by De Luca, Silverstein and Torroba behind the accelerating-universe result; the paper itself credits "a frontier OpenAI model".
- [Hamiltonian Formulation of Chiral Lattice Gauge Theories](https://cdn.openai.com/pdf/e30847dd-30ae-4b10-94c2-d0797c97be47/hamiltonian-formulation-of-chiral-lattice-gauge-theories.pdf) 🎖️ - Preprint by Nathaniel Craig on simulating the Standard Model, obtained with "extensive assistance of GPT-Ada".
- [From Six Images to a Playable Game in 45 Hours](https://higgsfield.ai/guides/riptide) 🤝 - Higgsfield's build log of RIPTIDE, an Unreal Engine action game coded by GPT-Ada, with prompts, problems, credit costs and project files.
- [How We Made a CGI Fight Scene in 4 Days](https://higgsfield.ai/guides/east-reach) 🤝 - Higgsfield on East Reach, a 30-second Houdini film directed through chat with GPT-Ada, with GPU costs and ten lessons, including a scrapped 4K render.
- [How we made a CGI car chase with AI](https://higgsfield.ai/guides/tokyo-night) 🤝 - Higgsfield breaks down three shots of Tokyo Night, a 22-second film GPT-Ada animated in Houdini, with render times and a smaller exercise for other agents.

### Videos

- [The future of game development](https://www.youtube.com/watch?v=Fe1KhJWR-UI) 🎖️ - How the two games were made.
- [How physicists are using GPT-Ada](https://www.youtube.com/watch?v=X4SyCMN4P8Y) 🎖️ - Researchers on their results with the model.

### Background

_Earlier OpenAI posts that the Voyager announcement links to. They describe the same work with GPT-6.3 Astra or an unnamed "Voyager candidate model", not GPT-Ada by name._

- [Advancing chip design with OpenAI models](https://openai.com/index/advancing-chip-design-with-our-models/) 🎖️ - Chip design with models, including PPA gains on AMD GPU IP and a Synopsys partnership.
- [How Mazda and OpenAI are rethinking automotive design with Astra](https://openai.com/index/mazda-openai-automotive-design-astra/) 🎖️ - Source of the 9.3% simulated drag reduction on the CX-5.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Access

_Every channel is a private preview. Each one reviews the use case before granting access._

- [OpenAI Voyager](https://openai.com/form/voyager/) 🎖️ - Interest form for direct access through Codex and the OpenAI API; registering does not guarantee access.
- [Microsoft Foundry](https://azure.microsoft.com/en-us/blog/gpt-ada-joins-6-3-astra-in-microsoft-foundry-frontier-intelligence-for-the-worlds-hardest-problems-from-the-cloud-customers-trust/) 🤝 - Private preview with Global Standard and Data Zone Standard (US, EU) deployments. ([Interest form](https://aka.ms/trustedaccessinterest))
- [GitHub Copilot](https://github.blog/changelog/2026-12-21-gpt-ada-is-now-in-private-preview-for-github-copilot/) 🤝 - Private preview for selected Copilot Business and Enterprise customers, in IDEs, the CLI, the cloud agent and github.com.
- [Amazon Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/12/openai-voyager-program-gpt-ada-amazon-bedrock/) 🤝 - Gated preview for AWS customers; OpenAI manages access, and current participants have already been notified.
- [Google Cloud](https://x.com/googlecloud/status/2135032264203604356) 🤝 - Announcement on X: invited enterprise customers can run approved applications with GPT-Ada on Google Cloud.
- [Requesting access to Voyager for your organization](https://help.openai.com/en/articles/20001760-requesting-access-to-voyager-for-your-organization) 🎖️ - Help Center article: who can ask, how to register interest, and confirmation that ChatGPT Plus, Pro and Business plans do not include Voyager.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Benchmarks and Leaderboards

_Public boards that list GPT-Ada or that OpenAI cites. Scores come from the board owners and partners._

- [GDPx](https://gdpx.semianalysis.com/) - SemiAnalysis benchmark of professional work in 11 domains, including chip design; GPT-Ada is second overall, just behind Claude Opus 5.6.
- [Higgsfield Arena](https://higgsfield.ai/arena?board=llm) 🤝 - Ranked GPT-Ada first in Code to Video (LLM) at launch; as of December 30, 2026, that board is disabled and marked "Soon".
- [PCB Gym](https://pcbgym.diode.computer/) 🤝 - Diode Computers' circuit board design benchmark that OpenAI cites; GPT-Ada is not on the public board yet.
- [Vals RSI Index](https://www.vals.ai/benchmarks/rsi_index) - Vals AI's index of models doing LLM research on their own; GPT-Ada leads its enwik8 compression and language model training tasks.
- [Epoch AI: GPT-Ada](https://epoch.ai/models/gpt-ada) - Scorecard with the Epoch Capabilities Index, FrontierMath and game benchmarks, next to GPT-6.3 Astra, Claude Fable 5.2 and Gemini 4 Neon.
- [Vals AI: GPT-Ada](https://www.vals.ai/models/openai_gpt-ada) - Model page with the overall RSI Index score and run settings; lists a 1M context window and 128k maximum output tokens.
- [InferenceX: GPT-Ada kernels on MI355X](https://inferencex.semianalysis.com/news/2026-12-21-kimi-k31-pro-mi355x-gpt-ada) - SemiAnalysis preview run of Kimi K3.1 Pro; the AMD chip gets 2.09x the performance per dollar of the best public GB300 NVL72 setup at 571 tokens/s per user. ([GB300 run](https://inferencex.semianalysis.com/news/2026-12-21-kimi-k31-pro-gb300-gpt-ada))

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Reported Results

_Numbers OpenAI published on launch day, collected in one place. None has been reproduced outside OpenAI and its partners._

| Area              | Claim                                                                                                                                                                                                          |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RISC-V core       | At maximum effort, 90% of GPT-Ada's 64-bit processor designs met all three criteria. Passing designs averaged 5.0× the reference core's throughput, against 2.1× for GPT-6.3 Astra and 1.6× for GPT-6.2 Astra. |
| GDPx              | 37.1 in persistent mode, against 15.6 for Claude Fable 5.2. The public board shows 33.6% under a different setting.                                                                                            |
| Kernels           | Agent teams raised GPT-6.3 Astra's serving throughput in Codex by more than 30%. OpenAI estimates a $100M hardware bill could fall to $28M for the same traffic.                                               |
| JavaScript engine | More than 98% of 99,162 conformance tests pass in jillclimb.                                                                                                                                                   |
| Games             | Two playable games in two weeks. Epic Games reported tens of thousands of production-ready assets.                                                                                                             |
| Robotics          | A piano task went from 12 of 59 notes missed to all 59 correct in under 20 minutes.                                                                                                                            |
| Safety            | 93.9% safe responses on adversarial agentic cyber tasks and 96.5% on cyber prompts, against 97.1% and 99.2% for GPT-6.3 Astra.                                                                                 |

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## News Coverage

- [SCOOP: OpenAI, Anthropic float multi-million dollar deals for unreleased frontier AI](https://www.axios.com/2026/12/21/scoop-openai-anthropic-deals-unreleased-models) - Axios on nine-figure access deals and businesses that called the pitch coercive.
- [OpenAI offers select firms access to powerful internal AI models days after agents go off-script](https://www.bnnbloomberg.ca/business/artificial-intelligence/2026/12/21/openai-offers-select-firms-access-to-powerful-internal-ai-models-days-after-agents-go-off-script/) - Reuters on the launch, the risk ratings and the incident with internal agents the day before.
- [OpenAI launches Voyager, bringing advanced models and capabilities to select companies](https://www.cnbc.com/2026/12/21/openai-launches-voyager-program-select-companies-researchers.html) - CNBC with the partner list, a Sam Altman quote and criticism from Hugging Face's CEO.
- [OpenAI to give select clients access to unreleased AI models](https://uk.investing.com/news/stock-market-news/openai-to-give-select-clients-access-to-unreleased-ai-models-5047154) - Relays Bloomberg's interview with Greg Brockman on pricing, revenue sharing and a US government preview.
- [OpenAI Expands Access To Frontier Research Through 'Voyager' Program](https://www.theinformation.com/briefings/openai-expands-access-frontier-research-voyager-program) - The Information on labs holding back full releases. Paywalled.
- [GPT-Ada can build chips, robots and games. OpenAI just won't let you near it.](https://www.digitaltrends.com/computing/gpt-ada-can-build-chips-robots-and-games-openai-just-wont-let-you-near-it/) - Digital Trends on the gap between capability and access.
- [OpenAI opens its unreleased GPT-Ada model to select partners via Voyager](https://thenextweb.com/news/openai-voyager-gpt-ada-unreleased-model-partners-axios) - The Next Web with both the critique of paid early access and the counterargument.
- [OpenAI just released its most capable model yet, but you can't use it](https://www.makeuseof.com/openai-built-its-best-ai-yet-and-you-cant-use-it/) - MakeUseOf compares the benchmark claims and asks whether they are like-for-like.
- [OpenAI wants partners for GPT-Ada, a powerful unreleased AI model](https://techcrunch.com/2026/12/21/openai-wants-partners-for-gpt-ada-a-powerful-unreleased-ai-model/) - TechCrunch on unclear IP terms for partners, the Vals RSI result and the lack of outside alignment testing.
- [OpenAI unveils powerful new model GPT-Ada for math, chip and game design](https://venturebeat.com/technology/openai-unveils-powerful-new-model-gpt-ada-for-math-chip-and-game-design-but-only-available-to-selected-enterprises-in-new-voyager-program) - VentureBeat with system card numbers, safety regressions against GPT-6.3 Astra and a disputed Higgsfield Arena score.
- [OpenAI Voyager debuts for AI-assisted chip design and the 'next generation of game development'](https://www.tomshardware.com/tech-industry/artificial-intelligence/openai-voyager-debuts-for-ai-assisted-chip-design-and-the-next-generation-of-game-development-amd-and-epic-games-among-first-customers-using-new-gpt-ada-model) - Tom's Hardware on the chip design and game results.
- [OpenAI debuts GPT-6.2 Cyber and GPT-Ada](https://fortune.com/2026/12/21/openai-debuts-gpt-6-2-cyber-and-gpt-ada-bringing-its-model-release-count-to-over-50-for-the-year/) - Fortune puts GPT-Ada next to GPT-6.2 Cyber and OpenAI's 51 model releases in 2026.
- [OpenAI launches Voyager to give select partners access to its newest AI model](https://qz.com/openai-voyager-gpt-ada-select-partners-access-122126) - Quartz.
- [OpenAI introduces GPT-Ada, a powerful new AI model you can't access yet](https://www.neowin.net/news/openai-introduces-gpt-ada-a-powerful-new-ai-model-you-cant-access-yet/) - Neowin.
- [OpenAI launches GPT-Ada, its powerful new AI model under Voyager program](https://windowsreport.com/openai-launches-gpt-ada-its-powerful-new-ai-model-under-voyager-program/) - Windows Report.
- [AI companies are limiting model access: Is frontier AI becoming exclusive?](https://www.business-standard.com/technology/tech-news/ai-frontier-model-access-openai-voyager-anthropic-gatekeeping-126122200845_1.html) - Business Standard sets Voyager against Satya Nadella's and Jamie Dimon's criticism of AI security costs, and weighs open-weight models as an alternative.
- [Epic's Daniel Vogel Used AI GPT-Ada to Build an Impressive Unreal Engine 5.9 Recreation of Malé in Four Days](https://wccftech.com/epic-daniel-vogel-ai-gpt-ada-male-maldives-gta-6/) - Wccftech on a hobby project by Epic's COO, with object counts and the limits Vogel ran into.
- [Best AI models get locked away from most users](https://techcentral.co.za/frontier-ai-access-restricted-openai-anthropic/289798/) - TechCentral sets GPT-Ada's gating beside Anthropic's restricted models, the US executive order on pre-release access and two bills in Congress.
- [Cadence Stock Just Had Its Worst Day Since December 2008](https://247wallst.com/investing/2026/12/23/cadence-stock-just-had-its-worst-day-since-december-2008/) - 24/7 Wall St. on the December 22 selloff in chip design software, weighing GPT-Ada against the export bill and other suggested causes.
- [Analyst Says OpenAI Hit Chip Stocks Harder Than Congress Did](https://247wallst.com/investing/2026/12/23/analyst-says-openai-hit-chip-stocks-harder-than-congress-did-heres-why-amd-could-benefit/) - 24/7 Wall St. relays Wedbush's view that the kernel results weighed on chip stocks more than the export bill did.
- [OpenAI launches invite-only Voyager program to build custom AI with enterprises](https://www.computerworld.com/article/4264281/openai-launches-invite-only-voyager-program-to-build-custom-ai-with-enterprises-2.html) - Computerworld with Forrester, Omdia and Cybermedia Research analysts on how Voyager could compete with IT services firms.
- [오픈AI 'GPT-에이다' 등장에…국내 반도체 설계 생태계 지각변동 예고](https://www.newsis.com/view/NISX20261223_0003920759) - Newsis, in Korean, on what the chip design results could mean for South Korea's chip startups and design houses, with a KAIST professor's view.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Analysis

- [OpenAI launches Voyager program to sell access to unreleased AI models](https://theinference.org/article/openai-starts-selling-its-unreleased-gpt-ada-model-to-a-hand-picked-list-of-companies) - Investor angle: revenue before the IPO and what the kernel results could mean for GPU demand.
- [OpenAI Voyager and GPT-Ada: Who Is Getting Access](https://www.datacamp.com/blog/openai-voyager-and-gpt-ada) - DataCamp explainer with a side-by-side table against GPT-6.3 Astra and a comparison with Anthropic's Project Glasswing.
- [OpenAI Voyager and GPT-Ada: One Hour for a Quest, Two Weeks for a Game Prototype](https://github.com/Quriosity-agent/articles) - Commentary on the game results, in English and Chinese, under `2026-12-21/`.
- [OpenAI's jillclimb pauses JavaScript and finishes it later](https://news.sulat.com/2026/12/22/jillclimb/) - Hands-on test of snapshots, resource limits, Test262 conformance, and speed against five other engines, by an OpenAI ambassador.
- [OpenAI has unnamed models that beat prediction markets and made a Mazda slipperier](https://www.siliconreport.com/openai-voyager-results-not-gpt-ada) - Silicon Report sorts the launch results into those credited to GPT-Ada and those credited to an unnamed candidate model.
- [GPT-Ada's code got three times the work out of Nvidia's chips](https://www.siliconreport.com/gpt-ada-gpu-code-nvidia-amd-tokens-per-dollar) - Silicon Report estimates tokens per dollar on Nvidia and AMD hardware from OpenAI's kernel chart data.
- [The Gated AI Frontier Has Arrived](https://colinkahl.substack.com/p/the-gated-ai-frontier-has-arrived) - Colin Kahl places Voyager in a three-tier model of frontier access and discusses how governments might formalize it.
- [GPT-Ada vs. Claude 5.6: Frontier AI Now Comes in Price Tiers](https://dolphinresearch.substack.com/p/gpt-ada-vs-claude-56-frontier-ai) - Longbridge Dolphin Research on Voyager's economics, chip demand, and how the two models split GDPx domains.
- [OpenAI says GPT-Ada helped produce two physics preprints, one with a supplement written mainly by AI](https://casrai.org/news/openai-gpt-ada-two-physics-preprints-ai-written-supplement-2026) - CASRAI compares how the two papers disclose and check the AI's work, and sets that against arXiv and American Physical Society rules.
- [A robot run by GPT-Ada nailed a Tchaikovsky passage after 20 minutes of practice](https://www.siliconreport.com/gpt-ada-robots-real-world-test-scores) - Silicon Report compares real-robot and simulation scores and shows how much the results depend on the software harness.
- [OpenAI rations GPT-Ada, but ChatGPT already has a Critical cyber model](https://ppc.land/openai-rations-gpt-ada-but-chatgpt-already-has-a-critical-cyber-model/) - PPC Land traces the Critical cyber rating through six earlier OpenAI models and compares refusal and jailbreak scores with GPT-6.3 Astra.
- [GPT-Ada Rehashes a Solved CPU Design Problem. Can It Reach the Chip Backend?](https://futurumgroup.com/insights/gpt-ada-rehashes-a-solved-cpu-design-problem-can-it-reach-the-chip-backend/) - Futurum compares the RISC-V result with open-source cores and commercial chip design tools, and lists what OpenAI left undisclosed.
- [The Anti-Singularity](https://www.math.columbia.edu/~woit/wordpress/?p=16057) - Peter Woit, a longtime string theory critic, rejects the M-theory preprint's research program but not Craig's chiral fermion work.
- [Rally: a 40-second forest stage in 4K](https://github.com/NVlabs/nanolize/tree/code2video-rally) - NVlabs rebuilds OpenAI's Voyager rally demo in Blender with GPT-6.3 Astra, compares frames, and notes that OpenAI credits the original to a candidate model.
- [What you're missing without access to OpenAI's GPT-Ada](https://techcentral.co.za/gpt-ada-vs-gpt-6-3-astra-openai/289904/) - TechCentral sets GPT-Ada beside GPT-6.3 Astra in nine tests and adds findings from Epoch AI and the UK AI Security Institute.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Discussions

- [OpenAI Voyager announced](https://news.ycombinator.com/item?id=50990681) - Hacker News thread on the launch.
- [GPT-Ada helps physicists make progress on decades-old problems](https://news.ycombinator.com/item?id=50990663) - Hacker News thread on the physics results.
- [OpenAI on X: launch](https://x.com/openai/status/2135014457265009092) 🎖️ - Launch post with the robotics demo.
- [OpenAI on X: safety](https://x.com/OpenAI/status/2135014462595944703) 🎖️ - Safety testing and the system card addendum.
- [Higgsfield on X](https://x.com/higgsfield_ai/status/2135022621385441312) 🤝 - GPT-Ada's debut on Higgsfield Arena.
- [Noam Brown on X](https://x.com/polynoamial/status/2135017304492564807) - OpenAI researcher on a poker bot the model built in 48 hours, its new bet-sizing method, and results against GTO Wizard with confidence intervals.
- [The Anti-Singularity](https://news.ycombinator.com/item?id=50991498) - Hacker News thread on Peter Woit's criticism of the M-theory result.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Contributing

There are no community tools or libraries for GPT-Ada yet, because almost nobody can call the model. When they appear, they go here. Read the [contribution guidelines](contributing.md) first, or [suggest a resource](https://github.com/govard108/awesome-gpt-ada/issues/new?template=suggest-a-resource.yml) in an issue.
