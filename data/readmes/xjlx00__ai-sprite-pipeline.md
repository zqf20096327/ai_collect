# ai-sprite-pipeline

> **English:** A workflow and toolkit for mass-producing 2D game character frame animations with AI: a local frame-review tool, a Meowa generation guide with the reasoning behind every setting, and AI skills for frame repair, post-processing and BiRefNet-HR cutout. See [README.en.md](README.en.md).

用 AI 批量做 2D 游戏角色帧动画的一套流程和工具：**帧图工具**（本地网页，挑帧、调时长、标关键帧、确认）＋ **Meowa 生成规范**（参数、画布、提示词的做法和理由）＋ **AI 技能**（去染绿、补画布外帧、去特效、批量后处理、BiRefNet-HR 抠图及其变体）。

这套流程来自独立游戏《下一只极品》的制作：160 多只精灵，每只做待命、攻击、受击、昏迷四个动作，大约一个月做完并接进游戏。这里整理出来的是可以复用的部分，游戏本身的代码不在其中。

## 六步流程

| 步骤 | 做什么 | 仓库里对应的部分 |
|---|---|---|
| 1. 三视图 | 用 ChatGPT 画横排三视图，再用 [three-view-splitter](https://github.com/xjlx00/three-view-splitter) 切开，取侧视图做参考 | [生成规范 §1](docs/meowa_generation_guide.md#1-参考图一只角色一张侧视图) |
| 2. 生成动画 | 用侧视图在 Meowa 生成带纯色背景的动画原片 | [生成规范](docs/meowa_generation_guide.md)、[`meowa/`](meowa/) |
| 3. 抠图 | 关掉平台抠图，在本机 ComfyUI 用 BiRefNet-HR 抠成透明动画 | [`skills/birefnet-hr-cutout`](skills/birefnet-hr-cutout/SKILL.md) 及其变体 |
| 4. AI 精修 | 让 AI 修染绿、出画布、多余特效这几类问题帧，批量去泛白、抽帧、补事件标记 | [`skills/`](skills/) 里的修帧和后处理技能 |
| 5. 人工整理 | 在帧图工具里挑帧、调每帧时长、标记命中／发射／落地、确认为正式资产 | [`frame_tool/`](frame_tool/)、[工具说明](docs/frame_tool_guide.md) |
| 6. 接入游戏 | 导出精灵图集和时序数据，让 AI 按约定接进引擎 | [`export_spritesheet.py`](frame_tool/export_spritesheet.py)、[格式说明](docs/asset_format.md)、[Godot 4 示例](examples/godot/) |

## 仓库结构

```
ai-sprite-pipeline/
├── frame_tool/              帧图工具（Python 服务 + 网页）
├── meowa/                   Meowa 生成辅助脚本：扩画布、提交／恢复、批量流水线
├── skills/                  AI 技能（Codex／Claude Code 通用的 SKILL.md 格式）
│   ├── meowa-green-spill-repair/     去染绿
│   ├── meowa-outframe-repair/        补画布外帧
│   ├── meowa-effect-removal/         去特效
│   ├── meowa-frame-postprocess/      批量后处理：去泛白、按轮廓抽帧调时、补命中／落地标记
│   ├── birefnet-hr-cutout/           BiRefNet-HR 抠图（默认）
│   ├── birefnet-hr-cutout-no-holes/  变体：不补扣身体内部封闭区域
│   ├── rmbg-cutout/                  变体：RMBG-2.0 等对照模型（RMBG-2.0 权重非商用）
│   └── birefnet-hr-sam-cutout/       实验变体：SAM + 原片描边补回漏抠的身体
├── docs/                    生成规范、工具说明、动画包与导出格式
├── examples/library/        示例动画库（47号 咬咬花的四个正式动作）
├── examples/godot/          Godot 4 播放导出图集的示例脚本
├── sounds/                  事件音效目录（自备 WAV）
├── start_frame_tool.bat     Windows 启动
└── start_frame_tool.sh      macOS／Linux 启动
```

## 安装

需要 **Python 3.11 或更新**（我们用 3.12）和新版 Chrome／Edge。命令行的“一键调整”和前端测试还需要 [Node.js](https://nodejs.org/)，只看、只编辑动画可以不装。

```powershell
git clone https://github.com/xjlx00/ai-sprite-pipeline.git
cd ai-sprite-pipeline
python -m venv .venv
.venv\Scripts\activate          # macOS／Linux：source .venv/bin/activate
pip install -r requirements.txt
```

用到抠图技能或 Meowa 脚本时再分别装 `requirements-cutout.txt`、`requirements-meowa.txt`。SAM 实验变体另需 PyTorch、segment-anything、PyMatting，见它的 SKILL.md。

## 快速开始

1. Windows 双击 `start_frame_tool.bat`（macOS／Linux 运行 `./start_frame_tool.sh`），浏览器会打开 `http://127.0.0.1:8767/`。
2. 第一次启动时，示例动画会被复制到 `library/`。在“精灵”里选“47号 咬咬花”，切换待命、攻击、受击、昏迷四个动作播放。
3. 试试这些操作：点“放大观看”逐帧查看（A／D）；勾掉几帧或点“智能抽帧”；在攻击动画上标记发射帧；改完点“另存”生成一个新版本。你的修改都在 `library/` 里，`examples/` 不会被改动。
4. 导出成精灵图集：

   ```powershell
   python frame_tool/export_spritesheet.py --asset "library/official/47号_攻击/asset.json" --output export/47_attack
   ```

要用自己的动画：把透明 WebP 登记进库（`python frame_tool/library.py --creature 1 --action idle --version 初版 --webp 你的动画.webp`），或者用 `--library` 指向别的动画库目录。

## 帧图工具主要功能

- **浏览与对照**：按精灵和动作切换，放大铺满页面，左右对照两个版本，自定义检查背景。
- **选帧与时长**：手动勾选、按间隔抽帧、智能抽帧（按画面差异和目标时长）、去除泛白帧、待命自动补回程做成循环、逐帧调时长、按比例调总时长、撤销。
- **事件标记**：攻击的挥击／命中（远程为发射）、施法的释放、昏迷的落地；标记帧受保护，导出时带上。
- **小修图**：橡皮擦、按框选样本涂色的色调画笔，逐笔撤销。
- **攻击位移**：命中前前移、命中后回位，作为参数保存，不改图片。
- **保存与确认**：保存、另存、确认为正式资产都在后台排队；同一角色同一动作只有一个正式版本，替换前会询问。
- **批量**：一键调整未处理的动画（去泛白 → 智能抽帧 → 另存调整版），批量删除，“需重做”清单。

完整说明见 [docs/frame_tool_guide.md](docs/frame_tool_guide.md)。

## Meowa 生成规范要点

详见 [docs/meowa_generation_guide.md](docs/meowa_generation_guide.md)，每条都写了理由。

- 参考图只用侧视图，一只角色所有动作共用。
- 高清风格、普通画质、720p、16 帧 2 秒；生成时多要素材，后期在工具里抽帧调时长。
- 背景色单独传参，**禁用绿、红底**，按灰 → 灰蓝 → 灰紫 → 灰青 → 白 → 黑的顺序挑第一个和角色分得开的。
- 先扩画布再提交：前方留 1.6 倍、上方留 1.4 倍的预估越界距离；先看整条动作路径再算四边。
- 提示词按时间分段、末段写回位；只写主要动作和方向；画面只有角色本体；攻击和受击结尾加“无特效”。
- 受击写成“明确方向的一次短促顿挫、冲击时闭眼”；昏迷写“受重力影响倒地、开始倒下时同步闭眼”。
- 同时最多 5 个任务并发；中断用原任务 ID 恢复，绝不重提。
- 关掉平台抠图，下载带背景原片，本地用 BiRefNet-HR 抠。

## AI 技能一览

| 技能 | 做什么 | 需要 |
|---|---|---|
| [meowa-green-spill-repair](skills/meowa-green-spill-repair/SKILL.md) | 参考正常帧去掉局部染绿，整帧可用直接替换，否则按掩码只拼颜色 | 图像生成工具 |
| [meowa-outframe-repair](skills/meowa-outframe-repair/SKILL.md) | 补全被画布截断的肢体、尾尖，整段统一扩边 | 图像生成工具 |
| [meowa-effect-removal](skills/meowa-effect-removal/SKILL.md) | 去掉模型擅自画出的闪光、打击物，补全被遮住的身体 | 图像生成工具 |
| [meowa-frame-postprocess](skills/meowa-frame-postprocess/SKILL.md) | 批量去泛白、按轮廓找重复姿势抽帧调时、看图补攻击命中和昏迷落地 | 帧图工具 + 能看图的 AI |
| [birefnet-hr-cutout](skills/birefnet-hr-cutout/SKILL.md) | 本机 BiRefNet-HR 抠图：补漏、Alpha 稳定、去色溢 | ComfyUI + ComfyUI-RMBG + 权重 |
| [birefnet-hr-cutout-no-holes](skills/birefnet-hr-cutout-no-holes/SKILL.md) | 同上，但不补扣身体内部封闭区域，作对照 | 同上 |
| [rmbg-cutout](skills/rmbg-cutout/SKILL.md) | 用 RMBG-2.0 或其他 BiRefNet 权重做对照 | 同上（RMBG-2.0 非商用） |
| [birefnet-hr-sam-cutout](skills/birefnet-hr-sam-cutout/SKILL.md) | 实验：HR 漏抠身体时用 SAM 和原片描边补回 | 同上 + PyTorch、SAM，Windows |

## 在 Codex 和 Claude Code 里使用技能

`skills/` 下每个目录是一个技能（`SKILL.md` 加参考文档和脚本），两边通用。两个抠图变体会调用 `birefnet-hr-cutout/scripts` 里的共用实现，复制时请连同它一起复制；`agents/openai.yaml` 只给 Codex 界面用，Claude Code 会忽略它。

**Codex**：把技能目录复制到项目的 `.agents/skills/`（只在这个项目可用），或用户级技能目录（所有项目可用，位置见 [Codex 技能文档](https://developers.openai.com/codex/skills)）。用 `$技能名` 调用，例如“用 $meowa-green-spill-repair 修 47号攻击第 5、6 帧的绿边”。三个修帧技能需要图像生成，Codex 用内置的 `image_gen`。

```powershell
New-Item -ItemType Directory -Force .agents\skills | Out-Null
Copy-Item -Recurse skills\* .agents\skills\
```

**Claude Code**：复制到项目的 `.claude/skills/` 或用户级的 `~/.claude/skills/`。可以用 `/技能名` 调用，也可以直接描述需求，让 Claude 按技能描述自动选用。Claude Code 没有内置图像生成：可以接入图像生成服务（MCP 工具），或者由你按技能里的提示词用 ChatGPT 等工具生成，再把图片交给 Claude 做对齐、拼接、检查和另存。

```bash
mkdir -p .claude/skills && cp -r skills/* .claude/skills/
```

抠图技能在两边用法一样，只需要本机的 ComfyUI。技能里提到的帧图工具路径都相对本仓库；把技能复制到别的项目时，告诉 AI 本仓库放在哪。

## 费用与安全

- 只有 `meowa/` 下的脚本会调用 Meowa 的付费接口，而且只在你执行生成命令时。官方命令行程序需要你自己下载（见 [`meowa/README.md`](meowa/README.md)），密钥放在环境变量 `MEOWART_API_KEY` 里，不要写进仓库。
- 让 AI 代理帮忙生成时，请要求它先给你看提示词和参数，由你决定是否提交；也不要让它自己判断“不合格”就重新生成。
- 帧图工具只监听本机 `127.0.0.1`，不联网；删除、覆盖前都会做路径和文件校验。

## 测试

```powershell
cd frame_tool
python -m unittest test_library test_server test_frame_hashes test_white_frames test_loop_seam test_auto_tune
node test_smart_frames.cjs
node test_library_status.cjs
```

## 许可证

- 代码和文档：[MIT](LICENSE)。
- `examples/` 里的精灵美术：**保留所有权利**，只供本仓库演示，见 [examples/README.md](examples/README.md)。
- 第三方软件和模型：见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 致谢

[Meowa](https://meowa.ai/)、[BiRefNet](https://github.com/ZhengPeng7/BiRefNet)、[ComfyUI](https://github.com/comfyanonymous/ComfyUI)、[ComfyUI-RMBG](https://github.com/1038lab/ComfyUI-RMBG)、[Segment Anything](https://github.com/facebookresearch/segment-anything)、[PyMatting](https://pymatting.github.io/)、[ImageHash](https://github.com/JohannesBuchner/imagehash)。
