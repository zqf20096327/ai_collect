<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-zh-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/hero-zh-light.svg" />
  <img src="docs/assets/hero-zh-light.svg" alt="职小搭 · 网申助手 — 导入本地简历与自配模型 API，在招聘官网一键悬浮填表" width="100%" />
</picture>

<br /><br />

<p>
  <a href="https://github.com/Gongji-hub/zhixiaoda-apply/releases"><img src="https://img.shields.io/badge/version-v0.9.13-0869D8?style=flat-square&labelColor=0F172A" alt="Version v0.9.13" /></a>
  <img src="https://img.shields.io/badge/browser-Chrome%20%7C%20Edge%20120%2B-0284C7?style=flat-square&labelColor=0F172A" alt="Chrome and Edge 120+" />
  <img src="https://img.shields.io/badge/Manifest-V3-00B8AD?style=flat-square&labelColor=0F172A" alt="Manifest V3" />
  <img src="https://img.shields.io/badge/BYOK-OpenAI%20Compatible-10B981?style=flat-square&labelColor=0F172A" alt="OpenAI Compatible" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-3B82F6?style=flat-square&labelColor=0F172A" alt="Apache 2.0 License" /></a>
  <a href="https://github.com/Gongji-hub/zhixiaoda-apply/stargazers"><img src="https://img.shields.io/github/stars/Gongji-hub/zhixiaoda-apply?style=flat-square&labelColor=0F172A&color=F59E0B" alt="GitHub Stars" /></a>
</p>

<p>
  <strong>简体中文</strong> · <a href="README_EN.md">English</a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="#五大厂招聘官网真机实测">真机实测</a> ·
  <a href="#四阶段架构与核心能力">核心能力</a> ·
  <a href="#为什么选择职小搭--网申助手">对比优势</a> ·
  <a href="#界面预览">界面预览</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#数据与隐私边界">数据隐私</a>
</p>

<br />

<img src="docs/media/hero-showreel.webp" alt="职小搭网申助手 — 美团、腾讯、B站、阿里、字节跳动五大厂校招官网真机自动填表速览" width="100%" />

<sub><b>▲ 五大厂校招官网真机实录 5 连测</b> — 美团（69 项）· 腾讯（65 项）· 哔哩哔哩（64 项）· 阿里（60 项）· 字节跳动（53 项），全程本地简历 + 自配模型自动填写、传原件并核查遗漏</sub>

</div>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/divider-light.svg" />
  <img src="docs/assets/divider-light.svg" alt="" width="100%" />
</picture>

## 五大厂招聘官网真机实测

所有演示均为真实招聘官网端到端实测录屏（使用虚构测试简历 `职小搭`，已对账号区域与录屏顶部调试栏做脱敏裁剪），覆盖跨年日历、三级级联、联想搜索下拉、动态多段经历、PDF 原件上传与面板内实时补填等网申高频难点。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/portals-zh-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/portals-zh-light.svg" />
  <img src="docs/assets/portals-zh-light.svg" alt="五大厂招聘官网真机实测战绩：美团 69 项、腾讯 65 项、B站 64 项、阿里 60 项、字节跳动 53 项" width="100%" />
</picture>

<br />

| 招聘官网 | 实测岗位 | 已填 | 关键难点验证 |
| :--- | :--- | :---: | :--- |
| **美团校招** `zhaopin.meituan.com` | AI全栈工程师 | **69&nbsp;项** | 跨年日历翻页 · 多段实习展开 · PDF 自动上传 · 面板内拉取网页下拉补填 |
| **腾讯校招** `join.qq.com` | AI全栈工程师 | **65&nbsp;项** | PDF 原件自动挂载 · 三级省市级联 · 开发语言多选 · 整表核查与面板内补填 |
| **哔哩哔哩校招** `jobs.bilibili.com` | 拜年纪项目宣发实习生 | **64&nbsp;项** | 国际区号虚拟滚动 · 多段教育/实习动态块 · 页内暖橙色问答芯片交互 |
| **阿里校招** `talent.alibaba.com` | 校招通用简历 | **60&nbsp;项** | PDF 上传与解析覆盖弹窗协同 · 联想搜索院校/专业 · 未知控件视觉探索 |
| **字节跳动校招** `jobs.bytedance.com` | 算法工程师 - 抖音 | **53&nbsp;项** | 多选意向城市 · 动态新增多段经历 · 自我评价与社交账号 · 原件自动上传 |

<details open>
<summary><b>01 · 美团校招（已填 69 项）</b> — 跨年日历面板 + PDF 上传 + 面板内拉取网页下拉直接补填</summary>
<br />
<p align="center">
  <img src="docs/media/demo-meituan.webp" alt="美团校招真机自动填写 69 项演示" width="96%" />
</p>
</details>

