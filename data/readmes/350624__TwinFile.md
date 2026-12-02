# TwinFile Rust · 3.1.44 功能迁移工程

这是独立的 Windows x64 Rust 工程，不加载旧 TwinFile EXE、Qt 或 Python。旧源码、旧程序与旧配置保留原样。当前产物为开发预览，不是旧版的完整替代品；以 [功能对照表](PARITY.md) 为准。

## 直接启动

解压预览包进入新目录，双击 TwinFileRust.exe；也可直接运行本工程 dist 目录下的可执行文件。TwinFileRustDownloader.exe 直接开启下载器界面。两个入口都不需要在运行环境安装 Rust 或 Qt，不注册浏览器和启动项，不创建磁盘映射。工作台配置位于 %APPDATA%\TwinFileRust\settings.json，独立下载器使用 downloader 子目录。可选 Chrome / Edge 下载接管见便携包 browser-bridge/README.md，不自动注册。

界面统一使用 Miuix，底部胶囊的「外观设置」或「⋯ → 设置 → 外观设置」保留亮色、暗色、强调色和减少动画设置。已有 Rust 配置中的旧主题名会自动迁移到 Miuix，其他设置与工作区保留。下载和收藏仍在「⋯」中，「最近的位置」也可从这里打开。左侧「此电脑」在当前栏列出 Windows 卷；双击磁盘进入目录，已打开的卷列表标签会随工作区保存。卷列表本身不是文件夹，不能作为复制、移动或粘贴目标。

目录下载失败时，界面显示创建临时文件时的真实错误。选择文件名不会修改权限、创建空目标或自动改用其他目录。

直链下载可以暂停，关闭工作台也会保留任务。重启后打开「直链下载 → 未完成的下载 → 继续下载」，无需重贴链接。支持 Range 并提供可靠版本标识的服务器可以续传：先校验本地分段，再补缺失或损坏的部分；远端文件变更、不能分段或不能确认版本时，从头下载，不拼接新旧内容。「取消下载」和「放弃」会删除该任务的临时数据。悬浮底栏在校验断点、下载和保存时分别显示状态，发布成功后才到 100%。

直启动版后续就地更新：先关闭正在运行的文件管理器，再把验证通过的 Release GUI 主程序覆盖到桌面「TwinFile Rust（预览版）」快捷方式当前指向的 TwinFileRust.exe。直启动版更新不新增发布目录、压缩包或快捷方式，不覆盖独立下载器、扩展或用户配置。

「更多 → 设置 → 软件更新」或「外观设置 → 软件更新」可检查官方 Rust 版本；关闭「启动时检查更新」仍可手动检查。发现新版后可查看日志并打开官方发布页，不自动下载或安装。

## 文本编辑器

右键选择「文本编辑」可以编辑本地文件；在 APK / ZIP 内打开文本也使用同一个编辑器。Miuix 模式提供独立的圆角编辑区、行号和查找面板。Ctrl+S 保存，Ctrl+F 查找，支持字面或正则查找、统计与全部替换。编码菜单用于重新读取，未保存时不会覆盖当前编辑内容。

「语法」支持自动识别、手动切换和纯文本。高亮使用 MIT 许可的 syntect 与项目内的补充语法，参考 MT 的文件类型和语法切换交互；不导入 MT 专用 MTSX 规则。覆盖 JSON / JSONC、XML、Smali、Java、Kotlin、前端、脚本及常见配置。无扩展名的词表和明确的 .txt 不会因为包含尖括号就被判成 XML；大文件超过着色预算时仍可编辑全文。

## 两项传输工具

工作台的悬浮底栏从左到右依次是：Payload 分区提取、HFX 多轨传输、分区镜像、直链下载、外观设置。

