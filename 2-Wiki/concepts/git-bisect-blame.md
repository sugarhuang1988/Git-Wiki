---
title: "Git Bisect & Blame — Bug 定位与代码考古"
type: concept
related:
  - "[[git-commands-daily]]"
  - "[[git-log]]"
  - "[[git-merge-rebase]]"
created: 2026-05-23
updated: 2026-05-23
confidence: high
tags:
  - git
  - debugging
  - commands
---

# Git Bisect & Blame — Bug 定位与代码考古

---

## 一、git bisect — 二分查找 Bug 引入点

### 核心原理

二分查找（Binary Search）算法应用于 Git 提交历史。在 N 个提交中定位 Bug 引入点只需 O(log N) 步。1000 个提交约 10 步，100 万提交约 20 步。

### 基本流程

```bash
# 1. 启动 bisect
git bisect start

# 2. 标记当前提交为 bad（包含 Bug）
git bisect bad                 # 默认为 HEAD

# 3. 标记一个已知正常的提交为 good
git bisect good v1.0.0        # Tag 或 commit hash

# 4. Git 自动检出中间提交 → 你测试 → 标记
git bisect good                # 如果当前提交正常
git bisect bad                 # 如果当前提交有 Bug

# 5. 重复直到定位到第一个 bad 提交
# Git 会输出: <commit-hash> is the first bad commit

# 6. 退出 bisect
git bisect reset
```

### 执行过程示例

```bash
$ git bisect start
$ git bisect bad HEAD
$ git bisect good v1.0
Bisecting: 7 revisions left to test after this (roughly 3 steps)
[4a5b3c2] Refactor user authentication
# 测试后发现这个提交正常
$ git bisect good
Bisecting: 3 revisions left to test after this (roughly 2 steps)
[7d8e9f1] Add OAuth2 provider integration
# 测试后发现这个提交有 Bug
$ git bisect bad
Bisecting: 1 revision left to test after this (roughly 1 step)
[2b3c4d5] Fix token refresh logic
# 测试后发现这个提交正常
$ git bisect good
4a5b3c2d7e8f1a2b3c4d5e6f7a8b9c0d1e2f3a4b is the first bad commit
commit 4a5b3c2d7e8f1a2b3c4d5e6f7a8b9c0d1e2f3a4b
Author: Developer <dev@example.com>
Date:   Mon May 18 14:30:00 2026 +0800

    Refactor user authentication
$ git bisect reset
```

### 自动 Bisect（git bisect run）

编写一个测试脚本，让 Git 自动执行全程：

```bash
# 测试脚本 test.sh — 退出码 0=good, 1-127(除125)=bad, 125=skip
#!/bin/bash
npm test -- --testFile auth.test.js
```

```bash
git bisect start HEAD v1.0
git bisect run npm test -- --testFile auth.test.js
# Git 自动 bisect：每次检出 → 运行脚本 → 标记 → 继续
```

**退出码约定**：
- `0`：提交正常（good）
- `1-127（除125）`：提交有 Bug（bad）
- `125`：此提交无法测试（skip）

### 跳过不可测试的提交

```bash
git bisect skip               # 跳过当前提交
git bisect skip $(git rev-list --bisect)  # 跳过所有剩余不可测的
```

### Bisect 日志与重放

```bash
git bisect log                # 查看 bisect 过程日志
# 可用于重放: git bisect replay < log.txt
```

### 可视化 Bisect

```bash
git bisect visualize          # 调用 gitk 显示 bisect 会话
git bisect visualize --oneline --graph  # 终端显示的简化视图
```

---

## 二、git blame — 逐行追溯

### 基本用法

```bash
git blame <file>                        # 显示每行最后的修改者
git blame -L 10,20 <file>               # 只看第 10-20 行
git blame -L '/function_name/',+15      # 从函数名开始向后 15 行
git blame -w <file>                     # 忽略空白更改
git blame -C <file>                     # 检测跨文件复制的行
git blame -M <file>                     # 检测同文件内移动的行
git blame -e <file>                     # 显示作者邮箱而非用户名
git blame --since=2026.01.01 <file>     # 只考虑此日期后的修改
```

### 输出解读

```bash
$ git blame README.md
abc1234d (Zhang San   2026-05-20 10:30:00 +0800  1) # Project Title
def5678a (Li Si       2026-05-21 14:20:00 +0800  2) ## Overview
abc1234d (Zhang San   2026-05-20 10:30:00 +0800  3) This project is...
```

每行格式：`提交哈希 (作者 时间 时区 行号) 内容`

### 高级选项

```bash
# 显示修订版本号而非哈希
git blame --abbrev=8 <file>            # 短哈希

# 显示提交的日期/时间
git blame --date=short <file>          # YYYY-MM-DD
git blame --date=relative <file>       # "3 weeks ago"

# 组合多个选项
git blame -L 50,100 -w -C -M --date=short src/app.ts
# 查看 src/app.ts 第 50-100 行，忽略空白、跟踪移动和复制
```

### 查看特定提交之前的 blame

```bash
git blame <commit-hash>^ -- <file>     # 某次提交之前的 blame
git blame <commit-hash> -- <file>      # 某次提交时的状态
```

---

## 三、实用组合场景

### 场景 1：找到谁引入了某行代码

```bash
# 1. 找到该行的最后修改者
git blame -L 42,42 src/app.ts

# 2. 查看那次提交的完整内容
git show <commit-hash>

# 3. 查看该提交涉及的更多上下文
git show --stat <commit-hash>
```

### 场景 2：找到"这个文件里的这行代码什么时候被删除的"

```bash
git log -S "specific_code_pattern" -- <file>
git log -p --full-diff -S "deleted_function" -- <file>
```

### 场景 3：自动化回归测试

```bash
# 配合 CI 使用：bisect 找到引入测试失败的提交
git bisect start HEAD v2.0.0
git bisect run pytest tests/regression/test_auth.py
```

### 场景 4：查看谁最近改了某个函数

```bash
# 先找到函数所在行号
git grep -n "function processData" src/

# 然后 blame 该区域
git blame -L '/^def processData/,/^def /' src/module.py
```

---

## 四、最佳实践

| 原则 | 说明 |
|:--|:--|
| **Bisect 前先提交** | 确保工作树干净后再开始 bisect |
| **编写自动化脚本** | `bisect run` 将 10 分钟手工变成 30 秒自动 |
| **小提交是好提交** | 小粒度提交让 bisect 定位更精确 |
| **Blame 心存善意** | blame 用于理解代码，不是指责同事 |
| **结合 git log -S** | 搜索字符串变更历史比 blame 更高效 |
