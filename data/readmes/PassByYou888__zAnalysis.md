# zAnalysis

用纯 Pascal 编写的开源科学计算库：数据分析、渲染引擎与统计学习。不依赖任何第三方 Pascal 库，Delphi 与 FPC（Lazarus）双编译器支持，跨平台、可并行计算。

GPL-3.0 许可，不限制商业使用、拷贝与二次开发（见 [LICENSE](LICENSE)）。

**算法与解决方案全景清单：[docs/ALGORITHMS.md](docs/ALGORITHMS.md)（中文全量，594 行）· [docs/ALGORITHMS_en.md](docs/ALGORITHMS_en.md)（English summary）**

## 相关项目

- zAI — 机器视觉与人工智能：https://github.com/PassByYou888/zAI
- zVision — 纯粹的机器视觉：https://github.com/PassByYou888/zVision
- zAnalysis — 数据分析、渲染与统计学习基础库：https://github.com/PassByYou888/zAnalysis

## 仓库里有什么

zAnalysis 按“核心底座—渲染引擎—统计学习—行业方案—可运行示例”五层组织，源码保持 Delphi 与 FPC 双编译器兼容，平台差异由渲染宿主与少量条件编译吸收。

`Source/` 是核心底座，共 128 个文件，含 54 个 Pascal 单元、48 个 inc 与 21 篇单元文档。它提供 `Z.Core`、`Z.PascalStrings`、`Z.UPascalStrings`、`Z.UnicodeMixedLib`、`Z.MemoryStream`、`Z.Json`、`Z.Compress`（LZ4、Snappy 等）、`Z.Cipher`、`Z.AES`、`Z.MD5`、`Z.Geometry*`、`Z.Expression*`、`Z.ListEngine`、`Z.TextDataEngine`、`Z.Notify`、`Z.Cadencer`、`Z.MovementEngine`、`Z.Parsing`、`Z.DFE`、`Z.Diagnostics`、`Z.Status`、`Z.ZDB`、`Z.ZDB2` 等基础能力，覆盖内存与容器、字符串与编码、加密与校验、几何与表达式、序列化、压缩、任务与状态管理。

`Source/ObjectData/` 是 ZDB2 对象数据库的完整底层实现，共 59 个文件，含 54 个单元、2 个 inc 和 3 篇协议与设计文档。这里集中了 ZDB2 数据集、SQL 解析与执行、行与索引、事务与备份、压缩、连接、服务器客户端与协议等单元，是 `ZDB2_Demo` 和 `Z.ZDB2.*` 单元的直接依赖。

`Source/Render/` 是完整的 Z 轴渲染引擎，顶层 355 个文件（277 个单元、67 个 inc），另有 11 个平台与音频子目录以及 27 篇中文设计文档。它包含光栅库 `Z.MemoryRaster`（JPEG、PNG、WEBP、JLS 无损、Motion 等编解码与像素格式转换）、AGG 2.4 全量 Pascal 移植（`Z.Agg.*`，133 单元与 24 个像素格式 inc）、`Z.DrawEngine` 2D/3D 绘制与效果系统、`Z.DrawEngine.UI.*` 界面控件库、`Z.DrawEngine.Chart.*` 2D/3D 图表族（32 单元、85 个系列类）、`Coord3D` 与 `Scene` 场景图、`ScriptChart` 脚本图表、`Z.MemoryRaster.CVTOOL.*` 计算机视觉 60 个单元、`Z.Sound` 与 `Z.ZDB2.Raster`。平台接口分别位于 `DrawInterfaceInFMX`、`DrawInterfaceInVCL`、`LCL_Opengl`、`LCLDrawEngineControl`、`LCLDrawEngineImage`，音频接口位于 `SoundInterfaceInFMX`、`SoundInterfaceInBass` 与 `MiniAudio`。

`Source/Learn/` 是统计学习与行业解决方案，共 188 个文件（143 个单元、45 个 inc）。`Z.Learn` 系列覆盖线性代数、FFT、统计分布与假设检验、插值拟合、回归、KDTree、KMeans、SVM、SIFT、HOG、决策树、随机森林、DBSCAN、PageRank、推荐、TSP、文本贝叶斯等；`Z.Learn.NLOPT.*` 有 24 个优化器子单元、45 个优化算法；`Z.Industry.*` 有 79 个行业解决方案单元，另有 `Z.Commerce.*`、`Z.Finance.Performance`、`Z.Insurance.Actuarial`、`Z.Project.EVM`、`Z.SaaS.Subscription`、`Z.Ops.Manufacturing`、`Z.Cost.LlmPlan`、`Z.MemoryRaster.Histogram` 等领域模型。

`docs/` 保存算法与解决方案文档，其中 `ALGORITHMS.md` 是全量中文清单，逐层列出核心底座、线性代数与数值算法、统计学、曲线拟合与插值、回归、机器学习与决策算法、最优化、计算机视觉、图表族、渲染引擎、行业方案与领域管理模型；`ALGORITHMS_en.md` 是对应的英文摘要。

`demo/` 是示例工程与文档体系，详见下一节与 [demo/README.md](demo/README.md)。

## 示例工程与文档体系

仓库在 `demo/Delphi/` 与 `demo/Lazarus/` 下收录 7 套可运行示例，共 924 台：Delphi 456 台，FPC / Lazarus 468 台。每台 demo 都是独立目录，目录内保留主源码、工程文件、独立 `README.md` 与一张 `screenshot.jpg`；每个套件的根目录还有一份总索引 `README.md` 和一份 PascalMake 脚本 `pmmake.pms`。

- **Render_Demo**（Delphi 107 台、Lazarus 118 台）：Z 轴渲染引擎的可运行验证套件，覆盖光栅与编解码、AGG 矢量、DrawEngine 2D/3D、ZUI 控件、图表、音频与 ScriptChart。
- **CVTool_Demo**（Delphi 78 台、Lazarus 78 台）：计算机视觉工具演示，对应 `Z.MemoryRaster.CVTOOL.*` 的 60 个单元，包括阈值、滤波、边缘、形态学、特征、模板匹配、光流与二维码。
- **Chart_Demo**（Delphi 17 台、Lazarus 18 台）：`Z.DrawEngine.Chart.*` 图表族演示，包括趋势、分布、金融、仪表板、主题、压力测试、3D 效果与 ScriptChart。
- **Learn_Demo**（Delphi 39 台、Lazarus 39 台）：`Z.Learn.*` 统计学习演示，包括 PageRank、异常检测、音频指纹、分类、聚类、回归、降维与最优化器。
- **Industry_Demo**（Delphi 187 台、Lazarus 187 台）：`Z.Industry.*` 行业方案演示，覆盖制造、质检、纺织、食品、能源、供应链、零售、金融等 187 个场景。
- **MiniAudio_Demo**（Delphi 5 台、Lazarus 5 台）：`Source/Render/MiniAudio` 音频演示，包括 DemoCentre、Hello、Player、Synth 与 Spatial。
- **ZDB2_Demo**（Delphi 23 台、Lazarus 23 台）：`Z.ZDB2` 对象数据库与 ObjectData 数据集演示，包括组件、规模探测、崩溃测试、行业账套、并发查询、MRP 与 POS。

文档组织成三级体系：单台 demo 的 `README.md` 说明编号、平台、用途、源码入口与编译方式，并嵌入同目录截图；每个套件的 `README.md` 按编号列出全部 demo 的说明与入口；[demo/README.md](demo/README.md) 汇总 7 套的定位与编译方式。Chart_Demo 原先附带的 17 篇说明以 `NOTES.md` 保留在各台目录中，ZDB2 的 `_1287_MRP_Pro` 与 `_1288_POS_Pro` 保留 `DESIGN.md`。所有截图统一压缩为宽 720 px 的 JPEG；Delphi 与 Lazarus 的截图分别来自各自的 `Binary/` 运行结果，少数缺失屏幕截图的条目由可执行程序运行时自动捕获或以同编号同源构建补齐，并在对应 `README.md` 中注明。

## 编译与运行

**编译器要求**

Delphi RAD Studio 10.2.1 或更高版本（本轮以 Delphi 13 / 37.0 Win64 验证），以及 FPC 3.2.2 + Lazarus（本轮以 Lazarus 4.8 / x86_64-win64 验证）。

**用 PascalMake 统一生成工程**

每个平台、每个套件的根目录都有一份 `pmmake.pms`。它使用 PascalMake（pmmake）的 `enumerate` 枚举该套件下所有 `_*` 主源码，自动生成缺失的 `.dproj/.lpi`，或按脚本矫正已有工程文件；写出的单元搜索路径、输出目录与构建模式全部是相对路径，不依赖 IDE 的全局库路径，也不写任何盘符绝对路径。脚本默认生成 Debug 与 Release 两种模式（默认 Release），可执行文件写入套件下的 `Binary/`，中间文件写入 `Temp/lib/`，二者都不入库。

在仓库根目录可以这样生成并编译某套示例：

```
pmmake demo\Delphi\Render_Demo\pmmake.pms --build --mode=Release
pmmake demo\Lazarus\Render_Demo\pmmake.pms --build --mode=Release
```

只生成或矫正工程文件、不编译时去掉 `--build`；只看计划可加 `--dry-run`。pmmake 可从 PascalMake 项目获取并放入 `PATH`。仓库内的 14 份 `pmmake.pms` 已对全部 924 台 demo 生成或矫正 456 个 `.dproj` 与 468 个 `.lpi`，零失败；全部工程文件均不含盘符路径。

**本轮编译验证**

2026-12-20 在 Windows x86_64 上，用上述脚本生成的工程对 7 套示例各抽一台进行实编：Delphi 侧验证了 Render_Demo（FMX）、CVTool_Demo、Chart_Demo、Learn_Demo、Industry_Demo（VCL）、MiniAudio_Demo、ZDB2_Demo；Lazarus 侧验证了 Render_Demo（含依赖 `LazOpenGLContext` 的 `_333_Gallery`）、CVTool_Demo、Chart_Demo、Learn_Demo、Industry_Demo、MiniAudio_Demo、ZDB2_Demo，均编译链接通过。此前 FPC 3.2.2 全路径 smoke 编译（`Z.Core`、`Z.PascalStrings`、`Z.Learn`、`Z.MemoryRaster`、`Z.DrawEngine`、`Z.Json`）为 499670 行，输出 `zAnalysis smoke ok`。

请保持 `Source/`、`Source/Render/`、`Source/Learn/`、`Source/ObjectData/` 的相对层级，很多单元用 `{$I ..\Z.Define.inc}` 引用上级公共定义。

**字体与中文**

`Source/Render` 自带 `MemoryRaster_DefaultFont.RES` 与 `MemoryRaster_LargeFont.RES`；如需调整字符集，可自行重新生成字体库。

## 算法与解决方案怎么查

[docs/ALGORITHMS.md](docs/ALGORITHMS.md) 按 15 章展开：第 1 章给出六层全景；第 2 章是核心底座；第 3 至 8 章依次是线性代数与数值算法、统计学、曲线拟合与插值、回归分析、机器学习/分类/聚类/决策智能、最优化算法；第 9 章是计算机视觉的 60 个单元；第 10 章是图表族的 32 个单元与 85 个系列类；第 11 章是 Z 轴渲染引擎；第 12 章是 79 个行业方案单元；第 13 章是 8 个领域管理科学模型；第 14 章是示例工程索引；第 15 章是平台与编译；附录 A 按“我要解决什么”给出速查，附录 B 是目录速览。英文读者可先读 [docs/ALGORITHMS_en.md](docs/ALGORITHMS_en.md)。

## 许可

GPL-3.0，详见 [LICENSE](LICENSE)。zAnalysis 不限制商业用途与二次开发。

## 完整截图

以下是全部 924 台 demo 的截图，按平台与套件分组排列，每张图都链接到对应目录下的 `README.md` 与 `screenshot.jpg`。Delphi 456 张，Lazarus 468 张。

### Delphi · Render_Demo（107 台）

