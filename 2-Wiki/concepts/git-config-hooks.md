---
title: "Git 配置与钩子系统"
type: concept
related:
  - "[[git-basics]]"
  - "[[git-commands-daily]]"
  - "[[git-merge-rebase]]"
created: 2026-05-23
updated: 2026-05-23
confidence: high
tags:
  - git
  - configuration
  - hooks
  - automation
---

# Git 配置与钩子系统

---

## 一、Git 配置系统

### 配置层级

Git 有三个层级的配置，优先级从高到低：

| 层级 | 文件位置 | 作用域 | 常用配置 |
|:--|:--|:--|:--|
| **Local** | `.git/config` | 当前仓库 | 项目级别的 user.name、remote |
| **Global** | `~/.gitconfig` 或 `~/.config/git/config` | 当前用户 | 用户身份、编辑器、别名 |
| **System** | `/etc/gitconfig` | 整台机器 | 跨用户的默认设置 |

```bash
git config --global user.name "Your Name"
git config --local core.editor "code --wait"
git config --system core.autocrlf input  # 需要管理员权限

# 查看配置
git config --list              # 所有配置（合并显示）
git config --list --show-origin  # 显示每条配置的来源文件
git config user.name           # 查看单个配置值
git config --get-all core.editor  # 查看所有层级的此配置
```

### 核心配置项

#### 身份与协作
```bash
git config --global user.name "Zhang San"
git config --global user.email "zhangsan@example.com"
git config --global user.signingkey "0A1B2C3D"  # GPG 签名密钥
git config --global commit.gpgsign true          # 默认签名所有提交
```

#### 编辑器与终端
```bash
git config --global core.editor "vim"
git config --global core.pager "delta"            # 使用 delta 作为 diff 分页器
git config --global color.ui auto                 # 自动着色输出
```

#### 行为优化
```bash
git config --global pull.rebase true              # pull 默认用 rebase 而非 merge
git config --global push.autoSetupRemote true     # push 时自动设置上游
git config --global init.defaultBranch main       # git init 默认分支名
git config --global core.autocrlf input           # 跨平台换行符处理
git config --global core.ignorecase false         # 大小写敏感
git config --global diff.algorithm histogram      # 更准确的 diff 算法
git config --global merge.conflictstyle zdiff3    # 冲突标记显示三方对比
```

### 别名

```bash
# 常用别名
git config --global alias.st "status -s"
git config --global alias.ci "commit"
git config --global alias.co "checkout"
git config --global alias.br "branch"
git config --global alias.lg "log --graph --oneline --all --decorate"
git config --global alias.df "diff"
git config --global alias.dfc "diff --cached"
git config --global alias.unstage "reset HEAD --"
git config --global alias.last "log -1 HEAD"

# 高级别名
git config --global alias.undo "reset --soft HEAD~1"
git config --global alias.squash "merge --squash"
git config --global alias.contributors "shortlog -sn --no-merges"
```

### 条件配置（IncludeIf）

Git 2.13+ 支持根据条件加载不同配置：

```bash
# ~/.gitconfig
[includeIf "gitdir:~/work/"]
    path = ~/.gitconfig-work

[includeIf "gitdir:~/personal/"]
    path = ~/.gitconfig-personal
```

```bash
# ~/.gitconfig-work
[user]
    name = Zhang San
    email = zhangsan@company.com
```

```bash
# ~/.gitconfig-personal
[user]
    name = San Zhang
    email = san.zhang@gmail.com
```

### gitignore

无需跟踪的文件通过 `.gitignore` 排除：

```bash
# 项目级 .gitignore（推荐提交到仓库）
node_modules/
.env
*.log
dist/
build/
.DS_Store

# 全局 gitignore（不提交）
git config --global core.excludesFile ~/.gitignore_global
```

---

## 二、Git Hooks — 自动化脚本

### 概述

Git Hooks 是在特定 Git 事件发生时自动执行的脚本，存储在 `.git/hooks/` 目录中。默认有 `.sample` 后缀，去掉后缀并设为可执行即可启用。

**支持的脚本语言**：Bash、Python、Ruby、Node.js 等（任意 shebang 可执行文件）。

### 客户端正 Hooks

运行在本地开发者机器上，**可以被绕过**（`--no-verify`）：

