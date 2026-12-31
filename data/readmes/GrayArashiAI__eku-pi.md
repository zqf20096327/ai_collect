<div align="center">

<img src="./docs/images/logo.webp" width="160" alt="Eku π 的图标：艾可从写着「Eku π 艾可派」的点心盒里探出头">

<h1><img src="./docs/images/wordmark.svg" width="192" height="60" alt="Eku π"></h1>

**让 AI 角色像群友一样待在 QQ 群里**

自己判断什么时候说话，会看图、记事、上网、定闹钟，也会发表情包。

[快速开始](#快速开始) · [导入艾可](#4-导入艾可或者写自己的角色) · [文档](#文档) · [更新记录](./CHANGELOG.md)

[![CI](https://github.com/GrayArashiAI/eku-pi/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/GrayArashiAI/eku-pi/actions/workflows/ci.yml)
[![最新版本](https://img.shields.io/github/v/release/GrayArashiAI/eku-pi?label=%E7%89%88%E6%9C%AC)](https://github.com/GrayArashiAI/eku-pi/releases/latest)
[![MIT 协议](https://img.shields.io/github/license/GrayArashiAI/eku-pi?label=%E5%8D%8F%E8%AE%AE)](./LICENSE)

</div>

<img src="./docs/images/chat.webp" alt="网页后台的「对话记录」：群友发来一张荷包蛋的图，艾可看清楚以后选了 5 号，又答应 7 分钟后提醒对方捞饺子">

<table>
  <tr>
    <td width="50%" valign="top"><img src="./docs/images/chat-wakeup.webp" alt="艾可被自己定的闹钟叫醒，提醒群友把饺子捞出来，看到黑猫站在饺子旁边的照片，问这猫是来监工还是来当馅的"></td>
    <td width="50%" valign="top"><img src="./docs/images/chat-banter.webp" alt="群友说要拿艾可出气，艾可回了一张轻咬手臂的表情"></td>
  </tr>
  <tr>
    <td align="center">说好 7 分钟后提醒，到点真的会来</td>
    <td align="center">没有 @ 她，也知道这句是对她说的</td>
  </tr>
</table>

<p align="center"><sub>截图里的群、群友和统计数字都是演示数据。</sub></p>

## 能做什么

- 💬 **自己决定要不要说话**：不用每句都 @。角色会判断一句话是不是对自己说的、要不要插话，也会看自己最近是不是说得太多。每条消息为什么回、为什么没回，后台都能查到。这项功能需要一个[判断模型](#快速开始)。
- 🧠 **记得住事**：从聊天里整理出长期记忆，会合并，也会慢慢遗忘。角色需要时自己回忆，你可以随时查看和修改。
- 👀 **看得懂图片和视频**：图片、动图、视频和合并转发都能看，没看清时还会回去重看。
- 🌐 **会上网**：联网搜索、打开网页、读 B 站视频的信息和字幕、看 X 上的单条推文、看抖音的视频和图文。
- ⏰ **会定闹钟**：到了说好的时间，角色会自己回来。
- 😆 **会发表情包**：上传图片，写一句说明，角色就知道什么时候该发哪一张。
- 🧰 **能动手**：每个对话有自己的工作区，可以读写文件、把文件发到群里，也可以在隔离的沙盒里运行命令。你在后台上传的文件放在共享区域，所有对话都能用，还能在线预览和管理。Skill 可以从 GitHub 添加。
- 🔀 **模型随便搭**：聊天、判断、看图、搜索、记忆可以各用各的模型，前一个出错时自动换下一个。
- 🔍 **每一轮都看得见**：提示词、思考、工具调用、用时、token 和费用，全部在网页后台里，手机上也能看。
- 🤝 **能交给 agent 打理**：让你的 agent 在服务器上运行 `eku` 命令，它就能检查运行情况、查清角色为什么没回，网页后台能做的事它也都能做。

## 网页后台

<table>
  <tr>
    <td width="50%"><img src="./docs/images/stickers.webp" alt="表情包"></td>
    <td width="50%"><img src="./docs/images/memories.webp" alt="记忆"></td>
  </tr>
  <tr>
    <td align="center"><b>表情包</b>：写好说明，角色自己挑</td>
    <td align="center"><b>记忆</b>：记住了什么，什么时候会忘</td>
  </tr>
  <tr>
    <td><img src="./docs/images/media.webp" alt="媒体库"></td>
    <td><img src="./docs/images/persona.webp" alt="角色设定"></td>
  </tr>
  <tr>
    <td align="center"><b>媒体库</b>：看过的图片和它们的描述</td>
    <td align="center"><b>角色设定</b>：性格、能力、说话的频率</td>
  </tr>
  <tr>
    <td><img src="./docs/images/model-groups.webp" alt="模型组合"></td>
    <td><img src="./docs/images/overview.webp" alt="运行总览"></td>
  </tr>
  <tr>
    <td align="center"><b>模型组合</b>：每种用途用哪个模型</td>
    <td align="center"><b>运行总览</b>：消息、用量和费用</td>
  </tr>
</table>

## 快速开始

先准备好：

- 一台装有 Docker 和 Docker Compose v2 的 Linux 主机（x86_64 或 ARM64）。
- 一个 [QQ 官方机器人](./docs/qq-bot.md)。
- **聊天模型**的 API 密钥，任意语言模型都可以。
- **判断模型**的 API 密钥，推荐 Google 的 `gemini-decision-2`，也可以用 [TypeSafe](https://typesafe.ai) 的 `jev-1.16.0`。角色靠它决定什么时候说话，普通的聊天模型不能代替。没有它时，角色在群里只回应 @、回复和以名字开头的消息，不会主动接话。

想让角色看懂图片和视频，还需要一个能看图的模型。聊天模型能看图时就用它，不用另外准备；推荐另外用一个 Google 的看图模型，它可以直接看视频，也听得到声音。判断模型也用 Google 的话，两个模型可以共用一个密钥。

### 1. 启动

整段复制运行，它会下载配置、生成密钥、启动程序，最后显示登录密码：

```bash
mkdir eku-pi && cd eku-pi
curl -fLO https://github.com/GrayArashiAI/eku-pi/releases/latest/download/compose.yaml
curl -fL -o .env https://github.com/GrayArashiAI/eku-pi/releases/latest/download/env.example
mkdir -p docker/data docker/secrets
sed -i "s|^EKU_MASTER_KEY=.*|EKU_MASTER_KEY=$(openssl rand -base64 32)|; s|^LOCAL_ADMIN_PASSWORD=.*|LOCAL_ADMIN_PASSWORD=$(openssl rand -hex 16)|" .env
openssl rand -hex 32 | tr -d '\n' > docker/secrets/sandbox_token
chmod 600 .env docker/secrets/sandbox_token && chmod 700 docker/data
sudo chown 1000:1000 docker/data docker/secrets/sandbox_token
docker compose up -d
grep ^LOCAL_ADMIN_PASSWORD= .env
```

然后在这台主机上打开 `http://localhost:3000`。主机在远处时，先在自己的电脑上运行 `ssh -L 3000:127.0.0.1:3000 <用户>@<主机>`，再打开同一个地址。登录密码是 `.env` 里的 `LOCAL_ADMIN_PASSWORD`。登录后，「运行总览」会列出还没做完的配置。

**长期使用时，推荐改用 OIDC 单点登录**，后台能从公网访问时更应该这样做。登录交给你的身份提供方（例如 Keycloak、Authentik、Pocket ID），可以用上它的两步验证或通行密钥，别人也没有密码可以猜。设置方法见[用 OIDC 登录](./docs/deploy.md#用-oidc-登录)。

`.env` 里的 `EKU_MASTER_KEY` 用来加密保存的密钥，请另外备份一份。每一步的说明、HTTPS 和常见问题都在[部署文档](./docs/deploy.md)里。

### 2. 添加模型

在「服务与密钥」里添加模型服务，再到「模型组合」里为每种用途选模型。先配置这几种：

- **主对话**：选聊天模型，必须配置。
- **发言判断**：选判断模型，角色要在群里主动接话就必须配置。
- **看图理解**：选看图模型，把图片和视频转成文字描述。留空时用主对话模型，它也要能看图。

其他用途可以以后再加，见[需要哪些模型](./docs/models.md)。

> [!WARNING]
> **程序不限制花费。** 请在服务商的后台设置额度，或者使用预付费。

### 3. 连接 QQ

在「机器人账号」里填写 AppID 和 AppSecret，再点「连接」。QQ 默认只把 @ 机器人的消息发过来，要让角色听到群里的其他消息，需要群主在手机 QQ 的机器人设置里打开「获取群内全部消息」。

### 4. 导入艾可，或者写自己的角色

艾可就是截图里的角色，性格开朗，有点天然呆。下载 [eku.json](./examples/personas/eku.json)，在「角色设定」里点「导入」就能用。文件里只有设定，不包括头像和表情包。你也可以从空白开始，写自己的角色。

在「对话接入」里选择群或私聊，绑定角色和模型组合，角色就会开始说话。

### 5. 告诉角色谁是主人

先和角色说句话，再到「用户与群组」里把自己设为管理员。没有设置时，角色只能猜谁是主人。

## 使用前要知道

- 目前只支持 QQ 官方机器人，不支持 OneBot、NapCat 等使用个人 QQ 号的方式。
- 面向个人自托管，能登录后台的人都是管理员，没有多用户权限。
- 目前不能接入 MCP 或自定义工具，可以用 Skill 配合沙盒里的 `bash` 代替。
- 收到的聊天记录会保存在你的主机上，没有加密。需要用到时，它们会发给你选用的模型服务，见[安全问题](./SECURITY.md#密钥和数据保存在哪里)。

## 文档

| 文档                                | 内容                                    |
| ----------------------------------- | --------------------------------------- |
| [部署](./docs/deploy.md)            | 每一步的说明、HTTPS、单点登录、常见问题 |
| [需要哪些模型](./docs/models.md)    | 每种用途能用什么模型，不配置会怎样      |
| [QQ 机器人接入](./docs/qq-bot.md)   | 创建机器人、权限、收不到消息时怎么办    |
| [配置说明](./docs/configuration.md) | 全部环境变量、登录方式、沙盒参数        |
| [运行维护](./docs/operations.md)    | 让 agent 帮忙、备份、升级、退回旧版本   |
| [参与开发](./CONTRIBUTING.md)       | 在本地运行、目录结构、提交修改          |
| [安全问题](./SECURITY.md)           | 如何私下报告漏洞，以及沙盒能保护什么    |

## 关于

对话部分基于 [pi SDK](https://www.npmjs.com/package/@earendil-works/pi-coding-agent)。Eku 取自作者的聊天角色艾可（Eku），π 取自 pi SDK。

B 站功能通过 yt-dlp 实现，X 的推文通过 FxTwitter 的公开接口读取，抖音的内容从公开的网页读取。本项目与哔哩哔哩、抖音、腾讯、X 均无关联。请只使用自己的账号，并遵守各平台的服务条款。

代码使用 [MIT](./LICENSE) 协议，第三方内容的许可见 [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)。图标，以及截图里的图片、头像和表情包，归各自的作者所有，不在 MIT 协议的范围内。
