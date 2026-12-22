# Neural Network Circuit Game

Watch 80 cars learn to drive Interlagos. Switch learning algorithms, follow the leader or draw a circuit to see how the drivers handle a new corner.

[Download for Windows](https://github.com/luangrezende/neural-network-circuit-game/releases/latest) · [Watch a race](https://youtu.be/ke1AmvCESNs) · [Training guide](docs/racing.md)

<p align="center">
  <img src="docs/media/v2-interlagos.gif" width="600" alt="Cars training at Interlagos with the current leader in green and a chart of previous generations">
</p>

## What it does

- Compare random search, hill climbing, a genetic algorithm and an evolution strategy on the same track.
- Inspect a driver's sensor readings and see where cars leave the circuit.
- Replay an experiment with the same seed or build a track in the [editor](docs/racing.md#draw-your-own-track).

## Quick start

On Windows, extract the latest [release](https://github.com/luangrezende/neural-network-circuit-game/releases/latest) and run `neural-network-circuit-game.exe`. The executable is unsigned. To run from source, use Python 3.11 or newer.

```bash
git clone https://github.com/luangrezende/neural-network-circuit-game.git
cd neural-network-circuit-game
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python main.py
```

In Windows PowerShell, run `.\run.cmd` from the cloned folder instead of the last four commands.

Press **F** to follow the green car and **S** to show its sensors. Press **1** through **4** to restart with a different algorithm. **Space** pauses the race.

## How it works

Each car has its own neural network. Seven sensors measure the distance to the edge of the track. The network chooses how to steer and how much throttle to apply. At the end of each generation, the selected algorithm uses the scores to build the next population.

Try the [same three seeds](docs/racing.md#benchmark) with each algorithm. The first car to complete one lap can still struggle to finish ten.

### How a car is scored

The score combines progress, lap times and penalties. The [scoring rules](docs/racing.md#how-a-car-is-scored) explain how the simulator treats crashes, personal bests and incomplete laps.

## Development

```bash
python -m pip install -r requirements-dev.txt
python -m pytest -q
python benchmark.py --seeds 1 2 3 --max-gens 250
```

See the [development guide](docs/development.md) for the track format, simulator settings and Windows build.

## Credits

The Interlagos layout (Autódromo José Carlos Pace, São Paulo) comes from
[OpenStreetMap](https://www.openstreetmap.org/), © OpenStreetMap contributors, under the
[ODbL](https://opendatacommons.org/licenses/odbl/). It is scaled to 1 unit = 20 m and widened so the cars fit.

## License

[MIT](LICENSE).
