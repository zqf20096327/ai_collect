<div align="center"><a name="start"></a>

# AE九转还魂丹skills<br><sub>After Effects Tutorial Skills</sub>

**从 [AE胡老师](https://space.bilibili.com/360442264) 的教程中提炼的 AI 动效技能库**

**简体中文** &nbsp;·&nbsp; [English](README.en.md)

<p align="center">
<a href="#技能目录"><img src="docs/readme/badge-skills.png" alt="157 份技能" height="20"></a>
<a href="skills/ae-skills-index/SKILL.md"><img src="docs/readme/badge-figures.png" alt="1,206 张教程配图" height="20"></a>
<a href="https://space.bilibili.com/360442264"><img src="docs/readme/badge-source.png" alt="B 站 · AE胡老师" height="20"></a>
<a href="SCRIPTED.md"><img src="docs/readme/badge-jsx.png" alt="79 个 JSX 示例" height="20"></a>
<a href="skills/ae-skills-index/references/models.md"><img src="docs/readme/badge-glb.png" alt="147 个 GLB 模型" height="20"></a>
<a href="LICENSE"><img src="docs/readme/badge-license.png" alt="CC BY-NC-SA 4.0" height="20"></a>
</p>

[**下载 ZIP**](https://github.com/MXINGXXX/aftereffects-tutorial-skills/archive/refs/tags/v0.8.0.zip) &nbsp;·&nbsp; [安装与使用](#安装与使用) &nbsp;·&nbsp; [画面规范](skills/ae-shot-standard/SKILL.md) &emsp;&emsp;&emsp; [选效索引](skills/ae-skills-index/SKILL.md) &nbsp;·&nbsp; [脚本预览](SCRIPTED.md) &nbsp;·&nbsp; [完整目录](#技能目录)

<p align="center">
<a href="skills/ae-skills-index/references/type.md"><img width="32%" src="docs/readme/type.png" alt="文字与标志"></a>
<a href="skills/ae-skills-index/references/trails.md"><img width="32%" src="docs/readme/trails.png" alt="冲击与轨迹"></a>
<a href="skills/ae-skills-index/references/graphics.md"><img width="32%" src="docs/readme/graphics.png" alt="转场与图形"></a><br>
<a href="skills/ae-skills-index/references/cards.md"><img width="32%" src="docs/readme/cards.png" alt="卡牌与运镜"></a>
<a href="skills/ae-skills-index/references/nature.md"><img width="32%" src="docs/readme/nature.png" alt="自然与流体"></a>
<a href="skills/ae-skills-index/references/models.md"><img width="32%" src="docs/readme/models.png" alt="模型与合成"></a>
</p>

</div>

## 安装与使用

解压后，把 `skills/` 下的文件夹复制到 Adero、Claude Code、Codex 或 Cursor 的技能目录，保留子目录。也可以让智能体直接读取 `skills/ae-shot-standard/SKILL.md`，再按画面查找教程。支持不同的 AE MCP 和脚本接口。

**试一句**

> 让金色刀光跟着刃口走，击中时从接触点震出一圈。保留原运镜，字幕别动。

[沿刃拖尾](skills/ae-weapon-particle-glow/SKILL.md) 用 Trapcode Particular（P 粒子）跟随刃口，[冲击环](skills/ae-radio-wave-expand/SKILL.md) 从命中点扩散，[震动](skills/ae-shake-design/SKILL.md) 只作用于字幕下方的场景。

## 技能目录

**1 份选效索引**　·　**7 份画面规范**　·　**149 份图解教程**　·　[v0.8.0](https://github.com/MXINGXXX/aftereffects-tutorial-skills/releases/tag/v0.8.0)

点名称读步骤，点 **JSX** 看脚本，点 **GLB** 取模型。脚本行标注示例依赖。三维模型可用 Element 3D 制作或从 Blender 导入 GLB，Particular 在独立图层上控制粒子。

| # | 技能 | 主要工具或方法 | 附件 |
| ---: | --- | --- | :---: |
| 1 | [按画面查找效果](skills/ae-skills-index/SKILL.md) | 选效索引 | — |
| 2 | [镜头制作与验收](skills/ae-shot-standard/SKILL.md) | 插件选型与同镜对照 | — |
| 3 | [震屏与贴图摇晃](skills/ae-shake-design/SKILL.md) | S_Shake | — |
| 4 | [辉光与霓虹](skills/ae-glow-design/SKILL.md) | Deep Glow 2 / S_Glow | — |
| 5 | [推拉与回弹曲线](skills/ae-motion-curves/SKILL.md) | 时间贝塞尔 | — |
| 6 | [甩镜与镜头质感](skills/ae-lens-transitions/SKILL.md) | Sapphire / BCC / RSMB | — |
| 7 | [卡拍、变速与补帧](skills/ae-time-design/SKILL.md) | 时间重映射 / Twixtor | — |
| 8 | [拖尾与空间遮挡](skills/ae-trails-depth/SKILL.md) | S_Trails / Particular / Form | — |
| 9 | [竖排文字逐字飞入](skills/ae-per-character-drift/SKILL.md) | AE 原生 | [JSX](skills/ae-per-character-drift/scripts/build.jsx) |
| 10 | [乱码随机掉落归位](skills/ae-random-type-land/SKILL.md) | AE 原生 | [JSX](skills/ae-random-type-land/scripts/build.jsx) |
| 11 | [文字飞离纸面](skills/ae-flying-page-type/SKILL.md) | AE 原生 | [JSX](skills/ae-flying-page-type/scripts/build.jsx) |
| 12 | [螺旋文字绕人上升](skills/ae-helix-type-orbit/SKILL.md) | AE 原生 | [JSX](skills/ae-helix-type-orbit/scripts/build.jsx) |
| 13 | [同轴字筒与文字漏斗](skills/ae-concentric-ring-type/SKILL.md) | AE 原生 | [JSX](skills/ae-concentric-ring-type/scripts/build.jsx) |
| 14 | [双面文字丝带盘绕](skills/ae-coiled-text-flow/SKILL.md) | Stardust | — |
| 15 | [海报侧转变成立体阶梯](skills/ae-text-space/SKILL.md) | E3D / GLB | [GLB](skills/ae-text-space/assets/) |
| 16 | [透视文字残影](skills/ae-text-trail/SKILL.md) | AE 原生 | [JSX](skills/ae-text-trail/scripts/build.jsx) |
| 17 | [上升字符雨](skills/ae-character-space/SKILL.md) | Particular | [JSX](skills/ae-character-space/scripts/build.jsx) |
| 18 | [剪影变文字](skills/ae-silhouette-type-morph/SKILL.md) | AE 原生 | [JSX](skills/ae-silhouette-type-morph/scripts/build.jsx) |
| 19 | [笔刷扫过斜纹显字](skills/ae-ink-displace-type/SKILL.md) | AE 原生 | [JSX](skills/ae-ink-displace-type/scripts/build.jsx) |
| 20 | [半实字与发光描边](skills/ae-split-glare-title/SKILL.md) | AE 原生 | [JSX](skills/ae-split-glare-title/scripts/build.jsx) |
| 21 | [机械翻板切换字幕](skills/ae-mechanical-type-wipe/SKILL.md) | AE 原生 | [JSX](skills/ae-mechanical-type-wipe/scripts/build.jsx) |
| 22 | [标题分块翻面](skills/ae-flip-title-v3/SKILL.md) | AE 原生 | [JSX](skills/ae-flip-title-v3/scripts/build.jsx) |
| 23 | [翻牌文字与 RGB 拖尾](skills/ae-text-flip-anim/SKILL.md) | AE 原生 | [JSX](skills/ae-text-flip-anim/scripts/build.jsx) |
| 24 | [水波扫过虚线字阵](skills/ae-anime-text-motion/SKILL.md) | Form | [JSX](skills/ae-anime-text-motion/scripts/build.jsx) |
| 25 | [笔画局部破碎](skills/ae-local-type-shatter/SKILL.md) | AE 原生 | [JSX](skills/ae-local-type-shatter/scripts/build.jsx) |
| 26 | [像素方块汇聚成字](skills/ae-mc-text-converge/SKILL.md) | Form + Deep Glow 2 | [JSX](skills/ae-mc-text-converge/scripts/build.jsx) |
| 27 | [落雪堆出文字](skills/ae-snow-type-field/SKILL.md) | Particular | [JSX](skills/ae-snow-type-field/scripts/build.jsx) |
| 28 | [文字化沙飘散](skills/ae-sand-type-dissolve/SKILL.md) | Particular | [JSX](skills/ae-sand-type-dissolve/scripts/build.jsx) |
| 29 | [燃烧显字与余烬](skills/ae-burning-type-embers/SKILL.md) | Particular | [JSX](skills/ae-burning-type-embers/scripts/build.jsx) |
| 30 | [标志背后的金色粒子流](skills/ae-form-logo-shear/SKILL.md) | Form | [JSX](skills/ae-form-logo-shear/scripts/build.jsx) |
| 31 | [木偶吊线牵字](skills/ae-text-string-connect/SKILL.md) | Plexus / AE 原生 | — |
| 32 | [歌词拆字重排变形](skills/ae-lyric-morph-motion/SKILL.md) | TextExploder + Super Morphings | — |
| 33 | [字母掉落堆积](skills/ae-cartoon-letter-drop/SKILL.md) | PhysicDesk | — |
| 34 | [绳索吊字回弹](skills/ae-cartoon-rope-text/SKILL.md) | PhysicDesk | — |
| 35 | [笔画拧成发条再坍塌](skills/ae-creative-text-anim/SKILL.md) | Newton 4 | — |
| 36 | [立体文字碰撞与油画笔触](skills/ae-stylized-text-collision/SKILL.md) | Physic3D + Video Gogh | — |
| 37 | [黑白冲击帧](skills/ae-bw-impact-flash/SKILL.md) | AE 原生 | [JSX](skills/ae-bw-impact-flash/scripts/build.jsx) |
| 38 | [同心冲击波扩散](skills/ae-radio-wave-expand/SKILL.md) | AE 原生 | [JSX](skills/ae-radio-wave-expand/scripts/build.jsx) |
| 39 | [弧形斩扫过目标](skills/ae-arc-hit-dissolve/SKILL.md) | Particular | [JSX](skills/ae-arc-hit-dissolve/scripts/build.jsx) |
| 40 | [金环爆开清场](skills/ae-blast-vanish-ring/SKILL.md) | Particular | [JSX](skills/ae-blast-vanish-ring/scripts/build.jsx) |
| 41 | [球体触地溅射](skills/ae-particle-bounce-splash/SKILL.md) | Particular | [JSX](skills/ae-particle-bounce-splash/scripts/build.jsx) |
| 42 | [光束撞击与接触环](skills/ae-particle-beam-contact/SKILL.md) | Particular | [JSX](skills/ae-particle-beam-contact/scripts/build.jsx) |
| 43 | [爱心粒子爆环](skills/ae-heart-particle-burst/SKILL.md) | Particular + Deep Glow 2 | [JSX](skills/ae-heart-particle-burst/scripts/build.jsx) |
| 44 | [烟花升空与星轨](skills/ae-infinite-fireworks/SKILL.md) | Particular | — |
| 45 | [沿刃金色流光](skills/ae-weapon-particle-glow/SKILL.md) | Particular | [JSX](skills/ae-weapon-particle-glow/scripts/build.jsx) |
| 46 | [乒乓球火尾与跟随光晕](skills/ae-pingpong-effect/SKILL.md) | Particular + Optical Flares | [JSX](skills/ae-pingpong-effect/scripts/build.jsx) |
| 47 | [五线流光与符号追逐](skills/ae-light-streak-wind/SKILL.md) | Particular | [JSX](skills/ae-light-streak-wind/scripts/build.jsx) |
| 48 | [双光笔交错擦除](skills/ae-orbit-contact-sparks/SKILL.md) | Particular | [JSX](skills/ae-orbit-contact-sparks/scripts/build.jsx) |
| 49 | [金线带起星点与书页](skills/ae-glowing-light-lines/SKILL.md) | Particular + (E3D / GLB) | [GLB](skills/ae-glowing-light-lines/assets/) |
| 50 | [冰蓝光丝交错](skills/ae-silky-light-ribbon/SKILL.md) | Particular + 3D Stroke + Starglow + Deep Glow 2 | [JSX](skills/ae-silky-light-ribbon/scripts/build.jsx) |
| 51 | [飞鹤定格残影](skills/ae-time-freeze-trail/SKILL.md) | Particular + (E3D / GLB) | [GLB](skills/ae-time-freeze-trail/assets/) |
| 52 | [丝带绕人前后穿插](skills/ae-e3d-particle-interaction/SKILL.md) | Particular + (E3D / GLB) | [GLB](skills/ae-e3d-particle-interaction/assets/) |
| 53 | [五色飘带收腰翻面](skills/ae-anime-color-ribbons/SKILL.md) | Particular | [JSX](skills/ae-anime-color-ribbons/scripts/build.jsx) |
| 54 | [粒子绞绳](skills/ae-rope-coil-particles/SKILL.md) | Particular | [JSX](skills/ae-rope-coil-particles/scripts/build.jsx) |
| 55 | [蒙版驱动粒子流场](skills/ae-particle-flow/SKILL.md) | Fluxion | — |
| 56 | [贴身能量丝带](skills/ae-energy-flow/SKILL.md) | Stardust + Deep Glow | — |
| 57 | [翅膀分裂与拖尾](skills/ae-split-animation/SKILL.md) | Stardust | — |
| 58 | [剑流螺旋汇聚](skills/ae-sword-stream-converge/SKILL.md) | Stardust | — |
| 59 | [飞剑环绕成阵](skills/ae-magic-sword-circle/SKILL.md) | E3D / GLB | [GLB](skills/ae-magic-sword-circle/assets/) |
| 60 | [剪影七彩背光](skills/ae-prismatic-rays/SKILL.md) | AE 原生 | [JSX](skills/ae-prismatic-rays/scripts/build.jsx) |
| 61 | [冲屏光线与星云球](skills/ae-anime-op-light-rays/SKILL.md) | Particular + Form | [JSX](skills/ae-anime-op-light-rays/scripts/build.jsx) |
| 62 | [流光速度线与波环隧道](skills/ae-glowing-speed-lines/SKILL.md) | Particular | [JSX](skills/ae-glowing-speed-lines/scripts/build.jsx) |
| 63 | [光核撑开能量线束](skills/ae-form-energy-surge/SKILL.md) | Form | [JSX](skills/ae-form-energy-surge/scripts/build.jsx) |
| 64 | [黑球与条纹吸积环](skills/ae-black-sphere-effect/SKILL.md) | Particular | [JSX](skills/ae-black-sphere-effect/scripts/build.jsx) |
| 65 | [黑洞吸入与穿心白弧](skills/ae-domain-suction/SKILL.md) | Particular | [JSX](skills/ae-domain-suction/scripts/build.jsx) |
| 66 | [多条色块开合转场](skills/ae-cartoon-transition/SKILL.md) | AE 原生 | [JSX](skills/ae-cartoon-transition/scripts/build.jsx) |
| 67 | [手绘星星扫屏](skills/ae-cartoon-star-transition/SKILL.md) | Particular | [JSX](skills/ae-cartoon-star-transition/scripts/build.jsx) |
| 68 | [火圈燃烧转场](skills/ae-cartoon-fire-transition/SKILL.md) | AE 原生 | [JSX](skills/ae-cartoon-fire-transition/scripts/build.jsx) |
| 69 | [画面折成纸鸽飞走](skills/ae-creative-transition-99/SKILL.md) | Transformer | — |
| 70 | [数字像素消散转场](skills/ae-pv-tech-transition/SKILL.md) | Form + Particular + Deep Glow | [JSX](skills/ae-pv-tech-transition/scripts/build.jsx) |
| 71 | [像素柱阵生长转场](skills/ae-abstract-growth-transition/SKILL.md) | Mir 3 | [JSX](skills/ae-abstract-growth-transition/scripts/build.jsx) |
| 72 | [方块墙开裂穿镜](skills/ae-block-image-transition/SKILL.md) | E3D / GLB | [GLB](skills/ae-block-image-transition/assets/) |
| 73 | [指纹变成档案箱群](skills/ae-fingerprint-transition/SKILL.md) | E3D + Stardust / GLB | [GLB](skills/ae-fingerprint-transition/assets/) |
| 74 | [长虹玻璃切片折射](skills/ae-glass-slice-effect/SKILL.md) | AE 原生 | [JSX](skills/ae-glass-slice-effect/scripts/build.jsx) |
| 75 | [白缝多边形破碎转场](skills/ae-voronoi-split/SKILL.md) | AE 原生 | [JSX](skills/ae-voronoi-split/scripts/build.jsx) |
| 76 | [卡通玻璃径向炸开](skills/ae-cartoon-glass-shatter/SKILL.md) | E3D / GLB | [GLB](skills/ae-cartoon-glass-shatter/assets/) |
| 77 | [玻璃裂隙透光](skills/ae-glass-crack-glow/SKILL.md) | E3D / GLB · Shine | [GLB](skills/ae-glass-crack-glow/assets/) |
| 78 | [玻璃屑沿轮廓喷散](skills/ae-vfx-glass-spray/SKILL.md) | Particular | [JSX](skills/ae-vfx-glass-spray/scripts/build.jsx) |
| 79 | [赛璐璐动漫火焰](skills/ae-anime-fire/SKILL.md) | AE 原生 | [JSX](skills/ae-anime-fire/scripts/build.jsx) |
| 80 | [剪纸立绘跳动白边](skills/ae-cartoon-card-character/SKILL.md) | AE 原生 | [JSX](skills/ae-cartoon-card-character/scripts/build.jsx) |
| 81 | [贴纸网格弹出](skills/ae-cartoon-bouncy-bg/SKILL.md) | Particular | [JSX](skills/ae-cartoon-bouncy-bg/scripts/build.jsx) |
| 82 | [方块像素眼泪](skills/ae-cartoon-tears/SKILL.md) | Form | [JSX](skills/ae-cartoon-tears/scripts/build.jsx) |
| 83 | [眼中蓄水与泪柱](skills/ae-watery-anime-eyes/SKILL.md) | Stardust | — |
| 84 | [水彩竖条流动背景](skills/ae-watercolor-line-bg/SKILL.md) | AE 原生 | [JSX](skills/ae-watercolor-line-bg/scripts/build.jsx) |
| 85 | [彩墨生长与飞白](skills/ae-watercolor-ink-flow/SKILL.md) | Particular | [JSX](skills/ae-watercolor-ink-flow/scripts/build.jsx) |
| 86 | [珠链沿路径增长](skills/ae-growing-path-chain/SKILL.md) | AE 原生 | [JSX](skills/ae-growing-path-chain/scripts/build.jsx) |
| 87 | [折线阵列回弹扫光](skills/ae-graphic-op-strokes/SKILL.md) | AE 原生 | [JSX](skills/ae-graphic-op-strokes/scripts/build.jsx) |
| 88 | [电路迷宫生长](skills/ae-maze-growth-anim/SKILL.md) | AutoFill | — |
| 89 | [等距箭头迷宫](skills/ae-line-maze/SKILL.md) | BAO Boa | — |
| 90 | [频谱横条显字](skills/ae-spectrum-type-matte/SKILL.md) | AE 原生 | [JSX](skills/ae-spectrum-type-matte/scripts/build.jsx) |
| 91 | [跑道两侧频谱墙](skills/ae-spectrum-sidewalls/SKILL.md) | AE 原生 | [JSX](skills/ae-spectrum-sidewalls/scripts/build.jsx) |
| 92 | [黑白放射频谱环](skills/ae-stylized-audio-spectrum/SKILL.md) | AE 原生 | [JSX](skills/ae-stylized-audio-spectrum/scripts/build.jsx) |
| 93 | [音频驱动粒子波浪](skills/ae-particle-driven-audio/SKILL.md) | Form | [JSX](skills/ae-particle-driven-audio/scripts/build.jsx) |
| 94 | [双面照片墙翻转](skills/ae-card-atlas-flip/SKILL.md) | AE 原生 | [JSX](skills/ae-card-atlas-flip/scripts/build.jsx) |
| 95 | [光环逐圈翻牌](skills/ae-form-card-turn/SKILL.md) | Form | [JSX](skills/ae-form-card-turn/scripts/build.jsx) |
| 96 | [逐张发牌成阵](skills/ae-card-dealing-anim/SKILL.md) | E3D / GLB | [GLB](skills/ae-card-dealing-anim/assets/) |
| 97 | [卡牌开扇与追叠](skills/ae-fan-card-spiral/SKILL.md) | AE 原生 | [JSX](skills/ae-fan-card-spiral/scripts/build.jsx) |
| 98 | [卡牌偏心旋转归堆](skills/ae-stagger-card-axis/SKILL.md) | AE 原生 | [JSX](skills/ae-stagger-card-axis/scripts/build.jsx) |
| 99 | [光标悬停放大卡片](skills/ae-cursor-card-magnify/SKILL.md) | AE 原生 | [JSX](skills/ae-cursor-card-magnify/scripts/build.jsx) |
| 100 | [环形图库轮播](skills/ae-form-orbit-gallery/SKILL.md) | Form | [JSX](skills/ae-form-orbit-gallery/scripts/build.jsx) |
| 101 | [魔法卡框翻面与流光](skills/ae-magic-card-effect/SKILL.md) | E3D / GLB · 3D Stroke | [GLB](skills/ae-magic-card-effect/assets/) |
| 102 | [人物立绘轮换到前景](skills/ae-portrait-carousel-cut/SKILL.md) | AE 原生 | [JSX](skills/ae-portrait-carousel-cut/scripts/build.jsx) |
| 103 | [雕花圆镜人物阵列](skills/ae-anime-mirror-character/SKILL.md) | E3D / GLB | [GLB](skills/ae-anime-mirror-character/assets/) |
| 104 | [环绕画屏推镜转场](skills/ae-wave-space-cut/SKILL.md) | AE 原生 | [JSX](skills/ae-wave-space-cut/scripts/build.jsx) |
| 105 | [票券沿曲线翻飞](skills/ae-flying-tickets-anim/SKILL.md) | Particular | [JSX](skills/ae-flying-tickets-anim/scripts/build.jsx) |
| 106 | [胶卷环绕主体](skills/ae-film-strip-orbit/SKILL.md) | AE 原生 | [JSX](skills/ae-film-strip-orbit/scripts/build.jsx) |
| 107 | [螺旋胶片局部破碎](skills/ae-spiral-film-shatter/SKILL.md) | AE 原生 | [JSX](skills/ae-spiral-film-shatter/scripts/build.jsx) |
| 108 | [双层胶卷穿插](skills/ae-oneclick-film-space/SKILL.md) | E3D / GLB | [GLB](skills/ae-oneclick-film-space/assets/) |
| 109 | [悬挂底片轻摆](skills/ae-hanging-film-effect/SKILL.md) | E3D / GLB | [GLB](skills/ae-hanging-film-effect/assets/) |
| 110 | [卡通胶卷扭转](skills/ae-cartoon-film-strip/SKILL.md) | BAO Boa | — |
| 111 | [底片沿路径弯曲](skills/ae-film-negative-motion/SKILL.md) | Stardust | — |
| 112 | [多条胶片空间飞舞](skills/ae-flying-film-strip/SKILL.md) | Stardust | — |
| 113 | [双眼圆环隧道](skills/ae-cartoon-lines/SKILL.md) | EchoSpace | [JSX](skills/ae-cartoon-lines/scripts/build.jsx) |
| 114 | [黑白方块螺旋通道](skills/ae-rhythm-cube-spiral/SKILL.md) | E3D / GLB | [GLB](skills/ae-rhythm-cube-spiral/assets/) |
| 115 | [罗马数字时间隧道](skills/ae-time-tunnel-effect/SKILL.md) | E3D / GLB | [GLB](skills/ae-time-tunnel-effect/assets/) |
| 116 | [书群聚成人像再散开](skills/ae-stylized-scene-v1/SKILL.md) | E3D / GLB | [GLB](skills/ae-stylized-scene-v1/assets/) |
| 117 | [书页展开成伞](skills/ae-umbrella-page-flip/SKILL.md) | Particular + (E3D / GLB) | [GLB](skills/ae-umbrella-page-flip/assets/) |
| 118 | [花海随风摇摆](skills/ae-flower-sea-anim/SKILL.md) | Form | [JSX](skills/ae-flower-sea-anim/scripts/build.jsx) |
| 119 | [双面花瓣雨](skills/ae-anime-petal-rain/SKILL.md) | Particular + (E3D / GLB) | [GLB](skills/ae-anime-petal-rain/assets/) |
| 120 | [逆光教室飘入花瓣](skills/ae-ark-p3-classroom/SKILL.md) | Particular + (E3D / GLB) | [GLB](skills/ae-ark-p3-classroom/assets/) |
| 121 | [水面花瓣与涟漪倒影](skills/ae-cartoon-water-petals/SKILL.md) | E3D / GLB | [GLB](skills/ae-cartoon-water-petals/assets/) |
| 122 | [粉色光带与花瓣拖尾](skills/ae-wallpaper-petal-light/SKILL.md) | Particular + 3D Stroke | [JSX](skills/ae-wallpaper-petal-light/scripts/build.jsx) |
| 123 | [折纸风车与翻飞彩叶](skills/ae-cartoon-windmill-spin/SKILL.md) | Particular + (E3D / GLB) | [GLB](skills/ae-cartoon-windmill-spin/assets/) |
| 124 | [鱼群绕物游动](skills/ae-fish-school/SKILL.md) | Particular | [JSX](skills/ae-fish-school/scripts/build.jsx) |
| 125 | [螺旋金线圣诞树](skills/ae-glowing-xmas-tree-particles/SKILL.md) | Particular | [JSX](skills/ae-glowing-xmas-tree-particles/scripts/build.jsx) |
| 126 | [粒子树与地面涟漪](skills/ae-particle-xmas-tree/SKILL.md) | Particular + Form | [JSX](skills/ae-particle-xmas-tree/scripts/build.jsx) |
| 127 | [桌面挂饰聚成树](skills/ae-desk-xmas-tree-converge/SKILL.md) | E3D + Form / GLB | [GLB](skills/ae-desk-xmas-tree-converge/assets/) |
| 128 | [水下罗盘与上升气泡](skills/ae-compass-underwater-bubbles/SKILL.md) | Particular + (E3D / GLB) | [GLB](skills/ae-compass-underwater-bubbles/assets/) |
| 129 | [水盘边缘垂落丝瀑](skills/ae-particle-waterfall/SKILL.md) | Particular | [JSX](skills/ae-particle-waterfall/scripts/build.jsx) |
| 130 | [水膜螺旋绕物](skills/ae-liquid-orbit-effect/SKILL.md) | 流体渲染 + (E3D / GLB) | [GLB](skills/ae-liquid-orbit-effect/assets/) |
| 131 | [水柱绕剑上升](skills/ae-spiral-water-flow/SKILL.md) | 流体渲染 + (E3D / GLB) | [GLB](skills/ae-spiral-water-flow/assets/) |
| 132 | [红酒越过杯沿飞溅](skills/ae-wine-glass-splash/SKILL.md) | 流体渲染 + (E3D / GLB) | [GLB](skills/ae-wine-glass-splash/assets/) |
| 133 | [红白黑酒杯环转](skills/ae-stylized-cup-op/SKILL.md) | E3D / GLB | [GLB](skills/ae-stylized-cup-op/assets/) |
| 134 | [载入模型动画](skills/ae-2027-import-model-anim/SKILL.md) | 高级 3D · FBX / GLB | — |
| 135 | [铠甲分件飞入扣合](skills/ae-armor-assemble-anim/SKILL.md) | E3D / GLB | [GLB](skills/ae-armor-assemble-anim/assets/) |
| 136 | [真人铠甲跟踪合成](skills/ae-tracked-armor-comp/SKILL.md) | E3D / GLB | [GLB](skills/ae-tracked-armor-comp/assets/) |
| 137 | [掌心微缩城市](skills/ae-palm-city-effect/SKILL.md) | E3D / GLB | [GLB](skills/ae-palm-city-effect/assets/) |
| 138 | [屏幕内的视差房间](skills/ae-desktop-pc-perspective/SKILL.md) | E3D / GLB | [GLB](skills/ae-desktop-pc-perspective/assets/) |
| 139 | [实拍路面拧成螺旋](skills/ae-ground-illusion-spiral/SKILL.md) | E3D + BR Projection / GLB | [GLB](skills/ae-ground-illusion-spiral/assets/) |
| 140 | [面具逐层掀开](skills/ae-face-morph-effect/SKILL.md) | E3D / GLB | [GLB](skills/ae-face-morph-effect/assets/) |
| 141 | [方块地形与海岸](skills/ae-mc-cartoon-map/SKILL.md) | Mir 3 | [JSX](skills/ae-mc-cartoon-map/scripts/build.jsx) |
| 142 | [城堡从中心长出](skills/ae-mc-castle-growth/SKILL.md) | E3D / GLB | [GLB](skills/ae-mc-castle-growth/assets/) |
| 143 | [冰屋逐层搭建](skills/ae-mc-igloo-growth/SKILL.md) | E3D / GLB | [GLB](skills/ae-mc-igloo-growth/assets/) |
| 144 | [蓝光带动地砖起伏](skills/ae-ground-growth-anim/SKILL.md) | E3D / GLB | [GLB](skills/ae-ground-growth-anim/assets/) |
| 145 | [碎片展开成阶梯](skills/ae-staircase-growth-anim/SKILL.md) | E3D / GLB | [GLB](skills/ae-staircase-growth-anim/assets/) |
| 146 | [金属柱阵波浪](skills/ae-rhythm-cube-wave/SKILL.md) | E3D / GLB | [GLB](skills/ae-rhythm-cube-wave/assets/) |
| 147 | [像素方块刚体坍塌](skills/ae-mc-shatter-effect/SKILL.md) | Physic3D | — |
| 148 | [紫晶苹果与内部裂纹](skills/ae-crystal-apple-effect/SKILL.md) | E3D / GLB | [GLB](skills/ae-crystal-apple-effect/assets/) |
| 149 | [虹彩玻璃心跳动](skills/ae-chromatic-heart-effect/SKILL.md) | E3D / GLB | [GLB](skills/ae-chromatic-heart-effect/assets/) |
| 150 | [金托红宝石扫光](skills/ae-soul-gem-effect/SKILL.md) | E3D / GLB | [GLB](skills/ae-soul-gem-effect/assets/) |
| 151 | [黑釉心形翻滚升空](skills/ae-stylized-scene-v2/SKILL.md) | E3D / GLB | [GLB](skills/ae-stylized-scene-v2/assets/) |
| 152 | [双层线环雕塑扭转](skills/ae-concept-line-motion/SKILL.md) | E3D / GLB | [GLB](skills/ae-concept-line-motion/assets/) |
| 153 | [糖果色魔方分层转动](skills/ae-candy-rubik-anim/SKILL.md) | E3D / GLB | [GLB](skills/ae-candy-rubik-anim/assets/) |
| 154 | [纸面折成立体礼盒](skills/ae-gift-box-fold/SKILL.md) | E3D / GLB | [GLB](skills/ae-gift-box-fold/assets/) |
| 155 | [玻璃牛顿摆](skills/ae-cartoon-pendulum-balls/SKILL.md) | E3D / GLB | [GLB](skills/ae-cartoon-pendulum-balls/assets/) |
| 156 | [双面硬币翻落堆积](skills/ae-coin-drop-op/SKILL.md) | E3D + Physic3D / GLB | [GLB](skills/ae-coin-drop-op/assets/) |
| 157 | [金币落地弹起](skills/ae-gold-burst-effect/SKILL.md) | E3D + Physic3D / GLB | [GLB](skills/ae-gold-burst-effect/assets/) |

## 来源与许可

已获 [AE胡老师](https://space.bilibili.com/360442264) 授权，将部分公开教程整理为 Skills，供非营利分享。Gemini Helium 与 GPT-6.3 Astra 参与整理和核验。

原创文档采用 [CC BY-NC-SA 4.0](LICENSE)。原视频及第三方素材的权利归各自权利人，授权不含商业使用或原视频转载。

[↑ 返回顶部](#start) · [更新记录](CHANGELOG.md) · [贡献指南](CONTRIBUTING.md) · [反馈问题](https://github.com/MXINGXXX/aftereffects-tutorial-skills/issues)
