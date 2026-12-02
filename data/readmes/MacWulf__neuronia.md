# Neuronia – A Reinforcement Learning RPG

**An autonomous neural RPG where the adventurer learns how to survive, fight, explore, and grow.**

[![Download Neuronia v1.0.0 for Windows](https://img.shields.io/badge/DOWNLOAD-NEURONIA%20v1.0.0-228B45?style=for-the-badge)](https://github.com/MacWulf/neuronia/releases/download/v1.0.0/Neuronia-Windows-x64.zip)

**Free for personal, non-commercial use · Windows x64 · 261 MB**

[Release details](https://github.com/MacWulf/neuronia/releases/tag/v1.0.0) · [License terms](https://github.com/MacWulf/neuronia/releases/download/v1.0.0/Neuronia-EULA-v1.0.md)

Neuronia is an experimental single-player RPG built around a core idea:

> The hero is not directly controlled by the player. The hero learns.

Instead of clicking every move, you watch an autonomous adventurer explore the world, gather resources, fight enemies, enter dungeons, craft equipment, and improve over time through multiple neural systems.

## Learn Neural Networks Through Gameplay

Neuronia is not just an RPG with AI features glued on top.

The game is designed around a **living autonomous adventurer** powered by neural decision-making. The character learns how to:

- Explore the overworld
- Search for food and water
- Survive and recover
- Choose when to fight
- Handle combat situations
- Navigate dungeons
- Craft and improve equipment

The result is a game that feels less like controlling a character and more like **raising and observing an evolving digital adventurer**.

## Core idea

Neuronia combines:

- Autonomous gameplay
- RPG progression
- Persistent learning
- Combat specialization
- Dungeon exploration
- Crafting and survival loops
- A distinctive neural fantasy visual style

The long-term goal is to create a world where an adventurer can act independently, improve over time, and develop meaningful behaviour instead of following a fixed script.

## Features

### Autonomous adventurer

The player does not micromanage every action. The adventurer makes decisions on its own and continuously acts in the world.

### Multiple neural systems

Neuronia uses four separate learning systems:

- Overworld exploration and survival
- Combat
- Dungeon exploration
- Crafting

This allows different parts of gameplay to improve independently.

### Persistent progression

The adventurer develops through:

- Attributes
- Equipment
- Combat experience
- Gathering
- Crafting
- Learned behaviour

### Neural combat

Combat is not just animation playback. The agent must choose actions, manage distance, survive threats, and improve through experience.

### Dungeon crawling

The adventurer can enter dungeons, navigate their environments, fight through encounters, defeat bosses, and return to the world with rewards.

### Neural fantasy art direction

Neuronia’s visual identity blends fantasy RPG structure with an organic, pulsing, neural aesthetic.

## A world in motion

### Overworld

*Zoomed-in view of the main world and autonomous exploration.*

![Overworld gameplay GIF](docs/media/overworld.gif)

### Dungeon

*The adventurer navigating a dungeon and discovering its encounters.*

![Dungeon gameplay GIF](docs/media/dungeon.gif)

### Real-Time Neural Network Visualization

*Watch the adventurer's neural activity as it makes decisions.*

![Neural network visualization GIF](docs/media/neural-network.gif)

## Train an AI Adventurer with Reinforcement Learning

Neuronia allows you to adjust neural network training hyperparameters directly through the game's settings, experiment with different learning configurations, and observe how they influence the adventurer's behaviour and development.

You can also adjust enemy health and damage multipliers, creating anything from a forgiving learning environment to a challenging world where survival requires increasingly effective strategies.

## Skill system

Combat features a variety of combinable melee, ranged, magical, and defensive skills, allowing for tactical combos and different fighting styles.

While enemy NPCs use these skills through scripted behaviour, the adventurer learns independently when, how, and in what combination to use them through reinforcement learning.

## Current status

Neuronia is currently in active development.

The core game loop, autonomous systems, combat, dungeon exploration, crafting, save/load, and neural runtime are already functioning and validated internally.

The first public release, v1.0.0, is now available.

## Why this project exists

First of all, I just wanted to learn more about AI.

Most games either give full control to the player or use scripted AI for autonomous behaviour.

Neuronia explores a different direction.

**What if the main character could genuinely learn?**

Not just react.

Not just follow behaviour trees.

But improve through repeated interaction with the world.

This project is an attempt to build that idea into a real playable RPG.

## Downloads

Download the standalone Windows x64 build: [Neuronia v1.0.0](https://github.com/MacWulf/neuronia/releases/download/v1.0.0/Neuronia-Windows-x64.zip).

SHA-256: `574fb7ff3055aed870df96f7ca9e770e35ab1e889578f0043e697cebbe345616` ([checksum file](https://github.com/MacWulf/neuronia/releases/download/v1.0.0/SHA256SUMS.txt)).
License: [Neuronia Proprietary Software License v1.0](https://github.com/MacWulf/neuronia/releases/download/v1.0.0/Neuronia-EULA-v1.0.md).

## License

Neuronia is proprietary software.

This public repository is for project presentation, updates, and release information.

Source code, original art assets, neural training internals, and development history are not published here.

## Follow the project

If you are interested in autonomous game agents, neural decision-making, experimental RPG systems, or AI-driven gameplay, follow Neuronia's development.

**This is only the beginning.**

## Installation

Neuronia is designed to run as a standalone Windows application. No additional software, development tools, or AI services are required.

To start playing:

1. Visit the [Releases page](https://github.com/MacWulf/neuronia/releases).
2. Download `Neuronia-Windows-x64.zip`.
3. Extract the entire ZIP archive into a folder of your choice. Do not run the game directly from the ZIP archive.
4. Launch **Neuronia.exe** from the extracted folder.
5. Start a new adventure and watch your adventurer learn.

> [!IMPORTANT]
> Always start the game using **Neuronia.exe**, not `NeuroniaGame.exe`.
>
> Launching `NeuroniaGame.exe` directly may prevent the neural networks and save/load services from initializing correctly. This can cause the adventurer to remain inactive during combat, prevent learning, and make saving or loading unavailable.

### System requirements

- 64-bit Windows 10 or Windows 11
- A graphics card compatible with the Godot rendering engine
- Sufficient available memory and storage

### No additional dependencies

- No Python installation
- No Godot installation
- No WSL
- No dedicated AI accelerator required
- No cloud services or API keys
- No subscription
- No internet connection required during gameplay

All neural inference and training run locally on your computer.

Your adventurer's progress and learned behaviour are saved locally, allowing it to continue learning across multiple gameplay sessions.

## Community

- [Discussions](https://github.com/MacWulf/neuronia/discussions) — discuss the game, ask questions, and share feedback.
- [Report a bug](https://github.com/MacWulf/neuronia/issues/new?template=bug_report.yml) — report a reproducible problem.
- [Request a feature](https://github.com/MacWulf/neuronia/issues/new?template=feature_request.yml) — suggest improvements.

## Changelog

- [Changelog](CHANGELOG.md) — published version history.
- [GitHub Releases](https://github.com/MacWulf/neuronia/releases) — downloads and release notes.
