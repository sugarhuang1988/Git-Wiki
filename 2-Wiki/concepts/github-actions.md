---
title: "GitHub Actions"
type: concept
related:
  - "[[github-pull-request]]"
  - "[[github-ecosystem]]"
  - "[[gitlab-ci-cd]]"
  - "[[comparison-gitlab-vs-github]]"
  - "[[ci-cd-fundamentals]]"
  - "[[entity-github-inc]]"
created: 2026-05-23
updated: 2026-05-23
confidence: high
tags:
  - github
  - ci-cd
  - devops
---

# GitHub Actions

## 概述

GitHub Actions 是 GitHub 内置的自动化平台，基于**事件驱动**架构，可以执行 CI/CD、自动化工作流、代码生成等任务。

**关键优势**：庞大的 Marketplace 生态，与 GitHub 深度集成，社区贡献的 Action 丰富。

## 核心概念

### Workflow（工作流）

Workflow 是一个可配置的自动化流程，由一个或多个 Job 组成。

```
Workflow 触发（Push/PR/Issue/Schedule）
    ↓
  Job 1（build） → Job 2（test） → Job 3（deploy）
    ↓                 ↓
  Step: checkout    Step: run tests
  Step: install
  Step: build
```

### 目录结构

Workflow 文件存储在仓库的 `.github/workflows/` 目录下，YAML 格式：

```
.github/workflows/
├── ci.yml              # CI 工作流
├── deploy.yml          # 部署工作流
├── lint.yml            # Lint 检查
└── release.yml         # 发布工作流
```

### Workflow 基础结构

```yaml
name: CI Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  NODE_VERSION: "18"

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}

      - run: npm ci

      - run: npm run build

      - uses: actions/upload-artifact@v4
        with:
          name: build-output
          path: dist/

  test:
    needs: build
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm test
```

### Event（事件）

Workflow 的触发来源：

| 事件 | 触发时机 |
|:--|:--|
| `push` | 代码推送 |
| `pull_request` | PR 操作（open/sync/closed）|
| `schedule` | 定时触发（cron 表达式）|
| `workflow_dispatch` | 手动触发 |
| `release` | 发布 Release |
| `issues` | Issue 操作 |
| `workflow_call` | 被其他 Workflow 调用 |

### Runner（运行器）

| Runner 类型 | 说明 | 费用 |
|:--|:--|:--|
| **GitHub-hosted** | GitHub 提供的虚拟机 | 免费额度后付费 |
| **Self-hosted** | 自定义运行环境 | 自运维 |
| **Larger Runners** | 更高配置的托管 Runner | 按配置付费 |

支持的 OS：Ubuntu、Windows、macOS（同时支持 ARM）。

## 关键特性

### Matrix Build（矩阵构建）

```yaml
jobs:
  test:
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest]
        node: [16, 18, 20]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
      - run: npm test
```

### Reusable Workflows（可重用工作流）

```yaml
# 被调用方 .github/workflows/reusable-ci.yml
on:
  workflow_call:
    inputs:
      node-version:
        required: true
        type: string

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "Building with Node ${{ inputs.node-version }}"

# 调用方
jobs:
  call-ci:
    uses: ./.github/workflows/reusable-ci.yml
    with:
      node-version: "18"
```

### Environments（环境管理）

```yaml
deploy-prod:
  environment:
    name: production
    url: https://example.com
  runs-on: ubuntu-latest
  steps:
    - run: deploy
```

环境支持：**审批门**（Required Reviewers）、**保护规则**（分支限制）。

### OIDC（OpenID Connect）

用于向云服务商（AWS/Azure/GCP）做无需存储凭据的认证：

```yaml
jobs:
  deploy-aws:
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456:role/my-role
          aws-region: us-east-1
```

##  Marketplace

超过 20,000 个社区贡献的 Action：

| 常用 Action | 用途 |
|:--|:--|
| `actions/checkout` | 检出代码 |
| `actions/setup-node` | 安装 Node.js |
| `docker/login-action` | Docker 登录 |
| `actions/cache` | 依赖缓存 |
| `actions/upload-artifact` / `download-artifact` | 产物传递 |
| `github/codeql-action` | 代码安全分析 |

## 免费额度（GitHub.com）

| 产品 | 免费额度/月 |
|:--|:--|
| 公共仓库 | 无限制（免费）|
| 私有仓库（Free 计划） | 2,000 分钟/月 |
| 私有仓库（Team 计划） | 3,000 分钟/月 |
| 私有仓库（Enterprise 计划） | 50,000 分钟/月 |
