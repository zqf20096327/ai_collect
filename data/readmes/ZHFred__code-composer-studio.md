# Code Composer Studio

面向大语言模型（LLM）的开源作曲 Skill：用代码作曲、编曲、读谱，生成多轨 MIDI，并通过真实乐器的 SFZ 采样渲染音频，最后在 REAPER 中分轨混音，交付可移植的 RPP 工程。

An open-source composition **Skill for LLMs**: compose and arrange in code, read scores, generate multi-track MIDI, render audio with real instrument SFZ samples, then mix stems in REAPER and deliver a portable RPP session.

---

## 中文说明

### 这个 Skill 能做什么

- **作曲与编曲**：乐谱写在 `scripts/score.py` 中，由程序生成完整乐谱（动机、段落、速度、拍号、声部）。
- **演奏与 MIDI**：从同一份事件表生成 SMF Type 1、960 PPQ 的多轨 MIDI，包含力度、CC11（表情）和 CC64（延音踏板）。
- **真实采样渲染**：内置三套实录音源，无需额外下载：

  | 音源槽 | 乐器 | 采样 |
  | --- | --- | --- |
  | `accordion` | Hohner 手风琴 | 17 个主音和 17 个松键音 |
  | `piano` | Yamaha C5 三角钢琴 | MIDI 21–108，30 个采样音高，每音 4 档力度，最长 6 秒 |
  | `harp` | 音乐会竖琴 | MIDI 28–102，36 条录音，部分音区有两层力度 |

  也可以用 `--bank` 指定自己的 SFZ 音源。
- **分轨与工程**：输出各声部分轨 WAV、Room print 混响轨、对照混音 `Reference.wav` 和可移植的 `Studio.rpp`。
- **校验**：`scripts/verify.py` 回读 MIDI、RPP 事件和速度点，检查音频格式、峰值和分轨求和；`scripts/check_session.lua` 是 REAPER 中的只读工程检查脚本。

### 目录结构

```
code-composer-studio/
├── SKILL.md                 # Skill 说明与执行流程（入口）
├── requirements.txt         # Python 依赖：numpy、scipy
├── agents/openai.yaml       # 供支持 Skills 的工具显示的名称与提示
├── scripts/
│   ├── score.py             # 乐谱与演奏事件表（示例曲 Window Seat）
│   ├── studio.py            # 生成 MIDI、分轨音频、Reference.wav、Studio.rpp、Report.json
│   ├── samples.py           # SFZ 采样加载与播放
│   ├── dsp.py               # 基础 DSP 工具
│   ├── fx.py                # 混响、响度等效果
│   ├── verify.py            # 输出校验
│   └── check_session.lua    # REAPER 只读工程检查
├── references/
│   ├── composition.md       # 作曲方法与数据约定
│   ├── performance.md       # MIDI 演奏与采样说明、示例音源来源
│   └── reaper.md            # REAPER 分轨混音与验收
└── assets/
    ├── Piano/               # Salamander Grand Piano 便携版
    ├── Harp/                # FreePats Concert Harp
    └── Hohner/              # FreePats Button Accordion HN
```

### 下载与安装

