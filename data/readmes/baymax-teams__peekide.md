<div align="center">
  <img src="docs/images/logo.png" width="112" alt="PeekIDE">
  <h1>PeekIDE</h1>
  <p><b>AI 负责写，你负责看一眼。</b></p>
  <p>看改动、跑服务、断点调试、顺手改两行，一个小应用就够，不用打开整个 IDE。</p>
  <p><b>简体中文</b> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a></p>
</div>

**“代码都是 AI 写的，我也就看了一眼。”**

就这一眼，也得看明白：改了什么、服务能不能跑起来、哪些该进仓库，以及哪一行是谁、在什么时候、为什么改的。

看这一眼，不用请出大型 IDE 那个吃内存的大家伙，只需要它的 Git 窗口、运行窗口，再加一个轻量的编辑器。

**那就来用 PeekIDE 吧。** AI 动手前开始一轮，之后它改过什么都列给你看。提交图、逐行追溯、并排对比、三方合并、变更列表、交互式变基，都是你熟悉的样子；再加上运行配置、Java / Node.js / Python / Go / Rust 断点调试、终端和搜索。代码让 AI 去写，历史由你说了算。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/main-zh-dark.png">
  <img src="docs/images/main-zh-light.png" alt="PeekIDE 主窗口：更改列表、逐行注解与提交图">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/review-zh-dark.png">
  <img src="docs/images/review-zh-light.png" alt="AI 审查：这一轮改了哪些文件，写给 AI 的意见，以及它的答复">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/debug-zh-dark.png">
  <img src="docs/images/debug-zh-light.png" alt="用 PeekIDE 调试它自己的发布脚本：断点、行尾的值、调用栈与变量">
</picture>

## 功能

### 看 AI 改了什么

- **一轮一轮地看**：让 AI 动手前开始一轮，之后它改过什么一目了然，中途提交过的也算。不碰你的暂存区、分支和提交历史
- **写意见，交还给它**：在编辑器或差异里右键某一行写下意见，一次全部复制给 AI。接上 MCP 之后，AI 可以自己来领，改完逐条说明做了什么
- **给 AI 用的 MCP 服务**：让 Claude Code、Codex 等启动你保存过的配置，读输出和测试结果，查看改动，搜索代码，或者把某个文件打开给你看。只在本机，默认关闭；它不能写文件，也只能启动你同意过的配置
- **从 AI 工具跳过来**：可以加进 Codex 的“在…中打开”菜单；`peekide --review` 直接停在还没提交的改动上

### Git

- **审计历史**：提交图，可按分支、作者、日期、路径和文本过滤；文件、目录和选中内容的历史；Git Blame 逐行注解；浏览任意修订时的整个仓库
- **审查更改**：并排与统一两种差异视图，高亮到单词，看的时候就能改；比较分支、修订和本地文件
- **精确提交**：变更列表或暂存区任选；可只提交选中的代码块和行；修正、fixup、压缩；提交前检查；GPG 签名
- **改写历史**：交互式变基、改写消息、压缩、删除提交、拣选、还原、重置、撤销提交
- **解决冲突**：三方合并，可自动应用无冲突的更改
- **分支与远程**：分支弹窗，支持收藏、比较、合并、变基、清理；工作树、标签与子模块；获取、拉取、推送，以及跨多个仓库的“更新项目”。强制推送之前，先列出远程上会消失的提交
- **暂放工作**：搁置（Shelf）、贮藏（Stash）、补丁导出与导入
- **看得见命令**：控制台里列着替你执行的 Git 命令和它们的结果

### 运行与调试

- **运行配置**：Java 主类、JAR、Maven、Gradle、npm（含 yarn、pnpm、bun）、Node.js、Python、Go、Cargo、Flutter、Shell 命令，以及一次启动多个的复合配置。可自动发现，可从 `.idea`、`.vscode`、`.claude` 导入，也可点 `main` 或测试旁的图标直接运行
- **断点调试**：支持 Java、Node.js（JavaScript 与 TypeScript）、Python、Go 和 Rust；条件断点、日志断点、异常断点；单步、调用栈、变量、监视和求值；npm 脚本与子进程。Java 可热替换；除 Rust 外都能附加到正在运行的程序
- **数据看成表格**：调试 Python、JavaScript 时，DataFrame、数组、字典列表可以打开成表格
- **控制台**：点堆栈跳到源码，折叠框架堆栈，端口就绪提示，Maven 与 Gradle 的测试结果，线程转储，查看端口被谁占用
- **Maven**：生命周期、Profile、跳过测试、离线模式、更新依赖、依赖树
- **Flutter**：运行、热重载、热重启和测试，选好的设备会记住；认得 FVM，每个项目用自己的版本
- **SDK**：自动找到已安装的 JDK、Maven、Gradle、Node.js、Python、Go、Rust 和 Flutter，每个项目可以各选各的版本

