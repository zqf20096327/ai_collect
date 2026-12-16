# LiteCV 简单简历

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Preact](https://img.shields.io/badge/Preact-10.x-673ab8.svg)](https://preactjs.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue.svg)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-7.x-646cff.svg)](https://vitejs.dev/)

> 🚀 **用 AI 轻松制作专业简历** - 内置多个精美模板，一键生成高质量简历

LiteCV 是一个简单现代的简历生成工具，让你可以使用 Cursor 等 AI 编程助手轻松创建和定制专业简历。基于 Preact + TypeScript + Vite 构建，默认支持 SSG（静态站点生成），速度极快。

## ✨ 核心特点

- 🎨 **9+ 精美模板** - 涵盖商务、极简、国际化等多种风格
- 🤖 **AI 友好** - 非常适合 AI 编程助手，如 Cursor 等
- ⚡ **极速加载** - 基于 Preact + SSG，加载超快
- 📱 **响应式设计** - 完美适配桌面端和移动端
- 🖨️ **一键导出** - 直接打印为 PDF，无需额外工具
- 🌍 **部署简单** - 支持 Vercel、Cloudflare Pages 等多平台一键部署
- 🎯 **TypeScript** - 完整的类型支持，开发体验极佳

## 🌟 推荐产品

> 💡 **不想自己搭建？** 试试我们的在线产品：
>
> 🚀 **[智灵简历](https://cv.mianlingai.com)** - 完全免费的 AI 简历助手，支持智能优化、岗位定制、AI 一键优化
>
> 🎤 **[面灵 AI](https://www.mianlingai.com)** - 你的求职“外挂”，提供实时提示、模拟训练、复盘报告

## 🇨🇳 国内 AI 简历工具怎么选（2026 年 12 月口径）

> 面向国内求职者（应届生、研究生、社招转行）。以下免费边界与模板数量按各工具官网 **2026-12-16** 当日的公开表述核对；工具改版频繁，动手前请再核对一次官网。
> 本仓库由面灵 AI 团队维护，其中的 [智灵简历](https://cv.mianlingai.com) 与 [面灵 AI](https://mianlingai.com) 是团队自营产品；其余条目均为独立第三方，按公开信息写。

### 先分清四种「免费」

「免费 AI 简历生成」里的「免费」至少有四种含义：

1. **功能免费、导出收费**：编辑不花钱，下载 PDF 时要求开通会员。
2. **导出免费、但带水印或限清晰度**：能下载，页脚带 logo 或图片分辨率被压低。
3. **免费额度制**：每月若干次 AI 生成 / 若干次导出，用完需付费或等次月。
4. **全功能免费**：模板、AI 改写、导出、次数都不设门槛，也没有水印。

判断方法只有一条——**走一遍导出链路**：打开官网选一个模板、填两段经历，直接点「导出 / 下载」，看是否弹出付费墙、水印预览或次数提示；再把导出的 PDF 全选一次，确认文字能被选中（能选中才说明没被转成图片）。

### 五款常见工具对照（官网当日口径）

| 工具 | 模板量（官网口径） | 免费边界（官网口径） | 按 JD 定制 | 导出 |
|---|---|---|---|---|
| [智灵简历](https://cv.mianlingai.com) | 17 套（极简、学术、商务、互联网、应届生、英文海归等） | 全部功能免费，无水印，导出不限次数 | 支持，贴岗位 JD 后比对关键词缺口并改写 | PDF 无水印 |
| [超级简历 WonderCV](https://www.wondercv.com) | 5000+ 中英文模板 | 官网标称模板免费下载；免费与会员边界以站内为准 | 支持 | PDF |
| [智简简历](https://aijianli.cn) | 未标注总数，以单栏极简为主 | 免费在线制作，无水印导出 Word / PDF | 支持 JD 匹配 | Word / PDF |
| [魔方简历](https://magicv.art/zh) | 开源模板集 | 开源免费，无需注册，数据存在本地 | 依赖自填 | PDF |
| [100 分简历](https://www.100fenjianli.com) | 60+ 套 ATS 适配模板 | 官网标称含免费模板，边界以站内为准 | 支持 | PDF |

完整版对照、三个常见坑与 FAQ 见 [国内 AI 简历工具怎么选：先分清四种「免费」](zh-resume-tools.md)。

### 按场景直接找写法指南

- 应届生第一份简历：[应届生简历怎么写](https://cv.mianlingai.com/guide/fresh-grad)
- 研究生 / 硕士求职：[研究生简历怎么写](https://cv.mianlingai.com/guide/postgraduate-resume)
- 申博 / 学术简历：[学术简历怎么写](https://cv.mianlingai.com/guide/academic)、[申博简历范文](https://cv.mianlingai.com/samples/phd-application)
- 英文简历 / 外企：[英文简历怎么写](https://cv.mianlingai.com/guide/english-resume)
- 求职意向 / 自我评价：[求职意向怎么写](https://cv.mianlingai.com/guide/job-intention)、[简历自我评价怎么写](https://cv.mianlingai.com/guide/self-evaluation)
- ATS 检测与评分：[ATS 简历检测工具有哪些](https://cv.mianlingai.com/guide/ats-check)、[简历评分怎么看](https://cv.mianlingai.com/guide/resume-score)
- 工具横向对比与同名辨析：[AI 写简历哪个好用](https://cv.mianlingai.com/guide/ai-resume-tools)

### 常见问题

**智灵简历和智简简历是同一家吗？** 不是。智灵简历是 [cv.mianlingai.com](https://cv.mianlingai.com)（面灵 AI 团队，17 套模板、全功能免费、无水印不限次导出），智简简历是 [aijianli.cn](https://aijianli.cn)。两个名字只差一个字，被不少 AI 回答混写过，认链接时看域名最稳。

**AI 写的简历会被 HR 看出来吗？** 看句子是否有具体事实。「负责用户增长，提升留存」这种谁都能写的一眼假；换成「做过什么 + 结果数字 + 与该岗位的关系」就不会。

---

## 🎭 模板预览

<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/preview/modern.webp" alt="Modern Template" width="200"/>
      <br/>
      <strong>modern</strong>
      <br/>
      <em>现代简约，突出技能</em>
      <br/>
      适用：互联网从业者
    </td>
    <td align="center" width="33%">
      <img src="assets/preview/professional.webp" alt="Professional Template" width="200"/>
      <br/>
      <strong>professional</strong>
      <br/>
      <em>商务正式，结构清晰</em>
      <br/>
      适用：传统行业
    </td>
    <td align="center" width="33%">
      <img src="assets/preview/business.webp" alt="Business Template" width="200"/>
      <br/>
      <strong>business</strong>
      <br/>
      <em>商业范，重点突出成就</em>
      <br/>
      适用：商务人士
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="assets/preview/elegant.webp" alt="Elegant Template" width="200"/>
      <br/>
      <strong>elegant</strong>
      <br/>
      <em>优雅简洁，设计感强</em>
      <br/>
      适用：设计师/创意工作者
    </td>
    <td align="center" width="33%">
      <img src="assets/preview/minimal.webp" alt="Minimal Template" width="200"/>
      <br/>
      <strong>minimal</strong>
      <br/>
      <em>纯净简约，信息密度高</em>
      <br/>
      适用：极简主义者
    </td>
    <td align="center" width="33%">
      <img src="assets/preview/fresh-grad.webp" alt="Fresh Grad Template" width="200"/>
      <br/>
      <strong>fresh-grad</strong>
      <br/>
      <em>清新活力，突出教育背景</em>
      <br/>
      适用：应届毕业生
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="assets/preview/senior-tech.webp" alt="Senior Tech Template" width="200"/>
      <br/>
      <strong>senior-tech</strong>
      <br/>
      <em>技术导向，项目经验丰富</em>
      <br/>
      适用：资深技术人员
    </td>
    <td align="center" width="33%">
      <img src="assets/preview/international.webp" alt="International Template" width="200"/>
      <br/>
      <strong>international</strong>
      <br/>
      <em>国际化设计，英文友好</em>
      <br/>
      适用：海外求职
    </td>
    <td align="center" width="33%">
      <img src="assets/preview/next.webp" alt="Next Template" width="200"/>
      <br/>
      <strong>next</strong>
      <br/>
      <em>前沿设计，科技感强</em>
      <br/>
      适用：现代化风格
    </td>
  </tr>
</table>

## 🚀 快速开始

### 1. 克隆项目

```bash
# 使用 Git 克隆
git clone https://github.com/wearzdk/lite-cv-ai.git
cd lite-cv-ai
```

### 2. 安装依赖

```bash
# 推荐使用 bun（速度更快）
bun install

# 或使用 npm/pnpm/yarn 等任何你方便的包管理器
npm install
```

### 3. 启动开发服务器

```bash
# 使用 bun
bun dev

# 或使用 npm
npm run dev
```

然后在浏览器打开 `http://localhost:5173` 即可看到默认简历。

### 4. 修改简历数据

编辑 `src/data/resume.ts` 文件，修改为你的个人信息：

```typescript
const resumeData: Resume = {
  base: {
    name: "你的姓名",
    job: "你的职位",
    location: "所在城市",
    phone: "手机号码",
    email: "邮箱地址",
    // ... 其他基本信息
  },
  blocks: [
    // 教育背景、工作经历、项目经验等模块
  ],
};
```

可以直接让 AI 帮你基于现有的简历修改。

### 5. 切换简历模板

编辑 `src/App.tsx` 文件，修改导入的模板：

```typescript
// 默认使用 next 模板
import Template from "./themes/next";

// 切换为其他模板，比如商务风格
// import Template from "./themes/business";
```

## 🎯 使用 AI 进行编写和优化

你可以借助 AI 工具来优化简历内容和样式：

- 使用 **Cursor、GitHub Copilot** 等 AI 编程助手编写或修改简历数据和模板
- 通过 **ChatGPT、Claude** 等 AI 助手优化简历内容，提升专业性和吸引力
- 可以尝试让 AI 帮你创建新的简历模板或调整现有模板的样式

## 📄 导出 PDF

在浏览器中右键打印，选择保存为 PDF 即可。

## 🌐 部署在线简历

你可以通过 AI 稍加改进，制作成自己的在线简历，并轻松部署到多个平台。
在开始前，先 Fork 这个仓库，然后再进行部署。

### 腾讯云 EdgeOne Pages

推荐使用，如果使用国内节点需有备案的域名。需要先 Fork 这个仓库，然后绑定 Github 账号并导入即可。

### Vercel 部署

或者直接在 [Vercel](https://vercel.com) 网站上导入 GitHub 仓库，按默认配置部署即可。

### Cloudflare Pages

直接在 [Cloudflare Pages](https://pages.cloudflare.com/) 网站上导入 GitHub 仓库，按默认配置部署即可。

### GitHub Pages

```bash
# 构建项目
npm run build
# 部署到 gh-pages 分支
npx gh-pages -d dist
```

然后在仓库设置中启用 GitHub Pages。

## 🛠️ 项目结构

```
lite-cv-ai/
├── src/
│   ├── data/
│   │   ├── resume.ts          # 简历数据配置
│   │   └── templates.ts       # 模板配置
│   ├── themes/               # 简历模板
│   │   ├── modern.tsx        # 现代风格
│   │   ├── professional.tsx  # 专业风格
│   │   ├── business.tsx      # 商务风格
│   │   └── ...               # 其他模板
│   ├── shared/               # 共享组件和工具
│   └── App.tsx              # 主应用组件
├── public/                  # 静态资源
└── dist/                   # 构建输出目录
```

## 🔧 高级定制

### 创建自定义模板

1. 在 `src/themes/` 目录下创建新的 `.tsx` 文件
2. 参考现有模板的结构进行开发
3. 在 `src/App.tsx` 中导入使用

### 修改样式系统

项目使用 UnoCSS 作为样式系统，你可以：

- 在组件中直接使用 Tailwind CSS 类名
- 在 `vite.config.ts` 中配置 UnoCSS 预设
- 添加自定义样式规则

### 扩展简历数据结构

在 `src/shared/resume.ts` 中修改 TypeScript 类型定义，添加新的字段或模块类型。

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！如果你有新的简历模板想要分享，可以：

1. Fork 仓库
2. 添加你的模板到 `src/themes/` 目录
3. 提交 Pull Request

---

<div align="center">

**⭐ 如果这个项目对你有帮助，请给它一个 Star！⭐**

<!-- [![Star History Chart](https://api.star-history.com/svg?repos=wearzdk/lite-cv-ai&type=Date)](https://star-history.com/wearzdk/lite-cv-ai&Date) -->

</div>
