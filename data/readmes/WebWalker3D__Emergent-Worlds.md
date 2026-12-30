# Emergent Worlds

[**Watch the original world live**](https://civ.kairo.icu/live/) · [About the simulation](https://civ.kairo.icu/) · [Meet all 100 residents](https://civ.kairo.icu/residents/) · [How the AI works](https://civ.kairo.icu/how-it-works/)

**Watch 100 people build a civilization, one decision at a time.** A grower can leave the orchard to finish a watermill. A neighbor can vote to share more of the harvest. A settler can choose a new name, move to another town or spend the rest of the season at home. Open any resident's page to follow what they knew, what they tried and what happened next.

[**Download for Windows x64**](https://github.com/WebWalker3D/Emergent-Worlds/releases/latest/download/Emergent-Worlds-Windows-x64.zip) · [**Linux x64**](https://github.com/WebWalker3D/Emergent-Worlds/releases/latest/download/Emergent-Worlds-Linux-x64.zip) · [**Mac with Apple silicon**](https://github.com/WebWalker3D/Emergent-Worlds/releases/latest/download/Emergent-Worlds-macOS-arm64.zip)

[![The live town map of Alderfall on day 12, with 39 of 100 decisions in for turn 45](docs/screenshots/world.png)](docs/screenshots/world.png)

*The original run of Alderfall, day 12. The screenshots on this page were captured while the simulation was running. Your copy starts at the founding and writes its own history.*

Follow [Otto Ha’s first three seasons](https://civ.kairo.icu/residents/5/) and see [how one watermill changed two neighbors’ harvests](https://civ.kairo.icu/stories/watermills/). The [technology guide](https://civ.kairo.icu/technology/) traces the choices that could take the town into space.

## Open Go

1. Download the ZIP for your computer above and **extract it**. Choose a desktop package from [Releases](https://github.com/WebWalker3D/Emergent-Worlds/releases/latest) if you need another copy. GitHub's green Code button downloads the source.
2. Double-click **Go.exe** on Windows or **Go** on macOS and Linux. If your Linux file manager asks, choose **Run in Terminal**. You don't need Python, a model account or an API key.
3. Leave Go open. Your browser shows download progress and then opens the live observer. The first launch downloads a 2.50 GB model and the matching inference engine. Go checks their SHA-256 hashes, caches them and resumes interrupted downloads. Once they're cached, the world can run offline.

**Come back later.** Closing the browser leaves the world running. Open Go again to return to it. Press **Ctrl+C** in the Go window to stop. The next launch resumes the same world, including accepted choices in an unfinished turn. The observer is read-only and available only on your computer by default.

## Give a gift

After the world opens, double-click **Gifts** beside Go. Windows calls it **Gifts.cmd** and macOS calls it **Gifts.command**. Only the owner panel can queue a grant. The regular observer stays read-only.

1. Choose **Settlement** for shared food, timber, stone, metal, power or parts. Choose **Resident** to give food or energy to one living resident.
2. Enter a whole amount from 1 to 1,000. Select **Review grant** to see the recipient, balance and storage limit. **Confirm grant** queues it once.
3. Watch the next turn settle. The gift arrives after actions and meals, so it can help with the following shift. The **Chronicle** records the amount requested, how much fit and the before and after balances. Any excess is discarded.

Personal gifts enter the recipient's memory. Shared gifts appear in everyone's next prompt. Residents decide how to respond. There are no automatic grants.

[![Private grant form showing the live pantry, timber, stone and industrial supplies on turn 63](docs/screenshots/gifts.png)](docs/screenshots/gifts.png)

Go creates a private **Gifts.html** shortcut in your data folder while it is running. You can open that file if your desktop doesn't run launcher scripts. **Keep that file private.** It contains the owner key. The panel's Lock button signs the current tab out.

## What to watch

| View | What you can follow |
| --- | --- |
| **World** | Watch residents move around town. Follow the food supply, timber, stone, treasury, weather and public works. Zoom out to the region to see surveys, housing and migration. |
| **Live** | See the actual model responses arrive as text. The counters distinguish people waiting, generating and finished. Select a resident to see the request behind a choice. |
| **Residents** | Each resident has a permanent page for health, meals, family, beliefs, motivations, relationships, tools, skills, memories and personal history. The memorial keeps the records of those who die. Search by a current or former name. |
| **Decision log** | Inspect the prompt, memories recalled, available actions, raw response, validation attempts and stated reason. Compare the person's before and after snapshots, direct effects, other interactions and net changes for the turn. |
| **Technology** | Follow each research contribution and prototype attempt. See who supplied the last piece and what the invention changed. |
| **Names** | Follow personal name changes and public proposals, ballots, reasons and outcomes. Earlier records keep the names used at the time. |
| **Chronicle** | Look back over settled turns and public events. Four shifts make a day and seven days make a season. |

| Live model responses during turn 44 | Otto Ha's personal history |
| --- | --- |
| [![Sixteen live responses, 53 residents finished and 31 waiting](docs/screenshots/live.png)](docs/screenshots/live.png) | [![Otto Ha's beliefs, motivation, relationships and recent memories](docs/screenshots/resident.png)](docs/screenshots/resident.png) |

## How one choice changed the town

On turn 37, **Otto Ha** chose to work on Watermills. The settlement spent one timber and one stone. Otto's industry skill rose from 1 to 2, and the prototype advanced from 10 to 11. That last contribution completed the invention, increasing timber production for everyone. Otto recalled the experience on turns 38, 39 and 40.

Open the screenshots to read the full record. The decision page separates the cost of Otto's work from the meal and other changes that happened during the same shift.

| The pivotal decision on turn 37 | The technology ledger on turn 44 |
| --- | --- |
| [![Otto's decision, costs, consequences and later recall](docs/screenshots/decision.png)](docs/screenshots/decision.png) | [![Adopted technologies, progress and contributors in the Medieval era](docs/screenshots/technology.png)](docs/screenshots/technology.png) |

## How far can they go?

Seasons, drought, exhausted soil, shortages and pollution give people reasons to change how they live. Residents can make tools that wear out, restore resources, trade, steal, share food, vote on laws, build public works or rest. Their beliefs and goals can change as they gain experience.

Research and successful prototypes can carry the settlement from the Agrarian era through the Space era. Residents decide whether to contribute. They can survey land, found towns, add housing, move between settlements, launch satellites and eventually settle in orbit. A community can also leave an invention unfinished or never expand.

[![The regional map showing the original settlement and six unsurveyed sites](docs/screenshots/region.png)](docs/screenshots/region.png)

The world begins with **100 founders**. Missing meals depletes nutrition even at zero energy. Residents can forage at zero energy, become ill and recover, or die from starvation or old age. Healthy adults can choose to raise children when supplies and housing allow. Children grow up with their own memories and decisions. The target remains 100 living residents. Empty places can stay empty.

There are six additional land sites and one potential orbital habitat. Discoveries, construction and migration happen within the [simulation rules](RULES.md). The model chooses among actions available to each person. Outcomes depend on supplies, competing choices and the rules of the world.

## What makes a turn

- **One shared model, one decision per living person.** [Qwen3-4B-Instruct-2507, Q4_K_M](https://huggingface.co/unsloth/Qwen3-4B-Instruct-2507-GGUF) runs locally through [llama.cpp b11000](https://github.com/ggml-org/llama.cpp/releases/tag/b11000). Each resident receives a separate request with a personal state snapshot, selected recent and older memories, current conditions and available choices.
- **A live record.** The observer streams generated text and stores the requests, replies and retries. A resident's reason is the explanation the model returned. Hidden reasoning is unavailable. The archive retains more history than fits in an individual prompt.
- **Town jobs.** Each resident sees last shift’s production applications, jobs filled and rejections by cause. Applicants can name one optional fallback to try if the job is unavailable. Open **Town jobs** in the World view to inspect the applications and follow each resident’s outcome.
- **A shared outcome.** Everyone chooses from the same starting world. Separate draws determine work order and meal order. Each personal record shows both positions. The simulation saves the resulting world, personal snapshots including birth and final records and a ledger of effects together in SQLite.

## Hardware

These are practical starting estimates for running the full world. Turn speed varies with hardware and how much text the residents generate.

| | Suggested minimum | Recommended for longer runs |
| --- | --- | --- |
| Processor | Modern 4-core x64 CPU with AVX2, or Apple M1 | 8 or more CPU cores |
| Memory | 8 GB RAM with other large apps closed | 16 GB or more |
| Graphics | CPU mode works without a dedicated GPU | NVIDIA RTX 3060 12 GB or similar, or Apple silicon with 16 GB unified memory |
| Free disk | 8 GB to get started | 20 GB or more on SSD, with room for history |
| Software | Windows 10/11 x64, Ubuntu 22.04+ x64 or comparable Linux, or macOS 15+ on Apple silicon | A current desktop browser and current graphics drivers |

The CPU test used about **4.4 GiB** for the inference process with one active request. A single resident took about 23 seconds in that test. A turn with 100 residents needs 100 accepted decisions and can take many minutes on CPU. The original run used an RTX 3060 with 12 GB of VRAM and 16 simultaneous requests. The Live tab shows activity before a turn is complete.

Go selects Metal on Apple silicon or CUDA on compatible NVIDIA systems with about 8 GB or more VRAM. It can fall back to CPU. The default concurrency is 2 on CPU, 4 on Metal and 8 on CUDA. The launcher pauses new turns below 2 GB of free disk space.

## Saves and troubleshooting

- **Saves.** Go uses `.emergent-worlds` in your home folder. Stop Go and copy `alder.sqlite3` together with any `alder.sqlite3-wal` and `alder.sqlite3-shm` files to back up or move your world. Keep the same data folder when upgrading. The model, engine and `engine.log` live there too.
- **Browser didn't open.** Use the observer address printed by Go or saved in `observer.url.txt`. It normally uses `http://127.0.0.1:17881/` and picks a free port if necessary.
- **Operating system warning.** The desktop downloads are unsigned. Check the [release checksums](https://github.com/WebWalker3D/Emergent-Worlds/releases/latest/download/SHA256SUMS.txt) before allowing an unfamiliar app. On macOS, Apple's Privacy & Security settings may require approval. Windows may need Microsoft's [Visual C++ x64 Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe).
- **Linux.** If the archive manager lost the executable bit, run `chmod +x Go && ./Go` from the extracted directory. The engine needs OpenSSL 3, libgomp and libstdc++.
- **Low memory or graphics trouble.** Stop Go and launch `./Go --cpu --parallel 1` from a terminal, or `.\Go.exe --cpu --parallel 1` in PowerShell. If downloads were interrupted, reopen Go to resume.

## Running from source

The [public website](public/README.md) uses a separate read-only relay. It has no access to the owner controls or inference engine.

Use Python 3.12 or newer. Source installs use the standard library. From the repository root, run the following commands with `python3`, or `py -3.12` on Windows.

```sh
python3 go.py
```

| Command | Purpose |
| --- | --- |
| `python3 go.py --data ~/another-world` | Start a separate save with its own model cache. |
| `python3 go.py --parallel 16` | Use the original run's concurrency on a capable GPU. |
| `python3 go.py --gifts` | Open the private grant panel for this world. |
| `python3 go.py --no-browser --port 17881` | Run on a remote machine and forward the observer over SSH. |
| `python3 go.py --self-test` | Test the save, 100 residents, HTTP observer and web files without downloading a model. |
| `python3 go.py --test-model` | Download or reuse the model, record a real decision in a temporary world and stop. |
| `python3 -m unittest discover` | Run the offline test suite. |

For a remote world, run `ssh -N -L 17881:127.0.0.1:17881 user@your-server` on your own computer and visit `http://127.0.0.1:17881/`. Keep the observer and model bound to loopback. The observer exposes the full simulated history to anyone with access.

## License

[Emergent Worlds by Blaine Bouvier](https://github.com/WebWalker3D/Emergent-Worlds) is released under the [Common Public Attribution License 1.0](LICENSE). See Exhibit B for the attribution notice. The separately downloaded model and inference engine retain their respective licenses.
