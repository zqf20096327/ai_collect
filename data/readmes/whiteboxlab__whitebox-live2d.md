# WhiteBox Live2D

> **一张静态角色图 + 一个 Google 会员，端到端做出全场景 60fps Live2D 互动皮套（OBS 口播 / 官网活体吉祥物 / 桌面小人 / 表情包 / 3D 透明胶片层叠拆层与纯轮廓实时变形网格）+ 标准分层 PSD 与 Cubism 5 `.moc3`（直进 VTube Studio）。**

[English README](README.en.md) · [Agent Skill 入口](SKILL.md) · [拆层提示词手册](references/layer-prompts.md) · [16 条调教术语表](references/live2d-16-terms.md)

---

![Lumi 角色设定表](assets/lumi-character-sheet.png)

| 3D 透明胶片层叠拆层 | 贴合轮廓实时变形网格 |
| --- | --- |
| ![3D 透明胶片层叠拆层](assets/lumi-cel-explode.png) | ![贴合轮廓实时变形网格](assets/lumi-live-mesh.png) |

![8 套表情实拍验收](assets/lumi-expressions.jpg)

## 为什么做这个 Skill？

把一张角色插画变成能动、能面捕、能上镜的 Live2D 皮套，最劝退的是三件事：找画师拆 30+ 透明层并补画遮挡、自己写绑定与物理代码、以及不知道不同场景该怎么落地。

**`whitebox-live2d`** 把整条流水线封装成一个开箱即用的开源 Agent Skill（支持 Antigravity / Claude Code / Codex / OpenCode 等任意 Agent）：

