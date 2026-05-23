---
title: "Git 远程协作"
type: concept
related:
  - "[[git-basics]]"
  - "[[git-branching]]"
  - "[[git-merge-rebase]]"
  - "[[github-pull-request]]"
created: 2026-05-23
updated: 2026-05-23
confidence: high
tags:
  - git
  - workflow
  - collaboration
---

# Git 远程协作

## 远程仓库

远程仓库是托管在网络上的 Git 仓库副本，用于团队成员之间交换提交。

```bash
git remote add origin <url>     # 添加远程仓库
git remote -v                    # 查看远程仓库
git remote remove <name>         # 移除远程
git remote set-url <name> <url>  # 修改远程地址
```

## 常见的远程协议

| 协议 | URL 格式 | 认证方式 | 适用场景 |
|:--|:--|:--|:--|
| HTTPS | `https://github.com/user/repo.git` | 密码/Token | 通用，大多数防火墙允许 |
| SSH | `git@github.com:user/repo.git` | SSH Key | 开发者偏好，无需密码输入 |
| Local | `/path/to/repo.git` | 文件系统 | 本地实验 |

## 数据传输机制

```
本地仓库                   远程仓库
  |                          |
  |—— git push ————————→    |
  |                          |
  |←—— git fetch ————————|   |
  |                          |
  |←—— git pull （fetch + merge）
```

### git fetch
仅从远程下载数据，不合并到工作树。安全，不会丢失本地更改。

```bash
git fetch origin              # 获取所有远程分支
git fetch origin main         # 获取远程 main 分支
git fetch --prune             # 同时删除已失效的远程跟踪分支
```

### git pull
`git fetch` + `git merge FETCH_HEAD` 的组合命令。

```bash
git pull origin main          # 获取并合并远程 main
git pull --rebase             # 获取后变基而非合并（推荐用 rebase 模式）
# 设置默认 pull 模式为 rebase
git config --global pull.rebase true
```

### git push
将本地提交推送到远程仓库。

```bash
git push origin main          # 推送到远程 main
git push -u origin feature    # 推送并设置上游追踪
git push --delete origin feature # 删除远程分支
git push --tags               # 推送标签
```

## 远程跟踪分支

```
refs/remotes/origin/main      # 远程分支的本地镜像
```

当你 `git fetch` 时更新，`git checkout origin/main` 进入**分离 HEAD** 状态。

## 协作工作流

### 1. Fork + PR（开源协作）
```
upstream（上游仓库）
  ↑ Pull Request
origin（你的 Fork）
  ↑ Push
local（本地仓库）
```
详见 [[github-pull-request]]。

### 2. 共享仓库 + 分支
所有协作者直接在同一仓库的不同分支上工作，通过 PR/MR 合并。

### 3. 共享仓库 + 主干开发
协作较少，直接推送到主干（需 CI 保障 + 代码审查）。

## 常见远程协作问题

### 推送被拒绝
原因：远程分支有本地没有的新提交。

```bash
# 方案 A：合并
git pull origin main          # 拉取并合并
git push origin main

# 方案 B：变基（推荐，保持线性历史）
git pull --rebase origin main
git push origin main
```

### 冲突的合并/变基
与常规冲突解决一致：标记 → 解决 → `git add` → `git rebase --continue` 或 `git merge --continue`。

### 已推送提交的修正
> **绝不修正已推送的公共分支。**

```bash
# 如果你非常确定且与团队沟通过：
git push --force-with-lease   # 安全强制推送（检查远程状态）
git push --force              # 危险！无条件覆盖
```
