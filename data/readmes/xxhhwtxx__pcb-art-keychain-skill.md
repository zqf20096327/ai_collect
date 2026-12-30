# PCB 图案挂件与艺术礼牌 · AI Skill（v2.2.0）

> **#嘉立创EDA AI生态热身赛** · **AI Agent 赛道（Agent / Skill / Workflow）** 参赛开源项目  
> 支持 **OpenAI（Codex） / Google（Gemini & Antigravity） / Anthropic（Claude Code） / DeepSeek** 等多模型客户端直接挂载运行。

把参考图片一键转化为符合板厂 DFM 约束的 **嘉立创 EDA 专业版** 双面装饰 PCB 与艺术礼牌：**AI 在本地完成多层分色、超采样制造几何、双口径沉金面积核算、原生 `create_in_eda.js` 脚本与 V3 `.epro2` 工程归档生成**，无需提供账号密码，无需强制开启浏览器控制。

- **开源源码直装目录**：[`pcb-art-keychain/`](pcb-art-keychain/)（可直接放入任意 AI 客户端的 `skills/` 目录，或让 AI 读取 [`pcb-art-keychain/SKILL.md`](pcb-art-keychain/SKILL.md)）
- **一键打包下载**：**[下载完整 Skill 压缩包 (`pcb-art-keychain-skill.zip`)](https://github.com/xxhhwtxx/pcb-art-keychain-skill/raw/refs/heads/main/pcb-art-keychain-skill.zip)** · [详细使用说明](使用说明.md)
- **5 套真实工程自动化回归套件**：[`examples/run_contest_cases.py`](examples/run_contest_cases.py)

---

## v2.2.0 核心工程升级（面向嘉立创 EDA V3 工程生态与实测打样反馈）

1. **嘉立创 EDA 专业版 V3 `.epro2`（`.epru` 增量日志）工程归档离线直出（[`export_epro2.py`](pcb-art-keychain/scripts/export_epro2.py)）**  
   依据官方 `lceda-pro-file-format-v3_2025.10.21` 规范，直接将 `geometry.json` 编译为包含 `project2.json` 与 `<title>.epru`（`CONFIG` / `BOARD` / `PCB` / `POLY` 板框与内铣槽 / `IMAGE` 多层复合多边形 / `PAD` 非金属化通孔）的 `.epro2` 工程归档，并内置独立几何回读校验器（面积一致性 `< 0.0001 mm²`）。
2. **嘉立创 `≤ 20 cm²` 单片沉金免费打样双口径核算（比例 `%` + DFM 折算 `cm²`）**  
   针对实测下单中“双面比例未超限但大画幅单片沉金面积超出 **【20 平方厘米】** 导致无法免费打样”的真实工程痛点，`checks.json` 与 `下单工艺要求.txt` 现同步核算双面露铜比例（`≤ 20%`）与单片顶底合计露金面积（`total_exposed_gold_cm2` 及乘 `1.0333` 实测 DFM 阻焊扩展系数后的 `jlc_calibrated_gold_cm2 ≤ 20.0 cm²`）。
3. **标准 2 层板“三色调”红油/彩油底层暗纹电路工艺（`--undermask-groove-mask`）**  
   无需付费彩色丝印，在单连通整板铜皮（`copper_islands = 1`，零悬浮死铜，露金外围保留 `≥ 0.26 mm` 实心护铜圈）上蚀刻 `≥ 0.20 mm` 无铜走线沟槽，利用有铜/无铜对半透明阻焊的显色差异，实现 **「24K 沉金 + 亮朱红有铜底 + 暗宝石红电路走线」** 三重物理材质层次。
4. **板内 CNC 镂空铣槽（`innerOutlines` / `--inner-cutout-mask`）与无孔收藏画卡（`--hole 0`）**  
   支持折扇镂空扇骨等板内多闭合 `BOARD_OUTLINE` 铣槽（自动做 `R ≥ 0.52 mm` 铣刀内角圆整与双向铜皮安全避让检查），以及 `0` 孔满幅出血艺术画卡。
5. **双面卡片背面文字局部正向镜像（`--upright-back-boxes`）与可选本地 Bridge 直推（[`push_to_eda_bridge.py`](pcb-art-keychain/scripts/push_to_eda_bridge.py)）**  
   对双面同坐标板背面的局部英文签名、年份或干支印章原地水平镜像，实物翻面观看时文字正向不反字；同时支持可选的本地 `easyeda-bridge`（端口 `49620-49629`）一键联机推送。

---

## 赛事真实工程验证案例集（5 套可运行测试案例）

仓库 [`examples/`](examples/) 目录内置 5 套覆盖不同板型与工艺约束的完整工程几何与一键验证套件，一行命令即可在本地完整复现制造几何检查、`.epro2` V3 工程编译回读、`create_in_eda.js` 语法检查与 API 模拟执行：

```sh
python -m pip install -r pcb-art-keychain/scripts/requirements.txt
python examples/run_contest_cases.py
```

| 案例编号 | 工程形态与尺寸 | 关键工艺与实测指标 |
|---|---|---|
| **Case 1（立项实测过审版）** | **2027 丁未羊年红金祥瑞礼牌（方案 B）**<br>`85.50 × 28.42 mm` · 无孔双面全满雕 | 红色阻焊 + 沉金 + 红油底层暗纹电路 + 背面 `2027 / 丁未羊年` 正字校正；单片几何沉金 **`17.19 cm²`**（DFM 折算 **`17.76 cm² ≤ 20 cm²`** 免费沉金线） |
| **Case 2（异形内铣槽+中心孔）** | **红金祥羊异形折扇挂饰**<br>`99.58 × 64.41 mm` · 10 扇骨镂空 + 扇柄孔 | 异形外板框 + **10 个 `R ≥ 0.52 mm` 扇骨 CNC 镂空内铣槽** + 扇柄正中央 **`Ø2.20 mm` 真实 NPTH 扇钉孔**（最小孔壁厚 `4.04 mm`） |
| **Case 3（圆角金框挂件卡）** | **`west·trail` 樱花双猫白金圆角卡**<br>`66.00 × 44.00 mm` · `Ø2.50 mm` 金环挂孔 | 白色阻焊 + 沉金 + 同心圆角金框 + 背面气泡内英文正向可读；双面露金率 **`18.68% ≤ 20%`**（总面积 **`10.78 cm² ≤ 20 cm²`**） |
| **Case 4（无框无孔铜版画卡）** | **繁花人像 `16:9` 无框无孔白金收藏卡**<br>`80.00 × 45.00 mm` · 0 孔满幅出血 | 双通道铜版画花脉分色 + 细线增量加固 + 背面竖排签名正向校正；双面露金率 **`13.99% ≤ 20%`**（总面积 **`10.06 cm² ≤ 20 cm²`**） |
| **Case 5（丝印避让+局部补丁）** | **紫白金茶会挂件与局部去毛刺基准**<br>`55.60 × 65.89 mm` · `Ø2.00 mm` 挂孔 | 紫色阻焊 + 沉金 + 107 个普通白丝印自动避让露金（`≥ 0.11 mm`）+ `polish_art.py` / `make_patch.py` 眼睛底沿局部修复 |

### v2.2.0 新增实测工程展示

| 2027 丁未羊年红金三色调礼牌（方案 B · `≤20cm²` 免费沉金过审版） | 红金祥羊异形折扇（10 扇骨 CNC 真镂空 + 扇柄中心 `Ø2.20mm` 通孔） |
|---|---|
| ![2027丁未羊年红金三色调礼牌正反面预览](docs/gallery/ram-2027-redgold-plaque-planB.png) | ![红金祥羊异形折扇正反面预览](docs/gallery/ram-redgold-hollow-fan.png) |

| `west·trail` 樱花双猫白金圆角挂件卡（背面气泡正字） | 无边框无孔 `16:9` 白金铜版画收藏卡（繁花 / 海风帆船） |
|---|---|
| ![樱花双猫白金圆角卡正反面预览](docs/gallery/westtrail-sakura-cats-white-gold.png) | ![繁花无框无孔白金画卡正反面预览](docs/gallery/westtrail-floral-frameless-white-gold.png) |

<details>
<summary>展开海风帆船无框无孔白金收藏画卡预览（80.00 × 45.00 mm，露金率 19.17%）</summary>

![海风帆船无框无孔白金画卡正反面预览](docs/gallery/westtrail-sailboat-frameless-white-gold.png)

</details>

---

## 更多多色分色设计展示

以下图片为参考图对照、PCB 图形预览及配色示意，不代表实物打样结果或免费资格。金色效果仍需在实际订单中选择沉金；第三方角色素材及衍生图案数据的授权范围见 [说明](LICENSE_SCOPE.md)。

| 史迪仔 · 尤克里里（蓝色配色示意） | 美乐蒂 · 蕾丝花篮 |
|---|---|
| ![史迪仔蓝色配色正反面预览](docs/gallery/stitch-blue-front-back.png) | ![美乐蒂紫白金正反面预览](docs/gallery/melody-purple-front-back.png) |

| 气球小猪 · 红白金 | Hello Kitty · 蕾丝果篮 |
|---|---|
| ![气球小猪红白金正反面预览](docs/gallery/pig-balloon-red-front-back.png) | ![Hello Kitty果篮红白金正反面预览](docs/gallery/kitty-basket-red-front-back.png) |

| 蜜罐小熊 · 白色区域取舍 | 草莓小猪 · 红紫配色 |
|---|---|
| ![蜜罐小熊原图及两种分色方案对照](docs/gallery/bear-honey-source-and-variants.png) | ![草莓小猪原图及红紫配色方案对照](docs/gallery/pig-strawberry-source-and-variants.png) |

<details>
<summary>展开原图对照与配色细节（3 张）</summary>

史迪仔：原图、白色耳内区域方案与蓝色耳内区域方案。

![史迪仔原图及耳内区域分色对照](docs/gallery/stitch-source-and-ear-variants.png)

美乐蒂：原图、紫色方案与红色方案。

![美乐蒂原图及红紫配色方案对照](docs/gallery/melody-source-and-colour-variants.png)

气球小猪：原图与两种红色配色示意。

![气球小猪原图及红色配色方案对照](docs/gallery/pig-balloon-source-and-colour-variants.png)

</details>

<details>
<summary>展开早期样例：紫白金茶会、白金抱花与刀纹装饰板</summary>

| 紫白金茶会挂件 | 白金抱花挂件 |
|---|---|
| ![紫白金茶会双面预览](kuromi-purple-white-gold.png) | ![白金抱花双面预览](hello-kitty-white-gold.png) |

黑金白刀纹装饰板，同类脚本流程的定制扩展示例：

![200mm卷草刀纹双面预览](ornate-knife-black-gold-white.png)

![200mm齿刃刀纹双面预览](toothed-knife-black-gold-white.png)

</details>

---

## 快速安装与跨模型 AI 调用

1. 直接克隆本仓库（获取完整 `pcb-art-keychain/` 目录）或解压 `pcb-art-keychain-skill.zip`。
2. 将 `pcb-art-keychain/` 放入你所使用的 AI Agent 工具（Claude Code / OpenAI Codex / Google Gemini CLI & Antigravity / DeepSeek Agent）的 `skills/` 目录；也可直接让任意支持本地 Python 的 AI 阅读 `pcb-art-keychain/SKILL.md`。
3. 安装轻量级几何依赖：

```sh
python -m pip install -r pcb-art-keychain/scripts/requirements.txt
```

可直接发送给 AI 的标准提示词：

```text
请读取 pcb-art-keychain/SKILL.md，按工程工作流把我的参考图做成嘉立创 EDA 专业版双面装饰 PCB。
尺寸：[填写最大宽度和高度，单位 mm]。
配色：[填写阻焊颜色、沉金 ENIG、是否要底层暗纹电路或普通白丝印]。
挂孔与结构：[填写挂孔直径，或填“无孔无框画卡” / “内部镂空铣槽”]。
背面与文字：[填写背面方案；若有英文/年份/印章请做背面局部正向镜像]。
请在本地生成制造几何、双口径沉金面积检查（≤20% 比例及 ≤20cm² 单片面积）、正反面工艺预览、create_in_eda.js 脚本与 .epro2 工程归档，并给出嘉立创 EDA 导入与下单核对步骤。
```

## 在嘉立创 EDA 专业版中导入运行

- **方式 A（原生脚本一键绘制，最通用）**：打开嘉立创 EDA 专业版 → 新建空白 PCB → **「高级 → 运行脚本 → 导入」** 选择 `create_in_eda.js` → 点击「运行 (F9)」一次 → 保存并在 2D/3D 预览中「导入更新」查看顶底两面。
- **方式 B（V3 `.epro2` 工程归档导入）**：在嘉立创 EDA 专业版中选择 **「文件 → 导入 → 嘉立创EDA(专业版)」**，导入 `export_epro2.py` 生成的 `.epro2` 文件并核验 2D/3D 与 DRC。
- **方式 C（本地 Bridge 联机直推，可选）**：若本地已启动 `easyeda-bridge`（端口 `49620-49629`），运行 `python pcb-art-keychain/scripts/push_to_eda_bridge.py --script create_in_eda.js`。
- **下单必选核对**：脚本、`.epro2` 与预览金色均不会自动更改工厂订单参数；**下单时必须在订单「焊盘喷镀 / 表面处理」中手动明确选择「沉金（ENIG）」并核对阻焊颜色**。

## Skill 目录结构

| 内容 | 文件 |
|---|---|
| 工作流、三色调分层与工程约束 | [`pcb-art-keychain/SKILL.md`](pcb-art-keychain/SKILL.md) |
| 核心几何构建与双口径面积检查 | [`pcb-art-keychain/scripts/build_pcb_art.py`](pcb-art-keychain/scripts/build_pcb_art.py) |
| 嘉立创 EDA V3 `.epro2` 工程编译与独立回读 | [`pcb-art-keychain/scripts/export_epro2.py`](pcb-art-keychain/scripts/export_epro2.py) |
| 局部去毛刺与现有板安全补丁 | [`pcb-art-keychain/scripts/polish_art.py`](pcb-art-keychain/scripts/polish_art.py)、[`make_patch.py`](pcb-art-keychain/scripts/make_patch.py) |
| 直接几何 Gerber 导出与可选 Bridge 直推 | [`pcb-art-keychain/scripts/export_gerber.py`](pcb-art-keychain/scripts/export_gerber.py)、[`push_to_eda_bridge.py`](pcb-art-keychain/scripts/push_to_eda_bridge.py) |
| 分色、工艺映射、面积公式与 API 参考 | [`pcb-art-keychain/references/`](pcb-art-keychain/references/) |
| 5 套可运行真实工程验证套件 | [`examples/run_contest_cases.py`](examples/run_contest_cases.py) |

## English

A multi-model AI Agent Skill (`SKILL.md`) for turning reference artwork into manufacturable double-sided decorative PCBs in **EasyEDA Pro**. Locally computes DFM-checked vector layers (outer contour, CNC internal cutouts, real NPTH or hole-free cards, 3-tone under-mask copper trace relief, upright back-side typography, and dual `%` + `≤20 cm²` ENIG area checks), generating both an EasyEDA Pro `create_in_eda.js` script and a V3 `.epro2` (`.epru`) project archive.

## 许可证与复用

本项目原创且有权授权的代码、模板和文档采用 [MIT License](LICENSE)，版权声明为 `Copyright (c) 2026 Wu tai`。可依 MIT 条款使用、修改、整合和再分发，包括用于其他开源插件；复用时保留相应版权声明及许可文本。

**第三方角色图片、商标、预览图和衍生图案数据不包含在此授权内**，示例脚本与测试几何中嵌入的图案数据也一样。依赖和第三方内容继续遵守各自许可。具体见 [授权范围说明](LICENSE_SCOPE.md)。Skill 目录与下载包内已同步包含许可证和范围说明。
