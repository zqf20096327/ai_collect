# Mac Inference Recipes by anionex

[![X (Twitter)](https://img.shields.io/badge/-@anion__ex-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/anion_ex)
![macOS · Apple Silicon](https://img.shields.io/badge/macOS-Apple_Silicon-343A46?style=flat-square&logo=apple&logoColor=white)
[![Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-087F68?style=flat-square)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/Anionex/mac-inference-recipes?style=flat-square&logo=github&label=Stars&color=B45309)](https://github.com/Anionex/mac-inference-recipes)

**Apple Silicon 上的大模型推理优化与实测**。这是 [anionex](https://github.com/Anionex) 个人维护的非官方项目。在这里可以找到我改过的引擎、量化方案和部署脚本，也可以用原始数据复核每次改动对速度、内存、精度和模型行为的影响。

| 模型 | 主要工作 | 复现 |
| --- | --- | --- |
| [Qwen4-35B-A3B](models/qwen4-35b-a3b/) | 混合精度权重合并、OpenUncensored 权重编辑<br>DFlash2 推测解码、NVFP4 KV 缓存、Engram 按需加载 | [部署](models/qwen4-35b-a3b/README.md#下载权重与-dflash2-草稿) · [实测数据](models/qwen4-35b-a3b/benchmarks/) |
| [MiniCPM-o 5.5](models/minicpm-o-5.5/) | Metal 全双工推理、MoE 权重映射、混合精度实验<br>引擎补丁、原生工具调用、WebUI 屏幕框选精读 | [部署](models/minicpm-o-5.5/README.md#安装) · [实测数据](models/minicpm-o-5.5/benchmarks/) |

自有代码采用 [Apache-2.0](LICENSE)。模型权重、引擎及其他第三方组件的许可见各模型目录。
