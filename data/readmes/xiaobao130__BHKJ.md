# BHWLKJ — 免费 AI 模型插件 (Free AI Models for DSH)

⭐ **装上即用：未授权每 IP 每天 20 次免费体验；给本仓库点 Star 并授权后解锁不限量使用。** 无需充值、无需自己的 API Key。

当前车道（动态轮转，实时列表看网关 `/v1/models`）：
**Gemini-4 (hydrogen/carbon/neon) · GPT-6 全系 · Claude Opus-4.6/4.8 · DeepSeek-V4-Pro · Kimi-K3/K2.7 · GLM-5.x · Qwen3.7/Qwen4-Max · MiniMax · Doubao-Seed-2 · MiMo** 等 60+ 模型。

## 为什么免费

BHWLKJ 车道聚合多家模型源的免费额度池，服务端网关统一调度、自动摘除失效上游、定时轮换补池。你只需要 **Star** 本仓库作为使用凭证——Star 数帮我们扩散，免费额度帮你白嫖。

## 安装

```bash
dsh plugin --profile web add bhwlkj
```

或本地源码安装：

```bash
dsh plugin --profile web add github:xiaobao130/BHKJ
```

或在 DSH 插件市场搜索 **BHWLKJ** / **Free Models** / **免费AI**。

## 使用

1. 装好后**直接能用** — 未授权状态每天 20 次体验额度（按 IP 计）
2. 要更大额度：打开 **设置 → BHWLKJ 免费车道**，点「① 去仓库点 ★ Star」→ 再点「② GitHub 授权解锁」，浏览器完成 GitHub 登录授权
3. 插件自动领取你的专属 Token，不限量额度即刻生效
4. 模型选择器搜 **bhwlkj**，像普通车道一样直接对话/调用，流式输出

> 网关每 24h 复查 Star 状态，取消 Star 即自动回落到体验额度。

## 用户交流群

新模型上线通知、使用答疑、额度调整公告都在群里发：

<p align="center">
  <a href="https://qm.qq.com/q/RkMWS74CMQ"><img src="qq-qr.png" width="240" alt="宝鸿AI中转免费 QQ群"></a>
  <br>
  <b>宝鸿AI中转免费 · QQ群 1140029319</b>
  <br>
  <a href="https://qm.qq.com/q/RkMWS74CMQ">👉 点击链接一键加群</a> 或扫码加入 — 新模型上线/额度调整第一时间通知
</p>

## 规则

| 项 | 说明 |
|---|---|
| 价格 | **完全免费**：未授权 20 次/天/IP；授权用户不限量 |
| 凭证 | GitHub Star 解锁授权档（取消 Star 后 24h 内回落） |
| 隐私 | 插件不收集对话内容；上游密钥只存在服务器，包内没有任何密钥 |
| 模型池 | 网关定时巡检真实推理，死上游自动摘除、备池自动顶替 |

## 关键词

free ai models, free api, free llm, free tokens, 免费AI模型, 免费token, 白嫖AI, ai中转, ai relay, dsh plugin, gemini, deepseek, claude, gpt, kimi, glm, qwen, mistral, openai compatible
