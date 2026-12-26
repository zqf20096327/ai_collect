# UCAS 超大规模集成电路 · 课程知识库

这是一份面向中国科学院大学（UCAS）《超大规模集成电路》课程的个人复习项目。输入一道题，点 **检索**，就能在同一页查看解答、公式代入和相关笔记。换掉题目中的参数或改问另一个量，程序会按新条件重新计算。

[快速启动](#快速启动) · [四个数据库](database/) · [解题示例](docs/examples.md) · [接入 Codex 和 agy](CLI.md) · [运行检查](#运行检查) · [代码许可](LICENSE)

![公开笔记版的一阶 RC 题。左侧列出相关资料，右侧展示从符号公式到数值答案的步骤](docs/rc-example.jpg)

## 可以做什么

| 输入 | 工具会做什么 |
| --- | --- |
| “保持时间违例为什么不能靠降频解决？” | 用关键词与 512 维 BGE 向量查找相关方法，接入模型后结合资料生成解释 |
| “已知四级反相器链延时，求末端负载的动态功耗。” | 从功耗反推所需的负载电容，再根据延时求扇出，逐步写出公式和单位 |
| `Y=!(A+B&C)` | 绘制互补 CMOS 上拉和下拉网络，枚举输入验证逻辑等价性 |
| 题目截图或电路图 | 在可用的读图路径上提取文字、标注和连线，再检索与计算 |
| 自有 PDF 教材 | 提取文字层和扫描页，建立本地向量与关键词索引，按书名和页码定位原页 |
| 带选项的计算题 | 先根据题干计算，再按原单位匹配选项。条件冲突或结果不唯一时提示核对 |

默认安装[完整知识库](database/)，包括 **10 份课件、20 道作业题的 36 个小问、三本教材的 1,815 页原文**。另有 22 类解题方法、67 条补充推导和 67 条公式，公式可按 252 个方向正算或反求。检索与计算可独立在本机运行。网页支持 Markdown、LaTeX、SVG 电路图和真值表。

## 快速启动

请使用 Python 3.12。已在 Windows x64 和 Ubuntu x86_64（WSL2）分别建库并运行测试。先克隆仓库，也可以从 GitHub 下载 ZIP 并进入解压后的目录。

```sh
git clone --depth 1 https://github.com/Wzhongkai/ucas-vlsi-course-rag.git
cd ucas-vlsi-course-rag
```

### Windows

Windows x64 先安装 Python 3.12 64 位。下载 [GitHub ZIP](https://github.com/Wzhongkai/ucas-vlsi-course-rag/archive/refs/heads/main.zip) 后完整解压，双击根目录的 **启动知识库.cmd**。首次联网安装项目依赖和约 95 MB 的检索模型，自动恢复四个数据库并打开网页。以后仍双击同一文件，已就绪的环境可以离线启动。大语言模型和个人密钥需在新电脑单独配置。

已用 Git 克隆的用户在项目目录执行 `git pull --ff-only`，关闭旧服务后重新双击即可。使用自建课程库或纯笔记版时请沿用原来的 `run.py --open` 命令。

也可以在 PowerShell 中手动准备和启动。

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe run.py --prepare
.\.venv\Scripts\python.exe run.py --open
```

### macOS 和 Linux

```sh
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python run.py --prepare
.venv/bin/python run.py --open
```

`--prepare` 会从 [database](database/) 解压并校验四个 SQLite 数据库，再下载固定版本的 [BGE 检索模型和分词器](https://huggingface.co/Xenova/bge-small-zh-v1.5/tree/75c43b069aac4d136ba6bc1122f995fedcfd2781)，共约 95 MB。课件和教材已经向量化，无需重新执行 OCR。这个步骤不下载大语言模型。已有旧笔记版时，请先停服，更新代码后重新执行 `--prepare`。

只需要数据库时，使用 Python 3.12 运行 `python run.py --restore-only`，无需联网或安装第三方依赖。若只需要 143 条专题推导和 62 道自编例题，可以在独立目录运行 `python run.py --prepare --notes-only`。

以后只需执行最后一条启动命令。打开 [http://127.0.0.1:18727](http://127.0.0.1:18727/)，服务运行时请保留终端窗口。如需指定其他端口，可在命令末尾加 `--port 18737`。

以下示例中的 `python` 指安装好依赖的虚拟环境解释器。

## 试一道题

可搜索“作业第 10 题”查看分步答案，也可试试“Rabaey 噪声容限”“Wolf 流水线”“Wakerly 卡诺图”。点击解题依据可以核对资料原页。

> 一阶 RC 充电，R = 2 kΩ，C = 5 fF。从 20% 上升至 80% 需要多长时间？

先算出时间常数 $\tau=RC=10\,\mathrm{ps}$。对一阶充电响应，两个电平之间的时间为

$$
\Delta t=\tau\ln\frac{1-0.2}{1-0.8}=10\ln 4\,\mathrm{ps}\approx13.86294\,\mathrm{ps}.
$$

把电阻改成 4 kΩ，时间会翻倍。还可以试试 [从总延时反求功耗、反向求延时、绘制静态 CMOS 和多米诺逻辑电路](docs/examples.md)。

## 模型与图片

在[模型设置](http://127.0.0.1:18727/settings)中选择回答方式。首页始终使用同一个 **检索** 按钮。

- **Codex CLI / Antigravity CLI（agy）**　在本机完成 `codex login` 或 `agy login`，选择首选 CLI。可检查登录、读取型号、设置思考强度。两套 CLI 各自保存偏好，每题只使用一个首选 CLI。
- **在线 API**　支持 DeepSeek、OpenAI 和 Anthropic。CLI 关闭时可直接使用 API。CLI 启用后可设置失败时是否尝试 API。
- **本机处理**　已安装配套 Qwen3-4B 时优先用它作答，亦可连接本机 Ollama 或兼容接口。无生成模型时也能离线识字、提取电路信息、检索、复算和画图。
- **带图题**　粘贴截图或点图片图标。程序在本机用 [RapidOCR](https://pypi.org/project/rapidocr-onnxruntime/1.4.4/) 识字，用 OpenCV 读取连线，把两部分放进同一个输入框。核对后可直接改字或改接线。点 **检索** 才按设置把图片和当前题面一起交给能看图的 CLI 或 API。选 **带图题仅用本机** 可禁止整题外发。

CLI 默认关闭。选择在线服务后，相应题目和检索摘录会交给所选服务。需要完全离线时请选 **仅用本机**。HTTP 请求格式、备用顺序及图片处理详见 [CLI 接入说明](CLI.md)。

## 使用自己的资料

仓库中已经包含课程数据库。用户密钥、登录信息、个人导入清单、OCR 缓存与模型权重均不随库提供。下列两种方式可离线完成准备。

| 已有文件 | 操作 |
| --- | --- |
| 匹配版本的 BGE 模型和分词器 | `python run.py --encoder-from "本机的 model 目录"` |
| 授权使用的 VLSI 知识库完整版 | `python run.py --import-local "已解压的 VLSI知识库 目录"` |

导入前请关闭当前目录中的服务。导入器读取三个课程数据库和两个检索模型文件。如果来源还包含教材库，会一并校验和导入。它不会复制密钥，也不会覆盖已有的私人库。Windows 上可使用当前用户的 DPAPI 加密保存在线 API 密钥，其他系统可用环境变量或临时密钥。

### 导入本机 PDF

首次准备后已有三本教材，无需重复导入。需要建立自己的书单时，请在独立目录先使用 `--prepare --notes-only`，再把有权使用的 PDF 放到 imports 文件夹并运行以下命令。Windows 下也可以把该文件夹拖到“导入教材.cmd”上。

~~~sh
python import_textbooks.py "imports"
~~~

重新启动服务后，在左侧选“参考教材”或指定书名。可用中文查找英文技术术语，也能输入 PDF 页码或书页定位。解题依据可直接打开对应原页。阅读区跟随正文自动增高，长文最高占当前窗口高度的 96%。小屏幕会把资料列表移到正文上方。

自行导入的 PDF、文字与索引保存在本机。选择在线作答时，检索摘录可能发给所选服务。请勿提交个人导入清单、数据库和缓存。[教材说明](TEXTBOOKS.md) 包含离线 OCR、重建方式与别名配置。

## 电路图转文字

安装依赖后就能单独读图，无需先建库或下载 Qwen3-VL。Windows 用户也可以把一张截图拖到 **电路图转文字.cmd**，输出保存在原图旁，已有文件会保留。

~~~sh
python read_circuit.py "题图.png"
python read_circuit.py "题图.png" --input
python read_circuit.py "题图.png" --json -o "识别记录.json"
~~~

粘贴截图后，题干和**图中信息**会回填到输入框。点**查看原图与识别记录**，可放大原图、标出线段和交点，或打开对应的 PDF 原页。可以直接改输入框里的条件或接线再检索。`!` 表示反相，`&` 表示与，`+` 表示或。

程序先按画面查找作业和三本教材的插图，再核对局部笔画。覆盖作业中的 RC、密勒效应、串联管、反相器链、总线截面及波形、静态 CMOS、多米诺、传输门、锁存器、逻辑努力、计数器与寄存器时序。教材目录有 2,935 个图框，含分图和表格，其中 634 个另有人工核对的结构说明。

新图也可独立提取线段、交叉点、反相端、波形边沿和部分门级连接。单级静态 CMOS 会检查上下拉是否互补。多级门的候选函数需要核对，尤其是交叉线、反馈和控制端。真值表只能验证已读出的网络。详见[读图方法、例子与验证范围](docs/figures.md)。

## 可选的本机 Qwen3-4B

若已有本机服务，直接在设置页选择 Ollama 并填写已下载的模型名，例如 `qwen3:4b`。使用本项目的内置 4B 参数绑定器时，请准备可信的 llama-server 可执行文件，并在启动知识库的终端设置环境变量。

| 变量 | 含义 |
| --- | --- |
| VLSI_LLAMA_SERVER | 自行安装的 llama-server 绝对路径。Windows 便携包可用已校验的配套运行器，无需此变量 |
| VLSI_4B_DIR | 权重目录，默认是仓库同级的 VLSI推理模型，也可以指定任意有写权限的目录 |

~~~sh
python src/setup_4b.py --from-file "/path/to/Qwen3-4B-Instruct-2507-Q4_K_M.gguf"
python run.py --open
~~~

省去 `--from-file` 时，安装器尝试复用同名同校验值的本机文件，否则从 Hugging Face 下载约 2.5 GB。运行器和权重无需提交到仓库。Qwen3-4B 处理经确认的文字与连接信息，程序负责计算和复核。Qwen3-VL 只作为可手动选择的额外视觉模型。

## 运行检查

先完成建库。下列检查使用模拟的模型响应和本地计算，不消耗在线账号额度。

```sh
python tests/test_cli_bridge.py
python tests/test_cli_routes.py
python tests/test_ocr.py
python tests/test_figures.py
python tests/test_textbooks.py
python tests/test_bundled_data.py
python tests/review_suite.py --recursive --report data/review_results.json
```

读图测试会现场绘图，改变引脚名、导通极性、串并联拓扑、字号与线宽，检查断线和标注缺失时能否停止推断。可在未建库时单独运行。其余 96 道回归题覆盖确定性计算、表达式画图、选项匹配、条件不足和多步反求。结果反映的是这些已测用例的程序行为，不能直接推算模型答新题的正确率。

还原数据库后，可以对真实作业图执行 `python tests/figure_review.py --all-ocr`，对真实教材图执行 `python tests/textbook_figure_review.py --reviewed`。加 `--report data/检查.json` 保存逐图结果。

已安装 Node.js 时，可附加运行网页测试。

```sh
node tests/test_cli_profile.js
node tests/test_image_routes.js
node tests/test_ocr_input.js
node tests/test_markdown.js
node tests/test_circuit.js
```

## 项目结构

| 位置 | 内容 |
| --- | --- |
| [run.py](run.py) | 环境准备、模型校验、索引构建与服务启动 |
| [database](database/) | 四个数据库的压缩文件、教材分卷和 SHA-256 清单 |
| [notes](notes/) | 自编知识卡、术语和解题方法 |
| [pipeline.py](src/pipeline.py) | 题面整理、混合检索、计算与答案编排 |
| [import_textbooks.py](import_textbooks.py) 和 [textbooks.py](src/textbooks.py) | 逐页提取、断点续传、本地向量库和按页引用 |
| [backsolve.py](src/backsolve.py) 和 [compound.py](src/compound.py) | 公式反求、参数依赖与综合题求解 |
| [cli_bridge.py](src/cli_bridge.py) 和 [cli_routes.py](src/cli_routes.py) | 两套 CLI 协议与失败回退 |
| [web](web/) | 检索页面、设置、公式排版和电路绘制 |
| [tests](tests/) | 离线练习和自动化检查 |

## 许可与说明

本项目的自编代码采用 [MIT 许可](LICENSE)。课件、作业原卷、教师答案、教材和第三方模型未纳入此代码许可，使用这些材料请遵守各自的授权范围。网页使用的 KaTeX 许可见 [web/math/LICENSE](web/math/LICENSE)，markdown-it 的许可保留在 [web/viewer.js](web/viewer.js) 中。
