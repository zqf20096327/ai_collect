# 随读翻译 | Local AI Translator

在 Chrome 里对照读英文网页和 PDF，划词看整句，给 YouTube 视频配上中英字幕。

**英译中在本机完成。** 免费、无广告，无需注册或 API 密钥。模型就绪后，已加载的内容可以离线翻译。

**[Chrome 商店安装](https://chromewebstore.google.com/detail/pbekhadgdleijipeodikedbnkkinionb?utm_source=github&utm_medium=readme&utm_campaign=reader_191_dev_a)** · [官网](https://suidufanyi.pages.dev/) · [隐私政策](https://local-bilingual-reader-privacy.pages.dev/) · [反馈问题](https://github.com/qihao-6/local-ai-translator/issues)

## 产品介绍（50 秒）

https://github.com/user-attachments/assets/09f51e5f-c52f-4e1a-876d-39f4ab170d7c

[下载视频（MP4，约 8.9 MB）](https://raw.githubusercontent.com/qihao-6/local-ai-translator/42a6d1dcd7a0f545f76c74cace8ff7a7ad06fd6f/media/suidu.mp4)

## 主要功能

<table>
  <tr>
    <td>
      <a href="https://raw.githubusercontent.com/qihao-6/local-ai-translator/42a6d1dcd7a0f545f76c74cace8ff7a7ad06fd6f/screenshots/pdf.png"><img src="https://raw.githubusercontent.com/qihao-6/local-ai-translator/42a6d1dcd7a0f545f76c74cace8ff7a7ad06fd6f/screenshots/pdf.png" alt="《土星环》英文原页和中文译文左右对照" align="right" width="43%"></a>
      <h3>PDF 原页对照</h3>
      <p>左侧保留英文原页和插图，右侧逐段显示中文。翻页查看图表后，在同一标签页返回，原文和设置没变就能继续翻译。</p>
      <p>Chrome 151 起可直接打开 PDF，点「翻译当前页」。也可以从「PDF 与文本」导入能选中文字的文件。</p>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://raw.githubusercontent.com/qihao-6/local-ai-translator/42a6d1dcd7a0f545f76c74cace8ff7a7ad06fd6f/screenshots/web.png"><img src="https://raw.githubusercontent.com/qihao-6/local-ai-translator/42a6d1dcd7a0f545f76c74cace8ff7a7ad06fd6f/screenshots/web.png" alt="英文网页逐段显示中文，保留代码块" align="right" width="43%"></a>
      <h3>网页双语阅读</h3>
      <p>读英文文档时，译文紧跟原段落，代码块保持原样。跳到长文中间，随读会先翻译当前位置附近的内容。</p>
      <p>按 <code>Alt+A</code> 试译下面的英文，再按一次恢复原文。</p>
      <p>The city library received 128 new books on Monday. Readers can now borrow five books at a time.</p>
    </td>
  </tr>
  <tr>
    <td>
      <a href="screenshots/selection.png"><img src="screenshots/selection.png" alt="划词卡片同时显示 board 的直译和所在句译文" align="right" width="43%"></a>
      <h3>划词看整句</h3>
      <p><em>The board approved the plan.</em></p>
      <p>试着选中 <strong>board</strong>。图中 OPUS-MT 把这个词直译为“棋盘”。再看整句“董事会批准了计划”，就知道这里该怎么理解。</p>
      <p>随读识别到原句时会自动附上整句译文。使用 4B，还可以结合原句判断词义。</p>
    </td>
  </tr>
  <tr>
    <td>
      <a href="screenshots/subtitles.png"><img src="screenshots/subtitles.png" alt="自制图书馆短课的中英文字幕" align="right" width="43%"></a>
      <h3>YouTube 双语字幕</h3>
      <p>在随读中开启「双语字幕」，再到 YouTube 点 <strong>CC</strong>，选择英文。中文译文显示在英文下方，拖动进度条或进入全屏也能继续看。</p>
      <p>三种内置翻译方式都支持字幕。视频需要已有英文字幕或带时间戳的英文文字稿，随读不直接转写音频。</p>
      <p><em>图为 4B 翻译自制英文短课的效果。</em></p>
    </td>
  </tr>
</table>

## 快速上手

1. 在电脑上用 Chrome 130 或更高版本[安装随读翻译](https://chromewebstore.google.com/detail/pbekhadgdleijipeodikedbnkkinionb?utm_source=github&utm_medium=readme&utm_campaign=reader_191_dev_a)。点工具栏的「译」，再点「选择翻译模型」。[查看界面](screenshots/models.png)
2. **先准备一种模型就够了。** 日常阅读建议先试 Chrome 本地翻译。首次下载语言包或模型需要联网。
3. 打开英文网页，点「翻译正文」。允许访问网页后，还可以使用「打开网页即译」和「划词即译」。

| 翻译方式 | 适合场景 | 设备与资源 |
| --- | --- | --- |
| Chrome 本地翻译 | 日常网页、新闻和长文 | Chrome 138+，英中语言包由浏览器管理 |
| OPUS-MT | 轻量英译中、短句和对话 | 约 120 MB，使用 CPU，无需独立显卡 |
| Translate&#8203;Gemma 4B | 结合原句查词、指定术语和英文写作 | 约 3.90 GB，需要 WebGPU 和足够的可用显存 |

## 隐私与使用限制

- 翻译在本机完成。即使翻译失败，扩展也不会把待译内容交给在线翻译服务。访问新网页、下载模型和播放在线视频仍需联网。
- 收藏与校订保存在本机。网页自身的脚本可能读取显示在页面上的译文。共享使用统计默认关闭，主动同意后，商店版从次日起仅发送每日汇总，不含网址、原文、译文和收藏内容。可随时关闭。[隐私政策](https://local-bilingual-reader-privacy.pages.dev/)
- 复杂排版可能出现错栏或漏段。阅读论文和技术资料时，请对照原文核对数字、单位、术语和否定词。

## 技术实现

随读翻译基于 Chrome Manifest V3。内容脚本提取正文并跳过代码块和编辑区。翻译完成后，扩展核对原文是否仍在页面上，再插入译文。

<table>
  <thead><tr><th width="112">模块</th><th>实现方式</th></tr></thead>
  <tbody>
    <tr><td>任务调度</td><td>Service Worker 协调请求，离屏文档与 Web Workers 管理模型执行、取消和资源释放</td></tr>
    <tr><td>本地推理</td><td>Chrome Translator API、ONNX Runtime Web、MediaPipe LLM Inference 和 Wllama</td></tr>
    <tr><td>PDF 阅读</td><td>MIME Handler 处理独立打开的 PDF，PDF.js 渲染原页并提取文字位置</td></tr>
    <tr><td>本机存储</td><td>OPFS 保存模型文件，IndexedDB 和 Chrome Storage 保存收藏、校订和设置。内置语言包由 Chrome 管理</td></tr>
  </tbody>
</table>

## 版本记录

**2.2.0 · 2026 年 12 月 28 日**　PDF 支持原页逐段翻译和停止后继续，网页划词自动附上可识别的整句译文，三种内置翻译方式均支持 YouTube 双语字幕。

- **2.1.0**　长文跳读优先翻译当前阅读位置，改进学术网页和长文正文识别，支持单独重试未完成的段落。
- **2.0.0**　更名为随读翻译，加入 Chrome 本地翻译、OPUS-MT、自备 GGUF 模型和网站偏好设置。

## 问题反馈

本仓库提供使用说明、示例和反馈入口，不包含扩展源代码。

遇到问题，请在 [GitHub Issues](https://github.com/qihao-6/local-ai-translator/issues) 留下 Chrome 版本、扩展版本、所选模型和复现步骤。PDF 问题请注明打开方式与页码，字幕问题请注明字幕类型与时间点。请隐去私人网址、文档、账号和密钥。
