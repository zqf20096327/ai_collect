# 智能分类抽屉 (Smart App Drawer)

<p align="center">
  <strong>为「强迫症懒人」打造的零第三方依赖 Android 智能应用分类抽屉</strong><br />
  宁细勿粗 · 一应用多标签 · 本地规则 + 流式 3 路并发 AI · Google 四色毛玻璃质感
</p>

<p align="center">
  <a href="https://github.com/feiflyfly/SmartAppDrawer/stargazers"><img src="https://img.shields.io/github/stars/feiflyfly/SmartAppDrawer?style=flat-square&logo=github&color=FBBC04" alt="GitHub Stars" /></a>
  <a href="https://github.com/feiflyfly/SmartAppDrawer/network/members"><img src="https://img.shields.io/github/forks/feiflyfly/SmartAppDrawer?style=flat-square&logo=github&color=4285F4" alt="GitHub Forks" /></a>
  <a href="https://github.com/feiflyfly/SmartAppDrawer/commits/main"><img src="https://img.shields.io/github/last-commit/feiflyfly/SmartAppDrawer?style=flat-square&color=34A853" alt="Last Commit" /></a>
  <a href="https://github.com/feiflyfly/SmartAppDrawer/releases"><img src="https://img.shields.io/github/v/release/feiflyfly/SmartAppDrawer?style=flat-square&color=1A73E8&label=release" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Android-8.0%2B%20(API%2026--35)-34A853?style=flat-square&logo=android&logoColor=white" alt="Android 8.0+" />
  <img src="https://img.shields.io/badge/APK%20%E7%BA%AF%E4%BB%A3%E7%A0%81-~119KB-4285F4?style=flat-square" alt="Pure Code ~119KB" />
  <a href="LICENSE"><img src="https://img.shields.io/github/license/feiflyfly/SmartAppDrawer?style=flat-square&color=EA4335" alt="MIT License" /></a>
</p>

<p align="center">
  <strong>简体中文</strong> · <a href="README.en.md">English</a>
</p>

<p align="center">
  <a href="https://github.com/feiflyfly/SmartAppDrawer/releases/tag/v2.6.8"><strong>⬇️ 下载 APK v2.6.8（233KB，开源免费）</strong></a>
</p>

---

## 为什么你需要它？

手机装了 100+、200+ 个应用，每次找软件都像在桌面“挖矿”？对比一眼就知道差别：

| 对比维度 | 传统应用抽屉 / 文件夹 | SmartAppDrawer（智能分类抽屉） |
| :--- | :--- | :--- |
| **分类精细度** | 手动拖拽费时费力，自动分类常把外卖、社保、缴费、求职全塞进「生活服务」 | **宁细勿粗**：AI + 本地规则主动拆出外卖、政务社保、缴费通信等精准小类 |
| **跨场景应用** | 分类死板，一个应用只能塞一个文件夹，总在纠结放哪 | **一应用多标签**：如 `淘宝闪购 → 外卖 + 购物支付`、`交管12123 → 政务社保 + 出行地图`，右上角 `••` 一目了然 |
| **呼出与查找** | 回桌面 → 翻页 → 进文件夹 → 慢慢扫图标 | **边缘悬浮窗点一下快速打开** + **拼音/首字母搜索直启**（输入 `zfb` 秒开支付宝） |
| **删改成本** | 误分类想改一下得拖来拖去 | **长按右侧标签一键删/改/合并**，多标签应用自动保留其余分类 |
| **体积与纯净度** | 动辄几十 MB，夹带推荐位、开屏广告与统计 SDK | **纯原生 Java 11 · 零第三方依赖**（纯代码约 **119KB**，含压缩 WebP 赞赏码约 **209KB**），无广告零追踪 |
| **AI 与隐私** | 要么无 AI，要么强制上传数据到厂商云端 | **自带 Key / 本地 Ollama 免 Key**，Keystore **AES-256-GCM** 硬件加密，不进云备份 |

## 截图预览

<p align="center">
  <img src="docs/demo.gif" width="320" alt="SmartAppDrawer 交互演示：边缘悬浮窗快速打开、AI 流式自动分类、拼音首字母搜索直启" />
  <br />
  <sub>▲ 交互动画演示（8.4s 循环）：<b>① 边缘悬浮窗点一下快速打开</b> → <b>② AI 流式拆解「生活服务」大杂烩（支持一应用多标签）</b> → <b>③ 输入 <code>zfb</code> 秒启支付宝</b></sub>
</p>

