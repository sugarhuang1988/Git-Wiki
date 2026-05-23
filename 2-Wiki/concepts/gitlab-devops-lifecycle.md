---
title: "GitLab DevOps 生命周期"
type: concept
related:
  - "[[gitlab-ci-cd]]"
  - "[[comparison-gitlab-vs-github]]"
  - "[[ci-cd-fundamentals]]"
  - "[[entity-gitlab-inc]]"
created: 2026-05-23
updated: 2026-05-23
confidence: high
tags:
  - gitlab
  - devops
---

# GitLab DevOps 生命周期

## GitLab 的核心理念

GitLab 的愿景是**单一应用覆盖整个 DevOps 生命周期**（从 Plan 到 Monitor），与 GitHub（以代码托管为中心 + 生态集成）形成鲜明对比。

## 完整生命周期

```
Plan → Create → Verify → Package → Release → Configure → Monitor → Defend
 │                                                                │
 └────────────────────── Manage & Secure ────────────────────────┘
```

### 1️⃣ Plan（规划）
- **Epics & Issues**：大型功能/需求的层级管理
- **Milestones**：按版本/时间线组织 Issue
- **Weight**：工作量估算
- **Roadmaps**：高层级时间线视图
- **Group-level Issue Board**：跨项目 Issue 管理

### 2️⃣ Create（编码）
- **Web IDE**：浏览器内的代码编辑器
- **Code Review**：Merge Request + 内联评论 + 建议修改
- **Code Suggestions**：AI 辅助代码建议（GitLab Duo）
- **Snippets**：代码片段分享
- **Web Editor**：快速在线编辑

### 3️⃣ Verify（验证）
- **CI/CD Pipelines**（详见 [[gitlab-ci-cd]]）
- **Merge Request Pipelines**：MR 时自动验证
- **Code Quality**：静态分析报告
- **Security Scanning**：SAST/DAST/Secret Detection
- **Browser Performance Testing**：前端性能测试

### 4️⃣ Package（打包）
- **Container Registry**：Docker 镜像仓库
- **Package Registry**：通用包管理（npm/Maven/PyPI 等）
- **Helm Chart Registry**：Kubernetes Helm Charts

### 5️⃣ Release（发布）
- **Release Pages**：发布说明
- **Deployments**：部署历史和环境追踪
- **Canary Deployments**：金丝雀发布
- **Feature Flags**：功能开关
- **Auto Deploy**：自动部署到 Kubernetes

### 6️⃣ Configure（配置）
- **Auto DevOps**：自动检测语言和框架并生成 Pipeline
- **Kubernetes Integration**：集群管理
- **Terraform Integration**：IaC 集成
- **GitLab Agent for Kubernetes**（KAS）：安全的集群连接

### 7️⃣ Monitor（监控）
- **Metrics**：应用性能指标
- **Logs**：日志查看（内置日志浏览器）
- **Error Tracking**：Sentry 集成
- **Incident Management**：告警 → 追踪 → 复盘
- **Status Page**：服务状态页

### 8️⃣ Defend（安全）
- **Container Scanning**：容器镜像漏洞扫描
- **SAST**：静态应用安全测试
- **DAST**：动态应用安全测试
- **Secret Detection**：密钥泄露检测
- **Dependency Scanning**：依赖漏洞扫描
- **Security Dashboard**：安全状态总览

### Manage（管理）
- **Group & Subgroup**：组织层级管理
- **Member Management**：权限控制（Guest → Owner）
- **Audit Events**：审计日志
- **Compliance**：合规管理框架

## vs 传统工具链

| 维度 | GitLab DevOps 生命周期 | 传统工具链 |
|:--|:--|:--|
| 集成度 | 单一应用覆盖全部阶段 | 多个工具拼凑 |
| 数据流 | 原生集成，无缝传递 | 各工具间需要手动/API 同步 |
| 运维成本 | 一个平台 | 维护多个系统 |
| 切换成本 | 高（绑定平台） | 低（模块化替换） |
| 最佳场景 | 完整 DevOps 转型 | 已有成熟工具链 |

## GitLab 版本与部署方式

| 版本 | 部署方式 | 适用场景 |
|:--|:--|:--|
| **GitLab.com** | SaaS（GitLab 托管） | 小团队、快速开始 |
| **Self-Managed** | 自行安装部署 | 企业、合规要求 |
| **GitLab Dedicated** | 单租户 SaaS | 大型企业、严格合规 |

Self-Managed 安装方式：
- Omnibus Package（推荐）
- Helm Chart（Kubernetes）
- Docker
- Source（不推荐）
