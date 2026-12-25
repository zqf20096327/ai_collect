# Ninja Duel

<p align="center">
  <strong>A fast 1v1 ninja fighting game with one persistent, adaptive Q-learning rival.</strong>
</p>

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub issues](https://img.shields.io/github/issues/DeveloperPuneet/NinjaDuel)](https://github.com/DeveloperPuneet/NinjaDuel/issues)
[![GitHub stars](https://img.shields.io/github/stars/DeveloperPuneet/NinjaDuel)](https://github.com/DeveloperPuneet/NinjaDuel/stargazers)

Ninja Duel is a browser-based 2D fighting game built with HTML, CSS, JavaScript, and the Canvas API. Face one adaptive rival that reads player habits and learns from every match. The project runs entirely in the browser and is installable as a Progressive Web App.

## Screenshots

<p align="center">
  <img src="images/load.png" alt="Ninja Duel opponent selection menu" width="800">
</p>

<p align="center">
  <img src="images/Fight1.png" alt="Ninja Duel combat screenshot" width="800">
</p>

<p align="center">
  <img src="images/Fight2.png" alt="Ninja Duel battle action screenshot" width="800">
</p>

<p align="center">
  <img src="images/details.png" alt="Ninja Duel battle action screenshot" width="800">
</p>

## Features

- Single-player 1v1 combat against one balanced, adaptive Q-learning AI
- Optional Zero Prior rival that starts with no fighting knowledge and learns only from rewards
- Quick slash, heavy slash, kick, dash, and shuriken attacks
- Both fighters respect brief, move-specific attack cooldowns; movement and jumping stay unrestricted
- Blocking, parries, jumping, knockback, hit stun, and rematches
- Post-round result cards with combat stats and a continuous next-round flow
- Persistent AI learning and player-habit tracking between matches
- Predictive opponent intelligence blends recent attack frequency with learned one- and two-action sequences
- Separate named local profiles for different players
- Context-aware decisions, gentle performance balancing, and explainable AI insights
- Detailed ninja armor, animated hands, and more expressive movement
- Local match statistics and AI learning data
- Responsive Canvas rendering and synthetic sound effects
- Offline support through a service worker
- Installable PWA with a landscape layout

## Play

Play online at [DeveloperPuneet.github.io/NinjaDuel](https://developerpuneet.github.io/NinjaDuel/), or serve the repository locally with the instructions below.

The game starts with a single-opponent menu. The adaptive rival starts with basic fighting knowledge, then updates its strategy from match outcomes and the moves it observes you use. Choose **Zero Prior** instead to face a rival that starts with no knowledge at all (see [Zero Prior mode](#zero-prior-mode)).

## Browser support

- A modern desktop or mobile browser with Canvas and `localStorage` support
- Keyboard and mouse controls on desktop
- Landscape orientation is preferred for PWA installation
- HTTPS is required for service-worker registration outside of a local development server

### Controls

| Action | Keyboard |
| --- | --- |
| Move | `A` / `D` or Left / Right arrows |
| Jump | `Space`, `W`, or Up arrow |
| Block / parry | `S` or Down arrow |
| Quick slash | `J` or `F` |
| Heavy slash | `K` |
| Kick | `L` |
| Shuriken | `U` or right mouse button |
| Dash strike | `I` |
| Quick attack | Left mouse button |
| Pause / resume | `P` or `Escape` |
| Toggle AI mind view | `B` |
| Toggle analysis screen | `Tab` |
| Reset AI memory | `0` |
| Open opponent menu | `M` |
| Continue to next round | `R` on the result screen |

## Run locally

Ninja Duel has no build step or package dependencies.

```bash
git clone https://github.com/DeveloperPuneet/NinjaDuel.git
cd NinjaDuel
python3 -m http.server 8080
```

Visit `http://localhost:8080`. The service worker is registered only over HTTPS or localhost.

You can also open `index.html` directly, although an HTTP server is recommended for PWA behavior and reliable asset loading.

## Project structure

```text
.
├── index.html          # Game UI, rendering, combat, and Q-learning logic
├── manifest.webmanifest
├── sw.js               # Offline asset cache
├── icon-192.png
├── icon-512.png
├── images/
│   ├── load.png
│   ├── Fight1.png
│   ├── Fight2.png
│   └── details.png
├── LICENSE
├── README.md
└── .github/
    ├── CODEOWNERS
    ├── CONTRIBUTING.md
    ├── CODE_OF_CONDUCT.md
    ├── SECURITY.md
    ├── SUPPORT.md
    ├── PRIVACY.md
    ├── TERMS.md
    ├── PULL_REQUEST_TEMPLATE.md
    └── ISSUE_TEMPLATE/
```

## How the AI works

The enemy uses a Q-learning state-action table:

1. It observes distance, visible actions, incoming projectiles, relative health, attack cooldowns, match phase, its previous choice, and a delayed profile of player habits.
2. It estimates likely next attacks from a rolling history and decayed one- and two-action transitions. Confidence rises with repeated evidence and fades as behavior changes; predictions are a small input to Q-values, not a replacement for learning or a read of player controls.
3. It selects among movement, defense, and attack actions using prior fighting knowledge, profile-based counters, and a softmax exploration policy.
4. Combat outcomes update state-action values with a temporal-difference learning rule; action outcomes and repetition are also evaluated across matches.
5. Its policy, decaying player profile, prediction history, match record, and learning progress are saved separately by local fighter profile in browser `localStorage`.

There is one balanced difficulty. The rival gently adjusts reaction, exploration, and learning based on recent results, with bounded changes to avoid abrupt or unfair difficulty spikes. Its mind and analysis views explain predictions, confidence, decision factors, cooldown readiness, and recent learning. Existing AI memory is migrated to the default profile where available. Statistics and learned values remain in the current browser; clearing site data removes them.

### Zero Prior mode

The **Zero Prior** menu option is an opt-in experiment: the rival starts with no fighting knowledge and discovers its strategy entirely through rewards. The default balanced rival is unchanged.

Compared with the default rival, Zero Prior turns off:

- the pretrained base Q-table and the `prior()` starting heuristics (all values start at 0)
- the hand-tuned decision bonuses (prediction-based block/dodge, late-round heavy attacks, repeat penalty)
- adaptive balancing (no easing or sharpening based on your recent results)
- reward shaping (parry and block bonuses, whiff penalty, time and long-range penalties): it learns only from outcomes, meaning damage dealt and taken plus the KO

It keeps the same game rules, reaction delay, exploration policy, and move execution (including the built-in guard tap while closing in on a shuriken), so the only difference is what it knows and what it is rewarded for. Because it has no pretrained base row, it also learns coarse state values to carry lessons across similar situations.

Expect it to look clumsy and random for the first rounds; that is the point. Zero Prior memory is stored separately for each profile, so it never overwrites the default rival, and `0` resets only the memory of the mode you are playing.

## Contributing

Bug reports, feature proposals, documentation improvements, and pull requests are welcome. Please read [CONTRIBUTING.md](.github/CONTRIBUTING.md) before submitting changes and follow the [Code of Conduct](.github/CODE_OF_CONDUCT.md).

- [Report a bug](https://github.com/DeveloperPuneet/NinjaDuel/issues/new?template=bug_report.yml)
- [Request a feature](https://github.com/DeveloperPuneet/NinjaDuel/issues/new?template=feature_request.yml)
- [Open a pull request](https://github.com/DeveloperPuneet/NinjaDuel/compare)

## Community

- [Code of Conduct](.github/CODE_OF_CONDUCT.md)
- [Contributing guide](.github/CONTRIBUTING.md)
- [Support](.github/SUPPORT.md)
- [Security policy](.github/SECURITY.md)
- [Privacy policy](.github/PRIVACY.md)
- [Terms of use](.github/TERMS.md)

## License

Ninja Duel is licensed under the [MIT License](LICENSE). You are responsible for complying with the license when using, modifying, or distributing the project.

## Phones and tablets

- The game turns sideways by itself when the device is held upright.
- Left thumbstick: move, push up to jump, push down to guard.
- Right side symbols: sword (quick), crossed blades (heavy), boot (kick), star (shuriken), arrows (dash), shield (guard / parry), chevrons (jump). A dark sweep shows the cooldown.
- Top buttons: pause, AI analysis, AI mind panel, full screen, menu.
- For a full-screen app feel, open the hosted game and choose "Add to Home Screen".
