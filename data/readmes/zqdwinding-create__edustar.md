# 📐 搞定错题 — 小学 AI 错题本系统

一款面向小学生家长的**拍照纠错 + AI 分析 + 智能复习**工具。拍下作业照片，AI 自动识别错题、分析错因、生成讲解，并跟踪薄弱知识点，构建个性化复习计划。

![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-green.svg)
![React](https://img.shields.io/badge/React-18-61dafb.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## 💬 反馈与交流

用得顺不顺、哪里别扭、想要什么功能，都欢迎直接提：

- 🐛 问题反馈 → [新建 Issue](https://github.com/zqdwinding-create/edustar/issues/new)
- 💡 功能建议 / 交流 → [Discussions](https://github.com/zqdwinding-create/edustar/discussions)

如果这个项目帮到了你，点个 ⭐ Star 让更多家长看到 😄

## ✨ 核心功能

- 📸 **拍照识别** — 拍一张作业照，AI 自动提取所有错题（数学/语文/英语）
- 🧠 **错因分析** — 精准诊断错因，定位薄弱知识点
- 📖 **智能讲解** — 用小学生能懂的语言讲解正确做法
- 📝 **练习生成** — 针对薄弱点自动生成练习题（支持 PDF 下载）
- 📊 **学习仪表盘** — 可视化错题趋势、薄弱知识点排行
- 🔐 **多用户支持** — 注册/登录，数据隔离
- ⚙️ **模型设置** — 前端页面直接配置 API Key，即改即生效

## 🏗️ 技术架构

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────┐
│  React SPA  │────▶│  FastAPI 后端     │────▶│  LLM API    │
│  (前端静态)   │ API │  (Python/uvicorn) │     │  (智谱AI)    │
└─────────────┘     │  ┌──────────────┐ │     └─────────────┘
                    │  │ SQLite 数据库  │ │
                    │  └──────────────┘ │
                    └──────────────────┘
```

**单端口部署**：后端同时 serve API 和前端静态文件，无需 Nginx 反向代理。

| 层级 | 技术 |
|------|------|
| 前端 | React 18 + TypeScript + Vite |
| 后端 | Python 3.11+ / FastAPI / uvicorn |
| 数据库 | SQLite（零配置） |
| AI 模型 | 智谱AI GLM（OpenAI 兼容接口） |

## 🚀 快速开始

### 前置条件

- Python 3.11+ 和 Node.js 18+
- 智谱AI API Key（[申请地址](https://bigmodel.cn)）

### 1. 克隆项目

```bash
git clone https://github.com/yourname/edu-star.git
cd edu-star
```

### 2. 配置后端

```bash
cd backend

# 创建虚拟环境
python3 -m venv venv
source venv/bin/activate

# 安装依赖
pip install -r requirements.txt

# 配置 API Key
cp .env.example .env
# 编辑 .env，填入你的智谱 API Key
```

编辑 `.env`：

```env
ZHIPU_API_KEY=你的智谱API_Key
ZHIPU_BASE_URL=https://open.bigmodel.cn/api/paas/v4
```

### 3. 构建前端

```bash
cd frontend
npm install
npm run build
```

### 4. 启动

```bash
cd backend
python3 -m uvicorn main:app --host 0.0.0.0 --port 8001
```

访问 `http://localhost:8001`，注册账号即可使用。

## 📁 项目结构

```
edu-star/
├── backend/                  # Python 后端
│   ├── config.py            # 配置（环境变量/模型选择）
│   ├── main.py              # FastAPI 入口 + SPA 静态文件服务
│   ├── database.py          # SQLite 建表/连接管理
│   ├── dependencies.py      # JWT 认证依赖
│   ├── models/              # 数据模型
│   ├── routers/             # API 路由
│   │   ├── auth.py          # 注册/登录
│   │   ├── questions.py     # 错题 CRUD + 分析 + 讲解
│   │   ├── practice.py      # 练习生成
│   │   ├── dashboard.py     # 数据统计
│   │   └── settings.py      # 模型设置（API Key 管理）
│   ├── services/             # 业务逻辑
│   │   ├── vision_service.py    # 多模态识别（拍照→错题结构化）
│   │   ├── llm_service.py      # LLM 调用封装（主/备模型降级）
│   │   ├── analyzer.py         # 错因分析
│   │   ├── explainer.py        # 智能讲解生成
│   │   └── practice_gen.py     # 练习题生成
│   ├── prompts/              # Prompt 模板
│   ├── data/                 # 种子数据（知识点图谱）
│   ├── frontend_dist/        # 前端构建产物（git tracked）
│   └── .env.example         # 环境变量模板
├── frontend/                 # React 前端源码
│   └── src/
│       ├── pages/            # 页面组件
│       └── services/         # API 调用层
└── docs/                     # 项目文档
```

## ⚙️ 模型配置

默认使用智谱AI，配置如下：

| 用途 | 主模型 | 备用模型 |
|------|--------|----------|
| 图像识别（拍照错题） | glm-4.6v | glm-5v-turbo |
| 错因分析 / 讲解 | glm-5.1 | deepseek-v4-pro |
| 练习生成 | glm-5.1 | deepseek-v4-pro |

**切换其他模型**只需修改 `backend/.env`：

```env
# 示例：切换为通义千问
ZHIPU_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
ZHIPU_API_KEY=你的千问API_Key
VISION_MODEL=qwen-vl-max
LLM_MODEL=qwen-max
```

更多模型切换示例见应用内 **⚙️ 模型设置** 页面。

## 🔧 生产部署建议

### 使用 systemd（Linux）

```ini
[Unit]
Description=edu-star backend
After=network.target

[Service]
User=www-data
WorkingDirectory=/opt/edu-star/backend
ExecStart=/opt/edu-star/backend/venv/bin/python -m uvicorn main:app --host 0.0.0.0 --port 8001
Restart=always
Environment=PYTHONUNBUFFERED=1

[Install]
WantedBy=multi-user.target
```

### 使用 launchd（macOS）

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key><string>com.edustar.backend</string>
    <key>ProgramArguments</key>
    <array>
        <string>/opt/edu-star/backend/venv/bin/python</string>
        <string>-m</string><string>uvicorn</string>
        <string>main:app</string>
        <string>--host</string><string>0.0.0.0</string>
        <string>--port</string><string>8001</string>
    </array>
    <key>WorkingDirectory</key><string>/opt/edu-star/backend</string>
    <key>RunAtLoad</key><true/>
    <key>KeepAlive</key><true/>
</dict>
</plist>
```

### Docker（可选）

```dockerfile
FROM python:3.12-slim
WORKDIR /app/backend
COPY backend/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY backend/ .
COPY frontend/dist/ frontend_dist/
EXPOSE 8001
CMD ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8001"]
```

## ⚠️ 注意事项

1. **API Key 共享机制**：所有用户共用前端设置页面配置的同一个 LLM API Key。如果你部署在公网供多人使用，请务必注意：
   - 任何注册用户都可以查看和使用该 API Key
   - 建议使用独立的 API Key 并设置用量上限
   - 或者在设置页面隐藏/禁用 API Key 修改权限，由管理员统一配置
2. **API Key 安全**：`.env` 文件包含密钥，已在 `.gitignore` 中排除，请勿提交到公开仓库
3. **SQLite 并发**：SQLite 适合单用户/家庭场景，如需多用户高并发建议切换 PostgreSQL
4. **LLM 费用**：每次拍照识别和分析会调用 LLM API 产生费用，请在智谱平台监控用量
5. **思维模型 Token**：glm-4.6v 为思维模型，`reasoning_tokens` 会消耗配额，`vision_service.py` 中 `max_tokens` 设为 4096 以确保有足够空间输出最终结果
6. **前端开发**：开发模式下需同时启动前端 Vite（`npm run dev`）和后端，且 API BASE 会自动判断是否 localhost；生产模式下使用 `npm run build` 构建后由后端统一 serve

## 📄 License

MIT License - Copyright (c) 2026 [Winding](https://github.com/zqdwinding-create)
