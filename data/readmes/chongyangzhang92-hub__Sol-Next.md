# Sol Next

**面向下一代自主移动智能体的开源 System-0 参考实现（第一版公开测试版 · `v0.1.0-beta`）**  
*An Open-Source Reference Implementation of System-0 Autonomous Mobile Agents — First Public Beta*

[![CI](https://github.com/chongyangzhang92-hub/Sol-Next/actions/workflows/ci.yml/badge.svg)](https://github.com/chongyangzhang92-hub/Sol-Next/actions/workflows/ci.yml)
[![Rust 2024 Architecture](https://img.shields.io/badge/architecture-Rust%202024%20Native%20Kernel-dea584?style=flat-square&logo=rust&logoColor=white)](rust/sol-kernel/)
[![Release](https://img.shields.io/badge/release-v0.1.0--beta%20(Public%20Beta)-2563eb?style=flat-square)](https://github.com/chongyangzhang92-hub/Sol-Next/releases/tag/v0.1.0-beta)
[![Paper](https://img.shields.io/badge/paper-System--0%20Mobile%20Agents-4f46e5?style=flat-square)](paper/)
[![License](https://img.shields.io/badge/license-Apache--2.0-059669?style=flat-square)](LICENSE)

[English](README.en.md) · [研究论文（中/英 PDF & LaTeX）](paper/) · [学术主页](https://chongyangzhang92-hub.github.io/Sol-Next/) · [在线论文页](https://chongyangzhang92-hub.github.io/Sol-Next/paper.html) · [系统架构](ARCHITECTURE.md) · [安全说明](SECURITY.md) · [版本记录](CHANGELOG.md)

> [!TIP]
> **最佳性能与性价比体验建议**：推荐使用 **DeepSeek V4.1 Flash 官方直连 API**（Base URL：`https://api.deepseek.com/v1` · 模型 ID 请填写 **`deepseekv4.1flash`**），并将**思考强度（Thinking / Reasoning）设置为最低**，以发挥满血速度性能与最佳性价比。公开版不含任何内置密钥（BYOK），可在应用内「设置 → 模型与 API 服务商」自由配置。

---

## 致敬与致谢：献给每一位用户、谷歌生态与虚拟屏先驱

> 技术写进论文里，是公式、延迟曲线与复杂度上界；可落到每个人握在掌心的手机上，它不过是一些再平凡不过的日常——是想查一件事却不必反复等上几十秒的轻快，是不必为几句重复指令消耗高额 Token 账单的安心，是开车时轻按音量键就能安静下来的片刻，也是每一次等待语音回应时省出来的几秒钟。
>
> 我只是一名普通人，也是一名独立开发者。**Sol Next 第一版公开测试版（`v0.1.0-beta`）**走到今天，背后没有庞大的实验室或商业团队。这 15 万余行 Kotlin、Rust 2024 与 ARM64 汇编代码里的每一次重写——为了省下几毫秒与几百个 Token 逐行手写底层算子与技能编译器，为了多一分安心把支付与不可逆操作焊死在安全红线之外——背后都站着一个个真实的人。是你们在自己的主力机上愿意试一试一个还不完美的早期版本，认真截下报错、坦率指出“这里还是慢”“这里 Token 还是高”“语音停不下来”，一点点把这个朴素的想法磨成了今天可以公开接受全世界检验的样子。
>
> 代码总会迭代，基准迟早会被后来者刷新；但被普通人的真诚反馈托举过的这段路，永远值得铭记。今天把除私有 API 密钥外的全部源代码与这篇研究论文毫无保留地放进同一个开源仓库，不仅是一次 Apache-2.0 发布，更是一封诚挚的谢信：
>
> **致敬每一位用过、试过、批评过、鼓励过，以及即将翻开这段代码的人。愿技术永远安静、克制、省心，把时间真正还给生活，还给每一个正在认真过日子的人。**
>
> 同时，作为站在巨人肩膀上的后来者，谨以最谦逊的态度致敬以下给予我们深刻启发与借鉴的先驱们：
> - **致敬谷歌（Google）及 Android 开源生态**：从 Android 开放系统（AOSP）、Jetpack Compose 与 Material 3 设计体系，到 `VirtualDisplay`、Vulkan / NNAPI 端侧计算底座以及现代移动端 AI 交互范式，谷歌的工程沉淀与设计克制给予了本项目极为丰富的参考与借鉴；
> - **致敬手机后台虚拟屏执行工作的开创者——Mika 作者**：正是 Mika 作者在移动端后台隔离虚拟屏执行方向上的开创性探索，让“不打扰前台使用、在后台安静完成任务”的构想照进现实，给予了我们宝贵的路径启发；我们在深感敬佩的基础上，继续沿着 1:1 物理屏克隆与高速低耗执行方向做了后续系统性打磨；
> - **致敬开源社区与学术前辈**：感谢 Rust、Kotlin、Matcha-TTS、Vocos、Zipformer、TEN-VAD、GTCRN 及相关系统研究论文的作者与维护者。
>
> —— 重阳（Chongyang）

---

## 真机实录演示（翻页即自动播放 · 26.2 秒 · 20 步跨应用找店讲价）

> **真实 Android 手机录屏（无加速剪辑）**：指令「打开淘宝找个卖5090的商家和他讲价」→ 在 1:1 后台独立虚拟屏中直达淘宝、视觉与控件树联合精准定位（`#1..#74`）、筛选商家并进入聊天窗拟定讲价消息；遇 51,000 元交易入口与消息发送前，`SolSensitiveGuard` 默认拒绝护盾两次弹窗请求人工确认，并在未核验到新气泡时主动停机防重发。**含两次人工点击确认耗时在内，20 步复杂跨应用流程总计 26.2 秒。**

<div align="center">
  <img src="docs/media/demo/sol-next-demo-preview.gif" alt="Sol Next 26.2 秒真机实录演示（20 步淘宝找 RTX 5090 商家与讲价）" width="280" />
  <br/>
  <sub>▲ 无需点击链接，向下翻页即自动循环播放完整 26.2 秒 20 步真机过程</sub>
</div>

<details>
<summary>▶ 展开带进度条的高清原画视频播放器（可暂停 / 逐帧拖拽）</summary>

https://github.com/user-attachments/assets/4262a5d1-2993-46b8-aebd-5c29f3fddd08

</details>

<sub>备用直链：[国内高速直链播放 MP4 (760 KB)](https://webui.67-230-181-51.sslip.io/assets/sol-public/v0.1.0-beta/Sol-Next-v0.1.0-beta-demo.mp4) · [学术官网在线播放](https://chongyangzhang92-hub.github.io/Sol-Next/#demos) · [GitHub Release MP4](https://github.com/chongyangzhang92-hub/Sol-Next/releases/download/v0.1.0-beta/Sol-Next-v0.1.0-beta-demo.mp4)</sub>

---

## 一、核心竞争力：为什么执行快、为什么省 Token？

传统第一代移动 GUI 智能体普遍采用“每一步截屏 → 上传多模态大模型 → 返回点击坐标”的无状态云端串行循环。这带来两项基本约束：其一，单任务 Token 随步数 $T$ 呈 $\mathcal{O}(T^2)$ 增长，且把历史经验拼入提示词会引发**上下文膨胀**（越学越慢、越用越贵）；其二，按阿姆达尔定律，即便云端推理很快，串行 App 冷启动、截屏编码、默认系统动画与冗长 JSON 输出仍会把 10 步任务拖在 15–45 秒。

Sol Next 将工程重心全部聚焦于破解这两项根本瓶颈，给出可复现、可审计的系统解法（完整数学证明与实验数据见同仓论文 [`paper/PAPER_ZH.md`](paper/PAPER_ZH.md)）：

### 1. 越用越快、越用越省：System-0 零上下文膨胀递归技能结晶（$\Delta C_{\text{prompt}} \equiv 0$）
- **提示词外置编译（0 额外上下文膨胀）**：`RsiSkillCompiler` 将 System-2 验证成功的多步轨迹在端侧离策略蒸馏为带动态参数槽位（`{slot_0}..{slot_k}`）的确定性有限状态机，**严格存放于大模型提示词之外**——无论积累数十还是上百条技能，对 LLM 提示词的增量开销恒等于 $0$；
- **微秒级语义路由与极性/参数防错**：运行时由原生 Rust 64 维有符号 FNV-1a 路由器（`semantic_router.rs`）在 **`15–40 µs`** 内完成意图匹配，前置硬阻断开关极性反转（“打开蓝牙”绝不命中“关闭蓝牙”）与陈旧参数回放（“07:25 闹钟”绝不误用“08:15 闹钟”）；
- **亚毫秒漂移热自愈**：每一步执行前用 **`<0.1 ms`** 64 位界面骨架结构哈希核验页面状态，遇广告弹窗或 App 改版时原子熔断并交回 System-2 绕障，随后就地热修补该技能（`hotUpdateSkill`）；资金、支付、删除等不可逆动作在编译器入口即被硬性禁止进入 System-0。

### 2. 首次新任务同样快：七层关键路径延迟工程
1. **$t = 0\text{ ms}$ 原生直通与 120+ 应用并发预启动**（`SolInstantIntentLauncher`）：电量/存储/开关等原生系统查询 **`5–72 ms`** 完成；常见搜索请求 **`<250 ms`** 深链直达；复杂任务在发出首个网络请求的同一毫秒并发启动目标 App，将 1.2–2.0 s 冷启动时间掩蔽于网络 RTT 之中；
2. **Sol Micro-DSL v1.0 与 SSE 流式首步抢跑**（`SolMicroDsl` + `SolStreamActionExtractor`）：将多步 JSON 输出（~185 Tokens）压缩为分号分隔微指令（~38 Tokens，输出省 **75%–82%**），并支持 `?` 可选跳过、`||` 本地降级与 `*N` 重复；SSE 刚吐出第 1 条闭合指令即在端侧抢跑执行，与后续解码并行重叠；
3. **HTTP/3 QUIC 0-RTT 与错峰对冲竞速**（`SolMeshClient`）：Android 14+ 原生调用 `android.net.http.HttpEngine` 减少建连 RTT，并支持错峰对冲竞速降低 $P_{99}$ 网络尾延迟（额外竞速输入 Token 由 `SolTokenCostLedger` 透明记账）；
4. **一键可逆系统零动画模式 + `TimingGenome` + `ui_scroll_collect`**：自动化期间自动备份并临时关闭系统过渡动画（10 步任务净省 3.5–5.5 s，退出无损恢复），列表批量采集提速 `5×`；
5. **2,706 行手写 ARM64 汇编内核**（`simd_arm64.rs`）：1080p ROI 裁剪仅 **`0.65 ms`**（$4.80\times$），语义向量余弦加速 **$6.04\times$**，界面树剪枝与帧统计均在微秒级完成；
6. **端侧离线流式语音提速**：打开语音/电话页即并行预热 `mmap` 权重，通话静音提交降至 `380 ms`，回复前 3–10 字即触发 **`Matcha-TTS 3-Step`**（ARM64 实测 **`390 ms`** 合成 5.88 s 双语语音，`RTF = 0.066`）。

### 3. 首次新任务同样省 Token：双级级联界面树压缩
- **第一级（Rust `ui_pruner.rs`）**：原生剥离 27 类纯布局容器、丢弃不可见与密码节点并执行 24 单位空间网格去重，将原始屏幕树体积压缩 **74%–97%**；
- **第二级（Kotlin `UiTreeDiff.kt`）**：同一应用连续操作时若页面行重合率 $\ge 55\%$，仅发送新增/消失增量节点，在第一级基础上再减少 **55%–75%** 输入 Token，叠加不可变前缀 KV Cache 复用。

### 4. 核心底座：全栈 Rust 2024 原生架构（`17,531+` 行 · 零 Python）
Sol Next 将全部延迟敏感与 Token 敏感的底层算子下沉至 **Rust 2024 原生系统层**（零 GC 停顿、零解释器依赖、16KB 页对齐 JNI）：
- **端侧原生内核 `rust/sol-kernel/`（`libsol_kernel.so v600`）**：集成 `<40 µs` 64 维有符号 FNV-1a 极性安全语义路由器（`semantic_router.rs`）、`-74%–97%` 原生界面树剪枝与密码节点剔除器（`ui_pruner.rs`）、**2,706 行手写 ARM64 NEON / DotProd / I8MM / SVE2 内联汇编**（`simd_arm64.rs`）、3 个 `spirv-val` 校验的 **Vulkan 1.1 Compute Shaders**（`vulkan_compute.rs`）与 **Android NNAPI NPU** 调度器（`npu_accel.rs`）；
- **零依赖 NDK 构建工具链 `rust/sol-builder/`**：纯 Rust 标准库驱动 Android NDK 29 交叉编译 `arm64-v8a` / `x86_64` 原生库；
- **零依赖桌面 CLI 与 MCP Server `src/`**：纯 Rust 2024 实现 `sol-cli`（确定性 `--json` + FIPS 180-4 SHA-256 校验）与 `sol-mcp`（进程内 stdio JSON-RPC 2.0），全仓 **0 个 Python 文件**。

### 5. 典型 10 步跨应用任务耗时与 Token 实测对照（Android 15 ARM64）

| 阶段 / 指标 | 第一代串行云端 VLM（参考基线） | Sol Next 首跑新任务（System-1+2） | Sol Next 结晶复用（System-0） |
| :--- | :---: | :---: | :---: |
| 路由与目标 App 启动 | `1,650 ms` | `220 ms`（并发预启动掩蔽） | **`0.03 ms`**（`<40 µs` 路由） |
| 屏幕感知与树预处理 | `4,200 ms` | `140 ms`（ARM64 + Rust 剪枝） | **`1.2 ms`**（`<0.1 ms` 骨架哈希） |
| 网络建连与预填充 (TTFT) | `6,800 ms` | `1,120 ms`（HTTP/3 + 树压缩 + 竞速） | **`0 ms`**（零云端请求） |
| 动作输出解码 | `7,400 ms` | `680 ms`（Micro-DSL 省 80%） | **`0 ms`**（参数槽确定性绑定） |
| 端侧执行、动画与弹窗处理 | `8,350 ms` | `1,660 ms`（零动画 + 抢跑 + 本地容错） | **`143.8 ms`**（`TimingGenome`） |
| **端到端总耗时** | **`28.4 s`** | **`3.82 s`**（提速 **$7.4\times$**） | **`0.145 s`**（提速 **$195.9\times$**） |
| **总计云端 Token 消耗** | `~28,000 Tokens` | `~2,600 Tokens`（省 **$90.7\%$**） | **`0 Tokens`**（省 **$100\%$**） |

---

## 二、Sol Next 日常都能做什么？

Sol Next 是一款运行于 Android 10–16 设备（当前不支持鸿蒙系统）的开源 AI 个人助手与自主操作智能体，将**高速跨应用办事、日常问答与多模态阅读、全离线低延迟语音、免看屏通知播报、AI 电话辅助与开放模型工作室**整合在同一原生 Material 3 客户端中：

| 能力模块 | 日常可以做什么 | 速度与省 Token 支撑机制 |
| :--- | :--- | :--- |
| **1. 后台跨应用办事（任务模式）** | 查订单物流、跨平台比价整理、设置闹钟/日程、切换系统设置、微信辅助发消息（高危操作强制二次确认） | System-0 零 Token 技能复用 + 1:1 物理屏克隆后台独立虚拟屏（`0.0 px` 漂移） |
| **2. 日常问答与多模态理解（对话模式）** | 文本问答、相册图片理解（端侧 ML Kit 中英 OCR）、文档/代码导入阅读、联网调研与自定义 `@智能体` | 开放协议模型网关 + 不可变前缀 KV Cache 复用 + 本地 AES-256 长期记忆 |
| **3. 全离线低延迟语音交互与 AI 电话** | 无需配置云端语音 API 即可实时语音对话、通讯录拨号、来电代接、通话中暗语传话与通话纪要归档 | `GTCRN` 降噪 + `TEN-VAD 16 ms` + `X-ASR 160 ms` + `Matcha-TTS 3-Step`（`390 ms` 零拷贝 `mmap`） |
| **4. 免看屏通知语音朗读** | 开车、骑行或休息时自动语音播报来信；支持勿扰遵循、仅耳机/车载蓝牙、隐藏验证码与银行卡、关键词屏蔽 | 临时 `MediaSession` 音量键首按 `~1 ms` 静音 + 摇晃/挥手即停（空闲 0 传感器耗电） |
| **5. 开放模型与网关工作室** | 自由接入 Sub2API、New API / One-API、DeepSeek、OpenRouter、OpenAI（含 Responses API）、Anthropic、Ollama | 保留接口地址与密钥**一键只换模型名**、实时拉取 `/v1/models`、余额探活与深链导入 |
| **6. 本地长期记忆与桌面 MCP 协同** | 记录个人偏好、地址与定时例程；通过零依赖 Rust CLI 与 stdio MCP Server 从电脑端调用手机能力 | Android Keystore `AES-256-GCM` 硬件加密 + `sol-cli` / `sol-mcp` |

---

## 三、生活常用真实场景演示

### 场景 1：高频跨应用搜索与日常系统指令（越用越快、0 Token 复用）
> **示例 A（首次探索 → 自动泛化结晶）**：首次说「去淘宝搜降噪耳机，按销量排序」→ $t=0\text{ ms}$ 深链并发预启动，双级界面树压缩省 **90.7% Token**，`RsiSkillCompiler` 后台离策略自动提取参数模板 `去淘宝搜{slot_0}，按销量排序`；下次说「去淘宝搜机械键盘，按销量排序」直接命中参数化 System-0 模板，**0 LLM Token、毫秒级完成**。  
> **示例 B（原生零界面指令）**：「查看手机电量和剩余存储」「打开勿扰模式」「新建明早 7:30 闹钟」→ **`5–72 ms`** 直接通过 Android 原生接口完成，无需截屏与大模型推理。

### 场景 2：1:1 后台独立虚拟屏自动办事，不霸占主屏
> **日常指令**：「在后台帮我查一下电商订单物流并整理成列表」
>
> 以物理主屏 1:1 几何参数（`0.0 px` 偏移）在后台独立虚拟屏中静默执行跨应用流程，可随时折叠查看进度或切回主屏继续浏览与处理其他事务。

<div align="center">
<table>
  <tr>
    <td align="center" width="50%"><img src="docs/media/v920/01-home-light.png" alt="Sol Next 原生 Material 3 对话与任务主界面" width="210"/><br/><sub>原生 Material 3 对话与任务入口</sub></td>
    <td align="center" width="50%"><img src="docs/media/v930/final_06_light_expanded_pip.png" alt="Sol Next 1:1 后台虚拟屏与控制中心" width="210"/><br/><sub>1:1 后台独立虚拟屏与硬件算力状态</sub></td>
  </tr>
</table>
</div>

### 场景 3：开车 / 骑行免看屏通知语音播报，首按音量键 `1 ms` 静音
> **日常使用**：通勤或开车时自动朗读微信/快递/日程通知，自动屏蔽验证码与银行卡敏感信息；不想听时**轻按一下音量键、摇晃手机或挥手遮挡听筒即可瞬间停播**（空闲期不监听传感器，零额外耗电）。

<div align="center">
<table>
  <tr>
    <td align="center" width="50%"><img src="docs/media/v931/voice_readout_controls.png" alt="通知语音朗读设置面板" width="210"/><br/><sub>勿扰遵循、仅耳机/车载蓝牙、隐私脱敏与关键词屏蔽</sub></td>
    <td align="center" width="50%"><img src="docs/media/v931/volume_key_instant_stop.png" alt="音量键首按 1ms 即停实测" width="210"/><br/><sub>音量键 / 耳机线控首按 ~1 ms 静音，不误调媒体音量</sub></td>
  </tr>
</table>
</div>

### 场景 4：全离线低延迟语音对话与 AI 智能电话辅助
> **日常使用**：快递/外卖/骚扰电话来电代接、通讯录拨号、通话中暗语传话与通话摘要归档；端侧离线 `X-ASR 160 ms` + `Matcha-TTS 3-Step`（`390 ms`，`RTF = 0.066`）并行预热，回复前 3–10 字即边生成边播报，无需配置任何云端语音接口。

<div align="center">
<table>
  <tr>
    <td align="center" width="33%"><img src="docs/media/v920/05-ai-call-dial.png" alt="AI 智能电话拨打与暗语传话" width="195"/><br/><sub>选联系人拨号 · 通话中暗语传话</sub></td>
    <td align="center" width="33%"><img src="docs/media/v920/06-ai-call-answer.png" alt="AI 智能电话来电代接策略" width="195"/><br/><sub>来电自动代接 · VIP 直通策略</sub></td>
    <td align="center" width="33%"><img src="docs/media/v911/06-live-realtime-voice.png" alt="全屏端侧离线实时语音" width="195"/><br/><sub>全离线实时语音对话（390 ms 合成）</sub></td>
  </tr>
</table>
</div>

### 场景 5：模型与网关工作室（Sub2API / New API / 一键只换模型名）
> **日常与开发者高频使用**：原生预设 Sub2API、New API / One-API、DeepSeek、OpenRouter、OpenAI Responses API 与本地 Ollama；在顶部模型菜单可直接**保留当前接口地址与密钥，一键只换模型名称**，并支持拉取远程 `/v1/models` 与余额探活。

<div align="center">
<table>
  <tr>
    <td align="center" width="33%"><img src="docs/media/v940/01_settings_hub.png" alt="六分区设置中心" width="195"/><br/><sub>六分区设置中心与实时状态</sub></td>
    <td align="center" width="33%"><img src="docs/media/v940/02_model_studio_sub2api.png" alt="Sub2API 与 New API 模型工作室" width="195"/><br/><sub>Sub2API / New API 深度适配</sub></td>
    <td align="center" width="33%"><img src="docs/media/v940/03_quick_model_switch.png" alt="一键只换模型名称" width="195"/><br/><sub>保留地址密钥 · 一键只换模型名</sub></td>
  </tr>
</table>
</div>

---

## 四、配套学术论文（同仓开源 · `paper/`）

> **《面向下一代自主移动智能体的 System-0 架构：零上下文膨胀递归技能结晶与亚秒级原生端侧执行》**  
> *System-0 Autonomous Mobile Agents: Sub-Second Execution via Zero-Context-Bloat Recursive Skill Crystallization and Bare-Metal On-Device Compilation*  
> 作者：**重阳（Chongyang）** · 2026 年 11 月 · Apache-2.0

| 论文文件 | 说明 |
| :--- | :--- |
| [`paper/PAPER_ZH.md`](paper/PAPER_ZH.md) · [`中文完整 PDF`](paper/System0_Autonomous_Mobile_Agents_Chongyang_2026_ZH.pdf) | 完整中文长篇学术论文（约 2.3 万字：六大设计公理、七大定理证明、七层关键路径延迟拆解、齐普夫摊销表与威胁防御矩阵） |
| [`paper/PAPER_EN.md`](paper/PAPER_EN.md) · [`English Full PDF`](paper/System0_Autonomous_Mobile_Agents_Chongyang_2026.pdf) | Full English research monograph (7,400+ words) & camera-ready PDF |
| [`paper/main.tex`](paper/main.tex) · [`在线论文页`](https://chongyangzhang92-hub.github.io/Sol-Next/paper.html) | 双栏 LaTeX 源码与 GitHub Pages 学术阅读页 |

---

## 五、开源代码结构与开发者本地复现

本仓库公开除私有 API 密钥与签名证书之外的全部源码，**0 个 Python 文件、0 硬编码私密密钥**，386 项跨语言自动化测试（`sol-core` 180 + `app` 143 + `sol-kernel` 53 + `sol-world-rs` 6 + `sol-next-tools` 4）全量通过：

```text
Sol-Next/
├── app/                     # Android 客户端（Jetpack Compose Orbit UI、离线语音、电话、1:1 后台虚拟屏、OTA）
├── sol-core/                # 纯 Kotlin 核心运行时（TriSystemOrchestrator、RsiSkillCompiler、SolMicroDsl、UiTreeDiff、SolProviderGateway）
├── rust/
│   ├── sol-kernel/          # Rust 2024 16KB JNI 内核（2,706 行 ARM64 SIMD 汇编、3 个 Vulkan Compute Shaders、NNAPI、语义路由、树剪枝）
│   └── sol-builder/         # 零依赖 Rust 2024 NDK 交叉编译工具链（开源构建自动采用空保险库桩）
├── src/                     # 零依赖 Rust 2024 桌面 CLI（sol-cli）与 stdio MCP Server（sol-mcp）
├── paper/                   # 中/英完整学术论文 Markdown、LaTeX 与排版 PDF
├── scripts/                 # 可选离线语音权重拉取脚本（fetch-voice-models.sh）
└── .github/workflows/ci.yml # Kotlin + Rust + 零密钥/零 Python 纯度自动化 CI
```

### 从源码编译与运行测试（开箱即用）

环境依赖：JDK 17、Android SDK（API 36）+ NDK `29.0.13846066`、Rust 2024（`rustup target add aarch64-linux-android x86_64-linux-android`）。

```bash
git clone https://github.com/chongyangzhang92-hub/Sol-Next.git
cd Sol-Next

# 1. 运行全部 Kotlin 核心与 Android 单元测试，并自动交叉编译 Rust JNI 内核与 Debug APK
./gradlew :sol-core:test :app:testDebugUnitTest :app:assembleDebug

# 2. 运行 Rust 2024 原生内核与 CLI / MCP 单元测试并构建原生工具
cargo test --manifest-path rust/sol-kernel/Cargo.toml
cargo test && cargo build --release --bins
```

> 可选离线语音模型：由于 `X-ASR` 单个权重文件（148 MB）超过 GitHub 100 MB 单文件上限，Git 源码库默认不含 ~295 MB 二进制模型（不影响编译与运行，将自动回退系统语音）。如需本地打包完整离线语音，请先执行 `./scripts/fetch-voice-models.sh` 再编译；下方第一版公开测试版 APK 已内置完整离线语音模型。

---

## 六、第一版公开测试版下载与校验（`v0.1.0-beta`）

> 本公开测试版不包含任何硬编码私有 API 密钥，安装后可在「设置 → 模型与 API 服务商」中配置自己的 DeepSeek、OpenAI、Anthropic、Sub2API、New API 或本地 Ollama 密钥使用。作为第一版公开测试版，欢迎通过 [GitHub Issues](https://github.com/chongyangzhang92-hub/Sol-Next/issues) 反馈任何机型适配或边界问题。

- **GitHub Release**：[`v0.1.0-beta（第一版公开测试版）`](https://github.com/chongyangzhang92-hub/Sol-Next/releases/tag/v0.1.0-beta)（含 `arm64` / `universal` APK、`SHA256SUMS.txt` 与中英文论文 PDF）
- **直接下载**：[ARM64 APK (GitHub)](https://github.com/chongyangzhang92-hub/Sol-Next/releases/download/v0.1.0-beta/Sol-Next-v0.1.0-beta-arm64.apk) · [ARM64 APK (国内镜像)](https://webui.67-230-181-51.sslip.io/assets/sol-public/v0.1.0-beta/Sol-Next-v0.1.0-beta-arm64.apk) · [Universal APK (GitHub)](https://github.com/chongyangzhang92-hub/Sol-Next/releases/download/v0.1.0-beta/Sol-Next-v0.1.0-beta-universal.apk)

```text
Signing Cert SHA-256:
d7a6fed0ff42843a20329944f2b1741060048610546df6cf2ad8179cfe335478

APK SHA-256 (v0.1.0-beta · First Public Beta):
34223166ae4d006c4f23971d30c6c6932917f0bba51bff462c90cf881d1f124f  Sol-Next-v0.1.0-beta-arm64.apk       (352201275 bytes)
711dbc34e8028d94d8a59e63c622aedc6eb9615f1f9529ee2042466e963254ab  Sol-Next-v0.1.0-beta-universal.apk   (392765319 bytes)
```

---

## 引用格式与开源协议

```bibtex
@article{chongyang2026system0mobile,
  title   = {System-0 Autonomous Mobile Agents: Sub-Second Execution via Zero-Context-Bloat Recursive Skill Crystallization and Bare-Metal On-Device Compilation},
  author  = {Chongyang},
  year    = {2026},
  month   = {November},
  note    = {Sol Next v0.1.0-beta Open-Source Project (Apache-2.0)},
  url     = {https://github.com/chongyangzhang92-hub/Sol-Next}
}
```

- **作者**：重阳（Chongyang） · **开源协议**：[Apache License 2.0](LICENSE) · [NOTICE](NOTICE) · [CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md)
- **多语言导览**：**简体中文** · [English](README.en.md) · [繁體中文](docs/i18n/README.zh-TW.md) · [日本語](docs/i18n/README.ja.md) · [한국어](docs/i18n/README.ko.md) · [Español](docs/i18n/README.es.md) · [Français](docs/i18n/README.fr.md) · [Deutsch](docs/i18n/README.de.md) · [更多语言](docs/i18n/)
