<h1 align="center">Filament Lab</h1>

<p align="center">
  基于 Three.js 的实时 3D 布料模拟与丝袜物理实验室<br>
  <sub><strong>简体中文</strong> · <a href="README.en.md">English</a></sub>
</p>

<p align="center">
  <a href="https://guishiw.github.io/filament-lab/"><strong>▶ 在线体验</strong></a> &nbsp;·&nbsp; <a href="#操作指南">操作指南</a> &nbsp;·&nbsp; <a href="#功能介绍">功能介绍</a> &nbsp;·&nbsp; <a href="#本地运行">本地运行</a> &nbsp;·&nbsp; <a href="#源码导览">源码导览</a>
</p>

<p align="center">
  <a href="https://guishiw.github.io/filament-lab/"><img src="docs/demo.gif" width="768" alt="Filament Lab 实机演示：拖动百褶裙裙摆，拉伸丝袜至破裂并放大查看破洞与抽丝 · Three.js cloth simulation"></a><br>
  <sub>无需安装，无需 API Key</sub>
</p>

## 操作指南

捏住百褶裙下摆向侧面拉，松手看褶皱随风摆动。再试着向外拉伸丝袜，直到织物破裂，观察破洞边缘向上下延伸的抽丝纹路。

| 操作 | 鼠标、触控与快捷键 |
| --- | --- |
| 拉伸织物 | 拖动丝袜或破洞边缘，或按住 <kbd>Space</kbd> 配合方向键 |
| 牵动裙摆 | 捏住下摆向侧面或上方拖动，松手释放 |
| 旋转视角 | 拖动空白背景、按住右键拖动，或使用方向键 |
| 缩放视角 | 滚轮或双指缩放，范围 1×–8× |
| 平移视角 | 按住鼠标中键或 <kbd>Alt</kbd> 拖动 |
| 撤销破损 | <kbd>Ctrl</kbd> + <kbd>Z</kbd> 或 <kbd>⌘</kbd> + <kbd>Z</kbd> |
| 复原场景 | <kbd>R</kbd> |

## 功能介绍

### 布料物理与渲染

- **丝袜**采用 90 Hz 弹簧网格模拟拉伸和破裂。拉动靠近裙摆的织物时，裙摆也会随之抬起。
- **百褶裙**通过基于位置的动力学（PBD）模拟重力、碰撞和阵风对褶皱的影响。
- **光影与声音**由 GLSL 着色器和 Web Audio 实时生成。转动视角可以观察织物高光的变化，拖动时能听到摩擦、回弹和撕裂声。

### 人物与自定义贴图

打开左下角的 **人物与图片**，切换经典比例、运动线条、丰润曲线、高挑修长或哑光石膏人台。

- **体型与肤色**可调节身高比例、腿围、腰臀曲线和肌肤光泽。支持 8 种预设肤色及自由取色，碰撞范围随体型变化。
- **图案与染色**支持上传丝袜印花和裙身面料，调整平铺密度、印花混合强度，也可取色染色或一键还原。
- **舞台背景**可使用本地图片，并调节模糊和压暗程度。

### AI 造型师

在 **AI 造型师** 中输入中文或英文描述，例如：

> 深蓝色细格纹百褶裙，搭配轻薄的灰色丝袜。侧光柔和，裙摆随微风轻轻摆动。

| 输入方式 | 生成效果 |
| --- | --- |
| 文字描述 | 调整体型、肤色、面料、染色、丹尼数、弹性、光照与风力 |
| 穿搭参考图 | 使用支持视觉的模型识别配色和材质，并应用到 3D 场景 |
| 纹样描述 | 生成 256 × 256 的无缝 SVG 图案，清洗后转为 512 × 512 的织物贴图 |

**离线模式**支持内置搭配和 SVG 纹样生成，无需 API Key。也可接入 OpenAI、DeepSeek、OpenRouter、Google Gemini 或本地 Ollama。配置的 API Key 保存在浏览器的 `localStorage` 中。

## 本地运行

安装 Node.js 和 npm 后，在终端执行以下命令。

```bash
git clone https://github.com/guishiw/filament-lab.git
cd filament-lab
npm ci
npm run dev
```

使用开启 WebGL 和硬件加速的浏览器打开 Vite 输出的本地地址。

**构建并预览生产版本**

```bash
npm run build
npm run preview
```

## 源码导览

| 文件 | 主要实现 |
| --- | --- |
| [`index.html`](index.html) | 页面骨架、SVG 图标与材质/人物图片/AI 造型师交互面板 |
| [`src/styles.css`](src/styles.css) | 样式、响应式布局、背景舞台层与沉浸模式 |
| [`src/textiles.js`](src/textiles.js) | Canvas 2D 程序化皮肤场（血流/色素/毛囊、微皮纹法线）与面料贴图生成器（细网格、蕾丝提花、苏格兰斜纹格纹、磨毛呢料） |
| [`src/shaders.js`](src/shaders.js) | 皮肤 GGX 微表面/石膏人台着色器、各向异性丝袜（含自定义染色与印花混合）着色器、百褶裙（含自定义面料贴图与染色）着色器、软阴影投影着色器 |
| [`src/anatomy.js`](src/anatomy.js) | 人物体型预设、保形 Hermite 样条参数化人台建模、跨 UV 焊缝、多层服装网格、极坐标碰撞包络与 3D 针织手套 |
| [`src/physics.js`](src/physics.js) | 90Hz 丝袜局部弹簧网格与碰撞解算（兼容体型缩放）、动态破口/抽丝梯纹生成、百褶裙 PBD 布料与阵风模拟、1024×1024 实时织物投影通道 |
| [`src/audio.js`](src/audio.js) | 纯 Web Audio 合成的织物摩擦/回弹/撕裂音效、触觉反馈与环境氛围音 |
| [`src/ai.js`](src/ai.js) | 多模型 AI 造型师（OpenAI 兼容接口 / Gemini REST / 本地 Ollama）、多模态识图、SVG 安全清洗与光栅化贴图、零 Key 离线引擎 |
| [`src/main.js`](src/main.js) | 正交相机、1×–8× 光标锚点缩放/平移/轨道控制、人物与自定义图片管理、AI 联动与应用主循环 |

## 开源协议

本项目采用 [MIT License](LICENSE)。
