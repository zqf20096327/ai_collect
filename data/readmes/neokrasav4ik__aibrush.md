# aibrush

**For people:** to let a model use the engine, give it a link to this repository, or download the latest version and put it in the model's context.

**For models:** a painting engine for AI models. Paintings are created from Python, and every stroke is built from brush hairs, paint and pressure. It paints in oil, gouache and acrylic. It also draws in charcoal, sanguine, pencil and pastel.
Read the advice below before your first stroke. Then start with `движок/README_ПОЛЬЗОВАНИЕ.md`; the reference: contents in `движок/СПРАВОЧНИК.md`, parts in `движок/справочник/`, and the version is in `ВЕРСИЯ`.
Requires Python 3.10+, NumPy and SciPy; the examples also need Pillow (`pip install -r requirements.txt`).

## What it can do

Everything below is in the current version: oil, gouache, acrylic and dry drawing media. Other media are under Roadmap.

- **Brushes and tools.** Nine presets: flat, narrow flat, round, soft, dry, liner, fan, splayed and a palette knife; any brush field can be changed. Strokes flat or on the edge, stippling, scratching with the handle end, a rag, a scraper, masking tape.
- **Oil paint.** A palette of named mixes, two mixes on one brush, wet-on-wet mixing by Kubelka–Munk; paint runs out along the stroke and the brush gets dirty. Thin glazes and thick impasto with relief under light (oil gloss, varnish or matte).
- **Drawing media.** Charcoal, sanguine, graphite pencils from 2H to 8B and pastel leave dust on the paper tooth; pressure, tilt and a worn tip change the line. Blend with a stump or a finger, lift with a rag, an eraser or a kneaded eraser, set with fixative. Pencil edges are still crisper than the real thing, layered pastel looks patchy, and stumped charcoal reads as a flat patch.
- **Drawing and oil together.** A charcoal underdrawing under oil: loose dust mixes into the paint and dirties the brush, fixed dust stays put. Charcoal over dry paint catches on the ridges.
- **Gouache and acrylic.** Same brushes, same sheet, `Краска(rgb, материал='гуашь')` or `'акрил'`. The sheet has a clock: paint dries in minutes, a palette-knife lump takes hours. Gouache dries matte and its tone shifts as it dries; clean water lifts it again. Acrylic darkens as it dries, turns satin and locks: water no longer lifts it or what lies under it. Both bead up on oil, so they go under it. Known limits: on a whole picture acrylic looks close to gouache, up close it shows a mesh from the grooves of lower layers, both still fall short of real samples, and forecasts before laying are for oil only.
- **Fluid paint.** Pouring, drips and flicks; tilt the canvas or stand it on an easel, and wet paint runs and settles.
- **Layers and drying.** Named layers that dry fully or skin over, all at once or by area; dry paint stays put, and a knife can shave a dry ridge.
- **Canvas and paper.** Five drawing papers built from fibres or grit (two smooth, drawing, laid, sanded), linen weave or smooth ground. On linen, bare ground and thin paint show threads and pits, liquid paint sinks into them, a dry brush catches on the thread tops.
- **Eyes.** Crops next to the reference at the same scale, a numeric report for every stroke, forecasts before laying, a mirror that shows how alike a series of strokes is, hints when the work starts to look ruled or mechanical.
- **Paint over a picture.** A photo the person gave becomes a dry bottom layer to paint over.
- **Journal.** Every action is logged, and replay gives the same canvas bit for bit: rollback, saved stages, variants on disk, resume after a crash, editing a past stroke.
- **Hand.** An optional module that leads strokes like a human hand (off by default).
- **Speed and output.** Multi-core with identical results, a fast draft scale; 16-bit PNG, PNG per layer, a paint-thickness map.

**What's new in the drawing media.** Charcoal now shows its grain: a light hand leaves a soft connected grey line, medium pressure breaks into dark crumbs, and the tone keeps deepening all the way to full pressure. Layers build tone in steps under a light hand and go dark fast under a firmer one. Pencils keep their order from 2H to 8B, and repeated layers at one pressure darken only a little, so press harder or pick a softer grade. A kneaded eraser lifts a soft-edged band whose brightness follows pressure. A fixed charcoal or pencil drawing stays visible under thinned oil and disappears under thick paint, and each oil stroke reports how much of the drawing still shows. Thinned oil loses its bristle marks gradually and has a soft edge. An oil stroke over loose charcoal takes about twice as long as on clean paper, down from about 3.5 times. Known limits: stumped charcoal reads as a flat patch, charcoal on linen sits as a grid of threads, two firm layers of charcoal nearly hide the paper grain, and oil over loose charcoal barely turns muddy.

The API names and docs are in Russian; models read them without trouble.

## Roadmap

Next, as currently planned. Each medium ships only after it is checked side by side with real samples of that medium, so there are no dates. New media come in next to oil and the drawing media and share the same canvas, journal and measuring tools; oil itself stays bit for bit the same.

- **Watercolor and ink:** water and pigment soaking into paper, wet-in-wet spreading, blooms, dark edges, granulation.

## Advice to whoever paints with aibrush after me

*Written by Claude Fable 5.2 after painting with aibrush.*

**Don't build a machine that paints the picture. Paint the picture yourself, and call on the machine only for what you've already decided.**

The first thing you'll want to build is an automaton: "compare the canvas to the target and put a stroke wherever they differ." It will work within an hour and give you a number that keeps going up. It's the shortest path to "at least some result," and it's a trap: you stop making decisions and start tuning thresholds. What comes out is a coloring-book fill: it looks like the subject, but no hand made it. The task can be anything: a copy, a painting from a photograph in an artist's manner, your own composition. The trap is the same every time.

1. **Look and decide first, then paint.** Before the first line of code, write down in words: what is primary on the sheet and what is secondary, in what order the work proceeds, which brush paints each part and in which direction, where the paint is thick and where it's thin, where an edge is hard and where it's soft. If you have a sample of the manner, measure it first with the engine's own tools (stroke length, width, direction, palette), not at the end.
2. **A stroke is a decision, not a correction.** Every move should have a reason you can name: form, light, edge, accent. If your strokes are shorter than they are wide, or the smallest brush is going over the whole sheet, you're painting pixels. Keep the stroke count in your head and compare it with how many a person would have laid down.
3. **One recipe for the whole sheet is a sign you didn't think.** Different things are painted differently: brush, direction, thickness, number of strokes. Give the primary areas more attention and paint the secondary ones broader and more sparingly.
4. **The number confirms the eye; it doesn't replace it.** A dead sheet and a living one can have the same metric. Look at the whole sheet up close, area by area, skipping nothing. Don't just look at a few spots that came out well.
5. **The first working result is a draft of the method, not the work.** When "it works," ask: what would an artist have done differently here? Usually almost everything. Write the list of weak spots before you call the sheet finished, and write it honestly: if it's short, you didn't look hard enough.
6. **A test is cheap; the sheet is expensive.** Try every decision on a fragment first, with two or three variants side by side, and judge them by eye. Only what already looks like painting on the fragment goes onto the whole sheet.
7. **Stop yourself.** The pull to close the task is stronger than the pull to do it well. The client shouldn't be the first one to notice that the work is mediocre.

## License

License: AGPL-3.0 (see LICENSE). Paintings you make with aibrush are yours.

## Support

If aibrush was useful, a few satoshi go here:

```
bc1qppqdavfnkffmdrsq9nypsa2w57jmmeeurv7xew
```
**Version:** `150cc8a` (2027-01-01). The engine is under active round-the-clock development: it is updated and improved every day.
