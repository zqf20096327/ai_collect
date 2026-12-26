**简体中文** · [English](README.en.md)

![小欧亮起星星眼，害羞地眯起眼睛，接着抬头追蝴蝶。](docs/images/olo.gif)

# <img src="docs/images/olo-logo.png" width="46" align="absmiddle" alt=""> Olo · 小欧

**给你的 AI 一双眼睛。** 把闲置的手机横放在桌上，小欧会跟着你的脸转动眼睛，偶尔打个哈欠，或追一只萤火虫。说声「小欧小欧」就能聊天。连上 Mac，Codex 需要你回答问题时，它还会开口叫你。

[Android](android/README.md) · [iPhone](ios/README.md) · [表情图鉴](docs/EXPRESSIONS.md) · [Olo Hub](mac/README.md) · [Agent 监听](mac/AGENT_MONITOR.md) · [HTTP API](mac/CONTROL.md) · [截图与素材](docs/LAUNCH.md)

| 害羞 | 爱心眼 | 发现蝴蝶 |
| :---: | :---: | :---: |
| ![眼睛弯成笑弧，脸颊泛红](docs/images/shy.png) | ![粉色爱心眼旁闪着小星星](docs/images/heart-eyes.png) | ![一只蝴蝶落在右眼上方](docs/images/butterfly.png) |

## 一部手机就能开始

打开 Olo，长按重播开场，拖动屏幕引导视线。几秒不碰屏幕，控件就会淡出。看动画无需联网，也无需开启相机和麦克风。

- **陪伴**　可预览 95 项动效，其中 70 项会在待机时随机播放。可选本机人脸跟随，没人时降低检测频率和动画帧率。
- **对话**　在「语音对话」中配置 OpenAI 兼容模型。按住说话，或开启前台关键词唤醒。回答后可继续收音，安静一段时间再回到待唤醒状态。
- **记忆**　手机版 Pi 助手支持人格、手动记忆、对话摘要和表情调用。模型服务需另行配置。界面支持简体中文和英文，语音识别以中文为主。

### 试试这 27 个新表情和动作

点右上角齿轮，打开「互动与动效」。在「表情与状态」里点「害羞」或「爱心眼」，再到「待机 → 日常小剧场」找「发现蝴蝶」。左上角的小窗会跟着选择播放。点小窗右下角的放大按钮可全屏重播，关闭后回到刚才浏览的位置。

| iPhone 11 · 害羞 | Android · 爱心眼 |
| :---: | :---: |
| ![iPhone 上选中害羞，小窗里的眼睛弯起并脸红](docs/images/ios-blush.png) | ![Android 上选中爱心眼，小窗里的眼睛变成两颗爱心](docs/images/android-heart.png) |

回到主画面，按住屏幕向右、向左、再向右滑动，松手后小欧会回应。6 秒内再摸一次，它会撒娇。打开人脸跟随和人脸互动，离开一会儿再回来，还能看到它笑着迎接你。

[查看 12 种情绪、8 种特殊眼形和 7 个日常动作，了解语音点播与情绪延续](docs/EXPRESSIONS.md)

### 调整外观、记忆和声音

在「Pi 助手」中，自动压缩会根据上下文用量整理长对话。打开长期记忆管理后，Pi 可以新增、修订和遗忘偏好，手填笔记仍由你编辑。「语音播报」可分别选择独立和配对时的声音。外部 TTS 不可用时，手机会尝试系统朗读，超时和重试间隔都可调。

| iPhone 11 · 眼睛样式 | Android · 待机动效 |
| :---: | :---: |
| ![iPhone 眼睛样式](docs/images/eyes.png) | ![Android 动效选择](docs/images/android-motion.png) |
| **iPhone · Pi 助手** | **Android · 语音播报** |
| ![Pi 上下文设置](docs/images/ios-pi.png) | ![独立和配对模式的语音来源](docs/images/android-speech.png) |

## 连接 Mac 后，谁负责什么？

| | 手机独立运行 | 配对 Olo Hub |
| --- | --- | --- |
| 识别与对话 | 手机识别，精简 Pi 或直连模型 | Mac 识别，Pi Agent、Codex CLI 或 Magpie |
| 会话与记忆 | 按上下文用量自动压缩，可选 Pi 自主管理长期记忆 | Hub Pi 恢复摘要和近期问答，可选本地 Qwen 在对话后整理自动记忆 |
| 回复语音 | 手机系统或外部 TTS，外部失败时回退系统朗读 | 可再选 Mac IndexTTS 分句播放 |
| 主动控制 | 触摸、语音和待机动画 | 加入文字、语音、动效、倒计时和任务提醒 |

[Olo Hub](mac/README.md) 一次连接一部手机。配对时，手机上的历史对话留在手机上。先后配对的手机共用这台 Mac 上的 Pi 记忆，可在「人格与记忆」里编辑或开始新对话。

### 在 Mac 上选表情、设提醒

按 **⌘2** 打开「主动控制」，搜索「星星眼」。不用连接手机就能预览，配对后按 **⌘ + Return** 发送。按 **⌘3** 打开「定时任务」，可以同时设置 25 分钟专注、每天伸展和工作日晨会。手机进度环显示最近一条提醒的剩余时间。

| 主动控制 · 预览星星眼 | 定时任务 · 多条提醒 |
| :---: | :---: |
| ![主动控制中选中星星眼，准备向手机发送文字和语音](docs/images/hub-push.png) | ![25 分钟定时设置和一次、每天、工作日三条示例任务](docs/images/hub-timer.png) |

