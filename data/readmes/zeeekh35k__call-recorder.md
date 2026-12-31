<p align="center">
  <a href="https://zeeekh35k.github.io/call-recorder/"><img src="docs/assets/banner.svg" alt="通话录音" width="100%"></a>
</p>

<p align="center"><a href="https://zeeekh35k.github.io/call-recorder/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# 通话录音 · CallRecorder（Android）

**免 root 通话录音（Shizuku / ADB）** — 通过 Shizuku 或 ADB 授权录下 Android 通话：无需 root、按日期/联系人自动命名、支持导出 WAV。

[![License: GPL v3](https://img.shields.io/badge/license-GPLv3-blue.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-call--recorder-7c3aed?style=flat-square)](https://github.com/zeeekh35k/call-recorder)

</div>

---

## 它是什么

Android 通话录音 App：用 [Shizuku](https://shizuku.rikka.app/) 或 ADB 权限抓取通话音频（`CAPTURE_AUDIO_OUTPUT` 等系统能力），**不需要 root**。

- 通过 Shizuku / ADB 录音
- 无需 root
- 按日期 / 联系人自动命名
- 导出 WAV
- 可选保留 / 清理策略、通话列表与详情页

## 目录

| 路径 | 作用 |
|---|---|
| `app/` | Android 应用（Kotlin + Compose）：`MainActivity`、`CallRecorderApplication`、`data/`、`services/`、`integrations/shizuku/` |
| `android-framework-hidden-stubs/` | 隐藏 API 编译 stub |
| `docs/` | 文档与截图 |
| `gradle/` · `build.gradle.kts` | Gradle 构建配置 |

## 快速开始

```bash
git clone https://github.com/zeeekh35k/call-recorder
cd call-recorder

# 构建 APK（需 Android SDK / JDK 17）
./gradlew :app:assembleDebug
```

使用：

1. 安装 App，按引导开启 Shizuku（或通过 ADB 授权）。
2. 授予录音与通知权限。
3. 通电后自动录音，文件按日期/联系人命名，可在 App 内导出 WAV。

## 常见问题

**需要 root 吗？** — 不需要。用 Shizuku 或 ADB 授权即可。

**通话录音存在哪？** — 存在 App 的录音目录，按日期/联系人命名，可导出 WAV。

**支持哪些 Android 版本？** — 见 `app/build.gradle.kts` 的 minSdk / targetSdk。

## 许可

GPL-3.0，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
