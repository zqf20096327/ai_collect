# Awesome Journal Skills (AJS)

<p align="center">
  <img src="assets/banner-zh.png" alt="Awesome Journal Skills (AJS)：4166 个 Agent Skill、300 个 Pack、744 个期刊与会议 venue" width="100%">
</p>

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/agent-Claude%20Code-cc785c)](https://github.com/anthropics/claude-code)
[![Maintained by CoPaper.AI from Stanford REAP](https://img.shields.io/badge/Maintained%20by-CoPaper.AI%20from%20Stanford%20REAP-blue)](https://copaper.ai)
[![Powered by StatsPAI](https://img.shields.io/badge/Powered%20by-StatsPAI-orange)](https://github.com/brycewang-stanford/StatsPAI)

[English](README.en.md) | 简体中文

<div align="center">
  <table>
    <tr>
      <td align="center">
        <a href="https://copaper.ai"><img src="assets/copaper-logo.png" alt="CoPaper.AI" width="240" /></a>
      </td>
      <td width="56"></td>
      <td align="center">
        <a href="https://reap.fsi.stanford.edu/"><img src="assets/stanford-reap-logo.png" alt="Stanford REAP" width="360" /></a>
      </td>
    </tr>
  </table>
  <sub><strong>Stanford REAP × CoPaper.AI</strong> · 由斯坦福实证方法论团队精选与维护</sub>
  <br/>
  <table>
    <tr>
      <td align="center">
        <a href="https://copaper.ai"><img src="assets/copaper-qrcode.png" alt="访问 copaper.ai" width="180" /></a><br/>
        <strong>访问 <a href="https://copaper.ai">copaper.ai</a></strong>
      </td>
      <td width="40"></td>
      <td align="center">
        <img src="assets/copaper-wechat.jpg" alt="CoPaper.AI 微信" width="180" /><br/>
        <strong>微信：CoPaper.AI</strong>
      </td>
    </tr>
  </table>
</div>

## ✅ 投稿前打磨：先跑一遍机检，再让"审稿人"挑刺

把**真实稿件文件**（`.tex` / `.md` / `.docx` / `.pdf`）交给它，它会按目标刊**已对照官网核实**的规则逐项检查，再走完整的投稿前流程：

```bash
/plugin marketplace add https://github.com/brycewang-stanford/awesome-journal-skills
/plugin install research-toolkit-skills      # 投稿前全流程（自带预检脚本与已核实的各刊机读规则，`--list-venues` 可查）
/plugin install jf-skills                    # 目标刊的深度包（以 JF 为例，提供该刊的审稿标准）
```

```text
用 rt-submission-readiness 检查 paper.pdf，下周投 Journal of Finance。
```

第 0 步是**确定性预检**（也可以直接在仓库里运行：`python3 tools/preflight.py paper.pdf --venue "Journal of Finance"`），检查以下几类问题，每条结论都附位置与负责修复的 skill：

- **篇幅**：摘要、字数、页数上限。
- **匿名**：双盲稿中的作者信息、自我引用、致谢与基金号、非匿名代码链接、文件元数据。
- **声明**：目标刊要求的全部声明。
- **引用**：正文引用与参考文献一一对应（可加 `--online` 在 Crossref 上核验文献真实存在）。
- **图表**：编号、交叉引用与标准误注释。
- **数字**：摘要和引言里的数字能否在表格中找到。
- **残留**：TODO 与修订痕迹。

之后依次是九维打分卡、按该刊**真实审稿表**的独立审稿模拟（含专门剔除不公平意见的核验人）、论断—证据润色、按政策生成投稿信与声明，作者改完后**复检并给出差异**。效果用**植入缺陷基准**实测，并公开漏检项：[showcase/presubmission-benchmark](showcase/presubmission-benchmark/README.md)。

<p align="center"><b>按 11 个主流学科板块覆盖</b></p>

<ul>
  <li><h1><a href="#discipline-cross">综合·交叉</a></h1></li>
  <li><h1><a href="#discipline-business">经管与商科</a></h1></li>
  <li><h1><a href="#discipline-social-sciences">社会科学</a></h1></li>
  <li><h1><a href="#discipline-humanities">人文学科</a></h1></li>
  <li><h1><a href="#discipline-math-physical">数学与物理科学</a></h1></li>
  <li><h1><a href="#discipline-life-sciences">生命科学</a></h1></li>
  <li><h1><a href="#discipline-medicine-health">医学与健康</a></h1></li>
  <li><h1><a href="#discipline-engineering-tech">工程与技术</a></h1></li>
  <li><h1><a href="#discipline-cs-ai">计算机科学与 AI</a></h1></li>
  <li><h1><a href="#discipline-agri-env-earth">农业·环境·地球科学</a></h1></li>
  <li><h1><a href="#discipline-sport-science">体育科学</a></h1></li>
</ul>

<p align="center">
点击任一学科名可跳转到对应说明；每类下的代表子领域在正文总览中完整列出。下方封面墙按 venue 导航，完整分类见<a href="#-覆盖一览">覆盖一览</a>。
</p>
<p align="center">
  <sub>
    <a href="#-快速浏览与布局指南">🧭 布局指南</a> ·
    <a href="#-skill-pack-一览">📚 Skill Pack 一览</a> ·
    <a href="#-如何使用">⚡ 如何使用</a> ·
    <a href="showcase/README.md">🧪 自动实证 Showcase（真实运行证据）</a> ·
    <a href="shared-resources/journal-selection/venue-index.tsv">🔎 Venue 索引（744 个 venue，机读表）</a> ·
    <a href="#-路线图">🗺 路线图</a> ·
    <a href="README.en.md">🌐 English</a>
  </sub>
</p>

<p align="center">
  <a href="Economic-Research-Journal-Skills/"><img src="assets/covers/economic-research.png" alt="《经济研究》 Economic Research" width="160"></a>
  <a href="Journal-of-Management-World-Skills/"><img src="assets/covers/management-world.png" alt="《管理世界》 Management World" width="160"></a>
  <a href="Social-Sciences-in-China-Skills/"><img src="assets/covers/social-sciences-in-china.png" alt="《中国社会科学》 Social Sciences in China" width="160"></a>
  <a href="China-Industrial-Economics-Skills/"><img src="assets/covers/china-industrial-economics.png" alt="《中国工业经济》 China Industrial Economics" width="160"></a>
  <a href="Journal-of-World-Economy-Skills/"><img src="assets/covers/journal-of-world-economy.png" alt="《世界经济》 The Journal of World Economy" width="160"></a>
  <a href="China-Economic-Quarterly-Skills/"><img src="assets/covers/china-economic-quarterly.png" alt="《经济学(季刊)》 China Economic Quarterly" width="160"></a>
  <a href="Journal-of-Quantitative-and-Technological-Economics-Skills/"><img src="assets/covers/journal-of-quantitative-technological-economics.png" alt="《数量经济技术经济研究》" width="160"></a>
  <a href="Accounting-Research-Skills/"><img src="assets/covers/accounting-research.png" alt="《会计研究》 Accounting Research" width="160"></a>
  <a href="Journal-of-Financial-Research-Skills/"><img src="assets/covers/journal-of-financial-research.png" alt="《金融研究》 Journal of Financial Research" width="160"></a>
  <a href="Journal-of-Management-Sciences-in-China-Skills/"><img src="assets/covers/journal-of-management-sciences-china.png" alt="《管理科学学报》 J. of Management Sciences in China" width="160"></a>
  <a href="Nankai-Business-Review-Skills/"><img src="assets/covers/nankai-business-review.png" alt="《南开管理评论》 Nankai Business Review" width="160"></a>
  <a href="Sociological-Studies-Skills/"><img src="assets/covers/sociological-studies.png" alt="《社会学研究》 Sociological Studies" width="160"></a>
</p>
<p align="center">
  <sub>中文顶尖社科期刊 —— 每张封面直达一个按刊定制的 Skill 包。</sub>
</p>
<p align="center">
  <a href="English-SocialScience-Journal-Skills/skills/american-economic-review/"><img src="assets/covers/american-economic-review.png" alt="American Economic Review" width="160"></a>
  <a href="English-SocialScience-Journal-Skills/skills/quarterly-journal-of-economics/"><img src="assets/covers/quarterly-journal-of-economics.png" alt="Quarterly Journal of Economics" width="160"></a>
  <a href="English-SocialScience-Journal-Skills/skills/journal-of-political-economy/"><img src="assets/covers/journal-of-political-economy.png" alt="Journal of Political Economy" width="160"></a>
  <a href="English-SocialScience-Journal-Skills/skills/econometrica/"><img src="assets/covers/econometrica.png" alt="Econometrica" width="160"></a>
  <a href="English-SocialScience-Journal-Skills/skills/review-of-economic-studies/"><img src="assets/covers/review-of-economic-studies.png" alt="Review of Economic Studies" width="160"></a>
  <a href="English-SocialScience-Journal-Skills/skills/journal-of-finance/"><img src="assets/covers/journal-of-finance.png" alt="Journal of Finance" width="160"></a>
  <a href="English-SocialScience-Journal-Skills/skills/journal-of-financial-economics/"><img src="assets/covers/journal-of-financial-economics.png" alt="Journal of Financial Economics" width="160"></a>
  <a href="English-SocialScience-Journal-Skills/skills/review-of-financial-studies/"><img src="assets/covers/review-of-financial-studies.png" alt="Review of Financial Studies" width="160"></a>
  <a href="English-SocialScience-Journal-Skills/skills/academy-of-management-journal/"><img src="assets/covers/academy-of-management-journal.png" alt="Academy of Management Journal" width="160"></a>
  <a href="English-SocialScience-Journal-Skills/skills/academy-of-management-review/"><img src="assets/covers/academy-of-management-review.png" alt="Academy of Management Review" width="160"></a>
  <a href="English-SocialScience-Journal-Skills/skills/administrative-science-quarterly/"><img src="assets/covers/administrative-science-quarterly.png" alt="Administrative Science Quarterly" width="160"></a>
  <a href="English-SocialScience-Journal-Skills/skills/strategic-management-journal/"><img src="assets/covers/strategic-management-journal.png" alt="Strategic Management Journal" width="160"></a>
  <a href="English-SocialScience-Journal-Skills/skills/journal-of-marketing/"><img src="assets/covers/journal-of-marketing.png" alt="Journal of Marketing" width="160"></a>
  <a href="English-SocialScience-Journal-Skills/skills/journal-of-marketing-research/"><img src="assets/covers/journal-of-marketing-research.png" alt="Journal of Marketing Research" width="160"></a>
  <a href="English-SocialScience-Journal-Skills/skills/marketing-science/"><img src="assets/covers/marketing-science.png" alt="Marketing Science" width="160"></a>
  <a href="English-SocialScience-Journal-Skills/skills/the-accounting-review/"><img src="assets/covers/the-accounting-review.png" alt="The Accounting Review" width="160"></a>
  <a href="English-SocialScience-Journal-Skills/skills/journal-of-accounting-research/"><img src="assets/covers/journal-of-accounting-research.png" alt="Journal of Accounting Research" width="160"></a>
  <a href="English-SocialScience-Journal-Skills/skills/journal-of-accounting-and-economics/"><img src="assets/covers/journal-of-accounting-and-economics.png" alt="Journal of Accounting and Economics" width="160"></a>
  <a href="English-SocialScience-Journal-Skills/skills/management-science/"><img src="assets/covers/management-science.png" alt="Management Science" width="160"></a>
  <a href="English-SocialScience-Journal-Skills/skills/operations-research/"><img src="assets/covers/operations-research.png" alt="Operations Research" width="160"></a>
  <a href="English-SocialScience-Journal-Skills/skills/mis-quarterly/"><img src="assets/covers/mis-quarterly.png" alt="MIS Quarterly" width="160"></a>
  <a href="English-SocialScience-Journal-Skills/skills/information-systems-research/"><img src="assets/covers/information-systems-research.png" alt="Information Systems Research" width="160"></a>
</p>
<p align="center">
  <sub>英文经管顶尖期刊 —— 来自 <a href="English-SocialScience-Journal-Skills/">English-SocialScience-Journal-Skills</a> 广度合集（<b>100 本期刊 + 选刊路由</b>）。Top-5、Top-3、FT50、UTD24 等标签用于说明分层。</sub>
</p>
<details open>
<summary><b>🔬 默认展开：自然科学 · 医学国际顶刊 —— 154 本旗舰封面墙</b>　综合多学科 · 生命科学 · 临床医学 · Nature 子刊 · 物理天文 · 化学材料 · 地球环境 · 数学计算 · 跨学科前沿</summary>

<!-- STEM-WALL-START -->
<h3 align="center">🔬 自然科学 · 医学国际顶刊 —— 覆盖 154 本旗舰期刊</h3>
<p align="center"><sub>点击任意封面进入对应 Skill 包。<b>深度包（12 技能）</b>：Science · Nature · Cell · Cancer Cell · PNAS · PNAS Nexus · NEJM · JAMA · The Lancet · PRL · JACS · ES&amp;T；其余链接至 <a href="English-NaturalScience-Journal-Skills/">English-NaturalScience-Journal-Skills</a> 广度合集页。</sub></p>

<p align="center"><b>综合 · 多学科 <i>Multidisciplinary</i></b></p>
<p align="center">
  <a href="Science-Skills/"><img src="assets/covers/science.png" alt="Science" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature/"><img src="assets/covers/nature.png" alt="Nature" width="108"></a>
  <a href="PNAS-Skills/"><img src="assets/covers/pnas.png" alt="PNAS" width="108"></a>
  <a href="PNAS-Nexus-Skills/"><img src="assets/covers/pnas-nexus.svg" alt="PNAS Nexus" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/science-advances/"><img src="assets/covers/science-advances.png" alt="Science Advances" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-communications/"><img src="assets/covers/nature-communications.png" alt="Nature Communications" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/national-science-review/"><img src="assets/covers/national-science-review.png" alt="National Science Review" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/the-innovation/"><img src="assets/covers/the-innovation.png" alt="The Innovation" width="108"></a>
</p>

<p align="center"><b>生命科学 <i>Life Sciences</i></b></p>
<p align="center">
  <a href="Cell-Skills/"><img src="assets/covers/cell.png" alt="Cell" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/molecular-cell/"><img src="assets/covers/molecular-cell.png" alt="Molecular Cell" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/cell-stem-cell/"><img src="assets/covers/cell-stem-cell.png" alt="Cell Stem Cell" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/cell-metabolism/"><img src="assets/covers/cell-metabolism.png" alt="Cell Metabolism" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/cell-host-and-microbe/"><img src="assets/covers/cell-host-and-microbe.png" alt="Cell Host & Microbe" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/developmental-cell/"><img src="assets/covers/developmental-cell.png" alt="Developmental Cell" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/current-biology/"><img src="assets/covers/current-biology.png" alt="Current Biology" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/immunity/"><img src="assets/covers/immunity.png" alt="Immunity" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/neuron/"><img src="assets/covers/neuron.png" alt="Neuron" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/the-plant-cell/"><img src="assets/covers/the-plant-cell.png" alt="The Plant Cell" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/genome-biology/"><img src="assets/covers/genome-biology.png" alt="Genome Biology" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nucleic-acids-research/"><img src="assets/covers/nucleic-acids-research.png" alt="Nucleic Acids Research" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/the-embo-journal/"><img src="assets/covers/the-embo-journal.png" alt="The EMBO Journal" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/elife/"><img src="assets/covers/elife.png" alt="eLife" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/plos-biology/"><img src="assets/covers/plos-biology.png" alt="PLOS Biology" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/molecular-biology-and-evolution/"><img src="assets/covers/molecular-biology-and-evolution.png" alt="Molecular Biology & Evolution" width="108"></a>
</p>

<p align="center"><b>临床医学 <i>Clinical Medicine</i></b></p>
<p align="center">
  <a href="NEJM-Skills/"><img src="assets/covers/nejm.png" alt="NEJM" width="108"></a>
  <a href="Lancet-Skills/"><img src="assets/covers/the-lancet.png" alt="The Lancet" width="108"></a>
  <a href="JAMA-Skills/"><img src="assets/covers/jama.png" alt="JAMA" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/the-bmj/"><img src="assets/covers/the-bmj.png" alt="The BMJ" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/annals-of-internal-medicine/"><img src="assets/covers/annals-of-internal-medicine.png" alt="Annals of Internal Medicine" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-medicine/"><img src="assets/covers/nature-medicine.png" alt="Nature Medicine" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/ca-a-cancer-journal-for-clinicians/"><img src="assets/covers/ca-a-cancer-journal-for-clinicians.png" alt="CA: A Cancer Journal for Clinicians" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/journal-of-clinical-oncology/"><img src="assets/covers/journal-of-clinical-oncology.png" alt="Journal of Clinical Oncology" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/journal-of-clinical-investigation/"><img src="assets/covers/journal-of-clinical-investigation.png" alt="Journal of Clinical Investigation" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/journal-of-experimental-medicine/"><img src="assets/covers/journal-of-experimental-medicine.png" alt="Journal of Experimental Medicine" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/cancer-discovery/"><img src="assets/covers/cancer-discovery.png" alt="Cancer Discovery" width="108"></a>
  <a href="Cancer-Cell-Skills/"><img src="assets/covers/cancer-cell.png" alt="Cancer Cell" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/the-lancet-oncology/"><img src="assets/covers/the-lancet-oncology.png" alt="The Lancet Oncology" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/the-lancet-neurology/"><img src="assets/covers/the-lancet-neurology.png" alt="The Lancet Neurology" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/the-lancet-infectious-diseases/"><img src="assets/covers/the-lancet-infectious-diseases.png" alt="The Lancet Infectious Diseases" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/circulation/"><img src="assets/covers/circulation.png" alt="Circulation" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/european-heart-journal/"><img src="assets/covers/european-heart-journal.png" alt="European Heart Journal" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/journal-of-the-american-college-of-cardiology/"><img src="assets/covers/journal-of-the-american-college-of-cardiology.png" alt="J. Am. College of Cardiology" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/blood/"><img src="assets/covers/blood.png" alt="Blood" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/gastroenterology/"><img src="assets/covers/gastroenterology.png" alt="Gastroenterology" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/gut/"><img src="assets/covers/gut.png" alt="Gut" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/diabetes-care/"><img src="assets/covers/diabetes-care.png" alt="Diabetes Care" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/plos-medicine/"><img src="assets/covers/plos-medicine.png" alt="PLOS Medicine" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/molecular-psychiatry/"><img src="assets/covers/molecular-psychiatry.png" alt="Molecular Psychiatry" width="108"></a>
</p>

<p align="center"><b>Nature 子刊 <i>Nature Research</i></b></p>
<p align="center">
  <a href="English-NaturalScience-Journal-Skills/skills/nature-genetics/"><img src="assets/covers/nature-genetics.png" alt="Nature Genetics" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-methods/"><img src="assets/covers/nature-methods.png" alt="Nature Methods" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-biotechnology/"><img src="assets/covers/nature-biotechnology.png" alt="Nature Biotechnology" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-cell-biology/"><img src="assets/covers/nature-cell-biology.png" alt="Nature Cell Biology" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-immunology/"><img src="assets/covers/nature-immunology.png" alt="Nature Immunology" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-microbiology/"><img src="assets/covers/nature-microbiology.png" alt="Nature Microbiology" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-neuroscience/"><img src="assets/covers/nature-neuroscience.png" alt="Nature Neuroscience" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-structural-and-molecular-biology/"><img src="assets/covers/nature-structural-and-molecular-biology.png" alt="Nature Structural & Molecular Biology" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-human-behaviour/"><img src="assets/covers/nature-human-behaviour.png" alt="Nature Human Behaviour" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-machine-intelligence/"><img src="assets/covers/nature-machine-intelligence.png" alt="Nature Machine Intelligence" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-materials/"><img src="assets/covers/nature-materials.png" alt="Nature Materials" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-nanotechnology/"><img src="assets/covers/nature-nanotechnology.png" alt="Nature Nanotechnology" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-chemistry/"><img src="assets/covers/nature-chemistry.png" alt="Nature Chemistry" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-catalysis/"><img src="assets/covers/nature-catalysis.png" alt="Nature Catalysis" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-physics/"><img src="assets/covers/nature-physics.png" alt="Nature Physics" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-photonics/"><img src="assets/covers/nature-photonics.png" alt="Nature Photonics" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-astronomy/"><img src="assets/covers/nature-astronomy.png" alt="Nature Astronomy" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-geoscience/"><img src="assets/covers/nature-geoscience.png" alt="Nature Geoscience" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-climate-change/"><img src="assets/covers/nature-climate-change.png" alt="Nature Climate Change" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-ecology-and-evolution/"><img src="assets/covers/nature-ecology-and-evolution.png" alt="Nature Ecology & Evolution" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-energy/"><img src="assets/covers/nature-energy.png" alt="Nature Energy" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-sustainability/"><img src="assets/covers/nature-sustainability.png" alt="Nature Sustainability" width="108"></a>
</p>

<p align="center"><b>物理与天文 <i>Physics &amp; Astronomy</i></b></p>
<p align="center">
  <a href="Physical-Review-Letters-Skills/"><img src="assets/covers/physical-review-letters.png" alt="Physical Review Letters" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/physical-review-x/"><img src="assets/covers/physical-review-x.png" alt="Physical Review X" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/physical-review-b/"><img src="assets/covers/physical-review-b.png" alt="Physical Review B" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/physical-review-d/"><img src="assets/covers/physical-review-d.png" alt="Physical Review D" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/reviews-of-modern-physics/"><img src="assets/covers/reviews-of-modern-physics.png" alt="Reviews of Modern Physics" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/reports-on-progress-in-physics/"><img src="assets/covers/reports-on-progress-in-physics.png" alt="Reports On Progress In Physics" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/prx-quantum/"><img src="assets/covers/prx-quantum.png" alt="PRX Quantum" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/the-astrophysical-journal/"><img src="assets/covers/the-astrophysical-journal.png" alt="The Astrophysical Journal" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/monthly-notices-of-the-royal-astronomical-society/"><img src="assets/covers/monthly-notices-of-the-royal-astronomical-society.png" alt="MNRAS" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/astronomy-and-astrophysics/"><img src="assets/covers/astronomy-and-astrophysics.png" alt="Astronomy & Astrophysics" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/the-astronomical-journal/"><img src="assets/covers/the-astronomical-journal.png" alt="The Astronomical Journal" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/journal-of-high-energy-physics/"><img src="assets/covers/journal-of-high-energy-physics.png" alt="Journal of High Energy Physics" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/new-journal-of-physics/"><img src="assets/covers/new-journal-of-physics.png" alt="New Journal of Physics" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/physical-review-e/"><img src="assets/covers/physical-review-e.png" alt="Physical Review E" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/physical-review-applied/"><img src="assets/covers/physical-review-applied.png" alt="Physical Review Applied" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-reviews-physics/"><img src="assets/covers/nature-reviews-physics.png" alt="Nature Reviews Physics" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/physics-reports/"><img src="assets/covers/physics-reports.png" alt="Physics Reports" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/classical-and-quantum-gravity/"><img src="assets/covers/classical-and-quantum-gravity.png" alt="Classical and Quantum Gravity" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/living-reviews-in-relativity/"><img src="assets/covers/living-reviews-in-relativity.png" alt="Living Reviews in Relativity" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/astrophysical-journal-letters/"><img src="assets/covers/astrophysical-journal-letters.png" alt="The Astrophysical Journal Letters" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/annual-review-of-astronomy-and-astrophysics/"><img src="assets/covers/annual-review-of-astronomy-and-astrophysics.png" alt="Annual Review of Astronomy and Astrophysics" width="108"></a>
</p>

<p align="center"><b>化学与材料 <i>Chemistry &amp; Materials</i></b></p>
<p align="center">
  <a href="Journal-of-the-American-Chemical-Society-Skills/"><img src="assets/covers/journal-of-the-american-chemical-society.png" alt="Journal of the American Chemical Society" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/angewandte-chemie-international-edition/"><img src="assets/covers/angewandte-chemie-international-edition.png" alt="Angewandte Chemie Int. Ed." width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/chemical-reviews/"><img src="assets/covers/chemical-reviews.png" alt="Chemical Reviews" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/chemical-society-reviews/"><img src="assets/covers/chemical-society-reviews.png" alt="Chemical Society Reviews" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/accounts-of-chemical-research/"><img src="assets/covers/accounts-of-chemical-research.png" alt="Accounts of Chemical Research" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/chem/"><img src="assets/covers/chem.png" alt="Chem" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/acs-nano/"><img src="assets/covers/acs-nano.png" alt="ACS Nano" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/advanced-materials/"><img src="assets/covers/advanced-materials.png" alt="Advanced Materials" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/joule/"><img src="assets/covers/joule.png" alt="Joule" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/energy-and-environmental-science/"><img src="assets/covers/energy-and-environmental-science.png" alt="Energy & Environmental Science" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-reviews-chemistry/"><img src="assets/covers/nature-reviews-chemistry.png" alt="Nature Reviews Chemistry" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/acs-catalysis/"><img src="assets/covers/acs-catalysis.png" alt="ACS Catalysis" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-reviews-materials/"><img src="assets/covers/nature-reviews-materials.png" alt="Nature Reviews Materials" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/matter/"><img src="assets/covers/matter.png" alt="Matter" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-synthesis/"><img src="assets/covers/nature-synthesis.png" alt="Nature Synthesis" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/jacs-au/"><img src="assets/covers/jacs-au.png" alt="JACS Au" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/acs-central-science/"><img src="assets/covers/acs-central-science.png" alt="ACS Central Science" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/coordination-chemistry-reviews/"><img src="assets/covers/coordination-chemistry-reviews.png" alt="Coordination Chemistry Reviews" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/advanced-energy-materials/"><img src="assets/covers/advanced-energy-materials.png" alt="Advanced Energy Materials" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/advanced-functional-materials/"><img src="assets/covers/advanced-functional-materials.png" alt="Advanced Functional Materials" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/acs-energy-letters/"><img src="assets/covers/acs-energy-letters.png" alt="ACS Energy Letters" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/npj-computational-materials/"><img src="assets/covers/npj-computational-materials.png" alt="npj Computational Materials" width="108"></a>
</p>

<p align="center"><b>地球 · 环境 · 生态 <i>Earth &amp; Environment</i></b></p>
<p align="center">
  <a href="Environmental-Science-and-Technology-Skills/"><img src="assets/covers/environmental-science-and-technology.png" alt="Environmental Science & Technology" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/ecology-letters/"><img src="assets/covers/ecology-letters.png" alt="Ecology Letters" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/one-earth/"><img src="assets/covers/one-earth.png" alt="One Earth" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/trends-in-ecology-and-evolution/"><img src="assets/covers/trends-in-ecology-and-evolution.png" alt="Trends in Ecology & Evolution" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/global-ecology-and-biogeography/"><img src="assets/covers/global-ecology-and-biogeography.png" alt="Global Ecology and Biogeography" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/the-isme-journal/"><img src="assets/covers/the-isme-journal.png" alt="The ISME Journal" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/geophysical-research-letters/"><img src="assets/covers/geophysical-research-letters.png" alt="Geophysical Research Letters" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/reviews-of-geophysics/"><img src="assets/covers/reviews-of-geophysics.png" alt="Reviews of Geophysics" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-water/"><img src="assets/covers/nature-water.png" alt="Nature Water" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/water-research/"><img src="assets/covers/water-research.png" alt="Water Research" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/atmospheric-chemistry-and-physics/"><img src="assets/covers/atmospheric-chemistry-and-physics.png" alt="Atmospheric Chemistry and Physics" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/annual-review-of-ecology-evolution-and-systematics/"><img src="assets/covers/annual-review-of-ecology-evolution-and-systematics.png" alt="Annual Review of Ecology, Evolution, and Systematics" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/molecular-ecology/"><img src="assets/covers/molecular-ecology.png" alt="Molecular Ecology" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/journal-of-ecology/"><img src="assets/covers/journal-of-ecology.png" alt="Journal of Ecology" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/functional-ecology/"><img src="assets/covers/functional-ecology.png" alt="Functional Ecology" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/journal-of-geophysical-research-atmospheres/"><img src="assets/covers/journal-of-geophysical-research-atmospheres.png" alt="JGR: Atmospheres" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-reviews-earth-and-environment/"><img src="assets/covers/nature-reviews-earth-and-environment.png" alt="Nature Reviews Earth & Environment" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/earths-future/"><img src="assets/covers/earths-future.png" alt="Earth's Future" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/the-cryosphere/"><img src="assets/covers/the-cryosphere.png" alt="The Cryosphere" width="108"></a>
</p>

<p align="center"><b>数学 · 计算 <i>Mathematics &amp; Computation</i></b></p>
<p align="center">
  <a href="English-NaturalScience-Journal-Skills/skills/annals-of-mathematics/"><img src="assets/covers/annals-of-mathematics.png" alt="Annals of Mathematics" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/inventiones-mathematicae/"><img src="assets/covers/inventiones-mathematicae.png" alt="Inventiones Mathematicae" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/journal-of-the-american-mathematical-society/"><img src="assets/covers/journal-of-the-american-mathematical-society.png" alt="J. Amer. Math. Soc." width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/journal-of-machine-learning-research/"><img src="assets/covers/journal-of-machine-learning-research.png" alt="JMLR" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/ieee-transactions-on-pattern-analysis-and-machine-intelligence/"><img src="assets/covers/ieee-transactions-on-pattern-analysis-and-machine-intelligence.png" alt="IEEE TPAMI" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/communications-on-pure-and-applied-mathematics/"><img src="assets/covers/communications-on-pure-and-applied-mathematics.png" alt="Communications on Pure and Applied Mathematics" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/advances-in-mathematics/"><img src="assets/covers/advances-in-mathematics.png" alt="Advances in Mathematics" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/duke-mathematical-journal/"><img src="assets/covers/duke-mathematical-journal.png" alt="Duke Mathematical Journal" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/siam-review/"><img src="assets/covers/siam-review.png" alt="SIAM Review" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/journal-of-the-acm/"><img src="assets/covers/journal-of-the-acm.png" alt="Journal of the ACM" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/acta-mathematica/"><img src="assets/covers/acta-mathematica.png" alt="Acta Mathematica" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/geometry-and-topology/"><img src="assets/covers/geometry-and-topology.png" alt="Geometry & Topology" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/foundations-of-computational-mathematics/"><img src="assets/covers/foundations-of-computational-mathematics.png" alt="Foundations of Computational Mathematics" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/siam-journal-on-computing/"><img src="assets/covers/siam-journal-on-computing.png" alt="SIAM Journal on Computing" width="108"></a>
</p>

<p align="center"><b>跨学科前沿 <i>Frontiers</i></b></p>
<p align="center">
  <a href="English-NaturalScience-Journal-Skills/skills/science-immunology/"><img src="assets/covers/science-immunology.png" alt="Science Immunology" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/science-robotics/"><img src="assets/covers/science-robotics.png" alt="Science Robotics" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/science-translational-medicine/"><img src="assets/covers/science-translational-medicine.png" alt="Science Translational Medicine" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/trends-in-cognitive-sciences/"><img src="assets/covers/trends-in-cognitive-sciences.png" alt="Trends In Cognitive Sciences" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/science-signaling/"><img src="assets/covers/science-signaling.png" alt="Science Signaling" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/cell-reports-medicine/"><img src="assets/covers/cell-reports-medicine.png" alt="Cell Reports Medicine" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-reviews-methods-primers/"><img src="assets/covers/nature-reviews-methods-primers.png" alt="Nature Reviews Methods Primers" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/nature-reviews-drug-discovery/"><img src="assets/covers/nature-reviews-drug-discovery.png" alt="Nature Reviews Drug Discovery" width="108"></a>
  <a href="English-NaturalScience-Journal-Skills/skills/the-lancet-digital-health/"><img src="assets/covers/the-lancet-digital-health.png" alt="The Lancet Digital Health" width="108"></a>
</p>
<!-- STEM-WALL-END -->

</details>

按**期刊与会议**组织的 Agent Skill 包索引——每个 skill 覆盖论文生命周期的一个环节：选题、定位核心进展、识别策略、表格与图件规范、复制包 / 数据可得性准备、投稿与修改回复。收录范围横跨以下 **11 个主流学科板块**：**综合·交叉**（综合性大刊、交叉科学、计算社会科学、生物信息、网络科学），**经管与商科**（经济学、金融、会计、管理、营销、运营、信息系统、创新创业），**社会科学**（社会学、人类学、政治学、法学、公共管理、人口学、传播学、地理学、心理学），**人文学科**（历史、哲学、文学、艺术、宗教学），**数学与物理科学**（数学、统计、物理、天文、化学、材料、能源），**生命科学**（细胞、分子、基因组、免疫、微生物、神经、植物、生态演化），**医学与健康**（临床综合、肿瘤、心血管、神经、感染、内科、公共卫生、转化医学），**工程与技术**（控制、通信、电子、电力、机器人、生医工程、制造、航空、土木交通、化工过程），**计算机科学与 AI**（机器学习、人工智能、数据挖掘、自然语言处理、计算机视觉、机器人、人机交互、系统、安全、软件工程），**农业·环境·地球科学**（农业、食品、植物、土壤、作物、环境、气候、地球、大气、水文、海洋），以及**体育科学**（运动人体科学、运动医学、训练学、体育人文社会学）。

每个 pack 都是**针对单一期刊**的方法论沉淀：它编码了某一本期刊的编委偏好、格式规范、识别标准和审稿文化。通用的"科研写作"Skill 包做不到这一点。

---

> ### 🎯 一句话：把"投哪本、怎么写、为什么被拒"变成一套可安装、按刊定制的 AI 工作流。
>
> 你的稿子在 **AER** 卡在识别策略，在 **《管理世界》** 卡在缺中国制度背景，在 **《经济研究》** 卡在缺经典理论文献——**同一篇文章，退稿点完全不同**。一套泛泛的"学术写作"助手永远学不会这种差异。本仓库为每一本期刊单独编码它的编委偏好、格式红线和审稿文化。

### ⚡ 30 秒上手

```bash
# 1) 把本仓库添加为 marketplace（一次即可）
/plugin marketplace add https://github.com/brycewang-stanford/awesome-journal-skills
# 2) 安装目标期刊的 pack（以 QJE 为例；pack 名见各深度包 / 广度合集页面）
/plugin install qje-skills
/reload-plugins
```

然后把目标期刊的稿子交给它的 workflow skill：

```text
用 qje-workflow 评估我这份稿子离 QJE 的发表标准还差什么，下一步该做什么。
```

**还没定投哪本？** 直接装跨刊工具包，让它替你选：

```bash
/plugin install research-toolkit-skills
```

```text
用 rt-journal-match：这是我的摘要，该投哪几本、按什么顺序投？
```

它会先给稿子画像，再从 **744 本刊/会**的索引里排出 reach / match / safe 三档，并提前写好改投阶梯。

选刊的检索环节不是自说自话，而是**一条可以自己跑的命令**：

```bash
python3 tools/match_venues.py --title "..." --abstract "..." \
        --discipline economics/labor --lane empirical --top 15
```

评测打的就是这条命令走的同一段代码——1738 篇论文的 gold set 切成调参一半、报数一半，**只给标题**这种最苛刻的问法，留出集 recall@10 = 65.7%；贴上摘要（作者真正会做的事）是 71.9%，给对学科是 77.7%（[`eval/RESULTS.md`](shared-resources/journal-selection/eval/RESULTS.md)）。每本刊/会有**两套词表**：一套来自这个仓库自己写的流程散文，一套来自它实际发表过的文章标题——后者是 2026-08 新增的，只它一项就把标题检索从 46.3% 抬到 65.7%，并把「真实 venue 在任何深度都检索不到」的比例从 15% 压到 3.8%。检索只负责**给出该读哪几本**，投不投仍要打开每本刊自己的 pack 和 source-map 来判断。

定了阶梯还可以算账：`rt-ladder-ev` 把「先冲顶刊再降级」和「直接从第二档起投」换算成月数与最终发出去的概率——真正吃掉一年的是**顺序**，不是某一本刊。

> **只想找某一本刊？**[**CATALOG.md**](CATALOG.md) 按学科列出全部 744 本刊/会，每本都标注了要安装的插件名（机器可读版：[`catalog.json`](catalog.json)）。

### 🧭 目录

| 🧭 入门 · 理念 | 📚 浏览 · 索引 | 🚀 使用 · 协作 |
|---|---|---|
| [快速浏览与布局指南](#-快速浏览与布局指南) | [Skill Pack 一览](#-skill-pack-一览) | [如何使用](#-如何使用) |
| [为什么按期刊](#-为什么要按期刊做-skills) | [根目录 201 个期刊入口](#-根目录-201-个期刊文件夹) | [Pack 选择速查](#-pack-选择速查) |
| [路线图](#-路线图) | [仓库结构](#-仓库结构) | [贡献](#-贡献) |
| [相关项目](#-相关项目) | [维护团队](#-维护团队) | [🌐 English README](README.en.md) |

### 📊 覆盖一览

| 板块 | 子领域 | 代表 venue | 形态 |
|------|--------|-----------|------|
| <a id="discipline-cross"></a>🌐 **综合·交叉** | 综合性大刊 · 交叉科学 · 计算社科 · 生物信息 · 网络科学 | Science · PNAS · Nature Communications · Science Advances · PNAS Nexus · Nature Human Behaviour | 深度包 + 英文自然科学广度合集 + 第三方 Nature 系 |
| <a id="discipline-business"></a>💼 **经济学与管理学** | 经济 · 金融 · 管理 · 会计 · 营销 · 运营 · 信息系统 | AER · QJE · JPE · Econometrica · JF · AMJ · TAR · MISQ ·《经济研究》·《管理世界》 | 深度包 + 中英文广度合集 |
| <a id="discipline-social-sciences"></a>🧭 **社会科学** | 社会学 · 人类学 · 政治学 · 心理学 · 教育 · 人口 · 传播 · 公共管理 · 法学 · 地理 | ASR · AJS · APSR · AJPS · JPSP · Demography · POQ · HLR · Progress in Human Geography | 深度包 + 中英文广度合集 |
| <a id="discipline-humanities"></a>🏛 **人文学科** | 历史 · 艺术史 · 哲学 · 文学 · 宗教 · 批评理论 | AHR · PMLA · Mind · Critical Inquiry · The Art Bulletin · JAAR | 深度包 + 英文人文广度合集 |
| <a id="discipline-math-physical"></a>📐 **数学与物理科学** | 数学 · 物理 · 天文 · 化学 · 材料 · 能源 | Annals of Mathematics · PRL · Nature Physics · JACS · Nature Materials · Nature Energy | 深度包 + 英文自然科学广度合集 |
| <a id="discipline-life-sciences"></a>🧬 **生命科学** | 细胞 · 分子 · 基因组 · 免疫 · 微生物 · 神经 · 植物 · 生态演化 | Cell · Cancer Cell · Molecular Cell · Neuron · Immunity · The Plant Cell · eLife | 深度包 + 英文自然科学广度合集 |
| <a id="discipline-medicine-health"></a>🩺 **医学与健康** | 临床综合 · 肿瘤 · 心血管 · 神经 · 感染 · 内科 · 公共健康 · 转化医学 | NEJM · The Lancet · JAMA · BMJ · JCO · Circulation · Blood · Gastroenterology | 深度包 + 临床医学广度合集 + 英文自然科学广度合集 |
| <a id="discipline-engineering-tech"></a>⚙️ **工程与技术** | 控制 · 通信 · 信号 · 电力 · 机器人 · 光子 · 生医工程 · 材料 | Proceedings of the IEEE · TAC · Automatica · Optica · Nature Electronics · Acta Materialia | 英文工程技术广度合集 |
| <a id="discipline-cs-ai"></a>🤖 **计算机科学与 AI** | AI/ML · CV · NLP · 数据挖掘 · 系统 · 数据库 · 安全 · HCI · 理论 | NeurIPS · ICML · ICLR · AAAI · IJCAI · AISTATS · UAI · COLT · MLSys · KDD · WebConf · WSDM · SIGIR · CVPR · ICCV · ACL · EMNLP · ICRA · CHI · SOSP · OSDI · IEEE S&P · ACM CCS · ICSE · NAACL · ECCV · PLDI · SIGMOD · STOC · NSDI · USENIX Security · NDSS · FOCS · SODA · POPL · OOPSLA · VLDB · CIKM · EuroSys · ASPLOS · UIST · CSCW · ISCA · MICRO · RSS · CoRL · INTERSPEECH · COLM · HPCA · IROS · ICDE · ICDM · RecSys · MobiCom · ACM MM · ICASSP · SIGCOMM · EACL · AAMAS · WACV · MobiSys · SenSys · ISSTA · FSE · ASE · PODS · CoNEXT · IMC · IPSN · VIS · ICSME · ECAI · ATC · FAST · PPoPP · CAV · ICALP · PODC · SIGMETRICS · PerCom · SIGGRAPH · INFOCOM · ITCS · HRI · SoCC · DAC · EDBT · TACAS · FAccT · ICDT + 155 个会议 | CS/AI 深度包 + 会议广度合集 |
| <a id="discipline-agri-env-earth"></a>🌱 **农业·环境·地球科学** | 农业系统 · 作物 · 环境科学 · 气候 · 生态保护 · 地球系统 | Field Crops Research · Agricultural Systems · ES&T · Global Environmental Change · Conservation Biology · Global Change Biology | 深度包 + 农业环境广度合集 |
| <a id="discipline-sport-science"></a>🏅 **体育科学** | 运动训练 · 体育教育 · 运动人体科学 · 体育社会科学 | 《体育科学》·《北京体育大学学报》·《上海体育学院学报》 | 中文体育学广度合集 |

<sub>共 <b>300 个 pack / 4166 个 skill</b>。"深度包"= 单刊单会全流程（约 12 个 skill）；"广度合集"= 每个 venue 一个轻量"选刊定位 + 写作风格"skill 加一个 router。</sub>

---

## 🧭 快速浏览与布局指南

可以按三步理解这个仓库：

| 你看到的入口 | 它是什么 | 什么时候用 |
|---|---|---|
| **封面卡和根目录期刊文件夹**，例如 `American-Economic-Review/` 或 `Jingji-Yanjiu/` | 只负责导航；它们指向 canonical skill 位置，故意不放 `SKILL.md`。 | 你在 GitHub 根目录按期刊名浏览。 |
| **深度包**，例如 `Economic-Research-Journal-Skills/`、`Cell-Skills/` 或 `Quarterly-Journal-of-Economics-Skills/` | 单刊全流程工作流，通常含 9-13 个 skills，覆盖选题、定位、方法、表格、投稿和回复。 | 目标期刊已确定，且需要完整投稿生命周期支持。 |
| **广度合集**：`Chinese-SocialScience-Journal-Skills/`、`English-SocialScience-Journal-Skills/`、`English-NaturalScience-Journal-Skills/`、`Engineering-Technology-Journal-Skills/`、`Agriculture-Environment-Journal-Skills/`、`Clinical-Medicine-Journal-Skills/`、`English-Humanities-Journal-Skills/`、`Chinese-Sport-Science-Journal-Skills/`、`Computer-Science-Conference-Skills/` | 每本期刊一个轻量 fit-and-house-style skill，另有 router skill 用于选刊。 | 你需要覆盖 100 本期刊级别的路线图，或还在比较投稿目标。 |
| **第三方收录（外链）**，例如 [nature-skills](https://github.com/Yuan1z0825/nature-skills)、[claude-scholar](https://github.com/Galaxy-Dawn/claude-scholar) 或 [codex-claude-academic-skills](https://github.com/zLanqing/codex-claude-academic-skills) | 第三方上游包或通用学术工具，以外链形式收录（不再 vendored 进本仓库）。 | 你需要跨期刊的研究、写作或工作流支持。 |

经验法则：浏览时从根目录文件夹或封面卡开始；选刊时用广度合集；目标期刊确定后再进入对应深度包。

<details open>
<summary><b>📂 点击展开：仓库根目录的 201 个期刊入口文件夹</b>（100 中文拼音目录 + 100 英文目录 + 1 个独立深度包入口，方便在 GitHub 首页直接按刊名浏览）</summary>

<!-- ROOT-JOURNAL-FOLDERS:START -->

## 📂 根目录 201 个期刊文件夹

为了让用户在仓库首页的根目录就能看到完整的期刊阵列，现在有 201 个轻量入口文件夹：100 本中文经管路线图期刊使用拼音目录名，100 本英文经管 / 商科期刊使用英文题名目录名，另有 1 个独立深度包入口。这些目录只负责导航；真正可安装的 `SKILL.md` 仍保留在对应 bundle 内，因此插件路径和经审计的 skill 计数不会被重复放大。

### 中文经管路线图 · 100 个拼音目录

|  |  |  |  |
|---|---|---|---|
| [Kuaiji-Yu-Jingji-Yanjiu/](Kuaiji-Yu-Jingji-Yanjiu/)<br><sub>《会计与经济研究》</sub> | [Kuaiji-Yanjiu/](Kuaiji-Yanjiu/)<br><sub>《会计研究》</sub> | [Yatai-Jingji/](Yatai-Jingji/)<br><sub>《亚太经济》</sub> | [Shenji-Yu-Jingji-Yanjiu/](Shenji-Yu-Jingji-Yanjiu/)<br><sub>《审计与经济研究》</sub> |
| [Shenji-Yanjiu/](Shenji-Yanjiu/)<br><sub>《审计研究》</sub> | [Zhongguo-Kexueyuan-Yuankan/](Zhongguo-Kexueyuan-Yuankan/)<br><sub>《中国科学院院刊》</sub> | [Jingji-Guanli/](Jingji-Guanli/)<br><sub>《经济管理》</sub> | [Kuaiji-Pinglun/](Kuaiji-Pinglun/)<br><sub>《会计评论》</sub> |
| [Jingjixue-Jikan/](Jingjixue-Jikan/)<br><sub>《经济学（季刊）》</sub> | [Zhongguo-Jingji-Wenti/](Zhongguo-Jingji-Wenti/)<br><sub>《中国经济问题》</sub> | [Zhongguo-Gongye-Jingji/](Zhongguo-Gongye-Jingji/)<br><sub>《中国工业经济》</sub> | [Gonggong-Guanli-Pinglun/](Gonggong-Guanli-Pinglun/)<br><sub>《公共管理评论》</sub> |
| [Zhongguo-Nongcun-Jingji/](Zhongguo-Nongcun-Jingji/)<br><sub>《中国农村经济》</sub> | [Zhongguo-Nongcun-Guancha/](Zhongguo-Nongcun-Guancha/)<br><sub>《中国农村观察》</sub> | [Zhongguo-Ruan-Kexue/](Zhongguo-Ruan-Kexue/)<br><sub>《中国软科学》</sub> | [Guanli-Xuebao/](Guanli-Xuebao/)<br><sub>《管理学报》</sub> |
| [Zhongguo-Guanli-Kexue/](Zhongguo-Guanli-Kexue/)<br><sub>《中国管理科学》</sub> | [Zhongguo-Xingzheng-Guanli/](Zhongguo-Xingzheng-Guanli/)<br><sub>《中国行政管理》</sub> | [Jinrong-Pinglun/](Jinrong-Pinglun/)<br><sub>《金融评论》</sub> | [Jingji-Shehui-Tizhi-Bijiao/](Jingji-Shehui-Tizhi-Bijiao/)<br><sub>《经济社会体制比较》</sub> |
| [Xiandai-Riben-Jingji/](Xiandai-Riben-Jingji/)<br><sub>《现代日本经济》</sub> | [Dangdai-Caijing/](Dangdai-Caijing/)<br><sub>《当代财经》</sub> | [Dianzi-Zhengwu/](Dianzi-Zhengwu/)<br><sub>《电子政务》</sub> | [Huadong-Jingji-Guanli/](Huadong-Jingji-Guanli/)<br><sub>《华东经济管理》</sub> |
| [Jingji-Zongheng/](Jingji-Zongheng/)<br><sub>《经济纵横》</sub> | [Jingjixue-Dongtai/](Jingjixue-Dongtai/)<br><sub>《经济学动态》</sub> | [Jingji-Wenti/](Jingji-Wenti/)<br><sub>《经济问题》</sub> | [Jingji-Yanjiu/](Jingji-Yanjiu/)<br><sub>《经济研究》</sub> |
| [Jingji-Pinglun/](Jingji-Pinglun/)<br><sub>《经济评论》</sub> | [Jingji-Kexue/](Jingji-Kexue/)<br><sub>《经济科学》</sub> | [Jingji-Lilun-Yu-Jingji-Guanli/](Jingji-Lilun-Yu-Jingji-Guanli/)<br><sub>《经济理论与经济管理》</sub> | [Jingjixuejia/](Jingjixuejia/)<br><sub>《经济学家》</sub> |
| [Caijing-Kexue/](Caijing-Kexue/)<br><sub>《财经科学》</sub> | [Caimao-Jingji/](Caimao-Jingji/)<br><sub>《财贸经济》</sub> | [Jinrong-Jianguan-Yanjiu/](Jinrong-Jianguan-Yanjiu/)<br><sub>《金融监管研究》</sub> | [Waiguo-Jingji-Yu-Guanli/](Waiguo-Jingji-Yu-Guanli/)<br><sub>《外国经济与管理》</sub> |
| [Zhongguo-Keji-Luntan/](Zhongguo-Keji-Luntan/)<br><sub>《中国科技论坛》</sub> | [Gongcheng-Guanli-Keji-Qianyan/](Gongcheng-Guanli-Keji-Qianyan/)<br><sub>《工程管理科技前沿》</sub> | [Zhili-Yanjiu/](Zhili-Yanjiu/)<br><sub>《治理研究》</sub> | [Chanye-Jingji-Yanjiu/](Chanye-Jingji-Yanjiu/)<br><sub>《产业经济研究》</sub> |
| [Jingji-Wenti-Tansuo/](Jingji-Wenti-Tansuo/)<br><sub>《经济问题探索》</sub> | [Guoji-Jingji-Pinglun/](Guoji-Jingji-Pinglun/)<br><sub>《国际经济评论》</sub> | [Guoji-Jingmao-Tansuo/](Guoji-Jingmao-Tansuo/)<br><sub>《国际经贸探索》</sub> | [Nongye-Jingji-Wenti/](Nongye-Jingji-Wenti/)<br><sub>《农业经济问题》</sub> |
| [Nongye-Jishu-Jingji/](Nongye-Jishu-Jingji/)<br><sub>《农业技术经济》</sub> | [Shangye-Jingji-Yu-Guanli/](Shangye-Jingji-Yu-Guanli/)<br><sub>《商业经济与管理》</sub> | [Zhongyang-Caijing-Daxue-Xuebao/](Zhongyang-Caijing-Daxue-Xuebao/)<br><sub>《中央财经大学学报》</sub> | [Caijing-Yanjiu/](Caijing-Yanjiu/)<br><sub>《财经研究》</sub> |
| [Jinrong-Yanjiu/](Jinrong-Yanjiu/)<br><sub>《金融研究》</sub> | [Guangdong-Caijing-Daxue-Xuebao/](Guangdong-Caijing-Daxue-Xuebao/)<br><sub>《广东财经大学学报》</sub> | [Guanli-Gongcheng-Xuebao/](Guanli-Gongcheng-Xuebao/)<br><sub>《管理工程学报》</sub> | [Guoji-Maoyi-Wenti/](Guoji-Maoyi-Wenti/)<br><sub>《国际贸易问题》</sub> |
| [Jiangxi-Caijing-Daxue-Xuebao/](Jiangxi-Caijing-Daxue-Xuebao/)<br><sub>《江西财经大学学报》</sub> | [Hongguan-Zhiliang-Yanjiu/](Hongguan-Zhiliang-Yanjiu/)<br><sub>《宏观质量研究》</sub> | [Guanli-Xuekan/](Guanli-Xuekan/)<br><sub>《管理学刊》</sub> | [Guanli-Kexue-Xuebao/](Guanli-Kexue-Xuebao/)<br><sub>《管理科学学报》</sub> |
| [Gonggong-Guanli-Xuebao/](Gonggong-Guanli-Xuebao/)<br><sub>《公共管理学报》</sub> | [Shuliang-Jingji-Jishu-Jingji-Yanjiu/](Shuliang-Jingji-Jishu-Jingji-Yanjiu/)<br><sub>《数量经济技术经济研究》</sub> | [Shanghai-Caijing-Daxue-Xuebao/](Shanghai-Caijing-Daxue-Xuebao/)<br><sub>《上海财经大学学报》</sub> | [Shanxi-Caijing-Daxue-Xuebao/](Shanxi-Caijing-Daxue-Xuebao/)<br><sub>《山西财经大学学报》</sub> |
| [Shijie-Jingji/](Shijie-Jingji/)<br><sub>《世界经济》</sub> | [Zhongnan-Caijing-Zhengfa-Daxue-Xuebao/](Zhongnan-Caijing-Zhengfa-Daxue-Xuebao/)<br><sub>《中南财经政法大学学报》</sub> | [Hongguan-Jingji-Yanjiu/](Hongguan-Jingji-Yanjiu/)<br><sub>《宏观经济研究》</sub> | [Guanli-Pinglun/](Guanli-Pinglun/)<br><sub>《管理评论》</sub> |
| [Guanli-Kexue/](Guanli-Kexue/)<br><sub>《管理科学》</sub> | [Guanli-Shijie/](Guanli-Shijie/)<br><sub>《管理世界》</sub> | [Xiandai-Jingji-Tantao/](Xiandai-Jingji-Tantao/)<br><sub>《现代经济探讨》</sub> | [Dangdai-Jingji-Kexue/](Dangdai-Jingji-Kexue/)<br><sub>《当代经济科学》</sub> |
| [Xiandai-Caijing-Tianjin-Caijing-Daxue-Xuebao/](Xiandai-Caijing-Tianjin-Caijing-Daxue-Xuebao/)<br><sub>《现代财经（天津财经大学学报）》</sub> | [Xiandai-Jinrong-Yanjiu/](Xiandai-Jinrong-Yanjiu/)<br><sub>《现代金融研究》</sub> | [Nankai-Guanli-Pinglun/](Nankai-Guanli-Pinglun/)<br><sub>《南开管理评论》</sub> | [Nankai-Jingji-Yanjiu/](Nankai-Jingji-Yanjiu/)<br><sub>《南开经济研究》</sub> |
| [Zuzhi-Yu-Guanli/](Zuzhi-Yu-Guanli/)<br><sub>《组织与管理》</sub> | [Gonggong-Guanli-Yu-Zhengce-Pinglun/](Gonggong-Guanli-Yu-Zhengce-Pinglun/)<br><sub>《公共管理与政策评论》</sub> | [Caizheng-Yanjiu/](Caizheng-Yanjiu/)<br><sub>《财政研究》</sub> | [Gaige/](Gaige/)<br><sub>《改革》</sub> |
| [Jingji-Tizhi-Gaige/](Jingji-Tizhi-Gaige/)<br><sub>《经济体制改革》</sub> | [Yanjiu-Yu-Fazhan-Guanli/](Yanjiu-Yu-Fazhan-Guanli/)<br><sub>《研究与发展管理》</sub> | [Jingji-Yu-Guanli-Yanjiu/](Jingji-Yu-Guanli-Yanjiu/)<br><sub>《经济与管理研究》</sub> | [Caijing-Wenti-Yanjiu/](Caijing-Wenti-Yanjiu/)<br><sub>《财经问题研究》</sub> |
| [Zhengzhi-Jingjixue-Pinglun/](Zhengzhi-Jingjixue-Pinglun/)<br><sub>《政治经济学评论》</sub> | [Nongcun-Jingji/](Nongcun-Jingji/)<br><sub>《农村经济》</sub> | [Keji-Jinbu-Yu-Duice/](Keji-Jinbu-Yu-Duice/)<br><sub>《科技进步与对策》</sub> | [Kexuexue-Yu-Kexue-Jishu-Guanli/](Kexuexue-Yu-Kexue-Jishu-Guanli/)<br><sub>《科学学与科学技术管理》</sub> |
| [Keyan-Guanli/](Keyan-Guanli/)<br><sub>《科研管理》</sub> | [Kexue-Juece/](Kexue-Juece/)<br><sub>《科学决策》</sub> | [Kexue-Guanli-Yanjiu/](Kexue-Guanli-Yanjiu/)<br><sub>《科学管理研究》</sub> | [Zhengquan-Shichang-Daobao/](Zhengquan-Shichang-Daobao/)<br><sub>《证券市场导报》</sub> |
| [Shanghai-Jingji-Yanjiu/](Shanghai-Jingji-Yanjiu/)<br><sub>《上海经济研究》</sub> | [Shehui-Baozhang-Pinglun/](Shehui-Baozhang-Pinglun/)<br><sub>《社会保障评论》</sub> | [Ruan-Kexue/](Ruan-Kexue/)<br><sub>《软科学》</sub> | [Nanfang-Jingji/](Nanfang-Jingji/)<br><sub>《南方经济》</sub> |
| [Laodong-Jingji-Yanjiu/](Laodong-Jingji-Yanjiu/)<br><sub>《劳动经济研究》</sub> | [Kexuexue-Yanjiu/](Kexuexue-Yanjiu/)<br><sub>《科学学研究》</sub> | [Jinrong-Jingjixue-Yanjiu/](Jinrong-Jingjixue-Yanjiu/)<br><sub>《金融经济学研究》</sub> | [Guoji-Jinrong-Yanjiu/](Guoji-Jinrong-Yanjiu/)<br><sub>《国际金融研究》</sub> |
| [Xitong-Gongcheng-Lilun-Yu-Shijian/](Xitong-Gongcheng-Lilun-Yu-Shijian/)<br><sub>《系统工程理论与实践》</sub> | [Shuiwu-Yanjiu/](Shuiwu-Yanjiu/)<br><sub>《税务研究》</sub> | [Shijie-Jingji-Wenhui/](Shijie-Jingji-Wenhui/)<br><sub>《世界经济文汇》</sub> | [Shijie-Jingji-Yanjiu/](Shijie-Jingji-Yanjiu/)<br><sub>《世界经济研究》</sub> |

### 英文经管 / 商科 · 100 个目录

|  |  |  |  |
|---|---|---|---|
| [American-Economic-Review/](American-Economic-Review/)<br><sub>American Economic Review</sub> | [Quarterly-Journal-of-Economics/](Quarterly-Journal-of-Economics/)<br><sub>Quarterly Journal of Economics</sub> | [Journal-of-Political-Economy/](Journal-of-Political-Economy/)<br><sub>Journal of Political Economy</sub> | [Econometrica/](Econometrica/)<br><sub>Econometrica</sub> |
| [Review-of-Economic-Studies/](Review-of-Economic-Studies/)<br><sub>Review of Economic Studies</sub> | [AER-Insights/](AER-Insights/)<br><sub>AER: Insights</sub> | [AEJ-Applied-Economics/](AEJ-Applied-Economics/)<br><sub>AEJ: Applied Economics</sub> | [AEJ-Macroeconomics/](AEJ-Macroeconomics/)<br><sub>AEJ: Macroeconomics</sub> |
| [AEJ-Microeconomics/](AEJ-Microeconomics/)<br><sub>AEJ: Microeconomics</sub> | [AEJ-Economic-Policy/](AEJ-Economic-Policy/)<br><sub>AEJ: Economic Policy</sub> | [Journal-of-Economic-Literature/](Journal-of-Economic-Literature/)<br><sub>Journal of Economic Literature</sub> | [Journal-of-Economic-Perspectives/](Journal-of-Economic-Perspectives/)<br><sub>Journal of Economic Perspectives</sub> |
| [Review-of-Economics-and-Statistics/](Review-of-Economics-and-Statistics/)<br><sub>Review of Economics and Statistics</sub> | [Journal-of-Econometrics/](Journal-of-Econometrics/)<br><sub>Journal of Econometrics</sub> | [Journal-of-Monetary-Economics/](Journal-of-Monetary-Economics/)<br><sub>Journal of Monetary Economics</sub> | [Journal-of-Economic-Growth/](Journal-of-Economic-Growth/)<br><sub>Journal of Economic Growth</sub> |
| [Journal-of-Labor-Economics/](Journal-of-Labor-Economics/)<br><sub>Journal of Labor Economics</sub> | [Journal-of-the-European-Economic-Association/](Journal-of-the-European-Economic-Association/)<br><sub>Journal of the European Economic Association</sub> | [The-Economic-Journal/](The-Economic-Journal/)<br><sub>The Economic Journal</sub> | [RAND-Journal-of-Economics/](RAND-Journal-of-Economics/)<br><sub>RAND Journal of Economics</sub> |
| [Journal-of-International-Economics/](Journal-of-International-Economics/)<br><sub>Journal of International Economics</sub> | [Journal-of-Public-Economics/](Journal-of-Public-Economics/)<br><sub>Journal of Public Economics</sub> | [Journal-of-Development-Economics/](Journal-of-Development-Economics/)<br><sub>Journal of Development Economics</sub> | [Journal-of-Economic-Theory/](Journal-of-Economic-Theory/)<br><sub>Journal of Economic Theory</sub> |
| [Journal-of-Money-Credit-and-Banking/](Journal-of-Money-Credit-and-Banking/)<br><sub>Journal of Money, Credit and Banking</sub> | [Review-of-Economic-Dynamics/](Review-of-Economic-Dynamics/)<br><sub>Review of Economic Dynamics</sub> | [European-Economic-Review/](European-Economic-Review/)<br><sub>European Economic Review</sub> | [Journal-of-Human-Resources/](Journal-of-Human-Resources/)<br><sub>Journal of Human Resources</sub> |
| [International-Economic-Review/](International-Economic-Review/)<br><sub>International Economic Review</sub> | [Experimental-Economics/](Experimental-Economics/)<br><sub>Experimental Economics</sub> | [Journal-of-Applied-Econometrics/](Journal-of-Applied-Econometrics/)<br><sub>Journal of Applied Econometrics</sub> | [Journal-of-Business-and-Economic-Statistics/](Journal-of-Business-and-Economic-Statistics/)<br><sub>Journal of Business & Economic Statistics</sub> |
| [Journal-of-Health-Economics/](Journal-of-Health-Economics/)<br><sub>Journal of Health Economics</sub> | [Journal-of-Environmental-Economics-and-Management/](Journal-of-Environmental-Economics-and-Management/)<br><sub>Journal of Environmental Economics and Management</sub> | [Journal-of-Urban-Economics/](Journal-of-Urban-Economics/)<br><sub>Journal of Urban Economics</sub> | [Games-and-Economic-Behavior/](Games-and-Economic-Behavior/)<br><sub>Games and Economic Behavior</sub> |
| [Journal-of-Law-and-Economics/](Journal-of-Law-and-Economics/)<br><sub>Journal of Law and Economics</sub> | [Journal-of-Law-Economics-and-Organization/](Journal-of-Law-Economics-and-Organization/)<br><sub>Journal of Law, Economics, and Organization</sub> | [World-Development/](World-Development/)<br><sub>World Development</sub> | [World-Bank-Economic-Review/](World-Bank-Economic-Review/)<br><sub>World Bank Economic Review</sub> |
| [IMF-Economic-Review/](IMF-Economic-Review/)<br><sub>IMF Economic Review</sub> | [Annual-Review-of-Economics/](Annual-Review-of-Economics/)<br><sub>Annual Review of Economics</sub> | [Brookings-Papers-on-Economic-Activity/](Brookings-Papers-on-Economic-Activity/)<br><sub>Brookings Papers on Economic Activity</sub> | [Economic-Policy/](Economic-Policy/)<br><sub>Economic Policy</sub> |
| [Journal-of-Risk-and-Uncertainty/](Journal-of-Risk-and-Uncertainty/)<br><sub>Journal of Risk and Uncertainty</sub> | [Quantitative-Economics/](Quantitative-Economics/)<br><sub>Quantitative Economics</sub> | [The-Econometrics-Journal/](The-Econometrics-Journal/)<br><sub>The Econometrics Journal</sub> | [Econometric-Theory/](Econometric-Theory/)<br><sub>Econometric Theory</sub> |
| [Journal-of-Economic-Behavior-and-Organization/](Journal-of-Economic-Behavior-and-Organization/)<br><sub>Journal of Economic Behavior & Organization</sub> | [Journal-of-Economic-Geography/](Journal-of-Economic-Geography/)<br><sub>Journal of Economic Geography</sub> | [Journal-of-Finance/](Journal-of-Finance/)<br><sub>Journal of Finance</sub> | [Journal-of-Financial-Economics/](Journal-of-Financial-Economics/)<br><sub>Journal of Financial Economics</sub> |
| [Review-of-Financial-Studies/](Review-of-Financial-Studies/)<br><sub>Review of Financial Studies</sub> | [Review-of-Finance/](Review-of-Finance/)<br><sub>Review of Finance</sub> | [Journal-of-Financial-and-Quantitative-Analysis/](Journal-of-Financial-and-Quantitative-Analysis/)<br><sub>Journal of Financial and Quantitative Analysis</sub> | [Journal-of-Financial-Intermediation/](Journal-of-Financial-Intermediation/)<br><sub>Journal of Financial Intermediation</sub> |
| [Journal-of-Financial-Markets/](Journal-of-Financial-Markets/)<br><sub>Journal of Financial Markets</sub> | [Journal-of-Banking-and-Finance/](Journal-of-Banking-and-Finance/)<br><sub>Journal of Banking & Finance</sub> | [Journal-of-Corporate-Finance/](Journal-of-Corporate-Finance/)<br><sub>Journal of Corporate Finance</sub> | [Journal-of-International-Money-and-Finance/](Journal-of-International-Money-and-Finance/)<br><sub>Journal of International Money and Finance</sub> |
| [Mathematical-Finance/](Mathematical-Finance/)<br><sub>Mathematical Finance</sub> | [Journal-of-Empirical-Finance/](Journal-of-Empirical-Finance/)<br><sub>Journal of Empirical Finance</sub> | [Financial-Management/](Financial-Management/)<br><sub>Financial Management</sub> | [Academy-of-Management-Journal/](Academy-of-Management-Journal/)<br><sub>Academy of Management Journal</sub> |
| [Academy-of-Management-Review/](Academy-of-Management-Review/)<br><sub>Academy of Management Review</sub> | [Academy-of-Management-Annals/](Academy-of-Management-Annals/)<br><sub>Academy of Management Annals</sub> | [Administrative-Science-Quarterly/](Administrative-Science-Quarterly/)<br><sub>Administrative Science Quarterly</sub> | [Strategic-Management-Journal/](Strategic-Management-Journal/)<br><sub>Strategic Management Journal</sub> |
| [Organization-Science/](Organization-Science/)<br><sub>Organization Science</sub> | [Journal-of-Management/](Journal-of-Management/)<br><sub>Journal of Management</sub> | [Journal-of-Management-Studies/](Journal-of-Management-Studies/)<br><sub>Journal of Management Studies</sub> | [Organization-Studies/](Organization-Studies/)<br><sub>Organization Studies</sub> |
| [Human-Relations/](Human-Relations/)<br><sub>Human Relations</sub> | [Human-Resource-Management/](Human-Resource-Management/)<br><sub>Human Resource Management</sub> | [Journal-of-International-Business-Studies/](Journal-of-International-Business-Studies/)<br><sub>Journal of International Business Studies</sub> | [Research-Policy/](Research-Policy/)<br><sub>Research Policy</sub> |
| [Journal-of-Business-Venturing/](Journal-of-Business-Venturing/)<br><sub>Journal of Business Venturing</sub> | [Entrepreneurship-Theory-and-Practice/](Entrepreneurship-Theory-and-Practice/)<br><sub>Entrepreneurship Theory and Practice</sub> | [Journal-of-Marketing/](Journal-of-Marketing/)<br><sub>Journal of Marketing</sub> | [Journal-of-Marketing-Research/](Journal-of-Marketing-Research/)<br><sub>Journal of Marketing Research</sub> |
| [Marketing-Science/](Marketing-Science/)<br><sub>Marketing Science</sub> | [Journal-of-Consumer-Research/](Journal-of-Consumer-Research/)<br><sub>Journal of Consumer Research</sub> | [Journal-of-Consumer-Psychology/](Journal-of-Consumer-Psychology/)<br><sub>Journal of Consumer Psychology</sub> | [Journal-of-the-Academy-of-Marketing-Science/](Journal-of-the-Academy-of-Marketing-Science/)<br><sub>Journal of the Academy of Marketing Science</sub> |
| [The-Accounting-Review/](The-Accounting-Review/)<br><sub>The Accounting Review</sub> | [Journal-of-Accounting-Research/](Journal-of-Accounting-Research/)<br><sub>Journal of Accounting Research</sub> | [Journal-of-Accounting-and-Economics/](Journal-of-Accounting-and-Economics/)<br><sub>Journal of Accounting and Economics</sub> | [Review-of-Accounting-Studies/](Review-of-Accounting-Studies/)<br><sub>Review of Accounting Studies</sub> |
| [Contemporary-Accounting-Research/](Contemporary-Accounting-Research/)<br><sub>Contemporary Accounting Research</sub> | [Accounting-Organizations-and-Society/](Accounting-Organizations-and-Society/)<br><sub>Accounting, Organizations and Society</sub> | [Management-Science/](Management-Science/)<br><sub>Management Science</sub> | [Operations-Research/](Operations-Research/)<br><sub>Operations Research</sub> |
| [Manufacturing-and-Service-Operations-Management/](Manufacturing-and-Service-Operations-Management/)<br><sub>Manufacturing & Service Operations Management</sub> | [Journal-of-Operations-Management/](Journal-of-Operations-Management/)<br><sub>Journal of Operations Management</sub> | [Production-and-Operations-Management/](Production-and-Operations-Management/)<br><sub>Production and Operations Management</sub> | [MIS-Quarterly/](MIS-Quarterly/)<br><sub>MIS Quarterly</sub> |
| [Information-Systems-Research/](Information-Systems-Research/)<br><sub>Information Systems Research</sub> | [Journal-of-Management-Information-Systems/](Journal-of-Management-Information-Systems/)<br><sub>Journal of Management Information Systems</sub> | [Journal-of-the-Association-for-Information-Systems/](Journal-of-the-Association-for-Information-Systems/)<br><sub>Journal of the Association for Information Systems</sub> | [INFORMS-Journal-on-Computing/](INFORMS-Journal-on-Computing/)<br><sub>INFORMS Journal on Computing</sub> |

### 独立深度包入口 · 1 个目录

|  |
|---|
| [Xitong-Gongcheng-Xuebao/](Xitong-Gongcheng-Xuebao/)<br><sub>《系统工程学报》</sub> |

<!-- ROOT-JOURNAL-FOLDERS:END -->

</details>

---

## 🎯 为什么要"按期刊"做 Skills？

不同顶刊对手稿的约束**显著不同**：

- **AER** 退稿点常在识别策略（TWFE、弱 IV、naive RDD）
- **《管理世界》** 退稿点常在缺中国制度背景
- **《经济研究》** 退稿点常在缺经典理论文献

一套"经济学写作"Skill 不可能同时编码这些差异。本索引下的每个 pack 都是按期刊定制的。

---

## 🔬 一个深度包里有什么？

以最完整的 **《经济研究》深度包**（18 个 skill）为例：一个深度包就是把一篇实证论文从选题到回复审稿的**完整生命周期**，拆成可被 agent 逐环节调用的工序。每个 skill 只负责一个环节，但都编码了**这一本期刊**的具体红线，而不是泛泛的"学术写作"。

| 阶段 | Skills | 它替你把关什么 |
|------|--------|----------------|
| **① 选题与定位** | `er-topic-selection` · `er-literature-review` · `er-theory-hypotheses` | 理论贡献是否够格、文献站位、假设链条 |
| **② 实证设计** | `er-identification` · `er-data-sample` · `er-mechanism` · `er-heterogeneity` · `er-robustness` | 识别策略、数据口径、机制与异质性、稳健性 |
| **③ 写作成稿** | `er-introduction` · `er-abstract` · `er-tables-figures` · `er-style` · `er-policy-implication` | 引言叙事、中文提要规范、表图格式、政策含义 |
| **④ 投稿与修改** | `er-reviewer-lens` · `er-reproducibility` · `er-submission` · `er-rebuttal` | 审稿人视角自检、复制包、投稿前 preflight、逐条回复 |
| **⑤ 编排** | `er-workflow` | 贯穿全程，决定下一步该调用哪个 skill |

> **深度包 vs 广度合集：** 一个**广度合集**里的期刊只有 1 个"选刊定位 + 写作风格"轻量 skill —— 适合**选刊阶段**横向比较；目标定下来后，再装对应**深度包**走完整 18 步流程。不同期刊的深度包阶段数略有差异（约 11–18 步）。

---

## 📚 Skill Pack 一览

> **收录范围。** 本索引聚焦**经管社科中英文顶刊**、**人文与广义社科顶刊**（社会学 / 人类学 / 法学 / 地理学 / 政治学 / 心理学 / 人口学 / 传播 / 历史 / 艺术 / 哲学 / 文学 / 宗教）、**自然科学 / 临床 / 物理 / 环境 / 农业英文顶刊**、**工程技术英文顶刊**，以及 **AI 优先的计算机科学顶会**。每个重点期刊都是一个**深度包**（单刊全流程，约 12 步）；九个**广度合集**则为每个 venue 提供一个“选刊/选会定位 + 写作风格”技能——[Computer-Science-Conference-Skills](Computer-Science-Conference-Skills/) 覆盖 155 个 CS 会议 + router，[Chinese-SocialScience-Journal-Skills](Chinese-SocialScience-Journal-Skills/) 覆盖 103 个中文社科期刊 profile，[English-SocialScience-Journal-Skills](English-SocialScience-Journal-Skills/) 覆盖 100 本英文主流经管/商科期刊，[English-NaturalScience-Journal-Skills](English-NaturalScience-Journal-Skills/) 覆盖 154 本英文主流自然科学/临床/物理/形式科学期刊，[Engineering-Technology-Journal-Skills](Engineering-Technology-Journal-Skills/) 覆盖 40 本英文工程技术旗舰期刊，[Agriculture-Environment-Journal-Skills](Agriculture-Environment-Journal-Skills/) 覆盖 30 本英文农业·环境·地球科学旗舰期刊，[Clinical-Medicine-Journal-Skills](Clinical-Medicine-Journal-Skills/) 覆盖 30 本英文临床专科旗舰期刊，[English-Humanities-Journal-Skills](English-Humanities-Journal-Skills/) 覆盖 36 本英文人文旗舰期刊，[Chinese-Sport-Science-Journal-Skills](Chinese-Sport-Science-Journal-Skills/) 覆盖 12 本中文体育学旗舰期刊。重点中文期刊、英文侧的 AER、以及 5 本自然科学旗舰（Science、Cell、PNAS、NEJM、The Lancet），有意同时以两种形态收录。自然科学另以**自有深度包**形态提供，与收录的第三方 Nature 包并列。

### 计算机科学 · AI 优先会议广度合集

| 合集 | Pack | 覆盖 | 技能数 |
|------|------|------|-------:|
| **155 个 CS/AI 会议 profile** | [Computer-Science-Conference-Skills/](Computer-Science-Conference-Skills/) | 155 个会议 skill + `cs-ai-conference-workflow` 路由 | 156 |

### 计算机科学 · AI 优先会议深度包

| 会议 | Pack | 覆盖 | 技能数 |
|------|------|------|-------:|
| **NeurIPS** Conference on Neural Information Processing Systems | [NeurIPS-Skills/](NeurIPS-Skills/) | 主会投稿、OpenReview 作者回复、camera-ready、artifact、可复现性、补充材料、审稿流程、写作风格、相关工作、实验、workflow 与选题定位 | 12 |
| **ICML** International Conference on Machine Learning | [ICML-Skills/](ICML-Skills/) | 主会投稿、OpenReview rebuttal、PMLR camera-ready、artifact、可复现性、补充材料、审稿流程、写作风格、相关工作、实验、workflow 与选题定位 | 12 |
| **ICLR** International Conference on Learning Representations | [ICLR-Skills/](ICLR-Skills/) | OpenReview 投稿、作者讨论、camera-ready、artifact、可复现性、补充材料、审稿流程、写作风格、相关工作、实验、workflow 与选题定位 | 12 |
| **AAAI** AAAI Conference on Artificial Intelligence | [AAAI-Skills/](AAAI-Skills/) | 主技术轨投稿、两阶段审稿、rebuttal、AI-assisted review 处理、camera-ready、artifact、可复现性、补充材料、写作风格、实验、workflow 与选题定位 | 12 |
| **IJCAI** International Joint Conference on Artificial Intelligence | [IJCAI-Skills/](IJCAI-Skills/) | Chairing Tool 投稿、两阶段审稿、1 页 author response、camera-ready、artifact、可复现性、补充材料、相关工作、实验、workflow 与选题定位 | 12 |
| **AISTATS** International Conference on Artificial Intelligence and Statistics | [AISTATS-Skills/](AISTATS-Skills/) | OpenReview 投稿、text-only author-reviewer discussion、PMLR camera-ready、artifact、可复现性 checklist、补充材料、统计写作、实验、workflow 与选题定位 | 12 |
| **UAI** Conference on Uncertainty in Artificial Intelligence | [UAI-Skills/](UAI-Skills/) | AUAI 主会 OpenReview 投稿、作者回复、PMLR camera-ready、artifact、可复现性、补充材料、概率建模写作、实验、workflow 与选题定位 | 12 |
| **COLT** Conference on Learning Theory | [COLT-Skills/](COLT-Skills/) | 学习理论投稿、证明组织与附录、作者回复、PMLR camera-ready、理论型可复现性与代码规范、审稿流程、写作风格、相关工作、workflow 与选题定位 | 12 |
| **MLSys** Conference on Machine Learning and Systems | [MLSys-Skills/](MLSys-Skills/) | Research/Industrial 双轨投稿、artifact evaluation 徽章、性能测量方法学、可复现性、补充材料、审稿流程、系统写作、实验、workflow 与选题定位 | 12 |
| **KDD** ACM SIGKDD Conference on Knowledge Discovery and Data Mining | [KDD-Skills/](KDD-Skills/) | Research/ADS 双轨与双投稿周期、sigconf 与 ACM TAPS、rebuttal 与 Resubmit、部署证据、可复现性、补充材料、实验、workflow 与选题定位 | 12 |
| **The Web Conference** ACM Web Conference (WWW) | [The-Web-Conference-Skills/](The-Web-Conference-Skills/) | 十研究轨选择、EasyChair 投稿、摘要期作者名单冻结、单 PDF 12 页页数算术、7 篇投稿上限、rebuttal、camera-ready、可复现性、实验、workflow 与选题定位 | 12 |
| **WSDM** ACM International Conference on Web Search and Data Mining | [WSDM-Skills/](WSDM-Skills/) | EasyChair 投稿、含附录页数预算、ethical-considerations 必备节、无 rebuttal 场景下的防桌拒、匿名化、审稿流程、写作风格、实验、workflow 与选题定位 | 12 |
| **SIGIR** ACM SIGIR Conference on Research and Development in Information Retrieval | [SIGIR-Skills/](SIGIR-Skills/) | full/short 双格式页数预算（附录计内）、per-track OpenReview、PC 提名义务、IR 评测严谨性（测试集/显著性）、ACM TAPS、可复现性、workflow 与选题定位 | 12 |
| **CVPR** IEEE/CVF Conference on Computer Vision and Pattern Recognition | [CVPR-Skills/](CVPR-Skills/) | 摘要注册与 OpenReview profile 义务、8 页含图表限制、Compute Reporting Form、reviewer 义务、超大规模评审、补充材料、CVF 开放获取 camera-ready、workflow 与选题定位 | 12 |
| **ICCV** IEEE/CVF International Conference on Computer Vision | [ICCV-Skills/](ICCV-Skills/) | 双年届会节奏与 CVPR/ECCV 三角改投策略、OpenReview 注册、审稿流程、rebuttal、补充材料、可复现性、CVF 开放获取 camera-ready、实验、workflow 与选题定位 | 12 |
| **ACL** Annual Meeting of the Association for Computational Linguistics | [ACL-Skills/](ACL-Skills/) | ACL Rolling Review 周期与 commitment 两段制、long/short 页数规则、Responsible NLP checklist、Findings 层级、meta-review 应对、ACL Anthology camera-ready、workflow 与选题定位 | 12 |
| **EMNLP** Conference on Empirical Methods in Natural Language Processing | [EMNLP-Skills/](EMNLP-Skills/) | ARR 投稿与 EMNLP commitment、实证基准与误差分析文化、long/short 格式、Findings 层级、伦理评审、demo/industry 轨、可复现性、实验、workflow 与选题定位 | 12 |
| **ICRA** IEEE International Conference on Robotics and Automation | [ICRA-Skills/](ICRA-Skills/) | PaperPlaza 投稿、6+2 页规则、RA-L 与直投双通道决策、视频附件规范、真机实验预期、单盲评审、IEEE Xplore camera-ready、实验、workflow 与选题定位 | 12 |
| **CHI** ACM CHI Conference on Human Factors in Computing Systems | [CHI-Skills/](CHI-Skills/) | PCS 投稿、subcommittee 选择策略、贡献类型多样性、字数规范（无固定页限）、1AC/2AC 评审与 rebuttal、无障碍 camera-ready、视频 figure、workflow 与选题定位 | 12 |
| **SOSP** ACM Symposium on Operating Systems Principles | [SOSP-Skills/](SOSP-Skills/) | HotCRP 投稿、12 页正文规则、双盲与冲突申报、作者回应、sysartifacts 徽章、SIGOPS Hall of Fame 传承、SOSP/OSDI 双年会改投日历、workflow 与选题定位 | 12 |
| **OSDI** USENIX Symposium on Operating Systems Design and Implementation | [OSDI-Skills/](OSDI-Skills/) | USENIX 开放获取、HotCRP 投稿、12 页无附录规则、artifact 徽章（Available/Functional/Reproduced）、回应流程、系统实验方法学、workflow 与选题定位 | 12 |
| **IEEE S&P** IEEE Symposium on Security and Privacy | [IEEE-SP-Skills/](IEEE-SP-Skills/) | 多 cycle 投稿与 Revise 大修路径、compsoc 13+5 页格式、ORCID 强制匹配、Research Ethics Committee 与负责任披露、SoK 论文类型、artifact 徽章、workflow 与选题定位 | 12 |
| **ACM CCS** ACM Conference on Computer and Communications Security | [ACM-CCS-Skills/](ACM-CCS-Skills/) | 双 cycle HotCRP 投稿、sigconf 12 页正文、ethics considerations 附录、minor revision 机制、ACM artifact 徽章梯、四大安全会改投日历、workflow 与选题定位 | 12 |
| **ICSE** IEEE/ACM International Conference on Software Engineering | [ICSE-Skills/](ICSE-Skills/) | 双 cycle research track、10+2 页 IEEE 格式、双匿名与开放科学政策、threats-to-validity 文化、NIER/SEIP/Demo 改投、artifact 徽章、workflow 与选题定位 | 12 |
| **NAACL** Nations of the Americas Chapter of the ACL | [NAACL-Skills/](NAACL-Skills/) | ARR 投稿与 commitment、2024 更名与美洲身份、隔年办会现实（2026 停办）、Findings 层级、Responsible NLP checklist、主题轨、workflow 与选题定位 | 12 |
| **ECCV** European Conference on Computer Vision | [ECCV-Skills/](ECCV-Skills/) | 偶数年节奏与 CVPR/ICCV 改投三角、LNCS 单栏 14 页含图表、一页 rebuttal、Springer + ECVA 开放获取（非 CVF）、审稿义务执法、workflow 与选题定位 | 12 |
| **PLDI** ACM SIGPLAN Conference on Programming Language Design and Implementation | [PLDI-Skills/](PLDI-Skills/) | PACMPL 期刊化出版、HotCRP 双盲、20 页 acmsmall、SIGPLAN 实证评测指南、Zenodo artifact 徽章、SIGPLAN 家族改投、workflow 与选题定位 | 12 |
| **SIGMOD** ACM SIGMOD International Conference on Management of Data | [SIGMOD-Skills/](SIGMOD-Skills/) | PACMMOD 多轮投稿与修订结果、ARI 可复现性徽章、双盲跨轮匿名、industrial 轨、VLDB/PVLDB 改投抉择、workflow 与选题定位 | 12 |
| **STOC** ACM Symposium on Theory of Computing | [STOC-Skills/](STOC-Skills/) | SIGACT 旗舰理论会、arXiv 全文版文化、证明组织与可重derive性、STOC/FOCS 改投日历、TheoryFest、workflow 与选题定位 | 12 |
| **NSDI** USENIX Symposium on Networked Systems Design and Implementation | [NSDI-Skills/](NSDI-Skills/) | 一年双截止日历、网络系统边界（对 OSDI/SOSP）、USENIX 开放获取、sysartifacts 徽章、部署证据文化、workflow 与选题定位 | 12 |
| **USENIX Security** USENIX Security Symposium | [USENIX-Security-Skills/](USENIX-Security-Skills/) | 双 cycle 与 Shepherd Approval 机制（'26 取消 Major Revision）、13 页 + 伦理与开放科学必备附录、两阶段 artifact 评审、四大安全会改投、workflow 与选题定位 | 12 |
| **NDSS** Network and Distributed System Security Symposium | [NDSS-Skills/](NDSS-Skills/) | 双周期两轮评审含 early reject、Minor/Major Revision、Ethics Review Board、Internet Society 免费开放获取、secartifacts 徽章、workflow 与选题定位 | 12 |
| **FOCS** IEEE Symposium on Foundations of Computer Science | [FOCS-Skills/](FOCS-Skills/) | IEEE TCMF 理论旗舰、STOC/FOCS 春秋双拍改投、arXiv 全文版文化、证明组织、Machtey 奖谱系、workflow 与选题定位 | 12 |
| **SODA** ACM-SIAM Symposium on Discrete Algorithms | [SODA-Skills/](SODA-Skills/) | ACM-SIAM 联办与一月会期、理论三角日历、SOSA/ALENEX/ANALCO 卫星会路由、SIAM 格式规范、workflow 与选题定位 | 12 |
| **POPL** ACM SIGPLAN Symposium on Principles of Programming Languages | [POPL-Skills/](POPL-Skills/) | PACMPL 出版、25 页正文上限、2023 起全双盲、条件录用与强制修订、机械化证明 artifact 文化（Coq/Lean 无 admit）、workflow 与选题定位 | 12 |
| **OOPSLA** ACM SIGPLAN OOPSLA (SPLASH) | [OOPSLA-Skills/](OOPSLA-Skills/) | PACMPL 两轮投稿制、四种评审结果与跨轮 Major Revision、23/25 页 acmsmall、Data-Availability 声明、SPLASH 伞形结构、workflow 与选题定位 | 12 |
| **VLDB** International Conference on Very Large Data Bases | [VLDB-Skills/](VLDB-Skills/) | PVLDB 每月滚动投稿与修订窗口、选月策略、可复现性徽章、scalable data science 等轨制、SIGMOD/PVLDB 改投抉择、workflow 与选题定位 | 12 |
| **CIKM** ACM International Conference on Information and Knowledge Management | [CIKM-Skills/](CIKM-Skills/) | IR+DM+KM 三社区定位、full/short/resource 轨、对 SIGIR/WSDM/KDD 的秋季改投角色、知识图谱与企业场景、workflow 与选题定位 | 12 |
| **EuroSys** European Conference on Computer Systems | [EuroSys-Skills/](EuroSys-Skills/) | 欧洲 SIGOPS 旗舰、双截止日历、系统会改投矩阵、sysartifacts 徽章、HotCRP 双盲、workflow 与选题定位 | 12 |
| **ASPLOS** ACM ASPLOS | [ASPLOS-Skills/](ASPLOS-Skills/) | 体系结构+PL+OS 交叉定位、多截止周期与修订机制、硬件评测方法学（模拟器/真机/FPGA）、ACM artifact 徽章、workflow 与选题定位 | 12 |
| **UIST** ACM Symposium on User Interface Software and Technology | [UIST-Skills/](UIST-Skills/) | 界面系统贡献门槛（技术/硬件/工具包）、PCS 投稿、视频 figure 演示文化、CHI vs UIST 路由、单轨社区、workflow 与选题定位 | 12 |
| **CSCW** ACM CSCW / PACMHCI | [CSCW-Skills/](CSCW-Skills/) | PACMHCI 期刊机制与 2027 起滚动投稿转型（双机制并教）、R&R 文化、质性+量化方法多元、敏感社区数据匿名化、workflow 与选题定位 | 12 |
| **ISCA** ACM/IEEE International Symposium on Computer Architecture | [ISCA-Skills/](ISCA-Skills/) | 体系结构旗舰六月档、rebuttal 与修订机制、模拟方法学严谨性（gem5/负载选择）、artifact 评审、ISCA/MICRO/ASPLOS/HPCA 改投日历、workflow 与选题定位 | 12 |
| **MICRO** IEEE/ACM International Symposium on Microarchitecture | [MICRO-Skills/](MICRO-Skills/) | 微体系结构十月档、双盲与 rebuttal、流水线级模拟与功耗建模证据、Test-of-Time 传承、workflow 与选题定位 | 12 |
| **RSS** Robotics: Science and Systems | [RSS-Skills/](RSS-Skills/) | 单轨精选与科学主张门槛、roboticsproceedings 免费开放获取、ICRA/IROS/RSS/CoRL 改投日历、真机证据、workflow 与选题定位 | 12 |
| **CoRL** Conference on Robot Learning | [CoRL-Skills/](CoRL-Skills/) | 机器人学习交叉定位（对 ICRA/RSS/NeurIPS/ICLR 的路由）、OpenReview rebuttal、PMLR、sim-to-real 与评测集统计严谨性、workflow 与选题定位 | 12 |
| **INTERSPEECH** Annual Conference of ISCA | [INTERSPEECH-Skills/](INTERSPEECH-Skills/) | 语音旗舰 4 页+引文格式、ISCA 档案开放获取、WER/MOS 评测与显著性检验、语料许可卫生、workflow 与选题定位 | 12 |
| **COLM** Conference on Language Modeling | [COLM-Skills/](COLM-Skills/) | 2024 新创 LM 专会定位（对 ACL/EMNLP/ICLR/NeurIPS 的路由）、OpenReview rebuttal、评测污染与算力披露、API 模型可复现性告诫、workflow 与选题定位 | 12 |
| **HPCA** IEEE International Symposium on High-Performance Computer Architecture | [HPCA-Skills/](HPCA-Skills/) | 冬季开会/七月截稿档期、IEEE-CS TCCA 主办与 IEEE reproducibility badging（非 ACM）、11 页正文+全作者引文、单一 rebuttal/revision 窗口、ISCA/MICRO/ASPLOS/HPCA 改投、workflow 与选题定位 | 12 |
| **IROS** IEEE/RSJ International Conference on Intelligent Robots and Systems | [IROS-Skills/](IROS-Skills/) | 秋季 IEEE/RSJ 大会、PaperPlaza 投稿、6+2 页含引文、视频 60s/10MB、2026 转双匿名、ICRA/IROS/RSS/CoRL 改投日历、workflow 与选题定位 | 12 |
| **ICDE** IEEE International Conference on Data Engineering | [ICDE-Skills/](ICDE-Skills/) | 两轮投稿与修订机制、CMT、IEEE 12 页格式、SIGMOD/VLDB/ICDE 三角路由、TKDE 关系、10 年影响力奖谱系、workflow 与选题定位 | 12 |
| **ICDM** IEEE International Conference on Data Mining | [ICDM-Skills/](ICDM-Skills/) | IEEE 数据挖掘旗舰（对 KDD/CIKM/WSDM/SDM 路由）、严格匿名、无 rebuttal 传统、录用时 regular/short 降级机制、10 年最高影响力奖谱系、workflow 与选题定位 | 12 |
| **RecSys** ACM Conference on Recommender Systems | [RecSys-Skills/](RecSys-Skills/) | 单一推荐社区路由、专设 Reproducibility track、offline/online 与 off-policy 评测、Industry 密度、ACM 双栏 8 页、2026 取消 LBR 新增 R&P Notes、workflow 与选题定位 | 12 |
| **MobiCom** ACM International Conference on Mobile Computing and Networking | [MobiCom-Skills/](MobiCom-Skills/) | SIGMOBILE 旗舰（对 MobiSys/SenSys/NSDI 路由）、一年双截止与修订、真机测试床与 RF/能耗测量严谨性、artifact 徽章、workflow 与选题定位 | 12 |
| **ACM MM** ACM International Conference on Multimedia | [ACM-MM-Skills/](ACM-MM-Skills/) | SIGMM 旗舰与多媒体 vs 纯 CV 边界（对 CVPR/ICCV 路由）、主题域投稿结构、sigconf 格式与 rebuttal、Brave New Ideas/Grand Challenges 轨、workflow 与选题定位 | 12 |
| **ICASSP** IEEE International Conference on Acoustics, Speech and Signal Processing | [ICASSP-Skills/](ICASSP-Skills/) | IEEE SPS 全信号处理旗舰（对 INTERSPEECH 路由）、4+1 页格式、单盲无 rebuttal 传统、CMT、九月档期、SPL/TASLP 期刊延续、workflow 与选题定位 | 12 |
| **SIGCOMM** ACM SIGCOMM Conference | [SIGCOMM-Skills/](SIGCOMM-Skills/) | 单一年度截稿、research/experience 双轨、early-reject + rebuttal + shepherd 主持的 one-shot revision、TAPS 出版、ACM artifact 徽章、SIGCOMM/NSDI/MobiCom 路由、workflow 与选题定位 | 12 |
| **EACL** European Chapter of the ACL | [EACL-Skills/](EACL-Skills/) | *ACL 家族欧洲分会、ARR 单周期与 commitment、long/short + Findings、Responsible NLP checklist、区域分会轮换路由（对 ACL/EMNLP/NAACL）、workflow 与选题定位 | 12 |
| **AAMAS** Autonomous Agents and Multiagent Systems | [AAMAS-Skills/](AAMAS-Skills/) | IFAAMAS 多智能体旗舰、OpenReview 双盲、Main/AAAI-track/JAAMAS-track/Blue Sky 多轨、8 页 + 引文不限、JAAMAS 期刊关系、workflow 与选题定位 | 12 |
| **WACV** IEEE/CVF Winter Conference on Applications of Computer Vision | [WACV-Skills/](WACV-Skills/) | 双轮 Revise-and-Resubmit、Applications/Algorithms 双轨、CVF 开放获取 + IEEE Xplore、CVPR/ICCV/ECCV/WACV 冬季路由、8 页、workflow 与选题定位 | 12 |
| **MobiSys** ACM Conference on Mobile Systems, Applications, and Services | [MobiSys-Skills/](MobiSys-Skills/) | SIGMOBILE 移动系统与应用旗舰、on-device 评测严谨性（能耗/延迟/部署）、artifact 徽章、对 MobiCom/SenSys/NSDI 路由、workflow 与选题定位 | 12 |
| **SenSys** ACM Conference on Embedded Networked Sensor Systems | [SenSys-Skills/](SenSys-Skills/) | SIGMOBILE 传感/嵌入式/IoT 旗舰、真实部署与低功耗测量严谨性、强 artifact 文化、对 MobiCom/MobiSys/IPSN 路由、workflow 与选题定位 | 12 |
| **ISSTA** ACM SIGSOFT International Symposium on Software Testing and Analysis | [ISSTA-Skills/](ISSTA-Skills/) | 软件测试与分析旗舰、18 页规则、Major-Revision 双阶段、ACM 徽章 + Zenodo 文化、Defects4J 类基准严谨性、对 ICSE/FSE/ASE 路由、workflow 与选题定位 | 12 |
| **ESEC/FSE** ACM Conference on the Foundations of Software Engineering | [FSE-Skills/](FSE-Skills/) | SIGSOFT 基础 SE 旗舰、PACMSE 期刊化多周期、双盲 + 开放科学、threats-to-validity 文化（独立于 ICSE）、对 ICSE/ASE/ISSTA 路由、workflow 与选题定位 | 12 |
| **ASE** IEEE/ACM International Conference on Automated Software Engineering | [ASE-Skills/](ASE-Skills/) | 自动化软件工程旗舰、IEEE/ACM 双主办双论文集、acmart 10+2、双盲 + early-rejection、Available/Reusable 徽章、"自动化即贡献"选题、对 ICSE/FSE/ISSTA 路由、workflow 与选题定位 | 12 |
| **ICSME** IEEE International Conference on Software Maintenance and Evolution | [ICSME-Skills/](ICSME-Skills/) | 软件维护与演化旗舰、IEEE 单轮 early-decision、IEEEtran 10+2、Journal-First/Registered-Reports/RENE 轨、mining-software-repositories 证据文化、ROSE 研究对象徽章、对 ICSE/FSE/ASE 路由、workflow 与选题定位 | 12 |
| **PODS** ACM Symposium on Principles of Database Systems | [PODS-Skills/](PODS-Skills/) | 数据库理论旗舰、与 SIGMOD 同址、多投稿周期、EasyChair 轻量双盲、acmsmall 15 页 + 随文证明附录、以证明附录/arXiv 完整版替代 artifact、带 shepherd 的 revision、对 SIGMOD/VLDB/ICDE 路由、workflow 与选题定位 | 12 |
| **CoNEXT** ACM Conference on emerging Networking EXperiments and Technologies | [CoNEXT-Skills/](CoNEXT-Skills/) | 网络实验与技术旗舰、每年两个投稿周期汇入一个年度程序、PACMNET 期刊化、one-shot major revision + shepherd、复现委员会徽章、对 SIGCOMM/NSDI/IMC 路由、workflow 与选题定位 | 12 |
| **IMC** ACM Internet Measurement Conference | [IMC-Skills/](IMC-Skills/) | 互联网测量旗舰、观测点代表性与数据集发布、强制 Ethics 关卡与 IRB/责任披露、双截止日 One-Shot-Revision、Replicability Track、社区贡献奖、对 SIGCOMM/NSDI/CoNEXT 路由、workflow 与选题定位 | 12 |
| **IPSN** ACM/IEEE Conference on Information Processing in Sensor Networks | [IPSN-Skills/](IPSN-Skills/) | 传感网信息处理旗舰、IP/SPOTS 双轨、CPS-IoT Week 同址、ACM 主模板 12 页、硬件 artifact 复现、TinyML/压缩感知/定位、已并入新 SenSys 的投稿导流、对 SenSys/MobiSys/MobiCom 路由、workflow 与选题定位 | 12 |
| **VIS** IEEE Visualization Conference | [VIS-Skills/](VIS-Skills/) | 数据可视化旗舰、论文以 IEEE TVCG 期刊集成发表、两轮含 conditional-accept、PCS/VGTC 9+2、六大领域模型、Graphics Replicability Stamp、任务-编码论证评估文化、workflow 与选题定位 | 12 |
| **ECAI** European Conference on Artificial Intelligence | [ECAI-Skills/](ECAI-Skills/) | 欧洲通用 AI 旗舰（EurAI）、双身份格式（独立版 IOS Press FAIA `ecai.cls` 7+1 + PAIS vs 合办 IJCAI-ECAI 2026 `ijcai.sty` 7+2）、abstract→full 两截止、summary-reject + 单轮 rebuttal、无 artifact 徽章轨、对 AAMAS/KDD/UAI 路由、workflow 与选题定位 | 12 |
| **ATC** USENIX / ACM SIGOPS Annual Technical Conference | [ATC-Skills/](ATC-Skills/) | 广义实用系统旗舰、2026 年 USENIX→ACM SIGOPS 转型、两轮扩展摘要门、部署系统/经验论文通道、shepherding 条件录用、USENIX 血统 artifact 徽章、对 OSDI/NSDI/EuroSys/SOSP 路由、workflow 与选题定位 | 12 |
| **FAST** USENIX Conference on File and Storage Technologies | [FAST-Skills/](FAST-Skills/) | 存储专属旗舰、真机测量与写放大/尾延迟/耐久/崩溃一致性证据、两截止日 + one-shot revision、USENIX 三徽章、SNIA/YCSB trace 文化、对 OSDI/ATC/EuroSys 路由、workflow 与选题定位 | 12 |
| **PPoPP** ACM SIGPLAN Symposium on Principles and Practice of Parallel Programming | [PPoPP-Skills/](PPoPP-Skills/) | 并行编程旗舰、"并行是否为要点"选题、并发正确性 + 可扩展性双证据门、acmart sigplan 双栏 10 页、double-blind + rebuttal、与 CGO 共享徽章政策、对 PLDI/ASPLOS/POPL 路由、workflow 与选题定位 | 12 |
| **CAV** International Conference on Computer Aided Verification | [CAV-Skills/](CAV-Skills/) | 形式化验证旗舰、Springer LNCS 开放获取、Regular/Tool/Application/Industrial 多轨与部分双盲、两阶段 early-reject 评审、AEC 三徽章、SV-COMP/SMT-COMP 基准与证明证书文化、对 POPL/PLDI 路由、workflow 与选题定位 | 12 |
| **ICALP** EATCS International Colloquium on Automata, Languages, and Programming | [ICALP-Skills/](ICALP-Skills/) | 欧洲理论旗舰、Track A/B 双委员会、单一二月截止、LIPIcs 开放获取 15 页 + full version、轻量双盲、无 artifact 而以证明严谨/可验证证书替代、对 STOC/FOCS/SODA 路由、workflow 与选题定位 | 12 |
| **PODC** ACM Symposium on Principles of Distributed Computing | [PODC-Skills/](PODC-Skills/) | 分布式计算理论旗舰、与 SPAA 同址、10 页 merits + Brief Announcements、acmart 轻量双盲、消息传递/共享内存 + 失败模型证明文化（无 artifact）、与 PODS 命名区分、对 STOC/SODA/DISC 路由、workflow 与选题定位 | 12 |
| **SIGMETRICS** ACM SIGMETRICS Conference (Measurement & Modeling of Systems) | [SIGMETRICS-Skills/](SIGMETRICS-Skills/) | 系统性能评测旗舰、POMACS 三滚动周期期刊模型、one-shot revision + 强制 shepherding、性能上界证明 + 测量验证双文化、acmsmall 20 页、对 IMC/SIGCOMM/NSDI 路由、workflow 与选题定位 | 12 |
| **PerCom** IEEE International Conference on Pervasive Computing and Communications | [PerCom-Skills/](PerCom-Skills/) | 以人为中心普适计算旗舰、IEEEtran 9+1、early-rejection 关卡的单轮 rebuttal、leave-one-subject-out/F1/人体被试伦理证据、Mark Weiser 最佳论文、与 UbiComp/IMWUT 对比、对 MobiSys/SenSys/IPSN 路由、workflow 与选题定位 | 12 |
| **SIGGRAPH** ACM SIGGRAPH (Technical Papers) | [SIGGRAPH-Skills/](SIGGRAPH-Skills/) | 计算机图形学旗舰、以 ACM TOG 期刊整合发表、Journal/Conference 单轮同评、每年两周期、≤1000 词纯文本 rebuttal + 条件录用第二阶段、以结果视频为首要证据、GRSI/CRCG replicability stamp、workflow 与选题定位 | 12 |
| **INFOCOM** IEEE International Conference on Computer Communications | [INFOCOM-Skills/](INFOCOM-Skills/) | IEEE 大型网络旗舰、EDAS 双盲 + 自动审稿分配、early-reject、传统无 rebuttal（防御式写作）、IEEEtran 双栏 10 页、每作者 5 篇上限、分析/优化传统（调度/排队/AoI/博弈）、对 SIGCOMM/NSDI/CoNEXT 路由、workflow 与选题定位 | 12 |
| **ITCS** Innovations in Theoretical Computer Science | [ITCS-Skills/](ITCS-Skills/) | 理论"概念创新"旗舰、"是否值得提出的新问题"选题、LIPIcs 开放获取、单一九月截止、轻量双盲、无 rebuttal/无 artifact 而以证明严谨 + 概念贡献替代、Graduating Bits 文化、对 STOC/FOCS/SODA/ICALP 路由、workflow 与选题定位 | 12 |
| **HRI** ACM/IEEE International Conference on Human-Robot Interaction | [HRI-Skills/](HRI-Skills/) | 人机交互-机器人交叉旗舰、强制具身机器人人体被试研究、五贡献类型 track、IRB 伦理 + Wizard-of-Oz、被试间/内设计 + effect size + 质性严谨、两阶段双盲 + rebuttal、video figure 一等公民、对 CHI/ICRA/IROS/CoRL 路由、workflow 与选题定位 | 12 |
| **SoCC** ACM Symposium on Cloud Computing | [SoCC-Skills/](SoCC-Skills/) | 云计算系统旗舰、SIGMOD+SIGOPS 联合主办、系统与数据交叉、每年两轮评审（无跨轮重投）、acmart 双盲 + 每轮 rebuttal、尾延迟与成本一等公民、对 OSDI/NSDI/EuroSys/ATC 路由、workflow 与选题定位 | 12 |
| **DAC** Design Automation Conference | [DAC-Skills/](DAC-Skills/) | EDA/芯片设计旗舰、QoR/PPA on ISPD/EPFL 等基准、Research vs Engineering 双赛道抉择、单轮 TPC 无 rebuttal、无制品徽章、6+1 页 ACM 双栏、ML-for-EDA/硬件安全、对 ISCA/MICRO/HPCA 路由、workflow 与选题定位 | 12 |
| **EDBT** International Conference on Extending Database Technology | [EDBT-Skills/](EDBT-Skills/) | 欧洲数据库系统旗舰、OpenProceedings 开放获取（CC-BY-NC-ND 无 APC）、三轮滚动投稿 + cycle 内 revise-and-resubmit、与 ICDT 理论同址、Experiments-&-Analysis 论文与可复现、对 SIGMOD/VLDB/ICDE/PODS 路由、workflow 与选题定位 | 12 |
| **TACAS** International Conference on Tools and Algorithms for the Construction and Analysis of Systems | [TACAS-Skills/](TACAS-Skills/) | ETAPS 验证工具与算法旗舰、四类论文（研究/工具/工具演示/案例研究）分类分页、按类别盲审、与 PC 并行的强制 artifact 评审（门控工具论文）、Springer LNCS 金色开放、承办 SV-COMP、与 CAV 明确区分、对 POPL/PLDI 路由、workflow 与选题定位 | 12 |
| **FAccT** ACM Conference on Fairness, Accountability, and Transparency | [FAccT-Skills/](FAccT-Skills/) | 跨学科负责任 AI 旗舰、公平/问责/透明性作为一等贡献、CS+法学+社科混合评审组、2026 三首创（OpenReview + Accept/Revise/Reject + 生成式 AI 使用声明）、Positionality/尾注匿名、datasheet/model-card 文档文化、对 NeurIPS/ICML/CHI 路由、workflow 与选题定位 | 12 |
| **ICDT** International Conference on Database Theory | [ICDT-Skills/](ICDT-Skills/) | 欧洲数据库理论旗舰、与 EDBT 同址、LIPIcs 开放获取（区别于 PODS 的 ACM PACMMOD）、每年两轮（第一轮含 revision）、自 2024 起匿名评审、完整证明/arXiv 完整版文化、对 PODS/SIGMOD/VLDB 路由、workflow 与选题定位 | 12 |

这个合集把 AI 会议放在最前面：NeurIPS、ICML、ICLR、AAAI、IJCAI、AISTATS、UAI、COLT、MLSys、KDD、CVPR、ACL、EMNLP、SIGIR、ICRA、CHI、SOSP、IEEE S&P、ICSE、PLDI、SIGMOD、STOC，以及 130+ 个其它 CS 会议。每个 profile 都是“会议 fit + 当年投稿要求核验清单”；deadline、页数、模板、AI 使用政策、artifact 规则、rebuttal 格式、camera-ready 要求等易变事实，必须以当前官方 CFP / author kit 为准。

### 计算机科学 · 中文期刊深度包

面向 CCF 推荐中文科技期刊的**中文期刊**深度包（区别于上面的英文会议）：中文投审稿流程（初审→外审→复审→主编终审）、GB/T 7714 参考文献、中英文摘要与中图分类号(TP)、专题/专刊、稿酬或版面费等本土规范，均为**期刊而非会议**语义。

| 期刊 | Pack | 覆盖 | 技能数 |
|------|------|------|-------:|
| **《计算机学报》** Chinese Journal of Computers (CJC) | [Chinese-Journal-of-Computers-Skills/](Chinese-Journal-of-Computers-Skills/) | CCF-A 计算机全学科综合旗舰月刊、原创长文传统、三审多轮修回、cjc.ict.ac.cn 网上投稿、GB/T 7714、中图分类号 TP、workflow 与选题定位 | 12 |
| **《软件学报》** Journal of Software (JOS) | [Journal-of-Software-Skills/](Journal-of-Software-Skills/) | CCF-A 软件学科旗舰（软件工程/系统软件/PL/数据库/网络/安全）、ChinaSoft 联动专刊、初审→外审→复审→主编终审、中英文要素 + GB/T 7714、workflow 与选题定位 | 12 |
| **《计算机研究与发展》** Journal of Computer Research and Development (JCRD) | [Journal-of-Computer-Research-and-Development-Skills/](Journal-of-Computer-Research-and-Development-Skills/) | CCF-A 计算机综合、以专题(客座编辑)组稿 + 综述与原创并重、双盲评审、crad.ict.ac.cn、workflow 与选题定位 | 12 |
| **《自动化学报》** Acta Automatica Sinica (AAS) | [Acta-Automatica-Sinica-Skills/](Acta-Automatica-Sinica-Skills/) | 控制/模式识别/机器人/智能系统旗舰、双盲三审、作者承诺前置、中英文双语、稿酬制(非版面费)、aas-cn(ScholarOne)、workflow 与选题定位 | 12 |
| **《中国科学：信息科学》** Scientia Sinica Informationis (SSI) | [Scientia-Sinica-Informationis-Skills/](Scientia-Sinica-Informationis-Skills/) | 国家级大信息学科综合旗舰(计算机+控制+通信+微电子)、评述/论文/快报四栏目、与英文姊妹刊 Science China Information Sciences 择一投稿、LaTeX、workflow 与选题定位 | 12 |
| **《电子学报》** Acta Electronica Sinica (AES) | [Acta-Electronica-Sinica-Skills/](Acta-Electronica-Sinica-Skills/) | 电子信息学科旗舰(电子/信号/电路/电磁场/集成电路)、双盲多级评审、6 个月答复红线、与英文版 Chinese Journal of Electronics 分流、workflow 与选题定位 | 12 |
| **《模式识别与人工智能》** Pattern Recognition and Artificial Intelligence (PR&AI) | [Pattern-Recognition-and-Artificial-Intelligence-Skills/](Pattern-Recognition-and-Artificial-Intelligence-Skills/) | AI 细分专业刊(模式识别/机器学习/CV/NLP/智能系统)、Magtech 投稿、18000–44000 字长文、官方 6 个月审稿口径、workflow 与选题定位 | 12 |
| **《计算机辅助设计与图形学学报》** Journal of Computer-Aided Design & Computer Graphics (JCAD&CG) | [Journal-of-CAD-and-Computer-Graphics-Skills/](Journal-of-CAD-and-Computer-Graphics-Skills/) | CCF-A 图形/几何阵地(图形学/CAD/几何设计/可视化/VR/图像)、几何精度与渲染质量证据、jcad.cn、workflow 与选题定位 | 12 |
| **《通信学报》** Journal on Communications (JOC) | [Journal-on-Communications-Skills/](Journal-on-Communications-Skills/) | 通信学科旗舰(通信理论/无线移动/网络/信息安全与密码/信号处理)、链路级/系统级仿真证据、CBPT 三审、workflow 与选题定位 | 12 |
| **《计算机科学》** Computer Science journal (JSJKX) | [Computer-Science-Journal-Skills/](Computer-Science-Journal-Skills/) | 计算机全学科中文综合刊、栏目/专题活跃、单盲审稿、鼓励长文、jsjkx.com、明确为期刊而非会议、workflow 与选题定位 | 12 |

### 工程与技术 · 中文期刊 —— 深度独立包

| 封面 | 期刊 | Pack | 学科 | 技能数 |
|:----:|------|------|------|-------:|
| — | **《系统工程学报》** Journal of Systems Engineering | [Journal-of-Systems-Engineering-Skills/](Journal-of-Systems-Engineering-Skills/) | 系统工程 | 12 |

### 社会科学 · 中文顶刊 —— 深度独立包

| 封面 | 期刊 | Pack | 学科 | 技能数 |
|:----:|------|------|------|-------:|
| <a href="Economic-Research-Journal-Skills/"><img src="assets/covers/economic-research.png" alt="《经济研究》" width="56"></a> | **《经济研究》** | [Economic-Research-Journal-Skills/](Economic-Research-Journal-Skills/) | 经济学（中国 CSSCI 顶级） | 18 |
| <a href="Journal-of-Management-World-Skills/"><img src="assets/covers/management-world.png" alt="《管理世界》" width="56"></a> | **《管理世界》** | [Journal-of-Management-World-Skills/](Journal-of-Management-World-Skills/) | 管理学 + 应用经济 | 11 |
| <a href="Social-Sciences-in-China-Skills/"><img src="assets/covers/social-sciences-in-china.png" alt="《中国社会科学》" width="56"></a> | **《中国社会科学》** | [Social-Sciences-in-China-Skills/](Social-Sciences-in-China-Skills/) | 综合社科 | 11 |
| <a href="China-Industrial-Economics-Skills/"><img src="assets/covers/china-industrial-economics.png" alt="《中国工业经济》" width="56"></a> | **《中国工业经济》** | [China-Industrial-Economics-Skills/](China-Industrial-Economics-Skills/) | 产业经济 | 13 |
| <a href="Journal-of-Quantitative-and-Technological-Economics-Skills/"><img src="assets/covers/journal-of-quantitative-technological-economics.png" alt="《数量经济技术经济研究》" width="56"></a> | **《数量经济技术经济研究》** | [Journal-of-Quantitative-and-Technological-Economics-Skills/](Journal-of-Quantitative-and-Technological-Economics-Skills/) | 数量经济 | 13 |
| <a href="Accounting-Research-Skills/"><img src="assets/covers/accounting-research.png" alt="《会计研究》" width="56"></a> | **《会计研究》** | [Accounting-Research-Skills/](Accounting-Research-Skills/) | 会计 | 13 |
| <a href="China-Economic-Quarterly-Skills/"><img src="assets/covers/china-economic-quarterly.png" alt="《经济学(季刊)》" width="56"></a> | **《经济学(季刊)》** | [China-Economic-Quarterly-Skills/](China-Economic-Quarterly-Skills/) | 经济学 | 12 |
| <a href="Journal-of-Financial-Research-Skills/"><img src="assets/covers/journal-of-financial-research.png" alt="《金融研究》" width="56"></a> | **《金融研究》** | [Journal-of-Financial-Research-Skills/](Journal-of-Financial-Research-Skills/) | 金融 | 12 |
| <a href="Journal-of-World-Economy-Skills/"><img src="assets/covers/journal-of-world-economy.png" alt="《世界经济》" width="56"></a> | **《世界经济》** | [Journal-of-World-Economy-Skills/](Journal-of-World-Economy-Skills/) | 国际经济 | 12 |
| <a href="Journal-of-Management-Sciences-in-China-Skills/"><img src="assets/covers/journal-of-management-sciences-china.png" alt="《管理科学学报》" width="56"></a> | **《管理科学学报》** | [Journal-of-Management-Sciences-in-China-Skills/](Journal-of-Management-Sciences-in-China-Skills/) | 管理科学 | 12 |
| <a href="Nankai-Business-Review-Skills/"><img src="assets/covers/nankai-business-review.png" alt="《南开管理评论》" width="56"></a> | **《南开管理评论》** | [Nankai-Business-Review-Skills/](Nankai-Business-Review-Skills/) | 管理学 | 12 |
| <a href="Sociological-Studies-Skills/"><img src="assets/covers/sociological-studies.png" alt="《社会学研究》" width="56"></a> | **《社会学研究》** | [Sociological-Studies-Skills/](Sociological-Studies-Skills/) | 社会学 | 12 |
| <a href="China-Rural-Economy-Skills/"><img src="assets/covers/china-rural-economy.png" alt="《中国农村经济》" width="56"></a> | **《中国农村经济》** China Rural Economy | [China-Rural-Economy-Skills/](China-Rural-Economy-Skills/) | 农业与农村经济 | 12 |
| <a href="Journal-of-Finance-and-Economics-Skills/"><img src="assets/covers/journal-of-finance-and-economics.png" alt="《财经研究》" width="56"></a> | **《财经研究》** Journal of Finance and Economics | [Journal-of-Finance-and-Economics-Skills/](Journal-of-Finance-and-Economics-Skills/) | 综合性经济与财经 | 12 |
| <a href="Chinese-Public-Administration-Skills/"><img src="assets/covers/chinese-public-administration.png" alt="《中国行政管理》" width="56"></a> | **《中国行政管理》** Chinese Public Administration | [Chinese-Public-Administration-Skills/](Chinese-Public-Administration-Skills/) | 公共管理与治理 | 12 |
| <a href="Finance-and-Trade-Economics-Skills/"><img src="Finance-and-Trade-Economics-Skills/assets/cover.svg" alt="《财贸经济》" width="56"></a> | **《财贸经济》** Finance & Trade Economics | [Finance-and-Trade-Economics-Skills/](Finance-and-Trade-Economics-Skills/) | 财政 · 金融 · 贸易 | 12 |
| <a href="Chinese-Journal-of-Management-Science-Skills/"><img src="Chinese-Journal-of-Management-Science-Skills/assets/cover.svg" alt="《中国管理科学》" width="56"></a> | **《中国管理科学》** Chinese Journal of Management Science | [Chinese-Journal-of-Management-Science-Skills/](Chinese-Journal-of-Management-Science-Skills/) | 管理科学与工程 | 12 |

### 社会科学 · 中文顶刊 —— 广度合集

| 合集 | Pack | 覆盖 | 技能数 |
|------|------|------|-------:|
| **102 个中文社科期刊 profile** | [Chinese-SocialScience-Journal-Skills/](Chinese-SocialScience-Journal-Skills/) | 102 个期刊 skill + 1 个 router | 103 |

<details open>
<summary><b>🖼️ 点击展开：全部 102 本中文社科期刊封面墙</b>（按学科分组）</summary>

<!-- COVER-GALLERY:cn-soc:START -->
<p align="center"><sub>📚 <b>全部 102 本中文社科期刊封面</b> &mdash; 按学科分组</sub></p>

<p align="center">
  <a href="Chinese-SocialScience-Journal-Skills/skills/economic-research/"><img src="assets/covers/economic-research.png" alt="《经济研究》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/china-industrial-economics/"><img src="assets/covers/china-industrial-economics.png" alt="《中国工业经济》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/journal-of-world-economy/"><img src="assets/covers/journal-of-world-economy.png" alt="《世界经济》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/china-economic-quarterly/"><img src="assets/covers/china-economic-quarterly.png" alt="《经济学(季刊)》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/asia-pacific-economic-review/"><img src="assets/covers/asia-pacific-economic-review.png" alt="《亚太经济》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/china-economic-studies/"><img src="assets/covers/china-economic-studies.png" alt="《中国经济问题》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/china-rural-economy/"><img src="assets/covers/china-rural-economy.png" alt="《中国农村经济》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/china-rural-survey/"><img src="assets/covers/china-rural-survey.png" alt="《中国农村观察》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/comparative-economic-and-social-systems/"><img src="assets/covers/comparative-economic-and-social-systems.png" alt="《经济社会体制比较》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/contemporary-economy-of-japan/"><img src="assets/covers/contemporary-economy-of-japan.png" alt="《现代日本经济》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/contemporary-finance-and-economics/"><img src="assets/covers/contemporary-finance-and-economics.png" alt="《当代财经》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/east-china-economic-management/"><img src="assets/covers/east-china-economic-management.png" alt="《华东经济管理》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/economic-aspects/"><img src="assets/covers/economic-aspects.png" alt="《经济纵横》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/economic-perspectives/"><img src="assets/covers/economic-perspectives.png" alt="《经济学动态》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/economic-problems/"><img src="assets/covers/economic-problems.png" alt="《经济问题》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/economic-review-cn/"><img src="assets/covers/economic-review-cn.png" alt="《经济评论》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/economic-science/"><img src="assets/covers/economic-science.png" alt="《经济科学》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/economic-theory-and-business-management/"><img src="assets/covers/economic-theory-and-business-management.png" alt="《经济理论与经济管理》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/economist-cn/"><img src="assets/covers/economist-cn.png" alt="《经济学家》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/finance-and-economics/"><img src="assets/covers/finance-and-economics.png" alt="《财经科学》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/finance-and-trade-economics/"><img src="assets/covers/finance-and-trade-economics.png" alt="《财贸经济》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/industrial-economics-research/"><img src="assets/covers/industrial-economics-research.png" alt="《产业经济研究》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/inquiry-into-economic-issues/"><img src="assets/covers/inquiry-into-economic-issues.png" alt="《经济问题探索》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/international-economic-review-cn/"><img src="assets/covers/international-economic-review-cn.png" alt="《国际经济评论》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/international-economics-and-trade-research/"><img src="assets/covers/international-economics-and-trade-research.png" alt="《国际经贸探索》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/issues-in-agricultural-economy/"><img src="assets/covers/issues-in-agricultural-economy.png" alt="《农业经济问题》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/journal-of-agrotechnical-economics/"><img src="assets/covers/journal-of-agrotechnical-economics.png" alt="《农业技术经济》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/journal-of-business-economics/"><img src="assets/covers/journal-of-business-economics.png" alt="《商业经济与管理》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/journal-of-central-university-of-finance-and-economics/"><img src="assets/covers/journal-of-central-university-of-finance-and-economics.png" alt="《中央财经大学学报》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/journal-of-finance-and-economics/"><img src="assets/covers/journal-of-finance-and-economics.png" alt="《财经研究》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/journal-of-guangdong-university-of-finance-and-economics/"><img src="assets/covers/journal-of-guangdong-university-of-finance-and-economics.png" alt="《广东财经大学学报》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/journal-of-international-trade/"><img src="assets/covers/journal-of-international-trade.png" alt="《国际贸易问题》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/journal-of-jiangxi-university-of-finance-and-economics/"><img src="assets/covers/journal-of-jiangxi-university-of-finance-and-economics.png" alt="《江西财经大学学报》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/journal-of-macro-quality-research/"><img src="assets/covers/journal-of-macro-quality-research.png" alt="《宏观质量研究》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/journal-of-shanghai-university-of-finance-and-economics/"><img src="assets/covers/journal-of-shanghai-university-of-finance-and-economics.png" alt="《上海财经大学学报》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/journal-of-shanxi-university-of-finance-and-economics/"><img src="assets/covers/journal-of-shanxi-university-of-finance-and-economics.png" alt="《山西财经大学学报》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/journal-of-zhongnan-university-of-economics-and-law/"><img src="assets/covers/journal-of-zhongnan-university-of-economics-and-law.png" alt="《中南财经政法大学学报》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/macroeconomics/"><img src="assets/covers/macroeconomics.png" alt="《宏观经济研究》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/modern-economic-research/"><img src="assets/covers/modern-economic-research.png" alt="《现代经济探讨》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/modern-economic-science/"><img src="assets/covers/modern-economic-science.png" alt="《当代经济科学》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/modern-finance-and-economics/"><img src="assets/covers/modern-finance-and-economics.png" alt="《现代财经（天津财经大学学报）》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/nankai-economic-studies/"><img src="assets/covers/nankai-economic-studies.png" alt="《南开经济研究》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/public-finance-research/"><img src="assets/covers/public-finance-research.png" alt="《财政研究》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/reform/"><img src="assets/covers/reform.png" alt="《改革》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/reform-of-economic-system/"><img src="assets/covers/reform-of-economic-system.png" alt="《经济体制改革》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/research-on-economics-and-management/"><img src="assets/covers/research-on-economics-and-management.png" alt="《经济与管理研究》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/research-on-financial-and-economic-issues/"><img src="assets/covers/research-on-financial-and-economic-issues.png" alt="《财经问题研究》" width="100"></a>
  <a href="Chinese-SocialScience-Journal-Skills/skills/review-of-political-economy/"><img src="assets/covers/rev