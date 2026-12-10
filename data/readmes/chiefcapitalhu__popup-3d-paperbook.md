<div align="center">

# 3D 立体纸雕活书 · `popup-3d-paperbook`

**一句话输入任意主题，从 0 到 1 造出一本可物理弯曲翻页、带三层纸雕景深与独立活物的 3D 交互活书网页**

[![License: MIT](https://img.shields.io/badge/License-MIT-dfb567.svg)](LICENSE)
[![Engine: Three.js](https://img.shields.io/badge/Engine-Three.js%20%2B%20React%2019-1e2d2b.svg)](assets/template)
[![Skill Standard](https://img.shields.io/badge/Agent%20Skill-SKILL.md-8a5a4a.svg)](SKILL.md)
[![Performance](https://img.shields.io/badge/Target-60fps%20WebP-274c5e.svg)](scripts/compress_textures.py)

<p>
  <a href="#-10-秒本地试玩内置山海纸境-demo">10 秒试玩 Demo</a> ·
  <a href="#-30-秒接入-skill开箱造新书">30 秒接入 Skill</a> ·
  <a href="#-实机成片画廊real-builds">实机画廊</a> ·
  <a href="#-跨题材风格方向style-directions">跨题材方向</a> ·
  <a href="#-开箱提示词示例">开箱提示词</a> ·
  <a href="https://github.com/chiefcapitalhu/popup-3d-paperbook/releases">下载 Zip 包</a>
</p>

<img src="assets/gallery/shanhai-v1-fusang.jpg" alt="山海纸境 3D 国风纸雕立体书实机预览" width="100%" />

</div>

---

## ✨ 这是什么？

`popup-3d-paperbook` 是一套遵循 `SKILL.md` 规范的 **开箱即用 AI Agent Skill + 固定 3D 翻页引擎模板**。

普通纯提示词 Skill 让 AI 每次从零重写 Three.js 翻页数学，极易出现低模方块、翻页拉丝、活物穿模和 4K 贴图卡顿。本仓库直接把经过 11 轮实机打磨的工程资产全部打包封装：

- **固定 3D 翻页引擎底座（`assets/template/`）**：物理弧度弯曲翻页（带 UV 修正防拉丝）、电影级背光与渐隐绒布书桌、底部慢放滑块、互不碰撞的安全 Z 轴活物走廊、自动宽高比精灵加载与缺图容错、离线字体、纯 Web Audio 宣纸翻页沙沙声。
- **开箱即玩内置 Demo**：模板已自带 4.7MB WebP 压缩版《山海纸境》完整成品，克隆后 10 秒即可本地翻书。
- **4 个实战 Python 自动化脚本（`scripts/`）**：自适应纯色/白底洪泛抠图（防抠穿银白高光 + 可选 `--no-holes`）、独立活物切图与中空环挖洞、前景直切边扩白画布、批量压 WebP 瘦身（体积直降约 85%～90%）。
- **5 套跨题材纸雕美学配方（`references/styles.md`）**：国风烫金纸雕、深空烫银太空科普、欧式童话绘本、极简建筑作品集、暖调手账旅行纪念册，支持 **1～4 卷自由定制**（含最小 1 页快速测试模式）。

---

## 🖼️ 实机成片画廊（Real Builds）

以下为本仓库内置 `assets/template/` 引擎跑出来的真实浏览器 WebGL 60fps 运行截屏（《山海纸境》）：

| 卷壹 · 扶桑金乌（点击红日唤光） | 卷贰 · 沧海鲲鹏（拖浪鲲鹏跃起） |
| :---: | :---: |
| ![卷壹 扶桑金乌](assets/gallery/shanhai-v1-fusang.jpg) | ![卷贰 沧海鲲鹏](assets/gallery/shanhai-v2-kunpeng.jpg) |

| 卷叁 · 昆仑悬阙（左右划开双片云帘） | 卷肆 · 星穹应龙（星环自转 + 万灯升空） |
| :---: | :---: |
| ![卷叁 昆仑悬阙](assets/gallery/shanhai-v3-kunlun.jpg) | ![卷肆 星穹应龙](assets/gallery/shanhai-v4-dragon.jpg) |

<details>
<summary>点击查看精装封面实机截图（序 · 一册山海）</summary>
<br />
<img src="assets/gallery/shanhai-cover.jpg" alt="山海纸境 精装封面实机截图" width="100%" />
</details>

---

## 🎨 跨题材风格方向（Style Directions）

以下 3 张为由 AI 生成的跨题材风格方向标杆图（`assets/gallery/range/`，风格参考图，非网页实机截图），用于向 Agent 与创作者展示同一套纸雕立体书方法在不同题材下的材质、层叠与布光标准：

| 儿童太空科普立体书（`ST-02`） | 旅行纪念立体书（`ST-05`） | 极简建筑作品集立体书（`ST-04`） |
| :---: | :---: | :---: |
| ![太空科普立体书](assets/gallery/range/space-science.jpg) | ![旅行纪念立体书](assets/gallery/range/travel-memoir.jpg) | ![建筑作品集立体书](assets/gallery/range/arch-portfolio.jpg) |

---

## 🚀 10 秒本地试玩内置《山海纸境》Demo

只需 Node.js `>= 18`，克隆后直接启动即可在浏览器亲手翻页、拨云、燃灯与慢动作搓看纸雕弹起：

```bash
git clone https://github.com/chiefcapitalhu/popup-3d-paperbook.git
cd popup-3d-paperbook/assets/template
npm install
npm run dev
```

---

## 🧩 30 秒接入 Skill（开箱造新书）

兼容所有遵循 `SKILL.md` 规范的 AI Agent 与桌面智能体工作台，任选一种方式即可导入：

### 方式一：直接通过对话安装（推荐）
在你的 AI Agent / 工作台对话中直接发送：
> 帮我安装这个 GitHub 仓库里的 Skill：`https://github.com/chiefcapitalhu/popup-3d-paperbook`（完整保留其中的 `SKILL.md`、`references/`、`scripts/` 和 `assets/`），装好后告诉我。

### 方式二：下载 Zip 包一键导入
前往右侧 [Releases](https://github.com/chiefcapitalhu/popup-3d-paperbook/releases) 下载 `popup-3d-paperbook.zip`，直接在客户端的「技能管理 / 导入本地技能」中上传解压后的根目录（确保第一层直接包含 `SKILL.md`）。

### 方式三：手动放入本地 Skills 目录
将整个 `popup-3d-paperbook/` 目录放入对应 Agent 的 `skills/` 目录即可自动识别加载。

配套 Python 自动化脚本依赖：

```bash
pip install numpy pillow scipy
```

---

## 💬 开箱提示词示例（直接复制就能跑）

- **1 页最小快速测试（推荐先试跑，省时间省额度）**
  > 用快速开箱模式，先帮我做 1 页最小测试版《星穹漫游》儿童太空科普 3D 纸雕立体书（使用 ST-02 深空烫银科普剪纸风）：只做「精装封面 + 卷壹·火箭启航」1 页，包含底图、正面平视纸雕中景（土星与发射火箭，不画书页）、底部生长前景（月球环形山，抠图加 `--no-holes`）和 1 个小宇航员活物，复用 `assets/template/` 引擎跑完给我预览。
- **儿童太空科普完整 4 卷**
  > 用快速开箱模式，帮我给 8 岁孩子做一本《太阳系漫游》太空科普 3D 纸雕立体书，四卷分别是火箭启航、土星光环、太阳耀斑、深空星云。
- **旅行纪念 3D 活书**
  > 用暖调手账纸雕风（ST-05），做一本《山海与落日》四卷旅行纪念 3D 立体活书。
- **个人建筑/设计作品集**
  > 用极简建筑纸艺展厅风（ST-04），把我的 4 个代表设计项目做成一本可翻页互动的 3D 立体作品集。
- **国风神话纸雕**
  > 用新中式多层烫金纸雕风（ST-01），做一本《山海经》四卷 3D 纸雕活书。

---

## 📁 仓库结构

```text
popup-3d-paperbook/
├── SKILL.md                          # Skill 主规范（默认精修 / 一句话快速开箱 / 1~4卷支持）
├── README.md                         # 本说明文档
├── LICENSE                           # MIT 开源协议
├── references/
│   ├── principles.md                 # 5 大视觉铁律（禁书里画书/防抠穿银白）+ 7 大前端防翻车规范
│   ├── styles.md                     # 5 套跨题材纸雕美学配方（ST-01 ~ ST-05）
│   ├── interactions.md               # 物理弯曲翻页 + 点/拖/划/自转升腾四重机关规范
│   └── scripts_guide.md              # 自动化抠图、切活物、扩白画布、压 WebP 参数指南
├── scripts/
│   ├── cutout_layers.py              # v3 自适应纯色/白底抠图（防抠穿银白高光 + --no-holes + 验收总览图）
│   ├── cut_sprites.py                # 活物精灵透明切图 + 中空环挖空（--cut-holes）+ 暗底总览图
│   ├── extend_canvas.py              # 前景直切边左右扩白画布工具
│   └── compress_textures.py          # 纸雕 1600px / 活物 640px 批量转高质量 WebP（省约 85%~90%）
└── assets/
    ├── template/                     # 零 Bug 固定 3D 翻页引擎底座（内置可运行《山海纸境》Demo）
    │   ├── package.json              # 极简依赖（仅 react + three + lucide-react + tailwind）
    │   └── src/
    │       ├── data/volumes.ts       # 核心配置表（BOOK_META + VOLUMES 文案、配色、灯光）
    │       ├── three/bookScene.ts    # 真实弯曲翻页 + UV 修正 + 电影背光 + 渐隐绒布书桌
    │       ├── three/props.ts        # 安全 Z 轴防穿模走廊 + 四重机关 + 活物运动轨迹
    │       ├── three/sprites.ts      # 8 个通用活物槽位（自动适配宽高比 + 缺图静默隐藏）
    │       └── lib/paperAudio.ts     # 纯 Web Audio 宣纸翻页沙沙声（无电子提示音）
    └── gallery/                      # 《山海纸境》实机成片截图 + range/ 跨题材风格方向图
```

---

## 🛠️ 独立运行配套 Python 脚本

```bash
# 1. 弹出层自适应抠图（实体前景如月球环形山/海浪建议加 --no-holes 防抠穿亮面）
python3 scripts/cutout_layers.py --input-dir ./raw --output-dir ./cut --preview ./preview_all_4.png
python3 scripts/cutout_layers.py ./raw/v1_front.png --output-dir ./cut --no-holes

# 2. 活物精灵透明切图（星环/土星环等中空部件加 --cut-holes）
python3 scripts/cut_sprites.py --input ./sprites_raw/ring.png --output-dir ./sprites --cut-holes

# 3. 修复前景左右直切硬边：扩白画布后再交给图像编辑自然延展
python3 scripts/extend_canvas.py ./raw/v3_front.png --pad-x 0.18

# 4. 网页交付前批量压 WebP 瘦身（纸雕长边 1600px，活物 640px）
python3 scripts/compress_textures.py --public-dir ./my-book/public
```

---

## 📄 License

[MIT](LICENSE) — 欢迎 Star、Fork、二创，用它做出你自己的 3D 立体活书！
