---
title: "Git 基础架构"
type: concept
related:
  - "[[git-branching]]"
  - "[[git-merge-rebase]]"
  - "[[git-remote]]"
  - "[[git-internals]]"
  - "[[entity-git]]"
created: 2026-05-23
updated: 2026-05-23
confidence: high
tags:
  - git
  - core
---

# Git 基础架构

## 什么是 Git

Git 是一个**分布式版本控制系统**（DVCS），由 Linus Torvalds 于 2005 年为管理 Linux 内核开发而创建。与集中式系统（SVN、Perforce）不同，每个开发者本地都有完整的仓库副本。

## 核心概念

### 三种状态
Git 管理的文件有三种状态：

| 状态 | 所在位置 | 说明 |
|:--|:--|:--|
| **Modified**（已修改） | 工作树 | 文件已更改但尚未暂存 |
| **Staged**（已暂存） | 暂存区（Index） | 已标记下次提交的快照 |
| **Committed**（已提交） | 对象库（.git/objects） | 数据已安全存储在本地仓库 |

### 三个区域

```
工作树 (Working Tree) → 暂存区 (Index/Stage) → 仓库 (Repository)
     ↓ modified                 ↓ staged               ↓ committed
```

### 对象模型
Git 是**内容寻址文件系统**，四种核心对象：

| 对象类型 | 作用 | 存储内容 |
|:--|:--|:--|
| **Blob** | 文件内容 | 文件数据的二进制快照 |
| **Tree** | 目录结构 | 文件名 + 权限 + 指向 Blob/Tree 的引用 |
| **Commit** | 提交快照 | 指向 Tree + 父 Commit + 作者/提交者信息 + 消息 |
| **Tag** | 固定引用 | 指向 Commit 的命名引用（可选附加 GPG 签名） |

### SHA-1 校验和
每个对象由 SHA-1 哈希标识：`sha1(content + type + size)`。这是 Git 数据完整性的基础——任何文件损坏都会导致哈希不匹配。

## 基本操作流程

```bash
# 初始化或克隆
git init                    # 创建新仓库
git clone <url>             # 克隆远程仓库

# 日常循环
git add <file>              # 暂存更改
git commit -m "message"     # 提交暂存区
git status                  # 查看状态
git log                     # 查看历史

# 远程同步
git push                    # 推送本地提交到远程
git pull                    # 拉取远程更新并合并
git fetch                   # 仅拉取远程更新，不合并
```

## .git 目录结构

```
.git/
├── objects/        # 对象存储（Git 数据库核心）
│   ├── pack/       # 包文件（压缩后的对象）
│   └── info/       # 对象信息
├── refs/           # 引用
│   ├── heads/      # 本地分支
│   ├── tags/       # 标签
│   └── remotes/    # 远程分支
├── HEAD            # 当前分支指针
├── index           # 暂存区
├── config          # 仓库配置
└── description     # 仓库描述
```

## 关键特性
- **分布式的**：每个克隆都是完整备份
- **增量存储**：初始为完整快照，后续建立差异链（实际上 Git 更准确说是快照流，但包文件使用增量压缩）
- **数据完整性**：所有内容 SHA-1 校验，内容寻址
- **暂存区**：精细控制每次提交的内容
- **便宜的分支**：分支只是 41 字节的引用文件

## 与其他 VCS 的区别

| 维度 | Git（分布式） | SVN（集中式） |
|:--|:--|:--|
| 架构 | 每个客户端有完整仓库 | 客户端只有工作副本 |
| 离线工作 | 完全支持 | 受限 |
| 分支 | 轻量、易创建切换 | 目录复制，开销大 |
| 速度 | 本地操作极快 | 多数操作需要网络 |
| 学习曲线 | 较陡 | 较平缓 |