<details>
<summary><b>02 · 腾讯校招（已填 65 项）</b> — PDF 原件自动上传 + 三级级联 + 开发语言多选 + 核查补填</summary>
<br />
<p align="center">
  <img src="docs/media/demo-tencent.webp" alt="腾讯校招真机自动填写 65 项演示" width="96%" />
</p>
</details>

<details>
<summary><b>03 · 哔哩哔哩校招（已填 64 项）</b> — 多段经历动态展开 + 页内暖橙色缺失项问答芯片</summary>
<br />
<p align="center">
  <img src="docs/media/demo-bilibili.webp" alt="哔哩哔哩校招真机自动填写 64 项演示" width="96%" />
</p>
</details>

<details>
<summary><b>04 · 阿里校招（已填 60 项）</b> — 简历解析覆盖弹窗协同 + 联想搜索专业 + 未知控件视觉探索</summary>
<br />
<p align="center">
  <img src="docs/media/demo-alibaba.webp" alt="阿里校招真机自动填写 60 项演示" width="96%" />
</p>
</details>

<details>
<summary><b>05 · 字节跳动校招（已填 53 项）</b> — 多选意向城市 + 多段项目与实习 + PDF 原件自动上传</summary>
<br />
<p align="center">
  <img src="docs/media/demo-bytedance.webp" alt="字节跳动校招真机自动填写 53 项演示" width="96%" />
</p>
</details>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/divider-light.svg" />
  <img src="docs/assets/divider-light.svg" alt="" width="100%" />
</picture>

## 四阶段架构与核心能力

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture-zh-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/architecture-zh-light.svg" />
  <img src="docs/assets/architecture-zh-light.svg" alt="职小搭网申助手四阶段页内执行架构与本地私有存储" width="100%" />
</picture>

<br />

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>页内悬浮四阶段交互</h4>
      识别招聘表单页自动浮现右下角「一键填写简历」胶囊；顶部毛玻璃悬浮卡实时呈现 <code>页面扫描 → 自动填写 → 字段核查 → 核对提交</code> 进度，支持折叠为冰蓝单行胶囊，切换标签页自动暂停。
    </td>
    <td width="50%" valign="top">
      <h4>本地简历解析与原件自动上传</h4>
      浏览器内直接解析 PDF、DOCX、TXT、Markdown（≤ 10 MB / 8 万字）；导入 PDF / DOCX 时默认保留原件，遇到简历上传区自动挂载并收起解析覆盖确认弹窗。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>复杂招聘控件适配与配方复用</h4>
      内置 Moka / 飞书 Formily / Phoenix / AntD / Element 适配，攻克跨十年日历、可搜索与虚拟下拉、级联城市及动态经历区块；未知控件受控单步视觉探索，成功后本机缓存脱敏操作配方（不存个人值）同站复用。
    </td>
    <td width="50%" valign="top">
      <h4>三层回读与独立整表核查</h4>
      <code>适配器实值回读 → 代码层格式等价 → 语义等价判定</code> 三层防假成功校验；完成后执行独立只读整表巡检，穿透屏外区域、可读 iframe 与开放 Shadow DOM，标出遗漏必填项与校验错误。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>面板内直接补填与脱敏诊断</h4>
      选填缺失项不打断，已有值替换前先确认；核查清单内可直接输入补填、拉取网页实时下拉选项、一键勾选隐私协议、定位高亮网页字段，并支持一键复制脱敏诊断轨迹提交 Issue。
    </td>
    <td width="50%" valign="top">
      <h4>BYOK · 兼容任意 OpenAI 接口</h4>
      原生接入任意支持 Tool Calling 的 OpenAI Chat Completions 接口，涵盖 DeepSeek、OpenAI、通义千问及本机 Ollama / vLLM 等，设置页内置连通性与延迟测试。
    </td>
  </tr>
</table>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/divider-light.svg" />
  <img src="docs/assets/divider-light.svg" alt="" width="100%" />
</picture>

## 为什么选择职小搭 · 网申助手

网申真正的痛点不在普通文本框，而在**跨十年日历面板、虚拟滚动下拉、多级级联城市、动态增删的经历区块**，以及“看着填进去了、点提交才报错”的假成功。

| 维度 | **职小搭 · 网申助手** | 传统规则 / 关键词插件 |
| :--- | :--- | :--- |
| **语义理解与控件适配** | 模型按简历事实填表，内置 Moka / 飞书 Formily / Phoenix / AntD / Element 适配 | 关键词映射，遇到自定义下拉和日期面板常失效 |
| **未知控件处理** | 按需截取局部画面与邻近 DOM 单步探索，成功后本机缓存配方下次复用 | 直接跳过或填错 |
| **防幻觉与核验** | 三层回读核验（实值 → 格式 → 语义等价）+ 独立只读整表遗漏巡检 | 单次写入，无回读校验 |
| **简历附件上传** | 自动挂载导入的 PDF / DOCX 原件，并处理解析覆盖弹窗 | 手动上传 |
| **交互与安全边界** | 页内悬浮卡片，缺必填项内联问答，绝不自动点击提交 | 侧栏遮挡或强行覆盖已有值 |

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/divider-light.svg" />
  <img src="docs/assets/divider-light.svg" alt="" width="100%" />
