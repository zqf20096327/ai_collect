# colab-h3-video

![colab-h3-video](docs/assets/banner.png)

**开了 Gemini 会员（Google AI Pro / Ultra），你每个月就有一段 Google 显卡时间。这个仓库把它变成商品广告视频的流水线：几张商品图进去，1080×1920、30 fps、带环境声的广告素材出来，除了会员费不花一分钱。**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rwang23/colab-h3-video/blob/main/notebooks/colab_h3_product_ad.ipynb) [![check](https://github.com/rwang23/colab-h3-video/actions/workflows/check.yml/badge.svg)](https://github.com/rwang23/colab-h3-video/actions/workflows/check.yml) · [English](README.en.md)

| 你给它 | 它给你 | 要多久 | 花多少 |
|---|---|---|---|
| 每个镜头 1 张首帧（可加 1 张尾帧） | 5 秒竖屏视频，1080×1920，30 fps，带水声、气泡声这类真实环境声 | L4 上每个镜头约 21 分钟 | 每个镜头约 0.84 个算力单元 |

Pro 会员每月 200 个算力单元，够做 80 条左右 3 镜头广告；Ultra 每月 1,000 或 2,000 个，还能选 H100 和 G4。

## 为什么用它

- **真的免费。** 模型全部开源，显卡用的是会员每月自带的额度。没开会员的，单独买算力单元，一条 3 镜头广告也不到 0.3 美元。
- **能直接投放。** 开源模型原生 768p、24 fps；这里接着用 SeedVR2 放大到 1080×1920，用 RIFE 补到 30 fps，出来就是信息流要的规格。
- **不会白烧额度。** 显卡显存不够会直接停下；关键帧缺文件，在开始生成之前就报错；到点自动断开，忘了关网页也不会一直扣。
- **交给 AI 也行。** 自带一个 Agent Skill，Claude Code、Codex 这类代理能替你写分镜、关键帧和视频提示词，算好预算，再带你出片。下面有直接复制的提示词。

## 方式一：自己点，5 分钟上手

1. 点上面的 **Open in Colab**，用开通了 Google AI Pro 或 Ultra 的账号登录。
2. 菜单 `代码执行程序 › 更改运行时类型`（Runtime › Change runtime type）选 **L4 GPU**，保存。
3. 从上往下运行单元格 1 到 5（约 6 分钟）。单元格 1 会弹出云端硬盘授权，第一次会自动下载仓库里的手冲咖啡具示例关键帧。
4. 单元格 6 默认只跑镜头 1，约 21 分钟。成片在云端硬盘 `colab-ads/coffee-set/out/shot1_30fps.mp4`，满意了把 `RUN` 选成 `all`。
5. **跑完马上运行单元格 7。** 关掉网页不会停止扣费。

## 方式二：交给 AI Agent，复制提示词就能用

适用于 Claude Code、Codex 和其他支持 `SKILL.md` 的代理。把下面的提示词原样发给它，尖括号里换成你的内容。

### 1. 安装 skill

```text
请从 https://github.com/rwang23/colab-h3-video 安装 Agent Skill：克隆这个仓库，把 skill/colab-h3-video 文件夹复制到我的 skills 目录（Claude Code 是 ~/.claude/skills/，Codex 是 ~/.codex/skills/）。装好后读一遍 SKILL.md，用三句话告诉我它能做什么、要花多少算力单元、有哪些限制。
```

也可以自己装：

```bash
git clone https://github.com/rwang23/colab-h3-video
cp -r colab-h3-video/skill/colab-h3-video ~/.claude/skills/   # Codex：~/.codex/skills/
```

### 2. 先用示例跑通

```text
用 colab-h3-video 跑一遍仓库自带的手冲咖啡具示例，只跑镜头 1。先告诉我要花多少算力单元，再给我一步一步的 Colab 操作说明。
```

### 3. 做自己的商品

```text
用 colab-h3-video 给我的商品做一条 15 秒竖屏广告。
- 商品：<名称，材质，颜色，件数，尺寸>
- 卖给谁：<人群>
- 投放：<Reels / TikTok / 视频号>，市场：<国家或地区>
- 附件：<商品照片>
先写 brief 和 3 镜头分镜，再写关键帧提示词（我用 Gemini 生图）和每个镜头的视频提示词，最后给我单元格 6 的 SHOTS 代码和算力单元预算。
```

### 4. 出片后检查

```text
这是 out/ 里每个镜头的几张截图。按 colab-h3-video 的检查标准看：商品颜色有没有漂，件数有没有变，道具有没有凭空出现或消失，有没有变形。告诉我哪个镜头要换种子重跑。
```

### 5. 代理能直接操作 Colab 时

```text
用 colab-h3-video 在我的 Colab 运行时上出片：先确认显卡显存在 20 GB 以上，运行单元格 1 到 5，只跑镜头 1 给我看，我确认后再跑全部。结束时一定运行单元格 7 断开。
```

## 做自己的商品（手动）

1. **分镜**：一条广告 3 个镜头，每个镜头 5 秒、只做一个主动作。
2. **关键帧**：每个镜头一张首帧，想控制结尾的再加一张尾帧。尾帧要用首帧编辑出来，只改要动的那一件事；尾帧里多出的道具，会在视频里凭空长出来。写法和模板见 [docs/keyframes.md](docs/keyframes.md)。
3. **上传**：放进云端硬盘 `MyDrive/colab-ads/<项目名>/keyframes/`，单元格 1 里的 `PROJ_NAME` 改成项目名，取消勾选 `USE_EXAMPLE`。
4. **镜头表**：改单元格 6 的 `SHOTS`，每行 `(名字, 首帧, 尾帧或 None, 提示词, 种子)`。提示词按时间段写，例如 `[0-1.5s] ...`。

## 示例

`examples/coffee-set/keyframes/` 是一套手作陶瓷手冲咖啡具（斑点釉滤杯，玻璃下壶，马克杯）的关键帧，由图像模型生成，画面里没有人。

| 文件 | 镜头 | 用途 |
|---|---|---|
| `c02.jpg` → `c03.jpg` | 1 钩子 | 干粉 → 闷蒸鼓起，首尾帧 |
| `c05.jpg` | 2 质感 | 杯口釉面微距，只有首帧 |
| `c04.jpg` | 3 收尾 | 逆光注水，只有首帧 |
| `set.jpg` | 参考 | 整套商品，做主图参考 |

## 三个坑

1. **关掉网页不等于停止扣费。** 用 `代码执行程序 › 断开连接并删除运行时`，或运行单元格 7。卡住的会话挂一夜，能烧掉 40 个算力单元，够做 16 条广告。
2. **一个账号同时只能开一个 GPU 会话。** 多条广告排队，一次开机做完；装环境和下模型的 6 分钟只付一次。
3. **试用期会员没有 Colab 算力单元。** 先在 `连接 ▾ › 查看资源` 里看到余额。

## 显卡怎么选

| 显卡 | 显存 | 每小时约扣 | 建议 |
|---|---|---|---|
| T4 | 16 GB | 1.2 | 显存不够，单元格 1 会停下 |
| L4 | 24 GB | 2.3 | Pro 的首选，随时开得到 |
| A100 | 40 GB 起 | 5.3 | 更快，但常被占满 |
| G4 | 96 GB | 8.9 | Ultra 专属 |
| H100 | 80 GB | 18 | Ultra 专属，最快 |

L4 为 2026 年 11 月实测，其余为常见扣费水平；Colab 会调整费率，以 `查看资源` 面板为准。

## 仓库结构

```
notebooks/colab_h3_product_ad.ipynb   Colab 笔记本（由 scripts/build_notebook.py 生成）
docs/keyframes.md                     关键帧和视频提示词的写法
examples/coffee-set/keyframes/        示例关键帧
skill/colab-h3-video/                 Agent Skill（SKILL.md，提示词模板，交接说明，13 条测试用例）
scripts/build_notebook.py             笔记本的唯一源码
scripts/check.py                      检查笔记本是最新的，每个单元格能解析，省额度的保护还在
```

改笔记本请改 `scripts/build_notebook.py`，再运行 `python scripts/build_notebook.py && python scripts/check.py`。GitHub Actions 每次提交都会跑同样的检查。

## 许可

- 本仓库的代码，文档和示例关键帧：MIT，见 [LICENSE](LICENSE)。
- 模型不在本仓库里，运行时从 Hugging Face 下载，各自遵守自己的许可：
  - **MiniMax H3**（[MiniMaxAI/MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3)）：社区许可证，**不覆盖美国，欧盟，英国和韩国**；年营收超过 2000 万美元需要另行书面授权；有标注和署名要求。商用前请阅读原文。
  - **SeedVR2**（[ByteDance-Seed/SeedVR2-3B](https://huggingface.co/ByteDance-Seed/SeedVR2-3B)）：Apache 2.0。
  - **RIFE**（[hzwer/Practical-RIFE](https://github.com/hzwer/Practical-RIFE)）：MIT。
- 生成的画面要拿实物核对尺寸，颜色和款式，再用于广告。

## 相关项目

- [kuhung/minimax-h3-colab-workflow](https://github.com/kuhung/minimax-h3-colab-workflow)：H3 各种模式的 Colab 笔记本。
- [MiniMax-AI/awesome-minimax-h3-integration](https://github.com/MiniMax-AI/awesome-minimax-h3-integration)：H3 社区项目索引。

这个仓库只做一件事：商品广告素材，从关键帧到可以直接投放的 1080×1920 成片。

---

作者：卫染风 · 跨境独立站资源 / 心得分享：[ecomwith.com](https://ecomwith.com) · 觉得有用，点个 Star。
