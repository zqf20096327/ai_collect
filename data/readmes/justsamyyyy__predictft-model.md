# PredicTFT: Teamfight Tactics fight predictor

PredicTFT predicts the result of a Teamfight Tactics (TFT) fight from the two boards: the win chance of each side, how
many units survive, how much damage each player takes, how long the fight lasts, and how much damage and how many kills
each unit gets. It powered [predictft.com](https://predictft.com) during Set 18, and is packaged here so you can run it
locally on a CPU.

This release covers **Set 18, patch 18.6**.

## Accuracy

Measured against fights simulated many times each, so the reference is the true win rate, not a single outcome.

| Boards | Right winner | Mean error on P(home wins) |
|---|---|---|
| 485 test boards, 64 simulations each | 92.2% | 0.077 |
| 1,999 boards submitted by players on predictft.com | 78.4% | 0.211 |

Player boards are harder: many are built in ways the training data rarely covered (no augments, no items, very small
boards, mirror matches). The probabilities are calibrated on the test boards (mean calibration error 0.02): when the
model says 60%, that side wins about 6 times out of 10.

For comparison, models trained on the same 956,000 fights with hand-made features (unit and item counts, active traits,
augments) do much worse:

| Model | Test boards | Player boards |
|---|---|---|
| PredicTFT | 92.2% | 78.4% |
| XGBoost | 86.8% | 63.3% |
| Logistic regression | 87.6% | 64.7% |

## Install

Python 3.10 or newer.

```bash
git clone https://github.com/justsamyyyy/predictft-model
cd predictft-model
pip install .
```

This installs `numpy`, `jax` and `flatbuffers`. No GPU needed.

## Usage

```python
import predictft

board = {
    "stage": 4,
    "home": {
        "units": [
            {"champion": "Ahri", "stars": 2, "hex": [0, 3], "items": ["Jeweled Gauntlet", "Rabadon's Deathcap"]},
            {"champion": "Shen", "stars": 2, "hex": [3, 3], "items": ["Warmog's Armor"]},
            {"champion": "Leona", "stars": 2, "hex": [3, 2], "items": ["Gargoyle Stoneplate"]},
        ],
        "augments": ["Bronze For Life I"],
    },
    "away": {
        "units": [
            {"champion": "Sivir", "stars": 2, "hex": [0, 6], "items": ["Infinity Edge"]},
            {"champion": "Sett", "stars": 2, "hex": [3, 4]},
            {"champion": "Rakan", "stars": 2, "hex": [3, 5]},
        ],
    },
}

result = predictft.predict(board)
print(result["win_chance"])      # {'home': 0.5997, 'away': 0.4003, 'none': 0.0}
```

`hex` is `[row, column]` on each side's own half; row 3 is the front line. Several boards at once are much faster:

```python
results = predictft.predict_many([board_1, board_2, board_3])
```

[`examples/predict.py`](examples/predict.py) tries every front-line hex for one unit and keeps the best.

From the command line:

```
$ python -m predictft examples/board.json
Home wins 60.0%   Away wins 40.0%   No winner 0.0%
Units left: home 0.84, away 0.40
Player damage: home loses 3.2 HP, away loses 5.0 HP (stage base 7)
Fight length: 28.9s (10-90%: 25.4s to 32.4s)

  away Sivir              hex [0, 6]  survival  40.0%  damage     4841  kills 2.16
  home Ahri               hex [0, 3]  survival  60.0%  damage     4553  kills 2.60
  ...
```

Add `--json` for the full result.

The full input and output format (bench, player, augments, trait counters, Lux variants, Elderwood plants...) is in
[docs/board-format.md](docs/board-format.md).

## How it works

The model was trained on 4.3 million simulated Set 18 fights. Each unit on the board becomes a token (champion, star
level, items, position, combat stats); a transformer lets every unit attend to the others, with an attention bias that
depends on the hex distance between them, so positioning matters. The output is a mixture of 32 weighted fight
scenarios, each with a winner, survivors, player damage, duration and per-unit results; every number in the result is
an average over those scenarios.

5.6 million parameters, written in JAX and shipped as a serialized JAX program with its weights (`predictft/data/`).
About 10 ms per board on a CPU, less in batches.

## Limits

- Set 18, patch 18.6 only. Other sets are unknown to the model, and later patches change the numbers.
- One fight at a time. Shops, economy and augment choices are not modeled.
- Placement effects are underestimated: the model ranks positions correctly more often than not, but the real gap
  between a good and a bad position is larger than it predicts.
- Very lopsided fights with rare augments can give the underdog a few points too many.

## License

Code and trained model: [CC BY-NC 4.0](LICENSE). Free to use, share and adapt for non-commercial purposes, with credit
to PredicTFT (predictft.com).

The model is meant for learning and analysis outside of games. Don't use it for help during a live game; it never
reads, connects to or controls the game client.

Teamfight Tactics and all related names and game data belong to Riot Games and are not covered by this license.
PredicTFT was created under Riot Games' "Legal Jibber Jabber" policy using assets owned by Riot Games. Riot Games does
not endorse or sponsor this project.

## Links

- Website: [predictft.com](https://predictft.com)
- Discord: [discord.gg/xrgMXhTW3Y](https://discord.gg/xrgMXhTW3Y)
