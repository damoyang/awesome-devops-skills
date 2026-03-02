# Awesome DevOps & Ops Skills Collection

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Skills Count](https://img.shields.io/badge/Skills-80%2B-blue.svg)]()
[![Last Updated](https://img.shields.io/badge/Updated-2026--03-green.svg)]()

> 从 [ClawHub](https://clawhub.ai) 等 Skill 聚合平台精选的运维与 DevOps 相关 AI Agent Skills 合集。涵盖容器化、编排、CI/CD、基础设施即代码、监控、安全等核心领域。

## 目录

- [项目简介](#项目简介)
- [Skill 分类总览](#skill-分类总览)
- [Docker 容器化](#-docker-容器化)
- [Kubernetes 编排](#-kubernetes-编排)
- [CI/CD 持续集成与交付](#-cicd-持续集成与交付)
- [Terraform / IaC 基础设施即代码](#-terraform--iac-基础设施即代码)
- [监控与可观测性](#-监控与可观测性)
- [SSH 与远程管理](#-ssh-与远程管理)
- [云平台 (AWS/Azure/GCP)](#-云平台-awsazuregcp)
- [Linux 服务器与 Web 服务](#-linux-服务器与-web-服务)
- [部署与发布](#-部署与发布)
- [安全运维](#-安全运维)
- [Ansible 自动化](#-ansible-自动化)
- [DevOps 综合](#-devops-综合)
- [如何使用](#如何使用)
- [贡献指南](#贡献指南)
- [许可证](#许可证)

## 项目简介

本项目系统性地收集和整理了来自 [ClawHub](https://clawhub.ai) 平台的运维（Ops）和 DevOps 相关 AI Agent Skills。这些 Skills 可以被 AI Agent（如 OpenClaw/Manus 等）加载使用，帮助运维工程师和 DevOps 团队自动化日常工作流程。

**数据来源：** [ClawHub.ai](https://clawhub.ai) — 一个基于 OpenClaw 项目的 Skill 聚合与分享平台

**收集时间：** 2026 年 3 月

**收录标准：**
- 与运维、DevOps、基础设施管理直接相关
- 在 ClawHub 平台上有一定下载量或实用价值
- 安全扫描通过（VirusTotal Benign）
- 功能描述清晰，具备实际可用性

## Skill 分类总览

| 分类 | Skill 数量 | 代表性 Skill | 最高下载量 |
|------|-----------|-------------|-----------|
| Docker 容器化 | 10 | Docker Essentials | 14.9k |
| Kubernetes 编排 | 12 | Kubernetes | 4.7k |
| CI/CD 持续集成 | 10 | GitFlow | 3.0k |
| Terraform / IaC | 6 | Infrastructure as Code | 2.2k |
| 监控与可观测性 | 7 | Uptime Kuma | 3.1k |
| SSH 与远程管理 | 7 | SSH Essentials | 5.2k |
| 云平台 | 8 | AWS Infra | 3.4k |
| Linux 服务器 | 5 | Linux | 1.4k |
| 部署与发布 | 6 | Dokploy | 2.2k |
| 安全运维 | 4 | Security Monitor | 4.6k |
| Ansible 自动化 | 1 | Ansible | 838 |
| DevOps 综合 | 11 | GitFlow | 3.0k |
| **合计** | **80+** | | |

---

## 🐳 Docker 容器化

与 Docker 容器构建、管理、调试和编排相关的 Skills。

| Skill 名称 | Slug | 简介 | 作者 | 下载量 |
|-----------|------|------|------|--------|
| **Docker Essentials** | [/docker-essentials](https://clawhub.ai/skills/docker-essentials) | Docker 核心命令与工作流，容器管理、镜像操作和调试 | @Arnarsson | 14.9k |
| **Docker (Essentials + Advanced)** | [/docker](https://clawhub.ai/skills/docker) | 构建、保护和部署 Docker 容器，镜像优化、网络和生产级模式 | @ivangdavila | 4.4k |
| **Docker Sandbox** | [/docker-sandbox](https://clawhub.ai/skills/docker-sandbox) | 创建和管理 Docker 沙箱 VM 环境，用于安全的 Agent 执行 | @gitgoodordietrying | 3.0k |
| **Container Debug** | [/container-debug](https://clawhub.ai/skills/container-debug) | 调试运行中的 Docker 容器和 Compose 服务 | @gitgoodordietrying | 2.8k |
| **Docker Diag** | [/docker-diag](https://clawhub.ai/skills/docker-diag) | Docker 容器高级日志分析，使用信号提取技术 | @mkrdiop | 2.3k |
| **Docker Ctl** | [/docker-ctl](https://clawhub.ai/skills/docker-ctl) | 通过 podman 检查容器、日志和镜像 | @Xejrax | 2.3k |
| **Docker Compose** | [/docker-compose](https://clawhub.ai/skills/docker-compose) | 定义多容器应用，正确处理依赖、网络和卷管理 | @ivangdavila | 2.0k |
| **Portainer** | [/portainer-skill-openclaw](https://clawhub.ai/skills/portainer-skill-openclaw) | Portainer CE 环境和堆栈的综合管理 | @Leventsoft | 866 |
| **Dockerfile Generator** | [/dockerfile-generator](https://clawhub.ai/skills/dockerfile-generator) | 自动生成针对各种应用类型的优化 Dockerfile | @HonestQiao | 201 |
| **Sovereign Docker Wizard** | [/sovereign-docker-wizard](https://clawhub.ai/skills/sovereign-docker-wizard) | Docker 优化专家，分析 Dockerfile 的安全性和性能 | @ryudi84 | 137 |

> 📖 详细说明请参阅 [categories/docker/README.md](categories/docker/README.md)

---

## ☸️ Kubernetes 编排

与 Kubernetes 集群管理、编排、自动扩缩和备份相关的 Skills。

| Skill 名称 | Slug | 简介 | 作者 | 下载量 |
|-----------|------|------|------|--------|
| **Kubernetes** | [/kubernetes](https://clawhub.ai/skills/kubernetes) | 全面的 K8s/OpenShift 集群管理，涵盖运维、故障排查、清单生成、安全和 GitOps | @kcns008 | 4.7k |
| **kubectl** | [/kubectl](https://clawhub.ai/skills/kubectl) | 通过 kubectl 命令执行和管理 Kubernetes 集群 | @ddevaal | 2.5k |
| **K8s Browser** | [/k8s-browser](https://clawhub.ai/skills/k8s-browser) | Kubernetes 仪表板和 Web UI 的浏览器自动化 | @rohitg00 | 1.8k |
| **K8s Multi-cluster** | [/k8-multicluster](https://clawhub.ai/skills/k8-multicluster) | 管理多个 Kubernetes 集群，切换上下文，执行跨集群操作 | @rohitg00 | 1.7k |
| **K8s Autoscaling** | [/k8-autoscaling](https://clawhub.ai/skills/k8-autoscaling) | 配置 Kubernetes 自动扩缩：HPA、VPA 和 KEDA | @rohitg00 | 1.6k |
| **K8s Certs** | [/k8s-certs](https://clawhub.ai/skills/k8s-certs) | 使用 cert-manager 管理 Kubernetes 证书 | @rohitg00 | 1.6k |
| **K8s Backup** | [/k8s-backup](https://clawhub.ai/skills/k8s-backup) | 使用 Velero 进行 Kubernetes 备份和恢复 | @rohitg00 | 1.5k |
| **Kubernetes DevOps** | [/kubernetes-devops](https://clawhub.ai/skills/kubernetes-devops) | K8s 清单生成：Deployments、StatefulSets、CronJobs、Services 等 | @wpank | 957 |
| **K8s Best Practices** | [/k8s](https://clawhub.ai/skills/k8s) | 避免常见 K8s 错误：资源限制、探针配置、选择器不匹配、RBAC 陷阱 | @ivangdavila | 791 |
| **Kube-Medic** | [/kube-medic](https://clawhub.ai/skills/kube-medic) | Kubernetes 集群分诊与诊断，AI 驱动的事件分诊 | @tkuehn1 | 450 |
| **Docker to K8s** | [/neo-docker-to-k8s-manifests](https://clawhub.ai/skills/neo-docker-to-k8s-manifests) | 从 Dockerfile 和 docker-compose 自动生成优化的 K8s 部署清单 | @kn79f9mnwqefn4a | 166 |
| **Ops MCP Server** | [/ops-mcp-server](https://clawhub.ai/skills/ops-mcp-server) | 通过 MCP 接口查询可观测性数据，涵盖 K8s 事件、Prometheus 指标、ES | @shaowenchen | 48 |

> 📖 详细说明请参阅 [categories/kubernetes/README.md](categories/kubernetes/README.md)

---

## 🔄 CI/CD 持续集成与交付

与 CI/CD 流水线构建、GitHub Actions、GitLab CI 等相关的 Skills。

| Skill 名称 | Slug | 简介 | 作者 | 下载量 |
|-----------|------|------|------|--------|
| **GitFlow** | [/gitflow](https://clawhub.ai/skills/gitflow) | 自动监控 GitHub 和 GitLab 的 CI/CD 流水线状态 | @okoddcat | 3.0k |
| **CI/CD Pipeline** | [/cicd-pipeline](https://clawhub.ai/skills/cicd-pipeline) | 使用 GitHub Actions 创建、调试和管理 CI/CD 流水线 | @gitgoodordietrying | 2.5k |
| **CICD Pipeline Generator** | [/cicd-pipeline-generator](https://clawhub.ai/skills/cicd-pipeline-generator) | 生成 GitHub Actions、GitLab CI、CircleCI 配置文件 | @Veeramanikandanr48 | 1.4k |
| **GitHub Actions Troubleshooting** | [/github-actions-troubleshooting](https://clawhub.ai/skills/github-actions-troubleshooting) | 排查 GitHub Actions 工作流故障 | @irook661 | 1.3k |
| **GitHub Action Generator** | [/gh-action-gen](https://clawhub.ai/skills/gh-action-gen) | 从自然语言生成 GitHub Actions 工作流 | @branexp | 727 |
| **CI-CD** | [/ci-cd](https://clawhub.ai/skills/ci-cd) | 跨 Web、移动端和后端应用的构建、测试和部署自动化 | @ivangdavila | 589 |
| **Doctorbot CI Validator** | [/skill-doctorbot-ci-validator](https://clawhub.ai/skills/skill-doctorbot-ci-validator) | 离线验证 GitHub Actions、GitLab CI 工作流 | @bamontejano | 379 |
| **CI Whisperer** | [/martok9803-ci-whisperer](https://clawhub.ai/skills/martok9803-ci-whisperer) | 分析 GitHub Actions 失败并提出修复建议 | @martok9803 | 259 |
| **GitHub Actions Generator** | [/github-actions-generator](https://clawhub.ai/skills/github-actions-generator) | 生成 GitHub Actions 工作流，支持 CI/CD、测试、部署等多种场景 | @Sunshine-del-ux | 0 |
| **DevOps Bridge** | [/devops-bridge](https://clawhub.ai/skills/devops-bridge) | 统一开发运维桥接：GitHub、CI/CD、Slack、Discord 和 Issue 追踪 | @ariktulcha | 334 |

> 📖 详细说明请参阅 [categories/cicd/README.md](categories/cicd/README.md)

---

## 🏗️ Terraform / IaC 基础设施即代码

与 Terraform、CloudFormation、Pulumi 等基础设施即代码工具相关的 Skills。

| Skill 名称 | Slug | 简介 | 作者 | 下载量 |
|-----------|------|------|------|--------|
| **Infrastructure as Code** | [/infra-as-code](https://clawhub.ai/skills/infra-as-code) | 使用代码定义和管理云基础设施（Terraform、CloudFormation、Pulumi） | @gitgoodordietrying | 2.2k |
| **Terraform Engineer** | [/terraform-engineer](https://clawhub.ai/skills/terraform-engineer) | Terraform 跨 AWS、Azure、GCP 的模块开发、状态管理、Provider 配置 | @Veeramanikandanr48 | 2.1k |
| **Terraform** | [/terraform](https://clawhub.ai/skills/terraform) | 避免常见 Terraform 错误：状态损坏、count vs for_each、生命周期陷阱 | @ivangdavila | 1.0k |
| **TF Plan Review** | [/tf-plan-review](https://clawhub.ai/skills/tf-plan-review) | 在 apply 前分析 Terraform 计划的风险 | @tkuehnl | 257 |
| **TF Module Generator** | [/neo-tf-module-generator](https://clawhub.ai/skills/neo-tf-module-generator) | 从现有云基础设施资源自动生成 Terraform 模块 | @kn79f9mnwqefn4a | 158 |
| **Terraform AI Skills** | [/terraform-ai-skills](https://clawhub.ai/skills/terraform-ai-skills) | 大规模批量管理 Terraform 模块 | @anmolnagpal | 25 |

> 📖 详细说明请参阅 [categories/terraform-iac/README.md](categories/terraform-iac/README.md)

---

## 📊 监控与可观测性

与系统监控、告警、可观测性平台相关的 Skills。

| Skill 名称 | Slug | 简介 | 作者 | 下载量 |
|-----------|------|------|------|--------|
| **Uptime Kuma** | [/uptime-kuma](https://clawhub.ai/skills/uptime-kuma) | 与 Uptime Kuma 监控服务器交互 | @mSarheed | 3.1k |
| **Monitoring** | [/monitoring](https://clawhub.ai/skills/monitoring) | 为应用和基础设施设置可观测性：指标、日志、追踪和告警 | @ivangdavila | 1.3k |
| **Server Health Agent** | [/server-health-agent](https://clawhub.ai/skills/server-health-agent) | 监控 VPS 和服务器健康指标：CPU、RAM、磁盘和 Docker 容器状态 | @sanjay-gthb | 316 |
| **Self Monitor** | [/self-monitor](https://clawhub.ai/skills/self-monitor) | 主动自我监控基础设施、服务和健康状态 | @suryast | 277 |
| **SLA Monitor** | [/sla-monitor](https://clawhub.ai/skills/sla-monitor) | 为 AI Agent 和服务设置 SLA 监控和正常运行时间跟踪 | @1kalin | 160 |
| **Infra Watchdog** | [/infra-watchdog](https://clawhub.ai/skills/infra-watchdog) | 自托管基础设施监控：HTTP、TCP、SSL、磁盘、内存、负载、Docker、DNS | @mariusfit | 110 |
| **Auto Monitor** | [/auto-monitor](https://clawhub.ai/skills/auto-monitor) | 主动监控系统状态，定期检查服务器健康 | @xaiohuangningde | 91 |

> 📖 详细说明请参阅 [categories/monitoring/README.md](categories/monitoring/README.md)

---

## 🔑 SSH 与远程管理

与 SSH 连接、隧道、远程服务器管理相关的 Skills。

| Skill 名称 | Slug | 简介 | 作者 | 下载量 |
|-----------|------|------|------|--------|
| **SSH Essentials** | [/ssh-essentials](https://clawhub.ai/skills/ssh-essentials) | SSH 核心命令：安全远程访问、密钥管理、隧道和文件传输 | @Arnarsson | 5.2k |
| **SSH Tunnel** | [/ssh-tunnel](https://clawhub.ai/skills/ssh-tunnel) | SSH 隧道、端口转发和远程访问模式 | @gitgoodordietrying | 2.8k |
| **SSH Exec** | [/ssh-exec](https://clawhub.ai/skills/ssh-exec) | 通过 SSH 在远程 Tailscale 节点上运行单条命令 | @Xejrax | 2.4k |
| **Windows Remote** | [/windows-remote](https://clawhub.ai/skills/windows-remote) | 通过 SSH 控制远程 Windows 机器 | @xiaoyaner0201 | 1.4k |
| **MCP SSH Manager** | [/mcp-ssh-manager](https://clawhub.ai/skills/mcp-ssh-manager) | 通过 SSH 进行远程服务器管理，强调会话复用和工作目录组织 | @iMaxTomas | 1.2k |
| **Security Monitor Deploy** | [/security-monitor-deploy](https://clawhub.ai/skills/security-monitor-deploy) | OpenClaw 部署的综合安全审计 | @aiwithabidi | 305 |
| **Rssh2** | [/rssh2](https://clawhub.ai/skills/rssh2) | SSH 远程自动化工具：会话管理、隧道、文件传输 | @YKaiXu | 53 |

> 📖 详细说明请参阅 [categories/ssh-remote/README.md](categories/ssh-remote/README.md)

---

## ☁️ 云平台 (AWS/Azure/GCP)

与 AWS、Azure、GCP 等主流云平台管理相关的 Skills。

| Skill 名称 | Slug | 简介 | 作者 | 下载量 |
|-----------|------|------|------|--------|
| **AWS Infra** | [/aws-infra](https://clawhub.ai/skills/aws-infra) | 基于聊天的 AWS 基础设施助手，使用 AWS CLI | @bmdhodl | 3.4k |
| **AWS** | [/aws](https://clawhub.ai/skills/aws) | 架构、部署和优化 AWS 基础设施 | @ivangdavila | 1.3k |
| **Azure DevOps** | [/azure-devops](https://clawhub.ai/skills/azure-devops) | 列出 Azure DevOps 项目、仓库和分支，创建 PR，管理工作项 | @PALs-Software | 644 |
| **AWS Cost Optimizer** | [/sovereign-aws-cost-optimizer](https://clawhub.ai/skills/sovereign-aws-cost-optimizer) | 分析 AWS 基础设施以寻找成本节约机会 | @ryudi84 | 192 |
| **AWS CloudWatch** | [/aws-cloud-watch](https://clawhub.ai/skills/aws-cloud-watch) | 查询 AWS CloudWatch 指标（ECS/EC2/RDS） | @delbertheihei | 43 |
| **Spend Analyzer** | [/spend-analyzer](https://clawhub.ai/skills/spend-analyzer) | 分析 AWS 成本与使用报告 | @anmolnagpal | 25 |
| **IAM Policy Auditor** | [/iam-policy-auditor](https://clawhub.ai/skills/iam-policy-auditor) | 审计 AWS IAM 策略的过度授权问题 | @anmolnagpal | 24 |
| **Compliance Analyzer** | [/compliance-analyzer](https://clawhub.ai/skills/compliance-analyzer) | 将 AWS 环境映射到 CIS、SOC 2、HIPAA 或 PCI-DSS 控制框架 | @anmolnagpal | 12 |

> 📖 详细说明请参阅 [categories/cloud-platforms/README.md](categories/cloud-platforms/README.md)

---

## 🐧 Linux 服务器与 Web 服务

与 Linux 系统管理、Nginx 配置、服务器加固相关的 Skills。

| Skill 名称 | Slug | 简介 | 作者 | 下载量 |
|-----------|------|------|------|--------|
| **Linux** | [/linux](https://clawhub.ai/skills/linux) | 操作 Linux 系统，避免权限陷阱、静默失败和常见管理错误 | @ivangdavila | 1.4k |
| **Nginx Config Creator** | [/nginx-config-creator](https://clawhub.ai/skills/nginx-config-creator) | 创建 Nginx/OpenResty 反向代理配置 | @xieyuanqing | 1.3k |
| **Nginx** | [/nginx](https://clawhub.ai/skills/nginx) | 配置 Nginx 反向代理、负载均衡、SSL 终端 | @ivangdavila | 1.2k |
| **Host Hardening** | [/server-host-hardening](https://clawhub.ai/skills/server-host-hardening) | 加固 Linux 服务器：SSH 密钥认证、UFW 防火墙、fail2ban | @ppiankov | 59 |
| **Nginx Proxy Manager** | [/nginx-proxy-manager](https://clawhub.ai/skills/nginx-proxy-manager) | 管理 Nginx Proxy Manager 的反向代理和 SSL | @mw-slc | 27 |

> 📖 详细说明请参阅 [categories/linux-server/README.md](categories/linux-server/README.md)

---

## 🚀 部署与发布

与应用部署、发布策略、平台部署相关的 Skills。

| Skill 名称 | Slug | 简介 | 作者 | 下载量 |
|-----------|------|------|------|--------|
| **Vercel Deploy** | [/vercel-deploy](https://clawhub.ai/skills/vercel-deploy) | 部署和管理 Vercel 项目 | @nightfullstar | 2.3k |
| **Dokploy** | [/dokploy](https://clawhub.ai/skills/dokploy) | 管理 Dokploy 部署、项目、应用和域名 | @JoshuaRileyDev | 2.2k |
| **Deploy** | [/deploy](https://clawhub.ai/skills/deploy) | 可靠的应用交付：CI/CD、回滚策略和零停机部署模式 | @ivangdavila | 915 |
| **Railway Deploy** | [/railway-deploy](https://clawhub.ai/skills/railway-deploy) | 部署到 Railway 平台 | @dbanys | 662 |
| **ESXi Debian Deploy** | [/openbot-esxi](https://clawhub.ai/skills/openbot-esxi) | VMware ESXi 8 上的零接触 Debian 13 VM 部署 | @cepheiden | 279 |
| **Deploy Pilot** | [/clawhub-skill-deploy-pilot](https://clawhub.ai/skills/clawhub-skill-deploy-pilot) | 自动化版本化 Docker Compose 和 LXC 部署，支持健康检查和蓝绿更新 | @mariusfit | 84 |

> 📖 详细说明请参阅 [categories/deployment/README.md](categories/deployment/README.md)

---

## 🛡️ 安全运维

与安全审计、漏洞扫描、合规检查相关的 Skills。

| Skill 名称 | Slug | 简介 | 作者 | 下载量 |
|-----------|------|------|------|--------|
| **Security Monitor** | [/security-monitor](https://clawhub.ai/skills/security-monitor) | 实时安全监控，检测入侵、异常 API 调用和凭证使用模式 | @chandrasekar-r | 4.6k |
| **CISO** | [/ciso](https://clawhub.ai/skills/ciso) | 领导安全工作：基础设施审计、漏洞分诊、合规跟踪 | @ivangdavila | 374 |
| **Agent Security Ops** | [/agent-security-ops](https://clawhub.ai/skills/agent-security-ops) | Pre-commit 钩子 + 10 点扫描 + Cron 监控 | @TheAgentWire | 272 |
| **Government Cybersecurity** | [/gov-cybersecurity](https://clawhub.ai/skills/gov-cybersecurity) | CVE 漏洞查询（NIST NVD、CISA KEV、EPSS 评分） | @martc03 | 62 |

> 📖 详细说明请参阅 [categories/security/README.md](categories/security/README.md)

---

## ⚙️ Ansible 自动化

与 Ansible 配置管理和自动化相关的 Skills。

| Skill 名称 | Slug | 简介 | 作者 | 下载量 |
|-----------|------|------|------|--------|
| **Ansible** | [/ansible](https://clawhub.ai/skills/ansible) | 避免常见 Ansible 错误：YAML 语法陷阱、变量优先级、幂等性失败和 Handler 陷阱 | @ivangdavila | 838 |

> 📖 详细说明请参阅 [categories/ansible-automation/README.md](categories/ansible-automation/README.md)

---

## 🔧 DevOps 综合

综合性的 DevOps Skills，覆盖多个领域。

| Skill 名称 | Slug | 简介 | 作者 | 下载量 |
|-----------|------|------|------|--------|
| **GitFlow** | [/gitflow](https://clawhub.ai/skills/gitflow) | 自动监控 GitHub 和 GitLab 的 CI/CD 流水线状态 | @okoddcat | 3.0k |
| **Senior DevOps** | [/senior-devops](https://clawhub.ai/skills/senior-devops) | 综合 DevOps：CI/CD、基础设施自动化、容器化和云平台 | @alirezarezvani | 2.9k |
| **DevOps** | [/devops](https://clawhub.ai/skills/devops) | 自动化部署、管理基础设施和构建可靠的 CI/CD 流水线 | @ivangdavila | 1.8k |
| **Azure DevOps** | [/azure-devops](https://clawhub.ai/skills/azure-devops) | Azure DevOps 项目、仓库和分支管理 | @PALs-Software | 644 |
| **Evolve** | [/evolve](https://clawhub.ai/skills/evolve) | 本地 DevOps/自治 Skill，带安全护栏的演化循环 | @Delkoman88 | 466 |
| **DevOps Bridge** | [/devops-bridge](https://clawhub.ai/skills/devops-bridge) | 统一开发运维桥接：GitHub、CI/CD、Slack、Discord | @ariktulcha | 334 |
| **Server Health Agent** | [/server-health-agent](https://clawhub.ai/skills/server-health-agent) | 监控 VPS 和服务器健康指标 | @sanjay-gthb | 316 |
| **Cloud DevOps** | [/cloud-devops](https://clawhub.ai/skills/cloud-devops) | DevOps 和云工程师：K8s、Terraform、CI/CD、可观测性、Linux 管理 | @0xameer | 279 |
| **Zadig DevOps** | [/zadig](https://clawhub.ai/skills/zadig) | Zadig DevOps 平台 API 客户端 | @lilianzhu | 105 |
| **Boss** | [/boss-skill](https://clawhub.ai/skills/boss-skill) | BMAD 全自动项目编排 Skill，从需求到部署的完整研发流水线 | @echoVic | 102 |
| **God Mode Skill** | [/god-mode-skill](https://clawhub.ai/skills/god-mode-skill) | 多项目跟踪：GitHub/Azure DevOps | @wetzja04-dot | 51 |

> 📖 详细说明请参阅 [categories/devops-general/README.md](categories/devops-general/README.md)

---

## 如何使用

### 在 OpenClaw/Manus 中安装 Skill

1. 访问 [ClawHub](https://clawhub.ai) 并登录
2. 搜索目标 Skill 名称或 Slug
3. 点击 "Download zip" 下载 Skill 包
4. 将 Skill 导入到你的 AI Agent 环境中

### 快速查找

- **按场景查找：** 根据上方分类目录，找到对应领域的 Skill 列表
- **按下载量排序：** 每个分类表格中的 Skill 已按下载量降序排列
- **查看详情：** 点击 Slug 链接可直接跳转到 ClawHub 上的 Skill 详情页

### 推荐组合

| 场景 | 推荐 Skill 组合 |
|------|----------------|
| **容器化微服务部署** | Docker Essentials + Kubernetes + CI/CD Pipeline + Deploy |
| **AWS 云原生运维** | AWS Infra + Terraform Engineer + Monitoring + SSH Essentials |
| **安全加固** | Host Hardening + Security Monitor + CISO + Linux |
| **GitOps 工作流** | GitFlow + CI/CD Pipeline + Kubernetes + Docker Compose |
| **全栈 DevOps** | Senior DevOps + Docker + Kubernetes + Terraform + Monitoring |

---

## 贡献指南

欢迎提交 Pull Request 来补充更多优质的运维和 DevOps 相关 Skills！

### 提交规范

1. Fork 本仓库
2. 在对应分类目录下添加 Skill 信息
3. 更新主 README.md 中的对应表格
4. 提交 PR 并附上 Skill 的 ClawHub 链接

### Skill 信息格式

```markdown
| **Skill 名称** | [/slug](https://clawhub.ai/skills/slug) | 简要描述 | @作者 | 下载量 |
```

---

## 许可证

本项目采用 [MIT License](LICENSE) 开源协议。

**声明：** 本项目仅收集和整理公开可用的 Skill 信息。各 Skill 的版权和许可证归其原作者所有。使用前请查阅各 Skill 的具体许可条款。

---

<p align="center">
  <i>数据来源：<a href="https://clawhub.ai">ClawHub.ai</a> | 最后更新：2026 年 3 月</i>
</p>
