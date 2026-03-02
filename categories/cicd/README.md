# CI/CD 持续集成与交付 Skills

本目录收集与 CI/CD 流水线构建、GitHub Actions、GitLab CI 等相关的 AI Agent Skills。

## 概述

CI/CD 是 DevOps 实践的核心环节。本分类收录了 10 个相关 Skill，覆盖从流水线创建、配置生成到故障排查和验证的完整工作流。这些 Skill 主要围绕 GitHub Actions 生态，同时也支持 GitLab CI、CircleCI 等平台。

## Skill 列表

| Skill 名称 | Slug | 简介 | 作者 | 下载量 |
|-----------|------|------|------|--------|
| **GitFlow** | [/gitflow](https://clawhub.ai/skills/gitflow) | 自动监控 GitHub 和 GitLab 的 CI/CD 流水线状态 | @okoddcat | 3.0k |
| **CI/CD Pipeline** | [/cicd-pipeline](https://clawhub.ai/skills/cicd-pipeline) | 使用 GitHub Actions 创建、调试和管理 CI/CD 流水线 | @gitgoodordietrying | 2.5k |
| **CICD Pipeline Generator** | [/cicd-pipeline-generator](https://clawhub.ai/skills/cicd-pipeline-generator) | 生成 GitHub Actions、GitLab CI、CircleCI 配置文件 | @Veeramanikandanr48 | 1.4k |
| **GitHub Actions Troubleshooting** | [/github-actions-troubleshooting](https://clawhub.ai/skills/github-actions-troubleshooting) | 排查 GitHub Actions 工作流故障 | @irook661 | 1.3k |
| **GitHub Action Generator** | [/gh-action-gen](https://clawhub.ai/skills/gh-action-gen) | 从自然语言生成 GitHub Actions 工作流 | @branexp | 727 |
| **CI-CD** | [/ci-cd](https://clawhub.ai/skills/ci-cd) | 跨 Web、移动端和后端应用的构建、测试和部署自动化 | @ivangdavila | 589 |
| **Doctorbot CI Validator** | [/skill-doctorbot-ci-validator](https://clawhub.ai/skills/skill-doctorbot-ci-validator) | 离线验证 GitHub Actions、GitLab CI 工作流 | @bamontejano | 379 |
| **DevOps Bridge** | [/devops-bridge](https://clawhub.ai/skills/devops-bridge) | 统一开发运维桥接：GitHub、CI/CD、Slack、Discord | @ariktulcha | 334 |
| **CI Whisperer** | [/martok9803-ci-whisperer](https://clawhub.ai/skills/martok9803-ci-whisperer) | 分析 GitHub Actions 失败并提出修复建议 | @martok9803 | 259 |
| **GitHub Actions Generator** | [/github-actions-generator](https://clawhub.ai/skills/github-actions-generator) | 生成 GitHub Actions 工作流，支持多种场景 | @Sunshine-del-ux | 0 |

## 推荐工作流

构建一个完整的 CI/CD 工作流，建议按以下顺序组合使用 Skill：

1. **创建流水线：** 使用 CI/CD Pipeline 或 CICD Pipeline Generator 生成初始配置
2. **验证配置：** 使用 Doctorbot CI Validator 离线验证工作流语法
3. **监控状态：** 使用 GitFlow 自动监控流水线执行状态
4. **故障排查：** 使用 GitHub Actions Troubleshooting 或 CI Whisperer 诊断失败原因
5. **通知集成：** 使用 DevOps Bridge 将 CI/CD 状态推送到 Slack/Discord
