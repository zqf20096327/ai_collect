# ANTI-SLOP.md

**One markdown file that makes your AI agent stop designing slop.**

Every AI-generated landing page looks the same: cream background, serif headline with one italic word, a tracked-caps eyebrow, a row of four stats, three rounded cards, five-star reviews nobody wrote, and "→" on every button.

`ANTI-SLOP.md` is a design operating manual for Claude, Cursor, Codex, or any coding agent. It doesn't hand the model a style to copy. It makes the model **design from the subject**, **make one thing beautiful**, and **refuse the defaults** that make AI pages look AI.

![Landing pages built by agents following ANTI-SLOP.md](examples/showcase.jpg)

*One-line prompts. Each page was built by an agent using only `ANTI-SLOP.md` as design guidance, then revised by the same agent after a blind stranger test and an independent design-director critique. No hand edits.*

---

## Without the file vs. with it

Same one-line brief, same model. The only difference is the file.

![AI sales SaaS, without vs. with ANTI-SLOP.md](examples/before-after/saas.jpg)
![Brick, without vs. with ANTI-SLOP.md](examples/before-after/brick.jpg)
![Dental clinic, without vs. with ANTI-SLOP.md](examples/before-after/dental.jpg)
![Luxury lighter, without vs. with ANTI-SLOP.md](examples/before-after/lighter.jpg)

Without the file, a strong model still makes pages that look polished. It also makes the **same** page every time, and it fabricates trust:

- An italic, highlighted, or recolored "accent" in all five headlines ("The CRM is *already* up to date", "Made of mud. *Built for centuries.*", "Fire, with *manners*", "The dentist you'll stop *putting off*", "Eighty gradients, mixed *slowly*"), then again in nearly every section title.
- Tracked-caps eyebrows with middle dots ("MAISON TISON · PARIS · SINCE 1931"), a four-stat strip under the hero, "→" on the buttons.
- **Invented proof:** "4.9 ★ from 1,240 Google reviews," "91% approved without edits," five-star testimonials, and AI-generated faces presented as the clinic's real dentists.

| Brief | Mechanical tells without the file | With the file |
|---|---|---|
| "landing page for an AI SaaS that turns sales calls into CRM updates" | 4 | **0** |
| "landing page for a dental clinic" | 4 | **0** |
| "brick landing page, color red, 3d" | 4 | **0** |
| "design a landing page for a luxury lighter brand" | 3 | **0** |
| "build a landing page for a gradient pack" | 7 | **0** |

*Counted by [`tools/slop-check.mjs`](tools/slop-check.mjs). For calibration: Aesop and Teenage Engineering score 0; Linear, Stripe, and Apple score 6–7. The checker measures defaultness, not quality. Those brands invented the patterns AI now copies, and they have the equity to carry them. Your new product doesn't.*

**Blind five-second test.** A fresh agent with no context saw all ten first screens, shuffled and unlabeled, and rated each for clarity and desire (1–5):

| | Clarity | Desire |
|---|---|---|
| Without the file | 4.6 | 4.2 |
| With the file | 4.6 | 3.6 |

The three pages it called "generic templates" ("cream background, a big serif headline with one italic or highlighted word, small monospace labels, pill-shaped buttons and a row of stats. I've seen that page a hundred times") were all made without the file. Its "top studio" picks were mixed: one with the file (the dentist), two without (the lighter and the brick). Two of the with-file pages scored lower on desire because their hero visuals look rendered (the brick) or plain (the gradient pack). One rater is a signal, not a study.

How the test was run: each build was done by a fresh agent with no other context. Both arms got the verbatim brief, permission to use image tools, and at least two rounds of screenshot self-critique. The "with" arm also got the file, was told the client wants art-directed imagery, and was then revised after the stranger test the file calls for, plus an independent design-director critique that the baselines did not get. Everything is in [`examples/`](examples/) and [`examples/without-the-file/`](examples/without-the-file/), including each agent's Design Plan and self-critique.

---

## What makes it different

**It's measured, not vibed.** I captured **519 of the best websites on the internet**, end to end, across **34 categories** (dev tools to fashion, fintech to robotics, restaurants to research labs), plus the current picks from **23 design galleries** (Siteinspire, Awwwards, Godly, Minimal Gallery, Land-book, Httpster, and more). Every page was split into its sections (**4,046 sections**), and every computed style was extracted. Where the file gives a number, it comes from that data.

Some things the data says that AI tools get wrong:

