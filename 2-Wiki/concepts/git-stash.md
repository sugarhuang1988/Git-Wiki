---
title: "Git Stash — 临时保存工作现场"
type: concept
related:
  - "[[git-commands-daily]]"
  - "[[git-branching]]"
  - "[[git-merge-rebase]]"
created: 2026-05-23
updated: 2026-05-23
confidence: high
tags:
  - git
  - commands
  - workflow
---

# Git Stash — 临时保存工作现场

## 概述

`git stash` 用于临时保存工作目录和暂存区的未提交更改，恢复到干净的工作状态。当你需要切换分支处理紧急事务但不想提交半成品代码时，stash 是最佳工具。

---

## 基本操作

### 保存当前更改

```bash
git stash                    # 保存当前更改（只保存已跟踪文件）
git stash push -m "消息"     # 带消息的保存（推荐）
git stash -u                 # 同时保存未跟踪文件（--include-untracked）
git stash -a                 # 同时保存被 gitignore 忽略的文件（--all）
git stash --keep-index       # 只保存工作树更改，暂存区不变
```

### 恢复更改

```bash
git stash pop                # 恢复最近一次 stash 并从列表中移除
git stash apply              # 恢复但不从列表中移除
git stash apply stash@{2}   # 恢复指定的 stash
```

**推荐用 `apply` 而非 `pop`**：如果 `pop` 遇到冲突不会删除 stash，容易造成混乱。使用 `apply` + 手动确认后 `drop` 更安全。

### 管理 Stash 列表

```bash
git stash list               # 查看所有 stash
# stash@{0}: On feature-x: WIP: add login form
# stash@{1}: On main: fix: typo in readme

git stash show               # 查看最近 stash 的文件变更
git stash show -p            # 查看最近 stash 的完整 diff
git stash drop stash@{1}     # 删除指定 stash
git stash clear              # 清空所有 stash（不可恢复！）
```

---

## 高级用法

### 从 Stash 创建新分支

```bash
git stash branch <new-branch-name>
```

在应用 stash 时遇到冲突的最佳解决方案——基于 stash 创建时的 commit 创建分支并应用 stash，解决冲突后在合适时机合并。

### 部分 Stash

只暂存特定文件：

```bash
git stash push -m "只暂存 src 目录" -- src/
git stash push -m "排除 node_modules" -- :/ ':!node_modules'
```

### 交互式分块 Stash

```bash
git stash -p                 # 交互式选择要暂存的块
```

类似 `git add -p`，但反过来——选择哪些更改要 stash 而非暂存。

### 暂存区保留

```bash
git stash --keep-index       # stash 工作树更改，保留暂存区内容
```

适用于：你已暂存了格式化/重构的更改，但还有实验性修改不想提交的场景。

---

## 使用场景

### 场景 1：紧急修复 Bug

```bash
# 正在开发新功能，突然需要修一个紧急 Bug
git stash push -m "WIP: user auth feature"

# 切换到 main 分支修 Bug
git checkout main
git pull
# ...修 Bug、提交...

# 回到开发分支
git checkout feature
git stash pop
```

### 场景 2：拉取远程更新前

```bash
# 本地有未提交的更改，但需要 git pull
git stash push -m "before pull"
git pull --rebase
git stash pop
```

### 场景 3：试用不同方案

```bash
# 方案 A 写到一半，想试试方案 B
git stash push -m "approach A"
# ...尝试方案 B...
git stash push -m "approach B"
# ...都不满意，回到 A
git stash pop stash@{1}     # 按索引恢复
```

---

## 注意事项

| 注意事项 | 说明 |
|:--|:--|
| **Stash 是本地数据** | 不会随 push 传输到远程仓库 |
| **Stash 不是备份** | 长期存储请使用分支或提交 |
| **Stash 按栈管理** | 后进先出（LIFO），建议用名称标记 |
| **冲突处理** | `apply`/`pop` 可能产生冲突，需要手动解决 |
| **Drop 不可恢复** | `clear` 会清空所有 stash，除非有 reflog |

## 最佳实践

1. **始终使用 `-m` 标记 stash** — 不标记的消息默认为 "WIP on <branch>"，一段时间后完全无法辨认
2. **stash 生命周期 < 1 天** — 超过一天的 stash 应该转为分支或 commit
3. **用 `git stash branch` 处理冲突** — 这是解决 stash 冲突最优雅的方式
4. **优先用临时提交而非 stash** — 对于>1小时的临时切换，创建一个 WIP commit 更安全