<p><img src="demo/Delphi/Render_Demo/_217_PrimitiveLanguage/screenshot.jpg" width="300" alt="_217_PrimitiveLanguage — Primitive Language"><br><sub><b>_217_PrimitiveLanguage</b> · Primitive Language</sub></p>
<p><img src="demo/Delphi/Render_Demo/_218_Typography/screenshot.jpg" width="300" alt="_218_Typography — Typography Under Control"><br><sub><b>_218_Typography</b> · Typography Under Control</sub></p>
<p><img src="demo/Delphi/Render_Demo/_219_VectorPaths/screenshot.jpg" width="300" alt="_219_VectorPaths — Vector Paths"><br><sub><b>_219_VectorPaths</b> · Vector Paths</sub></p>
<p><img src="demo/Delphi/Render_Demo/_220_RasterTextures/screenshot.jpg" width="300" alt="_220_RasterTextures — Procedural Textures"><br><sub><b>_220_RasterTextures</b> · Procedural Textures</sub></p>
<p><img src="demo/Delphi/Render_Demo/_221_CameraTransform/screenshot.jpg" width="300" alt="_221_CameraTransform — Camera and Coordinates"><br><sub><b>_221_CameraTransform</b> · Camera and Coordinates</sub></p>
<p><img src="demo/Delphi/Render_Demo/_222_ParticleField/screenshot.jpg" width="300" alt="_222_ParticleField — Particle Field"><br><sub><b>_222_ParticleField</b> · Particle Field</sub></p>
<p><img src="demo/Delphi/Render_Demo/_223_AlphaBlend/screenshot.jpg" width="300" alt="_223_AlphaBlend — Alpha and Blend"><br><sub><b>_223_AlphaBlend</b> · Alpha and Blend</sub></p>
<p><img src="demo/Delphi/Render_Demo/_224_DirectComposite/screenshot.jpg" width="300" alt="_224_DirectComposite — Direct Composite"><br><sub><b>_224_DirectComposite</b> · Direct Composite</sub></p>
<p><img src="demo/Delphi/Render_Demo/_225_UIPoster/screenshot.jpg" width="300" alt="_225_UIPoster — UI Poster"><br><sub><b>_225_UIPoster</b> · UI Poster</sub></p>
<p><img src="demo/Delphi/Render_Demo/_226_PlasmaField/screenshot.jpg" width="300" alt="_226_PlasmaField — Plasma Field"><br><sub><b>_226_PlasmaField</b> · Plasma Field</sub></p>
<p><img src="demo/Delphi/Render_Demo/_227_MandelbrotSet/screenshot.jpg" width="300" alt="_227_MandelbrotSet — Mandelbrot Set"><br><sub><b>_227_MandelbrotSet</b> · Mandelbrot Set</sub></p>
<p><img src="demo/Delphi/Render_Demo/_228_Metaballs/screenshot.jpg" width="300" alt="_228_Metaballs — Metaballs"><br><sub><b>_228_Metaballs</b> · Metaballs</sub></p>
<p><img src="demo/Delphi/Render_Demo/_229_BloomGlow/screenshot.jpg" width="300" alt="_229_BloomGlow — Bloom and Glow"><br><sub><b>_229_BloomGlow</b> · Bloom and Glow</sub></p>
<p><img src="demo/Delphi/Render_Demo/_230_Kaleidoscope/screenshot.jpg" width="300" alt="_230_Kaleidoscope — Kaleidoscope"><br><sub><b>_230_Kaleidoscope</b> · Kaleidoscope</sub></p>
<p><img src="demo/Delphi/Render_Demo/_231_VoronoiCells/screenshot.jpg" width="300" alt="_231_VoronoiCells — Voronoi Cells"><br><sub><b>_231_VoronoiCells</b> · Voronoi Cells</sub></p>
<p><img src="demo/Delphi/Render_Demo/_232_Topography/screenshot.jpg" width="300" alt="_232_Topography — Topographic Relief"><br><sub><b>_232_Topography</b> · Topographic Relief</sub></p>
<p><img src="demo/Delphi/Render_Demo/_233_Starfield/screenshot.jpg" width="300" alt="_233_Starfield — Nebula Starfield"><br><sub><b>_233_Starfield</b> · Nebula Starfield</sub></p>
<p><img src="demo/Delphi/Render_Demo/_234_WireframeTorus/screenshot.jpg" width="300" alt="_234_WireframeTorus — Wireframe Torus"><br><sub><b>_234_WireframeTorus</b> · Wireframe Torus</sub></p>
<p><img src="demo/Delphi/Render_Demo/_235_IsometricCity/screenshot.jpg" width="300" alt="_235_IsometricCity — Isometric City"><br><sub><b>_235_IsometricCity</b> · Isometric City</sub></p>
<p><img src="demo/Delphi/Render_Demo/_236_RibbonFlow/screenshot.jpg" width="300" alt="_236_RibbonFlow — Ribbon Flow"><br><sub><b>_236_RibbonFlow</b> · Ribbon Flow</sub></p>
<p><img src="demo/Delphi/Render_Demo/_237_Mandala/screenshot.jpg" width="300" alt="_237_Mandala — Radial Mandala"><br><sub><b>_237_Mandala</b> · Radial Mandala</sub></p>
<p><img src="demo/Delphi/Render_Demo/_238_RaymarchTorus/screenshot.jpg" width="300" alt="_238_RaymarchTorus — Raymarched Torus"><br><sub><b>_238_RaymarchTorus</b> · Raymarched Torus</sub></p>
<p><img src="demo/Delphi/Render_Demo/_239_Tunnel/screenshot.jpg" width="300" alt="_239_Tunnel — Hyperspace Tunnel"><br><sub><b>_239_Tunnel</b> · Hyperspace Tunnel</sub></p>
<p><img src="demo/Delphi/Render_Demo/_240_Smoke/screenshot.jpg" width="300" alt="_240_Smoke — Smoke Advection"><br><sub><b>_240_Smoke</b> · Smoke Advection</sub></p>
<p><img src="demo/Delphi/Render_Demo/_241_Caustics/screenshot.jpg" width="300" alt="_241_Caustics — Caustic Web"><br><sub><b>_241_Caustics</b> · Caustic Web</sub></p>
<p><img src="demo/Delphi/Render_Demo/_242_ShatteredGlass/screenshot.jpg" width="300" alt="_242_ShatteredGlass — Shattered Glass"><br><sub><b>_242_ShatteredGlass</b> · Shattered Glass</sub></p>
<p><img src="demo/Delphi/Render_Demo/_243_VortexParticles/screenshot.jpg" width="300" alt="_243_VortexParticles — Vortex Particles"><br><sub><b>_243_VortexParticles</b> · Vortex Particles</sub></p>
<p><img src="demo/Delphi/Render_Demo/_244_GodRays/screenshot.jpg" width="300" alt="_244_GodRays — Volumetric Light"><br><sub><b>_244_GodRays</b> · Volumetric Light</sub></p>
<p><img src="demo/Delphi/Render_Demo/_245_Marble/screenshot.jpg" width="300" alt="_245_Marble — Marble Strata"><br><sub><b>_245_Marble</b> · Marble Strata</sub></p>
<p><img src="demo/Delphi/Render_Demo/_246_HexMosaic/screenshot.jpg" width="300" alt="_246_HexMosaic — Hex Mosaic"><br><sub><b>_246_HexMosaic</b> · Hex Mosaic</sub></p>
<p><img src="demo/Delphi/Render_Demo/_247_Phyllotaxis/screenshot.jpg" width="300" alt="_247_Phyllotaxis — Phyllotaxis"><br><sub><b>_247_Phyllotaxis</b> · Phyllotaxis</sub></p>
<p><img src="demo/Delphi/Render_Demo/_248_Moire/screenshot.jpg" width="300" alt="_248_Moire — Moire Interference"><br><sub><b>_248_Moire</b> · Moire Interference</sub></p>
<p><img src="demo/Delphi/Render_Demo/_249_NeonHorizon/screenshot.jpg" width="300" alt="_249_NeonHorizon — Neon Horizon"><br><sub><b>_249_NeonHorizon</b> · Neon Horizon</sub></p>
<p><img src="demo/Delphi/Render_Demo/_250_MotionLoom/screenshot.jpg" width="300" alt="_250_MotionLoom — Motion Loom"><br><sub><b>_250_MotionLoom</b> · Motion Loom</sub></p>
<p><img src="demo/Delphi/Render_Demo/_251_BulletBallet/screenshot.jpg" width="300" alt="_251_BulletBallet — Bullet Ballet"><br><sub><b>_251_BulletBallet</b> · Bullet Ballet</sub></p>
<p><img src="demo/Delphi/Render_Demo/_252_SequenceClock/screenshot.jpg" width="300" alt="_252_SequenceClock — Sequence Clock"><br><sub><b>_252_SequenceClock</b> · Sequence Clock</sub></p>
<p><img src="demo/Delphi/Render_Demo/_253_ShadowParade/screenshot.jpg" width="300" alt="_253_ShadowParade — Shadow Parade"><br><sub><b>_253_ShadowParade</b> · Shadow Parade</sub></p>
<p><img src="demo/Delphi/Render_Demo/_254_CameraRig/screenshot.jpg" width="300" alt="_254_CameraRig — Camera Rig"><br><sub><b>_254_CameraRig</b> · Camera Rig</sub></p>
<p><img src="demo/Delphi/Render_Demo/_255_SequenceSwarm/screenshot.jpg" width="300" alt="_255_SequenceSwarm — Sequence Swarm"><br><sub><b>_255_SequenceSwarm</b> · Sequence Swarm</sub></p>
<p><img src="demo/Delphi/Render_Demo/_256_CoordinateSpaces/screenshot.jpg" width="300" alt="_256_CoordinateSpaces — Coordinate Spaces"><br><sub><b>_256_CoordinateSpaces</b> · Coordinate Spaces</sub></p>
<p><img src="demo/Delphi/Render_Demo/_257_TextMatrix/screenshot.jpg" width="300" alt="_257_TextMatrix — Text Matrix"><br><sub><b>_257_TextMatrix</b> · Text Matrix</sub></p>
<p><img src="demo/Delphi/Render_Demo/_258_ContactSheet/screenshot.jpg" width="300" alt="_258_ContactSheet — Suite Index"><br><sub><b>_258_ContactSheet</b> · Suite Index</sub></p>
<p><img src="demo/Delphi/Render_Demo/_259_Geometry2DVectorLab/screenshot.jpg" width="300" alt="_259_Geometry2DVectorLab — Vector and Shape Lab"><br><sub><b>_259_Geometry2DVectorLab</b> · Vector and Shape Lab</sub></p>
<p><img src="demo/Delphi/Render_Demo/_260_Geometry2DPolygonLab/screenshot.jpg" width="300" alt="_260_Geometry2DPolygonLab — Polygon and Packing Lab"><br><sub><b>_260_Geometry2DPolygonLab</b> · Polygon and Packing Lab</sub></p>
<p><img src="demo/Delphi/Render_Demo/_262_LowVectorLab/screenshot.jpg" width="300" alt="_262_LowVectorLab — Affine Vector and Matrix Lab"><br><sub><b>_262_LowVectorLab</b> · Affine Vector and Matrix Lab</sub></p>
<p><img src="demo/Delphi/Render_Demo/_263_RotationLab/screenshot.jpg" width="300" alt="_263_RotationLab — Pitch Turn Roll Lab"><br><sub><b>_263_RotationLab</b> · Pitch Turn Roll Lab</sub></p>
<p><img src="demo/Delphi/Render_Demo/_264_Geometry3DMatrixLab/screenshot.jpg" width="300" alt="_264_Geometry3DMatrixLab — Matrix and Box Lab"><br><sub><b>_264_Geometry3DMatrixLab</b> · Matrix and Box Lab</sub></p>
<p><img src="demo/Delphi/Render_Demo/_266_GeometryIndex/screenshot.jpg" width="300" alt="_266_GeometryIndex — Geometry Suite Index"><br><sub><b>_266_GeometryIndex</b> · Geometry Suite Index</sub></p>
<p><img src="demo/Delphi/Render_Demo/_267_ImageCodecQualityLab/screenshot.jpg" width="300" alt="_267_ImageCodecQualityLab — Image Codec Quality Lab"><br><sub><b>_267_ImageCodecQualityLab</b> · Image Codec Quality Lab</sub></p>
<p><img src="demo/Delphi/Render_Demo/_268_SpatialClusterLab/screenshot.jpg" width="300" alt="_268_SpatialClusterLab — Spatial Cluster Lab"><br><sub><b>_268_SpatialClusterLab</b> · Spatial Cluster Lab</sub></p>
<p><img src="demo/Delphi/Render_Demo/_269_SvmLab/screenshot.jpg" width="300" alt="_269_SvmLab — SVM Classifier Lab"><br><sub><b>_269_SvmLab</b> · SVM Classifier Lab</sub></p>
<p><img src="demo/Delphi/Render_Demo/_270_FilterPipelineLab/screenshot.jpg" width="300" alt="_270_FilterPipelineLab — Filter Pipeline Lab"><br><sub><b>_270_FilterPipelineLab</b> · Filter Pipeline Lab</sub></p>
<p><img src="demo/Delphi/Render_Demo/_271_ImagingLearnIndex/screenshot.jpg" width="300" alt="_271_ImagingLearnIndex — Imaging and Learning Index"><br><sub><b>_271_ImagingLearnIndex</b> · Imaging and Learning Index</sub></p>
<p><img src="demo/Delphi/Render_Demo/_272_TspRouteLab/screenshot.jpg" width="300" alt="_272_TspRouteLab — TSP Route Lab"><br><sub><b>_272_TspRouteLab</b> · TSP Route Lab</sub></p>
<p><img src="demo/Delphi/Render_Demo/_273_PageRankLab/screenshot.jpg" width="300" alt="_273_PageRankLab — PageRank Lab"><br><sub><b>_273_PageRankLab</b> · PageRank Lab</sub></p>
<p><img src="demo/Delphi/Render_Demo/_274_DecisionTreeLab/screenshot.jpg" width="300" alt="_274_DecisionTreeLab — Decision Tree Lab"><br><sub><b>_274_DecisionTreeLab</b> · Decision Tree Lab</sub></p>
<p><img src="demo/Delphi/Render_Demo/_275_KMeansPaletteLab/screenshot.jpg" width="300" alt="_275_KMeansPaletteLab — K-Means Palette Lab"><br><sub><b>_275_KMeansPaletteLab</b> · K-Means Palette Lab</sub></p>
<p><img src="demo/Delphi/Render_Demo/_276_LearnIndex3/screenshot.jpg" width="300" alt="_276_LearnIndex3 — Learning Index Three"><br><sub><b>_276_LearnIndex3</b> · Learning Index Three</sub></p>
<p><img src="demo/Delphi/Render_Demo/_277_MotionBlockLab/screenshot.jpg" width="300" alt="_277_MotionBlockLab — MOTION BLOCK MASK LAB"><br><sub><b>_277_MotionBlockLab</b> · MOTION BLOCK MASK LAB</sub></p>
<p><img src="demo/Delphi/Render_Demo/_278_MotionCodecLab/screenshot.jpg" width="300" alt="_278_MotionCodecLab — MOTION CODEC LAB"><br><sub><b>_278_MotionCodecLab</b> · MOTION CODEC LAB</sub></p>
<p><img src="demo/Delphi/Render_Demo/_279_MotionFieldLab/screenshot.jpg" width="300" alt="_279_MotionFieldLab — MOTION FIELD LAB"><br><sub><b>_279_MotionFieldLab</b> · MOTION FIELD LAB</sub></p>
<p><img src="demo/Delphi/Render_Demo/_280_MotionTrackLab/screenshot.jpg" width="300" alt="_280_MotionTrackLab — MOTION TRACK LAB"><br><sub><b>_280_MotionTrackLab</b> · MOTION TRACK LAB</sub></p>
<p><img src="demo/Delphi/Render_Demo/_281_MotionStabilizerLab/screenshot.jpg" width="300" alt="_281_MotionStabilizerLab — MOTION STABILIZER LAB"><br><sub><b>_281_MotionStabilizerLab</b> · MOTION STABILIZER LAB</sub></p>
<p><img src="demo/Delphi/Render_Demo/_282_ImageFitLab/screenshot.jpg" width="300" alt="_282_ImageFitLab — IMAGE FIT LAB"><br><sub><b>_282_ImageFitLab</b> · IMAGE FIT LAB</sub></p>
<p><img src="demo/Delphi/Render_Demo/_283_ImageSamplingLab/screenshot.jpg" width="300" alt="_283_ImageSamplingLab — IMAGE SAMPLING LAB"><br><sub><b>_283_ImageSamplingLab</b> · IMAGE SAMPLING LAB</sub></p>
<p><img src="demo/Delphi/Render_Demo/_284_ImageAtlasLab/screenshot.jpg" width="300" alt="_284_ImageAtlasLab — IMAGE ATLAS LAB"><br><sub><b>_284_ImageAtlasLab</b> · IMAGE ATLAS LAB</sub></p>
<p><img src="demo/Delphi/Render_Demo/_285_ImageBlendLab/screenshot.jpg" width="300" alt="_285_ImageBlendLab — IMAGE BLEND LAB"><br><sub><b>_285_ImageBlendLab</b> · IMAGE BLEND LAB</sub></p>
<p><img src="demo/Delphi/Render_Demo/_286_ImageWarpLab/screenshot.jpg" width="300" alt="_286_ImageWarpLab — IMAGE WARP LAB"><br><sub><b>_286_ImageWarpLab</b> · IMAGE WARP LAB</sub></p>
<p><img src="demo/Delphi/Render_Demo/_287_ImageTileLab/screenshot.jpg" width="300" alt="_287_ImageTileLab — IMAGE TILE LAB"><br><sub><b>_287_ImageTileLab</b> · IMAGE TILE LAB</sub></p>
<p><img src="demo/Delphi/Render_Demo/_288_SceneNodeLab/screenshot.jpg" width="300" alt="_288_SceneNodeLab — SCENE NODE LAB"><br><sub><b>_288_SceneNodeLab</b> · SCENE NODE LAB</sub></p>
<p><img src="demo/Delphi/Render_Demo/_289_ImageNodeLab/screenshot.jpg" width="300" alt="_289_ImageNodeLab — IMAGE NODE LAB"><br><sub><b>_289_ImageNodeLab</b> · IMAGE NODE LAB</sub></p>
<p><img src="demo/Delphi/Render_Demo/_290_NodeSwarmLab/screenshot.jpg" width="300" alt="_290_NodeSwarmLab — NODE SWARM"><br><sub><b>_290_NodeSwarmLab</b> · NODE SWARM</sub></p>
<p><img src="demo/Delphi/Render_Demo/_291_TrailChartLab/screenshot.jpg" width="300" alt="_291_TrailChartLab — TRAIL &amp; SIGNAL"><br><sub><b>_291_TrailChartLab</b> · TRAIL &amp; SIGNAL</sub></p>
<p><img src="demo/Delphi/Render_Demo/_292_PairTrailLab/screenshot.jpg" width="300" alt="_292_PairTrailLab — PAIR TRAILS"><br><sub><b>_292_PairTrailLab</b> · PAIR TRAILS</sub></p>
<p><img src="demo/Delphi/Render_Demo/_293_TrailWeightsLab/screenshot.jpg" width="300" alt="_293_TrailWeightsLab — TRAIL WEIGHTS"><br><sub><b>_293_TrailWeightsLab</b> · TRAIL WEIGHTS</sub></p>
<p><img src="demo/Delphi/Render_Demo/_294_SpeedRampLab/screenshot.jpg" width="300" alt="_294_SpeedRampLab — SPEED RAMP"><br><sub><b>_294_SpeedRampLab</b> · SPEED RAMP</sub></p>
<p><img src="demo/Delphi/Render_Demo/_295_PackRaceLab/screenshot.jpg" width="300" alt="_295_PackRaceLab — PACK RACE"><br><sub><b>_295_PackRaceLab</b> · PACK RACE</sub></p>
<p><img src="demo/Delphi/Render_Demo/_296_SideShooterLab/screenshot.jpg" width="300" alt="_296_SideShooterLab — SIDE SHOOTER"><br><sub><b>_296_SideShooterLab</b> · SIDE SHOOTER</sub></p>
<p><img src="demo/Delphi/Render_Demo/_297_AlphaTexGen/screenshot.jpg" width="300" alt="_297_AlphaTexGen — Alpha Texture Generator"><br><sub><b>_297_AlphaTexGen</b> · Alpha Texture Generator</sub></p>
<p><img src="demo/Delphi/Render_Demo/_297_ShadowWallLab/screenshot.jpg" width="300" alt="_297_ShadowWallLab — Alpha Shadow Wall"><br><sub><b>_297_ShadowWallLab</b> · Alpha Shadow Wall</sub></p>
<p><img src="demo/Delphi/Render_Demo/_298_ShadowCacheLab/screenshot.jpg" width="300" alt="_298_ShadowCacheLab — SHADOW CACHE FIELD"><br><sub><b>_298_ShadowCacheLab</b> · SHADOW CACHE FIELD</sub></p>
<p><img src="demo/Delphi/Render_Demo/_299_FlowFieldLab/screenshot.jpg" width="300" alt="_299_FlowFieldLab — CURL FLOW FIELD"><br><sub><b>_299_FlowFieldLab</b> · CURL FLOW FIELD</sub></p>
<p><img src="demo/Delphi/Render_Demo/_300_VoronoiLab/screenshot.jpg" width="300" alt="_300_VoronoiLab — VORONOI FRACTURE"><br><sub><b>_300_VoronoiLab</b> · VORONOI FRACTURE</sub></p>
<p><img src="demo/Delphi/Render_Demo/_301_MetaballLab/screenshot.jpg" width="300" alt="_301_MetaballLab — METABALL ISOLINE"><br><sub><b>_301_MetaballLab</b> · METABALL ISOLINE</sub></p>
<p><img src="demo/Delphi/Render_Demo/_302_SpectrumLab/screenshot.jpg" width="300" alt="_302_SpectrumLab — SPECTRUM WATERFALL"><br><sub><b>_302_SpectrumLab</b> · SPECTRUM WATERFALL</sub></p>
<p><img src="demo/Delphi/Render_Demo/_303_BoidsLab/screenshot.jpg" width="300" alt="_303_BoidsLab — BOIDS WITH A HASH"><br><sub><b>_303_BoidsLab</b> · BOIDS WITH A HASH</sub></p>
<p><img src="demo/Delphi/Render_Demo/_304_RibbonLab/screenshot.jpg" width="300" alt="_304_RibbonLab — CATMULL ROM RIBBON"><br><sub><b>_304_RibbonLab</b> · CATMULL ROM RIBBON</sub></p>
<p><img src="demo/Delphi/Render_Demo/_305_ReactionLab/screenshot.jpg" width="300" alt="_305_ReactionLab — GRAY SCOTT FIELDS"><br><sub><b>_305_ReactionLab</b> · GRAY SCOTT FIELDS</sub></p>
<p><img src="demo/Delphi/Render_Demo/_306_PathLab/screenshot.jpg" width="300" alt="_306_PathLab — A STAR ON A GRID"><br><sub><b>_306_PathLab</b> · A STAR ON A GRID</sub></p>
<p><img src="demo/Delphi/Render_Demo/_307_LSystemLab/screenshot.jpg" width="300" alt="_307_LSystemLab — L SYSTEM GARDEN"><br><sub><b>_307_LSystemLab</b> · L SYSTEM GARDEN</sub></p>
<p><img src="demo/Delphi/Render_Demo/_308_ClothLab/screenshot.jpg" width="300" alt="_308_ClothLab — VERLET CLOTH"><br><sub><b>_308_ClothLab</b> · VERLET CLOTH</sub></p>
<p><img src="demo/Delphi/Render_Demo/_309_TerrainLab/screenshot.jpg" width="300" alt="_309_TerrainLab — CONTOUR TERRAIN"><br><sub><b>_309_TerrainLab</b> · CONTOUR TERRAIN</sub></p>
<p><img src="demo/Delphi/Render_Demo/_310_HullLab/screenshot.jpg" width="300" alt="_310_HullLab — CONVEX HULL SWEEP"><br><sub><b>_310_HullLab</b> · CONVEX HULL SWEEP</sub></p>
<p><img src="demo/Delphi/Render_Demo/_311_WaveLab/screenshot.jpg" width="300" alt="_311_WaveLab — WAVE INTERFERENCE"><br><sub><b>_311_WaveLab</b> · WAVE INTERFERENCE</sub></p>
<p><img src="demo/Delphi/Render_Demo/_312_LifeLab/screenshot.jpg" width="300" alt="_312_LifeLab — LIFE ON A GRID"><br><sub><b>_312_LifeLab</b> · LIFE ON A GRID</sub></p>
<p><img src="demo/Delphi/Render_Demo/_313_CircleLab/screenshot.jpg" width="300" alt="_313_CircleLab — SMALLEST ENCLOSING CIRCLE"><br><sub><b>_313_CircleLab</b> · SMALLEST ENCLOSING CIRCLE</sub></p>
<p><img src="demo/Delphi/Render_Demo/_314_KMeansLab/screenshot.jpg" width="300" alt="_314_KMeansLab — K MEANS CLUSTERS"><br><sub><b>_314_KMeansLab</b> · K MEANS CLUSTERS</sub></p>
<p><img src="demo/Delphi/Render_Demo/_315_SortLab/screenshot.jpg" width="300" alt="_315_SortLab — SORT RACE"><br><sub><b>_315_SortLab</b> · SORT RACE</sub></p>
<p><img src="demo/Delphi/Render_Demo/_316_DelaunayLab/screenshot.jpg" width="300" alt="_316_DelaunayLab — DELAUNAY MESH"><br><sub><b>_316_DelaunayLab</b> · DELAUNAY MESH</sub></p>
<p><img src="demo/Delphi/Render_Demo/_317_HilbertLab/screenshot.jpg" width="300" alt="_317_HilbertLab — HILBERT RANGES"><br><sub><b>_317_HilbertLab</b> · HILBERT RANGES</sub></p>
<p><img src="demo/Delphi/Render_Demo/_318_ContourLab/screenshot.jpg" width="300" alt="_318_ContourLab — MARCHING SQUARES"><br><sub><b>_318_ContourLab</b> · MARCHING SQUARES</sub></p>
<p><img src="demo/Delphi/Render_Demo/_319_RaycastLab/screenshot.jpg" width="300" alt="_319_RaycastLab — RAYCAST CORRIDOR"><br><sub><b>_319_RaycastLab</b> · RAYCAST CORRIDOR</sub></p>
<p><img src="demo/Delphi/Render_Demo/_320_JuliaLab/screenshot.jpg" width="300" alt="_320_JuliaLab — JULIA RASTER"><br><sub><b>_320_JuliaLab</b> · JULIA RASTER</sub></p>
<p><img src="demo/Delphi/Render_Demo/_321_FourierLab/screenshot.jpg" width="300" alt="_321_FourierLab — FOURIER EPICYCLES"><br><sub><b>_321_FourierLab</b> · FOURIER EPICYCLES</sub></p>
<p><img src="demo/Delphi/Render_Demo/_322_Coord3DLab/screenshot.jpg" width="300" alt="_322_Coord3DLab — 3D COORDINATE LAB"><br><sub><b>_322_Coord3DLab</b> · 3D COORDINATE LAB</sub></p>
<p><img src="demo/Delphi/Render_Demo/_323_UIWindowLab/screenshot.jpg" width="300" alt="_323_UIWindowLab — UI Window Lab"><br><sub><b>_323_UIWindowLab</b> · UI Window Lab</sub></p>
<p><img src="demo/Delphi/Render_Demo/_324_UIWidgetLab/screenshot.jpg" width="300" alt="_324_UIWidgetLab — UI Widget Lab"><br><sub><b>_324_UIWidgetLab</b> · UI Widget Lab</sub></p>

