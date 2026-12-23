<div align="center">

<br />

<a href="https://fjdaj0419.github.io/snaptranslate-releases/">
  <img src="./assets/app-icon.png" alt="译界 SnapTranslate 图标" width="84" height="84" />
</a>

# 译界 SnapTranslate

**一框即译。透见万物。**

<sub>面向 Apple Silicon Mac 的液态玻璃截屏翻译工具 · 离线与 AI 双引擎 · 隐私本机优先</sub>

<br />

[![官网首页](https://img.shields.io/badge/官网首页-Liquid_Glass-4f6ef7?style=for-the-badge&logo=safari&logoColor=white)](https://fjdaj0419.github.io/snaptranslate-releases/)
[![当前预览版](https://img.shields.io/badge/当前预览-v1.0.0_Build_6-a854f7?style=for-the-badge)](https://github.com/fjdaj0419/snaptranslate-releases/releases/tag/v1.0.0-build6)
[![系统要求](https://img.shields.io/badge/macOS-15.0%2B-38bdf7?style=for-the-badge&logo=apple&logoColor=white)](#下载与校验)
[![芯片架构](https://img.shields.io/badge/Apple_Silicon-arm64-6366f2?style=for-the-badge)](#下载与校验)

<br />

[**前往官网**](https://fjdaj0419.github.io/snaptranslate-releases/) · [**直接下载 DMG**](https://github.com/fjdaj0419/snaptranslate-releases/releases/download/v1.0.0-build6/SnapTranslate-1.0.0-build6-arm64.dmg) · [**全部版本**](https://github.com/fjdaj0419/snaptranslate-releases/releases) · [**发布手册**](https://fjdaj0419.github.io/snaptranslate-releases/manual.html) · [**隐私说明**](https://fjdaj0419.github.io/snaptranslate-releases/PrivacyNotice.md) · [**问题反馈**](https://github.com/fjdaj0419/snaptranslate-releases/issues/new?template=feedback.yml)

<br />

<a href="https://fjdaj0419.github.io/snaptranslate-releases/">
  <img src="./assets/poster.jpg" alt="译界 SnapTranslate — 一框即译，透见万物" width="100%" />
</a>

</div>

<br />

<img src="./assets/siri-divider.svg" alt="" width="100%" />

## ✦ 轻盈之下，各有锋芒

<table>
  <tr>
    <td width="33%" valign="top">
      <strong>🌈 快与准，自动切换</strong><br /><br />
      短句由 <strong>Apple 离线翻译</strong>本机秒出；长文与专业语境可无缝切换至本机 <strong>Ollama / MLX</strong> 或自定义云端流式 AI，支持通用、学术、代码、口语多风格。
    </td>
    <td width="33%" valign="top">
      <strong>✦ 复杂排版，看图直译</strong><br /><br />
      面对数学公式、表格与双栏 PDF，点击浮窗 <code>✦</code> 直接视觉识别翻译；配合液态玻璃通透度调节、悬浮查词与双语定位，阅读不打断。
    </td>
    <td width="33%" valign="top">
      <strong>🛡️ 联网前，先问过你</strong><br /><br />
      截屏与 Vision OCR 默认本机处理，不录制系统音频；API Key 存 <strong>macOS 钥匙串</strong>（改址自动隔离旧密钥）；向任何非回环地址外发前均需明确确认。
    </td>
  </tr>
</table>

<img src="./assets/siri-divider.svg" alt="" width="100%" />

## ↓ 下载与校验

| 项目 | 当前预览版信息 |
| --- | --- |
| **版本与构建号** | `1.0.0`（Build `6` · Pre-release） |
| **适用机型与系统** | Apple Silicon（M 系列 Mac，`arm64`）· macOS 15.0 及以上 |
| **安装包（DMG）** | [`SnapTranslate-1.0.0-build6-arm64.dmg`](https://github.com/fjdaj0419/snaptranslate-releases/releases/download/v1.0.0-build6/SnapTranslate-1.0.0-build6-arm64.dmg)（`3,443,454` 字节 · 约 `3.28 MiB`） |
| **校验文件** | [`SnapTranslate-1.0.0-build6-arm64.dmg.sha256`](https://github.com/fjdaj0419/snaptranslate-releases/releases/download/v1.0.0-build6/SnapTranslate-1.0.0-build6-arm64.dmg.sha256) |
| **SHA-256** | `e308e46c43f9bc4cd29ec04fbbefb653b9d40f470dc50ff1e9e40b1bfca16fb3` |
| **签名方式** | 本地签名（`SnapTranslate Dev`，未经 Apple 公证） |

> [!IMPORTANT]
> **未公证与首次打开提示**：1.0 沿用本地签名（`SnapTranslate Dev`），未经 Apple 公证，首次打开可能被 macOS Gatekeeper 拦截；受企业或学校管理的 Mac 可能限制安装。安装前请务必核对上方 SHA-256——若校验值不符、提示文件损坏或含恶意软件，请立即停止安装并向我们反馈。

<details open>
<summary><strong>① 校验安装包完整性（终端二选一）</strong></summary>

<br />

**方式 A · 直接比对哈希值**（确认输出与上方 SHA-256 完全一致）：

```bash
shasum -a 256 ~/Downloads/SnapTranslate-1.0.0-build6-arm64.dmg
```

**方式 B · 使用 `.sha256` 文件自动核验**（将 `.dmg` 与 `.sha256` 放在同一目录，输出 `OK` 后再打开）：

```bash
cd ~/Downloads && shasum -a 256 -c SnapTranslate-1.0.0-build6-arm64.dmg.sha256
```

</details>

<details>
<summary><strong>② 四步安装、放行与录屏授权</strong></summary>

<br />

1. **拖入应用程序**：双击打开 DMG，将 `SnapTranslate.app` 拖入 `Applications`（应用程序）文件夹，随后推出磁盘映像。
2. **首次打开放行**：在“应用程序”中首次打开若提示“无法验证开发者”，确认来源与 SHA-256 一致后，前往 **系统设置 → 隐私与安全性**，在底部找到拦截记录并点击 **「仍要打开」**。
3. **授予录屏权限**：首次按快捷键 `⌥S` 截图时，前往 **系统设置 → 隐私与安全性 → 录屏与系统录音** 勾选译界（仅用于截取框选画面，不录制系统音频），返回应用即可恢复截图。
4. **语言包与模型**：Apple 离线翻译请在 **系统设置 → 通用 → 语言与地区 → 翻译语言** 下载离线包；本机 Ollama / MLX 支持回环地址（如 `http://127.0.0.1:11434/v1`）；远程模型要求 `HTTPS` 且禁止自动重定向。

</details>

<details>
<summary><strong>③ 手动更新、卸载与本机数据清理</strong></summary>

<br />

- **覆盖更新**：完全退出正在运行的译界，挂载新版 DMG 拖入 `Applications` 选择 **「替换」**；若签名变化导致录屏权限失效，在系统设置中取消再重新勾选即可恢复。
- **彻底卸载**：退出译界并将 `/Applications/SnapTranslate.app` 移到废纸篓；如需同时清除历史记录、缩略图与偏好设置，可执行：

```bash
rm -rf ~/Library/Application\ Support/SnapTranslate
defaults delete com.snaptranslate.app
```

</details>

<img src="./assets/siri-divider.svg" alt="" width="100%" />

## 🛡️ 隐私与数据边界

- **本机优先**：截屏与 OCR 在本机完成；历史记录（上限 300 条）与缩略图仅存于 `~/Library/Application Support/SnapTranslate/`，支持独立关闭历史、独立关闭截图缩略图，以及逐条删除或一键清空。
- **发送前确认**：向非本机回环地址发送文字、截图、词典查询或语义对齐前，均会弹窗显示服务名、HTTPS 地址与数据类型，取消则不发出任何请求。
- **完整原文**：与安装包内置文件逐字节一致，请查阅 [`PrivacyNotice.md`](https://fjdaj0419.github.io/snaptranslate-releases/PrivacyNotice.md)。

<img src="./assets/siri-divider.svg" alt="" width="100%" />

## 💬 问题反馈

- 浏览已有记录：[查看 Issues](https://github.com/fjdaj0419/snaptranslate-releases/issues)
- 提交缺陷或建议：[打开反馈表单](https://github.com/fjdaj0419/snaptranslate-releases/issues/new?template=feedback.yml)

> [!NOTE]
> 本仓库为公开版本发布与反馈通道（不含私密配置与源码）。反馈内容对所有人公开，提交前请隐去 API 密钥、个人信息、翻译原文及截图中的敏感内容。

<div align="center">

<br />

<sub>译界 SnapTranslate · Crafted for Apple Silicon · <a href="https://fjdaj0419.github.io/snaptranslate-releases/">官网</a> · <a href="https://github.com/fjdaj0419/snaptranslate-releases/releases">Releases</a></sub>

</div>
