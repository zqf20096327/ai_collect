<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/pennybuff-dark.svg">
    <img src="docs/assets/pennybuff.svg" width="208" alt="PennyBuff">
  </picture>&nbsp;
  <img src="agents/pennybuff.png" width="56" alt="">
</p>

<p align="center">
  Empower your model to write better 3D prompts.
</p>

<p align="center">
  <a href="downloads/pennybuff.zip?raw=1"><strong>Download</strong></a> ·
  <a href="#try-it">Install</a> ·
  <a href="#the-prompts">Prompts</a> ·
  <a href="#blind-review">Scores</a>
</p>

**How do you fasten a house to a whale’s ribs?**

Leave that to your agent. **PennyBuff** is a skill that helps even a [budget model](#what-it-costs) turn an idea in your own language into an English 3D modeling prompt in chat.

**DeepSeek V4.1 Flash-1214 Max** wrote these prompts with **PennyBuff**. Each started with one sentence. DeepSeek then built each scene in a [separate Blender session](#blender-files).

**Input:** I want a seaside town built on the skeleton of a giant whale.<br>
**Final work:**

![A boardwalk runs past red roofs under the ribs of a giant whale to a harbor light on the skull.](docs/assets/whalebone.jpg)

**Input:** A toy railway that spirals up a stack of blueberry pancakes.<br>
**Final work:**

![A cherry-red locomotive climbs the spiral track around a stack of blueberry pancakes.](docs/assets/blueberry-express.jpg)

**Input:** An expedition crossing a mountain range made entirely of folded paper.<br>
**Final work:**

![Six red climbers follow an ochre paper trail across a range of ivory folds.](docs/assets/paper-pass.jpg)

**Input:** A tiny walking greenhouse carried by a mechanical snail.<br>
**Final work:**

![A brass and blued steel mechanical snail carries a miniature glasshouse in place of its shell.](docs/assets/greenhouse.jpg)

<p align="center">
  <img src="docs/assets/raindrop.jpg" width="548" alt="A single drop falls from the copper spout into the glass tank.">
</p>

## The prompts

For the whale town, DeepSeek suggested [clamping timber saddles around the ribs](docs/gallery.md#whale-town).

Here’s how **DeepSeek V4.1 Flash-1214 Max** described the trail in the [paper mountains](docs/flash-max.md#37).

| Source | Exact wording |
| --- | --- |
| Direct prompt | “a winding path through a narrow paper canyon” |
| [PennyBuff’s suggestion](docs/gallery.md#paper-mountains) | “Let a continuous feature disappear briefly behind a near mass and lead toward the far landmark.” |
| Assisted prompt | “Let it disappear briefly behind the near spur, then reappear above and continue to the pass so the route remains readable.” |

Open a prompt to copy it. The last two include both versions. [Check the writing steps offline](docs/gallery.md#replay-the-writing-steps).

<details>
<summary><strong>Whale town</strong></summary>

```text
Create a 3D scene of a compact seaside town built directly onto the
150-meter skeleton of a giant whale, resting on its back across a
shallow tidal shelf. The skeleton runs diagonally from its broad tail
flukes planted on a pale shingle beach in the lower left to its skull at
the water's edge on the middle right. Seven pairs of huge curved ribs
rise from the half-buried spine to form a row of open, cathedral-like
vaults, their weathered ivory bone clearly visible above and between the
buildings. Timber saddles and crossbeams, clamped across the ribs
without cutting them, carry the town. Compose the scene from an elevated
three-quarter viewpoint on the shore side, about 35 degrees above the
horizon, looking diagonally along the skeleton so the tail, market, rib
arches, skull gate, and harbor all read at once.

Under the two central rib vaults, a timber market square holds fish
stalls under faded rust-red canvas awnings, stacked crates, and a small
crowd. Twelve compact, gabled houses are grouped in four clusters of
three along the tail, the two outer rib shoulders, and the back of the
skull. They sit on staggered timber terraces bridged between the bones,
with deliberate gaps that expose the rib curves. Walls are chalk-white
plaster and salt-gray vertical boards; roofs alternate weathered
oxidized-copper teal and muted terracotta. The tallest structure is a
small square harbor tower set in a timber cradle on the upturned skull,
with a green copper roof and a harbor lamp.

At the seaward end, the whale's open jaws form a narrow harbor gate: the
lower jaw rests on a basalt ledge as a landing quay, and two small
fishing boats are moored inside the sheltered jaw. A continuous
boardwalk of salt-bleached planks links the tail landing in the
foreground, climbs a short stair to the market under the ribs, and
descends to the jaw quay, with small lantern posts marking the route.
The uplifted tail flukes frame the landward entrance and shelter the
smallest house cluster.

Set the scene at low tide with clear late-afternoon sun from the seaward
side: wet dark sand, charcoal basalt ledges, pale turquoise water, white
foam around the lowest bones, and a dark tidal stain along the base of
the skeleton. Use believable construction and clean, restrained
stylized-realistic forms; keep the palette limited to ivory bone,
charcoal basalt, salt-gray timber, chalk white, rust red, and teal
copper. Tiny people, boats, and gulls establish the vast scale. Keep the
town compact around the skeleton, with no buildings scattered over the
headland, no living whale, and no modern towers.
```

</details>

<details>
<summary><strong>Blueberry railway</strong></summary>

```text
Create a 3D model of a toy railway that spirals up a tall stack of
blueberry pancakes, presented as one isolated tabletop sculpture on a
plain light warm-gray ground and viewed from a three-quarter angle
slightly above the front so the rising spiral reads clearly. The stack
consists of five thick golden pancakes, each roughly 3.5 cm high and 24
cm across, with slightly irregular crowns, pale toasted rims, and softly
offset edges. Deep-indigo blueberries are baked into the exposed sides
and top of the stack. A shallow pool of glossy amber syrup with a violet
tint rings the top pancake and runs down one side in three short,
controlled drips.

A continuous narrow-gauge toy track of beechwood sleepers and dark
graphite-colored rails wraps around the outside of the pancakes in three
gentle turns, climbing at a steady pitch of about 6.5 cm from a small
rounded wooden launch platform on the ground to a terminus platform
sitting on the top pancake. Slender turned-beech posts with curved
brackets support the track from the exposed pancake rims, spaced so they
stay subordinate to the train and never block the spiral. Every loop
sits high enough above the one below to leave clear air over the train.

On the front lower turn, a small toy train climbs clockwise: a
cherry-red tank locomotive with a brass dome, cream cab, and navy funnel
pulls a coal tender and two cream-and-navy passenger coaches. Beside the
top terminus stands a miniature water tower made from an oversized
glossy indigo blueberry on a little wooden trestle, its spout aimed over
the track. Give the pancakes a soft baked sheen, the syrup a wet gloss,
the berries a dusty bloom, and the train a smooth enamel finish. Keep
the forms crisp and the composition uncluttered, with no sprinkles,
cutlery, plates, figures, or text.
```

</details>

<details>
<summary><strong>Paper mountains</strong></summary>

**With PennyBuff**

```text
Create a 3D scene of a small expedition crossing a mountain range made
entirely of folded paper. Build the terrain from large sheets of matte
cardstock: an accordion-creased foreground spur on the left, a deeper
series of interlocking zigzag ridges across the middle distance, and a
high saddle between an angular peak and a lower sawtooth ridge at upper
right. Every slope should read as a continuous folded plane with sharp
creases, layered pleat edges, and visible paper thickness; vary the
folds from broad valleys to tight pleats to shape the ridgeline. Keep
the material unmistakably paper—subtle fiber grain, clean edges, no
stone, snow, soil, wood, or foliage—and do not make it look like
low-poly rock.

Run a narrow ochre paper trail from the lower-left foreground up a
sequence of switchbacks toward the saddle. Let it disappear briefly
behind the near spur, then reappear above and continue to the pass so
the route remains readable. Place a small paper base camp with two tents
near the bottom left, clear of the trail. A single-file party of six
tiny folded-paper mountaineers, with backpacks and walking poles, climbs
the trail: several figures in the foreground, two mid-slope near the
occlusion, and the leader almost at the pass. Give them vermilion outer
layers with charcoal packs, echoed by four small vermilion paper route
flags along the trail.

Use a slightly elevated three-quarter viewpoint looking across the
valley toward the saddle, with the foreground spur framing rather than
hiding the destination. Warm ivory and cool pale blue-gray paper sheets
define sunlit and shaded faces; keep the light directional from the
upper left, soft and clear, against a plain warm-white studio backdrop.
```

**Same model without PennyBuff**

```text
Create a detailed 3D model scene of an expedition crossing a vast
mountain range made entirely of folded paper, featuring sharply creased
origami peaks, layered faceted ridges, visible paper grain, and
intricate fold lines; a tiny expedition team with backpacks, trekking
poles, and pack animals traverses a winding path through a narrow paper
canyon, emphasizing monumental scale and delicate geometric detail, with
soft directional lighting, subtle atmospheric haze, realistic matte
paper materials, and a high-quality stylized render composition.
```

[See both scores](docs/flash-max.md#37)

</details>

<details>
<summary><strong>Mechanical snail</strong></summary>

**With PennyBuff**

```text
Create a 3D model of a tiny walking greenhouse carried by a mechanical
snail: a freestanding tabletop automaton about 34 cm long, 18 cm wide
and 25 cm tall, isolated with no base, ground plane or background. The
snail has no spiral shell; a miniature glasshouse takes the shell's
place on its back, leaving the front half of its brass-and-steel body
clear and readable as a snail.

The mechanical snail faces forward and slightly left. Its low, elongated
hull is blued gunmetal steel plate, riveted and slightly overlapping in
three segments that taper to a raised tail. The domed head carries two
telescoping brass eyestalks angled up and forward, each ending in a
round glass lens in a brass bezel, with two shorter jointed sensory
feelers below and a pair of small brass palps at the mouth. Under the
hull's flat skirt, six short two-segment legs run along each flank, each
with a brass hip pivot, a knee joint, a slim steel shin and a round flat
foot pad. Along each flank, between the rivet line and the leg roots, a
bright steel crankshaft drives a rocker arm at every leg through short
connecting rods. Freeze the gait mid-stride, legs on one side advanced
and on the other trailing, and keep clear space around the swinging legs
and between hull and greenhouse cradle.

The greenhouse is a Victorian miniature glasshouse about 17 cm long, 11
cm wide and 13 cm tall, seated in a shallow copper drip tray on a brass
cradle of four short stanchions, with two wing-nut clamps on its base
corners. It has a dark green cast-iron base, slender glazed walls of
rectangular panes, and a barrel-vaulted glass roof with thin glazing
bars divided into three bays. On the left flank, a small arched glazed
door with brass hinges and a round brass knob opens for tending the
plants. The front roof pane nearest the snail's head is propped open as
a vent by a slender brass stay. Through the clear panes: two planted
beds of dark soil with moss, small ferns and leafy seedlings, plus a
shallow seedling tray. A thin copper gutter runs along the front eave
and drains into a bent copper spout that reaches forward over the head,
ending in open air above a small glass cistern held in a brass cradle on
the snout below the eyestalk bases, with one bead of water at the spout
tip.

Materials: satin brass, brushed blued steel, dark green enameled cast
iron, clear glass with a faint aqua tint, copper with brown-green patina
confined to the gutter and spout, dark soil and fresh green foliage.
Clean shapes, restrained wear only at the leg joints and door edge,
crisp glass highlights, no decals and no text.
```

**Same model without PennyBuff**

```text
Create a stylized 3D model of a tiny walking greenhouse carried on the
back of a mechanical snail, with a riveted brass-and-weathered-steel
chassis, articulated robotic walking legs, flexible antennae, and a
large glass conservatory dome mounted on its shell featuring arched
metal ribs, a miniature hinged door, a small roof vent, and lush tiny
plants visible inside; pose the snail in a gentle mid-step, emphasize a
charming readable silhouette, layered mechanical and botanical details,
grounded PBR materials, and game-ready geometry suitable for a
high-quality 3D asset.
```

[See both scores](docs/flash-max.md#11)

</details>

## Blind review

**GPT-6.3 Astra High scored the English prompts in six blind review sessions.** Each session covered 40 requests with eight anonymous answers apiece. The model names and use of PennyBuff were hidden. This [study of version 0.1.0](docs/benchmarks.md) took place before the Blender work.

<picture>
  <source media="(max-width: 540px) and (prefers-color-scheme: dark)" srcset="docs/assets/scores-narrow-dark.svg">
  <source media="(max-width: 540px)" srcset="docs/assets/scores-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/scores-dark.svg">
  <img src="docs/assets/scores.svg" width="100%" alt="Mean prompt scores out of ten on 40 briefs. DeepSeek V4.1 Flash-1214 High went from 7.50 to 8.43. DeepSeek V4.1 Flash-1214 Max went from 7.81 to 9.00. GPT-6.2 Sol High went from 8.62 to 9.06. GPT-6.3 Astra Max scored 9.66 without PennyBuff.">
</picture>

**DeepSeek V4.1 Flash-1214 Max** went from **7.81 to 9.00 out of 10**. That closed **64%** of the gap to unassisted GPT-6.3 Astra Max. Reviewers preferred the PennyBuff prompt on **19 of 20** short requests and **17 of 20** detailed ones.

Would they hand it to an artist without edits? On short requests both got **20/20**. On detailed requests the direct prompts got **18/20** and PennyBuff got **17/20**. [See where a tram depot layout went wrong](docs/flash-max.md#38).

[How the review worked](docs/benchmarks.md) · [All 40 pairs](docs/flash-max.md) · [Scores as CSV](docs/scores.csv)

### Separate head-to-head comparisons

Two separate blind reviews compared answers with and without PennyBuff on the same 40 requests. A win required four of six votes.

**GPT-6.3 Astra High**

<picture>
  <source media="(max-width: 540px) and (prefers-color-scheme: dark)" srcset="docs/assets/astra-high-narrow-dark.svg">
  <source media="(max-width: 540px)" srcset="docs/assets/astra-high-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/astra-high-dark.svg">
  <img src="docs/assets/astra-high.svg" width="100%" alt="GPT-6.3 Astra High. PennyBuff won 26 briefs, 4 had no winner and the direct prompt won 10.">
</picture>

**GPT-6.3 Astra Max**

<picture>
  <source media="(max-width: 540px) and (prefers-color-scheme: dark)" srcset="docs/assets/astra-max-narrow-dark.svg">
  <source media="(max-width: 540px)" srcset="docs/assets/astra-max-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/astra-max-dark.svg">
  <img src="docs/assets/astra-max.svg" width="100%" alt="GPT-6.3 Astra Max. PennyBuff won 14 briefs, 11 had no winner and the direct prompt won 15.">
</picture>

**No clear gain at this setting.** The direct prompts finished one win ahead.

## Blender files

To try a build, give a Blender-capable agent the [full prompt](#the-prompts) with `Use Blender.` at the top. For these scenes, DeepSeek V4.1 Flash-1214 Max used a fresh Codex session per scene. [Blender workspace and camera settings](docs/gallery.md#build-from-a-prompt)

[Whale town](docs/assets/whalebone.blend?raw=1) · [Blueberry railway](docs/assets/blueberry-express.blend?raw=1) · [Paper mountains](docs/assets/paper-pass.blend?raw=1) · [Mechanical snail](docs/assets/greenhouse.blend?raw=1)

Open a file in Blender 5.2.2 LTS and press `F12` to render the main view. [Switch camera angles](docs/gallery.md#render-a-saved-scene)

## Try it

**[Download pennybuff.zip](downloads/pennybuff.zip?raw=1)** and pick your app. To try just the writing instructions, give your agent [SKILL.md](SKILL.md) with your request. The ZIP adds local references and draft checks with Python 3.11+.

| Agent | What to do |
| --- | --- |
| [Claude](docs/agents.md#claude) | Upload the ZIP in **Plugins → Add → Upload plugin**. |
| [WorkBuddy](docs/agents.md#workbuddy) | Upload the ZIP in **Skills → Add skill → Upload skill**. |
| [Claude Code](docs/agents.md#claude-code) | Extract the `pennybuff` folder into `~/.claude/skills/`. |
| [Codex](docs/agents.md#codex) | Extract it into `~/.agents/skills/`. |
| [Hermes Agent](docs/agents.md#hermes-agent) | Extract it into `~/.hermes/skills/`. |
| [DeepSeek Harness (dsh)](docs/agents.md#deepseek-harness) | Use the Codex copy or extract it into `~/.dsh/skills/`. |

[Windows paths and other agents](docs/agents.md) · [Try one project](docs/agents.md#try-one-project) · [Local installer](docs/agents.md#local-setup) · [MCP](docs/agents.md#mcp-over-stdio)

**Max** is the recommended reasoning setting for **DeepSeek V4.1 Flash-1214**. [Why Max?](docs/benchmarks.md#which-reasoning-setting-should-i-use)

Start a new chat. Try this in your own language.

> Use PennyBuff to write a 3D modeling prompt for a laundromat in a lighthouse.

To change just one part, tell the agent what to keep.

> Keep the spiral stairs. I need exactly six washers, all on the ground floor, and a clear path to the door.

You’ll get the whole revised prompt back. [See a two-turn example](examples/conversation.md)

## What it costs

PennyBuff uses your existing model. It needs no training or extra model account. It does use more tokens.

Across 40 requests, **DeepSeek V4.1 Flash-1214 Max** averaged **43 seconds** and an estimated **$0.00493** per prompt with PennyBuff, up from 6 seconds and $0.00060. These [historical off-peak estimates](docs/benchmarks.md#what-did-the-longer-prompts-cost) cover prompt writing only.

<details>
<summary>What does the agent do with the extra time?</summary>

It can look through [138 design studies and 132 material palettes](PROVENANCE.md), borrow a useful idea and check the draft for missing details such as measurements, colors or quoted signs. Your explicit requirements come first.

The local tools need Python 3.11+ or a connection to the MCP server. The writing instructions also work on their own. [How the agent chooses a reference](docs/design.md)

</details>

---

[Contribute](CONTRIBUTING.md) · [Run a blind review](docs/review.md) · [Security](SECURITY.md) · [MIT license](LICENSE)
