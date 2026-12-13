# 纯本地离线AI双语翻译

读英文技术文档时，可以先看原文，遇到生词划一下，整段没读懂再展开中文。读论文时，打开带文字层的本地 PDF，左右对照原文和译文。**模型准备好后，断网也能翻译已打开的内容。**

[在 Chrome 应用商店免费安装](https://chromewebstore.google.com/detail/pbekhadgdleijipeodikedbnkkinionb?utm_source=github&utm_medium=readme&utm_campaign=reader_191_dev_a) · [查看隐私说明](https://local-bilingual-reader-privacy.pages.dev/) · [反馈问题](https://github.com/qihao-6/local-ai-translator/issues)

**安装前请先确认设备。** 需要桌面 Chrome 130 或更新版本、可用的 WebGPU 和足够的本机存储。首次下载或导入约 **3.90 GB** 的 Google TranslateGemma 4B 模型。无需安装 Ollama，无需 API Key，翻译不按字数收费。偶尔查一个词、网络流量有限或设备不支持 WebGPU 时，建议先考虑这笔下载成本。

## 第一次怎么用

1. 固定扩展，点击工具栏的「译」，进入 4B 模型准备页。1.9.1 版可先检查设备，实际能否运行还取决于可用显存等条件。
2. 阅读并同意模型使用条款，下载模型或导入已有文件。下载支持暂停续传，校验成功后可在同一个 Chrome 配置中复用。
3. 在 1.9.1 版可先点「在本机试译」。接着打开一篇自己正要读的英文网页，点「翻译正文」或按 `Alt+A`，在英文段落下方看中文。商店安装版由 Chrome 自动更新，具体功能以当前已安装版本为准。

**想验证离线翻译？** 模型就绪后，先打开「PDF 与文本」，断开网络，再粘贴一句新的英文，例如 `The client can cancel a pending request before the server responds.`，运行翻译。也可以选择本机的文字型 PDF。下载模型、打开新的在线网页或检查更新仍需要联网。

## 常用场景

| 读到哪里 | 怎么用 |
| --- | --- |
| 英文文档、GitHub 讨论 | 用 `Alt+A` 切换正文对照和原文。开启「划词即译」后，选中单词或短语看原句中的含义。需要翻译菜单时用 `Alt+W`。 |
| 本地 PDF、论文摘要 | 打开「PDF 与文本」对照阅读。可添加专业术语、标记「读不懂」的句子并回看。扫描件需要先做 OCR。 |
| 英文视频 | 在支持的视频上启用英文字幕和「双语字幕」。视频需有英文字幕或可用文字稿。 |
| 回复英文讨论 | 在输入框写中文，按 `Alt+Shift+E` 转成英文，核对后自己决定是否发送。 |

| 原文和译文 | 划词看语境 |
| --- | --- |
| ![双语对照](screenshots/01-原文与译文.png) | ![语境划词](screenshots/02-划词与语境.png) |
| **中文草稿转英文** | **首次准备模型** |
| ![草稿转英文](screenshots/03-草稿转英文.png) | ![模型准备](screenshots/04-首次准备模型.png) |

截图展示操作场景，按钮名称和布局可能随版本变化。

## 翻译与隐私

翻译推理在本机完成，待译文字无需提交给云端翻译服务。以下两项共享**默认关闭、分别同意、可随时关闭**。关闭共享也可以正常翻译。

- **使用统计**。开启后按日发送模型准备、功能使用次数和复用情况等汇总数字，不含阅读内容或网址。
- **「读不懂」片段共享**。可能包含主动标记的文字及相应原文或译文。开启后，网页标记仍需逐条预览确认，插件阅读器里的新标记可以直接发送。历史标记不补传，旧版片段授权需重新确认。

详见[公开隐私政策](https://local-bilingual-reader-privacy.pages.dev/)。请勿在公开反馈中附上私人文档、账户信息或密钥。

## 给开发者

Chrome Manifest V3 的后台负责消息调度，推理在离屏文档的独立 Worker 中运行。LiteRT Web 通过 WebGPU 加载 TranslateGemma 4B 的 int8 模型，运行库随扩展提供。模型在扩展专用的 OPFS 中保存，通过 SHA-256 校验。清除扩展数据、卸载扩展或更换 Chrome 配置后，可能需要重新准备模型。

如遇设备检查、模型加载或排版问题，欢迎在 [Issues](https://github.com/qihao-6/local-ai-translator/issues) 留下 Chrome 版本、出错步骤和可公开的最小复现示例。
