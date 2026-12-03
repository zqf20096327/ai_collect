# 纯本地离线AI双语翻译

> **真免费 · 数据不外传 · 纯本地运行（免装 Ollama）**
>
> 直接在桌面 Chrome 内通过 **WebGPU** 运行 **Google TranslateGemma 4B** 本地大模型：不买会员、不配 API Key、不限字数，待译文字不上传任何翻译服务器，就绪后断网照样翻。

[![Chrome 应用商店](https://img.shields.io/badge/Chrome_%E5%BA%94%E7%94%A8%E5%95%86%E5%BA%97-%E5%85%8D%E8%B4%B9%E5%AE%89%E8%A3%85-4285F4?logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/pbekhadgdleijipeodikedbnkkinionb?utm_source=github&utm_medium=readme&utm_campaign=launch_187)
![数据不外传](https://img.shields.io/badge/%E9%9A%90%E7%A7%81-%E6%95%B0%E6%8D%AE%E4%B8%8D%E5%A4%96%E4%BC%A0_%7C_%E6%97%A0%E9%81%A5%E6%B5%8B-193F3B)
![纯本地运行](https://img.shields.io/badge/%E6%A8%A1%E5%BC%8F-%E5%85%8D_Ollama_%E7%BA%AF%E6%9C%AC%E5%9C%B0%E7%A6%BB%E7%BA%BF-C77952)

👉 **[立即前往 Chrome 应用商店免费安装](https://chromewebstore.google.com/detail/pbekhadgdleijipeodikedbnkkinionb?utm_source=github&utm_medium=readme&utm_campaign=launch_187)**

---

## 为什么做这个插件？（核心差异只有 3 点）

市面上成熟的云端双语翻译插件功能已经很全，但总绕不开三个问题。**纯本地离线AI双语翻译** 只解决这三件最核心的事：

1. **真免费，无字数焦虑**：不用买翻译会员、不用申请和充值 API Key、没有每日额度限制。
2. **数据绝不外传**：无论是未公开论文、内部资料、私有 PDF 还是私人草稿，待译文字全程只在本机处理，绝不发往外部翻译服务器，无广告、无使用行为遥测。
3. **纯本地，且不用折腾 Ollama**：直接用 Chrome 内置 WebGPU 运行 Google TranslateGemma 4B（推理运行库全量随包），不用额外安装本地客户端或配置跨域环境变量，模型下完一次后断网也能翻。

---

## 技术实现路径（无外部进程，全浏览器端闭环）

为了在 Chrome Manifest V3 下把 4B 大模型稳定塞进浏览器并保持日常流畅，整体采用纯端侧分层架构：

- **MV3 + Offscreen Document + Dedicated Worker**：Service Worker 负责消息路由与多标签调度，真实推理运行在独立 Offscreen Document 派生的专用 Worker 中，避免阻塞网页渲染，也规避 Service Worker 空闲回收导致的模型反复冷启动。
- **MediaPipe LLM Inference（LiteRT Web）+ WebGPU**：推理引擎与 WASM 运行时全部随扩展本地打包（零远程执行代码），直接调用浏览器原生 WebGPU 驱动 **TranslateGemma 4B（int8 `.task`）** 完成端侧推理。
- **OPFS 持久化存储 + Web Locks + SHA-256 校验**：约 3.90 GB 的模型文件直接落盘在扩展专属的 **Origin Private File System（OPFS）** 中，利用 **Web Locks API** 防止多页面并发写入冲突；支持断点续传与本地文件导入，通过完整 **SHA-256** 校验后写入凭据，重启浏览器免重下、断网可直接加载。
- **划词抢占与断点续译调度**：整页翻译进行中随时划词查义，调度层会通过 `AbortController` 优雅挂起当前长段任务并保存未译分片，优先流式返回划词结果后再无缝续译正文；支持英文页提前预热模型以缩短首次划词等待。
- **场景化提示与本地组件**：按正文、原句语境划词、口语字幕、中文草稿转英文分设推理模板，按词边界动态命中注入自定义术语表并对原文特殊控制标记做转义防护；本地 PDF 文本提取基于随包 **PDF.js**，划词卡片视口避让基于 **Floating UI**。

---

## 日常高频功能，该有的全都有

不需要为了免费和隐私委屈体验，常用阅读和写作场景已一次配齐：

- **网页双语对照 & 整页切换**（支持滚动自动续翻，`Alt+A` 切原文，`Alt+W` 翻整页）
- **结合原句的语境划词**（带入所在句判断词义，如河畔语境 `bank` →「河岸」）
- **本地文字型 PDF 双栏对照** + 自定义专业术语表 +「读不懂」本地导出 JSONL
- **视频同步双语字幕**（支持英语 CC 与 YouTube 带时码文字稿）
- **输入框中文直转英文**（光标留框内按 `Alt+Shift+E`，支持一键撤销，绝不代发）

---

## 效果预览

| 双语对照阅读 | 原句语境划词查义 |
| :---: | :---: |
| ![双语对照](screenshots/01-原文与译文.png) | ![语境划词](screenshots/02-划词与语境.png) |

| 输入框中文直转英文（`Alt+Shift+E`） | 浏览器内准备 TranslateGemma 4B 模型 |
| :---: | :---: |
| ![草稿转英文](screenshots/03-草稿转英文.png) | ![模型准备](screenshots/04-首次准备模型.png) |

---

## 快速开始

1. 使用 **桌面版 Chrome 130+**（需支持 WebGPU 并开启 Chrome 图形加速），从 [Chrome 应用商店](https://chromewebstore.google.com/detail/pbekhadgdleijipeodikedbnkkinionb?utm_source=github&utm_medium=readme&utm_campaign=launch_187) 安装并固定到工具栏。
2. 点击「译」图标 →「下载 4B 模型」，同意 Gemma 使用条款后下载（首次约 3.90 GB，支持暂停续传与本地文件导入，校验 SHA-256）。
3. 模型只下一次，保存在当前 Chrome 配置中，重启浏览器可直接离线复用。

---

## 运行边界与反馈

- 仅支持桌面版 Chrome 130+ 与支持 WebGPU 的设备（配备独立显卡可获得更流畅体验）。
- PDF 目前仅支持**带文字层的 PDF**，不支持扫描件 OCR。
- 欢迎直接在 **[Issues](../../issues)** 反馈具体站点排版问题、Mac / 不同显卡实测体验或建议！

## 隐私政策

待译文本全程在本机处理，不发往外部翻译服务器；无广告、无使用分析或遥测上报（「读不懂」难点反馈默认仅保存在本机，仅在用户主动同意共享后才提交新标记的选定片段用于改进产品）。详见 [公开隐私政策](https://local-bilingual-reader-privacy.pages.dev/)。