</picture>

## 界面预览

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/settings.png" width="100%" alt="简历与模型设置" />
      <br /><sub><b>简历与模型设置</b> — 拖放解析 PDF/DOCX、原件自动上传与模型连通性测试</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/floating-entry.png" width="100%" alt="表单页智能浮标" />
      <br /><sub><b>表单页智能浮标</b> — 自动识别招聘表，右下角一键启动填写或打开设置</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/qa-overlay.png" width="100%" alt="页内补充信息问答" />
      <br /><sub><b>页内问答与确认</b> — 缺失必填项内联弹出选项芯片，同步高亮目标字段</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/review-checklist.png" width="100%" alt="整表核查与面板内直接补填" />
      <br /><sub><b>整表核查与面板补填</b> — 清单内直接拉取网页下拉选项、勾选协议、定位与导出诊断</sub>
    </td>
  </tr>
</table>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/divider-light.svg" />
  <img src="docs/assets/divider-light.svg" alt="" width="100%" />
</picture>

## 快速开始

### 1. 环境准备与构建

要求 **Node.js `22.12+`**、**npm** 以及 **Chrome / Edge `120+`**。

```bash
git clone https://github.com/Gongji-hub/zhixiaoda-apply.git
cd zhixiaoda-apply
npm ci
npm run build
```

### 2. 加载到浏览器

1. 打开 `chrome://extensions`（Edge 为 `edge://extensions`），开启右上角**开发者模式**。
2. 点击**加载已解压的扩展程序**，选择构建生成的 `dist` 目录。
3. 点击浏览器工具栏扩展图标（或右键选择「选项」），打开**简历与模型设置**。

### 3. 导入简历与配置模型 API

1. **导入简历**：拖入文字版 PDF / DOCX / TXT / Markdown 或直接粘贴正文（扫描件需先 OCR）；校对后保持勾选「在招聘页自动上传原件」即可自动挂载简历附件。
2. **配置模型**：填入支持具名工具调用（Tool Calling）的 `Base URL`、`模型名称` 与 `API Key`（本机免鉴权模型可留空），点击**测试模型连接**通过后保存：

| 模型服务 | Base URL 示例 |
| :--- | :--- |
| **DeepSeek** | `https://api.deepseek.com/v1` |
| **OpenAI** | `https://api.openai.com/v1` |
| **通义千问（DashScope）** | `https://dashscope.aliyuncs.com/compatible-mode/v1` |
| **本机 Ollama / vLLM** | `http://localhost:11434/v1` 或 `http://127.0.0.1:8000/v1` |

> [!TIP]
> 特殊控件的局部视觉探索需要多模态模型能力；纯文本模型同样可以稳定完成常规招聘表单填写，遇到未知控件时会自动交由你手动确认。

3. **开始填表**：进入任意招聘申请页，点击右下角悬浮胶囊或工具栏图标即可启动；完成后按顶部核查卡补齐遗漏项并由你本人提交。

### 运行测试

```bash
npm test
```

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/divider-light.svg" />
  <img src="docs/assets/divider-light.svg" alt="" width="100%" />
</picture>

## 数据与隐私边界

> [!IMPORTANT]
> **无自建中转服务器 · 零隐私上传** — 你的简历正文、原件字节、API Key、断点进度与控件配方全部保存在浏览器私有 `chrome.storage.local`（`TRUSTED_CONTEXTS` 隔离），招聘网页脚本无权读取。

- **按需直连你指定的接口**：仅在你主动点击开始填写后，才将简历正文、页面表单观察与本轮回答发往你配置的模型地址（未知控件探索会附带局部截图）；API 地址严格限定为 `https://` 或本机 `localhost` / `127.0.0.1`。
- **人为确认红线**：账号登录、验证码、隐私条款与最终提交始终由你本人完成；设置页提供一键清除全部本地数据。

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/divider-light.svg" />
  <img src="docs/assets/divider-light.svg" alt="" width="100%" />
</picture>

## 上游致谢与开源协议

底层浏览器自动化源自 [Nanobrowser](https://github.com/nanobrowser/nanobrowser)（Apache-2.0），招聘组件适配参考 [OfferGo](https://github.com/Suara17/OfferGo-resume-filler-extension)（MIT）。完整说明见 [UPSTREAM.md](UPSTREAM.md) 与 [LICENSE](LICENSE)。

<br />

<div align="center">
  <img src="chrome-extension/public/icon-128.png" width="40" height="40" alt="职小搭 · 网申助手" />
  <br />
  <sub>Licensed under the <a href="LICENSE">Apache License 2.0</a> · Built by <a href="https://zhixiaoda.net">职小搭 (Zhixiaoda)</a></sub>
</div>
