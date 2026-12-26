<div align="center">

<img src="docs/logo.png" width="120" height="120" alt="Thingory Logo" />

<h1>Thingory · 物志</h1>

<p>
  <img alt="Android" src="https://img.shields.io/badge/Android-API%2026%2B-315C4A?style=flat-square&logo=android&logoColor=white" />
  <img alt="iOS" src="https://img.shields.io/badge/iOS-arm64-315C4A?style=flat-square&logo=apple&logoColor=white" />
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-Multiplatform-315C4A?style=flat-square&logo=kotlin&logoColor=white" />
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/License-AGPL--3.0-555555?style=flat-square" /></a>
</p>

<p>本地优先的个人物品账本。</p>

<br/>

<p align="center">
  <img src="docs/screenshots/01-wall.png" width="19%" alt="家当墙" />
  <img src="docs/screenshots/02-detail.png" width="19%" alt="详情页" />
  <img src="docs/screenshots/03-filter.png" width="19%" alt="筛选" />
  <img src="docs/screenshots/04-stats.png" width="19%" alt="统计" />
  <img src="docs/screenshots/05-settings.png" width="19%" alt="设置" />
</p>

<br/>

</div>

## 特性

- 纯本地离线存储，支持 JSON 一键备份与恢复
- 18 类细分家当与品牌型号联动筛选，支持中英双语互搜
- 基于 Koog 的多图后台识图、联网搜图与一键自动整理
- HCT 氛围沉浸式详情页与分类消费统计图表
- Material You 壁纸动态取色、纯黑模式与液态玻璃底栏

## 下载与构建

前往 [GitHub Releases](https://github.com/dingyi222666/thingory/releases) 获取 APK，或通过 [android-release.yml](.github/workflows/android-release.yml)（`gh workflow run android-release.yml`）自动打包。

```bash
cd client && ./gradlew :androidApp:assembleDebug   # 编译 Debug APK
./scripts/setup-android-signing.sh                 # 初始化 Release 签名密钥
```

iOS 构建请参考 [`client/iosApp/README.md`](client/iosApp/README.md)。

## 致谢

- [prism_ui](https://github.com/chen08209/prism_ui)
- [JetBrains Koog](https://github.com/JetBrains/koog)
- [Compose Multiplatform](https://github.com/JetBrains/compose-multiplatform)
- [AndroidLiquidGlass (Backdrop)](https://github.com/Kyant0/AndroidLiquidGlass)

## 开源协议

GNU AGPL-3.0 © [Thingory](LICENSE)（`shared/contract` 遵循 MIT，见 [COPYING-EXCEPTIONS.md](COPYING-EXCEPTIONS.md)）