| 首页与细分分类 | 更多工具 | 设置 |
| :---: | :---: | :---: |
| <img src="docs/screenshot_1.jpg" width="240" alt="首页与细分分类" /> | <img src="docs/screenshot_2.jpg" width="240" alt="更多工具" /> | <img src="docs/screenshot_3.jpg" width="240" alt="设置" /> |

## 已支持的 AI 模型

内置 7 组开箱即用预设（均走标准 OpenAI 兼容协议，流式 SSE 输出 + 自动降级与四段连接诊断）：

<p align="center">
  <img src="https://img.shields.io/badge/Gemini-gemini--3.1--flash--lite-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini" />
  <img src="https://img.shields.io/badge/DeepSeek-deepseek--chat-1E40AF?style=for-the-badge" alt="DeepSeek" />
  <img src="https://img.shields.io/badge/%E9%80%9A%E4%B9%89%E5%8D%83%E9%97%AE-DashScope%20Qwen-6A38F5?style=for-the-badge&logo=alibabacloud&logoColor=white" alt="通义千问 DashScope" />
  <img src="https://img.shields.io/badge/%E7%A1%85%E5%9F%BA%E6%B5%81%E5%8A%A8-SiliconFlow-10B981?style=for-the-badge" alt="硅基流动 SiliconFlow" />
  <img src="https://img.shields.io/badge/%E9%AD%94%E6%90%AD-ModelScope-6366F1?style=for-the-badge" alt="魔搭 ModelScope" />
  <img src="https://img.shields.io/badge/Ollama-%E6%9C%AC%E5%9C%B0%E5%85%8D%20Key-111827?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama 本地免 Key" />
  <img src="https://img.shields.io/badge/%E8%87%AA%E5%AE%9A%E4%B9%89-OpenAI%20%E5%85%BC%E5%AE%B9%E6%8E%A5%E5%8F%A3-059669?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI 兼容接口" />
</p>

| 服务商预设 | 默认模型 | 接口说明 |
| :--- | :--- | :--- |
| **Gemini** | `gemini-3.1-flash-lite` | Google OpenAI 兼容端点，自动适配 `reasoning_effort` 参数 |
| **DeepSeek** | `deepseek-chat` | 自动剥离 `<think>` 推理块与 Markdown 代码围栏 |
| **通义千问 DashScope** | `qwen-turbo` | 阿里云兼容模式，响应快、中文应用识别稳 |
| **硅基流动 SiliconFlow** | `Qwen/Qwen2.5-7B-Instruct` | 低延迟国内高速托管 |
| **魔搭 ModelScope** | `Qwen/Qwen2.5-7B-Instruct` | 开发者社区免费额度友好 |
| **本地 Ollama（免 Key）** | `qwen2.5:7b` | 直连 `http://127.0.0.1:11434/v1`，完全离线无外网上传 |
| **自定义 OpenAI 兼容** | 按需填写 | 支持 OpenAI、OpenRouter、Groq、vLLM、LM Studio 等任意兼容服务 |

## 核心特性

- **宁细勿粗的分类哲学**：内置外卖、餐饮美食、买菜生鲜、快递物流、政务社保、缴费通信、运动健康、求职招聘、房产租房、数码社区、浏览器等细分规则；AI 默认鼓励新建精准小类，拒绝把不同用途的应用强行塞进「生活服务 / 工具」。
- **一应用多分类（允许重复）**：如 `淘宝闪购 → 外卖 · 购物支付`、`美团 → 外卖 · 餐饮美食`、`交管12123 → 政务社保 · 出行地图`、`Chrome → Google系列 · 浏览器`，卡片右上角 `••` 胶囊标识跨类应用。
- **极低成本删改**：长按右侧分类标签即可一键删除 / 重命名 / 合并 / 用 AI 细分重排（多标签应用仅移除该标签，其余归入「其他」）；分类内长按应用可一键移出；支持多选批量管理、AI 预览勾选与一键撤销。
- **极速与轻量**：纯 Android SDK（Java 11）零第三方依赖（纯代码约 **119KB**，含压缩 WebP 赞赏二维码约 **209KB**）；输入搜索词时默认跨「全部」应用检索（`已隐藏` 页除外），支持拼音全拼与首字母搜索回车直启。
- **流式并发 AI & 分阶段诊断**：多批次时首批先行统一定名（避免「外卖 / 外卖配送」同义分裂），后续 **3 路并发**；内置 DNS / TCP / TLS / HTTP 四段连接诊断与高置信度 `已知:` 规则提示。
- **Google 风格质感与预设挡位**：Google 四色立体渐变矢量图标、双层高光毛玻璃卡片、单行等高自动省略、矢量顶部栏与搜索胶囊、右侧标签字阶分层、Android 12+ 真实壁纸模糊、深浅色自适应；内置「视觉最佳（默认）/ 壁纸毛玻璃 / 极简纯净」预设挡位与一键恢复默认。
- **人体工学边缘悬浮窗 & 小组件**：Quick Settings 磁贴、桌面分类小组件与默认右下舒适握持位（右缘 64%、透明度 35%、88×5dp、隐形热区保底 16dp）的边缘悬浮窗（点一下快速打开、方便快捷），支持实时预览并自由调节颜色、透明度、长短与宽窄。
- **配置备份**：支持 JSON 导出 / 导入（自动排除 API Key）。

