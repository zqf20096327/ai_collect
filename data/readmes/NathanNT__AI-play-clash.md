<h1 align="center">AI play Clash</h1>

<p align="center"><img src="docs/images/attack.gif" width="760" alt="A simulated attack played by the model on a square, symmetrical Town Hall 14 village, seen from above. The army comes in from the bottom, takes the centre, then the rest. Nothing is left standing after 81 seconds. Three stars, 100 % destroyed, and the four heroes alive"></p>
<p align="center"><sub>Played by our neural network earlier in its training, on a village it never learned from. Chosen among 83 of its attacks there.</sub></p>

<p align="center"><strong>One small neural network learns to attack in Clash of Clans.</strong><br>It plays alone, without knowing where the traps are, in battles simulated by <a href="https://github.com/NathanNT/clash-battle-engine">Clash Battle Engine</a>.</p>

<p align="center"><a href="README.fr.md">Français</a> · <a href="docs/results.md">All the results</a> · <a href="paper/">The paper</a> · <a href="DISCLAIMER.md">Disclaimer</a></p>

<h3 align="center">80 % of its attacks destroy the whole village, at equal level</h3>

<p align="center"><sub>512 simulated attacks, one attempt each, hidden traps, villages it never learned from. An army that players really use, against a village of the same Town Hall. 93 % take at least two stars. This is the easiest level of our examination, and our scripts do as well there.</sub></p>

## On the whole examination

**It wins 63.2 % of 2,048 attacks, and more than one in four is very hard.** An attack is won when nothing is left standing, which the game calls three stars.

<div align="center">

| What it faces | Attacks | The scripts | The model | The model + 32 simulations |
|:---|---:|---:|---:|---:|
| **Ordinary**, an army and a village of the same level | 512 | 80 % | 80 % | **90 %** |
| **Varied**, a changed army or castle | 673 | 74 % | 79 % | **85 %** |
| **Unfamiliar**, an army made up by a program | 295 | 63 % | 71 % | **81 %** |
| **Hard**, a village one Town Hall above | 328 | 20 % | 24 % | **36 %** |
| **Ranked**, the Legend League, with stronger defences and weaker heroes | 240 | 17 % | 28 % | **37 %** |
| **All** | **2,048** | **58.6 %** | **63.2 %** | **72.1 %** |

</div>

<p align="center"><sub>Last column, up to 32 tries in the simulator before the one attack that counts. The scripts help there.</sub></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/bars-dark.svg"><img src="docs/images/bars-light.svg" width="380" alt="The model with 32 simulations, 72.1 % of three stars. The model after 750,000 battles, 63.2 % of three stars. The scripts it learned from, 58.6 %."></picture></p>
<p align="center"><sub>Training did not do it alone. On 29 December, we added a small part that shows the model where its heroes fell.</sub></p>

The model leads by 4.6 points, give or take 2.1, and most clearly in ranked play. [Every score, with its margin](docs/results.md).

### The final player, the same examination after rehearsing

**Before it attacks, the final player rehearses.** It guesses what the village hides, tries several plans in the simulator, some from the model and some from the scripts, and keeps the one that wins most often. Then it attacks once, and only that attack counts.

**With 128 tries, it goes from 63 % to 73 % of three stars, and from 28 % to 45 % in ranked play.** The model, the scripts and the simulator work together here.

<div align="center">

| How the army is picked | The model alone | Up to 8 tries | Up to 32 tries | Up to 128 tries |
|:---|---:|---:|---:|---:|
| **Imposed**, an army it did not pick, as in the examination above | 63.2 % | 67.2 % | 72.1 % | **73.0 %** |
| **Meta**, the best army for the Town Hall, picked before seeing the village, as in ranked play | soon | soon | soon | soon |
| **Chosen**, an army picked for this very village, as in a clan war | soon | soon | soon | soon |

</div>

### Why beating the scripts means something

**The scripts are strong players.** Each one is a program that plays a single kind of army, and only that one. AI agents spent about 500 hours (cumulative) on them in two weeks, writing them, watching them lose, finding out why and trying again.

