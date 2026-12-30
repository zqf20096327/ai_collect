# Course2Exam · 课程小站

> 上传一份课件，自动生成 **知识地图 + 复习资料 + 模拟试卷**；做完卷子，按薄弱考点再出一套。

一个本地运行的 AI 学习工具：把 `.pptx` / `.ppt` 课件变成可以复习、可以练、可以测的三件套，并形成「学 → 练 → 测 → 补」的闭环。

![review](docs/screenshots/review.png)

## 它能做什么

- **课件解析** — `.pptx` 直接解析，`.ppt` 自动转换（LibreOffice），每页保留页码。
- **公式识别** — 课件里的 MathType / OLE 公式文字提取不到时，自动把每页渲染成图片，用 `qwen-vl-ocr` 转成 LaTeX（保留下标、上标）。
- **知识地图** — 按层级组织的考点树，每个节点标注来源页码。
- **复习资料** — 每个考点用一句完整的话讲清楚，并附公式。
- **模拟试卷** — 15 道题（8 选择 / 4 填空 / 3 简答），附答案与解释。
- **判分与补弱** — 交卷自动判分，列出薄弱考点；点一下，按这些考点再出一套卷子。
- **本地持久化** — 结果存在浏览器里，刷新不丢，可以「继续上次」。
- **导出** — 导出 JSON，或打印 / 导出 PDF。
- **公式渲染** — 本地 MathJax，断网也能显示公式。

## 快速开始

需要 Python 3.10+。

```bash
pip install -r requirements.txt
cp .env.example .env      # 填入你的 key
python app.py
```

打开 <http://127.0.0.1:8777>。

### `.env` 配置

| 变量 | 用途 |
|---|---|
| `DEEPSEEK_API_KEY` | 生成三件套（必需） |
| `DEEPSEEK_BASE` | 默认 `https://api.deepseek.com` |
| `DEEPSEEK_MODEL` | 默认 `deepseek-chat` |
| `DASHSCOPE_API_KEY` | 公式 OCR（可选；没有就只能手动对照图片补公式） |
| `DASHSCOPE_BASE` | 默认 `https://dashscope.aliyuncs.com/compatible-mode/v1` |
| `QWEN_VL_MODEL` | 默认 `qwen-vl-ocr` |

### 可选依赖（只影响特定功能）

- **公式正确渲染**：Windows + Microsoft PowerPoint。服务端用 PowerPoint COM 把每页导出为 PNG（`export_slides.ps1`）；没有 PowerPoint 时退回 LibreOffice，公式可能渲染成乱码。
- **旧格式 `.ppt` 转换**：需要 LibreOffice。若你用 DSH 自带运行时，可通过 `C2E_NODE` / `C2E_LO_CLI` 指定转换器路径。
- 没有 OCR key 时：仍可用「对照图片补公式」逐页手工补。

## 不花一分钱直接看效果

仓库自带 4 份真实课件的生成结果：

```
http://127.0.0.1:8777/?demo=1                                      第四章 数据准备
http://127.0.0.1:8777/?demo=1&data=/test-array.json&tab=review       数组（67 页）
http://127.0.0.1:8777/?demo=1&data=/test-fourier-v2.json&tab=exam    傅里叶级数
http://127.0.0.1:8777/?demo=1&data=/test-ch71-v2.json&tab=review     参数的点估计
```

## 架构

```
浏览器（index.html：三标签 / 判分 / 补公式 / MathJax）
        │  HTTP  127.0.0.1:8777
        ▼
app.py（Python 标准库 http.server）
  ├─ /api/parse    课件 → 文本（python-pptx）＋ OLE 公式统计
  ├─ /api/ocr      每页 PNG → qwen-vl-ocr → Markdown / LaTeX
  └─ /api/generate 文本 → DeepSeek → 知识地图 / 复习资料 / 模拟试卷
        │
        ├─ 渲染：PowerPoint COM（优先） / LibreOffice（兜底）
        ├─ 旧格式：LibreOffice 把 .ppt → .pptx
        └─ 公式：vendor/mathjax/tex-svg.js（本地）
```

接口：

| 接口 | 输入 | 输出 |
|---|---|---|
| `POST /api/parse` | 课件（Base64） | 文本、页数、公式对象数、每页文本、每页图片地址 |
| `POST /api/ocr` | 图片凭证 | 每页 Markdown（公式 LaTeX） |
| `POST /api/generate` | 课件文本 + 可选重点考点 | 地图 / 复习 / 试卷 JSON |

## 测试数据（4 份真实课件）

| 课件 | 页数 | 公式对象 | 原始字数 | OCR 后 | 地图 / 复习 / 试卷 | 耗时 |
|---|---|---|---|---|---|---|
| 第四章 数据准备 | 17 | 0 | 3,980 | — | 14 / 13 / 15 | ≈15s |
| 傅里叶级数 | 29 | 0（图片版） | 859 | 11,431 | 13 / 11 / 15 | ≈39s |
| 参数的点估计 | 44 | 107 | 3,698 | 12,395 | 13 / 13 / 15 | ≈63s |
| 数组（C 语言） | 67 | 8 | 23,749 | 24,274 | 14 / 13 / 15 | ≈63s |

- 单章成本约 **¥0.05–0.10**（生成 + OCR）
- 自动复核（同一模型用原文重答 15 题）：30/30 一致 — 这是**自洽性检查**，不是老师标准答案。

## 已知局限

- 简答题靠自评，不能自动判分。
- 页码是模型按内容估的，偶尔偏一页。
- 需要联网（生成与 OCR 都要调 API）。
- 需要 Windows + PowerPoint 才能正确渲染 OLE 公式，否则退回 LibreOffice，公式可能乱码。
- 数据保存在浏览器 localStorage，换浏览器/设备不同步。
- 输入上限约 2.2 万字，超长课件会被截断。

## 目录结构

```
app.py                 本地服务（解析 / OCR / 生成）
index.html             单页前端
parse_pptx.py          PPTX 解析（python-pptx）
export_slides.ps1      PowerPoint COM 每页导出 PNG
vendor/mathjax/        本地 MathJax
examples/              4 份真实课件的生成结果（JSON）
docs/screenshots/      界面截图
```

## License

MIT
