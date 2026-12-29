# MusicCover Studio

**本地 AI 翻唱工作台**：上传一首歌，完成人声/伴奏分离、去混响降噪，用 RVC 换成你的音色，再到 Logic 风格混音台对轨、导出。全程本机运行，**音频不上传云端**。

> macOS 12+（Apple Silicon 已实机验证）· Windows 10/11 / Intel Mac 提供 CI 构建（未实机验证）· 当前版本 **v0.2.3（2026-12-29 发布）** · [MIT License](LICENSE)
>
> **[下载 v0.2.3](https://github.com/Naiteiy/music-cover/releases/tag/v0.2.3)** · [新手教程](docs/QUICKSTART.md) · [安装与排错](docs/INSTALL.md) · [完整文档](#文档)

## 能做什么

把「`.ncm` 解密 → UVR 分离 → 去混响/降噪 → 多人声分轨 → RVC 换声/训练 → 混音导出」收进一个桌面应用，分成两条主线：

```
项目线（完整做一首歌，持久保存）：新建项目 → 分离 → 音色 → 混音 → 导出
工具线（临时用一下，不建项目）：分离台 / 音色转换 / 人声训练 / 混音台
```

- **原唱导入**：网易云 `.ncm`（自动解密）、mp3/wav/flac/m4a/aac/ogg、mp4/mkv/mov（自动提取音轨）。
- **分离与清洗**：UVR 人声/伴奏分离（HQ3 / Kim / Karaoke 可选）→ 去混响 → 降噪；可选多人声分轨（对唱/合唱）。
- **RVC 换声**：选模型与保存点、试听、批量转换；可调变调、`rmvpe/fcpe`、`index_rate`、`protect`；支持**导入自己的 RVC 模型**与**人声训练**。
- **“假/闷”优化**：去电音（S/SH 修复）、清晰人声 `de_muffle`（去闷/提亮）、「自然（少电音）/清晰（去闷）」预设；混音台有 **10 段图示均衡器**、**透亮度**、**干湿度**。均为确定性 DSP，不是 AI 音质修复（见 [docs/DE_FAKE.md](docs/DE_FAKE.md)）。
- **Logic 风格混音台**：每轨一行横向轨道；左侧响度滑块 + **EQ 按钮（10 段 EQ 浮层面板）** + 特效（声像/透亮度/干湿度）；顶部 Master 主音量；波形可按住拖动；导出 WAV / MP3。
- **清爽布局**：项目页一条可点击阶段进度、子页签、固定底栏（68px 单行摘要、主按钮 42px）、等高卡片，1440 与 1280 均无横向滚动。
- **本地优先**：无账号、无云上传、无遥测；运行环境和模型装好后可离线使用。

## 主要界面

> 点击缩略图查看大图；全部 32 张真实 Electron 截图见 [docs/screenshots/](docs/screenshots/)。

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
</table>

## 下载与安装

到 **[Releases v0.2.3](https://github.com/Naiteiy/music-cover/releases/tag/v0.2.3)** 下载（2026-12-29 发布）：

| 平台 | 推荐下载 | 说明 |
|---|---|---|
| macOS Apple Silicon | `MusicCover.Studio-0.2.3-arm64.dmg` | 已实机验证；免安装版用 `…-arm64.zip` |
| macOS Intel | `MusicCover.Studio-0.2.3-x64.dmg` | CI 构建，未实机验证 |
| Windows 10/11 x64 | `MusicCover.Studio-0.2.3-x64-setup.exe` | CI 构建，未实机验证；免安装版用 `…-x64-win.zip` |

1. 下载后打开；当前构建**未签名/未公证**，首次需在「应用程序」里**右键 → 打开**（或 系统设置 → 隐私与安全性 → 仍要打开）。
2. 首次启动按引导**安装运行环境**（约 10–40 分钟）。**v0.2.3 起会同时自动下载缺失模型**（约 1.5 GB；RVC 预训练约 780 MB），首次耗时较长。
3. 若网络原因导致模型未下完：设置页会出现「检测到 N 项需要处理」，点提示框内 **「一键下载缺失依赖」** 或「缺失依赖」区的按钮重试即可；也可重新运行「安装 / 修复运行环境」。详见 [QUICKSTART](docs/QUICKSTART.md) 与 [INSTALL](docs/INSTALL.md)（含国内镜像说明）。
4. 环境与模型就绪后可**离线使用**；项目、模型与导出文件默认保存在 `~/Library/Application Support/MusicCover Studio/`。

<details>
<summary>SHA-256 校验值（6 个 CI 附件；与 Release 页一致）</summary>

| 附件 | bytes | SHA-256 |
|---|---|---|
| `MusicCover.Studio-0.2.3-arm64.dmg` | 131,819,071 | `e841ff371474d1008aba2aed08301fa9f9505d6c6021407b16e42c3b39326d1f` |
| `MusicCover.Studio-0.2.3-arm64.zip` | 117,807,539 | `dad76dd705b57c895a5a58b7ac2fad798851b14d48a4d2abda30789251aabc9d` |
| `MusicCover.Studio-0.2.3-x64.dmg` | 137,322,093 | `49901eb66919f1e3eead916225cbe09335ee750326fa765a6c3f068a078210c9` |
| `MusicCover.Studio-0.2.3-x64.zip` | 121,959,642 | `03b2507e3cb0dc45fb2595d32d6031613a473f6139df844babeaf40f561b0039` |
| `MusicCover.Studio-0.2.3-x64-setup.exe` | 121,928,049 | `043bd2f5207c7722d56ed09ac3f55423f22097d6700e79034c70c7cf873bb5e3` |
| `MusicCover.Studio-0.2.3-x64-win.zip` | 153,975,446 | `75ed8ffa8a5fc00f95cc0a3a4b86b7074b18de466a9d760de7d5b174ad1794ff` |

macOS：`shasum -a 256 <file>`；Windows：`Get-FileHash <file> -Algorithm SHA256`。完整发布说明见 [RELEASE_NOTES_v0.2.3.md](docs/RELEASE_NOTES_v0.2.3.md)。

</details>

### 从源码运行 / 自己打包

需要 Node.js ≥ 22.12、npm、bun 1.4.2、git（建议安装 ffmpeg）；详见 [INSTALL.md](docs/INSTALL.md)。

```bash
npm install && npm run install:web     # 安装依赖
npm run build:web && npm run electron:dev   # 开发运行
npm run dist:mac                       # 打包 macOS（输出 release/）
npm run dist:win                       # 打包 Windows（需在 Windows 或 CI）
```

## v0.2.3 亮点（2026-12-29）

- **项目进度合并**：删除下方重复三卡，顶部进度条升级为可点击阶段导航（导入 → 分离 → 音色 → 混音），保留连线、状态与计数。
- **Master 置顶**：混音台主音量条移到轨道列表顶部，底部不再重复。
- **10 段图示均衡器**：每轨「EQ」按钮 → 10 段面板（32/64/125/250/500/1k/2k/4k/8k/16k Hz，±12 dB 步 0.5）；自带「清晰去闷」预设与「重置 EQ」；「特效」只留声像/透亮度/干湿度。
- **清晰人声 `de_muffle`**：转换默认开启、可关 A/B；新增「清晰（去闷）」预设，保留「自然（少电音）」（两预设 `protect 0.33`，官方语义 0.5 = 关闭保护）。
- **底栏精简**：各页摘要收敛为 ≤3 个关键项；底栏仍 68px 单行、主按钮 42px、次按钮 36px。
- **修复安装后 RVC 预训练资源缺失**：安装运行环境现在自动下载缺失模型（失败不致命，可重试）；RVC 预训练加入国内 ModelScope 镜像、重试与断点续传；设置页提示框内可直接「一键下载缺失依赖」。

更早版本：v0.2.2 加入波形拖动、透亮度/干湿度、子页签 + 68px 底栏 + 等高卡片与横向轨道行；v0.2.1 加入去电音、MusicCover Studio 应用名与新图标。见 [RELEASE_NOTES_v0.2.3.md](docs/RELEASE_NOTES_v0.2.3.md) / [v0.2.2](docs/RELEASE_NOTES_v0.2.2.md) / [v0.2.1](docs/RELEASE_NOTES_v0.2.1.md)。

## 已知限制

- **平台**：macOS arm64 已实机验证；Windows、Linux、Intel Mac 与空机器完整联网首装未实机验证；安装包未签名/未公证。
- **音质后处理不是“AI 修复”**：去电音、`de_muffle`、10 段 EQ、透亮度、干湿度均为确定性 DSP，不修跑调/咬字/情感，不改变音色身份；模型与训练素材仍是第一因素；效果主观、未做盲听。
- **模型下载依赖网络与第三方镜像**（hf-mirror / ModelScope / HuggingFace）；失败不会破坏运行环境，可重试或断点续传；fcpe 国内镜像为兼容回退，contentvec 镜像输出等价但字节不同；`swift.onnx` 可选且本应用未使用。旧版 v0.2.2 安装不含模型，请升级或手动一键下载。
- **重任务**：同一时间只建议跑一个分离/转换/训练任务。
- **多人声/对唱**：实验性，重叠与和声可能漏检。
- 完整风险与未验证项见 [QA_REPORT.md](docs/QA_REPORT.md)、[REVIEW.md](docs/REVIEW.md) 与 [ACCEPTANCE.md](docs/ACCEPTANCE.md)。

## 文档

| 文档 | 内容 |
|---|---|
| [QUICKSTART.md](docs/QUICKSTART.md) | 新手教程：安装、各页面操作、常见问题 FAQ |
| [INSTALL.md](docs/INSTALL.md) | 安装/排错、模型下载与国内镜像、国内网络、FAQ |
| [PRODUCT.md](docs/PRODUCT.md) | 产品规格与完整功能说明 |
| [ACCEPTANCE.md](docs/ACCEPTANCE.md) | 验收清单与发布验收 |
| [DE_FAKE.md](docs/DE_FAKE.md) | AI 翻唱“假/闷”感成因与优化选项（电音、闷、齿音、气息、动态等） |
| [DE_ELECTRIC.md](docs/DE_ELECTRIC.md) | 去电音（S/SH 修复）说明 |
| [MIXER_DSP.md](docs/MIXER_DSP.md) | 透亮度 / 干湿度 / 10 段 EQ 的 DSP 配方与验证 |
| [RELEASE_NOTES_v0.2.3.md](docs/RELEASE_NOTES_v0.2.3.md) | v0.2.3 发布说明、下载校验、CI 与已知限制 |
| [QA_REPORT.md](docs/QA_REPORT.md) · [REVIEW.md](docs/REVIEW.md) | 测试证据与开发经理评审（含发布记录） |
| [ELECTRON.md](docs/ELECTRON.md) · [UI_NOTES.md](docs/UI_NOTES.md) | Electron 架构、打包与界面实现备注 |
| [ISSUE1_FIX.md](docs/ISSUE1_FIX.md) | Issue #1（RVC 预训练资源缺失）技术修复记录 |
| [docs/screenshots/](docs/screenshots/) | 32 张真实 Electron 截图 |

## 许可与致谢

[MIT License](LICENSE)；第三方组件与内嵌代码声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。特别感谢 Applio、audio-separator / UVR、sherpa-onnx、ncmdump、Electron、Vue、Vite 与 RVC_natural 等开源项目。

仅用于处理你合法拥有或已获授权的音频与声音。问题与建议欢迎提 [Issue](https://github.com/Naiteiy/music-cover/issues)。