### Delphi · CVTool_Demo（78 台）

<p><img src="demo/Delphi/CVTool_Demo/_601_CvTool_Overview/screenshot.jpg" width="300" alt="_601_CvTool_Overview — CVTOOL capability board"><br><sub><b>_601_CvTool_Overview</b> · CVTOOL capability board</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_602_CvTool_GrayThreshold/screenshot.jpg" width="300" alt="_602_CvTool_GrayThreshold — Grey, colour and threshold"><br><sub><b>_602_CvTool_GrayThreshold</b> · Grey, colour and threshold</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_603_CvTool_Filters/screenshot.jpg" width="300" alt="_603_CvTool_Filters — Denoise filters"><br><sub><b>_603_CvTool_Filters</b> · Denoise filters</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_604_CvTool_Edges/screenshot.jpg" width="300" alt="_604_CvTool_Edges — Edge operators"><br><sub><b>_604_CvTool_Edges</b> · Edge operators</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_605_CvTool_Morphology/screenshot.jpg" width="300" alt="_605_CvTool_Morphology — Morphology operators"><br><sub><b>_605_CvTool_Morphology</b> · Morphology operators</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_606_CvTool_Components/screenshot.jpg" width="300" alt="_606_CvTool_Components — Components and moments"><br><sub><b>_606_CvTool_Components</b> · Components and moments</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_607_CvTool_Geometry/screenshot.jpg" width="300" alt="_607_CvTool_Geometry — Resample and warp"><br><sub><b>_607_CvTool_Geometry</b> · Resample and warp</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_608_CvTool_Corners/screenshot.jpg" width="300" alt="_608_CvTool_Corners — Corner detectors"><br><sub><b>_608_CvTool_Corners</b> · Corner detectors</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_609_CvTool_Matching/screenshot.jpg" width="300" alt="_609_CvTool_Matching — ORB and BRISK matching"><br><sub><b>_609_CvTool_Matching</b> · ORB and BRISK matching</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_610_CvTool_SiftSurf/screenshot.jpg" width="300" alt="_610_CvTool_SiftSurf — SIFT and SURF"><br><sub><b>_610_CvTool_SiftSurf</b> · SIFT and SURF</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_611_CvTool_Hough/screenshot.jpg" width="300" alt="_611_CvTool_Hough — Hough circles"><br><sub><b>_611_CvTool_Hough</b> · Hough circles</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_612_CvTool_TemplateMatch/screenshot.jpg" width="300" alt="_612_CvTool_TemplateMatch — Template matching"><br><sub><b>_612_CvTool_TemplateMatch</b> · Template matching</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_613_CvTool_Codes/screenshot.jpg" width="300" alt="_613_CvTool_Codes — QR and EAN-13"><br><sub><b>_613_CvTool_Codes</b> · QR and EAN-13</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_614_CvTool_InpaintClahe/screenshot.jpg" width="300" alt="_614_CvTool_InpaintClahe — Inpaint and CLAHE"><br><sub><b>_614_CvTool_InpaintClahe</b> · Inpaint and CLAHE</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_615_CvTool_MserBlobHog/screenshot.jpg" width="300" alt="_615_CvTool_MserBlobHog — MSER, blobs and HOG"><br><sub><b>_615_CvTool_MserBlobHog</b> · MSER, blobs and HOG</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_616_CvTool_Pipeline/screenshot.jpg" width="300" alt="_616_CvTool_Pipeline — One pipeline, end to end"><br><sub><b>_616_CvTool_Pipeline</b> · One pipeline, end to end</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_617_CvTool_Invariants/screenshot.jpg" width="300" alt="_617_CvTool_Invariants — Invariants and exactness"><br><sub><b>_617_CvTool_Invariants</b> · Invariants and exactness</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_618_CvTool_Resample/screenshot.jpg" width="300" alt="_618_CvTool_Resample — Resampling: kernels, aliasing, pyramids"><br><sub><b>_618_CvTool_Resample</b> · Resampling: kernels, aliasing, pyramids</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_619_CvTool_BinaryDesc/screenshot.jpg" width="300" alt="_619_CvTool_BinaryDesc — Binary descriptors: Brisk and Orb"><br><sub><b>_619_CvTool_BinaryDesc</b> · Binary descriptors: Brisk and Orb</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_620_CvTool_ColorRange/screenshot.jpg" width="300" alt="_620_CvTool_ColorRange — Colour spaces and range masks"><br><sub><b>_620_CvTool_ColorRange</b> · Colour spaces and range masks</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_621_CvTool_Arithmetic/screenshot.jpg" width="300" alt="_621_CvTool_Arithmetic — Pixel arithmetic, LUT, normalise"><br><sub><b>_621_CvTool_Arithmetic</b> · Pixel arithmetic, LUT, normalise</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_622_CvTool_Border/screenshot.jpg" width="300" alt="_622_CvTool_Border — Border extrapolation and polar warp"><br><sub><b>_622_CvTool_Border</b> · Border extrapolation and polar warp</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_623_CvTool_Contours/screenshot.jpg" width="300" alt="_623_CvTool_Contours — Contours, hulls and shape matching"><br><sub><b>_623_CvTool_Contours</b> · Contours, hulls and shape matching</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_624_CvTool_ShapeFit/screenshot.jpg" width="300" alt="_624_CvTool_ShapeFit — Fitting geometry to contours"><br><sub><b>_624_CvTool_ShapeFit</b> · Fitting geometry to contours</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_625_CvTool_Histogram/screenshot.jpg" width="300" alt="_625_CvTool_Histogram — Histograms, statistics, reductions"><br><sub><b>_625_CvTool_Histogram</b> · Histograms, statistics, reductions</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_626_CvTool_Segment/screenshot.jpg" width="300" alt="_626_CvTool_Segment — Flood fill, k-means, watershed, grabcut"><br><sub><b>_626_CvTool_Segment</b> · Flood fill, k-means, watershed, grabcut</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_627_CvTool_GeometryOps/screenshot.jpg" width="300" alt="_627_CvTool_GeometryOps — Flip, transpose, rotate, concat, subpix"><br><sub><b>_627_CvTool_GeometryOps</b> · Flip, transpose, rotate, concat, subpix</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_628_CvTool_Filters2D/screenshot.jpg" width="300" alt="_628_CvTool_Filters2D — Custom kernels, separable, variance, gabor"><br><sub><b>_628_CvTool_Filters2D</b> · Custom kernels, separable, variance, gabor</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_629_CvTool_Motion3D/screenshot.jpg" width="300" alt="_629_CvTool_Motion3D — Phase correlate, optical flow, homography, projection"><br><sub><b>_629_CvTool_Motion3D</b> · Phase correlate, optical flow, homography, projection</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_630_CvTool_PhotoColor/screenshot.jpg" width="300" alt="_630_CvTool_PhotoColor — Otsu, Hough lines, seamless clone, HLS"><br><sub><b>_630_CvTool_PhotoColor</b> · Otsu, Hough lines, seamless clone, HLS</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_631_CvTool_ChannelsAlg/screenshot.jpg" width="300" alt="_631_CvTool_ChannelsAlg — Channels and linear algebra"><br><sub><b>_631_CvTool_ChannelsAlg</b> · Channels and linear algebra</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_632_CvTool_DerivModes/screenshot.jpg" width="300" alt="_632_CvTool_DerivModes — Derivative kernels, threshold modes, undistortion"><br><sub><b>_632_CvTool_DerivModes</b> · Derivative kernels, threshold modes, undistortion</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_633_CvTool_Pyramid/screenshot.jpg" width="300" alt="_633_CvTool_Pyramid — Gaussian pyramid, exactly"><br><sub><b>_633_CvTool_Pyramid</b> · Gaussian pyramid, exactly</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_634_CvTool_Clahe/screenshot.jpg" width="300" alt="_634_CvTool_Clahe — CLAHE, tile by tile"><br><sub><b>_634_CvTool_Clahe</b> · CLAHE, tile by tile</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_635_CvTool_FloodFill/screenshot.jpg" width="300" alt="_635_CvTool_FloodFill — Flood fill, by the rules"><br><sub><b>_635_CvTool_FloodFill</b> · Flood fill, by the rules</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_636_CvTool_GrabCut/screenshot.jpg" width="300" alt="_636_CvTool_GrabCut — GrabCut convergence"><br><sub><b>_636_CvTool_GrabCut</b> · GrabCut convergence</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_637_CvTool_Bilateral/screenshot.jpg" width="300" alt="_637_CvTool_Bilateral — Bilateral, knob by knob"><br><sub><b>_637_CvTool_Bilateral</b> · Bilateral, knob by knob</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_638_CvTool_HoughGrid/screenshot.jpg" width="300" alt="_638_CvTool_HoughGrid — Hough accumulator resolution"><br><sub><b>_638_CvTool_HoughGrid</b> · Hough accumulator resolution</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_639_CvTool_CannyParams/screenshot.jpg" width="300" alt="_639_CvTool_CannyParams — Canny: aperture, hysteresis, L1 or L2"><br><sub><b>_639_CvTool_CannyParams</b> · Canny: aperture, hysteresis, L1 or L2</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_640_CvTool_KMeans/screenshot.jpg" width="300" alt="_640_CvTool_KMeans — K-means quantization: how many levels?"><br><sub><b>_640_CvTool_KMeans</b> · K-means quantization: how many levels?</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_641_CvTool_Watershed/screenshot.jpg" width="300" alt="_641_CvTool_Watershed — Watershed: markers decide the basins"><br><sub><b>_641_CvTool_Watershed</b> · Watershed: markers decide the basins</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_642_CvTool_HuMatch/screenshot.jpg" width="300" alt="_642_CvTool_HuMatch — Hu moments: rotate, scale, match"><br><sub><b>_642_CvTool_HuMatch</b> · Hu moments: rotate, scale, match</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_643_CvTool_Surf/screenshot.jpg" width="300" alt="_643_CvTool_Surf — SURF: threshold, octaves and invariance"><br><sub><b>_643_CvTool_Surf</b> · SURF: threshold, octaves and invariance</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_644_CvTool_Inpaint/screenshot.jpg" width="300" alt="_644_CvTool_Inpaint — Inpaint: radius, hole width and method"><br><sub><b>_644_CvTool_Inpaint</b> · Inpaint: radius, hole width and method</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_645_CvTool_QrRobust/screenshot.jpg" width="300" alt="_645_CvTool_QrRobust — QR: blur, scale, quiet zone, noise"><br><sub><b>_645_CvTool_QrRobust</b> · QR: blur, scale, quiet zone, noise</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_646_CvTool_BarcodeWalls/screenshot.jpg" width="300" alt="_646_CvTool_BarcodeWalls — Barcode: module width, rows, blur, tilt"><br><sub><b>_646_CvTool_BarcodeWalls</b> · Barcode: module width, rows, blur, tilt</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_647_CvTool_HogGrid/screenshot.jpg" width="300" alt="_647_CvTool_HogGrid — HOG: cell, block stride, bins"><br><sub><b>_647_CvTool_HogGrid</b> · HOG: cell, block stride, bins</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_648_CvTool_FlowParams/screenshot.jpg" width="300" alt="_648_CvTool_FlowParams — Optical flow: window, levels, threshold"><br><sub><b>_648_CvTool_FlowParams</b> · Optical flow: window, levels, threshold</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_649_CvTool_ThresholdModes/screenshot.jpg" width="300" alt="_649_CvTool_ThresholdModes — Threshold: level, auto, polarity"><br><sub><b>_649_CvTool_ThresholdModes</b> · Threshold: level, auto, polarity</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_650_CvTool_MorphShapes/screenshot.jpg" width="300" alt="_650_CvTool_MorphShapes — Morphology: shape, size, iteration"><br><sub><b>_650_CvTool_MorphShapes</b> · Morphology: shape, size, iteration</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_651_CvTool_ComponentLabels/screenshot.jpg" width="300" alt="_651_CvTool_ComponentLabels — Components: connectivity, area, stats"><br><sub><b>_651_CvTool_ComponentLabels</b> · Components: connectivity, area, stats</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_652_CvTool_HoughBins/screenshot.jpg" width="300" alt="_652_CvTool_HoughBins — Hough: rho step, theta step, votes"><br><sub><b>_652_CvTool_HoughBins</b> · Hough: rho step, theta step, votes</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_653_CvTool_ResizeMethods/screenshot.jpg" width="300" alt="_653_CvTool_ResizeMethods — Resize: nearest, linear, area, cubic"><br><sub><b>_653_CvTool_ResizeMethods</b> · Resize: nearest, linear, area, cubic</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_654_CvTool_BlurKernels/screenshot.jpg" width="300" alt="_654_CvTool_BlurKernels — Blur: box, gaussian, median, bilateral"><br><sub><b>_654_CvTool_BlurKernels</b> · Blur: box, gaussian, median, bilateral</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_655_CvTool_RemapWarp/screenshot.jpg" width="300" alt="_655_CvTool_RemapWarp — Remap vs warpAffine"><br><sub><b>_655_CvTool_RemapWarp</b> · Remap vs warpAffine</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_656_CvTool_DistanceFields/screenshot.jpg" width="300" alt="_656_CvTool_DistanceFields — Distance: L1, L2 and chamfer"><br><sub><b>_656_CvTool_DistanceFields</b> · Distance: L1, L2 and chamfer</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_657_CvTool_ChannelPlanes/screenshot.jpg" width="300" alt="_657_CvTool_ChannelPlanes — Channels: split, merge, alpha"><br><sub><b>_657_CvTool_ChannelPlanes</b> · Channels: split, merge, alpha</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_658_CvTool_AffineFit/screenshot.jpg" width="300" alt="_658_CvTool_AffineFit — Affine and perspective fit"><br><sub><b>_658_CvTool_AffineFit</b> · Affine and perspective fit</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_659_CvTool_FilterExtra/screenshot.jpg" width="300" alt="_659_CvTool_FilterExtra — Separable, squared box, Gabor"><br><sub><b>_659_CvTool_FilterExtra</b> · Separable, squared box, Gabor</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_660_CvTool_PolarShift/screenshot.jpg" width="300" alt="_660_CvTool_PolarShift — Polar: rotation becomes a shift"><br><sub><b>_660_CvTool_PolarShift</b> · Polar: rotation becomes a shift</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_661_CvTool_Accumulators/screenshot.jpg" width="300" alt="_661_CvTool_Accumulators — Accumulate, reduce, sort"><br><sub><b>_661_CvTool_Accumulators</b> · Accumulate, reduce, sort</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_662_CvTool_ShapeMetric/screenshot.jpg" width="300" alt="_662_CvTool_ShapeMetric — MatchShapes: what it ignores"><br><sub><b>_662_CvTool_ShapeMetric</b> · MatchShapes: what it ignores</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_663_CvTool_GreyMorph/screenshot.jpg" width="300" alt="_663_CvTool_GreyMorph — Grey morphology: the probe wins"><br><sub><b>_663_CvTool_GreyMorph</b> · Grey morphology: the probe wins</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_664_CvTool_ColorSpaces/screenshot.jpg" width="300" alt="_664_CvTool_ColorSpaces — Colour spaces: HSV, HLS, back"><br><sub><b>_664_CvTool_ColorSpaces</b> · Colour spaces: HSV, HLS, back</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_665_CvTool_PyramidRecon/screenshot.jpg" width="300" alt="_665_CvTool_PyramidRecon — Pyramids: what Laplacian puts back"><br><sub><b>_665_CvTool_PyramidRecon</b> · Pyramids: what Laplacian puts back</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_666_CvTool_MomentOrientation/screenshot.jpg" width="300" alt="_666_CvTool_MomentOrientation — Moments: which way the blob points"><br><sub><b>_666_CvTool_MomentOrientation</b> · Moments: which way the blob points</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_667_CvTool_TransformAlgebra/screenshot.jpg" width="300" alt="_667_CvTool_TransformAlgebra — Affine algebra: order, pivot, inverse"><br><sub><b>_667_CvTool_TransformAlgebra</b> · Affine algebra: order, pivot, inverse</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_668_CvTool_StatsNorms/screenshot.jpg" width="300" alt="_668_CvTool_StatsNorms — Statistics: norms, ties, 64 bit sums"><br><sub><b>_668_CvTool_StatsNorms</b> · Statistics: norms, ties, 64 bit sums</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_669_CvTool_NormalizeModes/screenshot.jpg" width="300" alt="_669_CvTool_NormalizeModes — Normalize: Alpha, Beta and four norms"><br><sub><b>_669_CvTool_NormalizeModes</b> · Normalize: Alpha, Beta and four norms</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_670_CvTool_BlobFilters/screenshot.jpg" width="300" alt="_670_CvTool_BlobFilters — Blobs: threshold, area, circularity"><br><sub><b>_670_CvTool_BlobFilters</b> · Blobs: threshold, area, circularity</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_671_CvTool_MserScale/screenshot.jpg" width="300" alt="_671_CvTool_MserScale — MSER: delta, variation, both polarities"><br><sub><b>_671_CvTool_MserScale</b> · MSER: delta, variation, both polarities</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_672_CvTool_TemplateAlgebra/screenshot.jpg" width="300" alt="_672_CvTool_TemplateAlgebra — Template match: six methods, one peak"><br><sub><b>_672_CvTool_TemplateAlgebra</b> · Template match: six methods, one peak</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_673_CvTool_SvdRank/screenshot.jpg" width="300" alt="_673_CvTool_SvdRank — PCA and SVD: rank, energy, conditioning"><br><sub><b>_673_CvTool_SvdRank</b> · PCA and SVD: rank, energy, conditioning</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_674_CvTool_HomographyFit/screenshot.jpg" width="300" alt="_674_CvTool_HomographyFit — Homography: four points, outliers, degenerate sets"><br><sub><b>_674_CvTool_HomographyFit</b> · Homography: four points, outliers, degenerate sets</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_675_CvTool_CameraModel/screenshot.jpg" width="300" alt="_675_CvTool_CameraModel — Camera model: Rodrigues, project, undistort"><br><sub><b>_675_CvTool_CameraModel</b> · Camera model: Rodrigues, project, undistort</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_676_CvTool_SiftScale/screenshot.jpg" width="300" alt="_676_CvTool_SiftScale — SIFT: scale, orientation, descriptor"><br><sub><b>_676_CvTool_SiftScale</b> · SIFT: scale, orientation, descriptor</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_677_CvTool_FastArc/screenshot.jpg" width="300" alt="_677_CvTool_FastArc — FAST: the arc, the gate, the suppression"><br><sub><b>_677_CvTool_FastArc</b> · FAST: the arc, the gate, the suppression</sub></p>
<p><img src="demo/Delphi/CVTool_Demo/_678_CvTool_FlipAxis/screenshot.jpg" width="300" alt="_678_CvTool_FlipAxis — Flip and transpose: mirrors, axes, handedness"><br><sub><b>_678_CvTool_FlipAxis</b> · Flip and transpose: mirrors, axes, handedness</sub></p>

