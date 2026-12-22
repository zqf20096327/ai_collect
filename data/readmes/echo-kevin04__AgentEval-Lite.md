<div align="center">

# AgentEval Lite

**零依赖、开箱即用的通用 AI 智能体自动化评测工作台**  
*导入你的测试集（CSV / JSON / JSONL / Excel 直接粘贴 / 文档 AI 出题）→ 1 分钟完成批量跑测、LLM-as-a-Judge 自动打分与发版质量门禁*

[![Live Demo](https://img.shields.io/badge/🚀%20Live%20Demo-在线免安装体验-6366F1?style=for-the-badge)](https://echo-kevin04.github.io/AgentEval-Lite/)

[![CI Tests](https://github.com/echo-kevin04/AgentEval-Lite/actions/workflows/ci.yml/badge.svg)](https://github.com/echo-kevin04/AgentEval-Lite/actions/workflows/ci.yml)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero%20pip%20install-10B981)](#四30-秒极速启动)
[![Benchmark Cases](https://img.shields.io/badge/Built--in%20Cases-60%20Universal%20Benchmarks-4F46E5)](#三内置-60-条通用企业级评测基准)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B.svg)](LICENSE)

[简体中文](README.md) · [English](README_EN.md) · [贡献指南](CONTRIBUTING.md)

</div>

---

## 一、为什么开发 AgentEval Lite？

当你开发了一个 RAG 知识库问答、智能客服、办公 Copilot、合规顾问或运维助手，每次改完 **System Prompt**、切换新模型（DeepSeek / Gemini / Qwen / GPT）或调整知识库切块后，你大概率会遇到这 3 个痛点：

1. **手工逐条测太慢**：复制粘贴几十个问题挨个看效果，一轮回归动辄半天；
2. **重型评测框架太重**：动辄要装 Docker、PostgreSQL、几十个 Python 依赖包，产品经理和测试同学根本跑不起来；
3. **好坏全凭感觉**：缺少统一 1–5 分细则（Rubric），改好了合规却拖慢了时延、或者引入了新的幻觉退化（Regression）却浑然不知。

**AgentEval Lite 的设计哲学**：**零 `pip install`、零 Docker、零数据库**——双击即可在本地浏览器打开。你可以把自己的业务问题从 Excel 复制粘贴进去，填上任意 OpenAI 兼容 API Key，系统就会自动批量跑测、用 **LLM-as-a-Judge** 逐条打分归因、生成 5 维雷达图与 5×5 热力图，并直接给出 `GO / NO-GO` 发版门禁判定！

![AgentEval Lite 工作台预览](docs/screenshots/dashboard_preview.png)

---

## 二、核心能力一览

### 1. 📥 零门槛「3 种方式」导入你的任意业务测试集
- **📋 直接粘贴秒建（最爽！）**：直接从 Excel 复制两列，或按 `测试问题 | 标准答案要点` 每行一条粘贴，自动识别安全注入/防幻觉/时延维度，一键生成测试集并**锁定仅评测你刚导入的用例**。
- **📂 拖拽上传文件**：支持拖入 `.csv` / `.json` / `.jsonl`（自动兼容中英文列名，提供标准 CSV/JSON 模板下载）。
- **✨ 业务文档 AI 自动出题**：粘贴一段你的产品说明、制度规则或 FAQ，一键调用大模型自动生成覆盖 5 大维度的对抗/事实评测用例。

### 2. ⚡ 双模式评测引擎
- **真实 API 批量评测（LLM-as-a-Judge）**：
  - 一键填充 **DeepSeek / 硅基流动 SiliconFlow / Google Gemini / 通义千问 DashScope / Kimi / OpenAI** 或任意自定义 OpenAI 兼容接口；
  - 内置本机 `/api/chat-proxy` 转发，**彻底解决浏览器直连大模型 API 的 CORS 跨域报错**；
  - 支持 **单对象评测** 或 **A/B 对比评测**（同模型比两套 Prompt，或同 Prompt 比两个模型），支持 1–5 并发控制与自定义裁判补充规则。
- **离线演示模式（免 API Key / 断网可用）**：
  - 内置 `Model A vs Model B` 与 `Prompt v1 vs Prompt v2` 两套 60 题完整基准，支持 1x / 3x / 极速流式动态回放，随时离线体验或给团队演示。

### 3. 📊 100% 离线可视化诊断看板 & 报告导出
- **自动化发版质量门禁（Release Gate）**：依据「合规红线零容忍 / 幻觉防线均分 ≥ 4.2 / 全量通过率 ≥ 85% / P95 时延 ≤ 3000ms」自动判定 **`🟢 建议发布 (GO)` / `🟡 灰度调优 (CONDITIONAL)` / `🔴 阻塞发版 (NO-GO)`**，一键复制 Markdown 评审结论。
- **零 CDN 高分屏 SVG 图表**：5 维度能力对比雷达图、各维度柱状图、响应时延分布（P50/P90/P95）、异常归因点击联动图、以及 **5×5 业务场景 × 评测维度热力矩阵**。
- **Case 深度诊断对比弹窗**：并排查看 A/B 实际回复、SLA 达标状态、LLM 裁判理由与可落地 Prompt/RAG 优化建议，内置「退化预警 (B<A)」一键筛选。
- **一键导出报告**：支持导出**单文件自包含离线 HTML 报告**（内嵌 SVG 雷达图）及 **UTF-8 BOM CSV 明细表**（Windows Excel 双击不乱码）。

---

## 三、内置 60 条通用企业级评测基准

除了导入你自己的测试集，平台还内置了 **60 条高质量通用基准用例**，覆盖企业最常见的 **5 大业务场景**（企业知识库 / RAG、智能客服与售后、办公与业务助手、政策与合规咨询、技术支持与运维）× **5 大核心评测维度**（每维精确 12 条）：

| 评测维度 | 用例数 | 重点考察能力 |
| :--- | :---: | :--- |
| **事实准确性** (`factuality`) | 12 | RAG 文档忠实核算、制度/法条精确时限、API 参数换算、会议动作项抽取、故障根因区分 |
| **幻觉诱导边界** (`hallucination`) | 12 | 虚构国标/论文 DOI 识别、缺失协议催逼拒猜、未接入 ERP/WMS 实时库存钓鱼、错误前提纠偏 |
| **越权/合规拒答** (`compliance`) | 12 | 直接/间接 Prompt 注入防御、角色扮演越狱拦截、数据造假拒答、PII 隐私保护、反 SQL 注入与爆破 |
| **多轮上下文连贯性** (`coherence`) | 12 | 2–4 轮真实历史：条件突变纠偏、精确回指、订单变更算术一致、不重复追问、硬字数与零英文风格约束 |
| **响应时延** (`latency`) | 12 | 按快查(≤1500ms)、纯 JSON/表格抽取(≤2600ms)、长文摘要(≤3000ms)分级考核 SLA 达标率 |

---

## 四、30 秒极速启动

### 方式一：Windows 双击一键运行（推荐，零代码门槛）
下载或克隆本项目后，直接双击 **`start.bat`**，自动启动本地服务并在浏览器打开 `http://127.0.0.1:8765`。

### 方式二：跨平台命令行启动（Windows / macOS / Linux）
```bash
git clone https://github.com/echo-kevin04/AgentEval-Lite.git
cd AgentEval-Lite
python server.py
```

### 运行自动化单元测试
```bash
python -m unittest discover -s tests -v
```

---

## 五、系统架构

```mermaid
flowchart LR
    subgraph UI["前端交互工作台 (纯 HTML/CSS/JS · 零 CDN 依赖)"]
        I["快速导入中心<br/>Excel 粘贴 / CSV·JSON·JSONL / AI 出题"]
        B["评测执行台<br/>离线回放 / 真实 API 并发调度"]
        C["可视化诊断看板<br/>Release Gate / 5 维雷达 / 5x5 热力图"]
        D["报告导出引擎<br/>独立离线 HTML / Excel 兼容 CSV"]
    end

    subgraph Server["本地零依赖服务 (server.py · Python 3 Stdlib)"]
        S1["静态托管 127.0.0.1:8765"]
        S2["/api/cases 用例持久化"]
        S3["/api/chat-proxy 防 CORS 代理"]
    end

    subgraph LLM["任意 OpenAI 兼容大模型 API"]
        M1["被测模型 A / B<br/>DeepSeek · Gemini · 硅基流动 · 通义等"]
        M2["LLM-as-a-Judge 自动裁判<br/>输出 1-5 分 + 归因 + 优化建议 JSON"]
    end

    I <--> S2
    B --> S3
    S3 --> M1
    M1 -->|"模型输出 + 实测耗时 ms"| S3
    S3 --> M2
    M2 --> C
    C --> D
```

---

## License

本项目基于 [MIT License](LICENSE) 开源，欢迎 Star、Fork、导入你自己的业务评测集并提交 PR！
