---
title: "Git 版本控制入门"
type: slides-content
sources:
  - "2-Wiki/concepts/git-basics.md"
  - "2-Wiki/concepts/git-branching.md"
  - "2-Wiki/concepts/git-merge-rebase.md"
related:
  - "[[git-basics]]"
  - "[[git-branching]]"
  - "[[entity-git]]"
created: 2026-05-23
updated: 2026-05-23
status: draft
version: "0.1"
audience: "刚接触 Git 的开发者"
tags:
  - 输出
  - PPT
  - git
---

---
marp: true
theme: default
paginate: true
---

# Git 版本控制入门

分布式版本控制的基础概念与核心实践

---

## 什么是版本控制？

- 跟踪文件变更历史
- 多人协作不冲突
- 可以回滚到任意历史版本

**没有版本控制**：`report_final_v3_真的不改了.docx`

---

## Git 的三种状态

```
Modified → Staged → Committed
  ↓           ↓          ↓
工作树      暂存区     本地仓库
```

- **Modified**：文件已修改但未暂存
- **Staged**：标记了下次提交的内容
- **Committed**：数据安全存储在本地仓库

来源：[[git-basics]]

---

## 日常操作循环

```bash
# 1. 修改文件
# 2. 暂存
git add <file>

# 3. 提交
git commit -m "有意义的提交消息"

# 4. 查看状态
git status
git log
```

---

## 分支 = 轻量指针

Git 分支只是一个**可移动的提交指针**

```bash
git branch feature   # 创建分支
git switch feature   # 切换到分支
git merge feature    # 合并分支
```

分支创建只要 **1 秒**——41 字节的引用文件

来源：[[git-branching]]

---

## 常见分支策略

| 策略 | 复杂度 | 适用场景 |
|:--|:--|:--|
| Git Flow | 高 | 版本发布项目 |
| GitHub Flow | 低 | 持续部署 |
| Trunk-Based | 最低 | 高频部署 |

**新手推荐**：GitHub Flow

来源：[[comparison-git-workflows]]

---

## Merge vs Rebase

| 场景 | 操作 |
|:--|:--|
| 合并特性分支到主分支 | `git merge` |
| 整理本地提交历史 | `git rebase -i` |
| 挑选特定提交 | `git cherry-pick` |

**黄金法则**：不要对已推送的公共分支 rebase

来源：[[git-merge-rebase]]

---

## 远程协作

```bash
git clone <url>          # 下载仓库
git push origin main     # 推送
git pull                 # 拉取 + 合并
git fetch                # 只拉取，不合并
```

**Pull Request**：代码审查 + 团队讨论 + CI 验证

来源：[[git-remote]]

---

## 最佳实践

1. **频繁提交**，小步快跑
2. **写好的提交消息**：说明"为什么"而非"是什么"
3. **一个提交只做一件事**
4. **不要提交到 main 分支**
5. **审查别人的代码**

---

## 推荐资源

- Pro Git Book：git-scm.com/book
- GitHub Skills：skills.github.com
- Git 游戏：learngitbranching.js.org

---

> **提问？**
