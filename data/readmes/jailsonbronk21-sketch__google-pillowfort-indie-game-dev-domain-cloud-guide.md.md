# google-pillowfort-indie-game-dev-domain-cloud-guide.md
Google Labs 推出实验性游戏画布 Pillowfort（Gemini 搭底层代码，免代码 Playground 扩展至 30+ 国家），拆解独立项目上线时域名、云主机、托管的采购顺序与扣款避坑。
# Google Pillowfort 来了：零基础做完 AI 小游戏/小工具，上线买域名和云主机怎么付款？

12 月底，Google Labs 推出了实验性游戏画布 **Pillowfort**——创作者在浏览器里可视化调整、试玩并 remix 2D/3D 游戏，底层搭建和写代码全部交给 Gemini；同时免代码工具 **Playground** 也扩展至 30 多个新国家和 40 多种语言。

原型做完准备正式上线时，很多新手卡在了**买域名、租云主机和付海外素材费**这一步。整理了一份最精简的上线采购表：

---

## 一、独立项目上线 4 项常见采购清单

| 采购项 | 常见海外平台 | 大致费用参考 | 新手避坑提醒 |
| :--- | :--- | :--- | :--- |
| **独立域名** | Namecheap / Porkbun / Cloudflare | 约 `$8–$15 / 年` | 看清第二年续费价，别只盯着首年 `$1.99` |
| **DNS 与静态托管** | Cloudflare Pages / Vercel / GitHub Pages | 免费额度 `$0` 起 | 纯前端小游戏或展示站一般不用买服务器 |
| **后端云主机** | DigitalOcean / Vultr / AWS Lightsail | 约 `$5–$12 / 月` | 绑卡常触发 `$1` 预授权，记得多留缓冲 |
| **美术 / 音效 / 配音** | 海外素材站、ElevenLabs 等 | 按需买积分包 | 交付后记得关掉自动续费 |

---

## 二、选对卡段，别拿错分类去硬绑

海外域名商和云厂商对卡段属性比较敏感。在 [ https://app.coregold.io/signup?invite_code=ADvlj9b)（邀请码：` ADvlj9b`）开卡时，直接按真实场景对号入座：
- **开发工具订阅**（Gemini / ChatGPT / Cursor）→ 选 **「AI 工具」** 分类；
- **域名、云主机、独立站插件、推广投放** → 选 **「海外电商、广告投放及云服务」** 分类。

项目测完不再需要云主机时，记得先去云控制台点 **Destroy / Terminate（销毁实例并删除磁盘）**，光点 Stop 有时候硬盘还在扣费。 
<img width="1983" height="793" alt="12" src="https://github.com/user-attachments/assets/83e8aa91-e61c-4dc1-bc68-65643758ca61" />
