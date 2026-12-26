# EFAK-AI (Eagle For Apache Kafka - AI Enhanced)

[![Version](https://img.shields.io/badge/version-6.0.0-blue.svg)](https://github.com/smartloli/EFAK)
[![Java](https://img.shields.io/badge/Java-17-orange.svg)](https://openjdk.org/projects/jdk/17/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.5-green.svg)](https://spring.io/projects/spring-boot)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)

## 项目简介

**EFAK-AI** 是一款开源的 Apache Kafka 监控与管理平台，支持在同一控制台管理多个集群，查看 Broker 状态、读写耗时和消费积压。

当消息出现积压时，你可以按主题对比各消费组的进度，结合分区偏移量定位积压，并通过 AI 助手分析可能的原因。创建主题、修改配置、增加分区和删除主题均需另一位管理员审批后才能执行。

[控制台使用示例](docs/FEATURE_PREVIEW.md) · [部署指南](docs/DEPLOY.md) · [多节点运维](docs/OPERATIONS.md) · [前端维护](docs/FRONTEND-ARCHITECTURE.md) · [设计规范](docs/DESIGN.md)

![EFAK v6.0.0 仪表盘，展示 3 台在线 Broker、6 个主题、48 个分区和 5 个消费组](efak-web/src/main/resources/imgs/dashboard.png)

## v6.0.0 更新日志

- **控制台**：使用 Vue 3 重构登录页和控制台，支持恢复上次访问的集群和模块。
- **监控分析**：仪表盘展示 Broker 在线率和读写耗时，支持按主题对比消费组积压。
- **智能诊断**：可通过 AI 助手查询集群指标，为外部工具按集群配置 MCP 密钥权限。
- **变更审批**：创建主题、修改配置、增加分区和删除主题均需另一位管理员审批。
- **安装部署**：提供 `.run` 一键安装包和 `.tar.gz` 压缩包，支持 Docker 和本地部署。
- **账号安全**：新安装时，使用默认密码首次登录须先改密。升级保留已有账号和密码。

## 用安装包启动

下载单文件安装器 `efak-ai-6.0.0.run`。在已启动 Docker 的 Linux、macOS 或 WSL2 终端中，进入下载目录执行

```bash
bash efak-ai-6.0.0.run
```

安装器会校验并解压到当前目录的 `efak-ai-6.0.0/`，生成数据库凭据，通过 Docker Compose v2 启动 MySQL、Redis 和控制台。首次启动需要下载镜像。宿主机无需安装 Java、Node.js 或 Maven。

服务就绪后打开终端显示的网址。默认使用 [本机 8080 端口](http://127.0.0.1:8080)，首次安装遇到冲突会依次尝试 8081 至 8099。新建空库默认用户名和密码均为 `admin`，首次登录必须设置新密码。已有账号继续使用原密码。

下载的是 `.tar.gz` 压缩包时，可解压后进入安装目录执行 `./install.sh`。两种发行格式任选其一。

忘记密码时可使用[管理员密码重置工具](docs/OPERATIONS.md#管理员密码重置)。

默认只允许本机访问。如需固定端口，首次安装可用 `EFAK_PORT=18080 bash efak-ai-6.0.0.run`。进入安装目录后，使用 `docker compose logs -f app` 查看日志，`docker compose stop` 停止服务。保留 `.env`、`config/` 和数据卷。

**已有 MySQL 和 Redis** 的环境可直接使用 Java 17。按[部署指南](docs/DEPLOY.md)配置连接，在解压目录执行 `./install.sh --local`。应用启动时会在指定库中建表并执行尚未应用的升级脚本，无需手工导入 SQL。

## 接入第一个集群

1. 首次改密后重新登录会进入「集群设置」。填写 Broker 地址、Kafka 端口和 JMX 端口。后续从左下角用户菜单进入，只有管理员可以修改。
2. 打开「任务调度」，按需启用采集任务。新安装的任务默认停用。先确认执行记录里有一次成功采集，再查看图表。
3. 在顶部切换集群。下次从首页登录时，控制台会恢复该账号上次访问的集群和模块。

基本监控无需配置模型。需要助手诊断时，在「配置管理」中添加模型并测试连接。外部工具使用单独的 [MCP 密钥](docs/FEATURE_PREVIEW.md#给外部工具授权)。申请人不能审批自己的工单，请预先安排另一位管理员。

## 从源码构建

开发约定见[后端维护指南](docs/BACKEND-ARCHITECTURE.md)、[Java 命名规范](docs/JAVA-NAMING.md)和[前端维护指南](docs/FRONTEND-ARCHITECTURE.md)。

准备 JDK 17、Maven、Node.js 22.13 以上版本及 npm，在仓库根目录执行以下命令。第一条生成安装包，第二条运行模块测试。

```bash
bash build-package.sh
mvn -pl efak-web -am test
```

Vue 3 负责渲染登录页和控制台。Maven 会构建 [efak-ui](efak-ui) 并将静态文件打入 JAR。运行安装包不需要 Node.js。单文件安装器生成在 `dist/`，压缩包生成在仓库根目录，两者均有对应的 SHA-256 校验文件。多节点共用 MySQL 和 Redis，每个进程使用唯一的 `EFAK_NODE_ID`。增加采集节点前请先读[分片与扩容说明](docs/OPERATIONS.md)。

[反馈问题](https://github.com/smartloli/EFAK-AI/issues)时请附版本、部署方式和脱敏日志。请勿上传初始密码、密钥或完整连接配置。

Copyright © 2027 Mr.SmartLoli
