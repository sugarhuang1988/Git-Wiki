---
title: "Git 日常命令深度指南"
type: concept
related:
  - "[[git-basics]]"
  - "[[git-merge-rebase]]"
  - "[[git-remote]]"
  - "[[git-stash]]"
created: 2026-05-23
updated: 2026-05-23
confidence: high
tags:
  - git
  - commands
  - workflow
---

# Git 日常命令深度指南

## 概述

本文覆盖 Git 日常使用中最频繁的命令群体，包括 `status`、`add`、`commit`、`log`、`diff`、`clean` 等。这些命令构成了开发者每日与 Git 交互的主体。

---

## git status — 查看工作树状态

```bash
git status                    # 标准输出
git status -s                 # 短格式（--short）
git status -b                 # 显示分支信息
git status --ignored          # 包含被忽略的文件
```

**短格式输出解读**：
```
M  README.md        # 已暂存（ staged ）
 M file2.md         # 已修改未暂存（ modified, not staged ）
?? newfile.md       # 未跟踪（ untracked ）
!! .env             # 被 gitignore 忽略
```

每行两字符：**第一列** = 暂存区状态，**第二列** = 工作树状态。

---

## git add — 精确暂存

```bash
git add <file>                # 暂存单个文件
git add .                     # 暂存所有更改（慎用）
git add -p <file>             # 交互式分块暂存（patch mode）
git add -i                    # 交互式暂存界面
git add --update              # 只暂存已跟踪文件的修改（-u）
git add --intent-to-add       # 跟踪新文件但不暂存内容（-N）
```

### git add -p（交互式分块暂存）

将文件的修改拆分为多个"块"（hunk），逐个决定是否暂存：

```
*** Hunk 1 ***
@@ -10,7 +10,7 @@ def process(data):
     result = transform(data)
-    old_approach(result)
+    new_approach(result)
Stage this hunk [y,n,q,a,d,s,e,?]?
```

| 命令 | 含义 |
|:--|:--|
| `y` | 暂存此块 |
| `n` | 跳过此块 |
| `s` | 拆分此块为更小块 |
| `e` | 手动编辑此块 |
| `q` | 退出，不再处理后续块 |

这是实现"一个提交只做一件事"的**核心工具**。

---

## git commit — 创建提交

```bash
git commit -m "message"       # 内联提交消息
git commit                    # 使用编辑器写消息
git commit -a -m "msg"        # 暂存所有已跟踪文件 + 提交（跳过 add）
git commit --amend            # 修改最近一次提交（消息或内容）
git commit --amend --no-edit  # 修改内容，不修改消息
git commit --allow-empty      # 创建空提交（触发 CI 等场景）
```

### Conventional Commits 规范

推荐的提交消息格式：

```
<type>(<scope>): <subject>

<body>

<footer>
```

| Type | 含义 |
|:--|:--|
| `feat` | 新功能 |
| `fix` | Bug 修复 |
| `docs` | 文档变更 |
| `style` | 代码格式（不影响功能）|
| `refactor` | 重构 |
| `test` | 测试 |
| `chore` | 构建/工具变更 |

```bash
git commit -m "feat(auth): add OAuth2 login flow"
git commit -m "fix(api): handle null response in user endpoint"
```

---

## git log — 查看提交历史

### 基础用法

```bash
git log                       # 完整历史
git log --oneline             # 一行一个提交
git log --graph               # ASCII 图形显示分支拓扑
git log -n 5                  # 最近 5 条
git log --since="2026-01-01"  # 日期过滤
git log --author="name"       # 作者过滤
git log --grep="fix"          # 提交消息搜索
git log <file>                # 某个文件的历史
```

### 高级格式

```bash
# 自定义输出格式
git log --pretty=format:"%h - %an, %ar : %s"
# %h = 短哈希, %an = 作者名, %ar = 相对日期, %s = 主题

# 显示变更统计
git log --stat                # 文件变更统计
git log --shortstat           # 精简统计
git log --name-only           # 只列出变更的文件名

# 补丁内容
git log -p                    # 显示每个提交的 diff
git log --word-diff           # 词级别 diff
```

### 常用组合别名

```bash
# 美化日志图形
git log --graph --oneline --all --decorate

# 简写为：
git config --global alias.lg "log --graph --oneline --all --decorate"
# 用法: git lg
```

### 范围查询

