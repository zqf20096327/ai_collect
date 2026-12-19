# 观潮笔谈 TideEssay

> 观潮而作，落笔成谈。｜ 作者：HHXIP

![License](https://img.shields.io/badge/license-MIT-green.svg)
![Python](https://img.shields.io/badge/python-3.9%2B-blue.svg)
![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-8A2BE2.svg)
![Zero Dependency](https://img.shields.io/badge/dependencies-none-success.svg)
![Language](https://img.shields.io/badge/lang-%E4%B8%AD%E6%96%87-red.svg)

**一个独立、开箱即用的 AI 写作 Agent Skill：让 AI 自己抓热点 → 自己选题 → 按今日头条爆款风格写稿并去 AI 味 → 自己生成封面 → 自动打开头条号后台保存草稿，绝不自动发布，等你审核。**

> English TL;DR: **TideEssay** is a self-contained AI agent skill that scouts hot topics from 10 Chinese tech/social sources, scores them against 15 domain keyword sets, writes viral Toutiao-style Chinese articles with an anti-"AI tone" checklist, generates a 3:4 cover image, and auto-saves the draft to your Toutiao creator backend for human review. Python standard library only — zero dependencies.

---

## ⚡ 它能做什么

1. **探潮** — 自带采集脚本抓 **10 个平台热榜**：抖音 / 知乎 / 百度 / B站 / 掘金 / 少数派 / IT之家 / GitHub Trending / Hacker News / Product Hunt；**15 个领域**关键词打分（AI/AIGC、网络安全、游戏、教育、编程、科技数码、财经、汽车、影视、动漫、体育、健康、科学、民生、旅游美食）；支持跨平台共振识别、跨天热点对比
2. **炼意** — AI 总结热点、逐项事实核查、确定读者切入角度
3. **成稿** — 今日头条爆款风格：标题 ≤30 字带数字与冲突、开头 2 秒钩子、800–1200 字口语化短段落、结尾互动提问；内置**去 AI 味逐项自查清单**；可选生成 3:4 竖版新闻风封面图
4. **存草稿** — AI 用 playwright-cli 打开头条号后台：检测登录（未登录会停下让你自己扫码）、填标题正文、上传封面、自动保存进草稿箱并截图核验
5. **交还审核** — 3 个备选标题 + 文章全文 + 草稿箱位置 + 事实来源清单摆到你面前，发不发你说了算

## ✨ 为什么选它

- 🧩 **一个技能闭环**：热点采集、写稿规则、去 AI 味手册、草稿箱自动化全在包里，**不依赖其他技能**
- 🪶 **零第三方依赖**：热点脚本纯 Python 3.9+ 标准库；只需 Node + playwright-cli 做浏览器自动化
- 🛡️ **只存草稿，永不自动发布**：红线写进 AI 说明书，账号密码和验证码由你自己在浏览器里输
- 🎯 **中文原生**：为中文自媒体平台（今日头条号）量身定制，不是英文模板机翻
- 🔧 **可定制**：关注领域、关键词权重、过滤词、数据源开关全部在 `config.json` 里改

## 📦 安装（3 步）

1. 下载本仓库（`Code → Download ZIP` 或 `git clone`），把 `tide-essay` 整个文件夹放进你的 AI 工具的技能目录（豆包办公技能目录为 `.user_skills`，其他 AI 放到对应 skills 目录）
2. 运行环境自检（检查 Python / Node / playwright-cli，缺什么提示装什么）：
   ```
   powershell -File tide-essay\setup.ps1
   ```
3. 对 AI 说：**"帮我写一篇头条文章"** —— 完成 ✅

## 🚀 快速使用

```powershell
# 抓热点选题（Top 5，按关注领域自动打分排序）
$env:PYTHONIOENCODING='utf-8'; python scripts\hotspot.py topics --n 5

# 只看某个领域
python scripts\hotspot.py topics --n 5 --domains "AI/AIGC,网络安全"

# 今日热点简报 / 导出 JSON 热点池 / 跨天对比
python scripts\hotspot.py brief
python scripts\hotspot.py pool
python scripts\hotspot.py diff

# 不写入 data/latest.json（只读模式）
python scripts\hotspot.py topics --n 3 --no-save
```

然后在对话里直接说「按这个热点写一篇头条文章，存草稿」，AI 会按 SKILL.md 的四段流水线一路做到草稿箱。

## 🔑 首次使用注意

- **登录**：AI 打开头条后台后若检测到未登录会停下来，你在弹出的浏览器窗口里**自己扫码**（AI 绝不碰你的账号密码）。登录态可保存到 `data/toutiao-auth.json`，下次免扫码
- **换电脑 / 换账号**：删掉 `data/toutiao-auth.json` 重新扫码即可
- **改关注领域**：编辑 `config.json` 的 `domains`（每个领域是 `{"关键词": 权重}`，权重 1–5），或直接对 AI 说「帮我把 XX 领域加上」
- **热榜时效**：热门话题实时变化，采集失败时 AI 会如实告知稍后重试，**禁止编造热点**

## 📁 目录结构

```
tide-essay\
├── SKILL.md                    # AI 的工作说明书（核心）
├── config.json                 # 15 领域关键词权重 + 10 数据源配置
├── setup.ps1                   # 一键环境自检
├── scripts\hotspot.py          # 热点采集打分脚本（纯标准库，无第三方依赖）
├── references\
│   ├── style-guide.md          # 头条爆款写法 + 去 AI 味规则手册
│   └── content-playbook.md     # 选题评级与标题模板手册
└── data\                       # 运行时产生（登录态、热点池 JSON，已 .gitignore）
```

## 🗂️ 热点数据源

| 类型 | 平台 |
|---|---|
| 综合热榜 | 抖音热点榜、知乎热榜、百度热搜、B站热门 |
| 科技资讯 | IT之家、少数派、掘金热榜 |
| 海外 / 开发 | GitHub Trending、Hacker News、Product Hunt |

## 💡 适用场景

- 自媒体运营：每天快速找选题、出稿、进草稿箱等审核
- AI 写作体验：想看看「自动追热点写文章」的完整 Agent Skill 长什么样
- 二次开发：改 `config.json` 换领域、改 `references/style-guide.md` 换平台风格（公众号 / 小红书 / 知乎）

## ❓ FAQ

**Q：会自动帮我发出去吗？**
A：不会。技能红线规定只存草稿、绝不自动点「发表」，最终由你审核后自己发。

**Q：需要 API Key 或付费服务吗？**
A：不需要。热点脚本零依赖、直连公开热榜；写稿与配图用你正在使用的 AI 的模型能力。

**Q：非 Windows 能用吗？**
A：可以。`hotspot.py` 跨平台；`setup.ps1` 与示例命令以 Windows PowerShell 为准，macOS / Linux 按同样步骤手动装 playwright-cli 即可。

## ⭐ 如果这个技能帮到了你

点个 **Star**，让更多人看到它；欢迎提 Issue 分享你用它写出的爆款 🎉

## License

MIT © 2026 HHXIP