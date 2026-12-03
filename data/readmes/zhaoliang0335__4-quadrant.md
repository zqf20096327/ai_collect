# 趣味四象限信息图 · Social Quadrant Infographic

> 输入一个中文主题，生成适合小红书、微信公众号等平台的双比例四象限信息图。

![Version](https://img.shields.io/badge/version-1.0-blue) ![Format](https://img.shields.io/badge/format-Agent%20Skill-green) ![License](https://img.shields.io/badge/license-MIT-blue)

## 功能

- 自动策划两个评价维度、四个象限及 24–32 个代表性内容点。
- 默认生成两张独立图片：3:4 竖版和 4:3 横版，内容一致、布局分别适配。
- 白底、粗体中文标题、灰色英文副标题、浅色标签与彩色 Emoji。
- 按需生成小红书标题、正文和标签。
- 对主观分类注明趣味参考，不作为科学测量或诊断。

## 效果示例

主题：你的社交关系有多健康？

| 3:4 竖版 | 4:3 横版 |
| :---: | :---: |
| <img src="assets/reference-portrait.png" width="300" alt="竖版参考图"> | <img src="assets/reference-landscape.png" width="400" alt="横版参考图"> |

## 安装与使用

1. 下载 [skill.zip](skill.zip?raw=true)。
2. 在支持自定义 Skills 的环境中导入该 ZIP；如环境要求解压，请保留完整的 Skill 文件夹结构。
3. 启用后输入主题，例如：`你的消费习惯有多清醒？`
4. 如需发布文案，追加：`生成配套的小红书标题、正文和标签。`

本项目是 Agent Skill 指令与参考素材，不是独立应用，也不自带绘图模型。直接生成图片依赖宿主环境提供图像生成能力；不同平台的支持情况和实际生成效果可能不同。

## 更多创作主题

- 哪些人值得深交？
- 哪些行为正在消耗你的能量？
- 哪些努力是真努力，哪些是假努力？
- 什么样的伴侣值得长期相处？
- 哪些事情值得你认真对待？

## 文件结构

```text
social-quadrant-infographic/
├── README.md
├── SKILL.md
├── agents/openai.yaml
├── assets/reference-portrait.png
├── assets/reference-landscape.png
├── references/publishing.md
├── skill.zip
└── LICENSE
```

## 版本

V1.0：双比例图片生成流程、视觉参考模板和按需社交媒体文案。

欢迎通过 Issues 提出主题建议或反馈生成效果。

## 协议

本项目采用 [MIT License](LICENSE) 发布，可自由使用、修改与商用，保留版权声明即可。
