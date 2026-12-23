# Restaurant Report Agent

用同一套经营假设比较 **2–5 个餐饮候选点**，也可以只分析一家门店。报告列出周边样本、数据来源、保本单量与三种定价策略。数据不足或三个情景均不可行时，你会看到缺少哪些证据、还需要核实什么。

**[在线试算一家咖啡店](https://snowsky1.github.io/open-source/#restaurant)** · [看完整样例报告](examples/demo-report.md) · [复现实验](examples/README.md) · [English](README.en.md) · [CI](https://github.com/SnowSky1/restaurant-report-agent/actions/workflows/ci.yml)

<a href="examples/dashboard.png"><img src="examples/dashboard.png" alt="桌面端模拟报告，展示竞争、交通、证据评分和三个定价情景的模拟收入与亏损" width="65%"></a>
<a href="examples/mobile.png"><img src="examples/mobile.png" alt="手机端报告标明模拟数据，并在全部策略亏损时显示暂无可执行推荐" width="30%"></a>

## 先用模拟数据跑一次

只看报告需要 Python 3.10 或更高版本。安装依赖需要联网，运行 `--demo` 无需地图密钥、模型账号或 Node.js。它会忽略本机的服务配置，使用固定样本。

```bash
git clone https://github.com/SnowSky1/restaurant-report-agent.git
cd restaurant-report-agent
python -m venv .venv
```

Windows PowerShell 下可直接使用虚拟环境中的解释器。

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe main.py --demo --output reports/demo.md
```

macOS 或 Linux 上，如果系统只有 `python3`，请用 `python3 -m venv .venv` 创建环境。

```bash
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python main.py --demo --output reports/demo.md
```

打开 `reports/demo.md`。默认示例中，“均衡经营”每天约有 32.4 单，保本需要 144.1 单。报告会给出约 111.7 单的缺口，三个情景都没有通过筛选。完整结果可与[仓库中的样例](examples/demo-report.md)对照。

以下命令假设已经激活虚拟环境。PowerShell 用 `.\.venv\Scripts\Activate.ps1`，macOS 和 Linux 用 `source .venv/bin/activate`。也可以继续使用上面的解释器路径。

```bash
python main.py --demo --daily-fixed-cost 350 --output reports/low.md
python main.py --demo --daily-fixed-cost 650 --output reports/high.md
```

在这份样本里，日固定成本从 [350 元](https://snowsky1.github.io/open-source/?cost=350#restaurant)增加到 [650 元](https://snowsky1.github.io/open-source/#restaurant)，“均衡经营”的模拟月利润会从 **+8,295 元** 变成 **−705 元**。[计算过程](examples/README.md)列出了客单价、营销费用和毛利假设。也可在 [Notebook](notebook_demo.ipynb) 中逐步调整参数。

用 `--avg-ticket` 设置客单价（0.01–5,000 元），`--daily-fixed-cost` 设置日固定成本（0.01–1,000,000 元）。金额最多保留两位小数。`--seat-count` 取 1–2,000 的整数。命令行和 API 的变动成本率必须大于 0 且小于 1，例如 `--variable-cost-rate 0.36`。网页上也可直接填 `36%`。

> 所有营收数值都是指定假设下的情景模拟。公开示例使用虚构样本，不能据此判断真实店址。请用门店的 POS、租金、人工、成本与复购数据重新校准。

## 启动网页工作台

先完成 Python 安装，再安装 Node.js 24 和前端依赖。

```bash
npm --prefix frontend ci
```

Windows 用户可双击 `start.bat`，或执行 `.\start.bat --check` 只检查依赖。其他平台可分别打开两个终端，在项目根目录运行以下两条命令。第一个终端需要使用刚才的 Python 虚拟环境。

```bash
python -m uvicorn api.main:app --host 127.0.0.1 --port 8000
```

```bash
npm --prefix frontend run dev -- --hostname 127.0.0.1 --port 3000
```

- 在[单店分析](http://127.0.0.1:3000/)里点击“生成演示报告”，进入完整报告后可下载 Markdown。手机端也可以切换位置、环境、天气、竞争与营收章节。
- 在[候选点比较](http://127.0.0.1:3000/compare)里点击“填入三家示例咖啡店”。修改成本和五项权重后，重新比较并展开“查看评分依据”。[比较报告示例](examples/site-comparison.md)记录了经营参数、各项得分和排名限制。下载文件会省略地址与坐标字段，分享前仍需检查门店名称和经营参数。
- 在[设置](http://127.0.0.1:3000/settings)里检测后端地址并核对数据模式。填写服务根地址，例如 `http://127.0.0.1:8000`，前端会追加 `/api/health`。检测不验证令牌。若后端要求鉴权，修改地址或从旧版升级后请重新填写令牌并保存。[反向代理与会话说明](frontend/README.md)

[![三家虚构候选点的相对评分、盈利约束与证据质量](examples/site-comparison.png)](examples/site-comparison.png)

## 选择数据来源

| 模式 | 适合的场景 | 服务行为 |
| --- | --- | --- |
| `mock` | 演示、测试、课堂练习 | 使用本地样本，不访问高德和大模型服务。浏览器关闭地图加载和 LLM 选项。 |
| `auto` | 允许带缺失标记的探索 | 优先使用高德，单次失败可退回模拟数据，报告显示来源和原因。 |
| `real` | 只接受实采数据 | 地图调用失败时保留错误，不用模拟值补齐。营收仍由情景模型计算。 |

**升级注意事项**　若未显式设置 `DATA_MODE`，配置有效高德 Web 服务 Key 的环境沿用 `auto`，无 Key 时使用 `mock`。示例文件明确设置了 `DATA_MODE=mock`，只填写 Key 不会切换到在线模式。备用模型服务默认关闭。

需要外部服务时，第一次配置可将 [.env.example](.env.example) 复制为 `.env`，保留已有配置文件。以下为后端示例。

```dotenv
DATA_MODE=auto
AMAP_TRANSPORT=rest
AMAP_MAPS_API_KEY=
LLM_PROVIDER=qwen
QWEN_API_KEY=
QWEN_MODEL=qwen-plus
ENABLE_KRILL_FALLBACK=false
SAVE_API_REPORTS=false
```

- 高德 **Web 服务 Key** 放在后端。在线地图选点还需独立的 **Web 端 JSAPI Key**，在 `frontend/.env.local` 中设置 `NEXT_PUBLIC_AMAP_MAPS_API_KEY`。所有 `NEXT_PUBLIC_*` 变量都会暴露给浏览器。
- 可选的模型解释支持 `qwen`、`openai`、`deepseek`、`siliconflow`。模型只补充文字，规则分数、样本和排名由代码计算。若要使用本机 Claude 配置的 Krill 备用服务，需主动设置 `ENABLE_KRILL_FALLBACK=true`。在启用前请确认提供商与数据去向。
- 修改配置后重启服务。按所选提供商的规则，真实调用可能消耗配额或产生费用。请勿提交密钥、令牌、真实经营报告或含敏感信息的日志。

## 用什么依据排名

LangGraph 先解析位置，并行采集竞品、交通、天气和生活设施。深度分析可补充竞争与价格解释。营收模型借鉴 CompeteAI 的多轮竞争思路，分别计算价格渗透、均衡经营和品质溢价情景。

| 报告字段 | 如何解读 |
| --- | --- |
| 证据等级 A–D | 综合来源、样本、字段完整性、错误和经营参数校准情况。POI 样本有数量限制。 |
| 决策分 | 在本批候选点内对需求、交通、竞争空间、利润和证据作加权比较，不能跨批次直接对比。 |
| 首位稳定性 | 计入基准组合，再将每个非零权重分别上下调整 20% 并归一化，并列首位时均分计数。至少两个点入围且两个权重非零时才评估。这个比例只描述排名稳定性。 |
| 推荐条件 | 数据含模拟样本、来源不明、使用虚拟竞品、采集不完整、并列首位，或未达到盈利与证据要求时，不给出确定选址推荐。 |

## API 与验证

启动后打开 [FastAPI 交互文档](http://127.0.0.1:8000/docs)。

| 接口 | 用途 |
| --- | --- |
| `GET /api/health`、`GET /api/ready` | 查看配置状态和服务可用性。在线模式的 `?probe=true` 会主动探测地图服务，可能消耗配额。 |
| `GET /api/geocode`、`GET /api/reverse-geocode` | 解析地址或经纬度，返回来源说明。 |
| `POST /api/analyze` | 获取单店报告、图表、证据和 Markdown 正文。 |
| `POST /api/compare` | 比较 2–5 个候选点，返回同口径评分、限制与权重敏感性。 |

**接入时请区分数据缺失和实测为零。** 无法采集竞品或交通信息时，对应的 `competition_score` 或 `traffic_score_value` 可为 `null`。缺少关键指标时，单店分析可能返回空的 `revenue_simulation` 和 `lineChartData`。对比接口把无法评分的点列入 `failed_candidates`，完整候选点不足两个时返回 HTTP 502。检查 `sensitivity.assessable` 后再展示稳定性。

API 默认不写报告文件。显式启用 `SAVE_API_REPORTS` 后，输出路径和保留天数由后端配置控制。前端将最近的报告和可选访问令牌保存在当前浏览器标签的会话中。对外提供服务前请配置 `API_ACCESS_TOKEN` 和允许访问的来源。

```bash
python -m pip install -r requirements-dev.txt
ruff check api config examples graph main.py mcp_client nodes services tests tools
ruff format --check api config examples graph main.py mcp_client nodes services tests tools
python -m unittest discover -s tests -v
python -m examples.export_demo
npm --prefix frontend test
npm --prefix frontend run lint
npm --prefix frontend run build
npm --prefix frontend audit --omit=dev --audit-level=high
```

构建完成后，可以运行[浏览器端到端测试](frontend/README.md#在浏览器中复现用户操作)。测试用本地模拟服务生成单店和三店报告，再将实际下载的比较报告与公开样例逐字核对。

[反馈可复现的问题](https://github.com/SnowSky1/restaurant-report-agent/issues/new?template=bug.yml) · [可靠性计划](RELIABILITY_ROADMAP.md) · [产品对照记录](MARKET_BENCHMARK.md)
