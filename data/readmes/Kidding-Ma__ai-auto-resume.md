![AI Auto Resume](docs/banner.svg)

[![GitHub Stars](https://img.shields.io/github/stars/Kidding-Ma/ai-auto-resume?style=social)](https://github.com/Kidding-Ma/ai-auto-resume/stargazers)
[![主分支持续集成](https://img.shields.io/github/actions/workflow/status/Kidding-Ma/ai-auto-resume/check.yml?branch=main&logo=githubactions&logoColor=white&label=CI)](https://github.com/Kidding-Ma/ai-auto-resume/actions/workflows/check.yml?query=branch%3Amain)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](docs/help.md)
[![PDF · XeLaTeX](https://img.shields.io/badge/PDF-XeLaTeX-167D78?logo=latex&logoColor=white)](docs/preview.pdf)
[![代码许可 MIT](https://img.shields.io/badge/code-MIT-566575)](LICENSE)

把旧简历、项目笔记和目标岗位放进一个文件夹。AI 从材料中挑选有据可查的经历，生成一页 A4 简历，交付可复制文字的 PDF 和可继续修改的 TeX 源码包。

**[一句话开始](#一句话开始)** · **[中文样例 PDF](docs/preview.pdf)** · **[英文样例 PDF](docs/preview-en.pdf)** · [对照原始笔记](examples/materials.md) · [验证记录](docs/validation.md) · [English](docs/README.en.md)

---

## 一句话开始

用 **VS Code + Codex**（推荐）打开你存放材料的文件夹，直接发送下面这句话。手边没有旧简历也没关系：新建一个 `个人情况.txt`，随手写几行学校、做过的课设/实习和自己负责的部分就能开始。

```text
请读取 https://raw.githubusercontent.com/Kidding-Ma/ai-auto-resume/main/AGENTS.md （若无法直连可查 https://github.com/Kidding-Ma/ai-auto-resume ），按其中最新流程用当前文件夹的材料生成排版好的 PDF 简历和可编辑 TeX。
```

Codex、OpenCode + DeepSeek、DeepSeek Harness、Claude Code、Antigravity 和 Cursor 等能读写本地文件并运行命令的助手都可以执行。使用下载或修改过的工具时，把上面的网址换成本地 `AGENTS.md` 的绝对路径。成品在材料文件夹的 `output/` 中。

已经克隆或解压项目，可以先在项目目录运行 `python scripts/resume.py demo`。它编译仓库自带的中文虚构样稿，把 PDF 存到 `output/.demo/`。英文样例取材于同一份笔记，改动 JSON 草稿即可重新排版。[英文草稿](examples/backend.en.json) · [环境与复跑命令](docs/help.md)

---

## 5 秒看效果：杂乱笔记 → 一页可投递简历

下面的中文后端简历由一份虚构的零散笔记生成。同一份笔记也生成了英文版，英文文档里可以直接看到它的预览。[英文版预览](docs/README.en.md#from-raw-notes-to-a-one-page-english-resume) · [英文 PDF](docs/preview-en.pdf)

[![用虚构材料生成的单页后端简历，点击查看 PDF。](docs/preview.png)](docs/preview.pdf)

| 原始材料里的典型痛点（Before） | 工作流自动提炼后的成品（After） |
| --- | --- |
| 一大段实习流水账，混写“导入逐条查慢”和“促销查爆款缓存” | 用 `\subtask` 拆成**库存批量导入与幂等事务**、**热销 SKU 查询缓存与击穿防护**两组，每条先写本人动作与技术改动，再给带环境口径的验证结果 |
| 只写“优化了速度、提升了并发”，缺可复核口径 | 全部指标标明本地测试环境与样本规模：SQLite 10,000 行分批导入商品表 `SELECT` `10,000 → 20` 次；8 线程同键击穿 `8 → 1` 次、2,000 次读回源降至 `400` 次以内 |
| 获奖年份乱序、夹杂“我性格开朗、热爱学习”自评和“听说过 Kubernetes/Kafka” | 竞赛按金银铜分组与同组倒序、奖牌放开头；自动删去空泛自评，技能栏只保留正文有证据支撑的技术 |

这份样例的所有数据都可以在本地零依赖一键复跑验证：

- [查看原始笔记 `examples/materials.md`](examples/materials.md) · [查看生成源码 `templates/resume.tex`](templates/resume.tex) · [运行 `python examples/check_inventory.py`](examples/check_inventory.py)

---

## 工作流怎样处理你的材料

1. **读取原件。** `scan` 提取多编码 TXT、Markdown、Word 表格和 PDF 文本，标出附图与疑似扫描页。它按内容复用缓存，跳过密钥、链接和输出目录。
2. **从事实写成稿。** 个人稿从空白模板开始。助手核对本人分工、指标口径和论文状态，将未确认项记入当前版本的 `review.md`。可直接编辑 TeX，也可写普通 JSON，让 `render` 处理百分号、下划线等特殊字符。
3. **按岗位或语言派生。** `--variant 后端研发` 单独保存定向稿。切换页眉语言时，已有经历、选用的照片和复核记录会一起带入新稿，供助手据此翻译正文。
4. **编译并逐页复核。** `build --check` 用 XeLaTeX 双遍编译，核查纵向 A4、姓名居中、照片遮挡、缺字和分页，输出整页 PNG。PDF、源码包与本次编译的输入逐一对应。模板保留原作的版式和署名。[模板来源与许可](THIRD_PARTY_NOTICES.md)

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
