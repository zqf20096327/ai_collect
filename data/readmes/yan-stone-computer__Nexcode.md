# NexCode

<img src="app/apps/web/public/logo.svg" width="80" height="80" alt="NexCode">

NexCode 是本地优先的智能体工作台。它把模型路由、文件和知识库、长期记忆、工作流、桌面控制与逐步审批放在一起。

[正式官网](https://yan-stone-computer.github.io/nexcorework-site/) · [Windows 3.0.0 下载](https://github.com/yan-stone-computer/nexcorework-site/releases/tag/v3.0.0) · [原多模态技能说明](MULTIMODAL.md) · [许可证](LICENSE)

## 从源码运行

使用 Node.js 22.13 或更高版本。在 Windows 上使用 PowerShell 7。

```text
cd app
npm ci
npm run web
```

桌面壳入口是 `npm run desktop`。首次使用时可在设置中连接本地模型，或为支持的远程模型配置自己的 API 密钥。前端构建、类型检查和集成测试使用 `npm run check`。

## 本次合并

- [应用源码](app/)包含 Web、Electron、Node.js 运行时、Android 工程及 Rust 原型源码。桌面规划可排练、通过语义操作在后台执行、驱动前台或引导用户。跨会话“需要你”集中处理操作和共享授权。
- [多模态技能](SKILL.md)保留根目录的 Agent Skill 入口、Python CLI、集成和资源。安装方式见 [MULTIMODAL.md](MULTIMODAL.md)。
- 独立工具保留各自的公开接口、许可和测试。电脑控制独立包已同步 NexCode 3.0.0 的滚动和控件观察能力。下表记录合并快照及应用对应入口。
- [官网](website/)保留静态源码。现有 GitHub Pages 继续提供官网和 Android 下载。Windows 安装包通过 GitHub Releases 发布。

| 项目 | 能力 | 应用入口或官网 | 合并基线 |
| --- | --- | --- | --- |
| [NexcoreAgent](projects/NexcoreAgent/) | 智能体框架 | [应用内对应入口](app/packages/core/runtime.ts) | `c3114bad5ac05147bce5c8f26c786118b6a1281f` |
| [NexcoreCtrlComputer](projects/NexcoreCtrlComputer/) | 电脑控制与可验证回执 | [应用内对应入口](app/packages/ctrlcomputer) | `7a6efdf01a3a5c9dbad00b51d309aded0e4f47fb` |
| [NexcoreFileRead](projects/NexcoreFileRead/) | 本地文档解析 | [应用内对应入口](app/packages/core/file-read.ts) | `ce7d9b33eabf59ce1683946385b369b98beb6bb8` |
| [NexcoreMemory](projects/NexcoreMemory/) | 持久记忆与检索 | [应用内对应入口](app/packages/core/memory.ts) | `154a1737caa96a229768d7abf66c29d4a927949e` |
| [NexcoreToolGuard](projects/NexcoreToolGuard/) | 工具审批、预算与失败熔断 | [应用内对应入口](app/packages/core/runtime.ts) | `61753990bc6a1a2eb6e1cf425e2e78a712b8896f` |
| [NexcoreVision](projects/NexcoreVision/) | OCR、CNN 和视觉模型证据 | [应用内对应入口](app/packages/core/vision.ts) | `b8fa979a053c38a7e7e983567ad03f12aff37c06` |
| [nexcore-context-governor](projects/nexcore-context-governor/) | 上下文预算和压缩 | [应用内对应入口](app/packages/context) | `b4a86f9a1aed8ed63eb89b5d46555bd89738daee` |
| [NexCode 官网](website/) | 静态官网、Android 下载说明与资源 | [正式站点](https://yan-stone-computer.github.io/nexcorework-site/) | [6d51a9d](https://github.com/yan-stone-computer/nexcorework-site/commit/6d51a9dfad892120f4307c0fdf017e8a77cc375d) |

## 发布边界

公开源码保留应用、工具与前端实现，按各目录原有 LICENSE 和 NOTICE 分发。公开快照排除了本机数据库、共享与个人凭据、会话和工作区、录制的请求样本、内部材料及安装二进制。构建时的外部模型、OCR 或自动化后端按各自的条款安装或配置。

freefall 和 Alma 的已接入能力及计划见 [应用融合进度](app/README.md#融合进度)。Android 官网上已发布的安装版本为 2.5.9。
