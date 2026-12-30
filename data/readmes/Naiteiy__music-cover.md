<div align="center">
  <img src="build/icon.png" width="120" alt="MusicCover Studio 图标">
  <h1>MusicCover Studio</h1>
  <p><strong>本地 AI 翻唱工作台 · 分离、换声、混音、导出，全程在本机完成</strong></p>
  <p>
    <a href="https://github.com/Naiteiy/music-cover/releases/latest"><img src="https://img.shields.io/github/v/release/Naiteiy/music-cover?style=for-the-badge&label=release&color=4da3ff" alt="最新 Release"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2ea44f?style=for-the-badge" alt="MIT License"></a>
    <a href="https://github.com/Naiteiy/music-cover/releases/latest"><img src="https://img.shields.io/badge/platform-macOS%20%7C%20Windows-1f6feb?style=for-the-badge&logo=apple&logoColor=white" alt="平台：macOS / Windows"></a>
    <a href="package.json"><img src="https://img.shields.io/badge/desktop-Electron%20%2B%20Vue-41B883?style=for-the-badge&logo=electron&logoColor=white" alt="Electron + Vue"></a>
    <a href="backend/"><img src="https://img.shields.io/badge/AI-RVC%20%2B%20UVR-FF6F00?style=for-the-badge&logo=python&logoColor=white" alt="RVC + UVR"></a>
  </p>
  <p>
    <strong>简体中文</strong> ·
    <a href="README.en.md">English</a>
  </p>
</div>

---

**官网（GitHub Pages）**：<https://naiteiy.github.io/music-cover> —— 产品介绍、完整功能、界面预览与最新版下载，都在官网。

**MusicCover Studio** 是一个本地优先的 AI 翻唱桌面应用：上传一首歌，完成人声/伴奏分离、去混响降噪、RVC 换声（或训练自己的音色）、10 段 EQ 混音，最后导出 WAV / MP3。从导入到导出都在你的电脑上完成，**音频不上传云端**。

当前版本 **v0.2.7（2026-12-30）**：修复 macOS 下载后「已损坏，无法移到废纸篓」——完整 **ad-hoc 深度签名** + 首次放行指引（系统设置 → 隐私与安全性 → 仍要打开 / DMG 内 `Open MusicCover Studio.command` / `FIRST LAUNCH.txt` / `xattr` 备选）+ 首启不写 `__pycache__`（保持封签有效）；**无 UI 功能变化**（英文界面与 41 张截图沿用 v0.2.6）。macOS 12+（Apple Silicon 已实机验证）与 Windows 10/11 x64（CI 构建）可用。

## 快速入口

