# ProbeScope · LLM 推理与线性探针

在浏览器里跟踪语言模型逐词生成的过程。点击一个 Token，查看当时各层的激活、下一词概率和分类头读数。内置 13 步离线回放，实时模式支持输入自己的提示词。

![ProbeScope 离线回放，依次展示架构、隐藏层、分类探针和稀疏归因](screenshots/demo.gif)

| 架构全览 | 05 · 稀疏归因 |
| --- | --- |
| ![全层张量](screenshots/view0.png) | ![Top 5 通路](screenshots/circuit.png) |

- **稀疏归因**沿各层 Top 5 激活排名连接节点。光路用于追踪活跃位置，不能据此推断神经元之间存在因果关系。

## macOS 启动

在项目根目录执行。前端需要 Node.js 22.12+ 或更新 LTS、npm 和支持 WebGL 2 的桌面浏览器。后端首次安装还需要 uv、Xcode Command Line Tools。仓库不包含模型权重。

```bash
git clone https://github.com/Sphinxes0o0/llm-3d-probe-viz.git
cd llm-3d-probe-viz
./start.sh                 # 仅前端，离线录制可用
# 或
./start.sh --live          # 同时启动 HF 和前端
```

打开 http://localhost:5173 。默认展示离线回放。在页面顶部输入提示词，按 Enter 或点击「实时生成」自动切换至实时后端。若连接失败，输入内容会保留，可直接重试。Shift+Enter 换行。实时调整温度会发起新请求。播放、暂停与单步控制可视化时间轴，后台仍会缓存本次生成的后续帧。点击任意 Token 暂停并回溯。拖动旋转、滚轮缩放、右键平移、双击聚焦。顶部切换导览，右下角重置。

首次启动安装依赖需要联网。HF 首次请求按需载入模型，首帧等待超过 30 秒（SingProbe 为 90 秒）时前端自动返回离线录制，待模型就绪后可重新选择实时后端。断开连接或后端报错也会回退。启动脚本对本机 5173 和 8000 端口有依赖，切换引擎前先停止原来的后端。

## 独立开发与引擎选择

```bash
cd frontend
npm ci
npm run dev
npm run build              # 输出到 dist
```

另开终端，在项目根目录执行以下命令。仅需 HF 时可跳过llama-cpp-python 和 gguf 依赖。

```bash
cd backend
uv venv --python 3.12
CMAKE_ARGS="-DGGML_METAL=ON" uv pip install -r requirements.txt
source .venv/bin/activate
# 以下命令任选一个
HF_MODEL=models/qwen uvicorn server:app --port 8000
HF_MODEL=Qwen/Qwen2.5-0.5B-Instruct uvicorn server:app --port 8000
HF_MODEL=gpt2 uvicorn server:app --port 8000
GGUF_MODEL=models/test.gguf uvicorn server:app --port 8000
```

也可在根目录运行 `GGUF_MODEL="$PWD/backend/models/test.gguf" ./start.sh --live`。GGUF_MODEL 优先于 HF_MODEL。示例目录 models/qwen 对应 Qwen/Qwen2.5-0.5B-Instruct，test.gguf 来自 Qwen/Qwen2.5-0.5B-Instruct-GGUF 的 qwen2.5-0.5b-instruct-q4_k_m.gguf。大文件和虚拟环境均已忽略。新环境无本地模型时默认从 HF 加载 Qwen2.5-0.5B-Instruct。HF 使用 MPS，无法使用时回退 CPU。输入按原文续写，未添加对话模板。

GGUF 适配器固定 llama-cpp-python 0.3.16，使用其附带的 ggml 动态库与调度回调，n_gpu_layers=-1。已在 Apple Silicon 实测 Qwen2.5 Q4_K_M。要求稠密顺序残差架构、至少 10 层、可读取 ffn_inp、l_out 和 result_norm 浮点节点。其他 GGUF 架构、不同运行库版本可能不兼容。节点缺失时抛错并触发回放。不要将任意 GGUF 的中间张量按相同语义解释。

## 如何读图

- 每帧对应模型**预测当前 Token 时**的最后一个上下文位置。左侧保留最近七个 Token，嵌入长条和脉冲为示意。顶部保留全部生成帧。部分字节分词单独解码可能出现替代字符。
- 层号从 1 开始。HF 在各层对注意力和 MLP **模块输出**注册 Hook。GGUF 由同层残差加法前后做差获得相应更新。第四块矩阵为最终归一化隐藏状态。每个 16×16 网格按连续通道分桶求均值，再按单帧单层最小最大值归一化。颜色适合观察相对位置，跨层绝对幅值不可直接比较。
- 青色线按各层 Top 10 排名匹配，仅为关联示意。暖色线来自各类按有符号贡献从高到低排列的前十组。每组贡献为该组所有 W[c,i] × h[i] 的和。悬停残差格查看三类贡献，悬停 8×8 探针查看第一类平均权重及对应四组的贡献之和。默认三个柱按 Factuality、Uncertainty、Refusal 排列。隐藏探针只改变显示，探针始终只读，绝不改变采样。
- 内置 frontend/src/mock/trace.json 是本机 GGUF 录制的 13 步轨迹，温度 0.7。其他离线温度仅对所存 Top 5 重新加权，输出文本固定。实时模式从完整词表采样，温度 0 采用贪心和独热概率。柱状图仅列前五名。
- 默认探针使用固定种子随机权重，三类 softmax 分数未经训练或校准，不能用于事实核查、拒答检测或安全判断。

