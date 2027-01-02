<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/logo-dark.png"><img src="docs/readme/logo-light.png" alt="tellgis" width="330"></picture></p>

<p align="center"><b>Ask for the map. Get one you can trust.</b><br>
An open source skill that lets AI agents do your QGIS work,<br>and checks the result for the mistakes that never show an error.</p>

<p align="center">
<a href="https://github.com/abdelaalimouid/tellgis/actions/workflows/tests.yml"><img src="https://github.com/abdelaalimouid/tellgis/actions/workflows/tests.yml/badge.svg" alt="tests"></a>
<a href="https://github.com/abdelaalimouid/tellgis/releases/latest"><img src="https://img.shields.io/github/v/release/abdelaalimouid/tellgis" alt="latest release"></a>
<a href="https://pypi.org/project/tellgis/"><img src="https://img.shields.io/pypi/v/tellgis" alt="version on PyPI"></a>
<a href="LICENSE"><img src="https://img.shields.io/github/license/abdelaalimouid/tellgis" alt="MIT licence"></a>
</p>

<p align="center"><a href="https://abdelaalimouid.github.io/tellgis/">Website</a> &nbsp;&nbsp; <a href="#install">Install</a> &nbsp;&nbsp; <a href="#what-it-checks">What it checks</a> &nbsp;&nbsp; <a href="https://github.com/abdelaalimouid/tellgis/discussions">Ask a question</a> &nbsp;&nbsp; <a href="CONTRIBUTING.md">Contribute</a></p>

## Claude got this image wrong 10 times out of 10

<table>
<tr>
<td width="50%" valign="top"><img src="site/img/spot/midelt_wrong.webp" alt="Vegetation map around Midelt, too green" width="100%"><br><b>NDVI 0.260</b><br>Claude Sonnet 5.6 alone: 10 runs out of 10.</td>
<td width="50%" valign="top"><img src="site/img/spot/midelt_right.webp" alt="The same vegetation map with the right values" width="100%"><br><b>NDVI 0.169</b><br>The same model with tellgis: 10 runs out of 10.</td>
</tr>
</table>

Same satellite image, same question: the mean vegetation index (NDVI). The archive had already subtracted a correction from the pixels, but its metadata still asks for it. Each time, Claude saw the conflict and mentioned 0.169 as the alternative, then subtracted again and answered 54 % too high. In the original archive every pixel is exactly 1,000 higher, so the correction had been made.

Across six small jobs, three runs each, Claude alone was right 14 times out of 18, and 18 out of 18 with tellgis. Three of its four misses were this image. It got four of the jobs right every time without help, including the false towns below. This is one model and a small test, other models may do better, and four of the six jobs use tellgis's own demo images. [How it was measured](benchmark/README.md)

## One of these maps shows towns that don't exist

<table>
<tr>
<td width="50%" valign="top"><img src="docs/readme/towns_wrong.webp" alt="Land cover map speckled with red built-up land" width="100%"><br><b>284 ha of towns</b> (in red)<br>The class numbers were averaged. QGIS gives no warning.</td>
<td width="50%" valign="top"><img src="docs/readme/towns_right.webp" alt="The same land cover map with almost no built-up land" width="100%"><br><b>4 ha of towns</b><br>The same data, with the classes kept as they are.</td>
</tr>
</table>

Land cover is stored as numbers: crops are 40, bare ground is 60, and towns are 50. Put this map in another coordinate system with averaging, and the edge between a field and bare ground comes out near 50. Colour it by class and towns appear where nothing was built.