## 权限与隐私说明

| 权限 | 用途 | 是否必需 |
| :--- | :--- | :--- |
| `QUERY_ALL_PACKAGES` | 扫描并展示已安装的可启动应用 | 是（抽屉核心功能） |
| `INTERNET` / `ACCESS_NETWORK_STATE` | 仅在点击「AI 分类」或「测试连接」时请求你配置的接口 | 按需 |
| `REQUEST_DELETE_PACKAGES` | 长按菜单发起应用卸载 | 可选 |
| `PACKAGE_USAGE_STATS` | 提升「常用 / 最近」排序准确度（需用户手动授权） | 可选 |
| `SYSTEM_ALERT_WINDOW` | 启用边缘悬浮窗，点一下快速打开（需用户手动授权） | 可选 |

- **API Key 安全**：经 Android Keystore（AES-256-GCM）加密保存于独立文件 `appdrawer_secrets.xml`，已从系统云备份与导出 JSON 中排除。
- **网络安全**：远程接口默认强制 HTTPS，仅 `localhost` / `127.0.0.1` 允许 HTTP。
- **数据边界**：无广告、无弹窗、无统计 SDK、无自建后端；仅在你主动点击「AI 分类」时将待分类应用的名称、包名及本地高置信度规则提示发往你自行配置的接口。

## 下载与校验