## 加载自定义探针

使用与模型相同的 tokenizer、最终归一化隐藏状态和类别顺序训练 torch.nn.Linear(hidden_dim, 3)，保存裸 state_dict，包含 weight [3, hidden_dim] 和 bias [3]。HF 与 GGUF 使用同一加载逻辑。请使用可信的本地文件。

```python
torch.save(head.state_dict(), "probe.pt")
# 或
from safetensors.torch import save_file
save_file(head.state_dict(), "probe.safetensors")
```

```bash
PROBE_PATH="$PWD/probe.pt" PROBE_LABELS="正面,中性,负面" PROBE_PAIR="0,2" ./start.sh --live
```

按训练时的行顺序填写三个唯一标签。PROBE_PAIR 使用从 0 开始的两个类别索引，默认比较第 0 和第 2 类。替换权重后重启后端并选择「默认后端」。离线录制保留原始分数。

二分类单输出头、多层分类器和不同特征层的权重需要适配。Qwen3.5-2B + SingProbe 使用独立的多层特征与注意力模块，替换时需通过 SINGPROBE_PATH 提供结构和标签顺序兼容的完整快照。

## 接口与复测

每帧的 hidden_position 是最终隐藏状态的三维投影。decision 包含分类空间的 position、plane_normal、plane_bias 和原始 margin。使用有效平面时，点积加偏置的符号与 margin 一致。

WS 地址为 ws://127.0.0.1:8000/ws/infer 。每条连接发送一次请求，例如 `{"prompt":"The capital of France is","temperature":0.7,"max_tokens":32}`。输入最多 4096 字符，模型保留最近 512 个 Token，生成上限 512。单工作线程串行推理。每条 JSON 包含 step、token、token_id、top_k_tokens、layers、probe。前三层的 attention 子对象保存注意力矩阵。probe.raw_indices 为每类原始通道索引，attribution_indices 为池化后索引。结束返回 `{"done":true}`，失败返回 error。自定义服务器地址用前端 VITE_WS_URL，自定义前端来源用后端 UI_ORIGIN。

```bash
backend/.venv/bin/python backend/smoke.py 8000
(cd backend && .venv/bin/python check_weights.py && .venv/bin/python check_projection.py 8000)
cd .qa
npm ci
node fx.cjs                # 稀疏归因，需实时服务与 SingProbe
node preview.cjs           # 重录离线 GIF，需 Chrome、ffmpeg 和运行中的前端
node test.cjs              # 本机 Chrome，五个视角及短时 RAF 采样
node check.cjs             # 需实时服务，回溯、单步、悬停、聚焦、切换、Prompt
```

[嵌入](screenshots/view1.png) · [隐藏层](screenshots/view2.png) · [残差流](screenshots/view3.png) · [探针](screenshots/view4.png) · [实时推理](screenshots/live.png)

## Qwen3.5-2B + 官方 SingProbe

