# Python-Cooperative-Synapse-NeuroEvolution

![](https://github.com/Hellisotherpeople/Python-Cooperative-Synapse-NeuroEvolution/blob/master/ezgif.com-crop(1).gif)

A NumPy + Gymnasium implementation of **CoSyNE** from [Accelerated Neural Evolution through Cooperatively Coevolved Synapses](https://jmlr.org/papers/v9/gomez08a.html) (Gomez, Schmidhuber, & Miikkulainen, 2008).

> "Look ma, no gradients!"

## Quickstart

Run a live headless `CartPole-v1` CoSyNE evolution demo in one command with `uvx`:

```bash
uvx --from git+https://github.com/Hellisotherpeople/Python-Cooperative-Synapse-NeuroEvolution cosyne --generations 10
```

Other built-in tasks and environments:

```bash
# Continuous control (MountainCarContinuous-v0)
uvx --from git+https://github.com/Hellisotherpeople/Python-Cooperative-Synapse-NeuroEvolution cosyne --env MountainCarContinuous-v0 --generations 15

# Supervised two-moons classification
uvx --from git+https://github.com/Hellisotherpeople/Python-Cooperative-Synapse-NeuroEvolution cosyne --task moons --generations 40
```

## How CoSyNE Works

Instead of evolving whole neural networks as monolithic chromosomes, CoSyNE treats each synapse weight position as its own subpopulation column across the population matrix:

1. Evaluate every network (row) in the environment or supervised task.
2. Select top-performing networks to recombine and mutate into new offspring.
3. Probabilistically permute non-elite synapse values within each column, allowing strong weights discovered in different networks to cooperatively recombine.

![](https://github.com/Hellisotherpeople/Python-Cooperative-Synapse-NeuroEvolution/blob/master/CoSyne1.PNG)

![](https://github.com/Hellisotherpeople/Python-Cooperative-Synapse-NeuroEvolution/blob/master/CoSyne2.PNG)

![](https://github.com/Hellisotherpeople/Python-Cooperative-Synapse-NeuroEvolution/blob/master/CoSyne3.PNG)

![](https://github.com/Hellisotherpeople/Python-Cooperative-Synapse-NeuroEvolution/blob/master/cooperative_neuroevolution.gif)

## Development

```bash
uv run pytest
```
