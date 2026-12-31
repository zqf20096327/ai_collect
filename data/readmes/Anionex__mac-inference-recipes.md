# Mac Inference Recipes

Apple Silicon 本地推理配方与实测。每个模型目录都提供独立的安装说明、运行脚本和测试数据。点模型名开始部署，点实测看数据和测试条件。

| 模型 | 用途和后端 | M5 Pro · 48 GB 实测 |
| --- | --- | --- |
| [Qwen4-35B-A3B](models/qwen4-35b-a3b/) | 文本、读图、本地 API · Hybrid Q4 MLX、Splash 1.8.2、IncoAI DFlash2 | [单路 Decode 112.5 tok/s](models/qwen4-35b-a3b/benchmarks/) |
| [MiniCPM-o 5.5](models/minicpm-o-5.5/) | 全双工语音、摄像头、屏幕共享、工具调用 · 官方 Q4_K_M、llama.cpp-omni、Metal | [纯文本 Decode 74.44 tok/s，开启工具调用后每秒输入单元的提交延迟 P95 为 759 ms](models/minicpm-o-5.5/benchmarks/) |

两组数据的输入长度、生成方式和统计口径不同。请在各模型的同一组实验内比较。

## 使用已有的 Qwen4 环境

`Anionex/qwen4-mac-recipes` 已原地更名。**已安装的用户继续在原目录执行原命令即可**，无需迁移 `.venv`、`weights/`、`draft/`、`cache/` 或重新构建。旧版脚本、补丁、文档和数据文件保留在原路径。可选更新 Git 远端地址，以下命令适用于 HTTPS 克隆。

```sh
git remote set-url origin https://github.com/Anionex/mac-inference-recipes.git
```

新安装请进入上表的模型目录。Qwen4 原根目录与模型目录各自使用相对路径，请选定一个目录完成安装和启动。需要精确复现改名前的环境时可查阅[原版首页](https://github.com/Anionex/mac-inference-recipes/tree/c891545d1c9fb1fef77646e57be45b2bd90cb76d)。

<a id="qwen4-35b-a3b-在-mac-上-anionex-的推理配方与实测"></a>

## Qwen4 原文导航

<!-- Original heading targets are kept for incoming fragment links. -->

<a id="splash-版本测速"></a>[Splash 版本测速](models/qwen4-35b-a3b/README.md#splash-版本测速) · <a id="dflash2-草稿测速"></a>[DFlash2 草稿测速](models/qwen4-35b-a3b/README.md#dflash2-草稿测速) · <a id="亮点"></a>[亮点](models/qwen4-35b-a3b/README.md#亮点)

<a id="实测数据--m5-pro48-gb-统一内存"></a>[实测数据 · M5 Pro，48 GB 统一内存](models/qwen4-35b-a3b/README.md#实测数据--m5-pro48-gb-统一内存) · <a id="dflash2-草稿输入对照"></a>[DFlash2 草稿输入对照](models/qwen4-35b-a3b/README.md#dflash2-草稿输入对照) · <a id="下载权重与-dflash2-草稿"></a>[下载权重与 DFlash2 草稿](models/qwen4-35b-a3b/README.md#下载权重与-dflash2-草稿)

<a id="本地合并可选"></a>[本地合并（可选）](models/qwen4-35b-a3b/README.md#本地合并可选) · <a id="用原版权重制作-openuncensored-副本"></a>[用原版权重制作 OpenUncensored 副本](models/qwen4-35b-a3b/README.md#用原版权重制作-openuncensored-副本) · <a id="hybrid-mlx"></a>[Hybrid MLX](models/qwen4-35b-a3b/README.md#hybrid-mlx)

<a id="gguf"></a>[GGUF](models/qwen4-35b-a3b/README.md#gguf) · <a id="harmful_behaviors-50-题拒答对照"></a>[harmful_behaviors 50 题拒答对照](models/qwen4-35b-a3b/README.md#harmful_behaviors-50-题拒答对照) · <a id="构建-splash-引擎"></a>[构建 Splash 引擎](models/qwen4-35b-a3b/README.md#构建-splash-引擎)

<a id="启动本地-api"></a>[启动本地 API](models/qwen4-35b-a3b/README.md#启动本地-api) · <a id="启动本地-gguf"></a>[启动本地 GGUF](models/qwen4-35b-a3b/README.md#启动本地-gguf) · <a id="两个-pi-同时生成"></a>[两个 Pi 同时生成](models/qwen4-35b-a3b/README.md#两个-pi-同时生成)

<a id="engram-全表常驻"></a>[Engram 全表常驻](models/qwen4-35b-a3b/README.md#engram-全表常驻) · <a id="nvfp4-kv-缓存"></a>[NVFP4 KV 缓存](models/qwen4-35b-a3b/README.md#nvfp4-kv-缓存) · <a id="dflash2-草稿词表"></a>[DFlash2 草稿词表](models/qwen4-35b-a3b/README.md#dflash2-草稿词表)

<a id="在-pi-cli-中读图"></a>[在 Pi CLI 中读图](models/qwen4-35b-a3b/README.md#在-pi-cli-中读图) · <a id="实验性原生-mtp"></a>[实验性原生 MTP](models/qwen4-35b-a3b/README.md#实验性原生-mtp) · <a id="致谢"></a>[致谢](models/qwen4-35b-a3b/README.md#致谢)

<a id="许可"></a>[许可](models/qwen4-35b-a3b/README.md#许可)

## 项目许可

自有代码采用 [Apache-2.0](LICENSE)。模型、上游引擎、字体和第三方代码的许可见各模型目录。
