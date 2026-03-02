# 部署与发布 Skills

本目录收集与应用部署、发布策略、平台部署相关的 AI Agent Skills。

## 概述

应用部署是 DevOps 流程的最后一环，也是最关键的环节之一。本分类收录了 6 个相关 Skill，涵盖通用部署策略、特定平台部署（Vercel、Railway）、自托管部署（Dokploy）和虚拟化部署（ESXi）等场景。

## Skill 列表

| Skill 名称 | Slug | 简介 | 作者 | 下载量 |
|-----------|------|------|------|--------|
| **Vercel Deploy** | [/vercel-deploy](https://clawhub.ai/skills/vercel-deploy) | 部署和管理 Vercel 项目 | @nightfullstar | 2.3k |
| **Dokploy** | [/dokploy](https://clawhub.ai/skills/dokploy) | 管理 Dokploy 部署、项目、应用和域名 | @JoshuaRileyDev | 2.2k |
| **Deploy** | [/deploy](https://clawhub.ai/skills/deploy) | 可靠的应用交付：CI/CD、回滚策略和零停机部署模式 | @ivangdavila | 915 |
| **Railway Deploy** | [/railway-deploy](https://clawhub.ai/skills/railway-deploy) | 部署到 Railway 平台 | @dbanys | 662 |
| **ESXi Debian Deploy** | [/openbot-esxi](https://clawhub.ai/skills/openbot-esxi) | VMware ESXi 8 上的零接触 Debian 13 VM 部署 | @cepheiden | 279 |
| **Deploy Pilot** | [/clawhub-skill-deploy-pilot](https://clawhub.ai/skills/clawhub-skill-deploy-pilot) | 自动化版本化 Docker Compose 和 LXC 部署，支持健康检查和蓝绿更新 | @mariusfit | 84 |

## 推荐使用场景

| 场景 | 推荐 Skill |
|------|-----------|
| 前端/Serverless 部署 | Vercel Deploy |
| 自托管应用部署 | Dokploy + Deploy Pilot |
| 通用部署策略 | Deploy |
| 快速原型部署 | Railway Deploy |
| 虚拟化环境部署 | ESXi Debian Deploy |