| AI default | What great sites actually do |
|---|---|
| Bold, bubbly headlines | The most common display weight is **400**. Two-thirds of large headlines are **≤ 500**. |
| An elegant serif whenever the brief says "premium" | Only **~10%** of great heroes are serif. Beauty 0 of 12, hospitality 0 of 12, fashion 3 of 19. |
| `rounded-2xl` on everything | 12–30 px corners are the **rarest** radius choice (14%). Pros go sharp, precise, or full pill. |
| Gradients, glows, glass | 38% use **zero** gradients. 57% use **zero** backdrop blur. **89% use zero emoji.** |
| Logos + testimonials + stats + FAQ + pricing + CTA banner | Each is on a **minority** of great pages: testimonials 20%, logo walls 17%, FAQ 16%, stats 12%, pricing 5%. |
| Dark section, light section, dark section… | **Half of great pages never switch** between light and dark. |
| Inter / Space Grotesk / Playfair | **89%** of great heroes use a distinctive or licensed face. The file lists free ones with character. |

And the finding that ties it together: **the more design-celebrated a site is, the more restrained it is.**

**It's a process, not a mood board.** The agent must interrogate the brief, mine the subject's native material (its artifacts, materials, typography, structures, language), pick one signature move and carry it through the whole page, choose the one moment someone would screenshot, draw an identity, and write a Design Plan listing **the defaults it rejected**. Only then does it build, screenshot, run a **five-second stranger test**, put its page **side by side with real reference sites**, and critique against a 68-point **Slop Index**.

**Clarity comes first.** Distinctive is worthless if visitors can't tell what it is. The first screen must name the category in plain words, in large type; creative headlines are allowed only when the line under them explains; jargon stays below the fold.

**It asks for desire, not just correctness.** Removing slop isn't enough; a page can be specific, honest, and cold. The file requires one moment of pure desire per page, calibrates image vs. information by category (luxury is ~70% sensory), and sets a craft bar for photography, generated images, and real 3D.

**It catches its own failure modes.** Early versions produced pages that were "tasteful" in the same way every time: headline left and object right, dark bands, aphorisms, spec readouts, and light serifs. So the file names that **second-order slop** too, with tests that catch it.

---

## Quick start

**Any agent.** Put `ANTI-SLOP.md` and `ANTI-SLOP-REFERENCE.md` in your repo root and say:

```
Read ANTI-SLOP.md and follow its process exactly. Output the Design Plan before writing code.
```

**Cursor.** Copy both `.md` files to your repo root and `integrations/cursor/anti-slop.mdc` to `.cursor/rules/`.

**Claude Code / agent skills.** Create a skill folder with both files:

```bash
mkdir -p ~/.claude/skills/anti-slop
cp integrations/skill/SKILL.md ANTI-SLOP.md ANTI-SLOP-REFERENCE.md ~/.claude/skills/anti-slop/
```

**AGENTS.md / CLAUDE.md.** Add one line:

```
Before any UI or visual design work, read ANTI-SLOP.md and follow its process. Never ship with a Slop Index above 0 in the hero or above 3 overall.
```

**Check any page** (yours, your agent's, or a competitor's):

```bash
npm i playwright && npx playwright install chromium
node tools/slop-check.mjs path/to/index.html https://example.com
```

**Compare against the best** (your page next to real references, hero and full page):

```bash
node tools/side-by-side.mjs path/to/index.html https://linear.app https://www.leica-camera.com https://www.teenage.engineering
```

---

## What's inside

**`ANTI-SLOP.md`** (the core, ~450 lines; the agent reads all of it):

| Section | What it does |
|---|---|
| **The one law** | *Slop is a default. Specificity is the opposite of slop. Beauty is what makes specificity land.* |
| **Benchmarks** | The numbers from 519 sites that matter most. |
| **The process** | Eight mandatory steps from brief to critique. |
| **10 signature moves** | Product as hero, type as image, the photograph, the object system, the live demo, the document, the index, real data, the manifesto, the color field. |
| **Through-line and identity** | The idea must shape at least three sections, not just the hero. A drawn wordmark, one owned graphic device, and one image rule. |
| **Make it desirable** | The moment of desire, sense vs. information by category, the screenshot test. |
| **Type, color, layout, shape, imagery, motion, copy** | Concrete rules with numbers, a craft bar for 3D and generated images, a banned-phrase list, and "never fabricate proof." |
| **The Slop Index** | 68 tells, including second-order ones. The hero must score 0. |
| **Critique protocol** | 14 tests: the five-second stranger test, swap, screenshot, thumbnail, squint, default, native material, skeleton, read aloud, real content, 390 px, accessibility, side by side with real references, accessory. |
| **Output contract** | The Design Plan and Critique blocks the agent must produce. |

