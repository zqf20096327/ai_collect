<div align="center">

# GPU 共享管理器

[![Download](https://img.shields.io/github/v/release/paperlark/gpu-share-manager?color=2672E4&label=Download)](https://github.com/paperlark/gpu-share-manager/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6)]()
[![Linux](https://img.shields.io/badge/Linux-Desktop%20%2F%20Server%20%2F%20CLI-156B3D)]()
[![License](https://img.shields.io/badge/License-MIT%20%2B%20No%20Claude%20(MITNC--1.0)-D32F2F)](LICENSE)

**简体中文** · [English](README_EN.md)

[安装](#安装) · [快速上手](#快速上手) · [连接方式](#连接方式) · [CLI 命令](#纯命令行-cli) · [为什么放心借](#为什么放心借)

</div>

---

## 简介

**零 root、跨平台（Windows / Linux 互通）的 GPU 安全临时共享工具**：不改服务器 `sshd`、不开公网端口，直接给对方发一串加密连接码，即可用原生终端或 **VS Code Remote-SSH** 连上指定显卡。

- **比普通 SSH / Tailscale SSH / frp 更安全**：`bubblewrap` 沙箱隔离目录 + `/dev/nvidia<N>` 硬件级硬分卡（支持运行中动态增减卡）+ `systemd --user` 到期强杀进程树。
- **比 Docker / Slurm / K8s 更轻量**：无需管理员权限，1 分钟上手；Linux 宿主机可直接本机直跑免中转，Windows/Linux 也可中转多台远程 GPU 机。
- **开箱即用**：默认内置免装跨网引擎与防篡改加密连接码，双端内置实时显卡监控与按目录清理，数据全放便携 `data/`（Windows 不写 C 盘）。

---

## 安装

**Windows**（直接下载 [GPUShareManager-Setup-v1.1.0.exe](https://github.com/paperlark/gpu-share-manager/releases/latest/download/GPUShareManager-Setup-v1.1.0.exe) 双击安装，或 PowerShell 一键安装）：

```powershell
irm https://raw.githubusercontent.com/paperlark/gpu-share-manager/main/install.ps1 | iex
```

**Linux**（免 root，一键安装）：

```bash
curl -fsSL https://raw.githubusercontent.com/paperlark/gpu-share-manager/main/install.sh | bash
```

---

## 快速上手

默认使用内置 **EasyTier 跨网**，借用人与机主均**无需注册账号或额外装组网软件**：

### 我是借用人（1 步连卡）

- **图形界面**：复制机主发来的连接码（`GPU-KEY-V1:...`）→ 打开 **「我要连卡」** → 点 **「从剪贴板一键导入」** → 直接点终端或 **VS Code** 开干。
- **命令行**：
  ```bash
  gpu-share import "GPU-KEY-V1:..." --test && ssh <别名>
  ```

### 我是机主（2 步借卡）

1. **添加主机**：Linux 本机点 **「+ 添加本机 Linux GPU 宿主」**（`gpu-share host add-local`）；中转远程机点 **「一键扫描 SSH」**（`gpu-share host scan`）。
2. **开通发码**：点 **「+ 新建授权」**，选显卡和时长，把自动复制的加密连接码发给对方即可。

> 使用期间可动态加减显卡、延期、切换单机锁或按盘清理目录。点 **「+ 备用通道」** 可在任务运行时绑定 EasyTier 和 Tailscale，故障时约 6 秒自动切换。

**显卡监控**　桌面端或守护进程运行时，每 30 秒后台采样，收至托盘或关闭网页后仍会记录。趋势保存在本地 `data/monitor/`，可回看近 7 天或 30 天。悬停查看各卡读数，点「展开」可按真实时长查看缺采区间。借用端在「查卡 & 空间」或实时监控首次成功后开始记录。

---

## 连接方式

默认 **EasyTier** 覆盖绝大多数跨网场景，按需也可在新建授权时切换其他模式：

| 方式 | 推荐场景 | 借用人准备 | 核心特点 |
| :--- | :--- | :--- | :--- |
| **内置 EasyTier（默认）** | 跨网 / 远程 | **零准备**（免账号/免装软件） | 优先 P2P 直连（IPv4/IPv6），失败自动 4 节点国内热备切换，支持自建中转；**默认首次连上自动锁单机** |
| **局域网直连** | 同校园网 / 实验室 | **零准备** | 同内网零中转满速，支持 IPv4 与 IPv6 |
| **Tailscale（可选）** | 双方已装 Tailscale / 需事前锁机 | 双方装 Tailscale 并接受一次分享 | 发码前即强锁对方设备 ID |

> 中转模式下，**远程 GPU 服务器本身无需安装 EasyTier 或 Tailscale**。

<details>
<summary>使用 Tailscale 时的首次配置（用默认 EasyTier 或局域网可直接跳过）</summary>

1. 机主和借用人各自安装并登录 [Tailscale](https://tailscale.com/download)。
2. **仅首次外借需做一次**：机主打开 [Tailscale 设备控制台](https://login.tailscale.com/admin/machines)，找到本机点右侧 `...` → `Share...`，把分享链接发给借用人点 `Accept invite`（同账号自用跳过），之后在软件里选该设备发码即可。

</details>

---

## 纯命令行 CLI

```bash
gpu-share status                                   # 查看服务、EasyTier 与 Tailscale 状态
gpu-share update --apply                           # 一键检查、多线程下载（含镜像保底与 SHA256 校验）并原地升级（保留 data/）
gpu-share web                                      # 启动本地安全 Web 界面（无桌面加 --no-browser，本地 ssh -L 24088:127.0.0.1:24088 <服务器> 访问）

# 机主
gpu-share host add-local                           # [Linux] 一键把本机 GPU 加入共享
gpu-share host scan                                # 扫描本机 SSH / VS Code 配置
gpu-share grant --host mygpu --gpus 0 --easytier --minutes 120 --who 张三   # EasyTier 免装跨网（默认锁单机）
gpu-share grant --host mygpu --gpus 0 --peer 100.x.x.x --minutes 120       # Tailscale 跨网
gpu-share grant --host mygpu --gpus 0,1 --lan 192.168.1.10 --unlimited     # 局域网直连（支持 IPv4/IPv6）
gpu-share gpus gpu-lease-xxxx 0,1                  # 动态调卡
gpu-share backup gpu-lease-xxxx --peer 100.x.x.x   # EasyTier 不断任务加绑 Tailscale 备用（反向用 --easytier）
gpu-share extend gpu-lease-xxxx --minutes 60       # 延期
gpu-share easytier unbind gpu-lease-xxxx           # 重置 EasyTier 单设备绑定
gpu-share easytier set-relay tcp://你的IP:11010    # 可选：配置私有中转（--clear 恢复自动公益节点）
gpu-share revoke gpu-lease-xxxx                    # 撤销保留目录（加 --purge 连目录彻底清空）
gpu-share monitor --host mygpu --watch 3           # 实时显卡监控

# 借用人
gpu-share import "GPU-KEY-V1:..." --test           # 一键导入并测试连通性
gpu-share links                                    # 查看已导入连接与通道状态
gpu-share monitor --link gpu-mygpu                 # 查看自己分配到的卡与目录空间
```

> 所有命令均支持 `--json` 与 `--data-dir <路径>`。

---

## 为什么放心借？

- **文件全隔离**：`bubblewrap` 零 root 沙箱，借用人只能读写本次授权目录，完全看不到机主代码、数据与 `.ssh`。
- **硬件级分卡**：仅映射授权的 `/dev/nvidia<N>`，未分配的卡对借用人完全不可见。
- **到期与失联回收**。授权到期或机主主动撤销时，宿主机通过 `systemd --user` 停止整个授权进程组。管理端异常失联时，宿主机在原到期时间与最后一次有效联系后 15 分钟中取较早者停止服务。不限时授权同样适用 15 分钟的失联宽限期。
- **端到端加密防篡改**：零公网 SSH 端口；连接码采用 ChaCha20-Poly1305 AEAD 加密；EasyTier 每次授权独立随机房间 + 端口白名单 + 默认单机锁（中转节点仅见密文）；本地 Web 界面仅监听 `127.0.0.1` 并强制随机令牌与 CSRF 校验。

---

<details>
<summary>离线与自定义安装、架构原理、卸载说明、详细文档与源码构建</summary>

### 离线与自定义安装

- **Windows 自定义安装目录**：
  ```powershell
  $env:GPU_SHARE_DIR = "E:\GPUShareManager"; irm https://raw.githubusercontent.com/paperlark/gpu-share-manager/main/install.ps1 | iex
  ```
- **Linux 自定义安装参数**（如 `--dir`、`--no-deps`、`--no-desktop`）：
  ```bash
  curl -fsSL https://raw.githubusercontent.com/paperlark/gpu-share-manager/main/install.sh | bash -s -- --dir ~/gpu-share
  ```
- **Linux 离线手动安装**（从 [Releases](https://github.com/paperlark/gpu-share-manager/releases/latest) 下载 `gpu-share-manager-linux-v1.1.0.tar.gz`，含 `SHA256SUMS.txt`，升级自动保留 `data/`）：
  ```bash
  tar -xzf gpu-share-manager-linux-v1.1.0.tar.gz && cd gpu-share-manager-linux-v1.1.0 && ./install.sh
  ```

### 架构速览

```text
借用人 (Windows / Linux · 图形界面或 gpu-share CLI · 终端 / VS Code Remote-SSH)
   │  EasyTier (P2P / 4节点热备 + 单机锁) / Tailscale / 局域网直连 (IPv4 & IPv6)
   ▼
机主端 (Windows 桌面/CLI 或 Linux 守护进程/Web UI/CLI · 数据全在 data/)
   ├─ [中转模式] 经机主 SSH 隧道 (-W 127.0.0.1:<临时端口>) 连往多台远程 Linux GPU 机
   └─ [Linux 本机宿主模式] 免 SSH 跳板，直连本机 127.0.0.1:<临时端口>
   ▼
Linux GPU 宿主机 (零 root，不改系统 sshd)
   └─ systemd --user 临时服务 + bubblewrap 沙箱
      ├─ 仅映射授权 GPU (/dev/nvidia<N>) 与独立工作目录
      ├─ 仅放行本机回环转发 (127.0.0.1 / ::1)，禁内网跳板与反向转发
      └─ 到期 / 撤销自动销毁整个 cgroup 进程树
```

### 卸载

- **Windows**：运行安装目录内的 `uninstall.exe` 或系统「应用和功能」，自动清理 `PATH` 与快捷方式（默认保留 `data\`）。
- **Linux**：运行 `~/.local/share/gpu-share-manager/uninstall.sh`（自动移除 `PATH` 配置并默认保留 `data/`，加 `--purge-data` 清空数据）。

### 详细文档

- [00 快速上手与便携迁移](docs/00%20%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B%E4%B8%8E%E4%BE%BF%E6%90%BA%E8%BF%81%E7%A7%BB.md)
- [01 机主教程｜添加主机、分享显卡与目录管理](docs/01%20%E8%87%AA%E7%94%A8%E6%95%99%E7%A8%8B%EF%BD%9C%E5%9C%A8%E5%AE%B6%E8%BF%9E%E6%8E%A5%E5%92%8C%E7%BB%99%E5%88%AB%E4%BA%BA%E5%BC%80%E9%80%9A.md)
- [02 借用人教程｜一键导入连上远程 GPU](docs/02%20%E4%BB%96%E7%94%A8%E6%95%99%E7%A8%8B%EF%BD%9C%E5%8F%91%E7%BB%99%E5%80%9F%E7%94%A8%E4%BA%BA%E5%92%8C%E4%BB%96%E7%9A%84AI.md)
- [03 架构与安全设计说明](docs/03%20%E7%BB%84%E5%86%85%E5%A4%9A%E6%9C%BA%E5%85%B1%E4%BA%AB%E8%AE%BE%E8%AE%A1.md)

### 从源码构建

仅需 Windows 10/11 自带 `.NET Framework 4.x`（`csc.exe`）与 Python 3，零第三方编译依赖：

```powershell
powershell -ExecutionPolicy Bypass -File installer\build_setup.ps1 -Version 1.1.0
```

</details>

---

## License

[MIT + No Claude (MITNC-1.0)](LICENSE)