### Delphi · Chart_Demo（17 台）

<p><img src="demo/Delphi/Chart_Demo/_280_Chart_Overview/screenshot.jpg" width="300" alt="_280_Chart_Overview — Overview"><br><sub><b>_280_Chart_Overview</b> · Overview</sub></p>
<p><img src="demo/Delphi/Chart_Demo/_281_Chart_Trends/screenshot.jpg" width="300" alt="_281_Chart_Trends — Trends, gaps and stacking"><br><sub><b>_281_Chart_Trends</b> · Trends, gaps and stacking</sub></p>
<p><img src="demo/Delphi/Chart_Demo/_282_Chart_Distribution/screenshot.jpg" width="300" alt="_282_Chart_Distribution — Distribution and uncertainty"><br><sub><b>_282_Chart_Distribution</b> · Distribution and uncertainty</sub></p>
<p><img src="demo/Delphi/Chart_Demo/_283_Chart_Classifier/screenshot.jpg" width="300" alt="_283_Chart_Classifier — Classifier evidence"><br><sub><b>_283_Chart_Classifier</b> · Classifier evidence</sub></p>
<p><img src="demo/Delphi/Chart_Demo/_284_Chart_Financial/screenshot.jpg" width="300" alt="_284_Chart_Financial — Financial views"><br><sub><b>_284_Chart_Financial</b> · Financial views</sub></p>
<p><img src="demo/Delphi/Chart_Demo/_285_Chart_Dashboard/screenshot.jpg" width="300" alt="_285_Chart_Dashboard — Eleven small multiples"><br><sub><b>_285_Chart_Dashboard</b> · Eleven small multiples</sub></p>
<p><img src="demo/Delphi/Chart_Demo/_286_Chart_ThemeLab/screenshot.jpg" width="300" alt="_286_Chart_ThemeLab — Chart theme laboratory"><br><sub><b>_286_Chart_ThemeLab</b> · Chart theme laboratory</sub></p>
<p><img src="demo/Delphi/Chart_Demo/_287_Chart_StressLab/screenshot.jpg" width="300" alt="_287_Chart_StressLab — Dense data stress lab"><br><sub><b>_287_Chart_StressLab</b> · Dense data stress lab</sub></p>
<p><img src="demo/Delphi/Chart_Demo/_288_Chart_AnalyticsLab/screenshot.jpg" width="300" alt="_288_Chart_AnalyticsLab — Analytics workbench"><br><sub><b>_288_Chart_AnalyticsLab</b> · Analytics workbench</sub></p>
<p><img src="demo/Delphi/Chart_Demo/_289_Chart_Solid3D/screenshot.jpg" width="300" alt="_289_Chart_Solid3D — Solid 3D gallery"><br><sub><b>_289_Chart_Solid3D</b> · Solid 3D gallery</sub></p>
<p><img src="demo/Delphi/Chart_Demo/_290_Chart_Depth3D/screenshot.jpg" width="300" alt="_290_Chart_Depth3D — Depth 3D gallery"><br><sub><b>_290_Chart_Depth3D</b> · Depth 3D gallery</sub></p>
<p><img src="demo/Delphi/Chart_Demo/_291_Chart_Effects2D/screenshot.jpg" width="300" alt="_291_Chart_Effects2D — 2D effect gallery"><br><sub><b>_291_Chart_Effects2D</b> · 2D effect gallery</sub></p>
<p><img src="demo/Delphi/Chart_Demo/_292_Chart_Effects3D/screenshot.jpg" width="300" alt="_292_Chart_Effects3D — 3D effect gallery"><br><sub><b>_292_Chart_Effects3D</b> · 3D effect gallery</sub></p>
<p><img src="demo/Delphi/Chart_Demo/_293_Chart_Effects2D_More/screenshot.jpg" width="300" alt="_293_Chart_Effects2D_More — 2D effect gallery II"><br><sub><b>_293_Chart_Effects2D_More</b> · 2D effect gallery II</sub></p>
<p><img src="demo/Delphi/Chart_Demo/_294_Chart_Effects2D_Flow/screenshot.jpg" width="300" alt="_294_Chart_Effects2D_Flow — 2D effect gallery III"><br><sub><b>_294_Chart_Effects2D_Flow</b> · 2D effect gallery III</sub></p>
<p><img src="demo/Delphi/Chart_Demo/_295_Chart_Effects3D_More/screenshot.jpg" width="300" alt="_295_Chart_Effects3D_More — 3D effect gallery II"><br><sub><b>_295_Chart_Effects3D_More</b> · 3D effect gallery II</sub></p>
<p><img src="demo/Delphi/Chart_Demo/_296_ScriptChart_Overview/screenshot.jpg" width="300" alt="_296_ScriptChart_Overview — ScriptChart overview"><br><sub><b>_296_ScriptChart_Overview</b> · ScriptChart overview</sub></p>