```bash
git log main..feature         # feature 有但 main 没有的提交
git log --left-right main...feature  # 对称差集，带方向标记
git log feature --not main    # 同上，但更清晰
git log @{u}..                # 本地有但远程没有的提交
```

---

## git diff — 比较差异

```bash
# 工作树 vs 暂存区
git diff                      # 未暂存的更改
git diff --cached             # 已暂存的更改（--staged）
git diff HEAD                 # 工作树 vs 最近提交

# 任意两个提交/分支
git diff main..feature        # 两个分支的差异
git diff A..B -- <file>       # 特定文件的跨版本差异
git diff A...B                # A 和 B 的共同祖先 vs B

# 统计信息
git diff --stat               # 只显示文件列表和变更行数
git diff --compact-summary    # 更紧凑的统计
git diff --word-diff          # 词级别对比
git diff --check              # 检查冲突标记和空白问题

# 外部工具
git difftool                  # 使用外部 diff 工具
```

### diff 输出解读

```diff
--- a/file.txt
+++ b/file.txt
@@ -1,4 +1,5 @@
 context line
-old line
+new line
+added line
```

| 符号 | 含义 |
|:--|:--|
| `---` | 原文件 |
| `+++` | 新文件 |
| `@@ -a,b +c,d @@` | 原文件第 a 行起 b 行 → 新文件第 c 行起 d 行 |
| `-` | 删除的行 |
| `+` | 新增的行 |

### 对比策略

```bash
# 设置 diff 算法（Git 2.30+）
git diff --diff-algorithm=histogram  # histogram 算法更准确
git diff --diff-algorithm=patience   # patience 算法
```

---

## git clean — 清理未跟踪文件

```bash
git clean -n                  # 预览要删除的文件（dry-run）
git clean -f                  # 强制删除未跟踪文件
git clean -fd                 # 删除未跟踪的文件和目录
git clean -fx                 # 同时删除被 gitignore 忽略的文件
git clean -e "*.log"          # 保留特定模式的文件
```

**安全实践**：始终先执行 `git clean -n` 预览再执行 `-f`。

---

## git grep — 在跟踪文件中搜索

```bash
git grep "pattern"            # 在工作树中搜索
git grep "pattern" main       # 在 main 分支中搜索
git grep -n "pattern"         # 显示行号
git grep -i "pattern"         # 忽略大小写
git grep -l "pattern"         # 只显示文件名
git grep -w "word"            # 全词匹配
git grep --count "pattern"    # 统计匹配行数
git grep -c "pattern"         # 每个文件的匹配次数

# 结合提交搜索
git log -S "function_name"    # 搜索引入或移除某字符串的提交
git log -G "regex"            # 搜索匹配正则表达式的行变更
```

`git log -S`（pickaxe）与 `git log -G` 的区别：
- `-S`：提交必须**改变**匹配字符串的**出现次数**
- `-G`：提交的 diff 中**包含**匹配正则的行

---

## git archive — 创建仓库存档

```bash
git archive -o repo.tar HEAD            # 当前 HEAD 的 tar 存档
git archive --format=zip HEAD > repo.zip # ZIP 格式
git archive --prefix=myproject/ HEAD    # 添加目录前缀
git archive main -- output/main.tar     # 指定分支
```

---

## git shortlog — 贡献者统计

```bash
git shortlog                  # 按作者汇总提交
git shortlog -sn              # 按提交数排序（-n）并只显示数量
git shortlog -sne             # 合并相同作者的不同邮箱
git shortlog --since="2026-01-01"  # 时间范围
```

常用于生成 Release Notes 和贡献者统计。

---

## 常用别名推荐

```bash
git config --global alias.st "status -s"
git config --global alias.ci "commit"
git config --global alias.co "checkout"
git config --global alias.br "branch"
git config --global alias.lg "log --graph --oneline --all --decorate"
git config --global alias.df "diff"
git config --global alias.dfc "diff --cached"
git config --global alias.unstage "reset HEAD --"
git config --global alias.last "log -1 HEAD"
```

## 核心原则

1. **commit 前用 `git diff --cached` 审查** — 确保只提交你想要的
2. **用 `git add -p` 而不是 `git add .`** — 精细控制每个提交的内容
3. **用 `git log --graph` 理解分支拓扑** — 直观看到分支关系
4. **先用 `git clean -n` 再 `-f`** — 安全第一
