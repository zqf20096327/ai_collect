![bloodrig — say what you want, get a rigged, animated 3D model](https://github.com/user-attachments/assets/9ec5d631-1448-4206-9898-635226f38a06)

```sh
bloodrig make "an old wizard with a cauldron on one hand and a long wooden spoon as a staff"
bloodrig make "the hero in this picture" --ref concept.png
```

https://github.com/user-attachments/assets/4b30a555-81f1-4592-8454-042ef8c15de2

An AI writes a small recipe in JSON, bloodrig checks it and builds the model: mesh, bones, eight animations, materials. You get a `.glb` for Blender, Godot, Unity or Three.js, sprite sheets, or a web page to inspect it in.

**[Try BloodRig Studio live in your browser](https://eliasdevai.github.io/bloodrig/)** — spin curated models, tweak sliders, morph shapes, or download `.glb` files with zero install (runs locally in WebAssembly).

You can also write the recipe yourself:

```json
{ "preset": "orc", "body": { "height": 2.4 }, "look": { "weapon_r": "warhammer", "helmet": "horned" } }
```

One program without dependencies. No Blender, no Python, no GPU farm.

## Why a recipe

An AI that makes meshes gives you a heavy file of loose triangles that nobody can edit. A recipe is a small text you can read, change by hand, keep in git and send to
another player. The model follows from it in a fraction of a second, and it is the same model every time.

- **Clean skeletons, ready animations.** idle, walk, run, attack, cast, hit, die, cheer, and your own on top.
- **Real materials.** Cloth, hammered metal, leather, skin, fur, bone, wood, scales, stone, slime. Lava or rust in the cracks.
- **Common sense.** A spear stands on the floor, two fists meet on one shaft, a laptop comes to rest on the open palm. What floats, falls over or goes through a head is
  measured and goes back to the AI before you see it.
- **Weight, without asking.** What hangs is seen from its shape and material: a cloak on a spider, an apron, a lantern on a chain. It gets bones of its own, legs push it aside, the buttons on it go along, and a scarf or a wizard's beard stays outside the robe. It is worked out while the animation is baked and stored as plain keys, so every engine plays it, for nothing.
- **Nothing through anything.** Every animation is looked through before it is baked: hands move out of the way of an axe, and where a swing would hit a laptop or one's own head, another blow is chosen. Creatures too: whatever body you describe, its own shape decides how far it steps and swings. Not perfect yet: a big two-handed axe can still graze its owner for a moment, and very odd bodies still rub.
- **What has wings flies.** A phoenix never walks; a dragon stands on its feet and takes off to get anywhere. A golden ball with wings on a palm flutters. A UFO floats, and strikes with a beam.
- **Strict.** An unknown word in a recipe is an error that names the choices. bloodrig never guesses.

## What it makes

| | |
|---|---|
| **character** | people and everything that fights like one; 30 presets, any proportions |
| **monster** | 62 known species, from wolf and dragon to slime and beholder |
| **creature** | any other body: name the parts, bones and animations follow by themselves |
| **thing** | weapons, armour, chests, gates, trees, grass; lids open, a hero can wear it |
| **outfit** | hybrids: any head, body, arms, legs, helmet, wings and weapon from any other recipe on one skeleton |
| **skill** | spells, blows and traps as layers in time |

There is no list of looks. `style` is a set of free numbers for light, metal, wear, ink, bands, facets and pixels, so toy, dark fantasy, cartoon, low poly and
pixel art come from the same recipe.

## Install

On Linux (x86-64), download the program:

```sh
curl -LO https://github.com/Eliasdevai/bloodrig/releases/latest/download/bloodrig-linux-x86_64.tar.gz
tar xzf bloodrig-linux-x86_64.tar.gz && ./bloodrig --version
```

On a Mac, on Windows or anywhere else with [Node](https://nodejs.org) 18 or newer, no build needed:

```sh
git clone https://github.com/Eliasdevai/bloodrig && cd bloodrig
node tools/bloodrig.mjs make "a vampire with a spear"      # with Claude Code, or --ai "another command"
node tools/bloodrig.mjs build my.json --glb my.glb
```

That is the same engine as WebAssembly and gives the same `.glb`, byte for byte. Pictures, sprites, crowds and spells need the program itself.

Or build it. You need Docker, for the Blood toolchain:

```sh
docker build -t bloodrig-toolchain:0.0.25 tools/docker
tools/blood.sh blood build --release -o target/bloodrig
```

Put the program in your PATH, or write where it is wherever it says `bloodrig` below.

## Try it, without an AI

Open **[BloodRig Studio](https://eliasdevai.github.io/bloodrig/)** directly in your browser (or the [character mixer](https://eliasdevai.github.io/bloodrig/web/mix.html)) — nothing leaves your device.

Or run it locally:

```sh
echo '{ "preset": "orc" }' > orc.json
bloodrig build orc.json --glb orc.glb --view orc.html     # open orc.html in a browser
node tools/bloodrig.mjs build orc.json --glb orc.glb      # the same on a Mac or Windows, drop the .glb in any viewer
```

## Use

```sh
bloodrig guide                                             # all there is to know, for you and for an AI
bloodrig check my.json                                     # what is wrong with it, in words
bloodrig build my.json --glb my.glb --view my.html --hero my.png
bloodrig build my.json --frames sprites --outline 3        # sprites and frames.json
bloodrig build my.json --glb my.glb --lod 3                # with lighter versions for a distance
bloodrig crowd my.json --count 50 --seed 42 --out many     # 50 of a kind, nobody the same
bloodrig morph one.json other.json --steps 8 --out steps   # from one to another of the same kind
bloodrig skill fire.json --glb fire.glb --frames fire      # a spell
```

`make` uses [Claude Code](https://claude.com/claude-code) when it is installed. Another AI: `--ai "ollama run qwen3"` or `BLOODRIG_AI`; it gets the question on stdin and
answers on stdout. Or paste what `bloodrig guide` prints into any chat and ask for a recipe.

**Working with an AI agent?** [`SKILL.md`](SKILL.md) tells it how to use bloodrig by itself. [`AGENTS.md`](AGENTS.md) is for changing the engine.

## In a game

The engine is also a WebAssembly file (0.9 MB over the wire), so a game can build a character on the player's own device. In Three.js ([`web/three.js`](web/three.js)):

```js
import { bloodrig } from './three.js'

const orc = await bloodrig({ preset: 'orc' })
scene.add(orc.scene)
orc.play('walk')                                   // and orc.update(seconds) every frame
```

In Godot 4, with the program on the machine ([`tools/godot/bloodrig.gd`](tools/godot/bloodrig.gd)):

```gdscript
var orc := Bloodrig.build({"preset": "orc"})
add_child(orc)
Bloodrig.player(orc).play("walk")
```

Both of these are part of bloodrig, so the AGPL-3.0 goes for them too. A finished `.glb` in your game asks nothing of you.

## Why Blood

The whole engine is [Blood](https://github.com/anomalyco/blood) without a single dependency: mesh, bones, animation, cloth, renderer, the glTF writer. What a function
needs from the world stands in its type: `make_character` says `needs { std.tasks.Tasks }` and nothing else, so it cannot touch a file, a clock or the network. The
program runs that on all processor threads, a web page one after the other, with the same code, and both give the same `.glb`, byte for byte.

## Speed

Intel desktop with 12 threads, from reading the recipe to the finished file. The time an AI needs to write a recipe, half a minute or more, comes before that.

| | |
|---|---:|
| Orc, 16 000 triangles, 8 animations, `.glb` with materials | 0.21 s |
| Dragon with one melted skin, `.glb` with materials | 0.11 s |
| 50 different orcs, `.glb` with materials | 6.5 s |
| 54 sprites of 384 × 384, on the CPU | 0.75 s |

## Good to know

- It is made for stylised models. It does not make realistic people.
- `--ref` gives a likeness, not a copy: a good first draft that you can edit.
- A `.glb` cannot fade or tear like the pictures do, so fire looks better in sprites than in a plain viewer.
- Blood is pre-alpha, so this is pinned to v0.0.25.

## Support

bloodrig is free and stays free. If it saves you time, you can [buy me a coffee through GitHub Sponsors](https://github.com/sponsors/Eliasdevai).

## License

Built by [Elias (@Eliasdevai)](https://github.com/Eliasdevai).

bloodrig is licensed under the **GNU AGPL-3.0** — see [`LICENSE`](LICENSE) and [`LICENSE-EXCEPTION`](LICENSE-EXCEPTION).

- **Your generated assets are 100% yours** (formal AGPL-3.0 Section 7 exception in [`LICENSE-EXCEPTION`](LICENSE-EXCEPTION)). Any `.glb` models, sprite sheets, images, or HTML viewers produced by bloodrig can be used freely in any personal or commercial game with no copyleft restrictions.
- **Changes to bloodrig itself** (including running a modified version as a web service) must stay open under AGPL-3.0 and retain attribution.
- Need to embed the engine or `bloodrig.wasm` inside a closed-source commercial product? Reach out via [GitHub](https://github.com/Eliasdevai) for a commercial license.

## Thanks

All models are made by bloodrig itself. The bone layout and the basic animations of people started from KayKit by [Kay Lousberg](https://kaylousberg.com) (CC0).
