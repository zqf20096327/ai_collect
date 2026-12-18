# study.skill

把教材、讲义或学习目标做成一套可编辑的交互课件。你可以在浏览器里读讲义、改参数、单步观察、做题，也可以把一节或整门课分享成一个 HTML 文件。

## 先试一节

在安装了本 Skill 的智能体里直接说出要做的事。

> 按这份教材的顺序讲计算机组成原理。我能读懂简单的汇编，但总分不清取指和取数。请在体系结构图上演示 PC、总线和寄存器的变化。

默认先给完整路线和第一个模块。要一次做完整套课，直接说明。之后可以指定“接着写第三章”“把取数那一步讲慢一点”或“把第三、四章导出给同学看”。

| 想看什么 | 打开课件源码 |
|---|---|
| 改写指令，跟踪数据通路 | [教学机模拟](references/examples/cpu.md) |
| 看清结构和信号流向 | [录音机模块](references/examples/system.md) · [取指与取数](references/examples/datapath.md) |
| 带着一个问题读完相邻两节 | [往返车站](references/examples/journey.md) · [动态几何](references/examples/geometry.md) |
| 改变往返时间，分清位移与路程 | [小车实验](references/examples/motion.md) |
| 同一个案例里改变条件 | [围栏面积](references/examples/area.md) · [调度时间轴](references/examples/schedule.md) |
| 读材料、选表达、排查操作错误 | [档案对读](references/examples/evidence.md) · [英语语境](references/examples/remember.md) · [电子表格](references/examples/spreadsheet.md) |

## 安装与打开

在目标项目中安装本地副本。将路径换成下载后的仓库根目录。

```bash
npx skills add "/path/to/study.skill"
```

也可以将包含 SKILL.md、references、scripts、viewer 的完整目录作为 study 放进智能体的技能目录。已有同名副本时先核对安装位置，避免用旧版制作新课。播放器使用 Python 3.11+ 标准库，浏览器联网加载 CDN。无需安装 Python 包，也无需构建前端。

从 Skill 根目录运行。Windows 可将 python3 换成 py -3.11。

```bash
python3 viewer/server.py "/path/to/计算机组成原理"
python3 viewer/export.py "/path/to/计算机组成原理" --output "计算机组成原理.html"
python3 viewer/export.py "/path/to/计算机组成原理" --module 03-指令 --module 04-处理器 --output "节选.html"
```

目录版在本机保存阅读位置、最近提交的答案、分步图与模拟现场。点右上角 Aa 可调字号、换主题或清除本课现场。移动课程后按新位置打开。分享版双击即可阅读，仍需联网，刷新或关闭后作答和实验清空。答案、讲义和图片会随文件分发，请先检查内容。更多参数见[播放器指南](references/viewer.md)。

## 制作与验收

默认在 ~/Learning 下新建独立课程。README.md 是课程概览，syllabus.md 是完整路线，编号目录中的 content.md 和图片是实际发布的页面。只需编辑对应文件、复核后刷新，分享文件按需重新导出。没有旧数据迁移或旧图表兼容层。

- [制作流程](references/authoring.md) · [教学方法](references/teaching.md) · [资料分析](references/research.md)
- [课件格式](references/courseware-format.md) · [选图指南](references/visualizations.md) · [实验性模拟器](references/simulation.md)
- [复核指南](references/quality-review.md) · [发布验证](TESTING.md)

```bash
python3 scripts/check-course-depth.py "/path/to/课程" --strict
python3 viewer/server.py "/path/to/课程" --check
```

第一条检查课件文件。第二条需等待浏览器逐页检查完成，覆盖 YAML、json-render 组件、绑定、公式、模拟参考过程和示例检查点。分步图中的文字重叠、越界和不可见的高亮线会给出布局提醒。两项通过后仍要核对材料、独立解题并实际操作控件。

当前为开发版。模拟器通过 Web Worker 和 QuickJS 在浏览器内计算。加载失败时可查看默认参考步骤。平台与生成质量以实测记录为准。
