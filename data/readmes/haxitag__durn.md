# 启椟 Durn

本地优先的中文输入法：C++ 引擎 + 个人词频学习，基础输入不联网，AI 只调用你自己配置的端点。

**安装 v0.1.45（签名并公证）**

- 安装包：[Durn-0.1.45-notarized.pkg](https://github.com/haxitag/durn/releases/download/v0.1.45/Durn-0.1.45-notarized.pkg)
- 通用压缩包：[Durn-0.1.45-macos-universal.zip](https://github.com/haxitag/durn/releases/download/v0.1.45/Durn-0.1.45-macos-universal.zip)
- 发布页：[v0.1.45](https://github.com/haxitag/durn/releases/tag/v0.1.45) · 系统要求 macOS 12+
- 演示：[观看产品演示视频](https://github.com/haxitag/durn/releases/download/media/durn-demo-20261225.mp4) · [演示素材发布页](https://github.com/haxitag/durn/releases/tag/media)

![启椟 Durn 演示：输入拼音后候选窗随即出现](docs/media/durn-demo.gif)

- 默认候选不靠云端，靠本地引擎和你的使用习惯。
- 基础输入不联网；AI 只请求你自己配置的端点。
- 中英文混输不切换，prompt 可以直接打。

## 它能做什么

- 自有 C++17 内核和 mmap DDB 词库，运行期完成中文全拼输入
- 默认候选由本地推荐、静态词频、点击调权、个人习惯和纠错决定
- 中英混输、近键纠错、连续选字自动组词
- 语音、截图、剪贴板、跨设备传送等能力按需开启
- 基础输入不联网；AI 只请求你自己配置的端点

自报数据（开发者自报，不是独立验证）：

- 个人词频学习全拼提交准确率 68.33%→98.33%（60 条加权样本，开发者自报）
- 单键候选生成 P95 1.73ms（离线回放，开发者自报）

更完整的使用说明见：

- [开源说明](docs/启椟开源说明.md)
- [macOS 使用指南](docs/macOS产品介绍与使用指南.md)
- [安卓使用介绍](docs/安卓输入法使用介绍.md)
- [个人配置与个人数据手册](docs/Durn-个人配置与个人数据手册.md)
- [预测输入评测基准](docs/Durn-预测输入评测基准-2026-12.md)
- [AI 候选语料优化隐私说明](docs/AI候选语料优化隐私说明.md)

## 反馈

试用后请留下一手反馈，方便我们改候选和交互：

- 一句话试用反馈：[试用反馈模板](https://github.com/haxitag/durn/issues/new?template=trial-feedback.yml)
- 缺陷报告：[Bug 报告模板](https://github.com/haxitag/durn/issues/new?template=bug-report.yml)
- 讨论：[GitHub Discussions](https://github.com/haxitag/durn/discussions)
- 社区页：<https://haxitag.com/community/durn>

## 开源与许可

启椟 Durn 以 **GPL-3.0** 开源。「启椟」「Durn」名称与 Logo 为品牌资产，不随代码授权，详见 [LICENSE](LICENSE) 的「商标与品牌例外」。

- 贡献指南：[CONTRIBUTING.md](CONTRIBUTING.md)
- 第三方代码与数据许可证：[THIRD_PARTY_LICENSES](THIRD_PARTY_LICENSES)、[reports/LEXICON_SOURCES.md](reports/LEXICON_SOURCES.md)

## 致谢

启椟的词库、输入法工程实践，以及部分产品能力，受益于下列开源项目与哈希泰格内部组件。许可证与数据来源以 [THIRD_PARTY_LICENSES](THIRD_PARTY_LICENSES) 和 [reports/LEXICON_SOURCES.md](reports/LEXICON_SOURCES.md) 为准。

**输入法与词库**

- [Rime](https://github.com/rime/librime)、[Squirrel](https://github.com/rime/squirrel)、[rime-ice](https://github.com/iDvel/rime-ice)、[hallelujahIM](https://github.com/dongyuwei/hallelujahIM)：中文输入基础设施、词库与安装注册实践
- [OpenCC](https://github.com/BYVoid/OpenCC)：简繁属性映射参考
- [chinese-xinhua](https://github.com/pwxcoo/chinese-xinhua)、[quote-finder](https://github.com/askl2025/quote-finder)、CC-CEDICT、五笔极点词库、jieba / THUOCL：文学语料、中英释义、五笔简码与词频加权

**能力参考与移植**

- [Socorin](https://github.com/NguyenDuyKy/socorin)：截图选区、标注与录屏语义参考；启椟以 Swift / AppKit 重写，不编译 Socorin 源码
- [Perch](https://github.com/zhyr/Perch)：剪贴板历史的列表、保存与搜索机制
- [DocCraft](https://github.com/zhyr/DocCraft)：AI API 配置页与本地 / 远程推理端点语义
- [YueliLibrary](https://github.com/zhyr/yuelilibrary)：语音转写清洗、流式合并与录音参数口径

**本地 AI**

- [Yueli KGM Computing](https://github.com/haxitag/Yueli-KGM-Computing)：AI 配置里的「阅粒本地」网关预设；基础输入不依赖它，开启 AI 相关能力时可连接本机 KGM

## 环境要求

- macOS 12 或更新
- Xcode 或 Command Line Tools
- 产物默认 universal binary（arm64 + x86_64）
- 编译默认词库需要 Rust / cargo；若本机已有预编译 `dist/durn-base.ddb` 也可复用

构建与测试走 `scripts/` 下由 `swiftc` 驱动的路径。

## 快速开始

```bash
./scripts/build-dev.sh
./scripts/test-all.sh
./scripts/build-app.sh
./scripts/install-dev.sh
```

安装后需要注销重登，再执行：

```bash
./scripts/install-dev.sh --verify
```

`--verify` 输出 `PASS` 后，到「系统设置 → 键盘 → 输入法 → 编辑」添加「简体中文 → 启椟 Durn」。

默认词库的上游原始文件不进仓库，构建时由 `scripts/fetch-lexicons.sh` 从本机已安装的开源词库定位；来源与许可证见 `reports/LEXICON_SOURCES.md`。

## 验证命令

```bash
./scripts/test-unit.sh
./scripts/test-integration.sh
./scripts/test-replay.sh
./scripts/bench.sh 200
```

## 打包

```bash
./scripts/package.sh
./scripts/build-pkg.sh
```

公开脚本产出 ad-hoc 或未签名包，供本机验证。官方分发使用哈希泰格签名并经 Apple 公证的安装包。

## 官方版本与安全保障

输入法运行在系统高权限位置，请仅安装官方签名版本：

- 官方下载：[v0.1.45 签名公证安装包](https://github.com/haxitag/durn/releases/download/v0.1.45/Durn-0.1.45-notarized.pkg)
- 社区说明：<https://haxitag.com/community/durn>
- 官方版本由哈希泰格 Developer ID 签名并经 Apple 公证
- 官方版本仅通过官方更新通道接收更新
- 其他来源、未签名的版本，即使名称为「启椟 Durn」，也不属于官方版本
- 隐私：基础输入不联网、不记录输入内容；AI 仅调用你自行配置的模型

## 目录结构

```text
Sources/               引擎、会话、候选、存储、输入法前端
tools/durn-dictc/      词库编译器
assets/                自建词库、词频与第三方署名
vendor/rime/           librime C 边界头文件
packaging/             Info.plist 与打包资源
scripts/               构建、测试、打包、安装
tests/                 单元、集成与仿真重放
docs/                  公开使用说明
reports/LEXICON_SOURCES.md  词库来源与许可证
mobile/                移动端源码
```
