---
title: "Git 工作流模式对比"
type: comparison
related:
  - "[[git-branching]]"
  - "[[git-merge-rebase]]"
  - "[[github-pull-request]]"
created: 2026-05-23
updated: 2026-05-23
confidence: high
tags:
  - git
  - workflow
  - comparison
---

# Git 工作流模式对比

## 三种主流工作流

### 1. Git Flow

| 属性 | 内容 |
|:--|:--|
| 提出者 | Vincent Driessen（2010）|
| 分支数 | 5 类（master/develop/feature/release/hotfix）|
| 复杂度 | 高 |
| 适用 | 有版本发布周期的项目 |

**典型流程**：
```
$ git checkout develop
$ git checkout -b feature/my-feature
# ...开发...
$ git checkout develop
$ git merge feature/my-feature
$ git checkout -b release/v1.2
# ...只修 Bug...
$ git checkout master
$ git merge release/v1.2
$ git tag v1.2
```

### 2. GitHub Flow

| 属性 | 内容 |
|:--|:--|
| 提出者 | GitHub（2011）|
| 分支数 | 2 类（main + feature）|
| 复杂度 | 低 |
| 适用 | 持续部署、Web 应用 |

**规则**：
1. main 始终可部署
2. 创建特性分支
3. 推送分支 + 开 PR
4. 讨论和审查
5. 部署验证
6. 合并到 main

### 3. Trunk-Based Development

| 属性 | 内容 |
|:--|:--|
| 提出者 | Google、Facebook 等实践 |
| 分支数 | 1 类（main/trunk + 极短特性分支）|
| 复杂度 | 极低 |
| 适用 | 成熟团队、高频部署 |

**核心规则**：
- 特性分支存活 < 1 天
- 频繁提交到 trunk
- 使用 Feature Flag 隐藏未完成功能
- 高度自动化测试

## 详细对比

| 维度 | Git Flow | GitHub Flow | Trunk-Based |
|:--|:--|:--|:--|
| **分支数量** | 多（长期 + 短期） | 少（主 + 临时） | 极少（主干）|
| **学习曲线** | 陡 | 平 | 最平 |
| **发布控制** | 强（release 分支） | 弱（依赖 CI/CD）| 中（Feature Flag）|
| **热修复** | 规范（hotfix 分支） | PR 到 main | 直接修复 + Feature Flag |
| **集成频率** | 低（天/周级） | 中（天级）| 高（小时级）|
| **冲突风险** | 高 | 中 | 低 |
| **历史可读性** | 差（多合并节点） | 好 | 最好 |
| **CI/CD 要求** | 低 | 中 | 高 |
| **Feature Flag** | 不需要 | 可选 | **必须** |
| **适用规模** | 大型、正式版本 | 中小团队 | 成熟工程团队 |

## Git Flow 的变体

### 简化 Git Flow
去掉 release 分支，用 tag 替代：
```
main ───────●───────────●───────（tag v1.0, v1.1）
              \         /
develop ───────●───●───●
                \ /
feature ─────────●
```

### 环境分支模式
```
production（生产环境）
staging（预发布环境）
develop（开发环境）
feature/*（功能分支）
```

## CI/合并策略

### Merge Commit
```
  ●───●───● feature
 /         \
●───────────●──────── main
          合并提交保留分支拓扑
```

### Squash Merge
```
  ●───●───● feature
 /
●───────────────── main
          ↑ 压缩为 1 个提交
```

### Rebase Merge
```
  ●───●───● feature → 变基到 main 顶部
 /
●───────────●───●───● main
                ↑ 线性历史
```

## 选型决策树

```
你的项目有版本发布节奏吗？
├── 是 → 使用 Git Flow（或简化版）
└── 否 → 你是……
    ├── 快速迭代/Web 应用 → GitHub Flow
    ├── 微服务/高频部署 → Trunk-Based
    └── 开源项目 → GitHub Flow
```
