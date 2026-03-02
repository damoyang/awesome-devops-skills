# Kubernetes 编排 Skills

本目录收集与 Kubernetes 集群管理、编排、自动扩缩和备份相关的 AI Agent Skills。

## 概述

Kubernetes 是当前容器编排的事实标准，本分类收录了 12 个相关 Skill，涵盖从基础的 kubectl 操作到高级的多集群管理、自动扩缩、证书管理和备份恢复等场景。其中 @rohitg00 贡献了一系列专注于特定 K8s 功能的 Skill，形成了完整的 Kubernetes 运维工具链。

## Skill 列表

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

## 推荐使用场景

| 场景 | 推荐 Skill |
|------|-----------|
| 集群日常运维 | Kubernetes + kubectl |
| 多集群管理 | K8s Multi-cluster |
| 自动扩缩配置 | K8s Autoscaling |
| 备份与灾难恢复 | K8s Backup |
| 清单生成 | Kubernetes DevOps + Docker to K8s |
| 故障诊断 | Kube-Medic + K8s Best Practices |
| 证书管理 | K8s Certs |

## 核心 Skill 亮点：Kubernetes (/kubernetes)

该 Skill 是本分类中功能最全面的，由 @kcns008 开发，包含以下核心功能模块：

**集群运维：** 节点管理、集群升级（AKS/EKS/GKE/OpenShift）、Velero 备份恢复。

**故障排查：** Pod 状态解读、调试命令、网络故障排查、存储问题诊断。

**清单生成：** 生产级 Deployment 模板、Service & Ingress、NetworkPolicy、RBAC 配置。

**安全审计：** Pod 安全标准、RBAC 审计、镜像扫描、Secret 管理。

**GitOps：** ArgoCD 应用同步、Flux 配置、Kustomize 叠加、Helm Chart 管理。

该 Skill 附带 6 个实用脚本：`cluster-health-check.sh`、`pre-upgrade-check.sh`、`argocd-app-sync.sh`、`node-maintenance.sh`、`security-audit.sh` 和 `generate-manifest.sh`。