| Hook | 触发时机 | 典型用途 |
|:--|:--|:--|
| `pre-commit` | `git commit` 前 | 代码格式化、Lint、检测密钥泄露 |
| `prepare-commit-msg` | 提交消息编辑器打开前 | 自动注入 Issue 号 |
| `commit-msg` | 用户输入提交消息后 | 验证提交消息格式 |
| `post-commit` | `git commit` 后 | 通知、日志 |
| `pre-push` | `git push` 前 | 运行完整测试、安全检查 |
| `pre-rebase` | `git rebase` 前 | 禁止对特定分支 rebase |
| `post-checkout` | `git checkout` 后 | 清理生成文件、更新依赖 |
| `post-merge` | `git merge` 后 | 更新依赖、通知 |

### 服务器端正 Hooks

运行在 Git 服务器上，**不可绕过**，用于强制策略：

| Hook | 触发时机 | 典型用途 |
|:--|:--|:--|
| `pre-receive` | 推送时，更新所有 ref 前 | 拒绝合并冲突标记、强制分支策略 |
| `update` | 推送时，每更新一个 ref 执行一次 | 基于分支的精细权限控制 |
| `post-receive` | 推送完成后 | 触发 CI/CD、通知、部署 |

### 实用 Hook 示例

#### pre-commit：代码格式化 + 密钥检测

```bash
#!/bin/sh
# .git/hooks/pre-commit

# 1. 检测待提交文件中的密钥
FILES=$(git diff --cached --name-only --diff-filter=ACM)
echo "$FILES" | grep -E '\.env|id_rsa|\.pem' >/dev/null 2>&1 && {
    echo "ERROR: Sensitive file detected in commit."
    exit 1
}

# 2. 运行格式化
if command -v prettier >/dev/null 2>&1; then
    npx prettier --write $FILES
    echo "$FILES" | xargs git add  # 重新暂存格式化后的文件
fi

# 3. 检测合并冲突标记
git diff --cached | grep -E '^\+(<<<<<<<|>>>>>>>)' >/dev/null 2>&1 && {
    echo "ERROR: Merge conflict markers detected."
    exit 1
}
exit 0
```

#### commit-msg：验证 Conventional Commits

```bash
#!/bin/sh
# .git/hooks/commit-msg

commit_msg=$(cat "$1")
if ! echo "$commit_msg" | grep -qE "^(feat|fix|docs|style|refactor|test|chore)(\(.+\))?: .+"; then
    echo "ERROR: Commit message must follow Conventional Commits format."
    echo "  e.g., feat(auth): add login page"
    exit 1
fi
exit 0
```

#### pre-push：运行测试

```bash
#!/bin/sh
# .git/hooks/pre-push

echo "Running tests before push..."
npm test
if [ $? -ne 0 ]; then
    echo "ERROR: Tests failed. Push aborted."
    exit 1
fi
exit 0
```

### 团队 Hook 管理

由于 `.git/hooks/` 不被 clone，需要用以下方式共享：

**方式 1：core.hooksPath（推荐，Git 2.9+）**

```bash
# 在仓库根目录创建 .githooks/ 并提交到版本控制
mkdir .githooks
# ...将 hook 脚本放入 .githooks/...

# 每个开发者运行一次
git config core.hooksPath .githooks
```

**方式 2：pre-commit 框架**

[pre-commit](https://pre-commit.com/) 是用 YAML 配置的集中化管理框架：

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: detect-private-key
  - repo: https://github.com/psf/black
    rev: 24.1.0
    hooks:
      - id: black
```

```bash
pip install pre-commit
pre-commit install             # 安装到 .git/hooks/pre-commit
pre-commit run --all-files     # 对所有文件手动运行一次
```

---

## 三、推荐配置模板

```bash
# ~/.gitconfig — 个人推荐配置
[user]
    name = Zhang San
    email = zhangsan@example.com

[init]
    defaultBranch = main

[core]
    editor = code --wait
    autocrlf = input
    ignorecase = false
    excludesfile = ~/.gitignore_global

[pull]
    rebase = true

[push]
    autoSetupRemote = true

[diff]
    algorithm = histogram

[merge]
    conflictstyle = zdiff3

[alias]
    st = status -s
    ci = commit
    co = checkout
    br = branch
    lg = log --graph --oneline --all --decorate
    df = diff
    dfc = diff --cached
    unstage = reset HEAD --
    last = log -1 HEAD
    undo = reset --soft HEAD~1
    squash = merge --squash
    contributors = shortlog -sn --no-merges
```
