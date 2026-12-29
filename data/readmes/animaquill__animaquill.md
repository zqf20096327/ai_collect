<div align="center">

<img src="packages/web/public/icon.svg" width="72" alt="">

# AnimaQuill

**让 AI 做视频，你随时能改。**

说一句，AI 就在时间轴上把动画做出来。哪里不满意，自己动两下，或者框住它再说一句，画面当场就变。

开源免费，打开网页就能用，不用注册。AI 接你自己的：API key，或者 Claude、ChatGPT 的订阅。

### [打开编辑器 →](https://app.animaquill.com)

[官网](https://animaquill.com) · [使用说明](docs/getting-started.md) · [更新记录](CHANGELOG.md) · [English](README.en.md)

[![npm](https://img.shields.io/npm/v/animaquill)](https://www.npmjs.com/package/animaquill) [![CI](https://github.com/animaquill/animaquill/actions/workflows/ci.yml/badge.svg)](https://github.com/animaquill/animaquill/actions/workflows/ci.yml) [![AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue)](LICENSE)

<img src="docs/images/hero.webp" width="100%" alt="在聊天里说一句，AI 改了标题、人物的表情和字幕的颜色，改过的地方在画面和时间轴上都标成绿色">

<sub>一句话，改了 14 处。真的编辑器，真的 AI，等它想的时间剪短了。</sub>

</div>

## 这些片子，点开就是能改的工程

没有一个镜头是拍的，工程里也没有一段视频素材，每一帧都是代码现画的。用电脑上的 Chrome 或 Edge 点一部，它的工程就在浏览器里打开：片段、文字、画面的代码都在，随便改，改的是你自己那份。不用接 AI。

<p align="center">
<a href="https://app.animaquill.com/?example=squeeze-earth"><img src="docs/images/films/squeeze-earth.webp" width="75%" alt="《捏地球》：一把卡尺把地球捏成弹珠，最后成了黑洞"></a>
<a href="https://app.animaquill.com/?example=two-dots"><img src="docs/images/films/two-dots.webp" width="23.7%" alt="《就差两点》：给 AI 画的龙点上眼睛，它活了"></a>
<a href="https://app.animaquill.com/?example=first-version"><img src="docs/images/films/first-version.webp" width="19.4%" alt="《还是用第一版吧》：甲方一句一句提要求，画面一次一次变"></a>
<a href="https://app.animaquill.com/?example=flawless"><img src="docs/images/films/flawless.webp" width="19.4%" alt="《瑕疵：0》：手绘动画短片"></a>
<a href="https://app.animaquill.com/?example=unsent"><img src="docs/images/films/unsent.webp" width="19.4%" alt="《她只回了一个「嗯」》：手绘动画短片"></a>
<a href="https://app.animaquill.com/?example=no-messages"><img src="docs/images/films/no-messages.webp" width="19.4%" alt="《0 条新消息》：手绘动画短片"></a>
<a href="https://app.animaquill.com/?example=no-avatar"><img src="docs/images/films/no-avatar.webp" width="19.4%" alt="《那个没头像的号》：手绘动画短片"></a>
</p>

| 片子 | 打开以后试试 |
| --- | --- |
| **[捏地球](https://app.animaquill.com/?example=squeeze-earth)**<br>科普，横屏，59 秒 | 在 `code/world.js` 里把地球的 `mass` 从 1 改成 1.2，存一下。黑洞多大、想飞走要多快、月亮几天一圈，全片的画面、大字和读数一起重算 |
| **[就差两点](https://app.animaquill.com/?example=two-dots)**<br>宣传片，竖屏，2 分 16 秒 | 拖一下那条龙。龙、雪山、城市、演唱会，都是代码画的 |
| **[还是用第一版吧](https://app.animaquill.com/?example=first-version)**<br>宣传片，竖屏，33 秒 | 在 `code/story.js` 里换掉甲方说的话，对话和改稿记录一起变。33 秒里排了 264 个片段，每一个都能动 |
| **[瑕疵：0](https://app.animaquill.com/?example=flawless)**、**[她只回了一个「嗯」](https://app.animaquill.com/?example=unsent)**、**[0 条新消息](https://app.animaquill.com/?example=no-messages)**、**[那个没头像的号](https://app.animaquill.com/?example=no-avatar)**<br>手绘风动画短片，竖屏，47 到 58 秒 | 点住人拖开，给他换个表情，改掉手机上的聊天。字幕唱到哪个词，哪个词就变色、弹一下 |

## 改一处，就只改一处

常见的 AI 视频给你一段成片，差一点也得整段重来。这里 AI 做的是时间轴上一个个能改的片段，和你自己剪出来的一样。

<table>
  <tr>
    <td width="50%"><img src="docs/images/drag.webp" alt="在画面上把他头上的帽子拖下来"></td>
    <td width="50%"><img src="docs/images/ai-chat.webp" alt="AI 这一轮改了哪几处，改前改后都列着，可以单独撤销"></td>
  </tr>
  <tr>
    <td valign="top"><b>点住就能拖。</b>AI 做场景时能把人和道具分开，这部里连他头上的帽子都能单独拖下来。</td>
    <td valign="top"><b>改了什么，一处一处列给你。</b>不要哪处撤哪处，也能整轮撤掉。你自己改的不受影响。</td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/scene-code.webp" alt="在代码里换一个颜色，旁边画面里的蓝卫衣变成红的"></td>
    <td width="50%"><img src="docs/images/tracks.webp" alt="时间轴：中英文字幕、标题、画面各在各的轨道上"></td>
  </tr>
  <tr>
    <td valign="top"><b>想改多细都行。</b>画面是 AI 写的网页代码。不会代码，照样能拖、能让它改；会的话，改一行，存一下，预览就变。</td>
    <td valign="top"><b>时间轴是完整的。</b>画面、标题、字幕、音乐、音效各在各的轨上，剪辑软件怎么用，这里就怎么用。</td>
  </tr>
</table>

- **框住再说。** 选中一个片段、一个人、一句字幕，按 `Ctrl+I`，直接说“大一点”“换成夜里”。
- **先看方案再动手。** 从一句话开始做新片子时，AI 先列方案，你改好、点头，它才做。
- **它自己会检查。** 用能看图的模型时，AI 看得到画面，也量得出声音的响度、爆音和空白。做完自己查一遍：缺没缺素材，字是不是太小，有没有超出画面。
- **你们可以同时改。** 它干活的时候你不用停手。改到同一处，听你的。

## 专业剪辑该有的，也有

| | |
| --- | --- |
| **自己的素材** | 视频、图片、声音、字体拖进来就能用 |
| **剪辑** | 多轨、吸附、波纹、滚动、滑移、滑动，变速（保持音调）、倒放、定格 |
| **动画** | 位置、大小、旋转、颜色、效果都能打关键帧，贝塞尔曲线、弹簧、缓动预设、运动路径 |
| **转场和效果** | 16 种转场；23 种画面效果：调色、LUT、抠绿幕、发光、投影、马赛克…… |
| **文字和字幕** | 直接在画面上打字，花字、逐字动画，双语字幕，逐词变色；导入 SRT、VTT，贴文稿自动断句（还不能从声音识别字幕） |
| **声音** | 多轨混音器，均衡、压缩、限幅、混响，对着画面录音、按稿提词；配乐和音效能由代码现生成 |
| **场景** | 三维（three.js）、图表和地图投影（D3）、公式（KaTeX）、Lottie 都自带；12 个场景模板，6 套主题 |
| **导出** | 在你自己的电脑上导出 MP4，最高 4K 60 帧，没有水印；B 站、抖音、小红书的尺寸选一下就好，字幕烧进画面或另存 SRT |

## 三十秒用起来

用电脑上的 Chrome 或 Edge（157 或更新）打开 **[app.animaquill.com](https://app.animaquill.com)**，点开上面一部改改看。想让 AI 做，先接上你自己的 AI（见下一节），再写一句你想做的视频。

想在自己电脑上跑，装好 [Node.js](https://nodejs.org) 22 或更新的版本：

```bash
npx animaquill
```

第一次用，跟着[使用说明](docs/getting-started.md)，大约十分钟，从一句话做到导出第一个 MP4。

## 用你自己的 AI

**有 API key：** 填进编辑器就能用。DeepSeek、通义千问、Kimi、豆包、Claude、OpenAI、Gemini 等二十多家，也能连本机的 Ollama 和 LM Studio。软件不收钱，AI 的用量付给你选的那家。智谱、MiniMax、Z.ai、NVIDIA 不让网页直接连，要用 `npx animaquill` 打开。

**有 Claude 或 ChatGPT 的订阅：** 让电脑上的 Claude Code 或 Codex 直接改你开着的项目，它改一处，编辑器里就变一处。要装 Node.js 22 或更新的版本。

```bash
# Claude Code：工具和用法说明一起装好
claude plugin marketplace add animaquill/animaquill
claude plugin install animaquill@animaquill

# Codex
codex mcp add animaquill -- npx -y animaquill@latest mcp
```

然后在编辑器里打开项目，点菜单“帮助 › 连接电脑上的 AI 工具”。Claude 桌面版、Cursor、VS Code 的接法也在这个窗口里，更多细节见[说明](packages/local/README.md#让-claude-code--codex-改项目)。

## 东西都在你手里

没有账号，没有后端，素材不上传。点“存到文件夹”，项目就是你电脑上的一个文件夹，纯文本加素材，能放进 Git，[格式公开](docs/project-format.md)。没存之前，它只在这个浏览器里，清理浏览器数据会丢。只有用 AI 时，对话和它要看的内容会发给你选的 AI 服务商。

## 浏览器

| 浏览器 | 能做什么 |
| --- | --- |
| 电脑上的 Chrome、Edge，157 或更新 | 全部功能 |
| 更早的 Chrome、Edge | 能剪辑，但看不到 HTML 场景的画面，带场景的画面不能导出 |
| Firefox | 能剪辑，HTML 场景同上；项目只能存在浏览器里，连不上电脑上的 AI 工具 |
| 手机、平板 | 不支持 |

界面现在只有中文。

## 文档

- [使用说明](docs/getting-started.md)：从一句话到导出第一个视频
- [本机版、命令行和 MCP](packages/local/README.md)
- [项目格式](docs/project-format.md)、[场景能用的接口](docs/scene-runtime.md)、[模型适配包](docs/model-packs.md)

## 从源码运行，或部署一份自己的

需要 Node.js 26 和 pnpm 12。

```bash
git clone https://github.com/animaquill/animaquill.git
cd animaquill
pnpm install
pnpm dev     # http://localhost:5173
```

编辑器是一组静态文件。[packages/web/Dockerfile](packages/web/Dockerfile) 用你自己的网址构建它，用 Caddy 提供，用法写在文件开头。改过代码再给别人用时，用构建参数 `AQ_SOURCE_URL` 写明你的源码在哪，这是 AGPL 的要求。

更多见[参与贡献](CONTRIBUTING.md)。遇到问题、有想法，开 [Issue](https://github.com/animaquill/animaquill/issues/new/choose)；安全问题请[私下报告](SECURITY.md)。觉得好用，点个 Star，让更多人看到它。

## 许可证

代码按 [AGPL-3.0](LICENSE)。**你做出来的视频和项目归你**，不受它约束。

用到的第三方代码和它们的许可证随每个版本一起发布，在站点的 `/THIRD_PARTY_LICENSES.txt`；部分代码改编自 [pi-web](https://github.com/agegr/pi-web)（MIT），全文见 [LICENSES](LICENSES)。

四部手绘短片里的歌经授权收录，不在 AGPL 之内；用到别的地方，要另外找权利人要授权，见 [example-songs.txt](LICENSES/example-songs.txt)。

“AnimaQuill”这个名称和图标是项目的商标。分发修改过的版本时请换掉，不要让人误以为是官方版本。
