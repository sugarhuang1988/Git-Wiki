---
title: "Git Worktree — 多工作目录并行开发"
type: concept
related:
  - "[[git-branching]]"
  - "[[git-stash]]"
  - "[[git-commands-daily]]"
created: 2026-05-23
updated: 2026-05-23
confidence: high
tags:
  - git
  - commands
  - workflow
---

# Git Worktree — 多工作目录并行开发

## 概述

`git worktree` 允许你在同一个仓库中**同时检出多个分支到不同目录**，共享同一个对象数据库。从 Git 2.5 开始成为稳定特性。

**核心理念**：不再需要在分支之间反复切换——你可以同时打开多个终端/编辑器窗口，各自工作在独立的分支上。

---

## 为什么需要 Worktree

| 场景 | 传统做法（无 worktree） | Worktree 方案 |
|:--|:--|:--|
| 同时查看两个分支 | `git stash` → checkout → 看完再回来 | 两个目录，随时切换 |
| 并行开发互不干扰 | 两个独立的 clone（浪费磁盘和网络）| 同一仓库，共享对象存储 |
| 快速修复 Release 分支 | stash 当前工作 → checkout 修复 → 回来 pop | 左侧窗口搞修复，右侧继续开发 |
| 对照 PR 审查 | 需要单独 clone 或复杂 stash 操作 | `git worktree add ../pr-review pr-branch` |

---

## 基本操作

### 添加 Worktree

```bash
# 在指定路径检出新分支
git worktree add ../hotfix release-v1.0

# 基于当前 HEAD 创建新分支并检出
git worktree add ../feature-new -b feature/new-ui

# 检出已有分支
git worktree add ../docs-review docs/update

# 从指定 commit 创建（分离 HEAD）
git worktree add ../experiment abc1234
```

### 列出所有 Worktree

```bash
git worktree list
```

输出示例：
```
E:/project              (bare)
E:/project/main         abc1234 [main]
E:/project/hotfix       def5678 [release-v1.0]
E:/project/experiment   a1b2c3d (detached HEAD)
```

### 移除 Worktree

```bash
git worktree remove ../hotfix
git worktree prune              # 清理已删除 worktree 的残留元数据
```

---

## 内部机制

```
.git/
├── objects/          # 共享对象数据库（所有 worktree 共用）
├── refs/             # 共享引用
├── HEAD              # 主 worktree 的 HEAD
└── worktrees/        # 附加 worktree 的元数据
    ├── hotfix/
    │   ├── HEAD      # 此 worktree 的 HEAD
    │   ├── index     # 此 worktree 的暂存区
    │   └── commondir # 指向主仓库的路径
    └── feature/
        ├── HEAD
        └── index
```

每个 worktree 拥有**独立的 HEAD 和暂存区**，因此可以同时在不同分支上操作而互不干扰。

---

## 高级用法

### 使用 `--detach` 检查历史提交

```bash
git worktree add --detach ../investigate v2.0.0
# 在 investigate 目录中查看 v2.0.0 时的代码状态
```

### 锁定 Worktree

```bash
git worktree lock ../hotfix --reason "不可删除 - 正在测试"
git worktree list              # 看到 [locked]
git worktree unlock ../hotfix
```

锁定防止意外删除。

### Worktree 与 IDE 配合

```bash
# 在一个仓库中管理所有 worktree 目录
git-worktree-dir/
├── main/              # 主 worktree — 日常开发
│   └── src/
├── review/            # 附加 worktree — 代码审查
│   └── src/
└── hotfix/            # 附加 worktree — 紧急修复
    └── src/
```

```bash
# VS Code: 每个 worktree 打开一个新窗口
code ../review
code ../hotfix
```

---

## 使用场景

### 场景 1：紧急热修复 + 功能开发并行

```bash
# 1. 正在 main 开发新功能
# 2. 突然需要修生产 Bug
git worktree add ../hotfix -b hotfix/urgent-login-fix

# 3. 新终端
cd ../hotfix
# ...修复、提交、部署...

# 4. 修复完成后删除 worktree
cd ../main
git worktree remove ../hotfix
```

### 场景 2：PR 代码审查

```bash
# 创建一个 worktree 来审查 PR
git worktree add ../pr-123 pr-branch-name

# 在独立目录中查看代码、运行测试
cd ../pr-123
npm test
# ...审查完成...

# 回到主仓库
cd ../main
git worktree remove ../pr-123
```

### 场景 3：多版本维护

```bash
git worktree add ../v1 v1.0.x
git worktree add ../v2 v2.0.x
git worktree add ../main main
# 三个目录各自独立，同时工作
```

---

## 注意事项

| 问题 | 说明 |
|:--|:--|
| **同一分支冲突** | 不能在两个 worktree 中检出**同一个分支**（Git 会拒绝）|
| **磁盘空间** | 工作目录占用额外空间（代码文件），但对象存储共享 |
| **构建缓存** | 每个 worktree 有自己的 `node_modules/`、`target/` 等 |
| **权限路径** | Worktree 路径中的 Git 钩子从主仓库的 `.git/worktrees/` 读取 |
| **分支删除** | 关联 worktree 的分支不能被删除，除非先移除 worktree |
| **操作系统限制** | Windows 上路径长度、权限问题需要注意 |

## 最佳实践

1. **给 worktree 起描述性的目录名** — `../hotfix-issue-123` 好过 `../tmp1`
2. **用完即删** — `git worktree remove` 保持整洁
3. **不要在主 worktree 中做"不重要"的工作** — 主 worktree 是默认视图，保持清晰
4. **与 `git stash` 配合** — worktree 不是 stash 的替代品，两者互补
5. **定期 `git worktree prune`** — 如果直接删除了 worktree 目录而没有 `remove`
