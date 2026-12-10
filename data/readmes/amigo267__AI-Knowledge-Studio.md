# AI Knowledge Studio —— 不用配环境、100% 跑在本地的私有知识库工具

![AI Knowledge Studio 工作台全景](assets/hero_banner.jpg)

> 做这个小工具的初衷很纯粹：**我实在受够了为了本地搜个笔记，还得装 Docker、配 Python 环境和折腾复杂的向量数据库了。**

- 🚀 **最新版本下载**：[前往 GitHub Releases 页面](https://github.com/amigo267/AI-Knowledge-Studio/releases)（现已全面支持 **Windows 安装版/绿色便携版** 与 **macOS Apple Silicon `.dmg` / Web 服务绿色版**，附 `SHA256SUMS.txt` 校验文件）

---

### 一、我为什么要做这个工具？

![主工作台与 15 份多格式本地文档目录](assets/01_workspace.png)

作为一个重度 Markdown / Obsidian 用户，随着笔记和办公资料积累到几千篇，日常经常遇到几个让人非常抓狂的事情：

1. **找东西像大海捞针**：明明记得记录过某个调优参数、制度条款或排障命令，但普通搜索只能跳出一堆文件名，人工逐篇点开翻找非常耗时。
2. **私密和商业数据不敢碰公有云**：公司项目的架构图、线上接口规范、服务器台账、内部制度和个人私密笔记，根本不敢上传到公网的云端 AI 知识库。
3. **开源工具太重、门槛太高**：市面上主流开源 RAG 项目（如 Docker + 向量库方案），动辄拉取数 GB 镜像、端口冲突、常驻内存吃掉 4G~8G+，普通轻薄本根本跑不顺畅。
4. **自己画的架构图成了盲区**：在 Obsidian 或画板里用 Excalidraw 画了大量业务流程图和系统架构图，绝大多数工具只认纯文本，完全看不懂图里的节点和箭头拓扑。

为了彻底解决这些痛点，我写了一款独立的 **Windows / macOS 双平台原生轻量桌面客户端** —— **约 40~57MB、免配环境、开箱即用，所有文档与检索计算全部留在你自己的电脑里。**

---

### 二、核心功能与实机效果

#### 1. 像选文件夹一样简单，3 秒建立本地索引

无需 Docker、无需 Python 环境、无需外部向量数据库。打开软件点击左上角「更换」，选中你电脑里的任意本地文件夹或 Obsidian 仓库（全面支持中文路径无乱码），几秒内即可完成纯内存索引。

原生零重型依赖支持 **18 种常见格式**：`.md`、`.excalidraw`、`.docx`、`.xlsx`、`.csv`、`.pdf`、`.txt`、`.sql`、`.yaml`、`.yml`、`.json`、`.py`、`.conf`、`.ini`、`.sh`、`.xml`、`.properties`、`.toml`。

![Excel 资产台账与 Word 制度规范原生暗黑预览](assets/05_office_preview.jpg)

#### 2. 回答严格基于本地文档，兼顾精确召回与同义补全

底层基于 **Jieba 分词 + 改良 BM25 + 轻量领域同义词 DisMax 扩展 + 多词共现倍增 + 3 行滑动窗口近邻加权**，并做严格的防幻觉规则约束：

- **精确字面 + 口语同义双覆盖**：文档里的错误码、端口、IP、表名与条款逐字原样精确提取；同时内置纯内存双向领域同义词表（独立低权重 + 按源词 DisMax 聚合，不稀释原词排序），搜「网关超时」也能召回「502 网关配置」，搜「机器卡死」也能命中「CPU 100% 排查」；
- **句句有据可查**：回答中附带可点击的行内文档链接与展开式「引用来源」卡片（含相关度评分、章节路径、「预览全文」与「本地打开」）；
- **严防幻觉**：文档中未记载的内容会明确告知“知识库未记载”，不胡编乱造。

![结构化问答：自动梳理组件节点表与调用链路](assets/02_rag_answer.png)

![展开引用来源：相关度评分、章节定位与一键预览原文](assets/03_rag_citations.png)

#### 3. 真正的按文件增量倒排热更新，随写随问（千篇文档实测 ~9ms）

闲置时 0 后台轮询、不占 CPU；当你在 Obsidian、Word 或本地编辑器里新增、修改或删除了文档，切回软件敲回车提问的瞬间：

- 引擎基于 `os.scandir` 毫秒级捕获 `(mtime, size)` 精确变动集合（Windows 下零额外 `stat` 系统调用）；
- **仅对变动文件执行单文件解析与差量倒排更新**（精确扣减/累加全局 `doc_freqs` 与词长统计），未变动文件 **0 重解析、0 重分词**；
- **1,000 篇文档（3,000 切块）实测**：无变动扫描仅 **6.4ms**，单文件修改增量热更新仅 **9.4ms**（较全量重建提速 **175 倍**），且与全量构建的倒排词频和打分完全数学等价。

#### 4. 独家支持 Excalidraw 架构图与流程图拓扑反解

自动解析 `.excalidraw` 与 Obsidian `.excalidraw.md`（含 LZString Base64 压缩格式），提取图形节点文本、模块名称与箭头连线方向供大模型深度理解；点击引用即可在弹窗内滚轮无极缩放、拖拽平移、切换「表格视图」，或一键唤起 Obsidian / 本地编辑器继续修改。

![Excalidraw 架构拓扑图矢量交互预览](assets/04_excalidraw_topology.png)

#### 5. 内置免费体验通道（免 Key 即用）+ 本地 Ollama 纯断网离线

- **新手零门槛**：默认内置免费 AI 体验通道，刚打开软件无需申请 API Key 即可直接基于演示库或自有文件夹提问；
- **云端多模型一键切换**：内置 DeepSeek、阿里通义千问、智谱 GLM、硅基流动、OpenAI、Anthropic Claude、Google Gemini、xAI Grok 等 **14 款主流服务商预设**；
- **100% 物理断网私密模式**：原生支持 **本地 Ollama（免 Key）**，拔掉网线、关掉 Wi-Fi 照样流畅检索问答，核心数据零上传公网。

![14 款主流大模型预设与本地 Ollama 纯离线配置](assets/07_settings_models_ollama.png)

#### 6. 内置 12 套行业专家角色预设与多库秒切

在工作台设置中记住「最近使用」目录实现多知识库秒级切换，并内置 **12 套专业场景模板**（支持高级自定义标题、提示词与检索加权词）：

- **团队通用**：通用知识库检索、企业流程与新人带教、技术支持与交付实施；
- **研发架构**：后端与接口架构、前端与客户端工程、技术方案评审与 ADR；
- **运维数据**：SRE 运维与应急排障、数据工程与 DBA、安全合规与攻防审计；
- **设计质量**：产品设计与 PRD 规范、产品规划与竞品分析、测试工程与质量验收。

![12 套行业专家角色预设与多知识库路径管理](assets/06_settings_roles.png)

---

### 三、方案横向对比

| 对比项 | 云端知识库（在线笔记 AI 等） | 开源自建（Docker / 向量库方案） | **AI Knowledge Studio（本工具）** |
| :--- | :--- | :--- | :--- |
| **安装方式** | 网页登录上传 | 装 Docker、配环境、拉数 GB 镜像 | **约 40MB 单机运行，零外部环境依赖** |
| **内容改动同步** | 修改后常需重新上传 | 需手动触发重新切片向量化 | **按文件差量倒排热更新（千篇文档 ~9ms，提速 175x）** |
| **数据安全性** | 文件上传第三方服务器 | 需自行维护服务器与权限隔离 | **文档留存本机，支持 Ollama 物理断网** |
| **图文解析** | 仅支持纯文本 | 绝大多数只支持纯文本 | **独家支持 Excalidraw 画布拓扑反解** |
| **文档格式** | 偏纯笔记格式 | 需配置重型解析插件 | **原生支持 18 种办公、代码与画布格式** |
| **系统资源占用** | 依赖浏览器标签页 | 内存常驻 4G~8G+，风扇狂转 | **纯内存轻量引擎，轻薄本流畅秒开** |

---

### 四、下载与快速上手

#### 1. 一键高速下载（推荐国内阿里云 OSS 直链，或前往 [GitHub Releases](https://github.com/amigo267/AI-Knowledge-Studio/releases/latest)）

| 平台 | 主力推荐安装包 | 国内高速直链（阿里云 OSS） | 说明 |
| :--- | :--- | :--- | :--- |
| **Windows (x64)** | **`AI_Knowledge_Studio_Setup_v1.0.exe`** | [点此高速下载](https://soure.oss-cn-hangzhou.aliyuncs.com/soft/knowledge/AI_Knowledge_Studio_Setup_v1.0.exe) | **⭐ 推荐 Windows 大众用户**：标准安装向导，自动创建桌面快捷方式 |
| **Windows (x64)** | **`LocalKnowledgeAI_v1.0_Portable.zip`** | [点此高速下载](https://soure.oss-cn-hangzhou.aliyuncs.com/soft/knowledge/LocalKnowledgeAI_v1.0_Portable.zip) | **Windows 绿色便携版**：解压双击 `LocalKnowledgeAI.exe` 直接运行，免安装 |
| **macOS (M1–M4)** | **`LocalKnowledgeAI-macOS-arm64-v1.1.0.dmg`** | [点此高速下载](https://soure.oss-cn-hangzhou.aliyuncs.com/soft/knowledge/LocalKnowledgeAI-macOS-arm64-v1.1.0.dmg) | **⭐ 推荐所有 Mac 用户**：拖入 Applications 即用，内置原生桌面窗口 |

<details>
<summary>⚙️ 进阶 / 极客选项：macOS 无界面 Web 服务版 & SHA256 校验文件（普通 Mac 用户直接下上方 .dmg 即可）</summary>

- **macOS 绿色 Web 服务版 (`LocalKnowledgeAI-macOS-arm64-v1.1.0-WebService.zip`)**：[阿里云 OSS 直链](https://soure.oss-cn-hangzhou.aliyuncs.com/soft/knowledge/LocalKnowledgeAI-macOS-arm64-v1.1.0-WebService.zip)（免安装，解压后运行 `启动Web服务版.command` 在浏览器打开）
- **全平台校验文件 (`SHA256SUMS.txt`)**：[阿里云 OSS 直链](https://soure.oss-cn-hangzhou.aliyuncs.com/soft/knowledge/SHA256SUMS.txt)

</details>

#### 2. 首次打开 10 秒放行图解（Windows 蓝屏 / macOS 拦截）

![首次打开 10 秒放行指南](assets/install_bypass_guide.png)

- **Windows**：遇到蓝色「Windows 已保护你的电脑」→ 点左侧 **`更多信息`** → 点底部 **`仍要运行`**（仅首次放行 1 次，之后双击 0.1 秒瞬出启动卡片）。
- **macOS (M1–M4)**：将 `LocalKnowledgeAI.app` 拖入 **Applications** 后，如提示「已损坏 / 无法验证开发者」：
  - **推荐（兼容 macOS 13/14/15 Sequoia）**：打开「终端」粘贴执行 `xattr -cr /Applications/LocalKnowledgeAI.app` 后正常双击即可；
  - **鼠标点选方式**：打开「系统设置 → 隐私与安全性」滚到底部点击 **`仍要打开`**。

#### 3. 两步极速开始
1. **Windows**：运行安装程序，或解压绿色包双击 `LocalKnowledgeAI.exe`；**macOS**：拖入 Applications 打开 `LocalKnowledgeAI.app`；内置 15 份多格式开箱演示文档，启动即可直接点首页卡片体验；
2. 点击左上角「更换」绑定你自己的笔记或办公文档文件夹，即可开始提问。

---

### ❓ 常见问题（FAQ）

- **Q：我的电脑配置不高，能流畅运行吗？**  
  A：可以。客户端仅约 40MB，无外部向量数据库常驻开销，采用纯内存轻量检索引擎，普通办公轻薄本也能流畅运行。
- **Q：我的文档数据会上传到第三方服务器吗？**  
  A：文档解析、切片与检索完全在本机内存执行；在设置中切换至 **本地 Ollama（免 Key）** 后，可在完全拔网线的物理离线环境下问答，零字节上传公网。
- **Q：支持哪些文档格式？修改文档后需要重新导入吗？**  
  A：原生支持 Markdown、Excalidraw、Word (`.docx`)、Excel (`.xlsx`/`.csv`)、文字版 PDF、SQL、YAML、JSON、Python、Nginx/INI/TOML/Shell 等 18 种格式；外部修改保存后无需重新导入，提问时自动按文件差量热更新倒排索引（未改动文件零重解析，1,000 篇文档单文件改动实测约 9ms）。

---

*项目由个人独立持续维护，欢迎提交 Issue 交流需求或点亮 Star 支持。*
