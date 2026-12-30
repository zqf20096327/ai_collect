# LocalMaxxer 简体中文汉化补丁 · Chinese Localization Patch (zh-CN)

![LocalMaxxer](https://img.shields.io/badge/LocalMaxxer-0.3.0-ff6a14)
![平台](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078d4)
![许可证](https://img.shields.io/badge/license-MIT-green)

为 **LocalMaxxer 0.3.0** 制作的第三方简体中文界面补丁 / 中文语言包。

LocalMaxxer 是由 Rust + Vulkan 引擎驱动的本地大模型桌面应用（[官方仓库](https://github.com/LocalMaxxer/LocalMaxxer)），0.3.0 版官方界面只有英文、没有 i18n 语言包机制。本补丁在不修改模型、推理引擎和业务逻辑的前提下，通过界面层翻译器实现简体中文界面，并提供一键安装、可完整还原英文的卸载脚本。

> 搜索关键词：LocalMaxxer 汉化、LocalMaxxer 中文补丁、LocalMaxxer 简体中文、LocalMaxxer 中文语言包、LocalMaxxer Chinese patch、LocalMaxxer zh-CN localization。适用于 Windows 10 / 11。

## 下载与安装

### 方式一：一键安装（推荐）

1. 打开 [Releases](https://github.com/suhuicongzhi123/LocalMaxxer-zh-CN/releases/latest)，下载 `LocalMaxxer-zh-CN-v0.3.0.zip` 并解压。
2. **完全退出 LocalMaxxer**（关闭主窗口；如有必要，在任务管理器结束 `LocalMaxxer.exe`）。
3. 双击解压目录里的 **`install-zh.cmd`**。
4. 重新打开 LocalMaxxer，界面即为简体中文。

`install-zh.cmd` 会调用 PowerShell 并自动从注册表 / 默认路径定位安装目录（如 `D:\Program Files\LocalMaxxer`）。

### 方式二：PowerShell 手动安装

```powershell
# 在解压后的补丁目录中运行
powershell -ExecutionPolicy Bypass -File .\apply.ps1

# 自动定位失败时，手动指定安装目录
powershell -ExecutionPolicy Bypass -File .\apply.ps1 -AppDir "D:\Program Files\LocalMaxxer"
```

也可以直接从仓库克隆后安装：

```powershell
git clone https://github.com/suhuicongzhi123/LocalMaxxer-zh-CN.git
cd LocalMaxxer-zh-CN
powershell -ExecutionPolicy Bypass -File .\apply.ps1
```

## 卸载 / 还原英文

1. 完全退出 LocalMaxxer。
2. 双击解压目录里的 **`uninstall-zh.cmd`**（或运行 `powershell -ExecutionPolicy Bypass -File .\uninstall.ps1`）。
3. 重新打开 LocalMaxxer，界面恢复英文。

安装时会在安装目录下创建 `zh-cn-backup\`，完整备份原始的 `index.html`、`pc-overlay.html` 与 `main.js`；卸载时自动还原并删除该备份目录，不残留文件。

## 汉化范围

| 已汉化 | 说明 |
| --- | --- |
| 主窗口界面 | 标题栏、侧栏、对话、视频、图像、任务、技能面板、搜索面板 |
| 设置页 | 版本与更新、模型与内存、模型列表、语音、工具、隐私与安全、外观、对话、存储、此电脑 |
| 首次引导 | 欢迎页、硬件扫描与结论、主题选择、模型选择、PIN 设置、完成页 |
| 任务与生成页面 | 智能体任务表单与计划描述、视频参数、图像生成页与提示 |
| 状态与提示 | 加载进度、上下文用量、压缩提示、通知、错误与确认提示、模型菜单、工具弹层、技能弹窗 |
| 其他窗口 | PC Maxxer 悬浮窗与字幕提示、原生文件选择对话框标题 / 筛选器名称、应用锁界面、更新提示 |

**保持原样（不翻译）**：AI 回复与思考过程、聊天记录、用户输入、代码块、终端输出、文件名 / 路径、模型名称与技术规格、硬件型号、模型发布说明、AI 动态生成的英文标题。

## 界面预览

| 主对话页 | 设置页 |
| --- | --- |
| ![主对话页](screenshots/01-main.png) | ![设置页](screenshots/02-settings.png) |

| 首次引导 · 选择模型 | 应用锁 · 设置 PIN |
| --- | --- |
| ![选择模型](screenshots/03-onboarding-models.png) | ![设置 PIN](screenshots/06-pin-dialog.png) |

| 任务表单 | 图像生成页 |
| --- | --- |
| ![任务表单](screenshots/04-job-form.png) | ![图像生成页](screenshots/05-image-tab.png) |

实际安装并重启后，应用锁界面同样显示为中文：

![实际应用锁界面](screenshots/07-lock-screen.png)

## 工作原理

补丁只触碰界面层，不涉及模型文件、推理引擎、聊天数据库与网络请求：

- **新增** `resources/app/ui/js/zh-cn.js`：运行时 DOM 翻译器（约 860 条精确词条 + 250 条模板规则）。通过 `MutationObserver` 翻译文本节点以及 `title / placeholder / aria-label / data-tip` 提示属性；支持带数字、模型名的动态句子（下载进度、token 计数、定时计划、上下文用量等）。`bubble`、`md`、`think-body`、`tool-pre`、`term-text`、`textarea` 等内容区域被明确排除，避免误翻 AI 输出、用户对话、代码和终端内容。
- **新增** `resources/app/ui/zh-cn.css`：中文字体回退与排版微调。
- **修改** `resources/app/ui/index.html`、`pc-overlay.html`：以同源外链方式引入上述文件（兼容原 CSP），并将 `<html lang>` 设为 `zh-CN`。
- **修改** `resources/app/dist/main/main.js`：仅替换 5 处原生文件选择对话框文案。

## 适用版本与兼容性

- **适用版本**：LocalMaxxer **0.3.0**（Windows 安装版；`resources/app` 为解包目录，不是 `app.asar`）。
- 安装脚本会校验版本，版本不一致时默认拒绝修改；确需尝试可加 `-Force`。
- macOS、Linux 版本与后续新版本**未适配**。新版本可能新增或改动界面文案导致部分内容仍为英文，欢迎提交 Issue 反馈。

## 升级 LocalMaxxer 后

升级应用通常会覆盖 `resources\app` 下的界面文件，补丁可能失效或只残留一部分。正确做法：

1. 先重新安装一次官方 LocalMaxxer（Latest 正式版）。
2. 完全退出后重新运行本仓库的 `install-zh.cmd`。

如果 `zh-cn-backup\` 仍来自旧版本，请勿直接用旧备份还原新版本文件（脚本会在版本不一致时阻止）。

## 常见问题（FAQ）

**Q：安装后界面还是英文？**  
A：LocalMaxxer 需要**完全退出并重新启动**才会加载新的界面文件；仅切换页面不够。若仍无效，请确认 `resources\app\ui\index.html` 中包含 `zh-cn.js` 引用。

**Q：AI 的回复为什么还是英文？**  
A：本补丁只汉化应用界面，不翻译模型输出；模型会用你提问时使用的语言回答。中文提问通常会得到中文回复。

**Q：会覆盖我的聊天记录或模型吗？**  
A：不会。补丁只修改 3 个界面文件、新增 2 个界面文件；不会触碰对话、任务、模型文件或设置。卸载后完全恢复原状。

**Q：Windows 提示“已保护你的电脑”/ SmartScreen？**  
A：脚本是未签名的开源 PowerShell 脚本。请先查看仓库中的 `apply.ps1` 源码；确认后点击“更多信息 → 仍要运行”。脚本只修改 LocalMaxxer 安装目录下的界面文件。

**Q：为什么应用锁界面 / PIN 弹窗也变成中文了？**  
A：这些界面属于同一渲染进程，已包含在翻译范围内；PIN 与解锁逻辑未作任何改动。

**Q：可以把它提交到 LocalMaxxer 官方吗？**  
A：欢迎；本仓库是独立的第三方补丁，非官方项目。若官方后续内置官方中文，建议优先使用官方语言包。

**Q：如何自己补充翻译或适配新版本？**  
A：见下方“自行修改翻译”。

## 自行修改翻译

翻译源在 `source/dict.cjs`（精确词典 `exact` + 正则规则 `rules`），运行 `node source/build.cjs` 会重新生成 `files/zh-cn.js`。修改后：

```powershell
node source/build.cjs
powershell -ExecutionPolicy Bypass -File .\apply.ps1 -Force
```

欢迎提交 Pull Request 补充词条、修复翻译或适配新版本；提交 Issue 时请附上 LocalMaxxer 版本号、界面截图与复现步骤。

## 仓库结构

```text
LocalMaxxer-zh-CN/
├─ apply.ps1               # 安装脚本（备份原文件 + 打补丁）
├─ uninstall.ps1           # 卸载脚本（还原原文件）
├─ install-zh.cmd          # Windows 双击安装
├─ uninstall-zh.cmd        # Windows 双击卸载
├─ files/
│  ├─ zh-cn.js             # 运行时翻译器（构建产物，直接使用）
│  └─ zh-cn.css            # 中文字体微调
├─ source/
│  ├─ dict.cjs             # 翻译词典与正则规则
│  ├─ zh-cn.template.js    # 翻译器模板
│  └─ build.cjs            # 重新生成 files/zh-cn.js
├─ screenshots/            # 汉化效果截图
├─ README.md
└─ LICENSE
```

## 声明与许可

- 本仓库为**非官方第三方汉化补丁**，与 LocalMaxxer 作者及 contributors 无关联；LocalMaxxer 名称、图标及相关权利归其原作者所有。
- 补丁基于原项目公开的界面结构制作，原项目为 MIT 许可；本补丁的翻译脚本、词典与文档同样以 **MIT License** 发布，详见 [LICENSE](LICENSE)。
- 仓库不包含 LocalMaxxer 程序本体、模型权重或任何登录凭据。

## 更新日志

- **v0.3.0**（2026-12-29）：首个版本，适配 LocalMaxxer 0.3.0（Windows）；覆盖安装 / 卸载脚本、引导、设置、对话、视频 / 图像 / 任务、技能面板、PIN 弹窗与更新提示。