1. 在 [Releases](https://github.com/ZHFred/code-composer-studio/releases) 下载 `code-composer-studio-v1.0.0.zip` 并解压，或克隆本仓库：
   ```bash
   git clone https://github.com/ZHFred/code-composer-studio.git
   ```
2. **交给支持 Skills 的工具**：把整个 `code-composer-studio` 文件夹放进该工具的技能目录。
3. **交给只能读取文件的 AI**：让它先读 `code-composer-studio/SKILL.md`，再复制目录并运行测试。

### 快速开始

需要 Python 3.10+、NumPy、SciPy（建议使用虚拟环境；不要用 `-O` 运行，校验脚本依赖 `assert`）。以下命令在复制后的 `code-composer-studio` 目录中执行：

```bash
python -m pip install -r requirements.txt
python scripts/studio.py test-01 --demo
python scripts/verify.py test-01
```

每次使用新的输出目录，避免覆盖人工调过的工程。默认模式和 `--demo` 都会使用包内三套实录音源；`--demo` 只在出现未映射的声部时回退到手风琴，正式制作建议省略该参数。

```bash
python scripts/studio.py take-01
python scripts/verify.py take-01
```

用自己的音源替换内置音源，例如：

```bash
python scripts/studio.py take-02 --bank "piano=/path/SalamanderGrandPianoV3Retuned.sfz"
```

之后按 `references/reaper.md` 在 REAPER 中打开 `Studio.rpp` 进行分轨混音和导出。

### 许可证

- 本 Skill 的代码与文档采用 [MIT 许可证](LICENSE)。
- 随包音源保留各自的许可：
  - **钢琴**：Salamander Grand Piano V3，Alexander Holm 录制（Yamaha C5），[CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)。分享时请保留 `code-composer-studio/assets/Piano/CREDITS.txt`。
  - **竖琴**：Concert Harp，K. Smith 演奏，Versilian Community Sample Library / FreePats 整理，CC0。
  - **手风琴**：FreePats Button Accordion HN，Jeff Stauffer 录制，michael02022 处理，CC0。

---

## English

### What this Skill does

- **Composition and arrangement**: the score lives in `scripts/score.py` and is generated programmatically (motif, sections, tempo, meter, parts).
- **Performance and MIDI**: one event table produces SMF Type 1, 960 PPQ multi-track MIDI with velocity, CC11 (expression) and CC64 (sustain pedal).
- **Real sample rendering**: three recorded instrument banks are bundled, no extra downloads needed:

  | Slot | Instrument | Samples |
  | --- | --- | --- |
  | `accordion` | Hohner button accordion | 17 main notes and 17 key-release notes |
  | `piano` | Yamaha C5 grand piano | MIDI 21–108, 30 sampled pitches, 4 velocity layers each, up to 6 s |
  | `harp` | Concert harp | MIDI 28–102, 36 recordings, two velocity layers in some ranges |

  Use `--bank` to point a slot at your own SFZ library.
- **Stems and session**: per-part stem WAVs, a Room print reverb track, a `Reference.wav` mix and a portable `Studio.rpp`.
- **Verification**: `scripts/verify.py` reads back the MIDI, RPP events and tempo points and checks audio format, peaks and the stem sum; `scripts/check_session.lua` is a read-only session check inside REAPER.

### Layout

```
code-composer-studio/
├── SKILL.md                 # Skill definition and workflow (start here)
├── requirements.txt         # Python dependencies: numpy, scipy
├── agents/openai.yaml       # Display name and prompt for Skill-aware tools
├── scripts/                 # score, studio, samples, dsp, fx, verify, REAPER check
├── references/              # composition, performance, REAPER guides
└── assets/                  # Piano, Harp, Hohner sample banks
```

### Download and install

1. Download `code-composer-studio-v1.0.0.zip` from [Releases](https://github.com/ZHFred/code-composer-studio/releases) and unzip it, or clone this repository:
   ```bash
   git clone https://github.com/ZHFred/code-composer-studio.git
   ```
2. **For tools that support Skills**: put the whole `code-composer-studio` folder into the tool's skills directory.
3. **For an AI that can only read files**: have it read `code-composer-studio/SKILL.md` first, then copy the folder and run the test.

### Quick start

Requires Python 3.10+, NumPy and SciPy (a virtual environment is recommended; do not run with `-O`, because the checks rely on `assert`). Run these from the copied `code-composer-studio` folder:

```bash
python -m pip install -r requirements.txt
python scripts/studio.py test-01 --demo
python scripts/verify.py test-01
```

Use a new output folder each time so a hand-tweaked session is not overwritten. Both the default mode and `--demo` use the bundled recorded banks; `--demo` only falls back to the accordion for unmapped parts, so leave it out for final production.

```bash
python scripts/studio.py take-01
python scripts/verify.py take-01
```

Then open `Studio.rpp` in REAPER and follow `references/reaper.md` for stem mixing and export.

### License

- The Skill's code and documentation are under the [MIT License](LICENSE).
- Bundled sample banks keep their own licenses:
  - **Piano**: Salamander Grand Piano V3 by Alexander Holm (Yamaha C5), [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Keep `code-composer-studio/assets/Piano/CREDITS.txt` when sharing.
  - **Harp**: Concert Harp, performed by K. Smith, Versilian Community Sample Library / FreePats, CC0.
  - **Accordion**: FreePats Button Accordion HN, recorded by Jeff Stauffer, processed by michael02022, CC0.
