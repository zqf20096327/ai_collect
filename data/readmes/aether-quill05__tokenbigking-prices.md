# TokenBigKing Prices — AI API Provider Price Comparison

I kept running out of tokens and switching providers felt risky, so I built a small tool to compare AI API providers side by side. Feedback welcome.

Token不够用，换商家又怕不稳怕贵，我自己做了个比价小工具，请大家指导。

![TokenBigKing 首页截图](shot-home.png)

## 今日真数 / Today's numbers (2026-12-25)

| 项目 / Item | 数量 / Count |
| --- | ---: |
| 商家 / Providers | 4,241 |
| 报价 / Price quotes | 237,648 |

> 2026-12-25 亲眼核对于网站首页，首页显示更新时间 2026-12-25 01:07。数字以网站实时为准。模型数口径（首页在售模型 vs 去重后模型）还在核对，所以今天不在这里报模型数，避免虚报。
> Checked on the homepage on 2026-12-25; the homepage showed an update time of 2026-12-25 01:07. Please rely on the live site for current numbers. I am still reconciling the model-count definition (models listed vs deduplicated models), so I am not reporting a model count here today rather than inflating it.

## 怎么用 / How to use

不用注册，搜模型名就能比。

No sign-up needed — just search a model name and compare.

1. 打开网站 / Open the site
2. 搜模型名，例如 claude、gpt、deepseek / Search a model name, for example claude, gpt, or deepseek
3. 把各家报价放在一起看 / Compare providers side by side

## 数据口径 / How the data is counted

- 真实去重 / Real counts, deduplicated
- 同模型不同写法算一个 / Different spellings of the same model count as one
- 镜像商家剔除 / Mirror providers are removed
- 失败不计数：采不到的不算数 / Failed collections are not counted
- 不虚报 / No inflated numbers
- 缓存价没公开就不假设折扣，按输入价算 / No published cache rate means no assumed cache discount; cached input is costed at the input price

## 请指导 / Feedback welcome

数据哪里不对、页面哪里看不懂，请开 Issue 或在 Discussions 里直接指出，我改。谢谢指导。

If any data looks wrong or a page is hard to understand, please open an Issue or point it out in Discussions. Feedback welcome.

## 链接 / Links

- 网站 / Website: https://www.tokenbigking.com/?from=github
- X: https://x.com/TokenBigKing