- **不绑死付费 API，4 种 Nano Banana 3 接入路线任选**：
  1. **Google AI Studio API Key**：配置 `GEMINI_API_KEY`，一条命令全自动出图与拆层（约 `$0.7–$1.0`/套）；
  2. **Google Flow + [`whiteboxlab/pond`](https://github.com/whiteboxlab/pond) + [`whiteboxlab/google-flow-skill`](https://github.com/whiteboxlab/google-flow-skill)（推荐 · 0 积分全自动）**：只靠 Google AI 会员，通过开源浏览器桥梁 Pond 搭配 `google-flow-skill`（支持多账号自由切换）操控日常 Chrome 里的 Google Flow 零积分跑完全部拆层；
  3. **Google Flow + 其他浏览器自动化工具**：若本机已装 Egolite、Playwright MCP 等，直接按 Skill 步骤接管操作；
  4. **纯手工复制提示词（零额外安装）**：Agent 逐步输出带画布锁的拆层指令，你复制进 Google Flow / Gemini 网页生成后放进目录，AI 自动完成质检、对齐、合 PSD 与绑定。
- **聚焦 5 个真实落地用途（一套拆层，双底座通吃）**：
  - **OBS 不露脸口播与录教程**：端侧 52 点 MediaPipe 摄像头面捕 + 麦克风实时口型，内置绿幕/透明模式与**一键左右换边**（避开软件右下角按钮）；
  - **个人网站 / 开源主页活体吉祥物**：零框架纯静态 HTML+WebGL2（见 `demo/embed-demo.html`），几行代码嵌进站点角落，鼠标一动眼神立刻追随、点击弹跳切表情；
  - **浅色桌面陪伴小人与零崩脸表情包**：8 套表情一键导出透明 PNG，五官和画风 100% 锁死不抽卡；
  - **3D 透明胶片层叠拆层 & 纯轮廓实时变形网格**：一键切出 7 片斜视角透明亚克力胶片层叠展示 36 层拆件，或单独叠加紧贴发丝与服装轮廓的动态三角面片（ArtMesh），清晰验证绑定与物理摆动；
  - **标准分层 PSD + 真 `.moc3` 进 VTube Studio**：同一套透明图层自动合成规范 PSD，直接喂给免费开源的 **[PSD2Live](https://github.com/tsunehimatoi/psd2live)** 编译标准 Cubism 5 `.moc3` 模型，丢进 Steam 免费的 **VTube Studio** 解锁全平台系统虚拟摄像头（腾讯会议 / Zoom / Discord / 直播）与 iPhone 面捕生态。

---

## 快速安装与上手

### 1. 安装到你的 AI Agent

```bash
git clone https://github.com/whiteboxlab/whitebox-live2d.git
```

将仓库复制到你的 Agent 全局技能目录（如 `~/.agents/skills/whitebox-live2d/`），或直接在本仓库目录下启动 Antigravity / Claude Code / Codex，对 AI 说：

> 用 whitebox-live2d 技能，帮我把这张角色图做成 Live2D 皮套。先问我选哪种生图方式（Google Flow 还是 AI Studio Key）。

### 2. 立即体验内置示范角色（Lumi）

无需任何构建步骤、无需 `npm install`，直接在仓库根目录启动静态服务：

```bash
python -m http.server 8188 --directory demo
```

浏览器打开：
- **完整互动工作台（面捕 / 口型 / OBS / 爆炸拆层 / 实时网格）**：`http://127.0.0.1:8188/`
- **个人官网活体吉祥物嵌入演示**：`http://127.0.0.1:8188/embed-demo.html`

---

## 核心脚本与工程能力

| 脚本 | 作用 |
| --- | --- |
| `scripts/prep_master.py` | 透明母图标准化、深浅双底质检图与 1024×1024 高清头部裁切框计算 |
| `scripts/gen_ai_studio.py` | Google AI Studio API Key 直连 Nano Banana 3（原生 RGBA + 断点重试） |
| `scripts/layer_qa.py` | 自动质检：真 Alpha 校验、假棋盘格拦截、边缘去白晕/RGB 扩边、IoU 与 5× 差异热力图 |
| `scripts/align_and_extract.py` | FFT 相位相关 + 梯度 ECC 亚像素对齐、左右连通域自动切分、锁底图差分五官提取与眼白残色净化 |
| `scripts/build_psd.py` | 零 C 编译依赖纯 Python Adobe PSD v1 多图层 RGBA + UTF-16 命名写入器 |
| `scripts/assemble_rig.py` | 一键总装 36 透明部件、`rig_manifest.json`、黑白双底 Contact Sheet 与标准分层 PSD |
| `scripts/qa_render_studio.mjs` | 零依赖无头 Edge/Chrome CDP 自动拍摄 9 宫格极限转头、8 表情、3D 胶片拆层与实时网格验收图 |

运行全套对抗单元测试：

```bash
uv run --no-project --with pillow --with numpy --with opencv-python-headless python -m unittest discover -s tests -v
```

---

## 致谢

本项目的工程方法论站在以下优秀开源项目与一线创作者的探索之上：

- **[Return7-T/nano-live2d-studio](https://github.com/Return7-T/nano-live2d-studio)**（`@Re7_AI`）— 中文圈最早系统分享 Nano Banana 3 做 Live2D 长文并开源 WebGL2 面捕、OBS 与透明桌宠工作台的先行者
- **[Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio)**（`@misakagogogo`）— 47 层拆件与零 SDK WebGL2 渲染思路
- **[tsunehimatoi/psd2live](https://github.com/tsunehimatoi/psd2live)** — 开源分层 PSD 自动绑定与 Cubism 5 `.moc3` 导出引擎
- **[shino369/live2d-from-image](https://github.com/shino369/live2d-from-image)**（`@shino_ojisan`）— 单图到 VTube Studio 的 Agent Skill 思路与 16 项质检框架
- **[fanhhh1103/nano-banana-3-live2d-rig](https://github.com/fanhhh1103/nano-banana-3-live2d-rig)**（`@evanpunk2077`）— Google Flow 0 点数原位拆件与极简 WebGL2 思路
- **`@memuringo7544`**（防假发分级与零付费 API 规格书）、**`@videoai_otaku`**（Live2D 16 项专业调教术语）

---

## License

- 本仓库全部源代码与内置原创示范角色 **Lumi** 均基于 **[MIT License](LICENSE)** 开源，可自由学习、二次开发与商用。
- 若使用第三方画师立绘进行拆层与绑定，请务必先取得原作者授权。
