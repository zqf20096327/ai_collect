<div align="center">

<img src="./public/mcpx-180.png" width="58" alt="MCP-X" />

# MCP-X · AI 创作工作台

**把几张参考图变成一组镜头，再为短片做一个发布页。**

[在线体验](https://www.mcp-x.com) · [试做一个镜头](#试做一个镜头) · [本地启动](#本地启动) · [API 文档](./API_DOCUMENTATION.md) · [English](./README_EN.md)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/screenshots/home-dark.png">
  <img src="./docs/screenshots/home-light.png" alt="MCP-X 创作首页，可在文案、图片、视频和网页之间切换，并浏览社区精选" width="100%">
</picture>

MCP-X 把图像与视频画布、导演工作台、网页创作和 MCP 工具放在同一个浏览器工作区。这是 **React + TypeScript 前端仓库**。想直接创作，可以打开[在线平台](https://www.mcp-x.com)。想改界面或接入自己的服务，可以从[本地启动](#本地启动)开始。

## 2026 年 12 月 15 日 · 前端大改版

| 画布 · 给整组素材添加生成节点 | 导演工作台 · 逐镜核对脚本、故事板和视频 |
| --- | --- |
| [![画布内两段视频已编组，右侧可添加生图或生视频节点](./docs/screenshots/canvas.png)](./docs/screenshots/canvas.png) | [![导演工作台的分镜脚本、故事板和视频并排显示](./docs/screenshots/director.png)](./docs/screenshots/director.png) |
| **社区精选 · 对照作品读提示词** | **网页创作 · 从描述、参考图或模板开始** |
| [![左侧作品预览，右侧显示作者、提示词和评论](./docs/screenshots/community.png)](./docs/screenshots/community.png) | [![网页创作中的提示词输入框、参考图和灵感模板](./docs/screenshots/web-builder.png)](./docs/screenshots/web-builder.png) |

*点击截图查看大图。截图来自本次前端构建，使用示例内容。[亮色首页](./docs/screenshots/home-light.png) · [暗色首页](./docs/screenshots/home-dark.png)*

- **首页和市场**支持亮暗切换。轮播封面可以暂停，模型可以按名称搜索，分类过多时可滑动或点箭头浏览。常用页面会在导航时提前加载。
- **画布**左侧集中放置框选、直线和画笔，右侧创作助手可展开或收起。图片和视频可以混合编组，取消选中后仍保留外框。平移时，播放按钮与视频同步移动。
- **导演工作台**可以从顶部缩略图定位镜头，逐镜修改描述、重做故事板、预览视频，或从素材库替换图片和片段。
- **网页创作**支持上传 HTML 或 ZIP。更新已上传的网站时可以保留原地址，封面缺失也可以单独重新生成。[部署说明](./APP_BUILD_FEATURE.md)
- **远程 ComfyUI** 可以接入画布、角色与场景、导演工作台。导入 API 工作流后，在模型旁切换生成服务。[配置步骤](./COMFYUI_SETUP.md)

[查看历史更新](./docs/CHANGELOG.md)

## 试做一个镜头

**《远星来信》** · 用一张人物图固定主角，用一张场景图确定光线。

1. 下载仓库里的[宇航员](./public/images/creator-orbit.webp)和[沙海之门](./public/images/hero.webp)。登录后打开 **AI 工作台 → 画布**，上传这两张图。
2. 用左侧框选工具或按住 `Shift` 从空白处拖选，点 **编组**。从橙色外框右侧的 **＋** 拉出 **生视频节点**。
3. 选择支持多图参考的模型，把下面的提示词粘贴到右侧创作助手。也可以选 **生图节点**，先试一张故事板。

> 日落时分，宇航员站在沙丘上。镜头从头盔上的金色倒影缓慢拉远，露出地平线上的巨大圆环。保持橙色宇航服和侧脸特征，风吹起细沙，一镜到底。

参考素材的类型和数量取决于模型。当前 ComfyUI 接入只接受图片参考。生成可能消耗所选服务的额度。

[查看沙海视频样例](./public/images/hero.mp4) · [观看《仙剑奇侠传》](./public/videos/仙剑奇侠传.mp4) · [观看《惊雷1号》](./public/videos/惊雷1号.mp4)

如果这套工作流对你有用，欢迎给 [MCP-X-web](https://github.com/TimeCyber/MCP-X-web) 点个 **Star**。也欢迎在 [Issues](https://github.com/TimeCyber/MCP-X-web/issues) 分享作品、提示词和你想改进的步骤。

## 本地启动

使用 Node.js 22 或 24 和 npm，在终端中运行以下命令。

```bash
git clone https://github.com/TimeCyber/MCP-X-web.git
cd MCP-X-web
npm ci
npm run dev
```

打开 [localhost:3000](http://localhost:3000)。如果端口被占用，以 Vite 输出的地址为准。

**运行范围**　仓库包含前端。登录、项目同步、素材上传和平台生成需要兼容的后端。开发环境默认连接 `http://localhost:6039`。如果后端地址不同，在根目录新建 `.env.local`，填写地址后重启 Vite。

```dotenv
VITE_API_BASE_URL=http://localhost:6039
```

启用 ComfyUI 只切换图像和视频生成服务。它不会提供账号或项目接口。没有后端时，可用 `npm run test:comfyui` 运行模拟服务测试。运行 `npm run build` 可将生产文件构建到 `dist/`。

## 开发与反馈

| 想修改的功能 | 从这里开始 |
| --- | --- |
| 创作首页、模型菜单与作品详情 | [CreatorHubPage](./src/pages/CreatorHubPage.tsx) · [精选组件](./src/components/showcase) |
| 画布、编组和生成节点 | [ImageEditorPage](./src/pages/ImageEditorPage.tsx) · [画布组件](./src/components/image-editor) |
| 视频项目和分镜 | [VideoGenPage](./src/pages/VideoGenPage.tsx) · [StageDirector](./src/components/video-gen/StageDirector.tsx) |
| 网页生成、预览与发布 | [NewAppPage](./src/pages/NewAppPage.tsx) · [网页构建指南](./APP_BUILD_FEATURE.md) |
| 对话、智能体和 MCP | [对话组件](./src/components/chat) · [智能体市场](./src/pages/AgentPage.tsx) · [MCP 市场](./src/pages/McpPage.tsx) |
| 接口、主题与路由 | [API 文档](./API_DOCUMENTATION.md) · [主题](./src/styles/theme.css) · [路由](./src/routeModules.ts) · [测试](./tests) |

欢迎提交 Pull Request。界面改动请附上前后截图。报告问题时，请提供页面路径、浏览器、操作步骤和预期结果，并隐去账号、密钥和私有素材。

<details>
<summary>后端开源计划与开发者交流群</summary>

后端代码单独维护。项目公布的开源目标为 GitHub 达到 **1,000 Stars**，同时微信交流群达到 **300 名真实开发者**。后端技术栈包括 Spring Boot、MySQL 和 Redis。

扫码加入 MCP-X 技术交流群。新用户活动和生成额度以平台当期说明为准。

<img src="./public/images/wechat-group-qrcode.jpg" alt="MCP-X 微信交流群" width="180" />

</details>

## 许可与联系方式

请阅读 [LICENSE](./LICENSE) 中的 Apache 2.0 正文和附加商业使用条款。商业授权及其他咨询请联系 [ganyizhi@timecyber.com.cn](mailto:ganyizhi@timecyber.com.cn)。

> ⚠️ 本项目已注册软著，**MCP-X** 为注册商标。采用 Apache License 2.0 开源协议，保留所有商标和著作权。未经授权禁止商业使用，尊重知识产权，共同维护开源生态。
