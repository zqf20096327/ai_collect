<p align="center">
  <img src="docs/images/douheng-icon.svg" width="88" alt="斗衡标志">
</p>

<h1 align="center">斗衡 DouHeng</h1>
<p align="center"><strong>云原生与智算一体化管理平台</strong></p>
<p align="center">
  <a href="https://douheng.cn/">官方网站</a> ·
  <a href="https://douheng.cn/download/">下载中心</a> ·
  <a href="https://docs.douheng.cn/docs/">使用文档</a> ·
  <a href="https://docs.douheng.cn/docs/v1.0/start.html">快速开始</a> ·
  <a href="https://github.com/douheng/douheng/issues">反馈问题</a>
</p>

斗衡在一个控制台里管理 Kubernetes 集群、容器应用和 GPU、NPU 资源。运维人员可以从集群概览定位到节点、设备和占用资源的容器。模型团队可以选择项目存储和推理运行时，部署模型并验证服务接口。

本仓库提供斗衡 **v1.0.0** 的 API 服务、控制器和算力采集组件。控制台和安装器分别维护在独立仓库中。

[English](README_en.md) · [版本记录](VERSIONS.md) · [路线图](ROADMAP.md) · [参与贡献](CONTRIBUTING.md)

## 在 RTX 4090 上部署 Qwen3-VL

先登记权重，再核对资源池授权、卡数和存储卷所在节点。服务就绪后发送消息验证推理。下图串联五张实测截图，播放时长不代表部署耗时。

![从模型登记到在线对话](docs/images/inference.gif)

## 算力中心

下图展示一个拥有 16 个节点、128 张昇腾 950DT 整卡的集群。资源分配表按 Kubernetes 请求统计，图中的 100% 表示整卡已全部分配。查看实际负载时，可切换平均利用率、显存使用率、最高温度和总功耗，再进入单卡监控。

