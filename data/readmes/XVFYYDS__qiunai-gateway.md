<div align="center">
  <img src="docs/icon.jpg" width="96" height="96" alt="秋奈聚合网关图标" />
  <h1>秋奈聚合网关 (Qiunai Aggregation Gateway)</h1>
  <p><strong>面向 Android 的原生独立本地 AI API 聚合网关</strong></p>
  <p>
    基于开源项目 <a href="https://github.com/yetone/magpie">yetone/magpie</a> 深度打造的原生 Android 客户端与本地核心控制台。<br />
    所有上游密钥、路由转发、请求级脱敏与插件运行均在设备本地闭环完成，零第三方中转。
  </p>
  <p>
    <a href="https://wg.dtpk.top"><strong>官方网站</strong></a> ·
    <a href="../../releases/latest"><strong>下载最新 APK</strong></a> ·
    <strong>官方 QQ 交流群：1090721552</strong>
  </p>
</div>

---

## ✨ 核心功能亮点

### 1. 统一接口 · 密钥分离 · 热切换路由
- **固定 Base URL**：客户端只需配置一次 `http://127.0.0.1:3425/v1`（开启局域网共享后可使用局域网地址）与网关签发的 `Gateway Key`。
- **密钥本地隔离**：真实上游 API Key 与插件凭据仅保存在本机应用私有目录，绝不暴露给外部客户端。
- **多协议聚合与容灾**：支持 `OpenAI` / `Anthropic` / `Gemini` 及自定义兼容上游，支持自动拉取模型列表、单供应商一键启停、模型别名热切换与备用路由故障转移。
- **供应商图标自动识别**：添加或二次编辑供应商时，支持折叠分类表单并自动查找/匹配官方图标。
- **搜索筛选与可使用模型**：供应商列表支持按名称、ID、地址、模型与状态筛选；「可使用模型」支持按模型单独勾选启用。
- **上游前置文本注入**：内置本地网关中间件，可按需开启并在每次向上游发送的文本最前面自动注入固定提示词，支持实时预览与多协议兼容。
- **插件更新检测**：自动比对已安装插件与市场版本，插件列表直接标注可更新项，支持「可更新」筛选与批量更新。
- **客户端端点发现**：自动探测本机与局域网可用网关端点并检测连通性与延迟，可固定一个端点长期使用，后续随时修改。
- **新手引导**：首次启动提供五步原生引导（启动网关 → 添加上游 → 配模型别名 → 客户端接入 → 插件使用），支持跳过与在「更多」中重新打开。

### 2. 请求级隐私脱敏（Magpie 同款规则体系）
- 发往上游模型前自动扫描并脱敏敏感信息（API Key、私钥、Token、密码、邮箱、手机号及自定义正则词条）。
- 支持按规则配置保留外形、占位替换、拦截或放行，点击脱敏记录可展开查看替换占位符、脱敏摘要、上下文片段并按需查看原值，响应返回时可自动还原。

### 3. 原生插件市场 · 内置浏览器授权
- 全原生界面浏览、搜索、筛选、查看真实插件图标并一键安装/管理 Magpie 插件。
- 支持插件与供应商**多账号管理**：可同时登录多个账号，自由切换主账号、单独启停、设置备注名及多账号调度策略。
- 内置离线/自动翻译能力（支持启动引导一键下载中英离线翻译包并实时展示进度），帮助快速理解英文插件说明与参数项。
- 内置专用授权浏览器，稳定承接 OAuth 登录回调参数，解决系统自带浏览器无法回传回调的问题。

### 4. 实时用量监控 · 悬浮监控舱 · 在线音乐库
- **多维度用量与余额趋势**：按「今天 / 7 天 / 30 天」查看请求次数、Token 消耗与供应商余额曲线，支持纯数字面板与折线图表一键切换，每条请求附带供应商图标。
- **系统级悬浮窗**：实时悬浮展示网关用量，支持直接启停网关，展开后点击外部区域自动收起。
- **内置多源在线音乐库**：悬浮窗收起状态化身精致音乐胶囊，配合主题化在线音乐库支持搜索与在线播放。

### 5. 局域网共享与账号能力
- **局域网共享**：开启后同 Wi-Fi 下的电脑、平板等设备上的 Agent / IDE 工具可直接接入手机本地网关。
- **账号与更新**：支持账号登录、QQ 绑定与实时头像同步（支持相册自定义头像）、QQ 邮箱验证码找回密码、官方公告与同签名更新提醒。
- **网络检查**：保留断网检测与异常提示；不再进行 VPN 环境检测，使用 VPN 不会拦截网关启动或自动停止网关。

---

## 📥 下载与安装

