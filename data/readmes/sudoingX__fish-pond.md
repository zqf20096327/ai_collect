# Fish Pond

A prompt benchmark for agentic coding models, by [@sudoingX](https://x.com/sudoingX).

Give a coding agent this repo and one prompt, and it builds a 3D koi pond in Three.js into an empty `src/` folder. The
spec, the tests and the project files are all here, with no code from any model's build, so every run starts from
identical text and gets graded by the same tests.

## What gets built

A small garden koi pond seen from above at an angle, as a Vite + Three.js project. A kidney-shaped basin is ringed with
mossy stones, a waterfall spills off three boulders at the back, five stepping stones cross the front and pebbles cover
the floor. Nine koi in seven varieties swim slow loops, dart away from ripples, rise to eat floating pellets and come
up to the surface now and then. The clear water has waves and click ripples over a floor that deepens toward the
middle, with caustics, lily pads, two water lilies, reeds and thousands of grass blades around it, plus a title, a
legend, floating tags and Feed, Labels, Auto-rotate and Reset buttons.

Text-only models get the same grade. Every colour, size and position is written out as a value, and the smoke test
checks the render for them.

## Files

| file | what it is |
|---|---|
| `PROMPT.md` | the prompt to give the agent |
| `FISH_POND.md` | the spec: rules, module contract, scene, palette, notes on the hard parts |
| `tests/fish_pond.acceptance.test.js` | the 15 acceptance tests (Vitest) |
| `tests/visual.smoke.spec.js` | the visual gate, 2 checks (Playwright) |
| `package.json`, `vite.config.js`, `vitest.config.js`, `index.html` | the project files |
| `CHANGES.md` | what changed between versions |

The agent writes only `src/`. The tests and the project files are the grade, so it must not edit them.

## Run it

1. Clone the repo, or download the ZIP, into a fresh folder.
2. Start your agent in that folder and give it the prompt from `PROMPT.md`.
3. Watch it build live at http://localhost:5173.

Needs Node.js 18 or newer with npm (tested on 20 and 22). The prompt has the agent install Chromium through Playwright
for the visual gate.

## The grade

Done means `npm test` is 15 of 15 green and `npm run smoke` is 2 of 2 green. The node suite grades structure, counts
and behaviour: the pond outline and floor, the water and its ripples, the rocks and the waterfall, a minute of koi
swimming inside the pond under the speed cap, a koi fleeing a ripple and eating a pellet, the plants and the seeded
layout. The Playwright smoke test loads the page twice, once with `?clean` to check the default view for water,
stones, koi colours, grass and real colour variety, and once with the UI on, which must run with zero errors and show
the pond.

To grade a run yourself, check that `git status` lists nothing but `src/`, then run `npm test`, start `npm run dev`
and run `npm run smoke`. Report what section 8 of `FISH_POND.md` asks for: both test results, the smoke stats line,
and the model, harness and hardware the run used.

## Versions

v1.1 is current. v1, the one-file version behind the first runs, is the `v1` tag. `CHANGES.md` lists what changed.

## Share your run

Post your build and tag [@sudoingX](https://x.com/sudoingX) on X.

## License

Apache-2.0, see [LICENSE](LICENSE).