| 用途 | 链接 |
| --- | --- |
| 官网（GitHub Pages） | <https://naiteiy.github.io/music-cover/> |
| 下载最新版（v0.2.7）· 更新日志 / 校验值 | <https://github.com/Naiteiy/music-cover/releases/tag/v0.2.7> · [RELEASE_NOTES_v0.2.7.md](docs/RELEASE_NOTES_v0.2.7.md) |
| 新手教程 · 安装与排错 | [docs/QUICKSTART.md](docs/QUICKSTART.md) · [docs/INSTALL.md](docs/INSTALL.md) |
| 界面截图（41 张） | [docs/screenshots/](docs/screenshots/) |
| 产品规格与验收 | [docs/PRODUCT.md](docs/PRODUCT.md) · [docs/ACCEPTANCE.md](docs/ACCEPTANCE.md) |
| 问题反馈 | [GitHub Issues](https://github.com/Naiteiy/music-cover/issues) |

## 能做什么

项目线（完整做一首歌，持久保存）：**新建项目 → 分离 → 音色 → 混音 → 导出**；工具线（临时用一下，不建项目）：**分离台 / 音色转换 / 人声训练 / 混音台**。

- **原唱导入**：网易云 `.ncm`（自动解密）、mp3/wav/flac/m4a/aac/ogg、mp4/mkv/mov（自动提取音轨）；导入时默认读取歌曲**内嵌**专辑封面（仅内嵌、不联网；取不到不显示）。
- **分离与清洗**：UVR 人声/伴奏分离（HQ3 / Kim / Karaoke 可选）→ 去混响 → 降噪；可选多人声分轨（对唱/合唱）。
- **RVC 换声**：选模型与保存点、试听、批量转换；可调变调、`rmvpe/fcpe`、`index_rate`、`protect`；支持**导入自己的 RVC 模型**与**人声训练**。
- **“假/闷”优化**：去电音（S/SH 修复）、清晰人声 `de_muffle`（去闷/提亮）、「自然（少电音）/清晰（去闷）」预设；混音台有 **10 段图示均衡器**、**透亮度**、**干湿度**。均为确定性 DSP，不是 AI 音质修复（见 [docs/DE_FAKE.md](docs/DE_FAKE.md)）。
- **Logic 风格混音台**：每轨一行横向轨道；左侧 4 行（head / meta / 响度 / 操作行 `特效`+`EQ`+`重置`）；顶部 Master 主音量；波形可按住拖动；导出 WAV / MP3。左列 192@1280 / 197@1440，波形 786/941；响度/主音量 **-24…+24 dB、默认 0 dB 居中**。
- **清爽布局与本地优先**：项目页可点击阶段进度、子页签、固定底栏（68px 单行、主按钮 42px）、等高卡片，1440/1280 无横向滚动；无账号、无云上传、无遥测，环境与模型就绪后可离线使用。

## 主要界面

> 点击缩略图查看大图；全部 **41 张**真实 Electron 截图（v0.2.6：新增 36–41 语言切换 / 英文界面；v0.2.5：33–35 封面 / 左列 / 音量居中）见 [docs/screenshots/](docs/screenshots/)。

<table>
  <tr>
    <td align="center"><a href="docs/screenshots/01-home.png"><img src="docs/screenshots/01-home.png" width="200" alt="首页"></a><br><sub>首页</sub></td>
    <td align="center"><a href="docs/screenshots/02-projects.png"><img src="docs/screenshots/02-projects.png" width="200" alt="项目列表"></a><br><sub>项目列表</sub></td>
    <td align="center"><a href="docs/screenshots/03-new-project.png"><img src="docs/screenshots/03-new-project.png" width="200" alt="新建项目"></a><br><sub>新建项目</sub></td>
    <td align="center"><a href="docs/screenshots/04-project-separate.png"><img src="docs/screenshots/04-project-separate.png" width="200" alt="项目 · 分离"></a><br><sub>项目 · 分离</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="docs/screenshots/05-project-voice.png"><img src="docs/screenshots/05-project-voice.png" width="200" alt="项目 · 音色（RVC 换声）"></a><br><sub>项目 · 音色（RVC 换声）</sub></td>
    <td align="center"><a href="docs/screenshots/28-mixer-master-eq.png"><img src="docs/screenshots/28-mixer-master-eq.png" width="200" alt="项目 · 混音台 + 10 段 EQ"></a><br><sub>项目 · 混音台 + 10 段 EQ</sub></td>
    <td align="center"><a href="docs/screenshots/07-tool-separate.png"><img src="docs/screenshots/07-tool-separate.png" width="200" alt="工具 · 分离台"></a><br><sub>工具 · 分离台</sub></td>
    <td align="center"><a href="docs/screenshots/29-tool-voice-demuffle.png"><img src="docs/screenshots/29-tool-voice-demuffle.png" width="200" alt="工具 · 音色转换（清晰人声）"></a><br><sub>工具 · 音色转换（清晰人声）</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="docs/screenshots/09-tool-train.png"><img src="docs/screenshots/09-tool-train.png" width="200" alt="工具 · 人声训练"></a><br><sub>工具 · 人声训练</sub></td>
    <td align="center"><a href="docs/screenshots/10-tool-mixer.png"><img src="docs/screenshots/10-tool-mixer.png" width="200" alt="工具 · 混音台"></a><br><sub>工具 · 混音台</sub></td>
    <td align="center"><a href="docs/screenshots/11-settings.png"><img src="docs/screenshots/11-settings.png" width="200" alt="设置"></a><br><sub>设置</sub></td>
    <td align="center"><a href="docs/screenshots/31-settings-warning-download.png"><img src="docs/screenshots/31-settings-warning-download.png" width="200" alt="设置 · 缺失依赖一键下载"></a><br><sub>设置 · 缺失依赖一键下载</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="docs/screenshots/06-project-mixer.png"><img src="docs/screenshots/06-project-mixer.png" width="200" alt="项目 · 混音（4 行左列 + 封面）"></a><br><sub>项目 · 混音（4 行左列 + 封面）</sub></td>
    <td align="center"><a href="docs/screenshots/33-project-cover.png"><img src="docs/screenshots/33-project-cover.png" width="200" alt="项目头部 · 内嵌专辑封面"></a><br><sub>项目头部 · 内嵌专辑封面</sub></td>
    <td align="center"><a href="docs/screenshots/34-mixer-left-spacious.png"><img src="docs/screenshots/34-mixer-left-spacious.png" width="200" alt="混音台 · 4 行左列（更窄）"></a><br><sub>混音台 · 4 行左列（更窄）</sub></td>
    <td align="center"><a href="docs/screenshots/35-mixer-volume-center.png"><img src="docs/screenshots/35-mixer-volume-center.png" width="200" alt="混音台 · 音量 ±24 dB / 0 dB 居中"></a><br><sub>混音台 · 音量 ±24 dB / 0 dB 居中</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="docs/screenshots/36-settings-language.png"><img src="docs/screenshots/36-settings-language.png" width="200" alt="设置 · 界面语言"></a><br><sub>设置 · 界面语言</sub></td>
    <td align="center"><a href="docs/screenshots/38-home-en.png"><img src="docs/screenshots/38-home-en.png" width="200" alt="首页（English）"></a><br><sub>首页（English）</sub></td>
    <td align="center"><a href="docs/screenshots/39-project-en.png"><img src="docs/screenshots/39-project-en.png" width="200" alt="项目 · 分离（English）"></a><br><sub>项目 · 分离（English）</sub></td>
    <td align="center"><a href="docs/screenshots/40-mixer-en.png"><img src="docs/screenshots/40-mixer-en.png" width="200" alt="混音台（English）"></a><br><sub>混音台（English）</sub></td>
  </tr>
</table>

## 下载与安装

到 **[Releases v0.2.7](https://github.com/Naiteiy/music-cover/releases/tag/v0.2.7)** 下载（2026-12-30 发布）：

| 平台 | 推荐下载 | 说明 |
|---|---|---|
| macOS Apple Silicon | `MusicCover.Studio-0.2.7-arm64.dmg` | 已实机验证；免安装版用 `…-arm64.zip` |
| macOS Intel | `MusicCover.Studio-0.2.7-x64.dmg` | CI 构建，未实机验证 |
| Windows 10/11 x64 | `MusicCover.Studio-0.2.7-x64-setup.exe` | CI 构建，未实机验证；免安装版用 `…-x64-win.zip` |

1. 下载 DMG 打开 → 把 **MusicCover Studio** 拖入「应用程序」。DMG 内附 **`FIRST LAUNCH.txt`**（首次打开说明）与 **`Open MusicCover Studio.command`**（首次打开脚本）。**当前构建为 ad-hoc 本地签名、未做 Apple 公证**（未签名/未公证；无 Developer ID）。
2. **首次打开**：v0.2.7 起不再提示「已损坏」。若提示「无法验证开发者 / Apple 无法验证」→ **系统设置 → 隐私与安全性 → 仍要打开**（确认一次即可）；或双击 DMG 内 **`Open MusicCover Studio.command`**（自动安装/升级到 v0.2.7、清除 quarantine 并打开；旧版运行中会提示先退出，数据保留；若脚本被拦截 → 右键 → 打开）；终端备选 `xattr -dr com.apple.quarantine "/Applications/MusicCover Studio.app"`。
3. 首次启动按引导**安装运行环境**（约 10–40 分钟；**v0.2.3 起会同时自动下载缺失模型**约 1.5 GB）。若模型未下完：设置页「检测到 N 项需要处理」→ 点 **「一键下载缺失依赖」** 或重跑「安装 / 修复运行环境」（详见 [QUICKSTART](docs/QUICKSTART.md) / [INSTALL](docs/INSTALL.md)，含国内镜像）。
4. 环境与模型就绪后可**离线使用**；项目、模型与导出文件默认保存在 `~/Library/Application Support/MusicCover Studio/`。

<details>
<summary>SHA-256 校验值（v0.2.7 · 6 个 CI 附件；与 Release 页一致）</summary>

| 附件 | bytes | SHA-256 |
|---|---|---|
| `MusicCover.Studio-0.2.7-arm64.dmg` | 131,963,222 | `28bfc763833781f4c62c6fd516e4ce2b3cce294895172f8d9f6bf9882a3b0d59` |
| `MusicCover.Studio-0.2.7-arm64.zip` | 117,936,312 | `c706c5ec8807a222cae452c3e7e737f012b2b2f22f1be76f392348c4d3a700c4` |
| `MusicCover.Studio-0.2.7-x64.dmg` | 139,279,094 | `d1cfc72aacba68bec7cd85568d6180872c54e61c9f12df07f53d0adfcc51581f` |
| `MusicCover.Studio-0.2.7-x64.zip` | 123,861,625 | `2e67c98932fb4603dd8beea0745a0a0bfd615536308f9e3b59c9965074a7601a` |
| `MusicCover.Studio-0.2.7-x64-setup.exe` | 121,998,608 | `46f53e728956c16b560c80ba866b25e0d8d8722eebf142212292d137f10f11ca` |
| `MusicCover.Studio-0.2.7-x64-win.zip` | 154,081,886 | `a04a68c46e0c23c38cc645a3d9b5f999db6978b5870ab8e264c2772c7e7e8328` |

macOS：`shasum -a 256 <file>`；Windows：`Get-FileHash <file> -Algorithm SHA256`。**更新日志 / 完整发布说明见 [RELEASE_NOTES_v0.2.7.md](docs/RELEASE_NOTES_v0.2.7.md)**。

</details>

### 从源码运行 / 自己打包

需要 Node.js ≥ 22.12、npm、bun 1.4.2、git（建议安装 ffmpeg）；详见 [INSTALL.md](docs/INSTALL.md)。

```bash
npm install && npm run install:web     # 安装依赖
npm run build:web && npm run electron:dev   # 开发运行
npm run dist:mac                       # 打包 macOS（输出 release/）
npm run dist:win                       # 打包 Windows（需在 Windows 或 CI）
```

## v0.2.7 更新（2026-12-30）

- **修复 macOS「已损坏，无法移到废纸篓」**：外层 `.app` 现做完整 **ad-hoc 深度签名**（`codesign --verify --deep --strict` 通过；`Identifier=com.naiteiy.musiccover`、`Signature=adhoc`、Sealed Resources）；Gatekeeper 不再误报损坏，改为标准「无法验证开发者 / Apple 无法验证」提示；子进程设 `PYTHONDONTWRITEBYTECODE=1`，首启后不在 app 内写 `__pycache__`，保持封签有效。
- **首次放行**：**系统设置 → 隐私与安全性 → 仍要打开**（一次即可，无需关闭 Gatekeeper）；DMG 内置 **`Open MusicCover Studio.command`**（复制到 Applications、清除 quarantine、打开；被拦截可右键打开）与 **`FIRST LAUNCH.txt`**（中英步骤，含「已损坏」排查与 v0.2.6 说明）；终端备选 `xattr -dr com.apple.quarantine "/Applications/MusicCover Studio.app"`。系统设置显示「已阻止 MusicCover Studio.app 以保护 Mac」+「仍要打开」。
- **仍为 ad-hoc 本地签名、未做 Developer ID / 公证**：首次需用户放行一次，**不是静默安装**；后续配置 `CSC_LINK`/`CSC_NAME` 后构建自动改用正式 Developer ID 签名并可在未来接 notarize（构建流程已预留）。
- **无 UI 功能变化**：界面/英文选项/混音/封面/导出等与 v0.2.6 一致；**41 张截图沿用**（`12-setup-firstrun` 随 0.2.7 包重拍）；CI 增加签名与 DMG 辅助文件校验；完整更新日志见 **[RELEASE_NOTES_v0.2.7.md](docs/RELEASE_NOTES_v0.2.7.md)**。

**更早版本**：**v0.2.6（2026-12-30 发布；应用页面英文选项——设置 → 界面语言 English/简体中文、切换保存+刷新+重启保持、全站英文含后端可见消息、双语 README、41 图）**——**v0.2.6 及更早外层 `.app` 未完整签名，下载后可能提示「已损坏」：先 `xattr -dr com.apple.quarantine "/Applications/MusicCover Studio.app"` 或直接升级 v0.2.7**；v0.2.5（专辑封面、项目页按钮、混音台左列 192/197、±24 dB 0 dB 居中、削波提示）；v0.2.3（10 段 EQ、进度合并、Master 置顶、issue #1 修复）；v0.2.2（波形拖动、透亮度/干湿度、68px 底栏、横向轨道行）；v0.2.1（去电音、新名与图标）。见 [v0.2.6](docs/RELEASE_NOTES_v0.2.6.md) / [v0.2.5](docs/RELEASE_NOTES_v0.2.5.md) / [v0.2.3](docs/RELEASE_NOTES_v0.2.3.md) / [v0.2.2](docs/RELEASE_NOTES_v0.2.2.md) / [v0.2.1](docs/RELEASE_NOTES_v0.2.1.md)。

## 已知限制

- **平台/签名**：macOS arm64 已实机验证；Windows、Linux、Intel Mac 与空机器完整联网首装未实机验证；**ad-hoc 本地签名、未做 Apple Developer ID 签名/公证**；`≤1120` / `≤900` 视口仅 mock 覆盖。
- **首次打开（v0.2.7）**：发布构件（DMG/zip 内 app，运行前）`codesign --verify --deep --strict` 通过；`electron/main.js` 已设 `PYTHONDONTWRITEBYTECODE=1` 避免首启写 `__pycache__` 破坏封签；ad-hoc 深度签名 ≠ Apple 公证；首次打开需 **系统设置 → 隐私与安全性 → 仍要打开** 或 DMG 内脚本 / `xattr` 放行一次，**不是静默安装**；若仍提示「已损坏」多为下载不完整，请核对 SHA-256 重下；v0.2.6 及更早未完整签名（`xattr` 或升级 v0.2.7）；未来可接 Developer ID + notarize（当前无证书/secrets）。
- **专辑封面**：仅读取歌曲文件**内嵌**封面；不联网抓取/不补图；取不到、损坏、超过约 8MB 或格式不支持（如 Ogg/WAV 无内嵌）→ 不显示；项目列表卡片不显示；旧项目不显示。
- **音量滑块 ±24**：+24 dB 对正常电平素材会硬削波失真（后端硬限幅 ±1 + 日志告警，无自动归一化；结果无 `peak`/`clipped` 字段），建议留余量；旧项目低于 -24 dB 的增益按 -24 处理。
- **音质后处理不是“AI 修复”**：去电音、`de_muffle`、10 段 EQ、透亮度、干湿度均为确定性 DSP，不修跑调/咬字/情感；模型与训练素材仍是第一因素；效果主观、未做盲听。
- **界面语言**：默认简体中文；English 覆盖应用页面与后端可见消息。保留中文/原样：① 原始 `job.log` 长日志与 setup 脚本输出/tail；② 复合错误外层已译、内层罕见未覆盖错误可能留中文；③ 极少数低频内部错误回退中文；④ 用户数据（项目名/曲名/文件名/模型名/路径/自定义标签）；⑤ macOS 原生应用菜单（本次范围=应用页面；系统对话框/文件选择器按系统语言）。英文长文案使部分区域高度略增（EQ 浮层 880×406 vs 中文 389；行高/按钮 26 不变）；英文混音台 `FX` 59 / `Reset` 48 略宽；192/197 左列内长标签省略（`title`/`aria` 全称、Master 摘要完整）；仍适配 1280/1440；切换语言会保存并刷新界面。
- **下载与重任务**：模型下载依赖网络与第三方镜像（hf-mirror / ModelScope / HuggingFace），失败不破坏运行环境、可重试/续传；同一时间建议只跑一个分离/转换/训练任务，多人声/对唱为实验性。

## 文档

| 文档 | 内容 |
| --- | --- |
| [README.en.md](README.en.md) · [docs/I18N.md](docs/I18N.md) | English overview（英文简介）；v0.2.6 界面英文约定/术语表/范围与限制 |
| [QUICKSTART.md](docs/QUICKSTART.md) | 新手教程：安装、各页面操作、常见问题 FAQ |
| [INSTALL.md](docs/INSTALL.md) | 安装/排错、模型下载与国内镜像、FAQ |
| [RELEASE_NOTES_v0.2.7.md](docs/RELEASE_NOTES_v0.2.7.md) · [v0.2.6](docs/RELEASE_NOTES_v0.2.6.md) · [v0.2.5](docs/RELEASE_NOTES_v0.2.5.md) | v0.2.7（当前已发布，2026-12-30）：macOS 签名/首次打开修复更新日志、下载校验（CI 6 附件）、CI 与已知限制；v0.2.6（历史，2026-12-30 发布）：界面英文选项更新日志；v0.2.5（历史）：历史校验 |
| [PRODUCT.md](docs/PRODUCT.md) · [ACCEPTANCE.md](docs/ACCEPTANCE.md) | 产品规格与完整功能说明；验收清单与发布验收 |
| [DE_FAKE.md](docs/DE_FAKE.md) · [MIXER_DSP.md](docs/MIXER_DSP.md) | “假/闷”成因与优化；透亮度/干湿度/10 段 EQ 与 ±24 dB 增益链路 |
| [QA_REPORT.md](docs/QA_REPORT.md) · [REVIEW.md](docs/REVIEW.md) | 测试证据（v0.2.7 发布验收 §0.3k 定稿 379,310B/21:41:15：1444/1444、0 failed、41 图、quality 37/41；本地候选 §0.3j 定稿 361,351B/21:17:14：1433/1433；v0.2.6 发布验收 §0.3i 定稿 344,722B/16:51:54：1352/1352；v0.2.5 §0.3g）与评审（第十三部分：本地候选 2026-12-30 21:18 + 2026-12-30 21:40 发布通过（签署二）；第十二部分 v0.2.6 发布通过；第十一部分） |
| [ELECTRON.md](docs/ELECTRON.md) · [UI_NOTES.md](docs/UI_NOTES.md) · [COVER_IMPL.md](docs/COVER_IMPL.md) | Electron 架构与打包、界面实现备注、专辑封面技术记录 |
| [RELEASE_NOTES_v0.2.3.md](docs/RELEASE_NOTES_v0.2.3.md) · [ISSUE1_FIX.md](docs/ISSUE1_FIX.md) | v0.2.3 历史发布说明；Issue #1 技术修复记录 |
| [docs/screenshots/](docs/screenshots/) | 41 张真实 Electron 截图（v0.2.7：`12-setup-firstrun` 随 0.2.7 包重拍，其余沿用 v0.2.6） |

## 许可与致谢

[MIT License](LICENSE)；第三方组件与内嵌代码声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。特别感谢 Applio、audio-separator / UVR、sherpa-onnx、ncmdump、Electron、Vue、Vite 与 RVC_natural 等开源项目。

仅用于处理你合法拥有或已获授权的音频与声音。问题与建议欢迎提 [Issue](https://github.com/Naiteiy/music-cover/issues)。
