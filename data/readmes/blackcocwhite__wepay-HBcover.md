# WePay HB Cover

AI 微信红包封面素材生成器。项目用于生成可上传到微信红包封面开放平台的干净封面素材，并内置微信尺寸、文件大小和模板遮挡区约束。

## 功能

- 用户注册、登录和会话管理。
- 新用户本地 SQLite 免费生成额度。
- ModelScope 生图接入。
- Mimo 提示词优化接入。
- 预留 OpenAI 生图接入。
- 生成图后处理为微信静态封面图规格：957 x 1278，500KB 内。
- 微信红包封面模板安全区提示词约束。
- 我的封面列表与下载。

## 重要规则

生成和下载的文件只能是上传素材，不能是微信客户端截图。

素材中禁止生成：

- “开”字按钮。
- 圆形拆红包按钮。
- 红包卡片框。
- 头像、昵称、祝福语、二维码、聊天气泡。
- 微信领取页、拆红包页、详情页截图。

完整规则见 `docs/wechat-red-packet-cover-official-rules.md`。

## 本地运行

```bash
npm install
cp .env.example .env.local
npm run dev
```

打开 `http://localhost:3000`。

## 环境变量

```bash
MODELSCOPE_API_KEY=
MIMO_API_KEY=
OPENAI_API_KEY=

NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
```

当前本地开发优先使用 SQLite 和 ModelScope / Mimo。Supabase 和 OpenAI 变量保留给后续切换。

## 常用命令

```bash
npm run dev
npm run test
npm run lint
npm run build
```
