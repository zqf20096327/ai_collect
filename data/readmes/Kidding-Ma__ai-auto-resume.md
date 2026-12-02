# AI 自动生成简历

把旧简历、项目笔记或几行个人情况放进文件夹，发一句话，就能拿到排好版的中文 PDF 简历和可编辑 TeX。默认一页 A4。

**[开始使用](#开始使用)** · [看样例 PDF](docs/preview.pdf) · [下载 PDF](https://github.com/Kidding-Ma/ai-auto-resume/raw/refs/heads/main/docs/preview.pdf?download=1) · [对应材料](examples/materials.md) · [English](docs/README.en.md)

## 开始使用

用 **VS Code + Codex** 打开材料所在的文件夹，复制下面这句话。手边没有文档，就在 `个人情况.txt` 里写几行教育经历、做过的事和自己负责的部分。

```text
按 https://github.com/Kidding-Ma/ai-auto-resume 的最新 AGENTS.md，用当前文件夹的材料生成排版好的 PDF 简历和可编辑 TeX。
```

[![用虚构材料生成的单页后端简历，点击查看 PDF。](docs/preview.png)](docs/preview.pdf)

虚构的实习笔记里有一句“原型起初逐条查商品是否存在”。成稿用实验结果说明了这个改动。在本地 SQLite 内存库导入同一批 10,000 条合成记录，每 500 行查一次，商品表查询从 10,000 次降到 20 次，两版最终库存逐条一致。[样例 TeX](templates/resume.tex) · [复跑这项实验](examples/check_inventory.py)

成品在原文件夹的 `output/` 里，投递前核对联系方式和经历。有想投的岗位，可以把招聘要求和材料放在一起。想要英文简历，在提示词里说明即可。OpenCode + DeepSeek、DeepSeek Harness 等能读写文件、运行命令的助手也可以使用。

已有 XeLaTeX 可以直接用。脚本在本机运行，云端助手读到的材料由所选服务处理。[使用帮助](docs/help.md) · [验证记录](docs/validation.md) · [模板来源](THIRD_PARTY_NOTICES.md) · [反馈问题](https://github.com/Kidding-Ma/ai-auto-resume/issues/new/choose)