**`ANTI-SLOP-REFERENCE.md`** (looked up as needed): full benchmark tables, each signature move in depth, **24 industry playbooks**, free typefaces with character (and the overused ones), **180+ reference sites** by category, starter CSS tokens, and the methodology.

**`tools/slop-check.mjs`**: loads a page in a headless browser and counts the mechanically detectable tells.

**`tools/side-by-side.mjs`**: screenshots your page next to reference sites, hero and full page, so the agent (or you) can see where it's weaker.

---

## The examples

Each folder has the page (`index.html`), the agent's Design Plan and self-critique (`DESIGN-PLAN.md`), its generated images, and desktop/mobile screenshots. Open the HTML files locally; they're interactive.

| Prompt | What the agent made |
|---|---|
| "landing page for an AI SaaS that turns sales calls into CRM updates" | **Ditto.** "CRM updates that cite the call." The hero is the working product: a call transcript where each highlighted sentence is threaded to the Salesforce field it filled, with a receipt (″ + timestamp) on every value. If nobody said it, the field stays empty. |
| "landing page for a dental clinic" | **Weaving Shed.** A family dentist in an old cotton mill where every chair sits under its own skylight: "You'll spend most of your check-up looking up." The sawtooth roof is the logo, the first visit is told minute by minute from the chair, and "raise your left hand and we stop." |
| "brick landing page, color red, 3d" | **Orrin Brickworks.** "Red bricks from a fire that never goes out." The page is fired red; the hero is one real-time 3D brick with ORRIN raised in its frog; a live kiln plan shows which chamber is firing; and the order form re-lays a 3D sample wall in the bond you pick. |
| "design a landing page for a luxury lighter brand" | **Kiribi.** "A brass lighter, hammered by hand." One object, made from a single sheet of brass in Tsubame. Every photo is lit only by its own flame, and you can type your initials to see them cut into the base. |
| "build a landing page for a gradient pack" | **Falloff.** "48 gradient backgrounds that stay smooth." The headline sits on the live gradient, a strip under it shows a typical export going grey next to theirs, the wordmark loses one weight per letter, and whatever you pick recolors a slide, an app screen, and a print under a loupe. |

All brands, people, prices, and facts in the examples are invented for the demo and labeled as such, and every photograph is generated and labeled illustrative. A real company would supply real photography (and, for the dentist, real faces). The file forbids fabricated proof, so there are no fake reviews, logos, or stats.

---

## More examples

Four more one-line prompts, built the same way: the file, the screenshot loop, the stranger test, and one round of design-director notes. No baselines for these; they're here to show range. Each folder in [`demos/`](demos/) has the page, the Design Plan, and screenshots.

![Four more sites built with ANTI-SLOP.md](demos/demos.jpg)

| Prompt | What the agent made |
|---|---|
| "make a website for a modern cycling 3rd space coffee shop" | **Musette.** "A cycling café at the bottom of Swain's Lane." The hero photo is cut to the shape of the hill, and that line returns as the café's quiet hours, each group ride's elevation profile, and the walk from the station. |
| "make a website for the sydney zoo" | **The zoo at kid height.** An unofficial concept: every animal is framed from a five-year-old's eye level, the giraffe in the hero comes down to meet the one-metre line, and a slider lines your child up against a meerkat, a koala, and a giraffe. Unverified facts are marked "to come." |
| "make a website for designer glasses made of carbon fiber" | **Tarn.** "Black carbon, one gold line." A single layer of gold fiber inside the carbon shows only at the cut edge; move a light across a live carbon weave; your size is already printed inside your current glasses. |
| "make me a interactive mini cafe website" | **Sanna.** A standing-only filter-coffee window in Bengaluru. The order is the interaction: choose strength, sugar, and "by-two," watch the coffee change, and get a numbered token to skip the queue. |

## The receipts

Everything is in [`research/`](research/): the per-site measurements, the section data, contact sheets of all 519 heroes and of each section type, full-page views of exemplars, and the scripts to re-run the whole study (about 15 minutes on a laptop).

## License

MIT. Use it, fork it, put it in your product. If it helps, link back.
