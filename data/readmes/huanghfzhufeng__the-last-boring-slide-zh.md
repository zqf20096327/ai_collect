<div align="center">

# 最后一张无聊的幻灯片 · 中文汉化版
### The Last Boring Slide (Simplified Chinese Localization)

[![在线体验 Live Demo](https://img.shields.io/badge/在线体验-GitHub%20Pages-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white)](https://huanghfzhufeng.github.io/the-last-boring-slide-zh/)
[![视频与离线包 Release](https://img.shields.io/badge/视频与离线包-Release%20v1.0.0-F59E0B?style=for-the-badge&logo=github)](https://github.com/huanghfzhufeng/the-last-boring-slide-zh/releases/tag/v1.0.0)
[![原作致谢](https://img.shields.io/badge/Original%20by-@fluxxrider-111827?style=for-the-badge&logo=x)](https://x.com/fluxxrider/status/2125622238481371372)
[![License](https://img.shields.io/badge/Scripts%20License-MIT-10B981?style=for-the-badge)](./LICENSE)

**海外 X 刷屏近千万播放的现象级 3D 交互网页 PPT —— 完整 13 幕简体中文汉化版**
浏览器实时 WebGL 2 渲染 · 内置 WebAudio 实时合成配乐 · 单文件 4.8 MB 离线即播

<br />

<img src="./docs/preview.gif" alt="最后一张无聊的幻灯片 中文汉化版动态预览" width="840" />

</div>

---

> [!NOTE]
> **汉化与原作声明**：本项目是对英文原版 **《The Last Boring Slide》** 的**非商业社区简体中文汉化版**。原作品由开发者 **Nikita（[@fluxxrider](https://x.com/fluxxrider)）** 通过一句提示词让 Claude（社区热议为疑似灰度测试中的 Opus 5.6）生成，版权归原作者所有。你可以前往[原 X 推文](https://x.com/fluxxrider/status/2125622238481371372)与[原版 Claude Artifact](https://claude.ai/artifact/Cy2d8Vn63CnzCtonA1LSah)体验英文原版；关于版权、第三方组件与撤下响应，请参阅 [NOTICE.md](./NOTICE.md)。

## 为什么做这个汉化版

原版《The Last Boring Slide》并不是视频生成模型吐出来的像素视频，而是一份仅约 **4.8 MB** 的单文件 HTML 交互应用。它用一页极度枯燥的白底默认 PPT 开场，在第 9 秒突然“自我觉醒”删掉标题，随后用纯前端代码一路展开 3D 趋势巨塔、水下折纸船、1.3 公里多米诺骨牌、戴森球选框“全选太阳”与太空生态谷。

由于原版全部为英文文案，而且原网页里包含 **13 个完整场景**（比 X 上流传最广的 2 分半录屏还多出 5 个场景），我们在英文原版单文件源码的基础上完成了全中文工程化汉化，并开源汉化脚本、实机截图与高清录屏，方便中文社区直接在线体验、学习或二次研究。

---

## 一键在线体验 & 完整视频下载

### 方式一：浏览器直接运行（推荐，完整 13 幕 + 原声配乐）
- 👉 **点击打开在线体验页**：**[https://huanghfzhufeng.github.io/the-last-boring-slide-zh/](https://huanghfzhufeng.github.io/the-last-boring-slide-zh/)**
- 建议在电脑端使用最新版 Chrome / Edge / Safari / Firefox 打开，**按 `F` 进入全屏，按 `A` 开启自动播放**（记得打开声音）。

### 方式二：从 Release 下载高清成品视频与离线单文件
所有大体积视频与离线单文件均托管在 **[Release v1.0.0](https://github.com/huanghfzhufeng/the-last-boring-slide-zh/releases/tag/v1.0.0)**（不占用 Git 克隆体积）：

| 交付文件（点击直下） | 规格说明 | 适用场景 |
| --- | --- | --- |
| [`the-last-boring-slide-zh.html`](https://github.com/huanghfzhufeng/the-last-boring-slide-zh/releases/download/v1.0.0/the-last-boring-slide-zh.html) | 4.8 MB 单文件 · 13 幕完整交互 | 离线收藏、本地双击播放、课堂/分享投屏 |
| [`the-last-boring-slide-zh-16x9-narrated-1080p.mp4`](https://github.com/huanghfzhufeng/the-last-boring-slide-zh/releases/download/v1.0.0/the-last-boring-slide-zh-16x9-narrated-1080p.mp4) | 1920×1080 @ 30fps · 2 分 22 秒 · 33.1 MB | 电脑横屏观看、带中文同步拆解与字幕 |
| [`the-last-boring-slide-zh-9x16-narrated.mp4`](https://github.com/huanghfzhufeng/the-last-boring-slide-zh/releases/download/v1.0.0/the-last-boring-slide-zh-9x16-narrated.mp4) | 1080×1920 @ 30fps · 2 分 22 秒 · 23.4 MB | 手机竖屏完整观看（保留 16:9 画面零裁切） |
| [`the-last-boring-slide-zh-16x9-original-audio-1080p.mp4`](https://github.com/huanghfzhufeng/the-last-boring-slide-zh/releases/download/v1.0.0/the-last-boring-slide-zh-16x9-original-audio-1080p.mp4) | 1920×1080 @ 30fps · 纯原声配乐 · 32.1 MB | 无口播纯沉浸体验、研究 WebGL 动效与原声 |

---

## 精选实机画面画廊（中文版实录）

<table>
  <tr>
    <td width="50%">
      <img src="./docs/screenshots/01-this-slide-is-bad.jpg" alt="自我觉醒：这页太无聊了" />
      <p align="center"><b>01 · 自我觉醒</b>：删掉无聊目录，敲出“这页太无聊了。”</p>
    </td>
    <td width="50%">
      <img src="./docs/screenshots/02-better-3d.jpg" alt="3D 立体字 更好" />
      <p align="center"><b>02 · 3D 光影实时渲染</b>：WebGL SDF 原生中文立体字“更好。”</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="./docs/screenshots/03-orbit-200h.jpg" alt="200小时 地球轨道趋势图" />
      <p align="center"><b>03 · 冲破大气层</b>：METR 独立工作时长趋势柱直冲地球轨道</p>
    </td>
    <td width="50%">
      <img src="./docs/screenshots/04-cognitive-anchor.jpg" alt="水下纸船 认知锚点" />
      <p align="center"><b>04 · 折纸船与锚点</b>：水下铁链隐喻人类思维中的旧经验锚点</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="./docs/screenshots/05-domino-30.jpg" alt="30块多米诺 1.3公里" />
      <p align="center"><b>05 · 三十步跃迁</b>：从 1 厘米一路倒向 1.3 公里高的巨塔</p>
    </td>
    <td width="50%">
      <img src="./docs/screenshots/06-select-all-sun.jpg" alt="PPT蓝色选框全选太阳" />
      <p align="center"><b>06 · 全选太阳</b>：用熟悉的蓝色 PPT 选框直接框住整颗恒星</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="./docs/screenshots/07-no-undo-menu.jpg" alt="编辑菜单与灰色撤销键" />
      <p align="center"><b>07 · 没有撤销键</b>：完整版独有场景，弹出汉化“编辑/撤销”菜单</p>
    </td>
    <td width="50%">
      <img src="./docs/screenshots/08-not-decided-yet.jpg" alt="太空绿洲 结局尚未定局" />
      <p align="center"><b>08 · 结局尚未定局</b>：撕裂水泥废墟后展开的轨道生态绿洲</p>
    </td>
  </tr>
</table>

---

## 完整 13 幕结构一览

原版网页共包含 13 个连贯场景（其中标有 ★ 的 5 幕在 X 上广为流传的 2 分半精简录屏中未出现，在中文版网页里全部完整保留并汉化）：

| 编号 | 场景 ID | 中文主题 | 核心画面与内容 |
| :---: | --- | --- | --- |
| 01 | `office` | 人工智能的未来 | 无聊白页自我编辑 → 9 种视觉风格“更好。”爆发 |
| 02 | `tower` | 真正的趋势图 | METR 独立任务时长柱从 4 分钟拔地而起冲向 200 小时太空轨道 |
| 03 | `boat` | 认知锚点 | 图表折成纸船落海 → 蓝光震断水下铁链 → 驶向落日 |
| 04 | `loop` ★ | 自我迭代闭环 | AI 编写代码并主导研发 → 累计思考年限计数器 |
| 05 | `swarm` ★ | 百万智能体 | 从 1 个到 3 万个、100 万个并行智能体的规模震撼 |
| 06 | `dominoes` | 三十步 | 1.5 倍递增的多米诺骨牌，从 1 厘米一路涨到 1.3 公里 |
| 07 | `calendar` ★ | 2027 时间线 | 按事件密度动态缩放的 2027 年日历网格 |
| 08 | `lamp` | 视野边界 | 无限嵌套的太空石拱门：你 → 爱因斯坦 → 全人类 → 超级智能 |
| 09 | `selectall` | 全选太阳 | 太阳总能量的二十万亿分之一 → 蓝色 PPT 选框“全选”戴森球 |
| 10 | `aim` ★ | 偏离一度 | 偏离 1 度的宇宙级误差与灰掉的“编辑 → 撤销”菜单 |
| 11 | `futures` | 两种结局 | 画面如纸撕开：死寂水泥废墟 vs 太空绿洲，“结局尚未定局” |
| 12 | `pile` ★ | 你就在这里 | 显示访问当天的真实中文日期，“这里，还是平缓的起点” |
| 13 | `questions` | 还有问题吗？ | 回到纯白幻灯片，光标敲出“你想要怎样的未来？”并微倾 1 度呼应第 10 幕 |

### 快捷键说明

| 按键 | 功能 | 按键 | 功能 |
| --- | --- | --- | --- |
| `→` / `空格` / `点击` | 下一页 / 推进节拍 | `←` | 上一页 |
| `A` | 开启 / 关闭自动播放 | `F` | 进入 / 退出全屏 |
| `M` | 开关 WebAudio 原声 | `O` | 打开 13 幕缩略图总览 |
| `N` / `P` | 演讲备注 / 独立备注窗 | `?` / `H` | 查看快捷键帮助 |

---

## 汉化不是简单替换文字：做了哪些工程改造

详细中英对照与代码定位见 [docs/localization-notes.md](./docs/localization-notes.md)，核心改造包括：

1. **全链路 CJK 字体栈补全**：原版内嵌字体（Unbounded / Geist / Anton / Pixel 等）仅含拉丁字形。我们在 `WT`、`Ln()` 与 2D 图表渲染器里保留了原版数字与英文展示字体，同时精准补齐 `PingFang SC / Hiragino Sans GB / Noto Sans SC / Microsoft YaHei` 回退栈，让 2D 排版与 3D Raymarching SDF 立体字（`W3("更好。")`）全部原生渲染中文。
2. **打字与删除动画速率重校准**：原版首幕（`Agenda` → `This slide is bad.` → `I can fix it.`）和尾幕（`I have one.` → `What do you want?`）硬编码了英文字符长度和逐字删打速率。脚本已按中文字符长度重新校准切片与计时公式，保证删字和打字节奏自然不抢拍。
3. **动态组件全量汉化**：包括 METR 轴刻度（`小时`）、2027 缩放日历的 12 个月份与星期表头、多米诺高度单位（`厘米 / 米 / 公里`）、“编辑 → 撤销”下拉菜单以及第 12 幕读取系统时钟生成的实时中文日期。
4. **可复现脚本构建**：所有改动均收敛在 [`scripts/localize.py`](./scripts/localize.py) 的确定性精确替换里，不依赖手工查找替换。

### 本地运行与从原版复现

```bash
# 1. 克隆仓库并本地启动静态服务（也可直接双击 index.html 打开）
git clone https://github.com/huanghfzhufeng/the-last-boring-slide-zh.git
cd the-last-boring-slide-zh
python3 -m http.server 8080
# 浏览器访问 http://localhost:8080

# 2. 如需自行基于英文原版 HTML 复现汉化构建
python3 scripts/localize.py --input path/to/original_en.html --output index.html
```

---

## 目录结构

```text
the-last-boring-slide-zh/
├── index.html                    # 完整 13 幕中文汉化单文件网页（4.8 MB，GitHub Pages 入口）
├── scripts/
│   └── localize.py               # 可复现汉化构建脚本
├── docs/
│   ├── preview.gif               # 11 秒精选动图预览
│   ├── localization-notes.md     # 13 幕详细汉化记录与技术说明
│   └── screenshots/              # 8 张 1280×720 实机高清截图
├── NOTICE.md                     # 原作者致谢、第三方组件与版权响应说明
├── LICENSE                       # MIT 协议（适用于本仓库新增脚本与文档）
└── README.md
```

---

## 致谢与维护

- **原作品创作**：Nikita（[@fluxxrider](https://x.com/fluxxrider)）· [原推文](https://x.com/fluxxrider/status/2125622238481371372) · [原版 Claude Artifact](https://claude.ai/artifact/Cy2d8Vn63CnzCtonA1LSah)
- **社区汉化与工程整理**：[@huanghfzhufeng](https://github.com/huanghfzhufeng)
- 本仓库仅作非商业学习交流与技术分享，欢迎提交 Issue 反馈任意场景的翻译打磨或字体适配建议。