[![昇腾 950DT 集群资源分配及最近一小时总功耗](docs/images/ascend950dt-power.png)](https://docs.douheng.cn/docs/v1.0/npu.html#ascend950dt)

## 集群健康与故障诊断

**节点全部 Ready，应用就能正常提供服务吗？** 下图中 3 个节点全部就绪，但 151 个 Deployment 中有 42 个被标记为异常。展开「健康评分依据」可以查看各项扣分，再用项目名或资源名缩小排查范围。

[![斗衡集群健康概览，展示节点、工作负载、容器组和资源余量](docs/images/cluster-health.jpg)](https://docs.douheng.cn/docs/v1.0/diagnose.html)

在 [运维中心](https://docs.douheng.cn/docs/v1.0/ops.html) 打开「故障诊断 → 异常中心」，找到对应的工作负载，核对异常 Pod 的事件和容器日志。若事件提示资源不足，再对照[资源趋势](https://github.com/douheng/console#资源使用趋势)和目标节点的可分配量，检查调度请求。

## 功能与操作指南

| 功能 | 常用操作 |
| --- | --- |
| [异构算力](https://docs.douheng.cn/docs/v1.0/capacity.html) | 查看 GPU、NPU 型号和可分配量，核对单卡使用情况与容器归属 |
| [模型推理](https://docs.douheng.cn/docs/v1.0/models.html) | 导入模型权重、部署推理服务，验证对话和 API 调用 |
| [运维中心](https://docs.douheng.cn/docs/v1.0/ops.html) | 检查集群健康、诊断 Pod、保存日志快照并维护节点 |
| [多集群管理](https://docs.douheng.cn/docs/v1.0/multicluster.html) | 接入成员集群，核对连接、节点和项目权限 |
| [容器应用](https://docs.douheng.cn/docs/v1.0/app.html) | 部署工作负载，配置服务、存储和项目访问权限 |
| [离线部署](https://docs.douheng.cn/docs/v1.0/offline.html) | 准备离线制品，使用 Zot 等私有仓库分发镜像 |

## 系统架构

![部署路径与运行时组件](docs/images/architecture-zh.svg)

## 快速安装

运行 `uname -m` 选择架构。x86_64 对应 AMD64，aarch64 对应 ARM64。下载同一目录里的两个压缩包，并将对应校验清单以原始文件形式保存为 `SHA256SUMS`。

| Linux | Kubernetes | KT + DouHeng v1.0.0 | SHA-256 |
| --- | --- | --- | --- |
| Linux AMD64 | v1.36.8 | [Xunlei · sqsf](https://pan.xunlei.com/s/VPA5GbU1sPDZ27cmDMnHt99rA1?pwd=sqsf) | [SHA256SUMS](downloads/amd64/SHA256SUMS) |
| Linux ARM64 | v1.38.0 | [Xunlei · schm](https://pan.xunlei.com/s/VPA5fnxgh9JFoUeO25_f8r_8A1?pwd=schm) | [SHA256SUMS](downloads/arm64/SHA256SUMS) |

ARM64 包含 KT v4.0.0、Prometheus 和 Alertmanager，不含 Grafana 和 OpenSearch。已验证镜像架构、组件校验值和 KT Web 制品识别，尚未完成 ARM64 真机整集群安装。AMD64 为此前的配套工具。

| 当前环境 | 在 KT Web 中选择 | 操作指南 |
| --- | --- | --- |
| 准备了 Linux 主机，尚未安装 Kubernetes | 新建集群 | [从零部署 Kubernetes 和斗衡](https://docs.douheng.cn/docs/v1.0/kt-web.html) |
| 已有可用的 Kubernetes 集群 | 在已有集群上安装斗衡 | [检测集群并复用私有仓库](https://docs.douheng.cn/docs/v1.0/existing.html) |
| 已有斗衡管理端，希望再接入集群 | 进入控制台的多集群管理 | [选择集群接入方式](https://docs.douheng.cn/docs/v1.0/multicluster.html) |

### 启动安装向导

从[下载中心](https://douheng.cn/download/)获取 KT、离线制品和安装包校验清单。请在 Linux 安装机上准备匹配架构的 KT 和配套镜像。离线安装时，将 KT 压缩包、离线制品和校验清单放在同一目录，只解压 KT。ARM64 请将下方文件名替换为 `kt-arm64.tar.gz`。以下示例适用于 AMD64 安装机，使用 root 执行。

```sh
sha256sum -c SHA256SUMS
tar -xzf kt-amd64.tar.gz
chmod +x kt
./kt web --bind 127.0.0.1 --port 9680
```

在安装机浏览器打开 `http://127.0.0.1:9680/`。远程管理时，可在本机执行 `ssh -L 9680:127.0.0.1:9680 root@安装机地址`，保持连接并在本机打开同一地址。

- **新建集群**　选择与制品匹配的 Kubernetes 版本，勾选斗衡，添加节点并校验 SSH。配置镜像仓库、选择离线包并核对 YAML，点击 **安装 Kubernetes 和斗衡**。
- **已有集群**　启动向导前，用 `kubectl config current-context` 和 `kubectl get nodes` 核对目标集群。确认节点就绪后，复用已有私有仓库或配置新仓库。根据镜像准备情况选择是否推送制品，再点击 **安装斗衡**。

### 登录与验收

等待斗衡组件完成校验，点击成功页的 **登录斗衡**。本版全新安装且未指定密码时，默认账号为 `admin`，默认密码为 `P@88w0rd`。请在受信任的管理网络内完成首次登录，立即改密并关闭 KT Web。升级和保留账号重装时沿用原密码。

```sh
kubectl get nodes
kubectl -n douheng-system get deploy,svc
kubectl get pvc -A
```

检查节点是否全部 Ready，确认 API、控制器和控制台的可用副本数符合预期。启用监控后，检查相关 PVC 是否已绑定。详见[安装验收](https://docs.douheng.cn/docs/v1.0/verify.html)和[离线升级说明](RELEASE.md)。

## 源码与贡献

- [API 服务](cmd/ks-apiserver) · [控制器](cmd/controller-manager) · [算力采集](cmd/dh-compute-agent)
- [控制台](https://github.com/douheng/console) · [安装器](https://github.com/douheng/installer) · [核心镜像构建文件](build/Dockerfile.douheng)

提交问题时，请附上斗衡和 Kubernetes 版本、节点架构、复现步骤与脱敏日志。请勿上传 kubeconfig、私钥、令牌或真实登录凭据。

## 上游致谢与许可

斗衡基于 [KubeSphere v3.4.1](https://github.com/kubesphere/kubesphere/tree/v3.4.1) 开发，感谢上游社区及贡献者。部分 API、目录和配置字段保留上游名称以兼容已有集群。

本仓库默认采用 [Apache License 2.0](LICENSE)。[许可范围](LICENSING.md)列明的原创组件适用单独条款，部分历史文件保留原项目名称 PanShu（磐枢）。控制台使用其仓库中列明的 AGPL 条款。

[版权](COPYRIGHT) · [归属声明](NOTICE) · [修改记录](MODIFICATIONS.md) · [第三方来源](THIRD_PARTY_NOTICES.md) · [商业使用](COMMERCIAL.md) · [补充说明](SUPPLEMENT.md) · [品牌使用](TRADEMARK.md)