- **本地 / 远程 Payload 分区提取**：选本地 `payload.bin` / OTA ZIP 或输入 HTTP(S) 直链，点「读取分区」，勾选分区、指定输出目录并提取。不会刷机或覆盖已有镜像。支持稳定 Range 和强 ETag 时按需读取；否则需在临时目录缓存整包，ZIP 内压缩的 payload 也需要临时空间。依赖旧镜像的增量操作不支持；直链默认不保存。
- **手机自动接入（Windows WPD / MTP）**：手机通过 USB 接入并被 Windows 识别为便携设备后，主侧栏「设备与磁盘」自动在磁盘上方显示「手机」，原磁盘项平滑下移；拔出后恢复原布局，扫描与接入/拔出不弹成功或失败提示。无需先连接多轨快传、启用 USB 调试或安装配套手机端。点击在主界面另一栏浏览内部存储或存储卡，使用 F5 双向复制，任务进度与终止仍在悬浮底栏；关闭手机文件栏会恢复原电脑标签与路径，不影响手机入口。手机应保持解锁并选择 USB「文件传输」，访问失败只显示在手机栏内。Windows 带盘符的 USB 存储不会重复显示成手机。多轨快传连接后继续使用原有 HFX 通道。
- **HFX USB + WiFi 多轨传输**：USB 方式请先在手机确认 USB 调试，刷新并选中设备；未装配套手机端时点「安装配套手机端」并在手机授予文件权限。打开「USB + Wi-Fi」或「仅 Wi-Fi」会自动填入电脑的局域网 IPv4（优先 WLAN），也可手动编辑或点「重新读取」。默认双通道还需选中已授权的 USB 手机，然后点「连接双通道」；也可显式切换到「仅 USB」或「仅 Wi-Fi」。仅 WLAN 时需手动在手机端连接电脑。连接成功后弹窗自动收起，点击主侧栏「手机」入口只聚焦手机文件栏，不重连、不打断传输；发起连接的电脑栏保持不变，另一栏临时显示手机目录；选中文件或文件夹后用「复制到另一栏」（F5）双向传输，进度、速度与终止任务仍在悬浮底栏。F6 不执行跨设备移动，避免误删源文件。点击手机栏的「断开手机」恢复被覆盖的电脑标签、目录与历史，手机路径不写入本地工作区配置。HFX v300 的网络通道不加密且没有强身份验证，仅用于可信局域网。不会自动更改 Windows 防火墙。已进行本机模拟手机协议往返及主界面回归测试，未进行实体手机 USB + Wi‑Fi 联测。

## 分区镜像 → 解包 / 打包

「分区镜像 → 解包 → Super 镜像」先读取逻辑分区列表，显示分区名、大小与 A/B 槽位，可搜索、全选或勾选后提取。只导出所选分区的原始 `.img`，不自动展开文件系统；需要修改文件时，再用「文件系统」解包导出的 ext4 / EROFS IMG。空 B 槽会显示但不可提取，不会凭空生成 B 槽数据。

支持单物理设备的完整 Raw / Android sparse Super、线性与零填充 extent；读取默认元数据槽 0，并在主分区表损坏时尝试备份。Sparse 按需读取，不先展开整份 Super，也不扫描全镜像 CRC；LP 元数据自身的 SHA-256 校验仍执行。暂不支持 retrofit 多物理设备、缺失分卷、`super_empty.img` 或从 Payload 自动串联。输出目录可自选，已有同名 IMG 不覆盖。提取在后台执行，进度和终止任务保持在底栏，关闭面板不会取消任务。

「分区镜像 → 打包 → 文件系统」从解包目录扫描镜像工程，可搜索并多选。支持 ext4 / EROFS 互转，输出 Raw / Sparse IMG 或全量 DAT / BR（含同名 transfer.list 和 patch.dat）。ext4 可选只读、读写、精简、预留空间或手动容量；EROFS 可选 LZ4、LZ4HC、LZMA、Deflate。选择压缩算法前请确认目标设备的 EROFS 驱动支持该算法。打包不会改写源工程，不调整 Android 的启动校验或加密设定；F2FS 本版不支持。

APK 文件、拆分包或工程目录右键打开「APK 工程」，可用内嵌的 REAndroid APKEditor 1.4.9 解码、重建、合并和查看信息。新功能需本机 Java 8+，原有 APK 双击浏览和成员编辑不变。见 [APK 工程说明](APK-EDITORS.md)。

「分区镜像 → 打包 → Super 镜像」自动扫描「解包」的输出目录。展开「选择 IMG 镜像」可勾选多个逻辑分区，支持 Raw 和 Android sparse 输入。Super 成品可另选输出目录，已有 `super.img` 不会被覆盖。

打包类型可选 `a_only`、`ab` 和 `virtual_ab`；输出可选 Android sparse 或 raw。默认使用 `a_only`、sparse、8.5 GiB 和分区组名 `qti_dynamic_partitions`。总容量支持带小数的 GiB 输入和滑条，以 MiB 为单位向下对齐；对 sparse 来说，这是展开后的大小，不是文件在磁盘上的大小。最低容量考虑输入展开后的大小、LP 元数据和对齐。

