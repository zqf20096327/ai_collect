<h1 align="center">🔍 IP 验货单 · IP-Checkup</h1>

<p align="center">
  <a href="https://github.com/johnnyliat/IP-Checkup/releases"><img src="https://img.shields.io/github/v/release/johnnyliat/IP-Checkup?style=flat&label=version&color=1f2430" alt="Latest Release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License"></a>
</p>

<p align="center">
  <strong>给 AI 一个 IP，让它自己查、自己判断、把底细讲明白。</strong><br>
  专注公网 IPv4 验货 · 零安装 · 零配置 · 零密钥
</p>

<p align="center">
  <a href="https://johnnyliat.github.io/IP-Checkup/"><strong>🚀 在线生成验货指令</strong></a>
  &nbsp;·&nbsp;
  <a href="docs/EXAMPLE.md"><strong>📋 报告示例</strong></a>
</p>

---

平时买 VPS、换 IP，总要打开七八个检测站。这个说住宅，那个说机房，还有的直接甩给你一个分数，至于为什么，自己猜。

干脆把专业的 IP 情报工具、调查思路和判断经验整理出来交给 AI，让它自己查、自己研究、自己判断，最后像懂行的朋友一样，用咱们能看懂的话把 IP 的底细讲明白。

## 🚀 怎么用？

**只需三步：**

1. 打开 [IP 验货指令生成器](https://johnnyliat.github.io/IP-Checkup/)，输入要检查的公网 IPv4。
2. 点击「复制全文」。
3. 粘贴发送给能联网的 AI，等它查完给你报告。


不想打开生成器？也可以手动复制指令，填上需要检查的 IP 即可：

```text
IP：

完整阅读并严格执行 AUDIT.md（最新版）：https://raw.githubusercontent.com/johnnyliat/IP-Checkup/main/AUDIT.md
实际联网自主调查、交叉核实并独立研判。严格按唯一模板输出专业、清晰、可复核的中文验货单。
```

一次查一个公网 IPv4，查自己的就好。若 AI 打不开 GitHub，把 [AUDIT.md](AUDIT.md) 全文复制或上传给它，再附上 IP 也一样。


## 🔍 能查什么？

| 检查项目 | 主要看什么 |
|---|---|
| 🏠 IP 类型 | 机房、伪家宽还是真家宽？判断依据是什么？ |
| 🧹 历史信誉 | 有没有滥用举报、恶意行为和黑名单记录？ |
| 🌐 网络画像 | 实际是什么网络？有没有托管、代理等痕迹？ |
| 👥 共享情况 | 有没有多人共用的迹象？能否确认独享？ |
| 🏘️ 同段环境 | 同一 /24 网段的代理、VPN、Tor 和恶意名单情况如何？ |

最后由 AI 综合调查结果，给出类型判断、综合评价、详细分析和查询出处。

[查看完整报告示例 →](docs/EXAMPLE.md)

## 💡 为什么这样查？

家宽未必干净，机房也未必差。双 ISP 不是房产证，静态 IP 不代表独享，邻居的账也不能算到自己头上。

这个项目不预设一套死板的加减分公式，而是给 AI 专业的工具、知识和调查方向，让它根据实际情况自主研究。

- **自己查：** 联网获取情报，多方核实，不照搬检测站的标签。
- **自己判断：** 理解数据背后的含义，区分网络身份和实际质量。
- **讲明白：** 好在哪里、差在哪里、哪些还不确定，都说清楚。
- **拿证据说话：** 重要结论附查询出处，感兴趣的可以自己去验证。

资料充分就给分，资料不足就说不知道，不硬判、不凑分。

| 评分 | 90–100 | 80–89 | 70–79 | 50–69 | 0–49 |
|---|---|---|---|---|---|
| 评级 | 👑 夯 | 🔥 顶级 | 🏅 人上人 | 🗿 NPC | 💩 拉完了 |

**比起一个漂亮的分数，我更关心这个分数是怎么来的。**

## 🤖 用哪个 AI？

能联网查询即可，最好还具备浏览器能力，因为部分情报网站需要加载动态内容才能获取数据。

个人实测：

| AI | 使用方式 |
|---|---|
| Gemini | 任务模式 |
| GPT | 直接发送指令 |
| Muse | 直接发送指令 |
| Grok | 直接发送指令 |

其他具备联网能力的 AI 也可以试试。

不同 AI 获取到的情报、分析能力有所不同，报告和评分不一定完全一样。AI 也可能查错、理解错，所以重要的是判断有没有依据、能不能复核。

## 🛠️ 按自己的需求折腾

每个人买 IP 的需求都不一样，对 IP 好坏的理解也不完全一样。

原版只专注 IP 本身的网络属性和信誉质量，不针对某个平台或特定用途。

如果你有自己的验货标准，比如更关注某个平台、注册环境、代理属性，或者想加入自己常用的检测工具，完全可以直接 Fork 一份，按照自己的需求修改。

不会写代码也没关系，整个核心就是 Markdown 文件。

直接把 Fork 后的仓库交给 AI，告诉它你平时怎么用 IP、关心哪些东西、希望怎么评价，让它帮你调整工作方法、查询工具和报告模板，再拿实际 IP 测试打磨就行。

**原版是一套通用验货方法，你也可以把它变成自己的专属验货工具。**

不过，具体平台的风控规则并不公开，定制版也不能仅凭公开 IP 情报保证注册成功或平台解锁。

## 📂 项目结构

| 文件 | 作用 |
|---|---|
| [AUDIT.md](AUDIT.md) | 核心工作方法、证据标准、评分原则和报告模板 |
| [docs/SOURCES.md](docs/SOURCES.md) | IP 情报工具库、查询方法和备用来源 |
| [docs/KNOWLEDGE.md](docs/KNOWLEDGE.md) | 专业知识、情报解读和判断经验 |
| [docs/index.html](docs/index.html) | 在线验货指令生成页面 |

其他文档：[报告示例](docs/EXAMPLE.md) · [验收方法](docs/VALIDATION.md) · [设计说明](docs/DESIGN.md)

## 📌 使用须知

- 目前只检查单个公网 IPv4，仅查询公开情报，不主动扫描目标。
- 原版不评价商家、不测线路性能、不推荐用途，也不预测平台风控和解锁情况。
- 公开情报存在覆盖范围和时效性限制，报告仅供参考。
- 查询时 IP 会被提交给第三方情报服务，无需提供账号、密码、密钥等信息。公开分享报告前记得给 IP、位置和相关查询链接打码。

---

个人折腾的小项目，自己用着挺方便，就分享出来给大家。

欢迎使用、Fork、提交 Issue。有更好的查询工具、验货思路，或者发现哪里判断得不对，也欢迎一起交流折腾。

**社区交流**

[LINUX DO](https://linux.do) · [NodeSeek](https://www.nodeseek.com/) · [NodeLoc](https://www.nodeloc.com/) · [SB](https://sb.sb/)

**其他折腾的小项目**

- [VPS搭子 · VPSDAZI](https://github.com/johnnyliat/vpsdazi)
- [v2rayN 增强规则](https://github.com/johnnyliat/v2ray-rules-dat-enhanced)
- [Shadowrocket 懒人配置 · DNS 分流](https://github.com/johnnyliat/shadowrocket-lazy-dns-split)
- [v2rayN-DNS-Fix](https://github.com/johnnyliat/v2rayN-DNS-Fix)

[MIT License](LICENSE)
