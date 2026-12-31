# Taste Lab

Teach your coding agent your design taste once. You get a `TASTE.md` and design tokens that Claude Code, Codex and Cursor read before they design anything.

https://github.com/user-attachments/assets/750fc4d3-7ce1-457d-ae8f-74572eafc649

**[Drop your own](https://tastelab.faizm.ca/drop)**, free and with no account. The page in the video also used a short brief and a supplied font.

Or [find your taste](https://tastelab.faizm.ca): pick your favorites and see if a tiny model can predict your taste. Your picks stay on your device.

Both paths end with new designs drawn in your taste and the same kind of file, which keeps what you confirmed apart from what we guessed.

To go further, open your result in **Taste Studio**. Set exact colors, type and spacing on live pages, and export design tokens with your `TASTE.md`. Use it in one project, or [install it once for all of them](docs/guide.md#hand-it-to-your-agent).

## Does it work?

In our own benchmark, Claude Code built six websites with and without a profile. The pages with one matched 96% of the taste, against 42% without, and looked less generic. They were not better made: a blind model judge preferred the craft of the plain page in 8 of 12 pairs. A profile gives an agent your taste, not more skill.

[See every pair](https://tastelab.faizm.ca/showcase) or [run the benchmark yourself](docs/benchmark.md).

## Thanks

[awesome-design-md](https://github.com/VoltAgent/awesome-design-md) by VoltAgent is the source for sixteen looks in Taste Studio, from Vercel and Linear to Nike and Ferrari. [See what came from it](docs/looks.md). The companies themselves have no part in Taste Lab.

## Run it locally

With Node 22.13 or later:

```sh
git clone https://github.com/faizm10/taste-lab.git
cd taste-lab
npm ci
npm run dev
```

[Guide](docs/guide.md) · [Changelog](CHANGELOG.md) · [How it works](docs/architecture.md) · [Privacy and hosting](docs/hosting.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [MIT license](LICENSE) · [Notices](NOTICE.md)
