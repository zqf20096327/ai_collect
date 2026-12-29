<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/latice-dark.svg">
    <img src="docs/images/latice-light.svg" width="224" alt="latice">
  </picture>
</p>

<p align="center"><strong>把想法留在读到的那一页。</strong></p>

<p align="center">
  <strong>简体中文</strong> &nbsp;·&nbsp; <a href="README.en.md" lang="en">English</a>
  &ensp; / &ensp;
  <a href="https://github.com/Haosen-Yang/latice/releases/latest/download/latice-Android.apk"><strong>下载 APK</strong></a>
  &nbsp;·&nbsp;
  <a href="#快速开始">快速开始</a>
</p>

![latice 安卓版，从书架打开《浮生六记》，在原文标记一句话，在笔记里重读摘录和想法](docs/images/reading-zh.webp)

latice 是一款本地优先的阅读器。你可以离线读书、查字、写笔记。哪怕过了几个月，点开当时的摘录，仍能回到那句话的上下文。

## 为什么叫 latice

**latice** 取自英文 *lattice*（晶格），少写了一个 *t*。图标里的八个格子拼成一本打开的书，右上角的橙色格子像一枚书签。

## 从一句话开始

试试上图里的《浮生六记》。第一卷开篇，沈复引用了苏轼的「事如春梦了无痕」。在 Android 上，轻点书页中央，选 **笔记 → 选一句**，再点这句话。写下想法，轻点「完成」，页边就多了一枚标记。

- **从文件打开**　Android 0.9.0 起，在文件管理器里用 latice 打开 EPUB 或 PDF。确认后存入书库，再次打开同一个文件会回到上次读的位置。

- **随手写**　用触控笔在字旁圈画，或用键盘按 `Ctrl + N` 速记。几段摘录可以收进同一篇笔记，分别跳回出处。笔记可导出为 Markdown、Word 或 PDF。

- **读古书**　长按汉字查读音、释义和书中用例，把生词连同原句一起存下。扫描版 PDF 也可以离线识别文字，再逐页校订。

- **换台设备接着读**　在「我的 → 进度同步」连接 WebDAV 网盘。进度上传后，原设备关机也能续读。另一台设备需先导入同一份书，或[迁移书库](docs/guide.md#把原书和笔记一起换到新设备)。

- **带着问题读**　为 [AI 阅读助手](docs/guide.md#ai-阅读助手) 配置兼容 Chat Completions 的服务。可以让它只读到当前章节、对读几本书，或为一次提问开启联网检索。授权的内容和检索词会发往相应服务，可能产生费用。

**格式**　EPUB、PDF、TXT、FB2、Markdown、Word、PowerPoint、表格与漫画等。Office 文档以提取内容为主，复杂版式可能变化。详见[文件支持范围](docs/guide.md#文件支持范围)。

**界面语言**　默认跟随系统。Android 版在「我的 → 界面语言」切换，其他版本从「外观主题」进入。书籍和笔记保留原文。

简体中文 · 繁體中文 · 日本語 · 한국어 · English · Français · Deutsch · Español · Русский

## 快速开始

在 Android 或支持 APK 的鸿蒙 4 手机上 **[下载最新版 APK](https://github.com/Haosen-Yang/latice/releases/latest/download/latice-Android.apk)**，轻点下载的文件即可安装。更新前请先备份书库和笔记，保留原应用，按系统提示选择「更新」。

[版本说明与校验值](https://github.com/Haosen-Yang/latice/releases/latest) · [使用指南](docs/guide.md)

| 平台 | 从哪里开始 |
| --- | --- |
| [Android 与鸿蒙 4](android/README.md) | Android 8.0 及以上或可安装 APK 的鸿蒙 4 设备，需较新的系统 WebView |
| [电脑与手机浏览器](docs/guide.md#用手机接着读) | 在电脑上运行下面的服务。浏览器版通过电脑同步进度时，服务需要保持运行 |
| [iPhone 与 iPad](apple/README.md) | 提供 Apple 工程和[网页版](docs/guide.md#在-iphone-和-ipad-上打开网页版本)。原生工程尚未通过 Apple SDK 编译和真机验证 |
| [鸿蒙平板](harmony/README.md) | HarmonyOS 5.0 及以上使用独立的 HAP 工程，需在 DevEco Studio 签名并授权设备 |

### 在电脑上运行

安装 Node.js 24.18.0 或更高版本及 npm，在项目根目录运行以下命令。

```sh
npm ci
npm run build
npm start
```

打开 [localhost:4173](http://localhost:4173/)。服务默认监听所有网络接口，请在可信网络使用。浏览器、地址和端口不同，看到的书库也不同。清除数据、卸载或换机前，请先备份原书和笔记。

<details>
<summary><strong>开发、测试与 Android 打包</strong></summary>

首次安装会生成字体和 PDF 资源。日常开发保留服务窗口，另开终端执行 `npm run dev`，打开 Vite 输出的地址。运行 `npm test` 检查核心功能和同步接口。

```sh
npm run build:android
npm run test:android:assets
```

这两条命令构建并测试 Android 阅读界面。要生成 `latice-Android.apk`，在 Windows 上准备好 JDK 17、WSL Ubuntu 24.04 和 Microsoft Edge，再运行 `npm run package:android`。首次打包会在当前用户的本地目录创建签名。签名不同的 APK 无法直接覆盖安装。

| 路径 | 内容 |
| --- | --- |
| [src](src) | 阅读界面、格式解析、笔记、模型接入与同步 |
| [android](android) · [apple](apple) · [harmony](harmony) | 平台工程和安装说明 |
| [server](server) | 本地页面服务与阅读进度接口 |
| [assets](assets) · [public](public) | 字体、示例书、离线字典、图标与插画 |
| [scripts](scripts) · [tests](tests) | 资源生成、打包和自动化测试 |

</details>

[开发与验证](docs/development.md)　·　[数据存储](docs/guide.md#数据保存在哪里)　·　[资源与许可](docs/resources.md)
