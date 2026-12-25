# boss-job-agent

> 让 AI 帮你投简历这件事，少一点机器味，少一点重复，快一点。

BOSS 直聘上点「立即沟通」时，平台会**先自动发出你账号里预设的招呼语**。很多 AI 投递脚本没意识到这一点，紧接着又发一段「您好，我是 XX 大学 XX 专业……」——HR 看到同一个人在同一个窗口连发两条自我介绍，基本就归到群发那一类了。

这个项目补的就是「最后一公里」：

- **像人**：招呼语改成「补充体」——不重复姓名、学校、方向，直接给一条和 JD 对得上的具体证据，再问一个真问题；内置 lint 拦住 AI 味太重的措辞。
- **不重复**：跨会话投递台账，按岗位链接去重。重复跑不会二次打扰同一家公司。
- **更快**：一条命令算待投清单、只投没投过的、失败隔离、断点续投。
- **可审计**：每次投递落 JSON 台账，记录时间、招呼语原文、附件是否送达。

和 [boss-crawler-skill](https://github.com/zhansan379/boss-crawler-skill) 配合使用：上游负责爬岗位、解析简历、匹配打分、生成材料；本项目负责招呼语人性化、发送守卫和投递效率。

## 安装

```bash
git clone https://github.com/luckofone/boss-job-agent.git
cd boss-job-agent
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp config.example.json ~/.bosskit/config.json   # 填 LLM 端点与 key
```

作为 DeepSeek Harness（DSH）技能使用：把仓库复制到 `~/.dsh/skills/boss-apply-kit`，新会话即可通过 `/boss-apply-kit` 触发。

## 三个命令

```bash
# 1) 检查一条招呼语（不调模型，0 成本）
python -m bosskit lint --text "补充：Ascend C 算子 + ATC 量化，在 Atlas 200DK/800 上跑通过端到端推理。方便看下简历吗？" \
  --auto-reply auto_reply.txt --jd job.txt

# 2) 生成更像人的招呼语，自动给 2 个变体并挑最好的
python -m bosskit humanize --job job.json --resume resume.md --auto-reply auto_reply.txt --out greeting.txt

# 3) 算待投清单 → 干跑 → 真投（会自动跳过台账里已投过的）
python -m bosskit pending --run-dir <run_dir> --limit 3
python -m bosskit apply   --run-dir <run_dir> --limit 3 --name "张三"
python -m bosskit apply   --run-dir <run_dir> --limit 3 --name "张三" --yes
```

`apply` 内部调用 boss-crawler-skill 的 `scripts/deliver/apply.py`，把 `--only` 算好再执行；结束后自动把 `apply_log.json` 收进台账，下一轮 `pending` 就不会再出现这些岗位。

## 招呼语长什么样

**Before**（典型 AI 生成，和平台自动招呼撞车）：

> 您好，我是某大学软件工程 2027 届本科生，方向为 AI Infra，熟悉 Ascend C 算子开发……已附简历，方便看一下吗？

**After**（补充体，紧跟在平台自动招呼后面）：

> 补充：Ascend C 算子 + ATC 量化，在 Atlas 200DK/800 上跑通过端到端推理。看到岗位在招 LLM Gateway 方向，算子与推理部署这块我能直接上手。团队现在更偏路由还是推理优化？已附简历，方便看下吗？

规则全部在 [`prompts/greeting_humanized.st`](prompts/greeting_humanized.st)，改文案不用改代码。

## lint 拦什么

| 类别 | 例子 | 级别 |
| --- | --- | --- |
| 开场客套 | 您好 / 我是 / 贵司 / 还招人吗 | error |
| 身份重复 | 姓名、大学、本科/硕士、2027 届 | error |
| 与自动招呼重叠 | 连续 8 字重复，或 3-gram Jaccard > 0.25 | error |
| AI 味 | 赋能、深耕、致力于、充满热情、期待您的回复 | warn |
| 结构 | 长度不在 50–160 字，或前 15 字没有数字/技术词 | warn |

输出 0–100 分，低于 70 分建议重写；退出码非 0，可以直接接在流水线里当守门员。

## 投递效率

一次真实跑批的对比（同一账号、同一网络、3 个岗位）：

| 方式 | 耗时 | 重复风险 | 备注 |
| --- | --- | --- | --- |
| 手工逐个点 | ~12 分钟 | 漏记、忘回访 | 容易点错岗位 |
| `pending` + `apply --yes` | ~2 分 40 秒 | 台账去重 | 间隔 5–8 秒，失败隔离 |

三条设计取舍：

1. **台账 key 用岗位链接**，不用公司名——同一家公司会挂多个岗，用公司名会误跳过。
2. **先干跑再真投**，干跑不碰浏览器，确认清单和招呼语长度后才加 `--yes`。
3. **失败不重试整批**：`apply.py` 单岗失败只影响自己，台账只收 `applied`，失败的下轮还能再投。

## 合规

- 只用本人账号、只读公开岗位，不绕过验证码、不伪造指纹。
- 默认干跑，真投需要显式 `--yes`；招呼语与简历内容来自真实经历，不允许编造。
- 建议每轮 3–5 家、间隔 5 秒以上；平台有风控，量大了对账号没好处。

## 目录结构

```
bosskit/
  lint.py        # 招呼语检查：身份残留 / 与自动招呼重叠 / AI 味 / 结构
  humanize.py    # 调 LLM 生成「补充体」，自动选最优变体
  ledger.py      # 投递台账：去重、入库、统计
  cli.py         # 命令行入口
prompts/
  greeting_humanized.st
tools/
  md2png.py              # 简历 Markdown → 长图 PNG（Chrome CDP）
  scraper_to_boss_csv.py # 抓取结果 → boss-crawler 可读 CSV
docs/
  design.md  efficiency.md
```

## License

MIT。仓库不包含 boss-crawler-skill 的代码，只通过命令行调用；上游许可以其仓库为准。
