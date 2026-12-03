# 古风游戏设计工坊 · Gufeng Design

**一套面向 AI 助手的古风游戏美术与章节制作 Skill，现在开放给大家使用、学习和改进。**

从《三国赵云传：纵横天下》的制作实践中整理而来，覆盖原创汉末三国风格的游戏 UI、人物、NPC、兵器、地图与章节设计。希望让更多人用 AI 把自己的古风游戏想法做出来。

![古风游戏标题画面](docs/images/1.png)

## AI 生成声明

本页展示的图片，以及演示视频中的游戏美术画面与素材，均由作者使用本 Skill 配合 AI 生成，再用于游戏界面与场景展示。截图与录屏展示的是这些成果在项目中的效果；Skill 本身是一套制作指令与参考规范，不是完整游戏源码，也不包含图像生成模型。

本仓库分享的是创作工作流与示例，不代表任何同名商业游戏的官方产品或授权。使用时请创作自己的角色造型、场景和版式。

## 视频演示

**[▶ 观看 / 下载完整 MP4 演示（约 95 秒）](https://github.com/vonwen/gufeng-design/releases/download/v1.0.0/gufeng-design-demo.mp4)**

[![点击查看演示视频](docs/images/7.png)](https://github.com/vonwen/gufeng-design/releases/download/v1.0.0/gufeng-design-demo.mp4)

视频保存在 [Release](https://github.com/vonwen/gufeng-design/releases/tag/v1.0.0) 中。点击上方图片或链接查看，README 图片本身不是视频播放器。

## 作品展示

以下均为使用本 Skill 配合 AI 制作的成果示例，图片可点击查看原尺寸。

### 山水世界地图

![九州风云图](docs/images/3.png)

### 关卡与路线设计

![关卡地图](docs/images/4.png)

### 战场与战斗界面

![战斗场景](docs/images/6.png)

### 背包与装备界面

![装备界面](docs/images/9.png)

更多图片见 [展示图片目录](docs/images)。

## 能做什么

| 方向 | 制作内容 |
| --- | --- |
| UI 与组件 | 商店、对话、装备、背包、任务、HUD，宣纸面板、按钮、透明角饰与九宫格切片 |
| 人物与 NPC | 原创人物立绘、探索精灵、不同朝向与职业变体 |
| 兵器与道具 | 武器、防具、药品、材料，以及独立特效层 |
| 地图与战场 | 探索地图、渡口、关隘、营寨、战棋底图与通行规划 |
| 章节设计 | 剧情承接、地图节点、敌我部署、奖励、对话与接入检查 |

核心方法是先确定一组共同的美术基准，再生成成套资产，最后检查透明边缘、角色一致性、UI 状态、地图通路及项目接入。默认画风采用墨线、矿物色、宣纸、朱漆、暗玉与旧金。

## 安装与使用

仓库名是 `gufeng-design`，Skill 内部名称是 **`three-kingdoms-game-studio`**，调用时使用后者。

### 在 Codex 中安装

```sh
git clone https://github.com/vonwen/gufeng-design.git ~/.codex/skills/three-kingdoms-game-studio
```

如果目标目录已存在，请先检查已有内容，避免覆盖。安装后在新会话中调用：

```text
用 $three-kingdoms-game-studio 生成汉末市集的商店和对话 UI，
再配套绘制 NPC、兵器与地图。
```

### 在其他 AI 工具中使用

将完整目录放入该工具支持的 Skill 目录；也可以把 [SKILL.md](SKILL.md) 和 `references/` 交给 AI 助手作为制作规范。各工具的安装位置与能力支持可能不同。

生图需要运行环境提供图像生成工具；Skill 不附带模型、API 服务或调用额度。制作可交互 UI 需要代码执行环境；接入现有游戏时还需要项目源码或相关数据。没有现有项目时，可以直接采用内置原创美术基准。

## 示例需求

> 生成一套汉末市集的古风商店 UI，交付效果图、货架卡、对话框和透明边角。

> 生成 6 个同画风 NPC，每人给正面立绘和南北方向的探索精灵。

> 按宣纸朱漆的画风做装备背包界面，并产出可交互实现。

> 从上一章山地营寨延伸一章夜渡关隘，生成战场底图、守将和对白界面。

## 文件导航

- [技能入口](SKILL.md)
- [统一制作基准](references/production-baseline.md)
- [美术与生成规格](references/art-direction.md)
- [UI 设计与素材库](references/ui-generation.md)
- [人物、装备与地图](references/asset-generation.md)
- [章节设计与落地](references/chapter-workflow.md)
- [项目集成与验证](references/integration.md)

参考文档中的项目路径用于说明原项目的接入方式，不是此仓库包含的游戏源码。独立项目应替换为自己的路径、数据与剧情。

## 公开分享与使用许可

由 [vonwen](https://github.com/vonwen) 公开分享，采用 **[Gufeng Design Skill 公开使用许可 v1.0](LICENSE)**。这是附带使用限制的公开授权，不是 MIT 或 OSI 认可的开源许可。

| 使用方式 | 是否允许 |
| --- | --- |
| 个人学习、修改，企业内部使用 | 免费允许 |
| 用 Skill 制作商业游戏、图片或客户作品 | 免费允许，无须仅因使用 Skill 为成品署名或开源 |
| 免费转载、Fork 或分享修改版 | 允许，须保留作者、来源及许可，注明修改 |
| 售卖 Skill、付费课程附赠、打包到付费资源库 | 须事先取得作者书面授权 |
| 以 Skill 为核心提供收费调用、订阅或白标服务 | 须事先取得作者书面授权 |
| 删除来源、冒充原创或官方版本 | 不允许 |

上述为摘要，具体以 [LICENSE](LICENSE) 为准。展示图片、视频和图形资产按 [素材声明](ASSETS.md) 处理，不随 Skill 授权用于其他项目。

**历史授权说明：** [v1.0.0](https://github.com/vonwen/gufeng-design/tree/v1.0.0) 已按 MIT 发布的文档与配置仍保留其 MIT 授权；本次调整不撤回旧版已授予的权利。原许可见 [LICENSE-MIT-LEGACY](LICENSE-MIT-LEGACY)。新版本自 2026-11-30 起采用上述自定义许可。

欢迎通过 Issue 和 Pull Request 交流改进。商业再分发或付费集成请先通过 [Issue](https://github.com/vonwen/gufeng-design/issues) 联系作者。
