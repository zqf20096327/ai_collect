<p align="center"><img src="docs/readme/bolt.gif" width="160" alt="Lighten's icon: Bolt listens, thinks, pulls up a glass screen, taps on it ever faster and gives a thumbs up."></p>
<h1 align="center">Lighten</h1>

<p align="center">Your own open-source Skydive: swap anything, from the model to the whale on your desktop.</p>

<p align="center"><em>Ere one can say “It lightens.”</em><br>Shakespeare, <em>Romeo and Juliet</em></p>

<p align="center">
  <a href="https://realtimeagents.org/">Website</a> ·
  <a href="https://realtimeagents.org/skydive-index/">SkydiveIndex</a> ·
  <a href="https://realtimeagents.org/tide/">Tide</a> (<a href="https://github.com/RealtimeAgents/tide">GitHub</a>) ·
  <a href="https://realtimeagents.org/join/?from=lighten-readme">Community</a> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

## Quick start

**[Download the latest release](https://github.com/RealtimeAgents/lighten/releases/latest)** for [Mac](docs/install/mac.md), [Windows](docs/install/windows.md) or [Linux](docs/install/linux.md) (preview). A phone app is on the way.

<p align="center"><img src="docs/readme/whale-girl.gif" width="640" alt="The setup is done: the whale girl jumps onto the desktop and blows bubbles, which become four buttons: Talk, Live, Persistent and Menu."></p>

## Features

- **Self-evolving policies**: the model writes its own code policy. When it loses, it watches the recording and improves the code. After 15 minutes of Snake, its best game was 43 apples. Good policies can be saved and reused, with version history. Turn this on in Settings.
- **Persistent tasks**: give it a goal once and it keeps watch. A large model can plan ahead while a small one watches and acts the moment something happens.
- **Agent teams**: several models work together. For example, a large one thinks and a small one finds where to click. Settings has ready-made teams, and you can write your own.
- **Live** (Mac, Windows): a realtime voice model listens to you directly and hands complex work to the background. It needs a Gemini or OpenAI key.
- **Research**: the model, the roles, the memory and what the model sees can each be swapped. To compare two kinds of memory, change one and run it again.
- **Models**: use your ChatGPT plan, an API key or your own server.
- **Voice**: many languages. It recommends a speech model for the ones you speak.
- **Safety and privacy**: it asks before sending, paying or deleting, and blacks out password fields.
- **Desktop character** (Mac): supports Live2D.

## Community

Questions, or built something with Lighten? [Join our community](https://realtimeagents.org/join/?from=lighten-readme).

## Citation

[Realtime-Bench: Can Frontier Models Solve Real-time Interactive Problems?](https://arxiv.org/abs/2610.22155)

```bibtex
@misc{tang2026realtimebenchfrontiermodelssolve,
      title={Realtime-Bench: Can Frontier Models Solve Real-time Interactive Problems?},
      author={Jingyu Tang and Xu Yang and Zhehao Zhang and Zheng Wang and Qi Cheng and Haozhe Zhao and Manling Li and Wenxuan Li and Xide Xia and Jiaxin Pei},
      year={2026},
      eprint={2610.22155},
      archivePrefix={arXiv},
      primaryClass={cs.AI},
      url={https://arxiv.org/abs/2610.22155},
}
```

## License

[PolyForm Noncommercial 1.0.0](LICENSE)