### 编辑与查找

- **轻量编辑器**：语法高亮、折叠、大纲、Markdown 预览、自动保存；可新建、移动、删除文件的文件树
- **本地历史**：没提交的版本也会留 10 天，改错了、删错了可以找回来
- **搜索**：全文搜索与替换；按名称打开文件、类和方法
- **代码理解**：顺着源码里的类型跳到对的定义、查用法、补全成员。想要完全准确，可以为 Java、TypeScript、Python、Go、Rust 打开语言服务器：默认关闭，你要用时才安装，闲置自动停掉
- **终端与 HTTP 请求**：内置终端；直接发送 `.http` 文件里的请求，支持多套环境

### 用着顺手

- **项目直接带过来**：在 IDEA、PyCharm、GoLand、WebStorm 等里打开过的项目，挑一个就能打开，SDK、Maven 设置和运行配置一起带过来
- **几个项目一起开**：各开各的窗口，或者放在一个窗口里用标签切换。换走以后程序接着跑，打开的文件、光标和终端都留着
- **窗口随你摆**：工具窗口可以停靠、自动收起、浮动，也能放大到占满中间；查找、运行、终端、Git、Maven 还能放进独立窗口，摆到另一块屏幕上
- **从哪里都能打开**：系统的“打开方式”、`peekide 文件:行号` 命令、`peekide://` 链接。单个文件用小窗口打开，点一下就能换成打开整个工程
- **各个系统上都顺手**：界面遵循 Apple 设计规范，在 Windows、macOS、Linux 上一样干净；深浅两套主题；简体中文与英文；快捷键可以自己改

### 小，也放心

- **小**：Windows 与 macOS 的安装包不到 20 MB。调试器和语言服务器不随包带上，要用到时先问你，同意了才下载
- **不收集数据**：没有账号，没有统计。你的代码留在本机
- **先问再执行**：打开别人的仓库时，如果它自带的设置或钩子会执行命令，先问你信不信任；项目自带的运行配置，第一次运行前把内容给你看

## 下载

安装包都在[最新版本](https://github.com/baymax-teams/peekide/releases/latest)页面。

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| Windows 10 及以上，Intel 或 AMD | `…windows-x86_64-setup.exe` | 没有代码签名，SmartScreen 可能会提示风险：点 **更多信息 → 仍要运行**。 |
| Windows 11，ARM | `…windows-aarch64-setup.exe` | 同上。 |
| macOS 12 及以上，Intel | `…macos-x86_64.dmg` | 已签名并经 Apple 公证。把 PeekIDE 拖进“应用程序”，直接打开即可。 |
| macOS 12 及以上，Apple 芯片 | `…macos-aarch64.dmg` | 同上。 |
| Linux，Intel 或 AMD | `…linux-x86_64.AppImage` | 较新的发行版都能用，加上可执行权限后直接运行。另有 `.deb` 和 `.rpm`。 |

PeekIDE 会检查新版本并帮你装好：**帮助 → 检查更新**。自动检查可以在设置里关掉。

PeekIDE 调用你电脑上已安装的 Git，需要 **Git 2.19 或更高版本**。

## 从源码构建

需要 Node.js（20.19+ / 22.12+）、Rust 1.93 或更高版本，以及所在系统的 [Tauri 依赖](https://tauri.app/start/prerequisites/)。

```bash
npm install

# 开发模式运行
npm run app:dev

# 打包当前系统的安装包
npm run app:build

# 测试
npm test
cargo test -p peekide-core
```

使用 Tauri 2、Rust、React 和 TypeScript 构建。

## 当前状态

这是早期版本（0.7.4）。每次改动都会在 Windows、macOS、Linux 上自动测试，Intel 与 ARM 都覆盖；日常使用目前主要在 Windows 11（x64）上。Windows ARM 上还不能调试 Rust。遇到问题欢迎提 [Issue](https://github.com/baymax-teams/peekide/issues)。

## 许可证

[Apache License 2.0](LICENSE)。用到的第三方代码、图标与字体，来源和许可见 [NOTICE](NOTICE)。