用 `./start.sh --live` 启动，输入提示词，在左侧模型下拉框选择 **Qwen3.5-2B + SingProbe** 即开始推理。选择「默认后端」返回 HF_MODEL 或 GGUF_MODEL。顶部「模型概览」标出当前来源、采集层和参考配置。Gemma 4 E4B IT 仅展示[官方模型配置](https://huggingface.co/google/gemma-4-E4B-it/blob/main/config.json)及[配套探针配置](https://huggingface.co/inclusionAI/gemma-4-E4B-it-singprobe/blob/main/config.json)，未接入运行时。

**问答与续写**　默认「原文续写」直接延续输入文本。例如输入「你是谁」时，模型可能接着写一段个人简介。要以助手身份回答，请将「思考模式」设为「对话 · 关闭」或「对话 · 开启」，两者都会应用对话模板。SingProbe 只读取模型特征，不修改生成结果。

实时模型通过 WS 请求中的 `"model":"singprobe"` 选择。首次请求复用本机 Hugging Face 缓存，缺少时按固定版本下载。也可预先下载，或在初始化前设置 QWEN35_PATH 与 SINGPROBE_PATH 指向各自的完整快照目录。该路径使用 Transformers 5.2.0，已有旧环境需先更新依赖。

```bash
cd backend
uv pip install -r requirements.txt
.venv/bin/hf download Qwen/Qwen3.5-2B --revision 15852e8c16360a2fea060d615a32b45270f8a8fc --include '*.json' '*.safetensors' '*.jinja'
.venv/bin/hf download inclusionAI/Qwen3.5-2B-singprobe --revision 36497c5e553d74d1a93bed4d7fff822fdfcb1fd2 --include '*.json' '*.safetensors'
```

[Qwen3.5-2B](https://huggingface.co/Qwen/Qwen3.5-2B) 使用文本主干 BF16，[SingProbe](https://huggingface.co/inclusionAI/Qwen3.5-2B-singprobe) 读取零基 6、14、22 三个 block 的原始输出，拼接为 6144 维。探针在 CPU 用 FP32 执行滑窗因果注意力，再投影至 512 维。第四块矩阵在该模式下显示分类前特征。暖色归因对应最后的线性分类器，三根柱分别显示当前最大意图分数、响应不安全分数和幻觉分数。权重格显示当前第一根柱对应的分类权重。

probe.logits 和 probe.labels 分别保存 10 个原始 logits 及独立 sigmoid 值。前 8 项采用意图编号，后两项为响应风险。分数对应预测当前词时的上下文末位置，包含首帧的提示词末尾。未进行任务级聚合、校准或安全准确率评估。仅适用于演示和检查。浏览器复测命令为 `cd .qa && node sing.cjs`。

[实时截图](screenshots/singprobe.png) · [模型概览](screenshots/models.png)

## 全部层

全览架构将全部 Transformer 块沿推理方向排列成独立的立体切片。点击层号可以在原位展开该层，再次点击收起。双击切片放大查看。密集全览中相邻层仅连接一对峰值，连线表示激活关联示意。

[实时全览](screenshots/overview-live.png) · [展开第 15 层](screenshots/spread.png)

点击顶部「全部层 · N」，按当前模型的实际 decoder block 数量自动排布，每块对应一个层的 16×16 通道分组。金色菱形标记流水线重点层。Qwen3.5 的这三层提供探针输入，Qwen2.5 的线性头只读取最终隐藏状态。侧栏切换 MLP / Attention / Block 残差，双击单层放大，再点全部层复位。全层模式不绘制层间飞线。点击历史 Token 可回看对应帧，色阶是逐层独立归一化的。模型概览的参考卡片不参与推理。

WS 扩展字段 all_layers 按层号升序保存每层 MLP、Attention、Block 各 256 个归一化值，编码为小端 uint16（除以 65535 还原）再做 Base64。单层共 1536 字节。原 layers 保留三处重点层和最终分类输入。可在 backend 运行 `.venv/bin/python check_layers.py 8000` 核对两个引擎的矩阵。离线样本用原始录制 Token ID 逐步重放补齐。布局复测在 .qa 下执行 `node layers.cjs` 和 `node dimensions.cjs`，后者只验证模拟的不同深度。

[离线全层](screenshots/layers.png) · [实时全层](screenshots/layers-live.png)

## 实验室

点击页头「实验室」切换分析视图，点击「返回 3D」查看同一帧的空间张量。全层标签只保留层号，悬停查看该块的注意力类型和当前输出。MLP 取前馈子模块输出，Attention 取注意力子模块输出，Block 取整个块的残差输出。Qwen3.5-2B 读取模型配置中的 layer_types，18 层线性注意力，6 层全注意力。

- **Layer × Token** 按生成步显示各层原始通道 RMS，所有格共享当前序列对数色阶。点击列回溯。绝对数值见悬停读数。
- **探针曲线** 展示实时或回放的分类分数。Qwen3.5 + SingProbe 有十条曲线，点击图例单独隐藏或恢复。默认回放仅有三路演示权重。
- **Logit Lens** 将每个块的残差输出通过最终归一化和语言模型头，列出 Top 1、对应概率及实际采样词的概率。中间层为近似读出，最后一行使用原始模型 logits。全表均在温度、惩罚和采样过滤前计算。GGUF 使用本地 Qwen2.5 文件的反量化输出权重与 RMSNorm 近似投影，增加内存占用；其他 GGUF 若不兼容，可关闭采集。
- **双 Prompt 对比** 在上方输入 A，再输入 B，点击运行。使用同一实时模型、同一参数和随机种子依次生成。点击 A 的历史词切换生成步。两组按步号对齐，后续上下文可能不同。差值 RMS 和余弦基于反归一化后的 256 个通道组均值，存在 uint16 量化误差。向下滚动可比较探针变化（百分点）。

实时 WS 请求额外支持 top_k（0–200，0 关闭）、top_p（0.1–1）、min_p（0–0.2）、repetition_penalty（1–2）、seed（0–2147483647）、max_tokens（1–512）、temperature（0–2）、lens（布尔）及 thinking（raw 原文续写，on/off 使用 Qwen3.5 对话模板）。每次生成独立初始化 CPU 采样随机数，跨设备与后端不保证一致。输出 stats 按层和 map_kinds 排列，每项依次为原始 RMS、池化最小值和极差。

复测可运行 `backend/.venv/bin/python backend/check_lab.py 8000` 和 `cd .qa && node lab.cjs`。