### Delphi · Learn_Demo（39 台）

<p><img src="demo/Delphi/Learn_Demo/_178_Learn_PageRank/screenshot.jpg" width="300" alt="_178_Learn_PageRank — Learn.PageRank"><br><sub><b>_178_Learn_PageRank</b> · Learn.PageRank</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_179_Learn_AnomalyDetection/screenshot.jpg" width="300" alt="_179_Learn_AnomalyDetection — Learn.AnomalyDetection"><br><sub><b>_179_Learn_AnomalyDetection</b> · Learn.AnomalyDetection</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_180_Learn_AudioFingerprint/screenshot.jpg" width="300" alt="_180_Learn_AudioFingerprint — Learn.AudioFingerprint"><br><sub><b>_180_Learn_AudioFingerprint</b> · Learn.AudioFingerprint</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_181_Learn_ChurnScoring/screenshot.jpg" width="300" alt="_181_Learn_ChurnScoring — Learn.ChurnScoring"><br><sub><b>_181_Learn_ChurnScoring</b> · Learn.ChurnScoring</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_182_Learn_CreditScoring/screenshot.jpg" width="300" alt="_182_Learn_CreditScoring — Learn.CreditScoring"><br><sub><b>_182_Learn_CreditScoring</b> · Learn.CreditScoring</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_183_Learn_DemandForecast/screenshot.jpg" width="300" alt="_183_Learn_DemandForecast — Learn.DemandForecast"><br><sub><b>_183_Learn_DemandForecast</b> · Learn.DemandForecast</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_184_Learn_DocumentClustering/screenshot.jpg" width="300" alt="_184_Learn_DocumentClustering — Learn.DocumentClustering"><br><sub><b>_184_Learn_DocumentClustering</b> · Learn.DocumentClustering</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_185_Learn_FormulaLab/screenshot.jpg" width="300" alt="_185_Learn_FormulaLab — Learn.FormulaLab"><br><sub><b>_185_Learn_FormulaLab</b> · Learn.FormulaLab</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_186_Learn_FraudScoring/screenshot.jpg" width="300" alt="_186_Learn_FraudScoring — Learn.FraudScoring"><br><sub><b>_186_Learn_FraudScoring</b> · Learn.FraudScoring</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_187_Learn_GameDecisionTree/screenshot.jpg" width="300" alt="_187_Learn_GameDecisionTree — Learn.GameDecisionTree"><br><sub><b>_187_Learn_GameDecisionTree</b> · Learn.GameDecisionTree</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_188_Learn_GeoHotspotDBSCAN/screenshot.jpg" width="300" alt="_188_Learn_GeoHotspotDBSCAN — Learn.GeoHotspotDBSCAN"><br><sub><b>_188_Learn_GeoHotspotDBSCAN</b> · Learn.GeoHotspotDBSCAN</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_189_Learn_ImageRetrieval/screenshot.jpg" width="300" alt="_189_Learn_ImageRetrieval — Learn.ImageRetrieval"><br><sub><b>_189_Learn_ImageRetrieval</b> · Learn.ImageRetrieval</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_190_Learn_LogisticsKDTree/screenshot.jpg" width="300" alt="_190_Learn_LogisticsKDTree — Learn.LogisticsKDTree"><br><sub><b>_190_Learn_LogisticsKDTree</b> · Learn.LogisticsKDTree</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_191_Learn_MarketBasket/screenshot.jpg" width="300" alt="_191_Learn_MarketBasket — Learn.MarketBasket"><br><sub><b>_191_Learn_MarketBasket</b> · Learn.MarketBasket</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_192_Learn_PortfolioVaR/screenshot.jpg" width="300" alt="_192_Learn_PortfolioVaR — Learn.PortfolioVaR"><br><sub><b>_192_Learn_PortfolioVaR</b> · Learn.PortfolioVaR</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_193_Learn_PredictiveMaintenance/screenshot.jpg" width="300" alt="_193_Learn_PredictiveMaintenance — Learn.PredictiveMaintenance"><br><sub><b>_193_Learn_PredictiveMaintenance</b> · Learn.PredictiveMaintenance</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_194_Learn_PricingElasticity/screenshot.jpg" width="300" alt="_194_Learn_PricingElasticity — Learn.PricingElasticity"><br><sub><b>_194_Learn_PricingElasticity</b> · Learn.PricingElasticity</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_195_Learn_ProcessCapability/screenshot.jpg" width="300" alt="_195_Learn_ProcessCapability — Learn.ProcessCapability"><br><sub><b>_195_Learn_ProcessCapability</b> · Learn.ProcessCapability</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_196_Learn_QualityInspection/screenshot.jpg" width="300" alt="_196_Learn_QualityInspection — Learn.QualityInspection"><br><sub><b>_196_Learn_QualityInspection</b> · Learn.QualityInspection</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_197_Learn_Recommend/screenshot.jpg" width="300" alt="_197_Learn_Recommend — Learn.Recommend"><br><sub><b>_197_Learn_Recommend</b> · Learn.Recommend</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_198_Learn_RecommendMovies/screenshot.jpg" width="300" alt="_198_Learn_RecommendMovies — Learn.RecommendMovies"><br><sub><b>_198_Learn_RecommendMovies</b> · Learn.RecommendMovies</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_199_Learn_RecommendNews/screenshot.jpg" width="300" alt="_199_Learn_RecommendNews — Learn.RecommendNews"><br><sub><b>_199_Learn_RecommendNews</b> · Learn.RecommendNews</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_200_Learn_RouteOptimizer/screenshot.jpg" width="300" alt="_200_Learn_RouteOptimizer — Learn.RouteOptimizer"><br><sub><b>_200_Learn_RouteOptimizer</b> · Learn.RouteOptimizer</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_201_Learn_SafetyStock/screenshot.jpg" width="300" alt="_201_Learn_SafetyStock — Learn.SafetyStock"><br><sub><b>_201_Learn_SafetyStock</b> · Learn.SafetyStock</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_202_Learn_SentimentClassifier/screenshot.jpg" width="300" alt="_202_Learn_SentimentClassifier — Learn.SentimentClassifier"><br><sub><b>_202_Learn_SentimentClassifier</b> · Learn.SentimentClassifier</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_203_Learn_SpamFilter/screenshot.jpg" width="300" alt="_203_Learn_SpamFilter — Learn.SpamFilter"><br><sub><b>_203_Learn_SpamFilter</b> · Learn.SpamFilter</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_204_Learn_SurvivalChurn/screenshot.jpg" width="300" alt="_204_Learn_SurvivalChurn — Learn.SurvivalChurn"><br><sub><b>_204_Learn_SurvivalChurn</b> · Learn.SurvivalChurn</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_205_Learn_SVMKernelLab/screenshot.jpg" width="300" alt="_205_Learn_SVMKernelLab — Learn.SVMKernelLab"><br><sub><b>_205_Learn_SVMKernelLab</b> · Learn.SVMKernelLab</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_206_Learn_LDAClassifier/screenshot.jpg" width="300" alt="_206_Learn_LDAClassifier — Learn.LDAClassifier"><br><sub><b>_206_Learn_LDAClassifier</b> · Learn.LDAClassifier</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_207_Learn_FFTSpectrum/screenshot.jpg" width="300" alt="_207_Learn_FFTSpectrum — Learn.FFTSpectrum"><br><sub><b>_207_Learn_FFTSpectrum</b> · Learn.FFTSpectrum</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_208_Learn_StatsTestLab/screenshot.jpg" width="300" alt="_208_Learn_StatsTestLab — Learn.StatsTestLab"><br><sub><b>_208_Learn_StatsTestLab</b> · Learn.StatsTestLab</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_209_Learn_DistortionCalibration/screenshot.jpg" width="300" alt="_209_Learn_DistortionCalibration — Learn.DistortionCalibration"><br><sub><b>_209_Learn_DistortionCalibration</b> · Learn.DistortionCalibration</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_210_Learn_PCAImageCompression/screenshot.jpg" width="300" alt="_210_Learn_PCAImageCompression — Learn.PCAImageCompression"><br><sub><b>_210_Learn_PCAImageCompression</b> · Learn.PCAImageCompression</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_211_Learn_SpectralClustering/screenshot.jpg" width="300" alt="_211_Learn_SpectralClustering — Learn.SpectralClustering"><br><sub><b>_211_Learn_SpectralClustering</b> · Learn.SpectralClustering</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_212_Learn_OptimizationPath/screenshot.jpg" width="300" alt="_212_Learn_OptimizationPath — Learn.OptimizationPath"><br><sub><b>_212_Learn_OptimizationPath</b> · Learn.OptimizationPath</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_213_Learn_HOGFeatureLab/screenshot.jpg" width="300" alt="_213_Learn_HOGFeatureLab — Learn.HOGFeatureLab"><br><sub><b>_213_Learn_HOGFeatureLab</b> · Learn.HOGFeatureLab</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_214_Learn_DistributionFit/screenshot.jpg" width="300" alt="_214_Learn_DistributionFit — Learn.DistributionFit"><br><sub><b>_214_Learn_DistributionFit</b> · Learn.DistributionFit</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_215_Learn_ChiSquareIndependence/screenshot.jpg" width="300" alt="_215_Learn_ChiSquareIndependence — Learn.ChiSquareIndependence"><br><sub><b>_215_Learn_ChiSquareIndependence</b> · Learn.ChiSquareIndependence</sub></p>
<p><img src="demo/Delphi/Learn_Demo/_216_Learn_LatentSemanticAnalysis/screenshot.jpg" width="300" alt="_216_Learn_LatentSemanticAnalysis — Learn.LatentSemanticAnalysis"><br><sub><b>_216_Learn_LatentSemanticAnalysis</b> · Learn.LatentSemanticAnalysis</sub></p>

