<div align="center">

# AE九转还魂丹skills · After Effects Tutorial Skills

**从老胡（将来会增加更多视频主）的教程中提炼的面向 AI 的丹药**

[简体中文](README.md) · [English](README.en.md)

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-blue.svg)](LICENSE)
[![教程数量](https://img.shields.io/badge/Tutorials-151%20(%E6%8C%81%E7%BB%AD%E6%9B%B4%E6%96%B0)-success.svg)](#已收录-skills-总览)
[![Reference Images](https://img.shields.io/badge/Reference%20Images-1219-orange.svg)](#已收录-skills-总览)
[![Source](https://img.shields.io/badge/Source-Bilibili%20AE%E8%83%A1%E8%80%81%E5%B8%88-fb7299.svg)](https://space.bilibili.com/360442264)

</div>

**AE九转还魂丹skills** 把 [AE胡老师](https://space.bilibili.com/360442264) 的教程整理成智能体可以检索、操作和核验的步骤。每份教程都含中文说明与配图。读者可以按界面手工操作，也可以用现有的 AE 接口实现同一套图层关系。

> **已取得原作者 [AE胡老师](https://space.bilibili.com/360442264) 授权**，将其部分公开教程整理为 AI 易读的 Skills，在 GitHub 非营利公开分享。授权不涵盖原视频再发布、商业使用或第三方素材转授权。

**[v0.7.1](https://github.com/MXINGXXX/aftereffects-tutorial-skills/releases/tag/v0.7.1)** · **151 份教程** · [选效总指引](skills/ae-skills-index/SKILL.md) · 1,219 张配图 · 147 个 GLB · [79 个 JSX 示例](SCRIPTED.md) · 5 份扩展参数表

[第六批 30 份新教程](#batch-6) 都能用 AE 的公开属性和脚本完成示例，不依赖 Element 3D 或私有面板。先看 [文字沙化](skills/ae-sand-type-dissolve/SKILL.md)、[逐圈翻牌](skills/ae-form-card-turn/SKILL.md) 或 [纸页飞字](skills/ae-flying-page-type/SKILL.md)。

## 三维模型和 P 粒子怎么选

49 份三维教程提供两种做法。**A** 在 Element 3D 的 Scene Setup 里改对象、组号和材质，界面步骤可用 Computer Use 或 OK Use。**B** 直接使用 `assets/model.glb`，或按文中的提示词在 Blender 重建。需要独立旋转、折叠或生长时，用 `assets/parts/` 里的分件替代整件。

- [风车](skills/ae-cartoon-windmill-spin/SKILL.md) · [导入图解](skills/ae-cartoon-windmill-spin/images/glb-import.jpg)：右下选「所有文件」，点 GLB，左侧「格式」选「3D 模型」，「导入为」保持「素材」。拖入合成后核对高级 3D 和模型层。
- [水下罗盘](skills/ae-compass-underwater-bubbles/SKILL.md) · [开关对照](skills/ae-compass-underwater-bubbles/images/particular-check.jpg)：罗盘来自 GLB，气泡由独立 Particular 层生成。40 份技能讲解 Particular 粒子控制，常规参数可直接从 AE 效果控件调整，无需进入 Designer。
- [纸鹤定格](skills/ae-time-freeze-trail/SKILL.md) · [粒子穿插](skills/ae-e3d-particle-interaction/SKILL.md)：前者用单体透明动画采样，后者用同机位深度控制遮挡。GLB 是静态教学模型，连续形变、流体与折射依各篇说明另做。

## 无需鼠标的示例

**79 份技能附有 `scripts/build.jsx`：36 份仅用 AE 自带功能，43 份使用可直接写入参数的插件。** 在测试工程运行会新增可编辑合成。先看「快速复现」和三帧图，再按需要读原教程参数。示例演示核心机制，素材和做法与原片的差异在文中单独说明。

### 仅用 AE 自带功能（36 份，以下为选例）

| 要做的画面 | 从这里开始 |
| --- | --- |
| 火焰与冲击 | [动漫火焰](skills/ae-anime-fire/SKILL.md) · [火圈转场](skills/ae-cartoon-fire-transition/SKILL.md) · [黑白冲击](skills/ae-bw-impact-flash/SKILL.md) · [电波扩散](skills/ae-radio-wave-expand/SKILL.md) · [七彩背光](skills/ae-prismatic-rays/SKILL.md) |
| 文字 | [逐字飘入](skills/ae-per-character-drift/SKILL.md) · [剪影变字](skills/ae-silhouette-type-morph/SKILL.md) · [翻牌错色](skills/ae-text-flip-anim/SKILL.md) · [透视拖尾](skills/ae-text-trail/SKILL.md) · [斜纹显字](skills/ae-ink-displace-type/SKILL.md) · [半字炫光](skills/ae-split-glare-title/SKILL.md) |
| 材质、遮挡与转场 | [抽帧白边](skills/ae-cartoon-card-character/SKILL.md) · [多条擦除](skills/ae-cartoon-transition/SKILL.md) · [胶卷环绕](skills/ae-film-strip-orbit/SKILL.md) · [玻璃折射](skills/ae-glass-slice-effect/SKILL.md) · [螺旋碎片](skills/ae-spiral-film-shatter/SKILL.md) · [水彩线条](skills/ae-watercolor-line-bg/SKILL.md) · [白缝分片](skills/ae-voronoi-split/SKILL.md) |
| 卡片与频谱 | [分块翻转标题](skills/ae-flip-title-v3/SKILL.md) · [双面翻牌](skills/ae-card-atlas-flip/SKILL.md) · [光标扫牌](skills/ae-cursor-card-magnify/SKILL.md) · [环形频谱](skills/ae-stylized-audio-spectrum/SKILL.md) · [频谱显字](skills/ae-spectrum-type-matte/SKILL.md) · [透视频谱墙](skills/ae-spectrum-sidewalls/SKILL.md) |

![火圈转场原生示例：日景、过渡中间帧、夜景](skills/ae-cartoon-fire-transition/images/native-preview.jpg)

### 需安装对应插件（43 份）

[查看插件示例清单与实测帧](SCRIPTED.md)。示例通过普通效果属性控制 Particular、Form、Mir 3 等插件，不要求打开私有编辑器。请先确认所用版本的参数是否可写。

## 更新摘要

- **v0.7.1（2026-12-28）**：新增 [ae-skills-index](skills/ae-skills-index/SKILL.md)。六张选效表按画面串起 151 份教程，另附四个组合示例。比如“光带绕到人物背后”，可以分别查光带轨迹和前后遮挡。

- **v0.7.0（2026-12-28）**：新增 30 份教程、229 张标注图、30 个可编辑 JSX 与 30 张三帧实测图。30 个脚本在 AE 24.6.2 分别运行，检查 90 个画面和 49 条表达式。12 个示例仅用原生功能，14 个使用 Particular（其中 1 个另需 3D Stroke），4 个使用 Form。

- **v0.6.0（2026-12-28）**：翻新 67 份技能（49 份三维与 26 份 Particular，交叉 8 份）。新增 49 张脱敏导入图、8 张粒子开关对照图。147 个原创 GLB 含 49 个整件及 98 个分件，总计 38.42 MB，最大单件 1.92 MB。

- **v0.5.0（2026-12-28）**：新增 10 份教程，逐项复核旧版 111 份并翻新其中 39 份。在 AE 24.6.2 中运行 49 个示例，检查 147 个采样画面与 257 条表达式。另用非音乐测试信号核对 4 个音频驱动示例。

- **v0.4.0（2026-12-24）**：新增第四批 **40 份** 进阶 E3D / 流体 / 物理 / 粒子与原生实战 Skills（281 张高清标注图，全部附精确 B 站 BV 链接），总计达 **111 份 Skills / 782 张标注图**；新增 `RealFlow 10` 流体、`BR Projection` 地面投影、`Cut By Mask` 翻转标题及大量《崩坏》/《明日方舟》/《酒鬼女神》/MC 方块风实战管线。
- **v0.3.0（2026-12-24）**：新增第三批 **20 份** 基础/风格化/2D/动效与物理扩展 Skills（137 张高清标注图，全部附精确 B 站 BV 链接），总计达 **71 份 Skills / 501 张标注图**；覆盖纯原生燃烧转场、文字翻转、水彩线条背景、电波扩散，以及 `PhysicDesk`、`Physic3D`、`Newton 4`、`Transformer` 扩展等新管线。
- **v0.2.0（2026-12-24）**：新增第二批 **44 份** After Effects 实战 Skills（316 张高清标注图 + 4 份长教程全量参数表）；全部 **51 份** Skills 统一补充顶部与步骤级 **`[需插件: ...]` / `[纯 AE 原生]`** 清晰标注；统一升级为**供应商中立 AE MCP 规范**（不写死特定 MCP 工具名，按通用桥接能力与 `ok-use → computer use → 模板/人工` 三级链描述）。
- **v0.1.0（2026-12-24）**：首发 **7 份** 核心特效 Skills（48 张高清标注图 + 1 份参数表）。

---

## 目录

- [无需鼠标的示例](#无需鼠标的示例)
- [依赖与验证范围](#依赖与验证范围)
- [已收录 Skills 总览（151 份）](#已收录-skills-总览)
- [使用方式](#使用方式)
- [来源致谢与提炼模型说明](#来源致谢与提炼模型说明)
- [AE MCP 兼容性、插件标注与常见问题](#ae-mcp-兼容性插件标注与常见问题)
- [后续更新路线图](#后续更新路线图)
- [许可协议与版权声明](#许可协议与版权声明)

---

## 依赖与验证范围

目录表列原教程的主要依赖，替代方案与脚本依赖见各篇开头。AE 24.6.2 已逐个导入和渲染 147 个 GLB，复跑 17 个 Particular 示例（46 个实例），另测 8 组混合场景的 11 个独立粒子层。验证覆盖模型和关键机制；四系统烟花只核对主系统与可见字段。BAO Boa、Fluxion、AutoFill 仍待安装复测。

**来源待复核**：第 76 项的存档帧是三维卡牌，第 89 项是流体面板里的酒杯塔。两者均与旧稿的原生讲解不一致，暂勿据此推断原片操作。

## 已收录 Skills 总览

### 第一批 · v0.1.0（7 份核心特效）

| # | Skill（点击阅读） | 效果简介 | 插件类型 | 具体插件 / 效果 | B站原视频 | 时长 | 配图 |
| :-: | :--- | :--- | :-: | :--- | :-: | :-: | :-: |
| 1 | [`ae-glass-crack-glow`](skills/ae-glass-crack-glow/SKILL.md) | 玻璃破碎与裂缝紫粉自发光、放射光芒 | 第三方插件 | Element 3D · Deep Glow · Trapcode Shine | [BV1yk4y1U7no](https://www.bilibili.com/video/BV1yk4y1U7no/) | `05:03` | 7 张 |
| 2 | [`ae-anime-fire`](skills/ae-anime-fire/SKILL.md) | 赛璐璐火焰、分色与动态镂空 | 核心原生 | Deep Glow 可用双层原生发光替代 | [BV1b2K5e8EFm](https://www.bilibili.com/video/BV1b2K5e8EFm/) | `06:39` | 9 张 |
| 3 | [`ae-pv-tech-transition`](skills/ae-pv-tech-transition/SKILL.md) · [`参数表`](skills/ae-pv-tech-transition/references/parameter-sheet.md) | 漫剪 PV 像素腐蚀消散转场（含全量参数表） | 第三方插件 | Trapcode Form · Particular · Deep Glow | [BV1LhN7e5E4z](https://www.bilibili.com/video/BV1LhN7e5E4z/) | `19:38` | 11 张 |
| 4 | [`ae-text-string-connect`](skills/ae-text-string-connect/SKILL.md) | 木偶吊线 / 文字 3D 牵线联动（附原生 createPath 替代） | 第三方插件 | Rowbyte Plexus 3.x | [BV1oMZSBVEKE](https://www.bilibili.com/video/BV1oMZSBVEKE/) | `03:39` | 6 张 |
| 5 | [`ae-time-freeze-trail`](skills/ae-time-freeze-trail/SKILL.md) | 《明日方舟》PV 风时间静止/定格残影拖尾 | 第三方插件 | Trapcode Particular · Element 3D (可选) | [BV1sijczvEKC](https://www.bilibili.com/video/BV1sijczvEKC/) | `04:45` | 8 张 |
| 6 | [`ae-concept-line-motion`](skills/ae-concept-line-motion/SKILL.md) | 抽象概念 3D 线条流体雕塑（零外部素材） | 第三方插件 | Element 3D (2.2.3) | [BV1auyPzZEQJ](https://www.bilibili.com/video/BV1auyPzZEQJ/) | `03:22` | 7 张 |
| 7 | [`ae-mc-text-converge`](skills/ae-mc-text-converge/SKILL.md) | Minecraft 风格像素方块文字斜向羽化汇聚 | 第三方插件 | Trapcode Form · Deep Glow 2 (可选原生 Glow) | [BV1BhCxzFEPz](https://www.bilibili.com/video/BV1BhCxzFEPz/) | `04:18` | 7 张 |

### 第二批 · v0.2.0（44 份扩展合集）

> 未能通过公开 API 自动反查到 BV 号的视频均已如实标注 `[UP主页]`，绝不编造链接；可前往 [AE胡老师空间](https://space.bilibili.com/360442264) 搜索对应标题。

| # | Skill（点击阅读） | 分类 | 效果简介 | 插件标注 | 来源 | 时长 | 配图 |
| :-: | :--- | :-: | :--- | :--- | :-: | :-: | :-: |
| 8 | [`ae-2027-import-model-anim`](skills/ae-2027-import-model-anim/SKILL.md) | `纯原生 / 3D管线` | FBX 烘焙动画导入 AE 2027 高级 3D 与动画选项载入 | **原生** · AE 原生（需外部 FBX） | [BV1nKsE6EEzr](https://www.bilibili.com/video/BV1nKsE6EEzr/) | `03:56` | 6 张 |
| 9 | [`ae-cartoon-transition`](skills/ae-cartoon-transition/SKILL.md) | 原生 / 转场 | 径向渐变驱动三色条形擦除 | Card Wipe | [UP主页](https://space.bilibili.com/360442264) | `03:58` | 7 张 |
| 10 | [`ae-glass-slice-effect`](skills/ae-glass-slice-effect/SKILL.md) | 原生 / 材质 | 长虹玻璃折射与错位抖动 | CC Blobbylize | [BV17pUaztEQY](https://www.bilibili.com/video/BV17pUaztEQY/) | `03:21` | 7 张 |
| 11 | [`ae-bw-impact-flash`](skills/ae-bw-impact-flash/SKILL.md) | 原生 / 风格化 | 黑白闪冲击与横拉笔触 | CC Threshold | [UP主页](https://space.bilibili.com/360442264) | `04:15` | 7 张 |
| 12 | [`ae-cartoon-card-character`](skills/ae-cartoon-card-character/SKILL.md) | 原生 / 风格化 | 抽帧抖动的卡片白边 | 简单阻塞工具、毛边 | [UP主页](https://space.bilibili.com/360442264) | `02:45` | 7 张 |
| 13 | [`ae-text-trail`](skills/ae-text-trail/SKILL.md) | 原生 / 文字 | 描边文字透视推进与残影 | Echo | [UP主页](https://space.bilibili.com/360442264) | `02:20` | 7 张 |
| 14 | [`ae-spiral-film-shatter`](skills/ae-spiral-film-shatter/SKILL.md) | 原生 / 破碎 | 螺旋胶卷局部碎裂 | CC Cylinder、Shatter | [UP主页](https://space.bilibili.com/360442264) | `06:08` | 8 张 |
| 15 | [`ae-stylized-audio-spectrum`](skills/ae-stylized-audio-spectrum/SKILL.md) | 核心原生 / 音频 | 环形透视频谱 | 3D Stroke 可选 | [UP主页](https://space.bilibili.com/360442264) | `04:10` | 7 张 |
| 16 | [`ae-gift-box-fold`](skills/ae-gift-box-fold/SKILL.md) | `纯原生 / 3D合成` | 6 面 3D 礼盒铰链折叠疾转切换真实礼盒 | **原生+插件** · 原生折叠 + E3D (可选) | [UP主页](https://space.bilibili.com/360442264) | `07:52` | 9 张 |
| 17 | [`ae-infinite-fireworks`](skills/ae-infinite-fireworks/SKILL.md) | `粒子 / Particular` | 单实例 4 系统无限烟花级联爆开与拖尾 | **插件** · Trapcode Particular V2027+ | [BV1cgnz6aEAo](https://www.bilibili.com/video/BV1cgnz6aEAo/) | `05:55` | 8 张 |
| 18 | [`ae-anime-color-ribbons`](skills/ae-anime-color-ribbons/SKILL.md) | `粒子 / Particular` | 立体五色动漫彩带扭转飘带 | **插件** · Trapcode Particular | [BV1X2yozVEnQ](https://www.bilibili.com/video/BV1X2yozVEnQ/) | `04:27` | 7 张 |
| 19 | [`ae-cartoon-bouncy-bg`](skills/ae-cartoon-bouncy-bg/SKILL.md) | `粒子 / Particular` | 卡通 Q 弹网格背景（含弹性表达式 & Start at Birth 避坑） | **插件** · Trapcode Particular (附原生替代) | [BV1pvy6z2Epv](https://www.bilibili.com/video/BV1pvy6z2Epv/) | `04:16` | 7 张 |
| 20 | [`ae-character-space`](skills/ae-character-space/SKILL.md) | `粒子 / Particular` | 多字体 3D 字符上升空间（26 帧裁剪避坑） | **插件** · Trapcode Particular | [UP主页](https://space.bilibili.com/360442264) | `05:14` | 7 张 |
| 21 | [`ae-heart-particle-burst`](skills/ae-heart-particle-burst/SKILL.md) | `粒子 / Particular` | 爱心粒子圆盘爆开先快后慢与延迟湍流飘散 | **插件** · Trapcode Particular · Deep Glow | [UP主页](https://space.bilibili.com/360442264) | `06:03` | 8 张 |
| 22 | [`ae-particle-waterfall`](skills/ae-particle-waterfall/SKILL.md) | `粒子 / Particular` | 双组粒子蒙太奇拆分意境瀑布（圆环图层发射） | **插件** · Trapcode Particular | [UP主页](https://space.bilibili.com/360442264) | `08:23` | 9 张 |
| 23 | [`ae-silky-light-ribbon`](skills/ae-silky-light-ribbon/SKILL.md) | `粒子 / Particular` | 绚丽丝光上下穿梭背景（1:10 细条精灵） | **插件** · 3D Stroke · Particular · Starglow · Deep Glow | [UP主页](https://space.bilibili.com/360442264) | `05:01` | 8 张 |
| 24 | [`ae-glowing-speed-lines`](skills/ae-glowing-speed-lines/SKILL.md) | `粒子 / Particular` | 圆环发射锥形流光速度线与等距冲击波隧道 | **插件** · Trapcode Particular · Deep Glow (可选) | [UP主页](https://space.bilibili.com/360442264) | `06:19` | 8 张 |
| 25 | [`ae-black-sphere-effect`](skills/ae-black-sphere-effect/SKILL.md) | `粒子 / Particular` | 黑球星盘黑洞与红白条纹吸积环（CC Flo Motion） | **插件** · Trapcode Particular + AE 原生 | [UP主页](https://space.bilibili.com/360442264) | `09:00` | 9 张 |
| 26 | [`ae-anime-op-light-rays`](skills/ae-anime-op-light-rays/SKILL.md) · [`参数表`](skills/ae-anime-op-light-rays/references/parameter-sheet.md) | `粒子 / OP光线` | 动漫 OP 光线三镜头（光流线 / Form 星云球 / 方形光柱） | **插件** · Particular · Form · Starglow (可选) | [UP主页](https://space.bilibili.com/360442264) | `19:21` | 11 张 |
| 27 | [`ae-anime-text-motion`](skills/ae-anime-text-motion/SKILL.md) | `粒子 / Form` | 动漫文字阵列 7×6 水波扩散与双蒙版晕染 | **插件** · Trapcode Form + AE 原生 | [UP主页](https://space.bilibili.com/360442264) | `10:11` | 9 张 |
| 28 | [`ae-flower-sea-anim`](skills/ae-flower-sea-anim/SKILL.md) | `粒子 / Form` | 摇曳花海 3D 阵列（循环闭环 + Shading 受光） | **插件** · Trapcode Form + AE 原生 | [UP主页](https://space.bilibili.com/360442264) | `06:33` | 8 张 |
| 29 | [`ae-cartoon-tears`](skills/ae-cartoon-tears/SKILL.md) | `粒子 / Form` | 卡通方块像素眼泪贴图驱动（附原生像素化替代） | **插件** · Trapcode Form (附原生替代) | [UP主页](https://space.bilibili.com/360442264) | `03:05` | 7 张 |
| 30 | [`ae-mc-cartoon-map`](skills/ae-mc-cartoon-map/SKILL.md) | `3D地形 / Mir` | MC 方块风非洲卡通立体地图（高度图置换） | **插件** · Trapcode Mir 3 + AE 原生 | [BV16sxx6GEBU](https://www.bilibili.com/video/BV16sxx6GEBU/) | `04:21` | 8 张 |
| 31 | [`ae-abstract-growth-transition`](skills/ae-abstract-growth-transition/SKILL.md) | `3D地形 / Mir` | 马赛克叠化驱动 Mir 抽象立体像素生长转场 | **插件** · Trapcode Mir 3 + AE 原生 | [UP主页](https://space.bilibili.com/360442264) | `06:41` | 9 张 |
| 32 | [`ae-cartoon-lines`](skills/ae-cartoon-lines/SKILL.md) | `3D空间 / EchoSpace` | 强透视双眼圆环隧道（含纯原生 3D index 替代） | **插件** · Trapcode EchoSpace (附原生替代) | [UP主页](https://space.bilibili.com/360442264) | `02:47` | 7 张 |
| 33 | [`ae-card-dealing-anim`](skills/ae-card-dealing-anim/SKILL.md) | `3D / Element 3D` | 3D 逐张发牌散牌动画（Animation Engine 形状顺序） | **插件** · Element 3D (2.2.3) | [UP主页](https://space.bilibili.com/360442264) | `04:15` | 8 张 |
| 34 | [`ae-text-space`](skills/ae-text-space/SKILL.md) | `3D / Element 3D` | 视觉错觉空间投射文字/图片（Anamorphic 阶梯 OBJ） | **插件** · Element 3D (2.2.3) | [UP主页](https://space.bilibili.com/360442264) | `05:18` | 8 张 |
| 35 | [`ae-stylized-scene-v1`](skills/ae-stylized-scene-v1/SKILL.md) | `3D / Element 3D` | 风格化黑白 3D 书本按人物轮廓炸开（Layer 发射） | **插件** · Element 3D · 3D Stroke | [UP主页](https://space.bilibili.com/360442264) | `06:06` | 8 张 |
| 36 | [`ae-stylized-scene-v2`](skills/ae-stylized-scene-v2/SKILL.md) | `3D / Element 3D` | 黑白高光阈值 + 白描边 3D 心形升空阵列 | **插件** · Element 3D + AE 原生 | [UP主页](https://space.bilibili.com/360442264) | `03:17` | 7 张 |
| 37 | [`ae-anime-mirror-character`](skills/ae-anime-mirror-character/SKILL.md) | `3D / Element 3D` | E3D 雕花圆镜多图阵列与玻璃反光叠加 | **插件** · Element 3D + AE 原生 | [UP主页](https://space.bilibili.com/360442264) | `12:00` | 9 张 |
| 38 | [`ae-umbrella-page-flip`](skills/ae-umbrella-page-flip/SKILL.md) · [`参数表`](skills/ae-umbrella-page-flip/references/parameter-sheet.md) | `3D混合 / E3D+粒子` | 意境雨伞翻书（Force Opacity 99 + 弯曲 + 掉落星星） | **插件** · Element 3D · Trapcode Particular | [UP主页](https://space.bilibili.com/360442264) | `15:08` | 11 张 |
| 39 | [`ae-glowing-light-lines`](skills/ae-glowing-light-lines/SKILL.md) · [`参数表`](skills/ae-glowing-light-lines/references/parameter-sheet.md) | `3D混合 / E3D+粒子` | 金色流光线条、星点与 E3D 预渲染翻飞书页 | **插件** · Particular · Element 3D · Deep Glow(可选) | [BV1NSytzUEuA](https://www.bilibili.com/video/BV1NSytzUEuA/) | `15:24` | 12 张 |
| 40 | [`ae-anime-petal-rain`](skills/ae-anime-petal-rain/SKILL.md) | `3D混合 / E3D+粒子` | 动漫花瓣雨（E3D 预渲染 + 流体 + Deep Glow 2 色差） | **插件** · Element 3D · Particular · Deep Glow 2 | [UP主页](https://space.bilibili.com/360442264) | `04:43` | 8 张 |
| 41 | [`ae-e3d-particle-interaction`](skills/ae-e3d-particle-interaction/SKILL.md) | `3D混合 / E3D+粒子` | E3D × Particular 真实前后穿插（Z-Buffer 深度交互） | **插件** · Element 3D · Trapcode Particular | [UP主页](https://space.bilibili.com/360442264) | `09:39` | 10 张 |
| 42 | [`ae-split-animation`](skills/ae-split-animation/SKILL.md) | `节点粒子 / Stardust` | 翅膀分裂拖尾动画（13 节点拓扑 + 窗口产卵） | **插件** · Superluminal Stardust | [UP主页](https://space.bilibili.com/360442264) | `09:16` | 8 张 |
| 43 | [`ae-energy-flow`](skills/ae-energy-flow/SKILL.md) | `节点粒子 / Stardust` | 路径变形能量流带（500×3000 烟雾贴图 + Deep Glow） | **插件** · Stardust · Deep Glow | [UP主页](https://space.bilibili.com/360442264) | `07:33` | 8 张 |
| 44 | [`ae-flying-film-strip`](skills/ae-flying-film-strip/SKILL.md) | `节点粒子 / Stardust` | 3D 空间胶卷飞舞与 Replica 阵列（景深虚化） | **插件** · Superluminal Stardust | [UP主页](https://space.bilibili.com/360442264) | `11:28` | 8 张 |
| 45 | [`ae-sword-stream-converge`](skills/ae-sword-stream-converge/SKILL.md) | `节点粒子 / Stardust` | 多重青铜剑流螺旋汇聚（路径灯序与双开定向纠偏） | **插件** · Superluminal Stardust | [UP主页](https://space.bilibili.com/360442264) | `10:31` | 8 张 |
| 46 | [`ae-watery-anime-eyes`](skills/ae-watery-anime-eyes/SKILL.md) | `节点粒子 / Stardust` | 3D Volume 液态泪柱（IOR 1.333）+ 原生焦散合成 | **插件** · Stardust + AE 原生焦散 | [UP主页](https://space.bilibili.com/360442264) | `07:47` | 8 张 |
| 47 | [`ae-fingerprint-transition`](skills/ae-fingerprint-transition/SKILL.md) · [`参数表`](skills/ae-fingerprint-transition/references/parameter-sheet.md) | `节点粒子 / Stardust` | 指纹转场 → 3D 档案箱群与浮现红指纹地面（12 节点） | **插件** · Element 3D · Stardust + AE 原生 | [BV1VP3x6dEqL](https://www.bilibili.com/video/BV1VP3x6dEqL/) | `22:15` | 11 张 |
| 48 | [`ae-particle-flow`](skills/ae-particle-flow/SKILL.md) | `专精插件 / 流场` | Fluxion v1.1 遮罩矢量场曲线粒子流动（防崩实核） | **插件** · Fluxion v1.1+ (GPU) | [UP主页](https://space.bilibili.com/360442264) | `05:02` | 6 张 |
| 49 | [`ae-line-maze`](skills/ae-line-maze/SKILL.md) | `专精插件 / 路径` | 等距箭头线条迷宫解谜动画（BAO Boa / Trim Paths 替代） | **插件** · BAO Boa (附原生替代) | [UP主页](https://space.bilibili.com/360442264) | `05:30` | 6 张 |
| 50 | [`ae-maze-growth-anim`](skills/ae-maze-growth-anim/SKILL.md) | `专精插件 / 生长` | 双层水波电路迷宫生长（mazeFX + AutoFill 突破 5 点） | **插件/脚本** · mazeFX · AutoFill v1.1.5 | [UP主页](https://space.bilibili.com/360442264) | `07:12` | 8 张 |
| 51 | [`ae-lyric-morph-motion`](skills/ae-lyric-morph-motion/SKILL.md) | `脚本动效 / 文字` | 歌词文字拆分变形与拖尾连线（含原生替代） | **脚本** · TextExploder · Super Morphings 1.0.2 | [UP主页](https://space.bilibili.com/360442264) | `04:16` | 6 张 |


### 第三批 · v0.3.0（20 份基础 / 风格化 / 2D / 动效与物理扩展）

| # | Skill（点击阅读） | 分类 | 效果简介 | 插件标注 | B站原视频 | 时长 | 配图 |
| :-: | :--- | :-: | :--- | :--- | :-: | :-: | :-: |
| 52 | [`ae-cartoon-fire-transition`](skills/ae-cartoon-fire-transition/SKILL.md) | 核心原生 / 转场 | 错帧反转 Alpha 火圈揭图 | Deep Glow 可选 | [BV1rzUyzNEZV](https://www.bilibili.com/video/BV1rzUyzNEZV/) | `02:33` | 7 张 |
| 53 | [`ae-stylized-text-collision`](skills/ae-stylized-text-collision/SKILL.md) | `物理扩展 / 3D` | 文字拆字母 3D 刚体碰撞掉落与油画风格化 | **扩展/插件** · Physic3D (AE 2026.3+) · Video Gogh | [BV1uJUkzgE6y](https://www.bilibili.com/video/BV1uJUkzgE6y/) | `06:36` | 8 张 |
| 54 | [`ae-cartoon-rope-text`](skills/ae-cartoon-rope-text/SKILL.md) | `物理扩展 / 文字` | 弹性绳索悬挂卡通文字坠落摆动 | **扩展** · PhysicDesk v2.4.440 | [BV1z7UrzQEh7](https://www.bilibili.com/video/BV1z7UrzQEh7/) | `03:22` | 6 张 |
| 55 | [`ae-rhythm-cube-wave`](skills/ae-rhythm-cube-wave/SKILL.md) | `3D / Element 3D` | 音游风 3D 铬金属方块阵列噪波起伏 | **插件** · Element 3D (2.2.3) | [BV1YzUozXEpP](https://www.bilibili.com/video/BV1YzUozXEpP/) | `02:54` | 7 张 |
| 56 | [`ae-candy-rubik-anim`](skills/ae-candy-rubik-anim/SKILL.md) | `3D / Element 3D` | Candy 风白边镂空 3×1×3 魔方拼图动画 | **插件** · Element 3D (2.2.3) | [BV1ebUrz5Ett](https://www.bilibili.com/video/BV1ebUrz5Ett/) | `03:39` | 7 张 |
| 57 | [`ae-coiled-text-flow`](skills/ae-coiled-text-flow/SKILL.md) | `节点粒子 / Stardust` | 灯光路径变形 3D 双面交错盘绕文字丝带 | **插件** · Superluminal Stardust | [BV1saUYzgEMY](https://www.bilibili.com/video/BV1saUYzgEMY/) | `06:01` | 7 张 |
| 58 | [`ae-creative-transition-99`](skills/ae-creative-transition-99/SKILL.md) | `CEP 扩展 / 转场` | 折纸鸽子 3D 翻转创意转场（Extended 预设） | **扩展** · Transformer CEP | [BV1mmmUzHEkZ](https://www.bilibili.com/video/BV1mmmUzHEkZ/) | `01:44` | 6 张 |
| 59 | [`ae-cartoon-glass-shatter`](skills/ae-cartoon-glass-shatter/SKILL.md) | `3D / Element 3D` | 径向紫粉折射卡通玻璃碎片炸开 | **插件** · Element 3D · Motion Design | [BV1DRCXztEDG](https://www.bilibili.com/video/BV1DRCXztEDG/) | `02:54` | 8 张 |
| 60 | [`ae-cartoon-water-petals`](skills/ae-cartoon-water-petals/SKILL.md) | `3D混合 / 原生焦散` | 卡通水面 3D 花瓣倒影与原生焦散涟漪 | **插件+原生** · Element 3D + AE 焦散 | [BV1UNC2zqE6E](https://www.bilibili.com/video/BV1UNC2zqE6E/) | `06:02` | 8 张 |
| 61 | [`ae-cartoon-pendulum-balls`](skills/ae-cartoon-pendulum-balls/SKILL.md) | `3D / Element 3D` | 四色星空玻璃牛顿摆球单摆循环动画 | **插件** · Element 3D (2.2) | [BV1NRC2zNEph](https://www.bilibili.com/video/BV1NRC2zNEph/) | `10:34` | 9 张 |
| 62 | [`ae-cartoon-letter-drop`](skills/ae-cartoon-letter-drop/SKILL.md) | `物理扩展 / 文字` | 卡通问号字母线发射物理掉落堆积 | **扩展** · PhysicDesk v2.4.440 | [BV1KSCWzuERc](https://www.bilibili.com/video/BV1KSCWzuERc/) | `03:10` | 7 张 |
| 63 | [`ae-creative-text-anim`](skills/ae-creative-text-anim/SKILL.md) | `物理插件 / 文字` | 拆解文字 3D 拧发条 + 逐节生长 + 刚体坍塌 | **插件+原生** · Newton 4 + AE 原生 | [BV1U5CEzoEsa](https://www.bilibili.com/video/BV1U5CEzoEsa/) | `09:32` | 8 张 |
| 64 | [`ae-text-flip-anim`](skills/ae-text-flip-anim/SKILL.md) | 原生 / 文字 | 双面翻牌与 RGB 描边拖尾 | Card Wipe | [BV13bC7zbEV9](https://www.bilibili.com/video/BV13bC7zbEV9/) | `06:55` | 8 张 |
| 65 | [`ae-cartoon-film-strip`](skills/ae-cartoon-film-strip/SKILL.md) | `专精插件 / 路径` | 3D 扭转彩斑卡通胶卷流动与硬边白投影 | **插件** · BAO Boa | [BV1roCYzsEi5](https://www.bilibili.com/video/BV1roCYzsEi5/) | `05:39` | 7 张 |
| 66 | [`ae-radio-wave-expand`](skills/ae-radio-wave-expand/SKILL.md) | 核心原生 / 风格化 | 亮度遮罩双层扩散环 | Deep Glow 可选 | [BV15DCFznErd](https://www.bilibili.com/video/BV15DCFznErd/) | `04:58` | 7 张 |
| 67 | [`ae-watercolor-ink-flow`](skills/ae-watercolor-ink-flow/SKILL.md) | `粒子 / Particular` | 水彩墨条多系统父子拖尾与时间取样染色 | **插件** · Trapcode Particular | [BV1qekkzMEgG](https://www.bilibili.com/video/BV1qekkzMEgG/) | `06:19` | 9 张 |
| 68 | [`ae-block-image-transition`](skills/ae-block-image-transition/SKILL.md) | `3D / Element 3D` | 网格自动追踪切片 Z 轴 8 层方块穿梭转场 | **插件** · Element 3D | [BV1g71vzmEoG](https://www.bilibili.com/video/BV1g71vzmEoG/) | `03:53` | 7 张 |
| 69 | [`ae-cartoon-windmill-spin`](skills/ae-cartoon-windmill-spin/SKILL.md) | `3D混合 / E3D+粒子` | 弯曲四叶卡通风车阵列与风吹叶片粒子 | **插件** · Element 3D · Particular | [BV1x71QzQE7b](https://www.bilibili.com/video/BV1x71QzQE7b/) | `06:55` | 10 张 |
| 70 | [`ae-cartoon-star-transition`](skills/ae-cartoon-star-transition/SKILL.md) | `粒子 / Particular` | 卡通四芒星精灵渐变上色与白描边转场 | **插件** · Trapcode Particular + AE 原生 | [BV1Voy6zaEwg](https://www.bilibili.com/video/BV1Voy6zaEwg/) | `04:15` | 8 张 |
| 71 | [`ae-watercolor-line-bg`](skills/ae-watercolor-line-bg/SKILL.md) | 原生 / 背景 | 水彩流动竖纹 | 分形杂色、画笔描边 | [BV18GyozqEAs](https://www.bilibili.com/video/BV18GyozqEAs/) | `03:35` | 7 张 |

### 第四批 · v0.4.0（40 份进阶 E3D / 流体 / 物理 / 粒子与原生实战）

| # | Skill（点击阅读） | 分类 | 效果简介 | 插件标注 | B站原视频 | 时长 | 配图 |
| :-: | :--- | :-: | :--- | :--- | :-: | :-: | :-: |
| 72 | [`ae-magic-card-effect`](skills/ae-magic-card-effect/SKILL.md) | `3D混合 / E3D+粒子` | 3D 翻转魔法卡牌与环形流光描边 | **插件** · E3D · Trapcode 3D Stroke | [BV1DnStzKEGn](https://www.bilibili.com/video/BV1DnStzKEGn/) | `14:22` | 8 张 |
| 73 | [`ae-weapon-particle-glow`](skills/ae-weapon-particle-glow/SKILL.md) | `粒子 / Particular` | 武器轮廓粒子流光与拖尾辉光 | **插件** · Trapcode Particular | [BV1aXUQzBE7U](https://www.bilibili.com/video/BV1aXUQzBE7U/) | `09:37` | 8 张 |
| 74 | [`ae-particle-driven-audio`](skills/ae-particle-driven-audio/SKILL.md) | `粒子 / Form` | 音频振幅驱动 3D 粒子阵列波形 | **插件** · Trapcode Form · Sound Keys (可选) | [BV1VhUXzkEjV](https://www.bilibili.com/video/BV1VhUXzkEjV/) | `10:33` | 8 张 |
| 75 | [`ae-palm-city-effect`](skills/ae-palm-city-effect/SKILL.md) | `3D / Element 3D` | 掌中悬浮 3D 微缩城市立体合成 | **插件** · Element 3D v2 | [BV1sCUDzdE74](https://www.bilibili.com/video/BV1sCUDzdE74/) | `10:31` | 9 张 |
| 76 | [`ae-book-open-effect`](skills/ae-book-open-effect/SKILL.md) | `纯原生 / 3D合成` | 纯原生 3D 图层翻转打开图书动画 | **旧稿，录屏待复核** | [BV1fQUUzrEpN](https://www.bilibili.com/video/BV1fQUUzrEpN/) | `14:08` | 7 张 |
| 77 | [`ae-desk-xmas-tree-converge`](skills/ae-desk-xmas-tree-converge/SKILL.md) | `3D混合 / E3D+粒子` | 桌面圣诞树星光粒子汇聚成树 | **插件** · E3D (2.2.3) · Form · Starglow | [BV15PU6zkELE](https://www.bilibili.com/video/BV15PU6zkELE/) | `08:24` | 9 张 |
| 78 | [`ae-rhythm-cube-spiral`](skills/ae-rhythm-cube-spiral/SKILL.md) | `3D / Element 3D` | 音游风 3D 方块螺旋空间推进阵列 | **插件** · Element 3D | [BV16QSFz3EM2](https://www.bilibili.com/video/BV16QSFz3EM2/) | `06:01` | 8 张 |
| 79 | [`ae-mc-igloo-growth`](skills/ae-mc-igloo-growth/SKILL.md) | `3D / Element 3D` | MC 冰屋像素方块逐层生长动画 | **插件** · Element 3D (2.2.3) | [BV1KfSczxEyk](https://www.bilibili.com/video/BV1KfSczxEyk/) | `04:50` | 7 张 |
| 80 | [`ae-desktop-pc-perspective`](skills/ae-desktop-pc-perspective/SKILL.md) | `3D / Element 3D` | 桌面电脑屏幕 3D 空间透视穿出 | **插件** · Element 3D | [BV1wNSFzCEgb](https://www.bilibili.com/video/BV1wNSFzCEgb/) | `05:47` | 8 张 |
| 81 | [`ae-gold-burst-effect`](skills/ae-gold-burst-effect/SKILL.md) | `3D / 物理混合` | 金币/金属方块爆裂飞散（E3D + 物理） | **插件+扩展** · E3D (2.2.3) · Physic3D | [BV1R7UxziEvh](https://www.bilibili.com/video/BV1R7UxziEvh/) | `09:53` | 8 张 |
| 82 | [`ae-armor-assemble-anim`](skills/ae-armor-assemble-anim/SKILL.md) | `3D / Element 3D` | 分件铠甲 3D 空间飞入组合动画 | **插件** · Element 3D (2.2.3) | [BV1bTUszsE8g](https://www.bilibili.com/video/BV1bTUszsE8g/) | `06:31` | 8 张 |
| 83 | [`ae-liquid-orbit-effect`](skills/ae-liquid-orbit-effect/SKILL.md) | `流体 / RealFlow+E3D` | 《明日方舟》风液体环绕流体模拟 | **插件** · RealFlow · Element 3D | [BV1SJUHzUE6i](https://www.bilibili.com/video/BV1SJUHzUE6i/) | `04:51` | 7 张 |
| 84 | [`ae-mc-castle-growth`](skills/ae-mc-castle-growth/SKILL.md) | `3D / Element 3D` | MC 城堡大型方块结构生长动画 | **插件** · Element 3D (2.2.3) | [BV1oPUHzfE2e](https://www.bilibili.com/video/BV1oPUHzfE2e/) | `03:15` | 7 张 |
| 85 | [`ae-ark-p3-classroom`](skills/ae-ark-p3-classroom/SKILL.md) | `3D混合 / E3D+粒子` | 《明日方舟》P3 风格化 3D 教室氛围 | **插件** · E3D · Deep Glow 2 · Particular | [BV1tKUpz7EKM](https://www.bilibili.com/video/BV1tKUpz7EKM/) | `07:17` | 9 张 |
| 86 | [`ae-glowing-xmas-tree-particles`](skills/ae-glowing-xmas-tree-particles/SKILL.md) | `粒子 / Particular` | 绚丽发光圣诞树螺旋粒子与光学耀斑 | **插件** · Particular · Optical Flares | [BV17fUjzmEuG](https://www.bilibili.com/video/BV17fUjzmEuG/) | `08:56` | 8 张 |
| 87 | [`ae-film-strip-orbit`](skills/ae-film-strip-orbit/SKILL.md) | 原生 / 透视 | 胶片前后遮挡与环绕 | CC Cylinder | [BV1JeU7z9Efz](https://www.bilibili.com/video/BV1JeU7z9Efz/) | `02:47` | 8 张 |
| 88 | [`ae-particle-xmas-tree`](skills/ae-particle-xmas-tree/SKILL.md) | `粒子 / Form + Particular` | 点阵地面涟漪与粒子树体 | **插件** · Trapcode Form、Particular | [BV1HsUizkEu7](https://www.bilibili.com/video/BV1HsUizkEu7/) | `08:54` | 8 张 |
| 89 | [`ae-wine-pour-effect`](skills/ae-wine-pour-effect/SKILL.md) | `纯原生 / 风格化` | 风格化《酒鬼女神》倒酒液体动效 | **旧稿，录屏待复核** | [BV1iKmfzFEhf](https://www.bilibili.com/video/BV1iKmfzFEhf/) | `03:20` | 6 张 |
| 90 | [`ae-tracked-armor-comp`](skills/ae-tracked-armor-comp/SKILL.md) | `3D / 追踪合成` | 镜头运动跟踪中的 3D 铠甲实景合成 | **插件** · Element 3D (2.2.3) | [BV1rXmdzcEzS](https://www.bilibili.com/video/BV1rXmdzcEzS/) | `06:17` | 8 张 |
| 91 | [`ae-wine-glass-splash`](skills/ae-wine-glass-splash/SKILL.md) | `流体 / RealFlow+E3D` | 酒杯液体倾泻洒水流体与玻璃材质 | **插件** · RealFlow 10 · Element 3D | [BV1qom9zSECu](https://www.bilibili.com/video/BV1qom9zSECu/) | `05:46` | 8 张 |
| 92 | [`ae-soul-gem-effect`](skills/ae-soul-gem-effect/SKILL.md) | `3D / Element 3D` | 魔法少女多面体灵魂宝石折射发光 | **插件** · E3D · Pro Shaders 2 · Deep Glow 2 | [BV17vmRz9Edb](https://www.bilibili.com/video/BV17vmRz9Edb/) | `04:18` | 8 张 |
| 93 | [`ae-pingpong-effect`](skills/ae-pingpong-effect/SKILL.md) | `粒子 / 光学耀斑` | 乒乓球高速拖尾光斑与击球迸发粒子 | **插件** · Optical Flares · Particular | [BV1HvmmzrE9g](https://www.bilibili.com/video/BV1HvmmzrE9g/) | `02:17` | 8 张 |
| 94 | [`ae-spiral-water-flow`](skills/ae-spiral-water-flow/SKILL.md) | `流体 / RealFlow+E3D` | 螺旋上升水流模拟与 E3D 折射渲染 | **插件** · RealFlow 10 · E3D (2.2.3) | [BV1zEm2zYEg4](https://www.bilibili.com/video/BV1zEm2zYEg4/) | `04:02` | 8 张 |
| 95 | [`ae-staircase-growth-anim`](skills/ae-staircase-growth-anim/SKILL.md) | `3D / Element 3D` | 《王者荣耀》风 3D 阶梯逐级生长 | **插件** · Element 3D (2.2.3) | [BV1JYUKzREH3](https://www.bilibili.com/video/BV1JYUKzREH3/) | `07:16` | 8 张 |
| 96 | [`ae-flying-tickets-anim`](skills/ae-flying-tickets-anim/SKILL.md) | `粒子 / Particular` | 3D 空间飞舞旋转门票精灵粒子群 | **插件** · Trapcode Particular | [BV1mZUKzqEHg](https://www.bilibili.com/video/BV1mZUKzqEHg/) | `05:43` | 8 张 |
| 97 | [`ae-chromatic-heart-effect`](skills/ae-chromatic-heart-effect/SKILL.md) | `3D / Element 3D` | 《崩坏》风全息炫彩箔材质 3D 心脏 | **插件** · E3D (2.2.3) · Holographic Foil | [BV1YXCRzqEzK](https://www.bilibili.com/video/BV1YXCRzqEzK/) | `05:57` | 9 张 |
| 98 | [`ae-time-tunnel-effect`](skills/ae-time-tunnel-effect/SKILL.md) | `3D / Element 3D` | 《崩坏》风 3D 几何时间隧道穿梭 | **插件** · Element 3D (2.2.3) | [BV1yHCDzGECY](https://www.bilibili.com/video/BV1yHCDzGECY/) | `06:37` | 9 张 |
| 99 | [`ae-crystal-apple-effect`](skills/ae-crystal-apple-effect/SKILL.md) | `3D / Element 3D` | 《崩坏》风透明折射水晶苹果质感 | **插件** · Element 3D (2.2.3) | [BV17ECQzPEsx](https://www.bilibili.com/video/BV17ECQzPEsx/) | `06:40` | 8 张 |
| 100 | [`ae-mc-shatter-effect`](skills/ae-mc-shatter-effect/SKILL.md) | `物理扩展 / 3D` | MC 像素方块 3D 刚体破碎坍塌 | **扩展** · Physic3D | [BV1JsC2zRETx](https://www.bilibili.com/video/BV1JsC2zRETx/) | `06:19` | 7 张 |
| 101 | [`ae-compass-underwater-bubbles`](skills/ae-compass-underwater-bubbles/SKILL.md) | `3D混合 / E3D+粒子` | 《崩坏》风 3D 罗盘与水下上升气泡 | **插件** · Element 3D · Particular | [BV1icyPzPEXy](https://www.bilibili.com/video/BV1icyPzPEXy/) | `07:30` | 9 张 |
| 102 | [`ae-hanging-film-effect`](skills/ae-hanging-film-effect/SKILL.md) | `3D / Element 3D` | 《崩坏》风 3D 悬挂飘动胶片阵列 | **插件** · Element 3D | [BV1KByczGEEA](https://www.bilibili.com/video/BV1KByczGEEA/) | `08:52` | 8 张 |
| 103 | [`ae-film-negative-motion`](skills/ae-film-negative-motion/SKILL.md) | `节点粒子 / Stardust` | 《崩坏》风 Stardust 底片空间运动 | **插件** · Superluminal Stardust | [BV1ZRycz8Exh](https://www.bilibili.com/video/BV1ZRycz8Exh/) | `09:15` | 7 张 |
| 104 | [`ae-oneclick-film-space`](skills/ae-oneclick-film-space/SKILL.md) | `3D / Element 3D` | 一键生成 3D 胶卷空间环绕展示 | **插件** · Element 3D (2.2.3) | [BV1zbCxzhEjD](https://www.bilibili.com/video/BV1zbCxzhEjD/) | `06:26` | 8 张 |
| 105 | [`ae-flip-title-v3`](skills/ae-flip-title-v3/SKILL.md) | `CEP 扩展 / 文字` | 《流浪地球3》风遮罩翻转标题 3.0 | **扩展** · Cut By Mask | [BV1PcC4zzEwF](https://www.bilibili.com/video/BV1PcC4zzEwF/) | `04:03` | 8 张 |
| 106 | [`ae-face-morph-effect`](skills/ae-face-morph-effect/SKILL.md) | `3D / Element 3D` | 《火影》风 3D 几何面具翻转切换变脸 | **插件** · Element 3D | [BV1A1C7zmEgg](https://www.bilibili.com/video/BV1A1C7zmEgg/) | `05:21` | 9 张 |
| 107 | [`ae-stylized-cup-op`](skills/ae-stylized-cup-op/SKILL.md) | `3D / Element 3D` | 《酒鬼女神》OP 风格化 3D 杯子动效 | **插件** · Element 3D (2.2.3) | [BV1eZCizHEW1](https://www.bilibili.com/video/BV1eZCizHEW1/) | `04:50` | 8 张 |
| 108 | [`ae-coin-drop-op`](skills/ae-coin-drop-op/SKILL.md) | `物理扩展 / 3D` | 《酒鬼女神》OP 硬币 3D 物理掉落堆积 | **扩展** · Physic3D | [BV1PeCezcEdD](https://www.bilibili.com/video/BV1PeCezcEdD/) | `10:35` | 8 张 |
| 109 | [`ae-ground-illusion-spiral`](skills/ae-ground-illusion-spiral/SKILL.md) | `专精插件 / 投影` | 地面错觉螺旋透视投射（BR Projection） | **插件** · BR Projection 1.01 · E3D (2.2.2) | [BV1vuCFzEEn5](https://www.bilibili.com/video/BV1vuCFzEEn5/) | `03:56` | 8 张 |
| 110 | [`ae-ground-growth-anim`](skills/ae-ground-growth-anim/SKILL.md) | `3D / Element 3D` | 3D 地面几何结构生长与辉光氛围 | **插件** · Element 3D · Deep Glow 2 | [BV1FHCczFEuS](https://www.bilibili.com/video/BV1FHCczFEuS/) | `04:56` | 8 张 |
| 111 | [`ae-magic-sword-circle`](skills/ae-magic-sword-circle/SKILL.md) | `3D / Element 3D` | 3D 飞剑阵列环绕旋转剑阵特效 | **插件** · Element 3D v2.2+ | [BV12mkSz6Eky](https://www.bilibili.com/video/BV12mkSz6Eky/) | `04:35` | 8 张 |

---

### 第五批 · v0.5.0（10 份，均含可选原生 JSX）

| # | Skill | 效果 | 原片依赖 | 原视频 | 时长 | 配图 |
| :-: | --- | --- | --- | --- | :-: | :-: |
| 112 | [`ae-per-character-drift`](skills/ae-per-character-drift/SKILL.md) | 斜视相机与乱序逐字落版 | 原生 | [BV1gN411a7LU](https://www.bilibili.com/video/BV1gN411a7LU/) | `06:16` | 8 张 |
| 113 | [`ae-silhouette-type-morph`](skills/ae-silhouette-type-morph/SKILL.md) | 轮廓配对与字腔变形 | 原生 | [BV1vG4y1q7X2](https://www.bilibili.com/video/BV1vG4y1q7X2/) | `10:40` | 8 张 |
| 114 | [`ae-spectrum-type-matte`](skills/ae-spectrum-type-matte/SKILL.md) | 频谱柱与百叶窗显字 | 原生 | [BV1bD4217754](https://www.bilibili.com/video/BV1bD4217754/) | `03:26` | 7 张 |
| 115 | [`ae-spectrum-sidewalls`](skills/ae-spectrum-sidewalls/SKILL.md) | 透视跑道两侧同步起伏 | 原生 | [BV1op4y1P7K1](https://www.bilibili.com/video/BV1op4y1P7K1/) | `03:50` | 8 张 |
| 116 | [`ae-card-atlas-flip`](skills/ae-card-atlas-flip/SKILL.md) | 双面卡牌图集径向翻转 | 原生 | [BV1De411m7P4](https://www.bilibili.com/video/BV1De411m7P4/) | `06:20` | 9 张 |
| 117 | [`ae-voronoi-split`](skills/ae-voronoi-split/SKILL.md) | 泰森分片和白缝转场 | Voronoi Shatter | [BV11v4y147h3](https://www.bilibili.com/video/BV11v4y147h3/) | `04:12` | 7 张 |
| 118 | [`ae-ink-displace-type`](skills/ae-ink-displace-type/SKILL.md) | 多重遮罩置换显字 | 3D Stroke、Deep Glow | [BV1TC411b7Fq](https://www.bilibili.com/video/BV1TC411b7Fq/) | `12:14` | 9 张 |
| 119 | [`ae-split-glare-title`](skills/ae-split-glare-title/SKILL.md) | 半截实字与彩色轮廓 | Saber | [BV1pN411B7xd](https://www.bilibili.com/video/BV1pN411B7xd/) | `03:34` | 7 张 |
| 120 | [`ae-cursor-card-magnify`](skills/ae-cursor-card-magnify/SKILL.md) | 预录光标驱动卡阵 | Trapcode Form | [BV1uq421P782](https://www.bilibili.com/video/BV1uq421P782/) | `08:28` | 9 张 |
| 121 | [`ae-prismatic-rays`](skills/ae-prismatic-rays/SKILL.md) | 色光映射与放射背光 | Trapcode Shine | [BV1c4421F7AF](https://www.bilibili.com/video/BV1c4421F7AF/) | `03:09` | 10 张 |

---
<a id="batch-6"></a>

### 第六批 · v0.7.0（30 份免 E3D 的可编辑动效）

下表列**示例**实际使用的效果。原片中的 EchoSpace Repeat、素材库或额外发光在部分练习中改用脚本建层、自制精灵和原生发光。每篇均保留原片链接、做法差异与三帧核对图。

| # | Skill | 画面与技法 | 示例依赖 | 配图 |
| :-: | :--- | :--- | :--- | :-: |
| 122 | [`ae-concentric-ring-type`](skills/ae-concentric-ring-type/SKILL.md) | 圆环文字变成立体漏斗 | AE 原生 | 9 张 |
| 123 | [`ae-helix-type-orbit`](skills/ae-helix-type-orbit/SKILL.md) | 文字螺旋绕人上升 | AE 原生 | 9 张 |
| 124 | [`ae-random-type-land`](skills/ae-random-type-land/SKILL.md) | 随机散字下落归位 | AE 原生 | 8 张 |
| 125 | [`ae-snow-type-field`](skills/ae-snow-type-field/SKILL.md) | 落雪逐行显字 | Particular | 8 张 |
| 126 | [`ae-sand-type-dissolve`](skills/ae-sand-type-dissolve/SKILL.md) | 沙粒从字形边缘吹散 | Particular | 9 张 |
| 127 | [`ae-local-type-shatter`](skills/ae-local-type-shatter/SKILL.md) | 文字局部破碎 | AE 原生 | 8 张 |
| 128 | [`ae-mechanical-type-wipe`](skills/ae-mechanical-type-wipe/SKILL.md) | 机械翻片切字 | AE 原生 | 8 张 |
| 129 | [`ae-form-logo-shear`](skills/ae-form-logo-shear/SKILL.md) | 标志点列上下错位 | Form | 9 张 |
| 130 | [`ae-wallpaper-petal-light`](skills/ae-wallpaper-petal-light/SKILL.md) | 花瓣与流光线束 | Particular + 3D Stroke | 9 张 |
| 131 | [`ae-portrait-carousel-cut`](skills/ae-portrait-carousel-cut/SKILL.md) | 群像绕轴转场 | AE 原生 | 8 张 |
| 132 | [`ae-wave-space-cut`](skills/ae-wave-space-cut/SKILL.md) | 画屏环绕与推镜切换 | AE 原生 | 8 张 |
| 133 | [`ae-orbit-contact-sparks`](skills/ae-orbit-contact-sparks/SKILL.md) | 两支光笔交错留迹 | Particular | 9 张 |
| 134 | [`ae-growing-path-chain`](skills/ae-growing-path-chain/SKILL.md) | 弯道跟随与珠链增长 | AE 原生 | 8 张 |
| 135 | [`ae-fan-card-spiral`](skills/ae-fan-card-spiral/SKILL.md) | 卡牌螺旋开扇 | AE 原生 | 8 张 |
| 136 | [`ae-form-card-turn`](skills/ae-form-card-turn/SKILL.md) | 光环驱动整阵翻牌 | Form | 9 张 |
| 137 | [`ae-vfx-glass-spray`](skills/ae-vfx-glass-spray/SKILL.md) | 玻璃碎片沿轮廓喷散 | Particular | 9 张 |
| 138 | [`ae-light-streak-wind`](skills/ae-light-streak-wind/SKILL.md) | 五线流光与沿线图形 | Particular | 9 张 |
| 139 | [`ae-fish-school`](skills/ae-fish-school/SKILL.md) | 鱼群近远错向游动 | Particular | 9 张 |
| 140 | [`ae-form-energy-surge`](skills/ae-form-energy-surge/SKILL.md) | 光核撑开能量线束 | Form | 9 张 |
| 141 | [`ae-stagger-card-axis`](skills/ae-stagger-card-axis/SKILL.md) | 错帧翻牌绕轴收拢 | AE 原生 | 8 张 |
| 142 | [`ae-form-orbit-gallery`](skills/ae-form-orbit-gallery/SKILL.md) | 环形图库靠近放大 | Form | 9 张 |
| 143 | [`ae-rope-coil-particles`](skills/ae-rope-coil-particles/SKILL.md) | 粒子绞绳盘绕 | Particular | 9 张 |
| 144 | [`ae-arc-hit-dissolve`](skills/ae-arc-hit-dissolve/SKILL.md) | 弧形扫过，阵列依次消失 | Particular | 9 张 |
| 145 | [`ae-blast-vanish-ring`](skills/ae-blast-vanish-ring/SKILL.md) | 金色冲击环向外清场 | Particular | 9 张 |
| 146 | [`ae-particle-bounce-splash`](skills/ae-particle-bounce-splash/SKILL.md) | 小球触地溅射 | Particular | 9 张 |
| 147 | [`ae-particle-beam-contact`](skills/ae-particle-beam-contact/SKILL.md) | 双光束触面爆环 | Particular | 8 张 |
| 148 | [`ae-domain-suction`](skills/ae-domain-suction/SKILL.md) | 领域黑洞与穿心光弧 | Particular | 9 张 |
| 149 | [`ae-graphic-op-strokes`](skills/ae-graphic-op-strokes/SKILL.md) | 发光折线分排接力 | AE 原生 | 8 张 |
| 150 | [`ae-flying-page-type`](skills/ae-flying-page-type/SKILL.md) | 字母从书页逐个飞起 | AE 原生 | 9 张 |
| 151 | [`ae-burning-type-embers`](skills/ae-burning-type-embers/SKILL.md) | 燃烧边缘与余烬显字 | Particular | 9 张 |

## 使用方式

### 1. 给 AI 智能体使用（Adero / Claude Code / Codex / Cursor 等）

把 `skills/` 下的 `ae-skills-index/` 和需要的教程目录并排复制进技能库，保留各自的 `references/`、`images/`、`assets/` 和 `scripts/`（如有）。整库安装就复制 `skills/` 下的全部目录。也可以直接打开[选效总指引](skills/ae-skills-index/SKILL.md)，按相对链接阅读。

1. 先用画面词检索，例如「卡片翻面」「半字炫光」「前后遮挡」。复杂镜头分成 2–4 个子效果，每个只读相关章节。
2. 检查输入和依赖。先建立最小合成，确认图层顺序、坐标与遮罩，再接上其他效果。跨技能共用同一时间基准，按目标画幅换算像素值。
3. 有 JSX 执行能力时可在测试工程运行对应示例；只支持属性写入的自建接口也可照做。按图下时间回读关键帧、检查表达式和像素，再替换成自己的素材。

**示例需求**：「先查 `ae-skills-index`。只用 AE 自带功能，让文字从镜头前错落飞回，最后一个字落稳后扫过一道彩色亮边。」

### 2. 给人类学习者直接浏览

直接在 GitHub 网页点开表格中的 `SKILL.md`（以及超长教程附带的 `parameter-sheet.md`），图文对照每一步的参数终值、混合模式、节点连线拓扑和排错提醒。

---

## 来源致谢与提炼模型说明

### 教程内容来源

教程来自 [AE胡老师的 B 站主页](https://space.bilibili.com/360442264)。请优先查看原片支持作者。仓库不包含原教程视频、商业插件安装包或付费素材。

### 智能体协作

- **Gemini Helium**：前四批教程的整理、参数提取和原始配图。
- **GPT-6.3 Astra**：第五批逐条分析、前四批逐项复核、39 份旧稿翻新、49 个 JSX 示例与 AE 实机验收。v0.6.0 继续在 Blender 重建示例，并在 AE 中核对模型、粒子层与关联参数。第六批由 GPT-6.3 Astra 分三组提炼，逐个运行示例并核对渲染画面。
- **核对方式**：录屏参数以清晰的效果控件和时间轴为准，脚本另标演示值。视频帧率与合成帧率分开记录。缩略图、转写和评论只用于定位。
- **典型核验纠偏举例（v0.1 + v0.2）**：
  - `ae-particle-flow`：口播听感近似“flow 型”，经菜单截图核实插件真名为 **`Fluxion`**（推荐 **`v1.1`** 避开 1.0 崩溃）。
  - `ae-black-sphere-effect`：转写误作“400×50 / 湍流环 / Bulge”，原帧实核为 **`400×1200` / `涡流管 (Vortex Tube)` / `CC Flo Motion (-1270)`**。
  - `ae-glass-slice-effect`：口播“泡泡球”原帧确认为 AE 原生内置 **`CC Blobbylize`**。
  - `ae-anime-petal-rain`：边缘红蓝色差并非独立插件，实为 **`Deep Glow 2 → 风格 → 色差`** 内置功能。
  - `ae-text-space`：口播“大广角”但弹窗实选 **`200 毫米`** 长焦平面错觉，投影方式准确名为 **`平面 XY (Planar XY)`**。
  - `ae-text-trail`：口播易误解为“从后往前”，实测 `Echo Operator` 为 **`从前至后组合 (Composite in Front)`**。
  - `ae-pv-tech-transition` / `ae-glass-crack-glow`：混合模式口误纠正为 **`相加 (Add)`**；`ae-text-string-connect`：查明“把透明度还原”= **取消勾选 `从顶点获取透明度`**。

---

## AE MCP 兼容性、插件标注与常见问题

1. **为什么不写死某一款 AE MCP 工具名？**  
   不同宿主可以按能力完成同一任务。先只读核对属性与 `matchName`，备份工程并建立撤销组，再创建图层、写入参数，最后抽帧检查。可以直接使用自建接口；附带 JSX 仅作参考。
2. **涉及插件私有界面且没有 `ok-use` 怎么办？**  
   所有涉及 `Element 3D Scene Setup`、`Stardust` 节点画布、`Plexus` 面板、`Particular Designer`、`Super Morphings` 等私有 UI 的 Skill 均写明了**三级退化链**：
   1. 优先：**`ok-use`** 等控件级工具；
   2. 通用替代：**`computer use`** 桌面操控工具（窗口快照/截图语义定位 → 点击输入 → 每步重新截图核验，不硬编码固定分辨率坐标）；
   3. 安全兜底：预置 `.e3d` / `.aep` / `.ffx` 模板或按文档人工清单完成弹窗步骤。
3. **怎么快速判断一份 Skill 要不要装插件？**  
   每份 `SKILL.md` 标题正下方均设有统一标签（如 **`[纯 AE 原生 · 零第三方插件]`**、**`[核心纯 AE 原生 · 可选插件: ...]`**、**`[需插件: ...]`**、**`[需脚本: ...]`**）；第 2 批及后续新增教程还在具体操作步骤中逐条内联标出插件归属。
4. **中文版与英文版 AE 兼容吗？**  
   原视频录屏为中文版 AE（CC 2017 / AE 2024+ / 演示提及 2027），文档尽量给出**中英文双语参数对照**。AE 2023+ 注意轨道遮罩（Track Matte）支持直接指定任意图层，不再强制紧邻上方。

---

## 后续更新路线图

- [x] 第一批（v0.1.0）：7 份核心特效 Skills
- [x] 第二批（v0.2.0）：44 份扩展 Skills（纯原生 / Trapcode / E3D / Stardust / 专精插件）+ 全局插件标注 + 供应商中立 AE MCP 规范
- [x] 第三批（v0.3.0）：20 份基础/风格化/2D/动效与物理扩展 Skills（全部含精确 B 站 BV 链接）
- [x] 第四批（v0.4.0）：40 份进阶 E3D/流体/物理/粒子与原生实战 Skills（全部含精确 B 站 BV 链接）
- [x] 第五批（v0.5.0）：10 份新技能、39 份旧稿修订，附脚本与实测帧。
- [x] v0.6.0：三维双路线、GLB 分件与可独立控制的 Particular。
- [x] 第六批（v0.7.0）：30 份免 E3D 技法，全部附可选 JSX 和三帧图。
- [ ] 补齐缺件复测，复核两份来源冲突，按条件验证需要私有界面的教程。
- [ ] 补全第二批剩余视频的 B 站精确 BV 号链接
- [ ] 持续扩充更多 AE 教程方向（调色、运镜、转场、文字动效、PV/MAD 包装）
- [ ] 按需补充纯英文版 `SKILL.en.md` 与通用 `.jsx` 辅助模板片段

欢迎通过 Issue 推荐想看的教程或反馈参数勘误 / BV 号补充。

---

## 许可协议与版权声明

- 本仓库的原创结构化文档与笔记采用 **[CC BY-NC-SA 4.0](LICENSE)**（署名-非商业性使用-相同方式共享 4.0 国际）协议开源。
- 原教程视频、讲解思路与示例工程的著作权归原作者 **[AE胡老师](https://space.bilibili.com/360442264)** 及相应权利人所有；仓库中的界面截图裁剪仅用于教学标注与参数核对。如原作者认为存在不妥之处，请随时通过 Issue 联系，我们将第一时间处理或移除。
