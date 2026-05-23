---
title: "CI/CD 基础概念"
type: concept
related:
  - "[[gitlab-ci-cd]]"
  - "[[github-actions]]"
  - "[[devops-methodology]]"
created: 2026-05-23
updated: 2026-05-23
confidence: high
tags:
  - ci-cd
  - devops
---

# CI/CD 基础概念

## 什么是 CI/CD

CI/CD（持续集成/持续交付）是软件开发的核心实践，通过自动化构建、测试和部署流水线来加速交付。

### CI（持续集成）

**定义**：开发者频繁（每天多次）将代码合并到主干，每次合并都通过自动化构建和测试验证。

**核心实践**：
- 频繁提交到主干分支
- 自动化构建验证
- 自动化测试套件
- 快速反馈（< 10 分钟）

**价值**：
- 早期发现集成问题
- 减少分支冲突
- 降低合并风险
- 提供快速反馈循环

### CD（持续交付/持续部署）

**持续交付**（Continuous Delivery）：代码通过 CI 后，自动部署到类生产环境，随时可以手动发布到生产。

**持续部署**（Continuous Deployment）：代码通过 CI 后，自动部署到生产环境——无需人工干预。

| 阶段 | CI | 持续交付 | 持续部署 |
|:--|:--|:--|:--|
| 构建 | 自动 | 自动 | 自动 |
| 测试 | 自动 | 自动 | 自动 |
| 部署到预发布 | 手动 | 自动 | 自动 |
| 部署到生产 | 手动 | 手动批准 | 自动 |

## 流水线（Pipeline）基本架构

```
代码提交
    ↓
检出代码 (Checkout)
    ↓
安装依赖 (Install)
    ↓
代码检查 (Lint/Format) ─── 静态分析
    ↓
编译/构建 (Build)
    ↓
单元测试 (Unit Test) ──── 快速反馈
    ↓
集成测试 (Integration Test)
    ↓
安全扫描 (Security Scan) ── SAST/DAST
    ↓
构建镜像/打包
    ↓
部署到 Staging
    ↓
验收测试 (E2E)
    ↓
部署到生产
```

## Pipeline 核心要素

| 要素 | 说明 | GitLab 术语 | GitHub 术语 |
|:--|:--|:--|:--|
| 触发条件 | 何时运行 | Trigger/Event | Event |
| 阶段 | 顺序执行的步骤组 | Stage | - |
| 作业 | 单个执行任务 | Job | Job |
| 步骤 | 作业内的命令 | Script | Step |
| 运行器 | 执行环境 | Runner | Runner |
| 产物 | 作业产生的文件 | Artifacts | Artifacts |
| 缓存 | 加速依赖安装 | Cache | Cache |

## 质量门（Quality Gates）

Pipeline 中的关键检查点：

| 门禁 | 作用 | 常见工具 |
|:--|:--|:--|
| Lint | 代码风格 | ESLint, RuboCop, Black |
| 类型检查 | 类型安全 | TypeScript, mypy |
| 单元测试 | 功能正确 | Jest, pytest, JUnit |
| 代码覆盖率 | 测试覆盖度 | Istanbul, Codecov |
| 安全扫描 | 漏洞检测 | CodeQL, SonarQube |
| 构建验证 | 编译通过 | 各语言编译器 |

## 关键指标

| 指标 | 说明 | 目标 |
|:--|:--|:--|
| Pipeline 时长 | 一次 Pipeline 运行时间 | < 10 分钟 |
| 构建频率 | 每天推送次数 | 多次/天 |
| 失败率 | Pipeline 失败占比 | < 5% |
| MTTR | 平均修复时间 | < 1 小时 |
| 部署频率 | 每天部署次数 | 越高越好 |
