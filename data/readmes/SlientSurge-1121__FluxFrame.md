# FluxFrame · MiniMax-H3 自由白板 AI 视频导演台

> 一款本地运行的 **即梦风格自由白板 AI 视频导演工作台**，专为 **MiniMax-H3 (ComfyUI)** 打造，支持自动识别本地 ComfyUI，并附带已实测验证的 **Google Colab / 优云智算 (Compshare)** 一键部署脚本，实现「本地零算力剪辑与导演编排 + 本地/云端 GPU 高速出片」。

---

## ✨ 核心特性

- **极简自由白板（React Flow）**：仿即梦自由画布交互，节点自由连线、画布缩放/拖拽、一键保存与恢复工程。
- **完整对接 MiniMax-H3 官方 ComfyUI API**：
  - 支持 **FL2VA**（首尾帧生视频）与 **REF2VA**（多参考图/视频/音频主控生视频）。
  - 自动探测云端已安装的完整 INT8 模型与 **Turbo LoRA**（4步/8步加速开关），支持自定义上传 ComfyUI `Export (API)` JSON 模板。
- **资产库 + `@` 智能召唤**：
  - 5 大资产分类（角色 / 场景 / 道具 / 参考视频 / 参考音频），支持行内重命名与分类切换。
  - 在提示词中输入 `@角色1`、`@场景1`、`@视频1`、`@音频1`，发送给云端时自动映射为 MiniMax-H3 官方 `<Picture 1>` / `<Video 1>` / `<Audio 1>` 标签。
- **专业导演工具链**：
  - 可视化运镜控制面板、1/2/4 批抽卡生成、Seed 锁定微调、多视频同步对比播放。
  - 内置 **双栏 AI 提示词优化器**（兼容 OpenAI 格式接口与原生 Gemini API，内置 5 套影视/漫改/换人配方）。
- **本地 FFmpeg 零算力后处理**：
  - 一键截首帧 / 截尾帧接龙续拍、多片段拼接（硬切/淡入淡出 + 自定义 BGM）、60fps 补帧 / 变速 / 超分增强。
  - 所有云端成片自动拉回本地 `outputs/videos/`，本地成品库随时预览下载。
- **智能网络适配**：直连公网 IP / 局域网时自动绕过系统代理，避免国内云主机 502；Cloudflare 隧道域名自动走代理。

---

## 📁 目录结构

```text
FluxFrame/
├── backend/                     # FastAPI 后端 + MiniMax-H3 工作流引擎 + FFmpeg 接口
│   ├── main.py
│   ├── workflow_engine.py
│   └── requirements.txt
├── frontend/                    # React 18 + Vite 6 + @xyflow/react 白板前端
│   ├── index.html
│   ├── package.json
│   └── src/
├── deploy/                      # 云端 GPU 一键部署脚本（按平台选 1 个上传云端）
│   ├── Colab_ComfyUI_MiniMaxH3.ipynb   # Google Colab (A100) 单格一键启动
│   └── compshare_minimax_h3.sh         # 优云智算 (Compshare) RTX 3090/4090 脚本
├── docs/
│   └── DEPLOY_GUIDE.md          # ⭐ 新手保姆级部署教程 & 每个文件用途全地图
├── install.bat                  # Windows 一键安装依赖并构建前端
├── start.bat                    # Windows 一键启动导演台（本地 ComfyUI / Colab 用）
├── start_with_ssh.bat           # Windows 一键拉起安全 SSH 隧道 + 启动导演台（国内云主机用）
└── start.sh                     # macOS / Linux 一键启动脚本
```

> 📖 **新手必看**：想一眼看懂「**仓库里每个文件放本地还是传云端、选卡避坑、防被黑安全红线、SSH 免密隧道与 4090 3分钟出片实战**」，请直接阅读 **[完整保姆级部署与文件用途指南 (docs/DEPLOY_GUIDE.md)](docs/DEPLOY_GUIDE.md)**。

---

## 🚀 本地快速启动

### 前置依赖
- **Python 3.10 ~ 3.12**（推荐 3.12）
- **Node.js 18+**（用于首次构建前端）
- **FFmpeg**（加入系统 `PATH`，用于截帧、拼接与后处理）

### Windows（一键安装 & 启动）
1. 双击运行 **`install.bat`**（自动创建 `backend/.venv`、安装 Python/Node 依赖并构建前端）。
2. 双击运行 **`start.bat`**，浏览器会自动打开 `http://127.0.0.1:7860`。

### macOS / Linux
```bash
# 1. 安装后端依赖
python3 -m venv backend/.venv
source backend/.venv/bin/activate
pip install -r backend/requirements.txt

# 2. 构建前端
cd frontend
npm install --legacy-peer-deps
npm run build
cd ..

# 3. 启动工作台
chmod +x start.sh
./start.sh
```
打开浏览器访问 `http://127.0.0.1:7860`。

