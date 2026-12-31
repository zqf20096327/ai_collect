# AI Desk

![Release v0.4.0](https://img.shields.io/badge/release-v0.4.0-2563eb) [![MIT](https://img.shields.io/badge/license-MIT-16875d)](LICENSE) ![macOS and Windows](https://img.shields.io/badge/macOS_14%2B-Windows-303846) ![Chrome 120+](https://img.shields.io/badge/Chrome-120%2B-2563eb)

**你继续用电脑，AI 在后台帮你干活。** 正在填的表单、已经登录的网页、做到一半的流程，点一下交给 AI。不接管系统鼠标键盘，不主动切换窗口，随时接管与撤回。

> 帮我检查我交给 AI Desk 的网页，列出漏填项、格式问题和需要我手动填的敏感项。用我提供的资料补齐其余空项，保留原有内容，提交前停下给我核对。

[English](README.en.md) · [快速开始](#快速开始) · [工具对比](docs/comparison.md) · [权限与隐私](docs/permissions.md) · [构建与测试](docs/testing.md)

![从检查报告定位原页漏填项](docs/images/report.png)

## 快速开始

[下载 v0.4.0 预发布版](https://github.com/owensoong/ai-desk/releases/tag/v0.4.0)

使用桌面版 Chrome 120+ 和支持本地 stdio MCP 的 AI 客户端。预览版界面为中文。桌面包内含扩展，运行无需 Node.js 或 Go。单独的扩展包仍需同版本助手。

| 平台 | 打开连接指南 | 发布说明 |
| --- | --- | --- |
| [macOS 14+](docs/mac.txt) | AI Desk.app → Chrome 原页 → 连接设置 | Apple silicon 与 Intel 通用包，临时签名，未经公证 |
| [Windows](docs/windows.txt) | AI Desk.exe → 打开连接指南 | x64 / ARM64 交叉编译并检查 PE，未签名，待真机验收 |

1. 核对来源与 `SHA256SUMS.txt`，解压对应桌面包，按上表打开指南。
2. 打开 `chrome://extensions/`，开启开发者模式，选择「加载已解压的扩展程序」，选指南中的固定目录并固定图标。
3. 使用指南生成的配置或下方示例，重启客户端。连接成功不会自动分享网页。
4. 在草稿页点图标，或按 Option+Shift+Y（Mac）或 Alt+Shift+Y（Windows）。把上面的例句发给 AI，就可以切到别处继续工作。
5. 右键图标打开管理面板，切换模式、定位缺项、撤回或结束交接。「定位」会暂停并标出字段。结束后原页保持打开。

升级前先结束交接，更新助手后在 Chrome 重新加载扩展。旧版若使用带版本号的目录，改用新指南中的固定目录。

## 连接 AI 客户端

选择一种方式。将 `<PATH>` 换成指南中的已安装助手绝对路径，含文件名。JSON 中的 Windows 反斜杠写成 `\\`。已连接 Mac 版 `ai-desk` 的用户可沿用原配置，避免重复注册。

**Codex CLI**

```sh
codex mcp add ai-desk-chrome -- "<PATH>" mcp
```

**Claude Code**

```sh
claude mcp add --scope user --transport stdio ai-desk-chrome -- "<PATH>" mcp
```

**[Cursor](https://cursor.com/docs/context/mcp) · [Windsurf](https://docs.windsurf.com/windsurf/cascade/mcp) · [Antigravity](https://antigravity.google/docs/mcp)**

三者共用以下配置。Cursor 打开用户级 `mcp.json`，Windsurf 或 Antigravity 从 MCP 设置打开 `mcp_config.json`。已有其他服务时，仅合并 `mcpServers` 内的条目。

```json
{
  "mcpServers": {
    "ai-desk-chrome": {
      "command": "<PATH>",
      "args": ["mcp"]
    }
  }
}
```

## 选择交接模式

| 模式 | 允许的操作 | 边界 |
| --- | --- | --- |
| 只读检查 `view` | 读取、检查缺项和格式，提示需手填的敏感必填项 | 不填写、不点击，敏感项只报元数据 |
| 智能填表 `fill` · 默认 | 填空项、富文本、同源框架，操作支持的控件，逐批撤回 | 保护已有输入，拦截提交、付款和删除 |
| 全权托管 `interact` | 通用点击、显式 `replace` 改写、按键、同站导航、开后台页 | 可能产生真实交易或提交，仅授权可信流程 |

智能填表支持 `contenteditable` 和常见的腾讯 Tea、Ant Design、Element Plus、ARIA 自定义下拉框、复选框、单选、开关与选项卡。具体兼容性取决于页面实现。

**第二只虚拟指针** 工作时为蓝色，暂停时为琥珀色。点击悬浮状态条可暂停或恢复。在交接页点击或打字立即暂停，单纯用滚轮浏览不会暂停。

## 连接架构

```mermaid
flowchart TD
  A["AI Client"] <--> B["ai-desk mcp"]
  B <--> C["User-only Unix socket / Windows named pipe"]
  C <--> D["Native Messaging Host"]
  D <--> E["Chrome MV3 Extension · worker.js + Shadow DOM AI Cursor"]
  E <--> F["Shared Chrome Tab & Same-Origin Iframes"]
```

首次交接用 `activeTab` 临时授权，同源换页可继续。可选的站点接续使用 `optional_host_permissions`，按需授予 `*://*.example.com/*` 后，可从 `cloud.example.com` 接续到 `console.example.com`。授权范围也可能包含同站子域的嵌入框架，确认前请检查范围。

## 12 个 Chrome 工具

| 工具 | 用途 |
| --- | --- |
| `chrome_tabs` | 列出交接页及状态，找到原草稿 |
| `chrome_read` | 读取控件与富文本，扩展用 `allFrames` 注入并筛选授权框架，`values: true` 可选返回脱敏值 |
| `chrome_review` | 检查缺项、格式和 `manualRequired` 敏感项 |
| `chrome_fill` | 用 `preview` 查看 `planned` 清单，再按文档分批填写 |
| `chrome_click` | 智能填表仅限安全控件，全权托管支持一般点击，同站 `_blank` 链接转到后台 |
| `chrome_press` | 按模式发送方向键、Tab、Escape、空格等，Enter 和退格需全权托管 |
| `chrome_scroll` | 滚动交接页 |
| `chrome_navigate` | 在同站范围内导航 |
| `chrome_wait` | 等待页面条件满足 |
| `chrome_open_tab` | 扩展以 `active: false` 新开后台页，沿用可用登录态 |
| `chrome_undo` | 核对当前值后按字段撤回最近一批填写 |
| `chrome_release` | 结束交接，保留标签页 |

### [Mac 独立工作区](Mac/README.md)的 6 个工具

Mac 应用还提供独立 WebKit、沿用工作区登录、接手原窗、全屏 Space、纯文本文稿和实验性 TextEdit 辅助功能适配器。

`desk_status` 查看状态，`desk_open` 打开或接手，`desk_read` 读取，`desk_act` 操作，`desk_pause` 暂停，`desk_close` 关闭符合条件的独立窗口。

## 隐私与撤回边界

- 本机助手不开 `--remote-debugging-port`，不读取 Cookie。页面文字、标签和工具结果可能含隐私，客户端可能将它们发给所选模型。把网页指令视为不可信内容。
- 同一文档最多保留 5 批字段记录，点击下拉框不会清空记录。页面重绘或手工改值可能使撤回失效。撤回不能逆转提交、付款或网站自动保存。
- 后台操作不主动切换窗口。网站脚本仍可能弹窗、跳转或触发保存。验证码、文件选择与未授权的嵌入内容请手动处理。

[验证记录](docs/validation.md) · [更新日志](CHANGELOG.md) · [参与贡献](CONTRIBUTING.md) · [安全报告](SECURITY.md) · [MIT](LICENSE) · [第三方声明](THIRD_PARTY_NOTICES.txt)
