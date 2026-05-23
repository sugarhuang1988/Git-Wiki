---
title: "Git 分支策略"
type: concept
related:
  - "[[git-basics]]"
  - "[[git-merge-rebase]]"
  - "[[comparison-git-workflows]]"
  - "[[github-pull-request]]"
created: 2026-05-23
updated: 2026-05-23
confidence: high
tags:
  - git
  - workflow
  - branching
---

# Git 分支策略

## 分支的本质

Git 的分支本质上是一个指向某次提交的**可移动指针**。创建分支就是创建一个新的指针，切换分支就是切换 HEAD 指向。

```bash
# 分支操作
git branch <name>       # 创建分支
git checkout <name>     # 切换分支
git switch <name>       # 切换分支（Git 2.23+ 新语法）
git merge <branch>      # 合并分支到当前分支
git branch -d <name>    # 删除已合并的分支
```

## 主流分支策略对比

详见 [[comparison-git-workflows]]。

### 1. Git Flow（经典）

由 Vincent Driessen 在 2010 年提出，适合有版本发布周期的项目。

```
master ────●─────────●─────────●─── 发布分支
              \       / \       /
develop ──────●───●───●───●───●─── 开发主线
                \ /
feature/xxx ─────●              功能分支
                           \ /
hotfix/xxx ────────────────●    修复分支
```

- `master`：生产就绪代码
- `develop`：集成的开发主线
- `feature/*`：新功能开发
- `release/*`：发布准备（只修 Bug）
- `hotfix/*`：紧急生产修复

**优点**：结构清晰，适合发布周期明确的项目
**缺点**：复杂，分支历史混乱，持续交付/部署场景下不适用

### 2. GitHub Flow（简约）

GitHub 推荐的简化工作流，适合持续部署。

```
main ──────●───────────●───────────●───
              \        / \        /
feature-1 ─────●──────    ●──────      
                          feature-2
```

- `main`：始终可部署
- 特性分支 → PR → Code Review → Merge

**优点**：极其简单，适合持续部署
**缺点**：没有发布/环境控制，不适合有版本发布需求的项目

### 3. Trunk-Based Development（主干开发）

小团队高频合并到主干，特性分支存活时间短（<1天）。

```
main ─────●──●──●──●●──●──●──●─── 直接提交或短分支
                \/
        ────────●                 超短特性分支（几小时）
```

**核心规则**：特性分支存活不超过一天，频繁集成
**适用**：成熟团队、微服务架构、高自动化测试覆盖

**优点**：最少合并冲突、最高集成频率
**缺点**：需要严格的自动化测试保障，不适合大型不成熟团队

## 分支策略选型建议

| 场景 | 推荐策略 | 原因 |
|:--|:--|:--|
| 开源项目 | GitHub Flow | 简单、PR 驱动的协作 |
| 企业版本发布 | Git Flow | 多版本并行维护 |
| SaaS/持续部署 | GitHub Flow 或 Trunk-Based | 快速迭代上线 |
| 移动 App 发版 | Git Flow（简化版） | 需要版本控制与热修复 |
| 微服务团队 | Trunk-Based | 高频率小批量集成 |

## 保护分支（Protected Branches）

GitLab 和 GitHub 都支持对关键分支设置保护规则：

- 禁止直接 Push
- 要求 PR/MR 审批
- 要求 CI/CD 通过
- 要求线性历史（禁止 Merge Commit）
- 要求签名提交