👉 **[点此下载最新版 APK（v2.6.8）](https://github.com/feiflyfly/SmartAppDrawer/releases/tag/v2.6.8)**

- 支持系统：**Android 8.0+**（`minSdk 26`，`targetSdk 35`）
- 当前版本：`v2.6.8`（`com.zhao.appdrawer`，约 **233KB**，可覆盖安装升级 `v2.0–v2.6.7`）
- 作者官方 Release 签名证书 SHA-256：
  `fe6ef58a4bc345445764cc4c77541f630c1bb333d918db525de6007f6f42c80e`

> 如自行重新生成 keystore 签名，请勿覆盖官方版安装（需先卸载或保持同一签名文件）。

## 从源码构建

需要 JDK 11+ 与 Android SDK（`build-tools 35.0.0`、`platforms/android-35`）：

```bash
export ANDROID_SDK_ROOT=/path/to/android-sdk
export APP_KS_PASS="你的签名密码"
export APP_KS_ALIAS="appdrawer"   # 可选，默认 appdrawer
./build.sh
```

- 构建脚本不会内置任何默认密码；若 `keystore/appdrawer-release.jks` 不存在，将自动生成一份本地签名文件（**切勿提交 `.jks` 文件到 Git 仓库**）。
- 构建产物位于 `dist/智能分类抽屉-v2.6.8.apk`。
- 核心逻辑单元测试：`tests/CoreLogicTest.java`（需配合 `org.json` 实现运行，涵盖 `RuleEngine`、`PinyinHelper` 与 `AiClient` 解析，当前 73 项用例全部通过）。

## Roadmap / 待办事项

### 已完成（v2.6.8）
- [x] **「纯透壁纸」预设、全预设通用壁纸与 4 步新版引导（v2.6.4–v2.6.8）**：新增零蒙版 / 零边框「纯透壁纸」预设（白色字加深色投影，花壁纸可读）；升级 `WallpaperBlurHelper` 为「原图纯透 + 离线 StackBlur」统一实心引擎，选一次本地图在「壁纸透视 / 纯透壁纸」间自动复用无需重选，配合 `windowIsTranslucent` 与 220ms 兜底轻过渡告别桌面残影与黑底光晕；新增 4 步底部卡片新手引导 `OnboardingSheetHelper`
- [x] **本地离线高斯模糊壁纸与 120Hz 无感切换（v2.6.0–v2.6.3）**：新增零依赖、免存储权限的 `WallpaperBlurHelper`（StackBlur，420×910 仅 11ms）与 `CrossfadeBackgroundDrawable` 220ms 原地平滑过渡；新增 `ClearGridView` 逐帧显式清理，彻底根除刚启动立即滑动时的双图标重影
- [x] **冷启动透明过渡与无重影优化（v2.5.1–v2.5.6）**：`ClearRootLayout`（`PorterDuff.Mode.SRC` / `CLEAR`）消除半透明滚动重影；Android 12+ 透明 `SplashScreen` 消除冷启动大图标残留；彻底移除引发 ColorOS 热启动黑底/光晕的 `FLAG_BLUR_BEHIND`
- [x] **模块化 4 标签分组卡片轻设置页（v2.5.0）**：拆出独立 `SettingsSheetHelper`，全新底部 `外观 / 规则 / 把手 / AI` 分栏设置与「更多工具」卡片菜单
- [x] 纯原生 Java 11 零依赖构建、Google 四色矢量图标与双层毛玻璃质感
- [x] 「宁细勿粗」多标签分类、流式 3 路并发 AI 与 `已知:` 高置信度规则提示
- [x] 搜索默认检索「全部」应用、外观预设挡位（「视觉最佳」默认）与一键恢复默认
- [x] 边缘悬浮窗单手握持优化（实时预览 + 颜色/透明度/长度/宽窄可调）、桌面小组件、Quick Settings 磁贴与四段网络诊断
- [x] 赞赏码 WebP 轻量化压缩（包内约 33KB）、Android Keystore（AES-256-GCM）加密与 JSON 配置导入导出

### 计划中
- [ ] **接入更多 AI 模型与快捷拉取**：内置 Claude / 火山方舟 / 智谱 GLM 预设，支持从 `/models` 自动拉取可用模型列表
- [ ] **扩充本地离线规则词典**：持续完善国产与开源高频应用规则，降低首次分类对 AI Token 的依赖
- [ ] **视觉与交互进阶**：适配 Material You 动态取色、分类图标定制与侧滑触感反馈
- [ ] **新装应用增量提示与云备份**：自动识别新安装 / 卸载应用并一键补分类，探索 WebDAV 加密同步配置
- [ ] **国际化与无障碍优化**：补全英文界面、TalkBack 无障碍朗读标签及大字号排版适配
- [ ] **工程化与社区协作**：接入 GitHub Actions 自动编译与单元测试，完善分类规则 PR 模板

> 有特别想要的功能？欢迎在 [Issues](https://github.com/feiflyfly/SmartAppDrawer/issues) 提建议，或者直接给 `assets/default_rules.json` 提 PR！

## 配置自愿赞助 / 捐赠入口

项目保持**完全免费、无广告、无强制弹窗**。你可以同时在 **GitHub 页面** 和 **应用内「更多工具 → 支持作者 / 关于」** 开启自愿支持入口：

1. **GitHub 页面赞助按钮**：仓库已开启 Sponsorships，点页面上方的 **Sponsor** 按钮即可。
2. **应用内赞赏入口**：
   - 在 [res/values/strings.xml](res/values/strings.xml) 中填入 `github_repo_url`、`sponsor_github_url`、`sponsor_afdian_url`、`sponsor_coffee_url`（留空则自动隐藏对应按钮）。
   - 可选：将微信 / 支付宝赞赏码图片分别命名为 `qr_wechat.webp`（或 `.png`）和 `qr_alipay.webp`（或 `.jpg`）放入 `res/drawable/` 目录后重新运行 `./build.sh`，应用内会自动显示对应赞赏码按钮。
   - **提示**：若在 `README.md` 展示赞赏码，可将图片放在 `docs/` 并在下方引用。

## 支持项目

如果这个小工具帮你省下了找应用的时间，欢迎：

- 点一个 **Star ⭐** 让更多人看到它
- 提交 Issue 反馈误分类应用或建议，或直接给 `assets/default_rules.json` 提 PR
- 通过微信或支付宝自愿请作者喝杯咖啡：

| 微信 | 支付宝 |
| :---: | :---: |
| <img src="docs/qr_wechat.png" width="200" alt="微信赞赏/收款码" /> | <img src="docs/qr_alipay.jpg" width="200" alt="支付宝赞赏/收款码" /> |

## License

[MIT License](LICENSE)