**Time is what counted most.** The first scripts were written quickly, and they were weak. On our control villages, they went from 43 % to 82 % of three stars. The agents also had tools made for this, to play thousands of battles and to see why one was lost.

- At equal level, they destroy the whole village 80 % of the time, without knowing where the traps are.
- On the whole examination, they win 58.6 % of the attacks. A simple attack, the same for every army, wins 16 %.
- They gave the model nearly 200,000 example attacks to learn from. A plan is kept only if it wins at least six new battles out of eight.
- The model learned from them, then went past them, alone with all 90 armies.

<sub>The hours add up the work of about 95 agents, tests included. The 43 % and 82 % come from 81 armies, on villages that also helped to choose the scripts, and part of the rise comes from corrections to the simulator and the armies. The scripts were improved after the model learned from them, and now reach 59.4 %.</sub>

<p align="center"><img src="docs/images/four-views.png" width="620" alt="The same simulated battle drawn four times from above, with the paths of the heroes, the danger on each tile, the shots at second 16, and where the army lost its health"></p>
<p align="center"><sub>How the agents read a battle. The paths of the heroes, the danger on each tile, who shoots at whom, and where the army took its losses.</sub></p>

## How it learns

1. **Scripts attack**, and the simulator keeps only the plans that go on winning when they are played again.
2. **The model copies** those attacks.
3. **It plays its own battles**, and learns by comparing several attacks on the same situation.

## The recipe

This is what our trials suggest, though each was run only once.

1. **Good and varied examples first**, so that the model does not have to discover everything.
2. **Small steps and many battles.** The model changes only a little at a time, because one attack owes much to luck.
3. **Time**, which only pays once the first two are in place, and pays less and less.

## Path to superhuman level

**The goal is to outplay the best human players, at Town Hall 19 in Legend League I.** A goal, not a result.

There, the 1,000 best take three stars in about 61 % of the attacks counted by public player statistics, read online in late December 2026. At the Legend level of our examination, which mixes Legend I, II and III, the model alone reaches 28 %, and much less in Legend I. These figures do not compare directly. The villages, Town Halls and armies differ, and ours come from a simulator.

1. **Rehearse in the simulator before attacking.** Done, 9.8 points more.
2. **Learn from the best players.** We read their attacks from recorded videos, replay them in the simulator, then look for something better. On a first attack, the simulator took our copy from 50 % to 75 % of three stars. Our copies are not proven faithful yet.
3. **Learn from one generation to the next.** Helped by the simulator, a model finds attacks it could not play alone. The next model learns them until they come naturally, then goes further. To do.
4. **Choose the army for each village.** A first method brought no proven gain. To improve.

## Good to know

- **Everything is simulated.** We are only starting to compare our battles with real ones.
- **Nobody outside can check these scores.** Our examination, the model and its training code stay private.
- **Training is over.** It went on to 900,000 battles, and the last 150,000 brought nothing we could see.
- **It does not beat our scripts everywhere.** At our last test on more ordinary attacks, before the correction, they were slightly ahead, within the margin of error.

## Try it

You only need Python 3.11 or later.

```sh
git clone https://github.com/NathanNT/AI-play-clash
git clone https://github.com/NathanNT/clash-battle-engine
cd AI-play-clash
python make_exam.py demo --villages ../clash-battle-engine/examples/villages
python play_exam.py demo
```

This draws a small examination, then has two simple players attack an invented game. Next, [write your own player](docs/player.md) or [draw your own examination](docs/exam.md).

## This is not a bot

Nothing here connects to the game, reads its screen or plays for anyone, and we will refuse contributions that do. Supercell forbids it. [Read the disclaimer](DISCLAIMER.md).

---

This material is unofficial and is not endorsed by Supercell. For more information, see [Supercell's Fan Content Policy](https://supercell.com/en/fan-content-policy/).

[MIT license](LICENSE) for the code and texts of this repository, [CC BY 4.0](paper/LICENSE) for the paper and its figures.
