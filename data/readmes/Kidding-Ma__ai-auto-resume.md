![AI Auto Resume](docs/banner.svg)

把旧简历、零散笔记、项目代码或岗位 JD 放进任意文件夹，发**一句话**给本地 AI 编程助手，就能生成**排版扎实、经得起面试深挖、文字可复制的 PDF 简历和可编辑 TeX**。默认一页 A4，无 Web 后台、无 API Key、无需预装一堆插件。

**[一句话开始](#一句话开始)** · **[看样例 PDF](docs/preview.pdf)** · **[下载样例](https://github.com/Kidding-Ma/ai-auto-resume/raw/refs/heads/main/docs/preview.pdf?download=1)** · **[原始材料](examples/materials.md)** · **[使用帮助](docs/help.md)** · **[English](docs/README.en.md)**

---

## 一句话开始

用 **VS Code + Codex**（推荐）打开你存放材料的文件夹，直接发送下面这句话。手边没有旧简历也没关系：新建一个 `个人情况.txt`，随手写几行学校、做过的课设/实习和自己负责的部分就能开始。

```text
请读取 https://raw.githubusercontent.com/Kidding-Ma/ai-auto-resume/main/AGENTS.md （若无法直连可查 https://github.com/Kidding-Ma/ai-auto-resume ），按其中最新流程用当前文件夹的材料生成排版好的 PDF 简历和可编辑 TeX。
```

同样适用于 **OpenCode + DeepSeek**、**DeepSeek Harness**、Claude Code、Antigravity、Cursor 等任何能读写本地文件并执行终端命令的 AI 助手。成品保存在原文件夹的 `output/` 中，投递前请核对联系方式与关键经历。

---

## 5 秒看效果：杂乱笔记 → 一页可投递简历

下面的虚构后端简历由本工作流从一份零散原始笔记（含流水账、乱序获奖、空泛自评与未用过的技术）端到端实跑生成，点击预览图可直接查看或下载 PDF：

[![用虚构材料生成的单页后端简历，点击查看 PDF。](docs/preview.png)](docs/preview.pdf)

| 原始材料里的典型痛点（Before） | 工作流自动提炼后的成品（After） |
| --- | --- |
| 一大段实习流水账，混写“导入逐条查慢”和“促销查爆款缓存” | 用 `\subtask` 拆成**库存批量导入与幂等事务**、**热销 SKU 查询缓存与击穿防护**两组，每条先写本人动作与技术改动，再给带环境口径的验证结果 |
| 只写“优化了速度、提升了并发”，缺可复核口径 | 全部指标标明本地测试环境与样本规模：SQLite 10,000 行分批导入商品表 `SELECT` `10,000 → 20` 次；8 线程同键击穿 `8 → 1` 次、2,000 次读回源降至 `400` 次以内 |
| 获奖年份乱序、夹杂“我性格开朗、热爱学习”自评和“听说过 Kubernetes/Kafka” | 竞赛按金银铜分组与同组倒序、奖牌放开头；自动删去空泛自评，技能栏只保留正文有证据支撑的技术 |

这份样例的所有数据都可以在本地零依赖一键复跑验证：

- [查看原始笔记 `examples/materials.md`](examples/materials.md) · [查看生成源码 `templates/resume.tex`](templates/resume.tex) · [运行 `python examples/check_inventory.py`](examples/check_inventory.py)

---

## 为什么比“直接让 AI 写简历”更好？

1. **单命令安全摄取与缓存（`scan`）**：一次扫描自动跳过 `.git`、依赖目录、`output`、密钥文件与外部链接；统一处理 TXT/MD 的 UTF-8/UTF-16/GB18030 编码、Word 多列表格不粘连与内嵌图片提醒、PDF 扫描件预警，并增量缓存提取结果，多轮微调不重复耗 token。
2. **经典极简版式 + 跨平台字体零折腾**：沿用 Overleaf 中文简历模板（`xiangrongjingujiu`，CC BY 4.0）的克制版式，内置跨平台宋/黑自动回退链（Fandol → Noto CJK → 思源 → macOS `Songti SC` → Windows `SimSun`），不再卡死于 CTAN 归档的 Fandol 字体；原生支持中/英文页眉自动切换（`--lang en`）、可选城市/主页信息及 JPG/PNG 照片，姓名严格相对整页居中。
3. **硬核自动质检 + 视觉闭环（`build --check`）**：一条命令完成双遍 XeLaTeX 编译、防篡改模板门禁（拦截私缩字号、行距或页边距）、Windows 旧 PDF 文件锁自动降级为 `resume-optimized.pdf`、逐页 A4 与文字可复制校验、**页底孤立标题拦截**、**行尾残行预警**与页面填充率诊断，再渲染整页 PNG 复核。
4. **重事实、去 AI 味、支持多版本流转**：严格区分团队与个人贡献、本地压测与线上业务、论文投稿与录用状态；信息冲突只集中追问一轮，未确认项写入 `output/review.md` 并交付可审阅版；按某家 JD 定制时可用 `--variant 岗位名` 派生独立版本，不覆盖通用版；需核实代码仓贡献时按需加载内置 `resume-project-miner`。

---

## 常用进阶说法

拿到初稿后，在同一个对话框里继续提需求即可（已提取的材料会自动复用缓存）：

- **按 JD 派生定向版**：`结合文件夹里的 JD，用 --variant backend-jd 生成定向版本，不要覆盖通用版。`
- **生成英文简历**：`按当前材料生成英文版 PDF 简历和可编辑 TeX。`
- **加证件照 / 扩为两页**：`把文件夹里的 photo.jpg 加到右上角重新编译。` / `保留两段完整实习，调整为两页并检查每页开头。`

---

## 隐私边界与文档导航

脚本全部在本地运行，不内置 AI API、不上传文件、不自动提交或投递；使用云端 AI 助手时，助手读取的材料由所选模型服务处理，请勿在工作区放入密钥或未获授权的敏感源码。

- [使用帮助与环境排查](docs/help.md) · [写作与自动质检规则](docs/writing-rules.md) · [多场景验证与实测对比](docs/validation.md) · [参考来源与许可](THIRD_PARTY_NOTICES.md)
- 觉得这套工作流省了事，欢迎点个 **Star** 收藏；遇到排版异常或有改进想法，欢迎直接提 [Issue](https://github.com/Kidding-Ma/ai-auto-resume/issues/new/choose) 或参与 [贡献](CONTRIBUTING.md)。
