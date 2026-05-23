---
title: "GitLab CI/CD"
type: concept
related:
  - "[[gitlab-devops-lifecycle]]"
  - "[[github-actions]]"
  - "[[comparison-gitlab-vs-github]]"
  - "[[ci-cd-fundamentals]]"
  - "[[entity-gitlab-inc]]"
created: 2026-05-23
updated: 2026-05-23
confidence: high
tags:
  - gitlab
  - ci-cd
  - devops
---

# GitLab CI/CD

## 概述

GitLab CI/CD 是 GitLab 内置的持续集成/持续部署系统，无需额外工具即可在 GitLab 仓库内定义完整的构建、测试、部署流水线。

**关键优势**：与 GitLab 仓库原生集成，一个 `.gitlab-ci.yml` 文件定义整个流水线。

## 核心概念

### Pipeline（流水线）

Pipeline 是 CI/CD 的执行单元，由一系列 Stage（阶段）和 Job（作业）组成。

```
Pipeline 触发（Push/MR/定时）
    ↓
  Stage 1: build     ─── Job: compile, Job: lint
    ↓
  Stage 2: test      ─── Job: unit-test, Job: integration-test
    ↓
  Stage 3: deploy    ─── Job: deploy-staging, Job: deploy-prod
```

每个 Stage 中的 Job 并行执行，Stage 之间串行。

### .gitlab-ci.yml 基础结构

```yaml
stages:
  - build
  - test
  - deploy

variables:
  APP_VERSION: "1.0.0"

cache:
  paths:
    - node_modules/

build-job:
  stage: build
  script:
    - npm install
    - npm run build
  artifacts:
    paths:
      - dist/

test-job:
  stage: test
  script:
    - npm test
  coverage: '/TOTAL.*\s+(\d+\.\d+%)/'

deploy-job:
  stage: deploy
  script:
    - deploy-to-prod
  only:
    - main
  environment: production
```

### Runners（运行器）

Runner 是执行 CI/CD Job 的 Agent：

| Runner 类型 | 说明 | 适用场景 |
|:--|:--|:--|
| **GitLab SaaS Runners** | GitLab 提供的共享 Runner | 快速开始，无需运维 |
| **Specific Runners** | 项目专属的自定义 Runner | 需要专用资源或特殊环境 |
| **Group Runners** | 组级别的共享 Runner | 团队共享，节省成本 |

```bash
# 注册一个 GitLab Runner
gitlab-runner register \
  --url https://gitlab.com \
  --registration-token <token> \
  --executor docker \
  --description "Docker Runner"
```

### Job 关键字详解

| 关键字 | 作用 |
|:--|:--|
| `script` | 执行命令 |
| `image` | Docker 镜像 |
| `services` | 辅助容器（如数据库）|
| `artifacts` | Job 产物传递 |
| `cache` | 依赖缓存 |
| `only/except` | 触发条件（旧语法）|
| `rules` | 触发条件（推荐的新语法）|
| `needs` | 跨 Stage 依赖 |
| `when` | 执行时机：`always`/`on_success`/`on_failure`/`manual`|

### Rules（推荐的条件控制）

```yaml
job:
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
      when: always
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: always
    - when: never
```

### Environments（环境管理）

```yaml
deploy-staging:
  stage: deploy
  environment:
    name: staging
    url: https://staging.example.com

deploy-production:
  stage: deploy
  environment:
    name: production
    url: https://example.com
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual  # 需要手动触发
```

## 高级特性

### DAG Pipeline（有向无环图）

使用 `needs` 关键字打破 Stage 约束，创建非线性的执行拓扑：

```yaml
test-a:
  stage: test
  needs: ["build-linux"]

test-b:
  stage: test
  needs: ["build-mac"]

deploy:
  stage: deploy
  needs: ["test-a", "test-b"]
```

### Parent-Child Pipeline（父子流水线）

将 Pipeline 拆分为多个子 Pipeline，适合大型项目：

```yaml
trigger-child:
  trigger:
    include: child-pipeline.yml
    strategy: depend
```

### Multi-Project Pipeline（跨项目流水线）

跨仓库触发流水线，适合微服务架构：

```yaml
trigger-downstream:
  trigger:
    project: my-group/my-service
    branch: main
    strategy: depend
```

## CI/CD 变量（Variables）

| 变量来源 | 层级 | 示例 |
|:--|:--|:--|
| GitLab 预定义 | 系统级 | `CI_COMMIT_SHA`、`CI_PIPELINE_ID` |
| 项目变量 | 项目级 | API Keys、Tokens |
| 组变量 | 组级 | 共享凭证 |
| 实例变量 | 实例级 | 全局配置 |

## 推荐实践

- Pipeline 应快速（< 10 分钟）
- Stage 划分清晰（build → test → deploy）
- 使用 Cache 加速依赖安装
- 敏感信息使用 CI/CD Variables（Masked/Protected）
- MR Pipeline 不做部署操作
- 使用 Merge Trains 合并队列保证主分支稳定
