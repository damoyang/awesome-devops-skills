# Docker 容器化 Skills

本目录收集与 Docker 容器构建、管理、调试和编排相关的 AI Agent Skills。

## Skill 列表

### 1. Docker Essentials（推荐）

- **ClawHub 链接：** [/docker-essentials](https://clawhub.ai/skills/docker-essentials)
- **作者：** @Arnarsson
- **下载量：** 14.9k
- **简介：** Docker 核心命令与工作流参考。涵盖容器生命周期管理、镜像操作、网络配置和调试技巧。这是下载量最高的 Docker Skill，适合作为日常容器操作的基础参考。

### 2. Docker (Essentials + Advanced)

- **ClawHub 链接：** [/docker](https://clawhub.ai/skills/docker)
- **作者：** @ivangdavila
- **下载量：** 4.4k
- **简介：** 从基础到高级的 Docker 全面指南。包括构建安全容器、镜像优化（多阶段构建、层缓存）、网络模式选择和生产级部署模式。适合需要深入理解 Docker 最佳实践的场景。

### 3. Docker Sandbox

- **ClawHub 链接：** [/docker-sandbox](https://clawhub.ai/skills/docker-sandbox)
- **作者：** @gitgoodordietrying
- **下载量：** 3.0k
- **简介：** 创建和管理 Docker 沙箱 VM 环境，为 AI Agent 提供安全的执行环境。适用于需要隔离执行环境的自动化任务。

### 4. Container Debug

- **ClawHub 链接：** [/container-debug](https://clawhub.ai/skills/container-debug)
- **作者：** @gitgoodordietrying
- **下载量：** 2.8k
- **简介：** 专注于调试运行中的 Docker 容器和 Compose 服务。提供系统化的故障排查流程，包括日志分析、进程检查和网络诊断。

### 5. Docker Diag

- **ClawHub 链接：** [/docker-diag](https://clawhub.ai/skills/docker-diag)
- **作者：** @mkrdiop
- **下载量：** 2.3k
- **简介：** Docker 容器高级日志分析工具，使用信号提取技术从大量日志中识别关键问题。

### 6. Docker Ctl

- **ClawHub 链接：** [/docker-ctl](https://clawhub.ai/skills/docker-ctl)
- **作者：** @Xejrax
- **下载量：** 2.3k
- **简介：** 通过 podman 检查容器、日志和镜像。适合使用 podman 作为 Docker 替代方案的环境。

### 7. Docker Compose

- **ClawHub 链接：** [/docker-compose](https://clawhub.ai/skills/docker-compose)
- **作者：** @ivangdavila
- **下载量：** 2.0k
- **简介：** 定义多容器应用的最佳实践。涵盖正确的依赖处理、网络配置、卷管理和环境变量管理。

### 8. Portainer

- **ClawHub 链接：** [/portainer-skill-openclaw](https://clawhub.ai/skills/portainer-skill-openclaw)
- **作者：** @Leventsoft
- **下载量：** 866
- **简介：** Portainer CE 环境和堆栈的综合管理。通过 Web UI 管理 Docker 环境的 Skill。

### 9. Dockerfile Generator

- **ClawHub 链接：** [/dockerfile-generator](https://clawhub.ai/skills/dockerfile-generator)
- **作者：** @HonestQiao
- **下载量：** 201
- **简介：** 自动生成针对各种应用类型（Node.js、Python、Go、Java 等）的优化 Dockerfile。

### 10. Sovereign Docker Wizard

- **ClawHub 链接：** [/sovereign-docker-wizard](https://clawhub.ai/skills/sovereign-docker-wizard)
- **作者：** @ryudi84
- **下载量：** 137
- **简介：** Docker 优化专家。分析现有 Dockerfile 的安全性和性能问题，并提出改进建议。

## 推荐使用场景

| 场景 | 推荐 Skill |
|------|-----------|
| 日常容器操作 | Docker Essentials |
| 生产环境部署 | Docker (Advanced) + Docker Compose |
| 容器故障排查 | Container Debug + Docker Diag |
| Dockerfile 编写 | Dockerfile Generator + Sovereign Docker Wizard |
| 容器管理平台 | Portainer |
