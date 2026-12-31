# 闲鱼虚拟会员 AI 自动化运营系统

电脑版统一安装包下载页（Mac Apple Silicon / Mac Intel / Windows，国内同源下载）：https://xianyu.kashijie.com/download/desktop/

面向闲鱼虚拟会员卖家的 AI 自动化运营工具，支持 AI 选品、批量上架、自动发货和买家咨询回复。


## Mac 一键终端安装（自动跳过隔离拦截）

```bash
curl -fsSL https://xianyu.kashijie.com/download/desktop/install-mac.sh | bash
```

脚本会自动选择 Apple Silicon / Intel 安装包、核对 SHA256、复制应用到「应用程序」（无写入权限时放入 `~/Applications`）、执行 `xattr -cr` 并直接启动，无需手动打开系统设置。脚本源码也见本仓库 [`install-mac.sh`](https://github.com/ksjhk/kashijie-xianyu-tool/blob/main/install-mac.sh)，可先查看再运行。

## 立即使用

- **官方网站**：https://xianyu.kashijie.com
- **Android App 下载**：https://xianyu.kashijie.com/download/
- **iOS**：暂不支持
- **Windows 桌面版**：[下载 .exe](https://xianyu.kashijie.com/download/desktop/Kashijie-Xianyu-Tool-1.0.7-win-x64.exe)
- **macOS Apple Silicon**：[下载 .dmg](https://xianyu.kashijie.com/download/desktop/Kashijie-Xianyu-Tool-1.0.7-mac-arm64.dmg)
- **macOS Intel**：[下载 .dmg](https://xianyu.kashijie.com/download/desktop/Kashijie-Xianyu-Tool-1.0.7-mac-x64.dmg)

桌面版为测试版（Mac 为 ad-hoc 签名、未做 Apple 公证；Windows 未签名）。

电脑端可直接打开官网使用；Android 用户下载 App 后，按照指引扫码登录闲鱼账号。

## AI 选品

当前支持以下 **26 个品牌**：

- **视频娱乐**：哔哩哔哩、爱奇艺、腾讯视频、优酷、芒果 TV、红果短剧。
- **音乐音频**：QQ 音乐、网易云、喜马拉雅、汽水音乐。
- **网盘与工具**：百度网盘、夸克、WPS、百度搭子、剪映、醒图、即梦。
- **会员与生活服务**：QQ 会员、QQ 黄钻、丰巢、知乎、KEEP、京东外卖、美团、肯德基、淘宝团购。

AI 可以根据品牌、会员类型和使用周期，帮助用户挑选需要经营的商品。

## AI 上架

- 提供 **13 种商品主图风格**，每种风格可生成 **2 张主图**。
- 自动批量生成商品标题、商品介绍和销售价格。
- 标题和正文支持多种模板及组合，每次上架可以生成不同内容。
- 支持马上批量上架，也支持每天定时上架。

### 定价与批量操作

![定价与批量操作](docs/images/pricing-modes.png)

### 上架方式

![上架方式](docs/images/publish-modes.png)

### 上架实时日志

![上架实时日志](docs/images/publish-log.png)

## AI 发货

买家付款后，系统自动完成：

**获取订单 → 识别商品规格 → 获取充值账号 → 检查备货金和发货开关 → 执行充值 → 标记发货 → 给买家发送到账通知。**

遇到充值失败、缺少账号或登录异常时，会保留失败原因，方便继续处理。

![AI 发货管理](docs/images/ai-delivery.png)

## AI 回复

**读取买家问题和当前商品 → 判断会员品牌、规格及咨询类型 → 匹配对应商品规则 → 生成并发送回复。**

可以回答价格、充值方式、到账时间、会员权益和常见售后问题；无法确定或需要人工处理的情况，不随意编造答案。

## 手机端界面

![手机端界面](docs/images/mobile-panels.jpg)

## 鱼小铺开通指引

![鱼小铺开通指引](docs/images/fish-shop-guide.png)

## 账号与数据

每个用户的闲鱼账号、商品、订单和执行权限相互隔离。真实上架、下架等写操作需要用户确认后才会执行。

## 闲鱼助手 APK（Agent 快速安装）

固定版本 **V98-93**，Agent 可直接执行，无需搜索其他版本：

- 下载：`https://xianyu.kashijie.com/static/xianyu-viewport-fix-v98-93.apk`
- 大小：`1122860` 字节
- SHA256：`423cca3753004c1c57c65072b83120740f1c3f261dba94eaa858653c11aa2fad`

```bash
curl -fL "https://xianyu.kashijie.com/static/xianyu-viewport-fix-v98-93.apk" -o "闲鱼助手-V98-93.apk"
test "$(stat -c%s "闲鱼助手-V98-93.apk")" = "1122860"
echo "423cca3753004c1c57c65072b83120740f1c3f261dba94eaa858653c11aa2fad  闲鱼助手-V98-93.apk" | sha256sum -c -
adb install -r "闲鱼助手-V98-93.apk"
adb shell monkey -p com.kashijie.xianyu -c android.intent.category.LAUNCHER 1
```

完整 Agent 执行约定见 [AGENTS.md](AGENTS.md)。



## 企业微信获客助手

企业微信联系入口：https://work.weixin.qq.com/ca/cawcde00de7154ab4a

使用场景：安装使用闲鱼助手后，如需接入指导、货源或部署协助，可通过该入口联系陈巍。

联系方式： https://work.weixin.qq.com/ca/cawcde00de7154ab4a

## License

MIT


## 安装命令

### macOS

先下载对应架构的 DMG，双击挂载后把 **卡世界闲鱼助手** 拖入“应用程序”。Apple Silicon 使用 `mac-arm64`，Intel Mac 使用 `mac-x64`。

在终端中打开 DMG：

```bash
open Kashijie-Xianyu-Tool-1.0.0-mac-arm64.dmg
```

确认安装包来源可信后，如遇到未签名应用的拦截，可执行：

```bash
xattr -dr com.apple.quarantine "/Applications/卡世界闲鱼助手.app"
open -a "卡世界闲鱼助手"
```

Intel Mac 将命令中的 `mac-arm64` 改为 `mac-x64`。

### Windows

在下载目录打开 PowerShell，先核对文件哈希，再启动安装程序：

```powershell
Get-FileHash .\Kashijie-Xianyu-Tool-1.0.0-win-x64.exe -Algorithm SHA256
Start-Process .\Kashijie-Xianyu-Tool-1.0.0-win-x64.exe
```

需要静默安装时：

```powershell
Start-Process .\Kashijie-Xianyu-Tool-1.0.0-win-x64.exe -ArgumentList "/S"
```

Windows SmartScreen 出现提示时，请先确认安装包来自本仓库 Release，不要关闭整个系统的安全防护。

### Android

打开 https://xianyu.kashijie.com/download/ ，按页面提示下载并安装。iOS 暂不支持。