「语音与 Agent」提供 Pi Agent、Magpie 和 Codex CLI。选 Pi 或 Codex 后，点「Mac 状态」「运行中的 Agent」「定时任务」可直接在本机查询。也可以输入「联网搜索」加关键词。与 Codex 共享人格、记忆和对话的开关默认关闭。

### 让小欧播报 Agent 的任务进展

> 老板，Codex 有个问题等你回答，请回到电脑查看。

[试听提问提醒](mac/Resources/Speech/codex-question.wav) · [试听授权提醒](mac/Resources/Speech/codex-approval.wav) · [全部 5 条预置语音](mac/Resources/Speech/README.md)

按 [Agent 接入说明](mac/AGENT_MONITOR.md) 配置 Codex、Claude Code、Pi、Gemini CLI 或 OpenCode。按 **⌘5** 打开「Agent 监听」，在「运行时」检查来源，在「最近任务」查看进度与手机回执。其他本机来源按能力显示会话状态或活动迹象。

只想在需要你决定时收到提醒，可以在「通知规则」里开启「仅在需要我操作时提醒」。手机只会收到提问和授权通知，实际操作仍在原工具完成。

| Agent 监听 · 最近任务 | 通知规则 · 完成时庆祝 |
| :---: | :---: |
| ![演示任务中有等待回答、请求授权、执行中和已完成等状态](docs/images/hub-monitor.png) | ![为已完成事件选择文字和播报，并附加庆祝动效](docs/images/hub-rules.png) |

以上截图使用演示数据。[查看 Hub 的七个页面和快捷键](mac/README.md#窗口与快捷键) · [主动控制和定时任务](mac/CONTROL.md)

## 从源码运行

```sh
git clone https://github.com/auenger/Olo.git
cd Olo
```

### 1. 选择手机端

手机端共用 [Kotlin Multiplatform 连接模块](shared/README.md)，统一通信协议、四位码配对、自动重连和推送回执。iPhone 保留 SwiftUI，Android 保留 Jetpack Compose。

**[Android 9+](android/README.md)**　准备 JDK 17、Android SDK、Node.js 和 npm。默认构建 ARM64 调试包，首次构建会下载并校验 Vosk 中文模型。

```sh
./android/build.sh
adb install -r android/app/build/outputs/apk/debug/app-debug.apk
```

**[iOS 17+](ios/README.md)**　准备 JDK 17，用 Xcode 16 或更新版本打开 `ios/Olo.xcodeproj`。选择自己的签名团队和 Bundle ID，连接 iPhone 后按 ⌘R。

### 2. 可选安装 Olo Hub

在 macOS 13 或更新版本上安装 Xcode，然后运行以下命令。

```sh
./mac/install.sh
```

首次安装和后续更新使用同一条命令。Release 版安装到 `/Applications` 并自动启动，保留偏好和 Pi 记忆。两端升级后手动配对一次。此后同一局域网内，Hub 重启或手机返回前台时会自动重连。可在「设置」中开启「登录 Mac 时启动 Olo Hub」。

让手机和 Mac 加入同一可信局域网。在 Hub 的「连接设备」点「开始配对」，手机打开「设置 → 连接 Mac」并选择电脑。输入四位码，在 Mac 确认，然后让手机回到眼睛画面并保持前台。

#### 退出手机 App 后还能自动连接吗？

可以。iPhone 和 Android 都会记住上次配对的 Mac。看到「已记住 Mac」后，即使完全退出 Olo 再打开，只要 Hub 正在运行、双方在同一局域网，手机就会在前台自动尝试重连，无需进入设置或再输四位码。切回前台时，如果连接已断开，也会重新搜索。

- **断开连接或暂停重连** 会暂时停止自动连接。点「恢复连接」即可继续。
- **忘记设备** 会删除本端凭据。下次需重新手动配对。Hub 同时只记住一部手机。

### 3. 试一次推送

在 Mac 查询状态。`online` 和 `pushReady` 均为 `true` 后，打开手机的朗读开关，发送预置问候语。

```sh
curl -sS http://127.0.0.1:18766/v1/status
curl -sS http://127.0.0.1:18766/v1/push \
  -H 'Content-Type: application/json' \
  -d '{"text":"老板，你好呀！我是小欧。","speak":true,"reaction":"挥手"}'
```

更多示例见 [HTTP API](mac/CONTROL.md)。[Hub 配置](mac/README.md) 介绍 Pi、Magpie、Qwen 和 IndexTTS。仓库不含模型权重，外部服务可能收费。

## 数据与使用边界

Olo Link 当前在局域网内明文传输语音和文字。本机 API 只监听回环地址，未设鉴权。请在可信设备和网络上使用。模型和外部 TTS 会收到处理所需的文字。Hub 在 Mac 用户目录中以明文保存 Pi 文字记录，自动提取默认关闭。手机需保持前台才能接收提醒。

## 致敬与许可

感谢 [Mike Warren](https://github.com/dinosaurmike) 和 [Orbit v0.1.2](https://github.com/dinosaurmike/Orbit/tree/v0.1.2) 的贡献者。小欧的眼睛绘制、表情和待机动画源自 Orbit。Android 沿用了 Kotlin 动画，iPhone 将它们移植到了 [SwiftUI](ios/Olo/OloEyes/)。

Olo 采用 [MIT 许可](LICENSE)。© 2026 auenger 和 Olo 贡献者。Orbit 原作 © 2026 Mike Warren 和 Orbit 贡献者。另见 [Pi](android/pi/LICENSE.pi) 和 [TypeBox](ios/Olo/Resources/typebox-LICENSE.txt) 许可。