### Delphi · Industry_Demo（187 台）

<p><img src="demo/Delphi/Industry_Demo/_297_Industry_SpcControl/screenshot.jpg" width="300" alt="_297_Industry_SpcControl — industry SPC control room"><br><sub><b>_297_Industry_SpcControl</b> · industry SPC control room</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_298_Industry_VisionGauge/screenshot.jpg" width="300" alt="_298_Industry_VisionGauge — machine-vision gauge"><br><sub><b>_298_Industry_VisionGauge</b> · machine-vision gauge</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_299_Industry_CreditScorecard/screenshot.jpg" width="300" alt="_299_Industry_CreditScorecard — Credit scorecard: binning, WOE, logistic fit, score scale, PSI"><br><sub><b>_299_Industry_CreditScorecard</b> · Credit scorecard: binning, WOE, logistic fit, score scale, PSI</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_300_Industry_RetailOps/screenshot.jpg" width="300" alt="_300_Industry_RetailOps — Retail operations: assortment control, intermittent demand, pricing, basket affinity"><br><sub><b>_300_Industry_RetailOps</b> · Retail operations: assortment control, intermittent demand, pricing, basket affinity</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_301_Commerce_GrowthDesk/screenshot.jpg" width="300" alt="_301_Commerce_GrowthDesk — Commerce growth desk"><br><sub><b>_301_Commerce_GrowthDesk</b> · Commerce growth desk</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_302_Finance_PerformanceDesk/screenshot.jpg" width="300" alt="_302_Finance_PerformanceDesk — Performance and attribution desk"><br><sub><b>_302_Finance_PerformanceDesk</b> · Performance and attribution desk</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_303_Ops_OEEPlant/screenshot.jpg" width="300" alt="_303_Ops_OEEPlant — OEE and plant economics desk"><br><sub><b>_303_Ops_OEEPlant</b> · OEE and plant economics desk</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_304_Project_EVMControl/screenshot.jpg" width="300" alt="_304_Project_EVMControl — earned value and critical path control desk"><br><sub><b>_304_Project_EVMControl</b> · earned value and critical path control desk</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_305_Insurance_Reserve/screenshot.jpg" width="300" alt="_305_Insurance_Reserve — non life reserving desk"><br><sub><b>_305_Insurance_Reserve</b> · non life reserving desk</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_306_SaaS_Subscription/screenshot.jpg" width="300" alt="_306_SaaS_Subscription — recurring revenue desk"><br><sub><b>_306_SaaS_Subscription</b> · recurring revenue desk</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_307_Logistics_Picking/screenshot.jpg" width="300" alt="_307_Logistics_Picking — Logistics picking desk"><br><sub><b>_307_Logistics_Picking</b> · Logistics picking desk</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_308_Support_Triage/screenshot.jpg" width="300" alt="_308_Support_Triage — support ticket triage desk"><br><sub><b>_308_Support_Triage</b> · support ticket triage desk</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_309_Maintenance_Strategy/screenshot.jpg" width="300" alt="_309_Maintenance_Strategy — maintenance strategy desk"><br><sub><b>_309_Maintenance_Strategy</b> · maintenance strategy desk</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_310_Vision_Inspect/screenshot.jpg" width="300" alt="_310_Vision_Inspect — visual inspection desk"><br><sub><b>_310_Vision_Inspect</b> · visual inspection desk</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_311_Inventory_Replenish/screenshot.jpg" width="300" alt="_311_Inventory_Replenish — inventory replenishment desk"><br><sub><b>_311_Inventory_Replenish</b> · inventory replenishment desk</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_312_Peak_Shaving/screenshot.jpg" width="300" alt="_312_Peak_Shaving — peak shaving desk, arithmetic only"><br><sub><b>_312_Peak_Shaving</b> · peak shaving desk, arithmetic only</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_313_Pricing_Desk/screenshot.jpg" width="300" alt="_313_Pricing_Desk — pricing desk, arithmetic only"><br><sub><b>_313_Pricing_Desk</b> · pricing desk, arithmetic only</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_314_Changeover_Desk/screenshot.jpg" width="300" alt="_314_Changeover_Desk — changeover desk, arithmetic only"><br><sub><b>_314_Changeover_Desk</b> · changeover desk, arithmetic only</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_315_Plant_Cash/screenshot.jpg" width="300" alt="_315_Plant_Cash — the plant&#x27;s cash desk, arithmetic only"><br><sub><b>_315_Plant_Cash</b> · the plant&#x27;s cash desk, arithmetic only</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_316_Promise_Desk/screenshot.jpg" width="300" alt="_316_Promise_Desk — what a delivery promise costs"><br><sub><b>_316_Promise_Desk</b> · what a delivery promise costs</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_317_Order_Book/screenshot.jpg" width="300" alt="_317_Order_Book — the order book and what it settles into"><br><sub><b>_317_Order_Book</b> · the order book and what it settles into</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_318_Patch_Board/screenshot.jpg" width="300" alt="_318_Patch_Board — twenty-four patches, three ways to judge them, one account"><br><sub><b>_318_Patch_Board</b> · twenty-four patches, three ways to judge them, one account</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_319_Gradation_Tray/screenshot.jpg" width="300" alt="_319_Gradation_Tray — three trays of aggregate, one camera, one gradation curve"><br><sub><b>_319_Gradation_Tray</b> · three trays of aggregate, one camera, one gradation curve</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_320_Rebar_Count/screenshot.jpg" width="300" alt="_320_Rebar_Count — counting the bars in a pile section (VCL)"><br><sub><b>_320_Rebar_Count</b> · counting the bars in a pile section (VCL)</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_321_Fabric_Grade/screenshot.jpg" width="300" alt="_321_Fabric_Grade — grading a roll of cloth (VCL)"><br><sub><b>_321_Fabric_Grade</b> · grading a roll of cloth (VCL)</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_322_Crack_Grade/screenshot.jpg" width="300" alt="_322_Crack_Grade — measuring a crack (VCL)"><br><sub><b>_322_Crack_Grade</b> · measuring a crack (VCL)</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_323_Rebar_Photo/screenshot.jpg" width="300" alt="_323_Rebar_Photo — how rusty is the steel (VCL)"><br><sub><b>_323_Rebar_Photo</b> · how rusty is the steel (VCL)</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_324_Fabric_Holes/screenshot.jpg" width="300" alt="_324_Fabric_Holes — holes in a knitted panel (VCL)"><br><sub><b>_324_Fabric_Holes</b> · holes in a knitted panel (VCL)</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_325_Crack_Shape/screenshot.jpg" width="300" alt="_325_Crack_Shape — the shape of a crack tells you why it opened (VCL)"><br><sub><b>_325_Crack_Shape</b> · the shape of a crack tells you why it opened (VCL)</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_326_Defect_Class/screenshot.jpg" width="300" alt="_326_Defect_Class — six kinds of fabric fault, sorted by shape not by colour (VCL)"><br><sub><b>_326_Defect_Class</b> · six kinds of fabric fault, sorted by shape not by colour (VCL)</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_327_Corrugated/screenshot.jpg" width="300" alt="_327_Corrugated — how flat a corrugated flute has got (VCL)"><br><sub><b>_327_Corrugated</b> · how flat a corrugated flute has got (VCL)</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_328_Rice/screenshot.jpg" width="300" alt="_328_Rice — Rice"><br><sub><b>_328_Rice</b> · Rice</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_329_Honeycomb/screenshot.jpg" width="300" alt="_329_Honeycomb — Honeycomb"><br><sub><b>_329_Honeycomb</b> · Honeycomb</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_330_Abrasive/screenshot.jpg" width="300" alt="_330_Abrasive — Abrasive"><br><sub><b>_330_Abrasive</b> · Abrasive</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_331_Mesh/screenshot.jpg" width="300" alt="_331_Mesh — Mesh"><br><sub><b>_331_Mesh</b> · Mesh</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_332_PartPick/screenshot.jpg" width="300" alt="_332_PartPick — part selection from one sentence"><br><sub><b>_332_PartPick</b> · part selection from one sentence</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_333_Chart_Board/screenshot.jpg" width="300" alt="_333_Chart_Board — the chart board, rebuilt small"><br><sub><b>_333_Chart_Board</b> · the chart board, rebuilt small</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_333_TalentFit/screenshot.jpg" width="300" alt="_333_TalentFit — hiring shortlist from one sentence"><br><sub><b>_333_TalentFit</b> · hiring shortlist from one sentence</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_334_CustomsDoc/screenshot.jpg" width="300" alt="_334_CustomsDoc — four trade documents, one consistency board"><br><sub><b>_334_CustomsDoc</b> · four trade documents, one consistency board</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_335_FreshWaste/screenshot.jpg" width="300" alt="_335_FreshWaste — where the shrinkage comes from, and which line to cut first"><br><sub><b>_335_FreshWaste</b> · where the shrinkage comes from, and which line to cut first</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_336_MenuEng/screenshot.jpg" width="300" alt="_336_MenuEng — menu engineering on twelve dishes (own implementation, no shared UI unit)"><br><sub><b>_336_MenuEng</b> · menu engineering on twelve dishes (own implementation, no shared UI unit)</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_337_DispatchSeq/screenshot.jpg" width="300" alt="_337_DispatchSeq — dispatch sequence: same eight drops, same van, same clock, only the order changes"><br><sub><b>_337_DispatchSeq</b> · dispatch sequence: same eight drops, same van, same clock, only the order changes</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_338_LabTrend/screenshot.jpg" width="300" alt="_338_LabTrend — a lab series and the band that hides it"><br><sub><b>_338_LabTrend</b> · a lab series and the band that hides it</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_339_LoadDev/screenshot.jpg" width="300" alt="_339_LoadDev — seven days of load forecast, five causes each, and a net number that hides the size of the problem"><br><sub><b>_339_LoadDev</b> · seven days of load forecast, five causes each, and a net number that hides the size of the problem</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_340_ColdChain/screenshot.jpg" width="300" alt="_340_ColdChain — a week of freezer temperature, read as a grid instead of a weekly mean"><br><sub><b>_340_ColdChain</b> · a week of freezer temperature, read as a grid instead of a weekly mean</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_341_QueueStaff/screenshot.jpg" width="300" alt="_341_QueueStaff — call centre staffing: one afternoon hour decides the whole roster"><br><sub><b>_341_QueueStaff</b> · call centre staffing: one afternoon hour decides the whole roster</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_342_DowntimePareto/screenshot.jpg" width="300" alt="_342_DowntimePareto — a month of stoppages as a Pareto, read sideways"><br><sub><b>_342_DowntimePareto</b> · a month of stoppages as a Pareto, read sideways</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_343_CutNest/screenshot.jpg" width="300" alt="_343_CutNest — garment lay nesting"><br><sub><b>_343_CutNest</b> · garment lay nesting</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_344_PumpDuty/screenshot.jpg" width="300" alt="_344_PumpDuty — pump duty point against a fouling system"><br><sub><b>_344_PumpDuty</b> · pump duty point against a fouling system</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_345_Yield/screenshot.jpg" width="300" alt="_345_Yield — the yield cascade"><br><sub><b>_345_Yield</b> · the yield cascade</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_346_Pill/screenshot.jpg" width="300" alt="_346_Pill — counting tablets that touch"><br><sub><b>_346_Pill</b> · counting tablets that touch</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_347_Apple/screenshot.jpg" width="300" alt="_347_Apple — apples on a white belt, graded by colour and by area"><br><sub><b>_347_Apple</b> · apples on a white belt, graded by colour and by area</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_348_Doc/screenshot.jpg" width="300" alt="_348_Doc — a sheet that went down crooked, and the row projection that straightens it"><br><sub><b>_348_Doc</b> · a sheet that went down crooked, and the row projection that straightens it</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_349_Honey/screenshot.jpg" width="300" alt="_349_Honey — a honeycomb paper core, measured on a real photograph"><br><sub><b>_349_Honey</b> · a honeycomb paper core, measured on a real photograph</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_350_Rope/screenshot.jpg" width="300" alt="_350_Rope — the lay angle of a steel wire rope, measured off a photograph"><br><sub><b>_350_Rope</b> · the lay angle of a steel wire rope, measured off a photograph</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_351_Tile/screenshot.jpg" width="300" alt="_351_Tile — a tiled wall: how much of it is joint, and how strong the perspective is"><br><sub><b>_351_Tile</b> · a tiled wall: how much of it is joint, and how strong the perspective is</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_352_Steel/screenshot.jpg" width="300" alt="_352_Steel — one pain point, three routes"><br><sub><b>_352_Steel</b> · one pain point, three routes</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_353_Mesh/screenshot.jpg" width="300" alt="_353_Mesh — one pain point, three routes, in one window"><br><sub><b>_353_Mesh</b> · one pain point, three routes, in one window</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_354_Crack/screenshot.jpg" width="300" alt="_354_Crack — one pain point, three routes, in one window"><br><sub><b>_354_Crack</b> · one pain point, three routes, in one window</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_356_Halftone/screenshot.jpg" width="300" alt="_356_Halftone — dot gain on press, five routes, one strip"><br><sub><b>_356_Halftone</b> · dot gain on press, five routes, one strip</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_357_Flash/screenshot.jpg" width="300" alt="_357_Flash — flash width on a moulded part, five routes, six zones"><br><sub><b>_357_Flash</b> · flash width on a moulded part, five routes, six zones</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_358_Coating/screenshot.jpg" width="300" alt="_358_Coating — coating weight across the web of a lithium electrode, five routes"><br><sub><b>_358_Coating</b> · coating weight across the web of a lithium electrode, five routes</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_359_Recsys/screenshot.jpg" width="300" alt="_359_Recsys — a recommendation ranker for a content feed, five routes"><br><sub><b>_359_Recsys</b> · a recommendation ranker for a content feed, five routes</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_360_Wind/screenshot.jpg" width="300" alt="_360_Wind — the power curve of a wind turbine, five routes"><br><sub><b>_360_Wind</b> · the power curve of a wind turbine, five routes</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_361_Dga/screenshot.jpg" width="300" alt="_361_Dga — dissolved gas analysis, five routes, one known truth"><br><sub><b>_361_Dga</b> · dissolved gas analysis, five routes, one known truth</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_362_Wwt/screenshot.jpg" width="300" alt="_362_Wwt — ammonia nitrogen at a wastewater plant, five routes, four hours ahead"><br><sub><b>_362_Wwt</b> · ammonia nitrogen at a wastewater plant, five routes, four hours ahead</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_363_Pue/screenshot.jpg" width="300" alt="_363_Pue — the chilled water setpoint at a data centre, five policies, one year"><br><sub><b>_363_Pue</b> · the chilled water setpoint at a data centre, five policies, one year</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_364_Dye/screenshot.jpg" width="300" alt="_364_Dye — the dyehouse recipe, five ways to find one, one colourimeter"><br><sub><b>_364_Dye</b> · the dyehouse recipe, five ways to find one, one colourimeter</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_365_Dma/screenshot.jpg" width="300" alt="_365_Dma — thirty district metered areas, ninety nights, five ways to decide whether somebody should go out and dig"><br><sub><b>_365_Dma</b> · thirty district metered areas, ninety nights, five ways to decide whether somebody should go out and dig</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_366_Coat/screenshot.jpg" width="300" alt="_366_Coat — a coating line for lithium electrode foil: 1200 metres, 30 lanes, one beta gauge set sixty metres downstream of the die, and a question that costs three thousand yuan to answer by stopping"><br><sub><b>_366_Coat</b> · a coating line for lithium electrode foil: 1200 metres, 30 lanes, one beta gauge set sixty metres downstream of the die, and a question that costs three thousand yuan to answer by stopping</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_367_Cold/screenshot.jpg" width="300" alt="_367_Cold — eight medicine cabinets, ninety days, one temperature every half hour, and the only question a pharmacist actually asks: can this batch go out?"><br><sub><b>_367_Cold</b> · eight medicine cabinets, ninety days, one temperature every half hour, and the only question a pharmacist actually asks: can this batch go out?</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_368_Ticket/screenshot.jpg" width="300" alt="_368_Ticket — six hundred service desk notes, four kinds of failure, and money"><br><sub><b>_368_Ticket</b> · six hundred service desk notes, four kinds of failure, and money</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_369_Shelf/screenshot.jpg" width="300" alt="_369_Shelf — forty facings on four shelves, thirty days, one camera frame a minute"><br><sub><b>_369_Shelf</b> · forty facings on four shelves, thirty days, one camera frame a minute</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_370_RealShelf/screenshot.jpg" width="300" alt="_370_RealShelf — reading a shelf from photographs"><br><sub><b>_370_RealShelf</b> · reading a shelf from photographs</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_371_Parking/screenshot.jpg" width="300" alt="_371_Parking — one parking deck, 120 spaces, thirty days, five ways to sell them"><br><sub><b>_371_Parking</b> · one parking deck, 120 spaces, thirty days, five ways to sell them</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_372_Rebar/screenshot.jpg" width="300" alt="_372_Rebar — a rebar shop gets 200 cut lists, all from 12 m stock bars"><br><sub><b>_372_Rebar</b> · a rebar shop gets 200 cut lists, all from 12 m stock bars</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_373_Crop/screenshot.jpg" width="300" alt="_373_Crop — 240 plots of wheat, one season of thirty days, five ways to decide when to water and when to top-dress"><br><sub><b>_373_Crop</b> · 240 plots of wheat, one season of thirty days, five ways to decide when to water and when to top-dress</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_374_Container/screenshot.jpg" width="300" alt="_374_Container — the arithmetic"><br><sub><b>_374_Container</b> · the arithmetic</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_375_Pothole/screenshot.jpg" width="300" alt="_375_Pothole — the arithmetic"><br><sub><b>_375_Pothole</b> · the arithmetic</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_376_Net/screenshot.jpg" width="300" alt="_376_Net — the arithmetic"><br><sub><b>_376_Net</b> · the arithmetic</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_377_Mold/screenshot.jpg" width="300" alt="_377_Mold — the window"><br><sub><b>_377_Mold</b> · the window</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_379_Bare/screenshot.jpg" width="300" alt="_379_Bare — inspection console"><br><sub><b>_379_Bare</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_380_Peel/screenshot.jpg" width="300" alt="_380_Peel — inspection console"><br><sub><b>_380_Peel</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_381_Cure/screenshot.jpg" width="300" alt="_381_Cure — inspection console"><br><sub><b>_381_Cure</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_382_Weed/screenshot.jpg" width="300" alt="_382_Weed — inspection console"><br><sub><b>_382_Weed</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_383_Mud/screenshot.jpg" width="300" alt="_383_Mud — inspection console"><br><sub><b>_383_Mud</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_384_Honey/screenshot.jpg" width="300" alt="_384_Honey — inspection console"><br><sub><b>_384_Honey</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_385_Pond/screenshot.jpg" width="300" alt="_385_Pond — inspection console"><br><sub><b>_385_Pond</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_386_Oil/screenshot.jpg" width="300" alt="_386_Oil — inspection console"><br><sub><b>_386_Oil</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_387_Streak/screenshot.jpg" width="300" alt="_387_Streak — inspection console"><br><sub><b>_387_Streak</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_388_Board/screenshot.jpg" width="300" alt="_388_Board — inspection console"><br><sub><b>_388_Board</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_389_Rug/screenshot.jpg" width="300" alt="_389_Rug — inspection console"><br><sub><b>_389_Rug</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_390_Kitchen/screenshot.jpg" width="300" alt="_390_Kitchen — inspection console"><br><sub><b>_390_Kitchen</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_391_Doodle/screenshot.jpg" width="300" alt="_391_Doodle — inspection console"><br><sub><b>_391_Doodle</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_392_White/screenshot.jpg" width="300" alt="_392_White — inspection console"><br><sub><b>_392_White</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_393_LlmPlan/screenshot.jpg" width="300" alt="_393_LlmPlan — Llm Plan"><br><sub><b>_393_LlmPlan</b> · Llm Plan</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_393_Lumber/screenshot.jpg" width="300" alt="_393_Lumber — inspection console"><br><sub><b>_393_Lumber</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_393_new_llmplan/screenshot.jpg" width="300" alt="_393_new_llmplan — 393 new llmplan - rebuilt from the surviving V"><br><sub><b>_393_new_llmplan</b> · 393 new llmplan - rebuilt from the surviving V</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_394_Algae/screenshot.jpg" width="300" alt="_394_Algae — inspection console"><br><sub><b>_394_Algae</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_395_Leaf/screenshot.jpg" width="300" alt="_395_Leaf — inspection console"><br><sub><b>_395_Leaf</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_396_MudCoat/screenshot.jpg" width="300" alt="_396_MudCoat — Mud Coat"><br><sub><b>_396_MudCoat</b> · Mud Coat</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_397_Cloth/screenshot.jpg" width="300" alt="_397_Cloth — inspection console"><br><sub><b>_397_Cloth</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_398_Turf/screenshot.jpg" width="300" alt="_398_Turf — inspection console"><br><sub><b>_398_Turf</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_399_Litter/screenshot.jpg" width="300" alt="_399_Litter — inspection console"><br><sub><b>_399_Litter</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_400_Ceil/screenshot.jpg" width="300" alt="_400_Ceil — inspection console"><br><sub><b>_400_Ceil</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_401_Snow/screenshot.jpg" width="300" alt="_401_Snow — inspection console"><br><sub><b>_401_Snow</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_402_Foxing/screenshot.jpg" width="300" alt="_402_Foxing — inspection console"><br><sub><b>_402_Foxing</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_403_StockGuard/screenshot.jpg" width="300" alt="_403_StockGuard — how many spare parts to keep"><br><sub><b>_403_StockGuard</b> · how many spare parts to keep</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_404_ShiftPlan/screenshot.jpg" width="300" alt="_404_ShiftPlan — how many people each shift needs"><br><sub><b>_404_ShiftPlan</b> · how many people each shift needs</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_405_ProcureTco/screenshot.jpg" width="300" alt="_405_ProcureTco — same part, three quotes, where the money goes"><br><sub><b>_405_ProcureTco</b> · same part, three quotes, where the money goes</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_406_ReturnLoss/screenshot.jpg" width="300" alt="_406_ReturnLoss — what returns cost in margin, and where it comes from"><br><sub><b>_406_ReturnLoss</b> · what returns cost in margin, and where it comes from</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_407_PickRoute/screenshot.jpg" width="300" alt="_407_PickRoute — what a pick walk really costs in metres and seconds"><br><sub><b>_407_PickRoute</b> · what a pick walk really costs in metres and seconds</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_408_EnergySplit/screenshot.jpg" width="300" alt="_408_EnergySplit — who really pays for the electricity in a shared building"><br><sub><b>_408_EnergySplit</b> · who really pays for the electricity in a shared building</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_409_ReceivableDun/screenshot.jpg" width="300" alt="_409_ReceivableDun — which overdue account to chase first"><br><sub><b>_409_ReceivableDun</b> · which overdue account to chase first</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_410_MoldChange/screenshot.jpg" width="300" alt="_410_MoldChange — one press, eight jobs, three ways to sequence them"><br><sub><b>_410_MoldChange</b> · one press, eight jobs, three ways to sequence them</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_411_TruckLoad/screenshot.jpg" width="300" alt="_411_TruckLoad — one 17.5 m trailer, eight lanes, and the bill that never adds up"><br><sub><b>_411_TruckLoad</b> · one 17.5 m trailer, eight lanes, and the bill that never adds up</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_412_AqlSample/screenshot.jpg" width="300" alt="_412_AqlSample — one same lot, cleared by normal inspection, rejected by tightened"><br><sub><b>_412_AqlSample</b> · one same lot, cleared by normal inspection, rejected by tightened</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_413_FreshReplenish/screenshot.jpg" width="300" alt="_413_FreshReplenish — the greens are not over-ordered, the shelf life is too short"><br><sub><b>_413_FreshReplenish</b> · the greens are not over-ordered, the shelf life is too short</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_414_SupplyChase/screenshot.jpg" width="300" alt="_414_SupplyChase — three days late is nothing, seventeen days late stops the line"><br><sub><b>_414_SupplyChase</b> · three days late is nothing, seventeen days late stops the line</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_415_PeakDemand/screenshot.jpg" width="300" alt="_415_PeakDemand — declared 2600 kW, pulled 3345 kW, the excess billed at double"><br><sub><b>_415_PeakDemand</b> · declared 2600 kW, pulled 3345 kW, the excess billed at double</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_416_SlotAssign/screenshot.jpg" width="300" alt="_416_SlotAssign — bolts and cable trays on the same aisle, four hundred metres a day"><br><sub><b>_416_SlotAssign</b> · bolts and cable trays on the same aisle, four hundred metres a day</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_417_PromoMix/screenshot.jpg" width="300" alt="_417_PromoMix — the loss is not in the volume, it is in the margin"><br><sub><b>_417_PromoMix</b> · the loss is not in the volume, it is in the margin</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_418_ClaimRoute/screenshot.jpg" width="300" alt="_418_ClaimRoute — the nearest scrape and the burning car that is about to blow its service window cannot both be attended first"><br><sub><b>_418_ClaimRoute</b> · the nearest scrape and the burning car that is about to blow its service window cannot both be attended first</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_419_NoShowSeat/screenshot.jpg" width="300" alt="_419_NoShowSeat — paediatrics loses a quarter of its book; a fully released schedule still leaves empty chairs"><br><sub><b>_419_NoShowSeat</b> · paediatrics loses a quarter of its book; a fully released schedule still leaves empty chairs</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_420_HotelYield/screenshot.jpg" width="300" alt="_420_HotelYield — king rooms oversold by five, accessible rooms sitting empty"><br><sub><b>_420_HotelYield</b> · king rooms oversold by five, accessible rooms sitting empty</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_421_FabricInspect/screenshot.jpg" width="300" alt="_421_FabricInspect — twenty-four swatches cut into 864 fields of view"><br><sub><b>_421_FabricInspect</b> · twenty-four swatches cut into 864 fields of view</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_422_SteelRust/screenshot.jpg" width="300" alt="_422_SteelRust — twenty-four swatches cut into 864 fields of view"><br><sub><b>_422_SteelRust</b> · twenty-four swatches cut into 864 fields of view</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_423_PlatePit/screenshot.jpg" width="300" alt="_423_PlatePit — twenty-four swatches cut into 864 fields of view"><br><sub><b>_423_PlatePit</b> · twenty-four swatches cut into 864 fields of view</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_424_Ballast/screenshot.jpg" width="300" alt="_424_Ballast — 424 ballast inspection console"><br><sub><b>_424_Ballast</b> · 424 ballast inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_425_Tread/screenshot.jpg" width="300" alt="_425_Tread — inspection console"><br><sub><b>_425_Tread</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_426_Marking/screenshot.jpg" width="300" alt="_426_Marking — inspection console"><br><sub><b>_426_Marking</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_427_Blade/screenshot.jpg" width="300" alt="_427_Blade — inspection console"><br><sub><b>_427_Blade</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_428_Blade/screenshot.jpg" width="300" alt="_428_Blade — life console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_428_Blade</b> · life console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_428_Rubber/screenshot.jpg" width="300" alt="_428_Rubber — inspection console"><br><sub><b>_428_Rubber</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_429_GrainMold/screenshot.jpg" width="300" alt="_429_GrainMold — inspection console"><br><sub><b>_429_GrainMold</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_430_FinDust/screenshot.jpg" width="300" alt="_430_FinDust — inspection console"><br><sub><b>_430_FinDust</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_431_Efflor/screenshot.jpg" width="300" alt="_431_Efflor — inspection console"><br><sub><b>_431_Efflor</b> · inspection console</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_432_Fefo/screenshot.jpg" width="300" alt="_432_Fefo — life console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_432_Fefo</b> · life console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_433_WipPace/screenshot.jpg" width="300" alt="_433_WipPace — life console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_433_WipPace</b> · life console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_434_YardShuffle/screenshot.jpg" width="300" alt="_434_YardShuffle — life console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_434_YardShuffle</b> · life console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_435_SheetScratch/screenshot.jpg" width="300" alt="_435_SheetScratch — point console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_435_SheetScratch</b> · point console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_436_LeatherHide/screenshot.jpg" width="300" alt="_436_LeatherHide — point console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_436_LeatherHide</b> · point console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_437_WoodKnot/screenshot.jpg" width="300" alt="_437_WoodKnot — point console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_437_WoodKnot</b> · point console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_438_TileGlaze/screenshot.jpg" width="300" alt="_438_TileGlaze — point console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_438_TileGlaze</b> · point console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_439_MarbleSlab/screenshot.jpg" width="300" alt="_439_MarbleSlab — point console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_439_MarbleSlab</b> · point console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_440_DenimWeave/screenshot.jpg" width="300" alt="_440_DenimWeave — point console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_440_DenimWeave</b> · point console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_441_Concrete/screenshot.jpg" width="300" alt="_441_Concrete — point console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_441_Concrete</b> · point console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_442_BrushedSteel/screenshot.jpg" width="300" alt="_442_BrushedSteel — point console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_442_BrushedSteel</b> · point console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_443_SolarCell/screenshot.jpg" width="300" alt="_443_SolarCell — point console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_443_SolarCell</b> · point console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_444_WeldBead/screenshot.jpg" width="300" alt="_444_WeldBead — point console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_444_WeldBead</b> · point console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_445_TileGlaze/screenshot.jpg" width="300" alt="_445_TileGlaze — point console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_445_TileGlaze</b> · point console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_446_MarbleSlab/screenshot.jpg" width="300" alt="_446_MarbleSlab — point console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_446_MarbleSlab</b> · point console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_447_LeatherHide/screenshot.jpg" width="300" alt="_447_LeatherHide — point console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_447_LeatherHide</b> · point console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_448_WoodKnot/screenshot.jpg" width="300" alt="_448_WoodKnot — point console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_448_WoodKnot</b> · point console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_449_Tread/screenshot.jpg" width="300" alt="_449_Tread — point console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_449_Tread</b> · point console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_450_PaintOrange/screenshot.jpg" width="300" alt="_450_PaintOrange — point console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_450_PaintOrange</b> · point console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_451_Corrugated/screenshot.jpg" width="300" alt="_451_Corrugated — point console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_451_Corrugated</b> · point console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_452_BladeErosion/screenshot.jpg" width="300" alt="_452_BladeErosion — point console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_452_BladeErosion</b> · point console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_453_RunwayRubber/screenshot.jpg" width="300" alt="_453_RunwayRubber — point console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_453_RunwayRubber</b> · point console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_454_RugStain/screenshot.jpg" width="300" alt="_454_RugStain — point console: outer UI rebuilt on top of the surviving exe"><br><sub><b>_454_RugStain</b> · point console: outer UI rebuilt on top of the surviving exe</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_460_WeaveEnd/screenshot.jpg" width="300" alt="_460_WeaveEnd — the window. Layout in _460_WeaveForm.dfm; this unit paints the two cards"><br><sub><b>_460_WeaveEnd</b> · the window. Layout in _460_WeaveForm.dfm; this unit paints the two cards</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_461_RollMark/screenshot.jpg" width="300" alt="_461_RollMark — which guide roller printed the marks on the web"><br><sub><b>_461_RollMark</b> · which guide roller printed the marks on the web</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_462_GearContact/screenshot.jpg" width="300" alt="_462_GearContact — the window. Layout in _462_GearForm.dfm; this unit paints the two cards"><br><sub><b>_462_GearContact</b> · the window. Layout in _462_GearForm.dfm; this unit paints the two cards</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_463_FabricDefect/screenshot.jpg" width="300" alt="_463_FabricDefect — cloth surface defects: fifty trade names, eight physical quantities, one photograph, six pages"><br><sub><b>_463_FabricDefect</b> · cloth surface defects: fifty trade names, eight physical quantities, one photograph, six pages</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_464_LineRate/screenshot.jpg" width="300" alt="_464_LineRate — what a cloth inspection line costs per pixel, and what this machine can keep up with"><br><sub><b>_464_LineRate</b> · what a cloth inspection line costs per pixel, and what this machine can keep up with</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_465_Fast/screenshot.jpg" width="300" alt="_465_Fast — two tier fabric inspection: cheap full width discovery, then the 464 nine stage measurement only inside the boxes discovery hands over"><br><sub><b>_465_Fast</b> · two tier fabric inspection: cheap full width discovery, then the 464 nine stage measurement only inside the boxes discovery hands over</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_469_PrintRegister/screenshot.jpg" width="300" alt="_469_PrintRegister — four colour offset register"><br><sub><b>_469_PrintRegister</b> · four colour offset register</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_470_CableSag/screenshot.jpg" width="300" alt="_470_CableSag — overhead line sag and clearance"><br><sub><b>_470_CableSag</b> · overhead line sag and clearance</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_471_TorqueAudit/screenshot.jpg" width="300" alt="_471_TorqueAudit — one bolt, three criteria"><br><sub><b>_471_TorqueAudit</b> · one bolt, three criteria</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_472_Pinhole/screenshot.jpg" width="300" alt="_472_Pinhole — aluminium foil pinholes under back light"><br><sub><b>_472_Pinhole</b> · aluminium foil pinholes under back light</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_473_SolderAOI/screenshot.jpg" width="300" alt="_473_SolderAOI — SMT solder joint AOI: a board of 96 pads, eight planted defects, and the four measurements that separate a cold joint from a good one"><br><sub><b>_473_SolderAOI</b> · SMT solder joint AOI: a board of 96 pads, eight planted defects, and the four measurements that separate a cold joint from a good one</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_474_ToolWear/screenshot.jpg" width="300" alt="_474_ToolWear — flank wear of a turning insert, measured the way a tool-room does it"><br><sub><b>_474_ToolWear</b> · flank wear of a turning insert, measured the way a tool-room does it</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_475_SteelGrade/screenshot.jpg" width="300" alt="_475_SteelGrade — cold-rolled strip: a surface inspection that is a tree, not a threshold"><br><sub><b>_475_SteelGrade</b> · cold-rolled strip: a surface inspection that is a tree, not a threshold</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_476_VialInspect/screenshot.jpg" width="300" alt="_476_VialInspect — a vial light-inspection machine, drawn as the tree it really is"><br><sub><b>_476_VialInspect</b> · a vial light-inspection machine, drawn as the tree it really is</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_477_PthInspect/screenshot.jpg" width="300" alt="_477_PthInspect — plated through-hole (PTH) inspection, the way a fab actually argues about it: one board, six holes, four views of each hole, and the hard part is not the threshold, it is putting four views back onto the same hole"><br><sub><b>_477_PthInspect</b> · plated through-hole (PTH) inspection, the way a fab actually argues about it: one board, six holes, four views of each hole, and the hard part is not the threshold, it is putting four views back onto the same hole</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_478_XrayCast/screenshot.jpg" width="300" alt="_478_XrayCast — radiographic inspection of a casting, the way a foundry actually argues about it: one film, a wall that is three different thicknesses, and a defect that is invisible not because the algorithm is bad but because the contrast is below the noise of the film"><br><sub><b>_478_XrayCast</b> · radiographic inspection of a casting, the way a foundry actually argues about it: one film, a wall that is three different thicknesses, and a defect that is invisible not because the algorithm is bad but because the contrast is below the noise of the film</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_479_ScratchDig/screenshot.jpg" width="300" alt="_479_ScratchDig — a coated optic under two dark-field lamps, graded the way the spec sheet actually grades it: a scratch number and a dig number, two different limits for the clear aperture and for the rim, and a total length budget per zone"><br><sub><b>_479_ScratchDig</b> · a coated optic under two dark-field lamps, graded the way the spec sheet actually grades it: a scratch number and a dig number, two different limits for the clear aperture and for the rim, and a total length budget per zone</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_480_CoatShift/screenshot.jpg" width="300" alt="_480_CoatShift — the same lens photographed twice, before and after coating, and the question is not &quot;what grade is it&quot; but &quot;is it still the same part&quot;"><br><sub><b>_480_CoatShift</b> · the same lens photographed twice, before and after coating, and the question is not &quot;what grade is it&quot; but &quot;is it still the same part&quot;</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_481_BatchDrift/screenshot.jpg" width="300" alt="_481_BatchDrift — a lot, not a part"><br><sub><b>_481_BatchDrift</b> · a lot, not a part</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_482_StationAgree/screenshot.jpg" width="300" alt="_482_StationAgree — two stations, one lot, and the question nobody asks out loud"><br><sub><b>_482_StationAgree</b> · two stations, one lot, and the question nobody asks out loud</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_483_ArchivePick/screenshot.jpg" width="300" alt="_483_ArchivePick — one part, three numbers, and a record that kept one of them"><br><sub><b>_483_ArchivePick</b> · one part, three numbers, and a record that kept one of them</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_484_NullPass/screenshot.jpg" width="300" alt="_484_NullPass — five parts were never measured, and the record says they passed"><br><sub><b>_484_NullPass</b> · five parts were never measured, and the record says they passed</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_485_Tamper/screenshot.jpg" width="300" alt="_485_Tamper — the operator adjusts on every piece, and the process gets worse"><br><sub><b>_485_Tamper</b> · the operator adjusts on every piece, and the process gets worse</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_486_Recheck/screenshot.jpg" width="300" alt="_486_Recheck — the part is checked, rejected, checked again, and shipped"><br><sub><b>_486_Recheck</b> · the part is checked, rejected, checked again, and shipped</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_487_CpkGap/screenshot.jpg" width="300" alt="_487_CpkGap — the report says Cpk 1.67, the customer sends the parts back"><br><sub><b>_487_CpkGap</b> · the report says Cpk 1.67, the customer sends the parts back</sub></p>
<p><img src="demo/Delphi/Industry_Demo/_488_Window/screenshot.jpg" width="300" alt="_488_Window — the same 2400 pieces, two sampler forms, two capability numbers"><br><sub><b>_488_Window</b> · the same 2400 pieces, two sampler forms, two capa