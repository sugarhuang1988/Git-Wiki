---
title: "Git"
type: entity
related:
  - "[[git-basics]]"
  - "[[git-branching]]"
  - "[[git-merge-rebase]]"
  - "[[git-internals]]"
  - "[[entity-linus-torvalds]]"
created: 2026-05-23
updated: 2026-05-23
confidence: high
tags:
  - git
  - tool
  - vcs
---

# Git

| 属性 | 信息 |
|:--|:--|
| 类型 | 分布式版本控制系统（DVCS）|
| 作者 | Linus Torvalds |
| 首次发布 | 2005 年 4 月 7 日 |
| 编程语言 | C（核心）、Shell、Perl |
| 许可证 | GPL-2.0-only |
| 官网 | https://git-scm.com/ |
| 当前维护者 | Junio C Hamano |

## 概述

Git 是目前世界上最流行的版本控制系统。最初为 Linux 内核开发而创建，设计目标：速度、数据完整性、支持分布式工作流。

## 关键设计哲学

- **分布式**：每个开发者拥有完整仓库副本
- **内容寻址**：SHA-1 哈希标识所有对象
- **快照流**：每次提交是文件快照而非差异存储
- **便宜的本地分支**：分支只是 41 字节的引用文件
- **数据完整性第一**：校验和保证数据不被篡改

## 重要里程碑

| 年份 | 里程碑 |
|:--|:--|
| 2005 | Linus Torvalds 创建 Git |
| 2005 | Junio C Hamano 接手维护 |
| 2007 | 1.5.0 版本（子模块支持）|
| 2008 | GitHub 上线，Git 普及加速 |
| 2012 | 1.7.10（追踪 .gitattributes）|
| 2019 | 2.23（switch/restore 命令替代 checkout）|
| 2022 | 2.38（scalar 命令，大规模仓库优化）|
| 2024 | 2.45（reftable 后端，替代 packed-refs）|

## 生态影响

Git 的成功催生了：
- GitHub（2008）
- GitLab（2011）
- Bitbucket / SourceForge Git 支持
- Gerrit（代码审查系统）
- Git LFS、Git Annex（大文件管理）
