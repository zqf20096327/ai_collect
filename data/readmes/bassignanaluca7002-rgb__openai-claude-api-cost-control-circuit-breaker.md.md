# OpenAI / Claude API 防失控账单指南：三层熔断 + Python 限流代码示例

> 适用场景：将 OpenAI、Anthropic 或 Gemini API 接入自动化脚本、Cursor、Claude Code、n8n 或 Zapier 工作流，防止报错死循环一夜烧光预算。

**一句话结论**：平台邮件告警通常有延迟，真正可靠的防爆仓做法是**平台关自动续充 + 代码限死重试次数 + 预付虚拟卡硬性余额封顶**。

---

## 一、三层防爆仓架构

| 防护层级 | 具体配置 | 实际拦截效果 |
| :--- | :--- | :--- |
| **1. 平台后台层** | 在 OpenAI / Anthropic / Google Billing 关闭盲目 **Auto-recharge（自动续充）**，手动设 `Monthly Hard Limit` | 防止平台无限次自动拉款 |
| **2. 代码 / 工具层** | 限制 `max_retries`、`timeout` 与单次 `max_tokens` | 降低报错死循环概率 |
| **3. 支付卡层（最硬）** | 使用预付余额虚拟卡，**只充本周允许亏损的上限（如 `$15–$25`）** | 清算层直接断电，余额归零即止 |

---

## 二、最小防失控代码示例（Python / OpenAI SDK）

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["OPENAI_API_KEY"],
    max_retries=2,   # 严格限制自动重试次数，防止 429/5xx 死循环
    timeout=20.0,    # 避免请求长时间挂起
)

resp = client.chat.completions.create(
    model="gpt-4o-mini",  # 调试阶段优先用低成本模型
    messages=[{"role": "user", "content": "用一句话解释什么是预授权"}],
    max_tokens=300,       # 限制单次输出上限
)

print(resp.choices[0].message.content)


三、API 专卡隔离自查清单
[ ] 会员卡与 API 卡分开：日常使用的 ChatGPT / Claude 网页会员卡不与按量 API 共用；

[ ] 按项目发卡：测新 Agent 或跑批量任务时，单独划 $15–$25 到测试专卡；

[ ] 禁止硬编码卡信息：卡号、CVV 和地址严禁写进代码仓库、.env 或 Agent 提示词；

[ ] 测完回收余款：项目结束不再调用接口，把卡内余款 「提现」 回母钱包并 「冻结」。

如需快速配一张硬限额 API 专卡，可在 CoreGold 母钱包备好 USDT（TRC20），单独开一张 「AI 工具」 美区卡 BIN，只充你能接受的最高测试额度（多留 $2 应付预授权）。卡片余额就是最硬的物理保险丝。
