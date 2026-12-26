# Paper2Gal

**让论文变成一场浪漫的冒险** — 将学术论文转化为互动式视觉小说（Galgame），通过可爱的 AI 角色以对话形式讲解论文内容。

![Paper2Gal](https://img.shields.io/badge/version-1.0.0-pink)
![Python](https://img.shields.io/badge/Python-3.10+-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.104+-green)
![Open Source](https://img.shields.io/badge/Open_Source-Yes-success)

> **本项目是 [Paper2Gal](https://github.com/Paper2Gal/Paper2Gal) 的开源复刻版本。**
>
> 原版 Paper2Gal 是一款创新的论文讲解工具，但其闭源架构和固定 API 限制了本地化部署。本项目采用**前后端分离架构**，支持**自定义 LLM 模型**，让任何人都能在本地运行它成为现实。同时，我们也对**UI 视觉效果**和**性能**进行了优化。

## 功能特性

### 核心功能
- **论文解析**：支持 PDF、DOCX、TXT 等多种格式上传与解析
- **剧本生成**：利用 LLM 将论文内容转化为 Galgame 风格的对话剧本
- **互动讲解**：包含分支选项、问答互动的沉浸式学习体验
- **角色系统**：内置多个可爱的讲解角色，支持自定义角色

### AI 功能
- **课堂提问**：随时向 AI 角色提问，获得针对性解答
- **精读模式**：结合 PDF 图表深度解析论文
- **TTS 语音**：支持 Edge TTS 和 OpenAI TTS 多后端语音播报
- **黑板模式**：关键公式和定义实时展示在黑板区域

### 用户体验
- **液态玻璃 UI**：增强版毛玻璃视觉效果，含色散、菲涅尔反射、自发光
- **自动存档**：游戏进度自动保存，随时恢复
- **背景音乐**：支持自定义 BGM
- **LaTeX 公式渲染**：完美支持数学公式显示

## 快速开始

### 环境要求
- Python 3.10+
- 现代浏览器（Chrome/Edge/Firefox）

### 安装运行

```bash
# 克隆项目
git clone https://github.com/yourusername/Paper2Gal.git
cd Paper2Gal

# 安装依赖
pip install -r requirements.txt

# 运行启动器（推荐）
python run.py

# 或直接启动服务器
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

启动后自动打开浏览器访问 `http://127.0.0.1:8000`

### 配置 API

首次使用需要在**设置**页面配置 OpenAI 兼容 API：

1. 点击右上角 **设置** 按钮
2. 填写 API Base URL（如 `https://api.openai.com/v1`）
3. 填写 API Key
4. 选择剧本生成模型和论文处理模型
5. 保存设置

> 支持所有 OpenAI 兼容的 API 服务（如 DeepSeek、智谱、本地 Ollama 等）

## 使用指南

### 基本流程

1. **上传论文**：在主界面点击「开始」，上传 PDF/DOCX/TXT 文件
2. **选择选项**：
   - 选择讲解角色（默认：辉夜露卡）
   - 选择场景背景
   - 选择输出语言
   - 是否开启精读模式/黑板模式
3. **生成剧本**：点击「生成」，等待 AI 生成讲解剧本
4. **开始学习**：在游戏界面中阅读论文讲解，参与互动问答

### 界面说明

| 按钮 | 功能 |
|------|------|
| 🏠 主页 | 返回主菜单 |
| ◀ 回退 | 回退到上一段对话 |
| ▶ 自动 | 开启/关闭自动播放 |
| ❓ 提问 | 打开课堂提问面板 |

### 快捷键

| 按键 | 功能 |
|------|------|
| `空格` / `Enter` | 推进对话 |
| `Backspace` / `←` | 回退对话 |
| `Esc` | 返回主菜单 |

## 项目结构

```
Paper2Gal/
├── backend/              # 后端服务
│   ├── main.py           # FastAPI 应用入口
│   ├── config.py         # 配置常量
│   ├── models/           # 数据模型
│   ├── routers/          # API 路由
│   └── services/         # 业务逻辑
├── frontend/             # 前端资源
│   ├── index.html        # 入口页面
│   ├── css/              # 样式文件
│   └── js/               # JavaScript 模块
├── static/               # 静态资源
│   ├── backgrounds/      # 场景背景图
│   ├── bgm/              # 背景音乐
│   └── characters/       # 角色资源
├── run.py                # 启动脚本
└── requirements.txt      # Python 依赖
```

## 技术栈

| 层级 | 技术 |
|------|------|
| 后端 | Python, FastAPI, SQLite, PyMuPDF |
| 前端 | HTML, Tailwind CSS (CDN), Vanilla JS |
| AI | OpenAI API, Edge TTS |
| UI | 液态玻璃风格 (Glassmorphism) |

## 开发文档

详细的开发文档请参阅 [.repowiki](./.repowiki) 目录：

- [项目概述](./.repowiki/01-overview.md)
- [架构设计](./.repowiki/02-architecture.md)
- [前端组件](./.repowiki/03-frontend.md)
- [后端 API](./.repowiki/04-backend-api.md)
- [数据模型](./.repowiki/05-data-models.md)
- [服务层](./.repowiki/06-services.md)

## 许可证

Apache-2.0

## 致谢

本项目复刻自 [Paper2Gal](https://github.com/Paper2Gal/Paper2Gal)，感谢原作者带来的创新理念和优秀的产品设计。

### 本项目的主要改进

| 特性 | 原版 Paper2Gal | 本项目 |
|------|----------------|--------|
| 架构 | 前后端耦合 | **前后端分离**（FastAPI + SPA） |
| 模型 | 固定 API | **支持自定义模型**（OpenAI 兼容） |
| 部署 | 云端服务 | **本地运行**（数据本地存储） |
| UI | 液态玻璃风格 | **液态玻璃风格**（Glassmorphism + 色散 + 菲涅尔 + 自发光） |
| 精读 | 无 | **支持 PDF 图表深度解析** |
| 角色 | 固定角色 | **可自定义角色** |

### 核心优化

- **架构优化**：采用 FastAPI + SQLite 的轻量级后端，配合单页应用前端，部署简单
- **性能优化**：异步 I/O 处理、缓存策略、任务并发控制
- **UI 优化**：液态玻璃效果、SVG 滤镜折射与色散、菲涅尔反射、自发光、粉色主题色
- **可扩展性**：支持 DeepSeek、智谱、Ollama 等 OpenAI 兼容 API

---

*Made with ❤️ for academic learners*

## 开源项目

本项目使用了以下开源项目，感谢所有贡献者的辛勤付出：

### 后端

| 项目 | 许可证 | 说明 |
|------|--------|------|
| [FastAPI](https://github.com/tiangolo/fastapi) | MIT | 现代化的 Python Web 框架 |
| [Uvicorn](https://github.com/encode/uvicorn) | MIT | ASGI 服务器 |
| [PyMuPDF](https://github.com/pymupdf/PyMuPDF) | AGPL-3.0 | PDF 解析库 |
| [python-docx](https://github.com/python-openxml/python-docx) | MIT | Word 文档解析 |
| [OpenAI Python SDK](https://github.com/openai/openai-python) | MIT | OpenAI API 客户端 |
| [Edge TTS](https://github.com/rany2/edge-tts) | LGPL-3.0 | 微软 Edge 文字转语音 |
| [aiosqlite](https://github.com/omnilib/aiosqlite) | MIT | 异步 SQLite |
| [Pydantic](https://github.com/pydantic/pydantic) | MIT | 数据验证 |
| [httpx](https://github.com/encode/httpx) | MIT | HTTP 客户端 |

### 前端

| 项目 | 许可证 | 说明 |
|------|--------|------|
| [Tailwind CSS](https://github.com/tailwindlabs/tailwindcss) | MIT | 原子化 CSS 框架 |
| [KaTeX](https://github.com/KaTeX/KaTeX) | MIT | LaTeX 数学公式渲染 |
| [Noto Sans SC](https://fonts.google.com/noto/specimen/Noto+Sans+SC) | OFL-1.1 | 开源中文字体 |
| [LXGW WenKai](https://github.com/lxgw/LxgwWenKai) | OFL-1.1 | 霞鹜文楷字体 |
| [Liquid Glass Studio](https://github.com/iyinchao/liquid-glass-studio) | MIT | 液态玻璃渲染效果参考 |
| [Paper2Galgame](https://github.com/MrChenLearnSpace/paper2galgame-open) | MIT | 论文转 Galgame 开源项目参考 |

### 致谢

特别感谢 [Paper2Gal](https://github.com/Paper2Gal/Paper2Gal) 原作者开创了将论文转化为 Galgame 的创新思路。

感谢 [Liquid Glass Studio](https://github.com/iyinchao/liquid-glass-studio) 项目提供了液态玻璃渲染的物理效果思路（色散、菲涅尔反射、自发光），本项目的液态玻璃 UI 效果从中汲取了灵感，将其 Shader 算法转化为 CSS/SVG 实现方案。该项目的渲染原理和参数设计为我们的视觉增强提供了重要参考。

感谢 [Paper2Galgame](https://github.com/MrChenLearnSpace/paper2galgame-open) 开源项目，其五阶段论文讲解结构（开场→背景→方法→实验→总结）与傲娇角色 Prompt 设计为本项目的剧本生成提示词优化提供了重要参考。

## 贡献者

感谢以下贡献者为本项目做出的贡献：

<a href="https://github.com/yuanbenxin" title="yuanbenxin"><img src="https://avatars.githubusercontent.com/u/121278983?v=4&s=40" width="40" height="40" alt="yuanbenxin" style="border-radius: 50%; display: inline-block; margin: 4px;"></a>