1. 前往本仓库 [**Releases 页面**](../../releases/latest) 或 [**秋奈聚合网关官网**](https://wg.dtpk.top) 下载最新正式版安装包（例如 `Qiunai-Gateway-16.apk`，版本 `4.8.1-preview`）。
2. 支持 **Android 8.0 (API 26)+**，内置 `arm64-v8a` 与 `x86_64` 双架构核心。
3. 安装后打开应用，启动本地网关核心：
   - 在 **供应商** 页面添加上游 API Key 或通过插件登录；
   - 在 **路由** 页面配置模型别名（如 `chat-default`）与备用线路；
   - 在 **密钥** 页面签发客户端访问密钥，将 `http://127.0.0.1:3425/v1` 填入你的 AI 客户端即可使用。

---

## 🧱 源码结构与脱敏说明

本仓库仅公开 **脱敏后的 Android 客户端原生源码**，不包含官网前端、服务端后台代码及任何私人密钥、签名证书（`.p12` / `.keystore`）或邮件/主机配置。

```text
app/
├── build.gradle                         # 构建配置（支持通过 qiunaiSiteUrl 注入自定义接口域名）
├── libs/                                # 本地依赖（AndroidSVG、液态玻璃组件）
└── src/main/
    ├── AndroidManifest.xml
    ├── assets/                          # 插件图标资源与第三方开源协议
    ├── res/                             # 原生界面资源、动画与图标
    └── java/app/magpie/coregateway/
        ├── MainActivity.java            # 主入口、导航与核心工作台
        ├── CoreService.java             # 本地 Magpie 前台常驻服务与局域网监听
        ├── DnsProxy.java                # 本地 SOCKS5/DNS 代理辅助
        ├── GatewayControls.java         # 网关启停、路由与控制逻辑
        ├── GatewayDesign.java           # 主题视觉、动效与组件样式
        ├── ProviderEditor.java          # 折叠式供应商编辑与图标查找
        ├── UsableModelsDialog.java      # 供应商可使用模型搜索与按需勾选
        ├── PromptInjection.java         # 上游前置固定文本注入与本地中间件同步
        ├── PrivacyPage.java             # 请求级敏感信息脱敏规则与记录
        ├── PluginSignIn.java            # 原生插件授权登录与管理
        ├── PluginAccountManager.java    # 插件与供应商多账号管理及调度策略
        ├── PluginBrowser.java           # 内置授权浏览器
        ├── PluginIcons.java             # 插件图标解析与缓存
        ├── PluginTranslation.java       # 插件说明多语言翻译
        ├── UsageChart.java              # 用量折线图与可视化
        ├── BalanceTrend.java            # 余额与用量趋势统计
        ├── OverlayService.java          # 系统悬浮窗服务
        ├── UsageOverlay.java            # 悬浮监控舱与音乐胶囊视图
        ├── MusicPage.java / OnlineMusic.java / MusicLibrary.java
        ├── AccountApi.java / AccountFlow.java / AccountScreen.java / AccountRecovery.java
        └── NetworkChecks.java           # 网络环境与连通性检测
```

---

## 🛠️ 从源码自行构建

> **关于预编译二进制文件**：因 GitHub 单文件 100 MB 限制，仓库未纳入 `app/src/main/jniLibs/` 下约 348 MB 的预编译 Magpie 与 Bun 运行时二进制文件。完整可安装的预编译 APK 请直接从 [Releases](../../releases/latest) 下载。

如需自行编译：

1. 准备 **JDK 17** 与 **Android SDK (compileSdk 36)**。
2. 从 [Magpie Releases](https://github.com/yetone/magpie/releases) 与 [Bun Releases](https://github.com/oven-sh/bun/releases) 获取对应架构二进制并放入：
   - `app/src/main/jniLibs/arm64-v8a/libmagpie_exec.so`
   - `app/src/main/jniLibs/arm64-v8a/libmagpie_bun.so`
   - `app/src/main/jniLibs/x86_64/libmagpie_exec.so`（可选，模拟器）
   - `app/src/main/jniLibs/x86_64/libmagpie_bun.so`（可选，模拟器）
3. 如需指向自定义后端地址，可在 `gradle.properties` 中设置：
   ```properties
   qiunaiSiteUrl=https://your-domain.example
   ```
4. 执行构建：
   ```bash
   ./gradlew assembleRelease
   ```

---

## 🌐 官方信息与交流

- **官方网站**：[https://wg.dtpk.top](https://wg.dtpk.top)
- **官方 QQ 交流群**：`1090721552`

## 🙏 致谢与协议

- 核心网关引擎致谢开源项目 [**yetone/magpie**](https://github.com/yetone/magpie)（MIT License）。
- 感谢 [**Bun**](https://github.com/oven-sh/bun)、[**Lobe Icons**](https://github.com/lobehub/lobe-icons) 与 [**AndroidSVG**](https://github.com/BigBadaboom/androidsvg) 等开源项目支持，相关开源协议文本均随仓库存放于 `app/src/main/assets/`。