tellgis stops the job when this happens. It knows [40 mistakes like this one](docs/RULES.md). **[Can you spot four more?](https://abdelaalimouid.github.io/tellgis/#wrong)**

## You ask, you get the map

![A request for a vegetation map around Azrou, the steps the agent took, then the finished map with the area of each class](docs/demo.gif)

A real run, sped up: one sentence in, the map and its QGIS project out, 134 seconds later. Six more requests, on real data from the Middle Atlas in Morocco:

<table>
<tr>
<td width="33%" valign="top"><img src="docs/readme/forest.webp" alt="Map made from the request: How much of the Ifrane park is forest?" width="100%"><br><b>How much of the Ifrane park is forest?</b><br>29,959 ha, 50 % of the park.</td>
<td width="33%" valign="top"><img src="docs/readme/vegetation.webp" alt="Map made from the request: Map the vegetation of the park in five classes." width="100%"><br><b>Map the vegetation of the park in five classes.</b><br>Dense vegetation covers 23,602 ha.</td>
<td width="33%" valign="top"><img src="docs/readme/squares.webp" alt="Map made from the request: Average it for each 4 km square." width="100%"><br><b>Average it for each 4 km square.</b><br>56 squares, with a vegetation index from 0.25 to 0.64.</td>
</tr>
<tr>
<td width="33%" valign="top"><img src="docs/readme/slope.webp" alt="Map made from the request: Make a slope map of the hills near Azrou." width="100%"><br><b>Make a slope map of the hills near Azrou.</b><br>21 % of the land is steeper than 20 degrees.</td>
<td width="33%" valign="top"><img src="docs/readme/watershed.webp" alt="Map made from the request: Draw the watershed of this stream." width="100%"><br><b>Draw the watershed of this stream.</b><br>123.7 km² drain to that point.</td>
<td width="33%" valign="top"><img src="docs/readme/near.webp" alt="Map made from the request: Show everything within 500 m of a stream." width="100%"><br><b>Show everything within 500 m of a stream.</b><br>78,840 ha lie within 500 m of a stream.</td>
</tr>
</table>

## Install

You need QGIS 3 or 4, and an AI agent that can run commands on your computer, such as Claude Code or Codex. A chat in the browser can't do it.

```bash
npx skills add abdelaalimouid/tellgis -g
```

`-g` adds it for every project. Without it, the installer may add it only to the folder you are in.

Then open a folder with your agent and ask. This one needs no data of your own:

> Map the vegetation in a 10 km square around Azrou, Morocco, from a clear Sentinel-2 image of last spring. Five classes, and the area of each.

With your own files:

> Put wells.csv on a map with the communes, and tell me how many wells each one has.

<details>
<summary>The installer says "Med Risk". Why?</summary>

The installer shows three automatic security checks. Snyk gives a medium label for [two reasons](https://skills.sh/abdelaalimouid/tellgis/tellgis/security/snyk): tellgis can read OpenStreetMap data, which anyone can edit, and it can write a rules file (`CLAUDE.md` or `AGENTS.md`) in your project, once you approve it. What it does on your computer is listed in [SECURITY.md](SECURITY.md).

</details>

<details>
<summary>As a Claude Code plugin, or by hand</summary>

**Plugin**, in Claude Code:

```text
/plugin marketplace add abdelaalimouid/tellgis
/plugin install tellgis@tellgis
```

**By hand:** download [tellgis.zip](https://github.com/abdelaalimouid/tellgis/releases/latest/download/tellgis.zip) and unzip it into `~/.claude/skills/` (Claude Code) or `~/.agents/skills/` (Codex), then start a new session.

</details>

<details>
<summary>Coming from qgis-agent</summary>

tellgis is the new name of qgis-agent, with everything it did before. If you installed the plugin, run these two commands. The second one replaces the old plugin.

```bash
claude plugin marketplace update qgis-agent
claude plugin install tellgis@qgis-agent
```

If you installed it by hand, delete the old `qgis-agent` folder from your skills folder and add the new one.

</details>

## What it checks

Each job ends with a check for the mistake people usually make there. If the result would be wrong, the agent stops and says why.

<details>
<summary>The everyday jobs, and what each one is checked for</summary>

| You ask | It checks for |
|---|---|
| Put this Excel file on a map | swapped or missing coordinates |
| Add the population figures to the communes | codes that lost their leading zero, repeated rows |
| Everything within 500 m of the river | distances in degrees or in Web Mercator |
| How much of each land use is in each zone? | parts that don't add up to the whole |
| How many wells per commune? | points lost outside the zones |
| How far is each school from a road? | layers that don't cover the same place |
| Make a slope map | an elevation model in degrees |
| Draw the watershed of this point | a basin cut by the edge of the data |
| Average rainfall per zone | zones with too few pixels |
| Put these layers in the same system | classes blended into false ones |
| Colour the communes by density | a raw total shown as a shade, classes nobody can tell apart |
| Make a map I can print | a missing north arrow, an empty page |
| One map per commune | missing pages |
| Vegetation, water or burn scars from Sentinel-2 or Landsat | wrong formula, wrong bands, clouds averaged in |

</details>

Any other QGIS tool works too, with the general checks. The [40 mistakes it knows](docs/RULES.md) each say what happens, what it does to a map, and how to fix it.

## How it works

1. **It plans, then waits.** You approve the steps before a long job runs.
2. **It uses QGIS's own tools.** Each step is a numbered script with the menu path beside it, so you can redo it by hand or on another area.
3. **It checks.** Units, coordinate systems, counts, areas, missing data, and the project reopened from scratch.
4. **It hands over.** The project opens in QGIS, with a short report: data, steps, results, checks and limits.

Drawing features by hand, knowing the ground and deciding what a map means stay with you. A clean report means none of the known mistakes was found, not that the map is right.

It finds and downloads Sentinel-2 images from an open catalogue, with no account.

<details>
<summary>Network access, for sandboxes and firewalls</summary>

Working on files you already have needs no network. Downloads use these hosts:

| Host | Used for |
|---|---|
| `earth-search.aws.element84.com` | Sentinel-2 catalogue |
| `e84-earth-search-sentinel-data.s3.us-west-2.amazonaws.com` | Sentinel-2 image files |
| `sentinel-cogs.s3.us-west-2.amazonaws.com` | Mirror of the image files, used with `--collection sentinel-2-l2a` |
| `overpass-api.de` | OpenStreetMap data |

</details>

## Only checking satellite images?

That part also runs on its own, with no QGIS and no AI agent. It is [on PyPI](https://pypi.org/project/tellgis/) for Python 3.10 or later. The demo checks four real scenes and shows what each mistake would have cost:

```bash
pip install tellgis
tellgis demo
```

Then try a folder of your own Sentinel-2 (level 2A) or Landsat (4 to 9, Collection 2) bands:

```bash
tellgis check my_folder
```

It gives the formula that turns the values into reflectance, what to mask, and how far off the vegetation, water, moisture and burn indices would be without it. `--area zone.geojson` measures inside your study area, `--json` is for scripts, `tellgis.check("my_folder")` gives the same report in Python, and the exit code is 1 when nothing should be computed yet.

## Take part

A check starts as a real case: a map that looked fine and wasn't.

- **A mistake got past you?** [Tell us about it](https://github.com/abdelaalimouid/tellgis/issues/new/choose), even without code.
- **You want to write a check?** [CONTRIBUTING.md](CONTRIBUTING.md) shows how a case becomes one, and [docs/TESTING.md](docs/TESTING.md) how everything is tested.
- **You want to know what comes next?** Read the [roadmap](ROADMAP.md).

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/abdelaalimouid/tellgis/stars/stars-dark.svg"><img src="https://raw.githubusercontent.com/abdelaalimouid/tellgis/stars/stars-light.svg" alt="Stars on tellgis over time" width="100%"></picture>

## Cite

> Mouid, A. (2027). *tellgis: QGIS work by asking, with checked results* (version 2.2.0) [software]. https://github.com/abdelaalimouid/tellgis

Made by Abdelaali Mouid, Master 2 Data & AI, INPT, Rabat. MIT licence. An independent project, not affiliated with QGIS.org. Contains modified Copernicus Sentinel data (2021 to 2026), ESA WorldCover 2021 (CC BY 4.0) and Landsat imagery courtesy of the U.S. Geological Survey.