---

## ☁️ 云端算力一键部署（已实测的 2 种方案）

除了直接自动连接**本地 ComfyUI**（顶部「连接算力 → 本地 / SSH 隧道」一键扫描），你也可以在云端部署 ComfyUI 后连接本工作台。

### 方案 A：Google Colab（推荐 A100）
1. 将 [`deploy/Colab_ComfyUI_MiniMaxH3.ipynb`](deploy/Colab_ComfyUI_MiniMaxH3.ipynb) 上传到 Google Colab（或上传到你的 GitHub 后使用 Open in Colab 徽章打开）。
2. 右上角运行时选择 **A100 GPU**，点击唯一单元格左侧 **`▶`**。
3. 首次运行会自动将完整 INT8 模型与 Turbo LoRA 缓存至 Google Drive，后续开机直接从 SSD 加载（内置 `--fast-disk --cache-none --disable-pinned-memory` 防内存 OOM）。
4. 复制终端输出的 `https://xxxx.trycloudflare.com` 粘贴到工作台即可。

### 方案 B：优云智算 / Compshare（推荐 RTX 3090 / 4090，≥50GB 内存）
1. 创建 GPU 实例（推荐 `cuda132_torch2130_py312` 或 PyTorch 2.x + Python 3.12 镜像），确保有持久化数据盘 `/cloud/cloud-ssd1`。
2. 将 ComfyUI 官方源码包 `ComfyUI-0.48.0.zip` 与 [`deploy/compshare_minimax_h3.sh`](deploy/compshare_minimax_h3.sh) 上传到 `/root/`，执行：
   ```bash
   bash /root/compshare_minimax_h3.sh
   ```
3. **安全连接方式（二选一，强烈推荐方式 ①）**：
   - **方式 ① SSH 端口转发（最安全，无需开放公网端口）**：在本地电脑终端执行：
     ```bash
     ssh -N -L 8188:127.0.0.1:8188 root@<你的云主机公网IP>
     ```
     然后在本地工作台填入 `http://127.0.0.1:8188` 即可（Windows 用户也可直接双击 `start_with_ssh.bat`）。
   - **方式 ② 公网直连**：用 `LISTEN_HOST=0.0.0.0 bash /root/compshare_minimax_h3.sh` 启动，并在云主机防火墙中放行 TCP `8188`——**⚠️ 务必将「来源 IP」限制为你自己的公网 IP（如 `x.x.x.x/32`），切勿对 `0.0.0.0/0` 全网开放无密码的 ComfyUI 端口！**

---

## ❓ 常见问题

- **Q：生成的视频保存在哪？**
  - 本地自动保存在 `outputs/videos/`，截帧在 `outputs/frames/`，上传素材在 `outputs/uploads/`；工作台左侧栏「本地成品库」可直接预览下载。
- **Q：为什么连国内云主机公网 IP 报超时或 502？**
  - 请先确认云服务商控制台的**防火墙/安全组**已放行 TCP `8188`（或 `6006`）入站；本工具后端已自动对 IP 地址禁用系统代理，无需关闭本地梯子。
- **Q：显存 / 系统内存不足（OOM）怎么办？**
  - 本项目部署脚本默认启用 ComfyUI `--fast-disk --cache-none --disable-pinned-memory` 参数以降低 34GB 完整 INT8 模型的内存占用，建议云主机系统内存 ≥ 50GB。

---

## 🔒 安全与隐私声明

- **100% 本地运行、零遥测**：本工具不收集任何用户数据、不上报任何日志，所有画布与视频成片均保存在你自己电脑本地（支持在「模板/设置」中自定义保存路径）。
- **API Key 仅存本机**：你在提示词优化器 / 剧本拆镜中填写的 OpenAI / DeepSeek / Gemini API Key 仅保存在你本机浏览器的 `localStorage` 中，直连你填写的接口地址，不经过任何第三方中转。
- **SSH 隧道脚本完全透明**：`start_with_ssh.bat` 为 40 行可读纯文本批处理，仅调用 Windows 原生 `ssh -i` 建立 `127.0.0.1` 本地加密转发，**绝不读取、复制或外传你的私钥文件**。
- **云端部署安全**：内置脚本默认仅监听 `127.0.0.1:8188`，严禁对 `0.0.0.0/0` 开放无密码的 ComfyUI 端口；海外或直连用户可通过环境变量 `HF_ENDPOINT=https://huggingface.co` 切换回官方 HuggingFace 源。

---

## 📄 开源协议

本项目代码基于 [MIT License](LICENSE) 开源。  
MiniMax-H3 模型权重、ComfyUI 及相关第三方组件请遵循其各自的官方许可协议。
