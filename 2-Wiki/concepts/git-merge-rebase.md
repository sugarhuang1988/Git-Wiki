---
title: "Git 合并与变基"
type: concept
related:
  - "[[git-basics]]"
  - "[[git-branching]]"
  - "[[git-remote]]"
created: 2026-05-23
updated: 2026-05-23
confidence: high
tags:
  - git
  - workflow
---

# Git 合并与变基

## 合并操作

### git merge

将两个分支的历史合并，创建**合并提交**（Merge Commit）。

```bash
git checkout main
git merge feature
# 创建一个新的合并提交，有两个父提交
```

**三种合并策略**：

| 策略 | 触发条件 | 行为 |
|:--|:--|:--|
| Fast-Forward | 目标分支没有新提交 | 直接移动指针，不创建新提交 |
| Recursive | 两个分支都有新提交 | 创建三方合并提交 |
| Octopus | 合并多个分支 | 多父提交合并 |

**GitHub 的三种合并选项**：
1. **Create a merge commit**：保留完整分支历史
2. **Squash and merge**：将特性分支压缩为 1 个提交
3. **Rebase and merge**：变基后 Fast-Forward

### 冲突解决

当两个分支修改了同一文件的同一区域时产生冲突：

```bash
# 标记冲突文件
git status        # 看到 "both modified"
git diff          # 查看冲突细节

# 解决后
git add <file>    # 标记已解决
git commit        # 完成合并（或 git merge --continue）

# 或中止合并
git merge --abort
```

冲突标记格式：
```
<<<<<<< HEAD
当前分支的内容
=======
合并分支的内容
>>>>>>> feature
```

## 变基操作

### git rebase

将当前分支的提交"移植"到目标分支的顶端，创建线性历史。

```bash
# 变基
git checkout feature
git rebase main
# feature 的提交被重新应用到 main 的最新提交之上

# 交互式变基
git rebase -i HEAD~3   # 修改最近 3 个提交
```

交互式变基可用操作：

| 命令 | 含义 | 场景 |
|:--|:--|:--|
| `pick` | 保留此提交 | 默认操作 |
| `reword` | 修改提交消息 | 修复拼写错误 |
| `edit` | 修改提交内容或消息 | 拆分或修改提交 |
| `squash` | 合并到上一个提交 | 合并 WIP 提交 |
| `fixup` | 合并到上一个提交（丢弃消息） | 丢弃不重要的提交 |
| `drop` | 删除此提交 | 移除不需要的更改 |

## Merge vs Rebase 对比

| 维度 | Merge | Rebase |
|:--|:--|:--|
| 历史 | 保留完整分支拓扑 | 创建线性历史 |
| 可追溯性 | 明确看到何时合并了哪个分支 | 丢失分支边界 |
| 冲突处理 | 一次解决所有冲突 | 逐提交解决冲突 |
| 安全性 | 安全、非破坏性 | 破坏性（重写提交） |
| 适用场景 | 公共分支、已推送的提交 | 本地未推送的提交、整理历史 |

## 黄金法则

> **永远不要对已推送到远程的公共分支执行变基**

## Cherry-Pick

从其他分支挑拣特定提交到当前分支：

```bash
git cherry-pick <commit-hash>
git cherry-pick A..B    # 范围挑选
git cherry-pick --continue  # 解决冲突后继续
```

**适用场景**：
- 将热修复移植到多个发布分支
- 从一个分支挑选特定功能到另一个分支
- 撤消某次提交的改动（cherry-pick 其逆提交）

## Revert vs Reset

| 操作 | 作用 | 安全性 |
|:--|:--|:--|
| `git revert <commit>` | 创建新提交来撤销旧提交的更改 | 安全，不重写历史 |
| `git reset --soft <commit>` | 回退到某次提交，更改留在暂存区 | 破坏性 |
| `git reset --mixed <commit>` | 回退到某次提交，更改留在工作树 | 破坏性 |
| `git reset --hard <commit>` | 丢弃所有更改 | 最危险 |
