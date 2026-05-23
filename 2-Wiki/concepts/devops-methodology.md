---
title: "DevOps 方法论"
type: concept
related:
  - "[[gitlab-devops-lifecycle]]"
  - "[[ci-cd-fundamentals]]"
  - "[[comparison-gitlab-vs-github]]"
  - "[[gitlab-ci-cd]]"
  - "[[github-actions]]"
created: 2026-05-23
updated: 2026-05-23
confidence: high
tags:
  - devops
  - methodology
---

# DevOps 方法论

## 什么是 DevOps

DevOps 是 Development（开发）和 Operations（运维）的合成词，核心是通过文化、实践和工具的组合，实现软件的高频、可靠交付。

## 核心原则（CALMS 框架）

| 原则 | 含义 | 实践 |
|:--|:--|:--|
| **Culture**（文化）| 协作文化，打破开发/运维壁垒 | 共享责任、共同目标 |
| **Automation**（自动化）| 自动化一切重复性工作 | CI/CD、IaC、自动测试 |
| **Lean**（精益）| 消除浪费，优化价值流 | 减少等待、小批量交付 |
| **Measurement**（度量）| 用数据驱动决策 | DORA 指标、监控告警 |
| **Sharing**（共享）| 知识共享和跨团队协作 | ChatOps、文档、复盘 |

## 三大核心实践

### 1. 持续交付（Continuous Delivery）

详见 [[ci-cd-fundamentals]]。

### 2. 基础设施即代码（IaC）

| 工具 | 类型 | 声明式/命令式 |
|:--|:--|:--|
| Terraform | 云资源编排 | 声明式 |
| Ansible | 配置管理 | 命令式 |
| Pulumi | 云资源编排 | 声明式（通用编程语言）|
| Helm | Kubernetes 包管理 | 模板化声明式 |

### 3. 监控与可观测性

| 维度 | 工具 | 用途 |
|:--|:--|:--|
| 日志 | ELK/Loki | 集中式日志分析 |
| 指标 | Prometheus | 时序指标收集 |
| 链路追踪 | Jaeger/Tempo | 请求全链路追踪 |
| 告警 | Alertmanager/PagerDuty | 事件通知 |

## DORA 指标

DevOps 的核心度量指标：

| 指标 | Elite | High | Medium | Low |
|:--|:--|:--|:--|:--|
| 部署频率 | 多次/天 | 周-月 | 月-季度 | < 季度 |
| 变更前置时间 | < 1 小时 | < 1 天 | 周-月 | > 月 |
| 变更失败率 | < 5% | < 10% | < 15% | > 30% |
| MTTR（恢复时间）| < 1 小时 | < 1 天 | < 1 天 | > 周 |

## GitLab/GitHub 与 DevOps

- **GitLab**：原生全生命周期覆盖（Plan → Monitor），是"一体化 DevOps"的典型代表
- **GitHub**：以代码协作为中心，通过 Actions + Marketplace 生态实现 DevOps
