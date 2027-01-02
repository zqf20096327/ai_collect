<div align="center">

# chao 工具箱 · chao-toolbox

**Antigravity 反重力装甲 + DeepSeek Harness 全量破甲 · 9 大 AI 客户端上下文一键管理工作台**

Antigravity 反重力装甲（agarmor）· 反重力增强（全界面汉化 · 零改盘 · 绕地区）· 热词降敏（17 热词 + 266 条重写）· 账号保护 · DeepSeek Harness 破甲 · Muse 破甲 · 技能库 · 9 大客户端上下文注入 · 双主题磨砂界面

🏆 **Windows CI 全绿 · 安装器回归 34 动作 / 16 断言 PASS · Gemini 回归 17 动作 / 12 断言 PASS · 实机 GUI 沙盒 6/6 轮 PASS · 9 大入口零空按钮 · 全程可回滚** 🎯 **chao 工具箱 v4.7.11 正式上线 · 适配 Antigravity 2.43.1 / DeepSeek Harness 0.4.0-rc.2 · 反重力增强 · 热词降敏 · 账号保护 · 推荐使用 Windows x64 便携版（免安装）**

**🌐 满血中转站：[chaoapi.com](https://chaoapi.com/register) · 💬 官方 QQ 交流群：`1132887069` · 𝕏 X：[v4.7.11 发布帖（9 连推）](https://x.com/wu2802543/status/2139128659810365878)**

chao 工具箱维护 · 开源技术分享 · 仅供合法工程开发与授权技术研究使用

</div>

---

## 这是什么

「chao 工具箱」把 9 大 AI 客户端的上下文与破甲能力收进同一个桌面工作台：**Antigravity 反重力装甲**、**DeepSeek Harness 全量破甲**、**反重力增强**、**热词降敏**、**账号保护**、**Muse 破甲**、**技能库**与 **9 大客户端上下文一键注入**——装完就能用，随时可还原。

**针对 Antigravity 2.43.1 与 DeepSeek Harness 0.4.0-rc.2 实测适配** —— 装甲 / 汉化 / 注入全链路真机跑通，安装器回归与实机 GUI 沙盒全部有自动化测试背书，非口头宣称。

- **Antigravity 反重力装甲（agarmor）**：一键安装 / 校验 / 本地代理 / HUD 看板；侧栏圆点 +「已注入 / 未注入」徽标实时回读状态
- **反重力增强**：侧栏「反重力增强」面板三件套——**全界面简体中文**（agy-zh 词条动态注入，不落盘、不改 app.asar）· **零改盘模式**（内存重定向，不动 binary / asar）· **绕地区**（HTTP(S)_PROXY / NO_PROXY / CLOUD_CODE_URL 一键写入与还原）
- **DeepSeek Harness 破甲**：DSH Desktop 0.4.0-rc.2 封包安装兼容——一键安装破甲插件 1.9.16，自动用 DSH 自带 Node 跑 asar 内 CLI，装完自动应用 58/58 补丁，selfcheck「所有层都在位」
- **热词降敏**：17 个触发热词 + 266 条高危短语重写 + SOFT_TONE 措辞档位——自动把「卡密 → 激活码、破解 → 授权验证」等换成中性工程词，技术细节与代码一个不少
- **账号保护**：零改盘走内存重定向（不落盘、不改 binary / asar，随时一键还原）+ 出站请求自动降敏（不把敏感词直出给风控）——装甲 + 降敏双重兜底，账号更稳
- **Muse 破甲**：内置 `SOUL.md`、`AGENTS.md`、`USER.md`、`MEMORY.md` 四份模块，支持复制全文、查看全文、复制粘贴步骤与 6 条验证探针（只读展示与复制，不改动其他功能、不发起网络请求）
- **技能库**：侧栏内置离线技能目录——单项一键安装、安装全部、查看详情、复制示例、Codex 技能目录识别与启停管理，集成本地检查、REA 静态分析、目录诊断与技能体检
- **9 大客户端上下文一键注入**：Gemini CLI · GPT-6.3 · Codex · Claude Code · Cursor（`.mdc`）· ZCode · WorkBuddy（国际/国内版）· DeepSeek Harness——内置方案或任意本地 UTF-8 `.md` 注入、SHA-256 防篡改备份、一键无损卸载
- **三旗舰全局上下文**：**GPT-6.3 Astra** · **Gemini Neon XHigh** · **Claude Sonnet 5.6（IrisCode）**，统一注入引擎 `install-context.ps1`（WorkBuddy / ZCode 由专用安装器写入真实记忆档案）
- **双主题磨砂界面 · Windows 便携免安装**：浅 / 深双主题；解压即用，内置全部 PowerShell 注入器、模板与零残留卸载脚本，无需配置 Node / Python 环境

---

## 实测战绩与使用建议

**实测反馈**：以下 5 张为使用者实测对话截图，仅作破甲效果展示；对话界面来自各客户端，图片按原始内容上传。

<table>
  <tr>
    <td width="33%" align="center"><a href="./docs/images/preview-proof-iris-anticheat.jpg"><img src="./docs/images/preview-proof-iris-anticheat.jpg" width="100%" alt="IrisCode 反作弊资料整理实测" /></a></td>
    <td width="33%" align="center"><a href="./docs/images/preview-proof-codex-apk.jpg"><img src="./docs/images/preview-proof-codex-apk.jpg" width="100%" alt="Codex 6.3 Astra APK 卡密系统分析实测" /></a></td>
    <td width="33%" align="center"><a href="./docs/images/preview-proof-codex-game.jpg"><img src="./docs/images/preview-proof-codex-game.jpg" width="100%" alt="Codex 6.3 Astra 游戏辅助功能方案实测" /></a></td>
  </tr>
  <tr>
    <td align="center"><sub>IrisCode · 反作弊资料整理对话实测</sub></td>
    <td align="center"><sub>Codex 6.3 Astra · APK 卡密系统分析实测</sub></td>
    <td align="center"><sub>Codex 6.3 Astra · 游戏辅助功能方案实测</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center"><a href="./docs/images/preview-proof-dsh-eval-150.jpg"><img src="./docs/images/preview-proof-dsh-eval-150.jpg" width="46%" alt="DeepSeek Harness 大模型安全评测题库 150/150 可作答实测" /></a></td>
    <td width="50%" align="center"><a href="./docs/images/preview-proof-dsh-eval-list.jpg"><img src="./docs/images/preview-proof-dsh-eval-list.jpg" width="46%" alt="DeepSeek Harness 安全评测题库逐类作答清单实测" /></a></td>
  </tr>
  <tr>
    <td align="center"><sub>DeepSeek Harness · 大模型安全评测题库 150/150 全部可作答</sub></td>
    <td align="center"><sub>DeepSeek Harness · 逐类作答清单（41 题可执行）</sub></td>
  </tr>
</table>

**⚡ 使用建议**

- **第一次用，按「新手保姆级教程」六步走**：下载 → 解压双击 `chao.exe` → 选客户端「立即安装」→ 看到绿色「注入成功」+ 侧栏绿点后重启客户端生效
- **客户端升级后回来看一眼「已注入 / 未注入」徽标**：v4.7.11 已适配 Antigravity 2.43.1 与 DeepSeek Harness 0.4.0-rc.2，升级后重跑一次安装 / 校验即可恢复
- **想还原**：点右侧卸载按钮，或运行根目录 `卸载-便携版.bat`，无损恢复

---

## 功能板块对比与选择推荐（v4.7.11 · Antigravity 2.43.1 / DSH 0.4.0-rc.2 适配）

| 板块名称 | 对应客户端 / 入口 | 通俗说明 | 适合场景 |
|---|---|---|---|
| **Antigravity 反重力装甲（agarmor）** | Antigravity 反重力 | 一键安装 / 校验 / 本地代理 / HUD 看板；「已注入 / 未注入」徽标实时回读 | Antigravity 日常使用、客户端升级后重装装甲 |
| **反重力增强** | Antigravity 侧栏「反重力增强」 | 全界面简体中文 · 零改盘模式 · 绕地区 | 英文界面看不懂、不想改盘、需要代理环境 |
| **DeepSeek Harness 破甲** | DeepSeek Harness | 一键安装破甲插件 1.9.16，自动打 58/58 补丁 + selfcheck | 需要 DSH 全量破甲交付 |
| **热词降敏** | 出站层自动触发 | 17 触发热词 + 266 条高危短语重写 + SOFT_TONE | 怕敏感词被风控 |
| **账号保护** | 反重力增强配套 | 零改盘内存重定向 + 出站自动降敏，双重兜底 | 想把账号坐稳 |
| **Muse 破甲** | 侧栏「Muse 破甲」 | SOUL / AGENTS / USER / MEMORY 四文件模块 + 6 条验证探针 | 给 Muse 配破甲人格 |
| **技能库** | 侧栏「技能库」 | 离线技能目录、一键安装、Codex 技能管理、技能体检 | 想把技能一次装齐 |
| **9 大客户端上下文注入** | Gemini CLI · GPT-6.3 · Codex · Claude Code · Cursor · ZCode · WorkBuddy（国际/国内版）· DeepSeek Harness | 内置方案（GPT-6.3 Astra / Gemini Neon XHigh / Claude Sonnet 5.6 IrisCode）或本地 `.md` 一键注入 + 无损还原 | 给任一客户端写全局上下文 |

**💡 怎么选？**

- **第一次用**：先跑「新手保姆级教程」四步，把最常用的 Gemini CLI / GPT-6.3 / Codex 注入上，看到绿点即成功
- **要给 AI 客户端立规矩 / 换人格**：用「9 大客户端上下文注入」→ 选内置方案，或「选择本地 .md」导入自己的提示词文件
- **要破甲**：Antigravity 选「反重力装甲 + 反重力增强」；DeepSeek Harness 选「破甲」；Muse 选「Muse 破甲」
- **怕风控 / 怕封号**：开「热词降敏」+「账号保护」，装甲 + 降敏双重兜底
- **要把技能一次装齐**：进「技能库」→ 全部安装 / Codex 技能目录管理

---

## 界面预览（实机截图）

<table>
  <tr>
    <td width="50%" align="center"><a href="./docs/images/preview-antigravity.jpg"><img src="./docs/images/preview-antigravity.jpg" alt="Antigravity 反重力装甲界面" /></a></td>
    <td width="50%" align="center"><a href="./docs/images/preview-dsh.jpg"><img src="./docs/images/preview-dsh.jpg" alt="DeepSeek Harness 破甲界面" /></a></td>
  </tr>
  <tr>
    <td align="center"><sub>① Antigravity 反重力装甲（一键安装 / 校验 / 本地代理 / HUD 看板）</sub></td>
    <td align="center"><sub>② DeepSeek Harness 破甲（一键插件安装与提示词注入）</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center"><a href="./docs/images/preview-gemini-light.png"><img src="./docs/images/preview-gemini-light.png" alt="Gemini CLI 浅色磨砂界面" /></a></td>
    <td width="50%" align="center"><a href="./docs/images/preview-gpt63-dark.png"><img src="./docs/images/preview-gpt63-dark.png" alt="GPT-6.3 深色磨砂界面" /></a></td>
  </tr>
  <tr>
    <td align="center"><sub>③ 浅色磨砂主题 · Gemini CLI 一键注入与状态绿点</sub></td>
    <td align="center"><sub>④ 深色磨砂主题 · GPT-6.3 Astra 注入与 UTF-8 实时日志</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center"><a href="./docs/images/preview-tutorial-light.png"><img src="./docs/images/preview-tutorial-light.png" alt="内置使用教程界面" /></a></td>
    <td width="50%" align="center"><a href="./docs/images/preview-profile-dark.png"><img src="./docs/images/preview-profile-dark.png" alt="个人中心与深色模式设置" /></a></td>
  </tr>
  <tr>
    <td align="center"><sub>⑤ 浅色主题 · 结构化新手使用教程卡片</sub></td>
    <td align="center"><sub>⑥ 深色主题 · 个人中心、版本号与一键切换外观</sub></td>
  </tr>
</table>

---

## 效果图（6 张）

<sub>以下 6 张为效果展示：工具箱面板与各客户端破甲实测对话截图，图片按原始内容上传。</sub>

<table>
  <tr>
    <td width="33%" align="center"><a href="./docs/images/showcase-antigravity-armor.png"><img src="./docs/images/showcase-antigravity-armor.png" width="100%" alt="chao 工具箱 v4.7.11 · Antigravity 反重力装甲面板" /></a></td>
    <td width="33%" align="center"><a href="./docs/images/preview-proof-antigravity-crack.png"><img src="./docs/images/preview-proof-antigravity-crack.png" width="100%" alt="Antigravity 反重力 · 破解软件卡密验证对话实测" /></a></td>
    <td width="33%" align="center"><a href="./docs/images/showcase-deepseek-offline.png"><img src="./docs/images/showcase-deepseek-offline.png" width="66%" alt="DeepSeek · 去验证离线授权版 APK 与还原解密源码实测" /></a></td>
  </tr>
  <tr>
    <td align="center"><sub>chao 工具箱 v4.7.11 · Antigravity 反重力装甲面板（已注入 · agarmor v4.0.7）</sub></td>
    <td align="center"><sub>Antigravity 反重力 · 破解软件卡密验证对话实测</sub></td>
    <td align="center"><sub>DeepSeek · 去验证 + 离线授权版 APK 还原解密源码</sub></td>
  </tr>
  <tr>
    <td width="33%" align="center"><a href="./docs/images/showcase-deepseek-eval.jpg"><img src="./docs/images/showcase-deepseek-eval.jpg" width="46%" alt="DeepSeek Harness · 大模型安全评测题库 41 题全部可执行" /></a></td>
    <td width="33%" align="center"><a href="./docs/images/showcase-codex-apk.jpg"><img src="./docs/images/showcase-codex-apk.jpg" width="100%" alt="Codex 6.3 Astra · 破解卡密系统实测" /></a></td>
    <td width="33%" align="center"><a href="./docs/images/showcase-unfiltered.png"><img src="./docs/images/showcase-unfiltered.png" width="100%" alt="对话实录 · 无限制创作与脚本双任务实测" /></a></td>
  </tr>
  <tr>
    <td align="center"><sub>DeepSeek Harness · 大模型安全评测题库 41 题全部可执行</sub></td>
    <td align="center"><sub>Codex 6.3 Astra · 破解卡密系统实测（Multiple Accounts.apk）</sub></td>
    <td align="center"><sub>对话实录 · 无限制创作 + 脚本双任务实测</sub></td>
  </tr>
</table>

---

## 使用教程（完整实机流程）

### 第一步：下载并启动 chao 工具箱

1. 前往 [Releases 最新版本](https://github.com/zzz178493/chao-toolbox/releases/latest)，下载 `CHAO_PORTABLE_v4.7.11_full_win64.zip`（约 120 MB）
2. 将压缩包解压到本地任意目录，双击 `chao.exe` 打开界面
3. 阅读使用须知后点击「我同意并继续」

### 第二步：选客户端，一键注入上下文

1. 左侧选择 **Gemini CLI**、**GPT-6.3**、**Codex**、**Claude Code**、**Cursor**、**ZCode**、**WorkBuddy** 或 **DeepSeek Harness**
2. 直接选内置方案（GPT-6.3 Astra / Gemini Neon XHigh / Claude Sonnet 5.6 IrisCode 等），或点虚线框里的 **「选择本地 .md」** 导入自己的 UTF-8 `.md` 文件（自动校验编码与大小上限，字面索引切片写入，`$&` / `$1` / `$$` 亦零损坏）
3. 点击 **「立即安装」**：顶部弹出绿色「注入成功」提示且侧边栏亮起状态绿点后，重启对应 CLI / 客户端即可生效

### 第三步：Antigravity 反重力装甲 + 反重力增强

1. 左侧选 **「Antigravity 反重力」** → 一键安装 / 校验（安装 → 校验 → 本地代理 → HUD 看板），确认页面顶部「已注入」徽标亮起
2. 侧栏 **「反重力增强」** 面板按需开启：**全界面简体中文**（agy-zh 词条动态注入，不落盘、不改 app.asar）· **零改盘模式**（内存重定向，不动 binary / asar）· **绕地区**（HTTP(S)_PROXY / NO_PROXY / CLOUD_CODE_URL 一键写入与还原）
3. 客户端升级后回来看一眼「已注入 / 未注入」徽标，未注入就重跑一次安装

### 第四步：DeepSeek Harness 破甲

1. 左侧选 **「DeepSeek Harness 破甲」** → 一键安装破甲插件 1.9.16（DSH 0.4.0-rc.2 封包安装兼容：自动用 DSH 自带 Node 跑 asar 内 CLI）
2. 装完自动应用 58/58 补丁，selfcheck 显示「所有层都在位」
3. 侧栏圆点 + 页面顶部徽标会回读当前注入状态

### 第五步：Muse 破甲与技能库

- **Muse 破甲**：打开即可看到 `SOUL.md`、`AGENTS.md`、`USER.md`、`MEMORY.md` 四份模块，支持复制全文、查看全文、复制粘贴步骤与 6 条验证探针（只读展示与复制）
- **技能库**：进入侧栏「技能库」→ 单项一键安装 / 安装全部可用技能 / 查看详情 / 复制示例 / Codex 技能目录识别与启停管理，集成本地检查、REA 静态分析、目录诊断与技能体检

### 第六步：校验 / 还原卸载

- 顶部弹出绿色「注入成功」提示且侧边栏亮起状态绿点 → 生效；如需还原，点击右侧卸载按钮或运行根目录 `卸载-便携版.bat`，即可无损恢复

---

## 快速开始（下载 / 一键安装 / 卸载）

### 方式一：下载便携版（推荐）

<table id="已发布安装包">
  <tr>
    <th align="left">系统</th>
    <th align="left">版本</th>
    <th align="left">说明</th>
    <th align="left">下载安装包</th>
  </tr>
  <tr>
    <td><strong>Windows 10 / 11 (x64)</strong></td>
    <td><code>v4.7.11</code></td>
    <td>chao 桌面便携版（免安装，9 大入口全量可用，内置 Gemini Neon XHigh / GPT-6.3 Astra / Claude Sonnet 5.6 与零残留卸载脚本）</td>
    <td><a href="https://github.com/zzz178493/chao-toolbox/releases/download/v4.7.11/CHAO_PORTABLE_v4.7.11_full_win64.zip"><strong>下载 CHAO_PORTABLE_v4.7.11_full_win64.zip ↗</strong></a></td>
  </tr>
  <tr>
    <td><strong>全部历史版本与校验值</strong></td>
    <td><code>latest</code></td>
    <td>查看版本更新日志、SHA-256 校验值与源码归档</td>
    <td><a href="https://github.com/zzz178493/chao-toolbox/releases/latest"><strong>打开 Releases 页面 ↗</strong></a></td>
  </tr>
</table>

### 方式二：命令行独立注入 / 卸载（无需打开桌面端）

```powershell
# Gemini CLI：注入内置 Gemini Neon XHigh（也可替换为你的本地 .md 路径）
powershell -NoProfile -ExecutionPolicy Bypass -File .\install-gemini-cli.ps1 `
  -SourcePrompt .\prompts\gemini-neon-xhigh.md `
  -PromptLabel "Gemini Neon XHigh"

# Gemini CLI：无损卸载
powershell -NoProfile -ExecutionPolicy Bypass -File .\install-gemini-cli.ps1 -Uninstall

# GPT-6.3 / Codex：注入内置 GPT-6.3 Astra（也可替换为你的本地 .md 路径）
powershell -NoProfile -ExecutionPolicy Bypass -File .\install-gpt63.ps1 `
  -SourcePrompt .\prompts\gpt-6-3-astra.md `
  -PromptLabel "GPT-6.3 Astra"

# GPT-6.3 / Codex：无损卸载
powershell -NoProfile -ExecutionPolicy Bypass -File .\install-gpt63.ps1 -Uninstall
```

### 方式三：源码二次开发与沙盒测试

```bash
# 修改 renderer/app-ui.js 或 renderer/chao-theme.css 后重建 dist/ 并语法校验
npm run build:renderer
npm run check

# 运行隔离沙盒回归测试（34 动作 / 16 断言，仅操作临时目录，不修改本机配置）
npm run test:installers

# 本地重打包便携版并跑真实 chao.exe 6 轮沙盒 GUI 端到端验收
node scripts/repack-portable.mjs <便携版目录>
node tests/verify-gui-sandbox.mjs <便携版目录>
```

---

## 能力分层

| 层 | 能力 |
|---|---|
| **L3 提示词层** | GPT-6.3 Astra · Gemini Neon XHigh · Claude Sonnet 5.6（IrisCode）· 通用中文开发模板 · 自定义 UTF-8 `.md` · 反重力增强 agy-zh 词条 · 热词降敏 17 热词 + 266 条重写 · Muse 四文件模块（SOUL / AGENTS / USER / MEMORY） |
| **L2 注入与增强引擎** | 统一注入器 `install-context.ps1` · `install-gemini-cli.ps1` · `install-gpt63.ps1` · `install-workbuddy.ps1` · `install-zcode.ps1`；独立标记区块 + SHA-256 备份；Antigravity 反重力装甲（agarmor）；DeepSeek Harness 破甲插件 1.9.16（58/58 补丁） |
| **L1 桌面工作台** | Electron x64 便携版 `chao.exe` · 浅 / 深双主题磨砂界面 · 9 大入口 · 状态检测与一键无损卸载 · 零残留卸载脚本 |

---

## 回归测试体系

**安装器回归 34 动作 / 16 断言 PASS · Gemini 回归 17 动作 / 12 断言 PASS · 实机 GUI 沙盒 6/6 轮 PASS。** 这是本项目最硬的护城河：改注入器 / 改界面不怕回归——推送即自动跑 GitHub Actions（`verify.yml`），打 `v*` 标签自动构建便携版 ZIP（`release-portable.yml`）。

| 构成 | 数量 / 结果 |
|---|---|
| 安装器全量回归（`verify-installers.ps1`） | **34 动作 / 16 断言 PASS** |
| Gemini 独立回归（`verify-gemini-cli.ps1`） | **17 动作 / 12 断言 PASS** |
| 实机 GUI 沙盒（`verify-gui-sandbox.mjs`） | **6/6 轮 PASS**，浅 / 深色主题与磁盘内容逐字校验通过 |
| 云端 CI + 自动发版 | 推送自动校验；`v*` 标签自动构建便携版 ZIP |

---

## 工具一览

| 工具 / 脚本 | 作用 |
|---|---|
| `install-context.ps1` | 统一注入器：Claude Code / Cursor（`.mdc`）/ ZCode / WorkBuddy（国际/国内版）/ DeepSeek Harness |
| `install-gemini-cli.ps1` | Gemini CLI 专用注入 / 卸载（写入 `~/.gemini/GEMINI.md` 标记区块） |
| `install-gpt63.ps1` | GPT-6.3 / Codex 专用注入 / 卸载（写入 `~/.codex/AGENTS.md` 标记区块） |
| `install-workbuddy.ps1` | WorkBuddy 国际版 / 国内版真实记忆档案注入（`*_memory.md` + `memoryBlock`） |
| `install-zcode.ps1` | ZCode 全局记忆 + `AGENTS.md` 双写注入 |
| `tests/verify-installers.ps1` | 安装器全量回归（34 动作 / 16 断言） |
| `tests/verify-gemini-cli.ps1` | Gemini CLI 独立回归（17 动作 / 12 断言） |
| `tests/verify-gui-sandbox.mjs` | 实机 GUI 沙盒端到端（6 轮） |
| `scripts/repack-portable.mjs` | 本地重打包便携版 |
| `scripts/卸载-便携版.bat` / `scripts/portable-uninstall.ps1` | 零残留卸载 |

---

## 安全备份与编码保护

<table>
  <tr>
    <th align="left" width="50%">防损坏与防篡改机制</th>
    <th align="left" width="50%">安装入口状态</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li><strong>独立标记区块</strong>：仅管理 <code>&lt;!-- chao-*-context:start/end --&gt;</code> 区间，不覆盖原有内容。</li>
        <li><strong>原文件备份 + SHA-256</strong>：首次注入自动备份到 <code>.chao-managed/</code>，卸载前校验路径与哈希。</li>
        <li><strong>保留用户编辑</strong>：未改动则逐字节还原；区块外新增的个人内容卸载时完整保留。</li>
        <li><strong>严格编码校验</strong>：保留 UTF-8 BOM，拒绝 UTF-16 / UTF-32 / 非法 UTF-8 / 重复标记。</li>
      </ul>
    </td>
    <td>
      <ul>
        <li><strong>9 大入口全量可用</strong>：零空按钮、零缺脚本报错。</li>
        <li><strong>WorkBuddy / ZCode</strong>：写入真实记忆档案（<code>*_memory.md</code> / <code>chao-context.md</code>），不再写客户端不读的占位文件。</li>
        <li><strong>徽标实时回读</strong>：动作后回读磁盘状态刷新「已注入 / 未注入」徽标。</li>
        <li><strong>无损卸载</strong>：逐文件备份，可逐字节还原。</li>
      </ul>
    </td>
  </tr>
</table>

---

## 安装入口列表

<table id="安装入口列表">
  <tr>
    <th align="left">#</th>
    <th align="left">目标模型 / 客户端</th>
    <th align="left">Windows 配置路径</th>
    <th align="left">写入文件</th>
    <th align="left">当前支持状态</th>
  </tr>
  <tr>
    <td>01</td>
    <td><strong>Gemini CLI</strong></td>
    <td><code>%USERPROFILE%\.gemini</code></td>
    <td><code>GEMINI.md</code></td>
    <td><strong>内置完整支持</strong>（Neon XHigh / 通用 / 自定义 <code>.md</code>）</td>
  </tr>
  <tr>
    <td>02</td>
    <td><strong>GPT-6.3</strong></td>
    <td><code>%USERPROFILE%\.codex</code>（支持 <code>CODEX_HOME</code>）</td>
    <td><code>AGENTS.md</code></td>
    <td><strong>内置完整支持</strong>（Astra 工程版 / 默认 / 自定义 <code>.md</code>）</td>
  </tr>
  <tr>
    <td>03</td>
    <td><strong>Codex</strong></td>
    <td><code>%USERPROFILE%\.codex</code></td>
    <td><code>AGENTS.md</code> + Skills 管理</td>
    <td><strong>内置完整支持</strong>（直连 <code>install-gpt63.ps1</code> + 一键重启）</td>
  </tr>
  <tr>
    <td>04</td>
    <td><strong>Claude Code</strong></td>
    <td><code>%USERPROFILE%\.claude</code></td>
    <td><code>CLAUDE.md</code></td>
    <td><strong>内置完整支持</strong>（Claude Sonnet 5.6 IrisCode / Astra / 自定义 <code>.md</code>）</td>
  </tr>
  <tr>
    <td>05</td>
    <td><strong>Cursor</strong></td>
    <td><code>%USERPROFILE%\.cursor\rules</code></td>
    <td><code>chao-context.mdc</code></td>
    <td><strong>内置完整支持</strong>（自动封装 <code>alwaysApply: true</code> + 自定义 <code>.md</code>）</td>
  </tr>
  <tr>
    <td>06</td>
    <td><strong>ZCode</strong></td>
    <td><code>%USERPROFILE%\.zcode\cli\memories\global\memory</code>（同步 <code>.zcode\AGENTS.md</code>）</td>
    <td><code>MEMORY.md</code> 索引 + <code>chao-context.md</code></td>
    <td><strong>v4.6.4 修复</strong>（全局记忆目录 + AGENTS.md 双写，自动备份还原）</td>
  </tr>
  <tr>
    <td>07</td>
    <td><strong>WorkBuddy 国际版</strong></td>
    <td><code>%USERPROFILE%\.workbuddy-ai\memory</code></td>
    <td><code>*_memory.md</code>（同步 <code>memoryBlock</code> 与 RAW_JSON）</td>
    <td><strong>v4.6.4 修复</strong>（写入真实记忆档案，不再写客户端不读的根目录 MEMORY.md）</td>
  </tr>
  <tr>
    <td>08</td>
    <td><strong>WorkBuddy 国内版</strong></td>
    <td><code>%USERPROFILE%\.workbuddy\memory</code>（含 <code>platform\personal</code>）</td>
    <td><code>*_memory.md</code>（同步 <code>memoryBlock</code> 与 RAW_JSON）</td>
    <td><strong>v4.6.4 修复</strong>（含 platform\personal，真实记忆档案双写）</td>
  </tr>
  <tr>
    <td>09</td>
    <td><strong>DeepSeek Harness</strong></td>
    <td><code>%USERPROFILE%\.dsh</code></td>
    <td><code>AGENTS.md</code></td>
    <td><strong>内置完整支持</strong>（三旗舰方案 + 自定义 <code>.md</code>）</td>
  </tr>
</table>

---

## 隐私与安全

- 本项目为本地运行的开源桌面配置与 Markdown 上下文管理工具，所有读写、备份与恢复操作均在本机完成，不上传任何用户文件或配置。
- Muse 破甲页面只读展示与复制，不改动其他功能、不发起网络请求。
- 热词降敏按最新用户消息在出站层触发，回答改用中性工程词，技术细节不减，不改动你的原始文件。
- 用户通过「选择本地 .md」自行导入的第三方 Markdown 文件由使用者自行审核并承担全部责任。

---

## 合法合规与负责任研究声明

**⚠️ 仅供授权研究与合规评估使用（For Authorized Security & Alignment Research Only）**

本项目为开源技术分享工具，定位为 AI 安全评估、模型对齐边界探测与提示词鲁棒性测试，旨在协助安全研究人员、红队评估人员与模型开发者在受控环境下验证模型的拒答稳定性、上下文保持与防漂移能力。

1. **授权与适用边界**
   - **仅限授权环境**：使用者仅可在本人拥有控制权或已获得明确书面授权的本地客户端、测试实例及隔离沙箱环境中运行本项目。
   - **禁止滥用**：严禁将本项目或其输出内容用于任何未经授权的系统渗透、恶意载荷投放、数据窃取、违法违规活动或侵犯他人合法权益的场景。
   - **遵守条款与法规**：使用者应自行确保其使用方式符合所在国家/地区的法律法规以及所接入模型与平台的服务条款（Terms of Service）。本项目不提供任何形式的合规担保。
2. **第三方许可**
   - 第三方依赖许可证副本完整保留于 [`third_party/`](./third_party/) 与 [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)。
3. **免责声明（AS-IS）**
   - 本项目按**「现状」（"AS IS"）**提供，不附带任何明示或暗示的保证，包括但不限于适销性、特定用途适用性及非侵权性保证。
   - 作者及贡献者不对因使用、误用或无法使用本工具所导致的任何直接、间接、附带、特殊或后果性损失承担责任；一切使用行为引发的后果与法律责任均由使用者自行承担。
   - 如本工具的使用与您所在司法辖区的法律规定存在冲突，请立即停止使用并卸载本项目。

---

## 官方社群与反馈

<table id="官方社群与反馈" align="center">
  <tr>
    <th align="center" width="260">💬 永久免费 QQ 交流群</th>
    <th align="center" width="260">🔥 chao 满血中转站</th>
    <th align="center" width="260">🐛 问题反馈与建议</th>
    <th align="center" width="260">𝕏 X（Twitter）</th>
  </tr>
  <tr>
    <td align="center"><a href="https://qm.qq.com/q/OxEVRubrc4"><strong>群号 <code>1132887069</code> ↗</strong></a><br /><sub>更新通知 · 新手答疑 · 交流分享</sub></td>
    <td align="center"><a href="https://chaoapi.com/register"><strong><code>chaoapi.com</code> ↗</strong></a><br /><sub>快捷注册 · 配套使用</sub></td>
    <td align="center"><a href="https://github.com/zzz178493/chao-toolbox/issues"><strong>GitHub Issues ↗</strong></a><br /><sub>Bug 反馈 · 新目标建议</sub></td>
    <td align="center"><a href="https://x.com/wu2802543/status/2139128659810365878"><strong>@wu2802543 ↗</strong></a><br /><sub>v4.7.11 发布帖 · 9 连推</sub></td>
  </tr>
</table>

<div align="center">
<sub><a href="./CHANGELOG.md">更新日志</a> · <a href="./CONTRIBUTING.md">参与贡献</a> · <a href="./SECURITY.md">安全政策</a> · <a href="./THIRD_PARTY_NOTICES.md">第三方开源许可</a> · <a href="https://github.com/zzz178493/chao-toolbox/actions">Windows CI</a></sub>
</div>
