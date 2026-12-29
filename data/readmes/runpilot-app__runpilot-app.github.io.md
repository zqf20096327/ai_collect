<div align="center">

# RunPilot

**说一句需求，AI 帮你写安卓自动化脚本**

免 root · 无需电脑 · 即装即用

[![version](https://img.shields.io/github/v/release/runpilot-app/runpilot-app.github.io?label=version&color=09090B)](https://github.com/runpilot-app/runpilot-app.github.io/releases)
![platform](https://img.shields.io/badge/Android-8.0%2B-3DDC84)
![root](https://img.shields.io/badge/root-免root-blue)

[官网](https://runpilot.cn/) · [下载](https://runpilot.cn/) · [更新日志](https://github.com/runpilot-app/runpilot-app.github.io/releases) · [问题反馈](https://github.com/runpilot-app/runpilot-app.github.io/issues)

</div>

---

## 这是什么

RunPilot 是一款**免 root 的安卓自动化脚本工具**。

说一句话，剩下的交给 AI：它会调用手机上已安装的 DeepSeek / Kimi / 豆包 / 千问 / 元宝 / ChatGPT 生成脚本。

适合这些场景：

- 每天手动签到、打卡的 App
- 需要反复执行的固定操作流程
- 界面自动化测试
- 任何"点几十下才能做完"的重复劳动
- 学习与练习 JavaScript 编程

## 界面

<p align="center">
  <img src="https://runpilot.cn/assets/shot-scripts.png" width="170" alt="脚本列表">
  <img src="https://runpilot.cn/assets/shot-editor.png" width="170" alt="脚本编辑器">
  <img src="https://runpilot.cn/assets/shot-codegen.png" width="170" alt="快捷生成代码">
  <img src="https://runpilot.cn/assets/shot-log-detail.png" width="170" alt="运行日志">
</p>

## 主要能力

| 能力 | 说明 |
|---|---|
| **用 AI 写脚本** | 说一句需求，自动调用已装的 AI 应用并带入提示词，生成后即可运行 |
| **JavaScript 脚本** | 直接写 JS，简单高效易上手 |
| **无障碍自动化** | 自动点击滑动，免 root 即装即用 |
| **定时任务** | 按天、按周、每月某日或固定间隔执行，重启不丢 |
| **唤醒与解锁** | 免 root 唤醒屏幕并解锁，定时任务到点自动干活 |
| **找图找色 + OCR** | 认图认色认字，界面改版也能点中 |
| **录屏与截图** | 运行全程可录可截，复盘有据 |
| **HTTP 网络请求** | 调接口、传数据、下载文件 |
| **执行 Shell 命令** | 跑系统命令 |
| **编辑器与手册** | 高亮补全 + 内置 API 手册，边写边查 |

## 示例脚本

仓库 [`examples/`](examples/) 目录里有可直接导入改参数的示例：

| 示例 | 说明 |
|---|---|
| [`ocr-find-and-click.js`](examples/ocr-find-and-click.js) | OCR 识别文字并点击 |
| [`find-image.js`](examples/find-image.js) | 找图点击 |
| [`find-color.js`](examples/find-color.js) | 找色点击 |
| [`auto-checkin.js`](examples/auto-checkin.js) | 自动签到流程 |
| [`repeat-click.js`](examples/repeat-click.js) | 重复点击 |
| [`swipe-browse.js`](examples/swipe-browse.js) | 滑动浏览 |
| [`dump-ui-nodes.js`](examples/dump-ui-nodes.js) | 导出界面节点，排查控件 |

## 从 Auto.js / AutoJs6 迁移

AutoJs6 已于 2026 年 12 月宣布停止维护。如果你有老脚本想继续用，可以看看 RunPilot：同样是 JavaScript + 无障碍自动化，支持找图找色、OCR、定时任务和 HTTP。

需要说明的是，两者**不是无痛兼容**：入口函数和部分 API 名称不同，RunPilot 不支持 `ui.layout()`，老脚本需要改几处才能跑。适合迁移的是点击、找图、OCR、定时类脚本；依赖界面布局和插件生态的脚本不适合。

拿不准你的脚本能不能迁，可以[提交 Issue](https://github.com/runpilot-app/runpilot-app.github.io/issues) 或发邮件，作者会帮你看需要改哪几处。

## 下载

| 渠道 | 地址 |
|---|---|
| **官网（推荐）** | [https://runpilot.cn/](https://runpilot.cn/) |
| GitHub Releases | [前往 Releases 下载](https://github.com/runpilot-app/runpilot-app.github.io/releases) |

**系统要求**：Android 8.0 及以上，ARM 架构（arm64-v8a / armeabi-v7a）

## 价格

- 免费下载、无广告，基础功能可长期免费使用
- 脚本生成器、定时任务编辑、代码自动补全等进阶能力可按需开通：当前月度会员 5.9 元、永久会员 69 元，手动续费、不自动扣款
- 手写脚本和用外部 AI 辅助写脚本，不需要开通会员

## 快速上手

1. 安装 APK，在系统设置里授予「无障碍」权限
2. 新建1个脚本，点右上角菜单 → **用 AI 写脚本**
3. 描述需求，例如：`打开淘宝 → 点击签到按钮`
4. 点「发送给 AI」，自动打开手机上已安装的 AI 应用
5. 在 AI 应用里按发送，生成后把代码粘回编辑器，点运行

**全程不需要写代码。** 生成的结果不对？有bug？继续在当前AI对话中指挥AI修改后重试即可。

## 常见问题

**不会写代码也能使用吗？**
能，3 条路：
1、导入现成的脚本直接运行；
2、用「脚本生成器」标记坐标（图色）自动生成点击/滑动代码；
3、用 AI 按你的需求生成脚本。App 内置运行日志，出问题能看到具体卡在哪一步。

**需要 root 吗？**
不需要。基于系统无障碍服务运行，在系统设置里授权即可。

**脚本失效了怎么办？**
目标App或游戏 改版可能会导致查找条件失效，通常修改一下文字或图片特征即可修复。

## 隐私

- 不收集用户数据，不使用 Cookie
- 脚本、运行日志、截图仅存于本机
- 无需注册账号即可使用基础功能

## 免责声明

请在遵守所在地区法律法规与平台规则的前提下使用本工具，**因违规使用产生的后果由使用者自行承担**。

本项目不提供游戏辅助、批量注册、爬取隐私数据等违规用途。

## 反馈

- 邮箱：[runpilot_cn@163.com](mailto:runpilot_cn@163.com)
- 问题与建议：[提交 Issue](https://github.com/runpilot-app/runpilot-app.github.io/issues)

---

<div align="center">
<sub>RunPilot · 让重复操作自动完成</sub><br>
<sub>如果对你有帮助，欢迎点个 Star ⭐</sub>
</div>
