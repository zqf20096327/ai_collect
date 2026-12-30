# Home Agent · 麦克

**[查看产品介绍，试听 18 秒客厅实录](https://zhangga.github.io/home-agent/)**

**[架构设计与验收条件](docs/design.md)是本项目唯一的设计依据。** 开发前请阅读[开发手册](docs/development.md)。

Home Agent 是家庭内部使用的语音与微信协同助理，坚持**体验优先、标准实例、零正则**原则：

- **标准 SuperAgent 实例**：客厅助手「麦克」（`homeagent`）与按需启用的家庭成员个人助手均为标准 `ovsa` / SuperAgent 实例，共用同一套发行包、Skills 和 MCP 机制。
- **OpenViking 是唯一记忆系统。** 个人记忆留在个人空间。家庭共享资料、偏好、习惯与长期背景保存在麦克的家庭空间。个人助手和客厅通过 `home-mcp` 读写同一份共享资料。
- **SQLite 管理业务状态。** `home-mcp` 通过 `~/.home-agent/household.db` 管理物品位置、日程与周期提醒、课表、共享清单、成员档案和传话投递。
- **客厅语音服务**由 Mac 负责语音 I/O 和本地快指令。收音可在 XVF3800 无线阵列和 Mac 本机麦克风或耳机之间热切换。MLX/FunASR 在本地转写，声纹提供个性化标签，Kokoro MLX 或 Mac 系统语音按句合成播报。停播、5 秒内取消传话、报时、倒计时与单次闹钟、调音量和复述都在本机处理。

---

## 快速上手

### 1. 给个人微信实例挂载 `home-mcp` 并登记家庭成员

```bash
# 只为选定的已有实例挂载 home-mcp（示例实例 alice），不改变它的模型
PYTHONPATH=src .venv/bin/python -B -m home_agent.home_mcp_setup mount alice
ovsa restart alice --wait

# 登记家庭成员档案（本地持久化在 ~/.home-agent/household.db，不进 Git）
PYTHONPATH=src .venv/bin/python -B -m home_agent.home_mcp_setup upsert-member \
  --id dad --name 爸爸 --role parent --aliases "老公" --instance-id alice --voice-id B

# 查看当前成员、事实统计与实例状态
PYTHONPATH=src .venv/bin/python -B -m home_agent.home_mcp_setup status
```

### 2. 注册并启动标准麦克实例（`homeagent`）

先确认 `ovsa` 已安装并有 `~/.ov-superagent/config.json`。在仓库根目录执行下列命令。首次注册和更新已有实例任选其一。

**首次注册**需要运行时、模型和[家庭专用 OpenViking 连接文件](docs/config-guide.md#家庭共享资料连接和升级)。下面以 `codex` 为例，把「模型ID」替换成该运行时可用的模型。使用 Antigravity 时把 `codex` 换成 `agy`，从 `agy models` 选择模型。可先在注册命令末尾加 `--dry-run` 预览。

```bash
PYTHONPATH=src .venv/bin/python -B -m home_agent.home_mcp_setup setup-mike \
  --runtime codex --model "模型ID" --ov-config ~/.ov-superagent/data/homeagent/ov.conf
ovsa start homeagent
ovsa status
```

**已有麦克**先确认麦克与个人助手使用独立的 OpenViking 用户。已有家庭连接的实例可直接运行 `setup-mike` 更新 `home-voice` 和 `home-mcp`。脚本优先沿用麦克当前的运行时和实际模型，离线时沿用已保存的配置。无法确定时会提示补充参数。

```bash
PYTHONPATH=src .venv/bin/python -B -m home_agent.home_mcp_setup setup-mike --dry-run
# 确认预览后再写入，重启麦克使更新生效
PYTHONPATH=src .venv/bin/python -B -m home_agent.home_mcp_setup setup-mike
ovsa restart homeagent --wait
```

在同一运行时换模型可只传 `--model`。跨运行时切换要同时传 `--runtime` 和 `--model`。若只想挂载家庭工具，用 `mount homeagent`，不改实例配置。实例不存在或无法判断运行时时，`mount` 需要显式指定 `--runtime`。详见[配置说明](docs/config-guide.md)。

### 3. 启动 Mac 语音服务与本机管理页

```bash
./scripts/service.sh install   # 首次安装 macOS LaunchAgent
./scripts/service.sh restart   # 重启常驻语音服务
./scripts/service.sh status    # 查看服务状态与日志
```

在 Mac 上打开管理页 [http://127.0.0.1:8765/](http://127.0.0.1:8765/)：
- 查看阵列连接状态、唤醒名字、标准 `homeagent` 在线状态；
- 支持一键切换到 **Mac 本机麦克风/耳机** 和 **Mac 系统语音** 方便日常开发调试；
- 逐人登记与测试声纹（声纹仅作个性化标签，认不出时照常响应家庭提问）；
- 通过局域网手机扫码配对在客厅完成声纹登记。

### 可选接入 Home Assistant

Mac 本机管理页的「插件」可连接已有 Home Assistant，或在明确选择后通过 OrbStack 启动专用容器。默认关闭，核心语音服务无需 Docker。可检查连接、查看设备统计，按助手分别授权 `ha_status` 和 `car_status`。后者需在 HA 配置 `ha-lixiang` 并单独绑定理想 i6。已通过隔离助手查询一辆实车的电量、续航、温度和门锁记录。安装[空调只读回读扩展](docs/plugins.md#p31-空调只读回读)后，助手可分别报告空调开关、设定温度、车内温度和各自的上报时间。查车不提供定位、唤醒或控制。详见[接入、停用与验证范围](docs/plugins.md#理想-i6-只读车况)。

[前排空调控制](docs/plugins.md#p33-前排空调控制)默认关闭，支持开机（可省略温度沿用近期设温）、调温、安全关机及结果回读。需要额外的 HA 扩展和独立控制令牌，可按需同时授权客厅麦克与唯一关联成年成员的个人微信助手；每次操作采用两步口头/文字确认（支持客厅连续对话直接确认），收到车辆新上报或超时后自动通过客厅播报与车主微信推送结果。现有查车权限保持只读。

---

## 在客厅与微信试玩

- **两种问法都可以**　直接说“麦克，几点了？”，或者先叫“麦克”，听到“我在”后 6 秒内开口问“几点了？”。按管理页里保存的名字叫它即可。
- **语音调音量**　说“麦克，小声一点”“音量调到百分之六十”或“恢复默认音量”。默认 85%，晚上自动轻声。可在[播报声音](docs/admin.md#试听和调整播报声音)调整时段、比例和主动播报前的提示音。
- **没听清**　播完 12 秒内直接说“再说一遍”，之后可在 3 分钟内叫名字要求复述。只重读刚才的正式回答，传话、计时等动作不会执行第二次。
- **计时器与单次闹钟**　说“麦克，六分钟后提醒我煮蛋”“麦克，明早六点半叫我起床”。可以按名取消或调整，响铃时直接说“停”或“再睡五分钟”。在[管理页总览](docs/admin.md#计时器与闹钟)查看任务、调节独立响铃音量和渐强开关。重启后恢复未到期的任务。
- **设备自检与漏响提醒**　说“麦克，你现在正常吗？”或在 Mac 总览的「服务状态」点「自检」。[自检面板](docs/admin.md#设备与服务自检)可选择微信接收人，连续异常 5 分钟后通知，恢复再通知。错过响铃时优先在客厅补报一次，无法播报时尝试微信提醒。
- **本地报时与停播**　说“麦克，现在几点了”。正在播报时直接说“停”。
- **微信拍照收纳**　给个人助手发抽屉照片，说“这些放在阳台高柜，先列出来让我核对”。可以回“第二个不用记，第三个改为充电线，确认保存”。药盒也能拍照登记品名、规格、包装有效期和位置。见[拍照收纳与药盒](docs/admin.md#拍照收纳与药盒)。
- **快递取件**　把取件短信或截图发给微信助手，说“帮全家记下”。客厅问“麦克，今天有几个快递？”“东门驿站取件码是多少？”取完说“东门驿站的都取了”。[本机管理页](http://127.0.0.1:8765/#memory)的「快递取件」也能逐件核对。
- **微信和客厅共享资料与安排**
  - 微信里发练习照片说“整理到错题本，回家给孩子听写”，助手会把适合全家复习的题目和订正摘要记进共享资料。客厅可以问“麦克，从之前的错题本里挑几个易错字，给我听写”。
  - 也可以说“把上次那份练习共享给全家”。助手只提取指定资料中的非敏感要点。原始私聊和附件留在个人空间。想私存时说“只给我记”。在 Mac 的[家庭记忆](http://127.0.0.1:8765/#memory)里打开“共享资料”即可查看或撤回。
  - 微信里转发学校通知“周五数学考试，考后照常上课，下午三点放学”。助手核对孩子、日期和共享范围后，将明确的安排同步到家庭日程和当天课表。带物、穿着、缴费截止和接送会进入对应的早晚简报。原有课程和手动提醒保留，默认不额外推送。详见[核对学校通知](docs/admin.md#核对学校通知)。
  - 客厅说 `麦克，记一下孩子医保卡在主卧床头柜` → 微信里问个人助手 `孩子医保卡在哪儿？` 立即查到；
  - 微信里说 `买菜清单加两盒牛奶和一斤鸡蛋` → 客厅问 `麦克，买菜清单有什么？` 立即同步；
  - 支持周期提醒（如 `每周三晚上八点提醒交作业`）。
- **微信让麦克在客厅代播**
  - 给已挂载 `home-mcp` 的个人微信助手发文字或语音「帮我在客厅播报，大家吃饭啦」。麦克会用当前合成音色念出「爸爸说，大家吃饭啦」。发件人称呼来自家庭成员档案。微信语音需要有转写文字，原声不会转播。
  - 代播跟随管理页选择的输出设备。微信工具最多等 8 秒返回当前进度。只有播放器确认整条播放完成后才算成功。可追问「刚才那条播完了吗」，或在[家庭记忆](http://127.0.0.1:8765/#memory)的「传话记录」中查看结果。
  - 访客模式和免打扰期间（默认 22:00–07:00）不播。等待播放超过 30 秒会过期，喊停或断线后不会重播。
- **5 秒可取消传话与客厅兜底**：
  - 客厅说 `麦克，告诉妈妈今晚不用做饭了` → 麦克复述并在 5 秒后经收件人标准实例原生 `owner-notices` 推送至微信；期间直接说 `取消` 或 `别发了` 立即撤回；
  - 收件人无个人实例或微信投递超时时，在非免打扰时段（非 22:00–07:00）自动走客厅音箱播报兜底。
- **连续接力对话**　思考、播报和播完后 12 秒内，麦克在本机判断没叫名字的新一句话是否接着本轮问答。无关闲聊不打断，明确纠正立即改答，普通追问等当前回答播完再接，也支持直接回应助手的确认提问。家人可以接力追问。换话题时重新叫“麦克”，要停播就说“停”。[本地判断模型与使用说明](docs/admin.md#常驻唤醒)
- **理想 i6 查车与前排空调（可选插件）**　按需启用 Home Assistant 插件并绑定理想 i6 后，获准的客厅麦克或成年成员个人微信可查询电量、CLTC/WLTC 续航、温度、空调开关与设定温度及门窗状态（逐项带车辆上报时间）。另行启用前排空调控制（默认关闭）后，可在客厅或个人微信经两步确认提交开关或调温，结果确认或超时后自动客厅播报并推车主微信。见[插件使用说明](docs/plugins.md)。

---

## 开发与测试

涉及记忆、共享或存储的改动，请按[开发手册](docs/development.md)核对数据归属并运行记忆回归测试。

```bash
# 运行全部 Python 自动化测试（含 home-mcp、标准语音链路、Mac 本机音频与无线播报）
PYTHONPATH=src:tests HF_HUB_OFFLINE=1 TRANSFORMERS_OFFLINE=1 \
  .venv/bin/python -B -m unittest discover -s tests -p "test_*.py"
```

更多硬件与操作文档：
- [设计方案（唯一架构依据）](docs/design.md) · [配置与使用说明（模型 / 麦克职责 / 成员档案）](docs/config-guide.md)
- [客厅语音频道提示词](docs/home-voice-prompt.md)
- [无线播报指南](docs/wifi-playback.md) · [无线主机发现](docs/wireless-setup.md) · [USB 对照指南](docs/macbook-setup.md)
- [声纹操作指南](docs/speakers.md) · [管理页指南](docs/admin.md) · [Home Assistant 与理想 i6 插件说明](docs/plugins.md) · [本地语音合成对照](docs/local-tts-research.md)

**只提交代码、文档和虚构样例。** 本机配置、设备序列号、家庭数据库和声纹档案均不进仓库；音频仅在内存中处理不落盘。

## 开源协议

本项目基于 [Apache License 2.0](LICENSE) 开源。
