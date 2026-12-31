<p align="center"><img src="docs/images/banner.png" alt="扣扣米提示词收集器"></p>

<p align="center">
<b>自动收集 QQ 群友分享的 AI 绘画提示词的本地工具</b><br>
无注入读 QQ 群聊 · 顺藤摸瓜配原图 · 权重上色与预览生图 · 解压双击即用
</p>

<p align="center">
<a href="https://github.com/kokomichanchan/Kokomi-Prompt-Collector/releases/latest"><b>⬇ 下载（GitHub）</b></a>
&nbsp;·&nbsp;
<a href="https://gitee.com/kokomichan/Kokomi-Prompt-Collector/releases"><b>⬇ 下载（Gitee 国内镜像）</b></a>
&nbsp;·&nbsp;
<a href="docs/使用说明.md"><b>📖 使用说明</b></a>
</p>

<p align="center">免费 · <a href="LICENSE">开源（GPL-3.0）</a> · Windows 10 / 11 · C# 单文件仅 ~1.7 MB 免装环境 · 所有数据只在你自己的电脑上</p>

![扣扣米提示词收集器主界面](docs/images/main.png)

## 有什么功能

<img src="docs/images/detail.png" width="340" align="right" alt="提示词详情与原图">

- 💬 **无注入自动收词**：通过 Windows 无障碍接口读取新版 QQ（QQNT 9.9+）聊天窗口，不改 QQ、不注入、不截图、不 OCR
- 🛡️ **防漏消息**：支持「挡住也刷新」模式、一键把群窗口藏到屏幕外、聊天假死自动下拉复活、息屏守护与开机托盘静默自启
- 🧠 **离线开箱可用，也支持多模型 AI**：默认纯离线规则即可准确收词（支持 NAI V3～V5、SD、ComfyUI、Midjourney）；也可按需接入 Claude Code、Codex、Antigravity、DeepSeek（dsh）、Google AI Studio 或本地 Ollama，自动写中文标题、概括与关键词
- 🔁 **主 AI → 补位 1 → 补位 2**：主模型额度用完、超时或登录过期自动切换补位，到期自动试切回主 AI；单条拒答单独交补位补救
- 🖼️ **顺藤摸瓜配原图**：群友发图后别人回 `kkt` / `kko` / `kk` 或 `@某人` 追问，自动顺着引用链对上原图，认出 NAI 隐写、ComfyUI、WebUI 等生图元数据
- 📝 **权重上色与一键复制**：正向、负向、参数自动拆分，`1.2::标签::`、`{}`、`[]`、`artist:` 分色高亮，卡片和详情都能一键复制
- ✨ **免费规格预览生图**：可选接入 NovelAI / Takoma，默认锁定免费档位不扣 Anlas，支持手动排队或自动生图、只换角色 / 只加画风、单次「原词生图」和同用户防刷屏
- 🍅 **小番茄混淆自动还原**：群里发的打乱混淆图自动还原并读取原图参数，原图与还原图随时切换
- 🖱️ **拖图看参数 & 去参数复制**：拖任意图片进网页即可查看完整参数（不写入词库）；分享前点「去参数复制」一键洗掉隐藏元数据
- 🔎 **高效检索与流畅浏览**：支持 `pink hair, -nsfw`、`"完整标签"`、按群/时间/QQ 号筛选；默认卡片瀑布流，大图滚轮缩放吸附，鼠标侧键返回，新消息进来不跳页
- ⭐ **收藏、备注与迁移导出**：星标收藏、自由写备注；支持导出纯文本 `.txt`、带图 `.xlsx` 表格、以及 `.kokomi.zip` 卡片迁移包（拖入网页增量合并或全量覆盖）
- 🙈 **隐私模式与自动更新**：旁边有人时一键模糊全部图片；支持 GitHub / Gitee 双源检查更新、SHA-256 校验、空闲静默升级与失败自动回滚

<br clear="right">

## 看几张图

**列表 + 详情对照**：左边翻卡片，右边直接看完整正负提示词、群友原图、生成预览和当时的聊天记录

![列表与详情对照](docs/images/split.png)

**小番茄混淆**：群里收到的混淆图，自动还原并保留原图参数

![小番茄混淆自动还原](docs/images/tomato.png)

## 下载使用

1. 在 [GitHub](https://github.com/kokomichanchan/Kokomi-Prompt-Collector/releases/latest) 或 [Gitee](https://gitee.com/kokomichan/Kokomi-Prompt-Collector/releases) 下载 `Kokomi-Prompt-Collector-v版本号.zip`，解压到任意文件夹（不要直接在压缩包预览窗口里运行）。
2. 双击 **`扣扣米提示词收集器.exe`** 即可使用——单文件零依赖，无需安装 Python 或任何运行库、不弹黑框，程序在右下角托盘运行并自动打开浏览器页面（默认 `http://127.0.0.1:8765/`）。
3. 保持需要收集的 QQ 群聊窗口打开即可自动开始收集；Windows 提示「已保护你的电脑」时，点「更多信息」→「仍要运行」（程序未购买数字签名）。

界面推荐用 Chrome 或 Edge 打开，右键任务栏右下角托盘图标可随时打开页面、暂停采集或退出。详细用法与常见问题见 **[使用说明](docs/使用说明.md)**。

## 其它

- **配套工具**：**[扣扣米原图检索器](https://github.com/kokomichanchan/Kokomi-AI-Image-Finder)**（[Gitee 镜像](https://gitee.com/kokomichan/Kokomi-AI-Image-Finder)）—— 同一套界面风格与 QQ 图片缓存规则，一个收群里的提示词，一个找几十万张本地图里的原图。
- **隐私**：全部聊天记录、提示词、图片、日志和设置都只保存在程序目录的 `data/` 里，默认纯离线不上传任何内容；检查更新仅发公开 GET 请求，也可在设置里关闭。分享给朋友时请转发官方发行包，切勿打包你自己的 `data/`。
- **开源**：[GPL-3.0](LICENSE)。源码在 `src/`（零依赖 C# 后台）和 `assets/`（网页与内嵌资源），运行 `build.ps1` 即可调用 Windows 自带 `.NET 4.8` 编译器 1 秒编出单文件 exe。图标和介绍图里的扣扣米形象版权归原作者，不在开源授权范围内。
- **反馈**：在 [Issues](https://github.com/kokomichanchan/Kokomi-Prompt-Collector/issues) 里提，附上 `data/运行日志/运行日志.txt` 更容易定位问题。
- **开发者**：kokomichanchan（作者），由 AI 助手协同编写、测试与打包维护。