`a_only` 保留分区名；`ab` 将无后缀输入写入 A 槽，只有手动选择 `_b` 镜像才为对应 B 槽分区写入数据，否则留空；`virtual_ab` 只写入 A 槽，B 槽保留空分区。A/B 布局为分区组名自动追加 `_a` 和 `_b`。打包进度与终止按钮都在悬浮底栏；关闭面板不会停止任务。此工具离线生成通用 LP 镜像，不还原原厂布局或签名，也不会操作连接的手机。LP 元数据由 Apache-2.0 的 `liblp-rs` 0.2.0 构建；Payload 仍只负责解析或提取分区。

<details><summary>LP 工具链第三方声明（Apache-2.0；见 Apache-2.0.txt）</summary>

```text
lp-rs
Copyright 2026 QAQTam

This project is a pure Rust reimplementation of Android's Logical Partition
(`liblp`), Android Sparse (`libsparse`), and Dynamic Partition CLI tools
(`partition_tools`: lpmake, lpunpack, lpdump, lpadd, lpflash).

Binary formats, metadata structures, and behavioral specifications are based
on the Android Open Source Project (AOSP), licensed under the Apache License,
Version 2.0:
  - platform/system/core/fs_mgr/liblp
  - platform/system/core/libsparse
  - platform/system/extras/partition_tools
Copyright (C) 2010-2024 The Android Open Source Project
```

</details>

## 性能回归

- 双栏本地目录使用文件系统通知驱动的静默刷新：100ms 合并检查变化，空闲时每 5 秒校验一次；监听不可用时退化为每 2 秒校验。不是每 100ms 全量扫盘，扫描在每栏复用的后台线程执行。没有变化不排序、不替换列表；有变化保留仍存在的选择项与 Shift 锚点，不播放刷新动画或提示。鼠标按住期间暂缓替换列表，松开后同步。网络盘的响应取决于文件系统；手机协议和 APK 内部列表不做高频自动扫描。
- 两栏文件列表支持从底部空白或每行右侧空白按住左键拖框多选；Ctrl 拖框切换选中、Shift 拖框追加，边缘自动滚动，Escape 或窗口失焦取消当前拖框。普通单击、Shift 连选、双击与右键菜单保持可用；手机文件栏同样支持拖框。

- 文件夹排序复用现有列表，在后台重新排序；绘制只读取已就绪的行。设置写入合并后原子保存，并在正常退出时收尾。打开文本与图片时，读取、解码和枚举在后台完成。
- APK 编辑器打开时构建类索引，只反汇编首个类。切换时按需读取；只有导出修改才重新解码受影响的 DEX，并回读验证。第三方库的补丁范围见 [维护说明](vendor/smali/TWINFILE.md)。
- 用同一份只读 APK 做前后对照，分别测选择器、确认 DEX 到编辑器就绪、包内文本读取。指定 TWINFILE_APK_FIXTURE 后运行 cargo test --release --bin twinfile-rust apk_open_timings -- --ignored --nocapture。样本需包含 classes.dex 与 festival.conf；测试不会改写 APK。
- 不以关闭动画、降低图标精度或限速换取流畅度。发布前验证窗口宽窄、点击目标、过渡中间帧以及设置重启与文件写回。

## 从源码构建（开发者入口）

日常使用请打开桌面的 TwinFile Rust 预览版快捷方式，不会弹终端或重新编译。开发时可双击 Start-TwinFile-Rust.cmd；它会用已配置的 Rust 工具链构建当前源码，然后启动新的 TwinFile Rust，不读写旧 TwinFile 工程。只编译可从终端传入 --build-only。也可在 PowerShell 7 用 ./start-source.ps1。

## 本机复现

在本目录用 PowerShell 7 运行：

    . ./toolchain.ps1
    cargo fmt --check
    cargo test --locked -- --test-threads=1
    node tests/browser_mock.cjs
    ./package-preview.ps1

MinGW 不兼容本机中文链接路径，Rust 工具链、Cargo 缓存和输出放在 D:\TwinFile-Rust-Build。源码和便携包不必搬离中文目录；不需要 SUBST、网络映射或改 ACL。换电脑时按实际工具位置传 -BuildRoot、-GccBin，使用 Rust x86_64-pc-windows-gnu 工具链。

打包需要 PowerShell 7、Node.js 与可运行桌面 GUI 的 Windows 会话。发布脚本会验证两次设置启动、Miuix 亮暗与双窗口宽度的四帧矩阵、菜单、左右栏实点切换、搜索和底部外观入口、真实原生下载桥接，并将记录写入 verification。

Miuix 设计参照 Compose Miuix 提交 03d15786e685f4921fd5638ac56a0802cd27bb5c，使用 Rust/egui 实现，见 MIUIX-NOTICE.md。
