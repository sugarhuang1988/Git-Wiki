---
title: "Git 内部原理"
type: concept
related:
  - "[[git-basics]]"
  - "[[git-branching]]"
  - "[[entity-git]]"
created: 2026-05-23
updated: 2026-05-23
confidence: high
tags:
  - git
  - internals
---

# Git 内部原理

## 内容寻址文件系统

Git 的核心是一个用 **SHA-1 哈希索引**的键值存储（内容寻址文件系统）。每个对象通过其内容的 SHA-1 哈希值检索。

```bash
# 底层命令演示
echo "hello" | git hash-object --stdin
# → 输出哈希：b6fc4c620b67d95f953a5c1c1230aaab5db5a1b0
```

## 四种对象模型

### Blob（文件内容）
- 存储文件数据的二进制快照
- 只存内容，不存文件名
- 相同内容的文件共享同一个 Blob

```bash
# 手动创建 Blob
git hash-object -w myfile.txt
# → 在 .git/objects/ 中创建对象文件
```

### Tree（目录结构）
- 存储目录条目：文件名、文件模式、指向 Blob/Subtree 的哈希
- 代表 Git 中的"目录"

```
tree entry:
  100644 blob abc123    README.md
  100755 blob def456    script.sh
  040000 tree 789abc    src/
```

### Commit（提交）
- 指向顶级 Tree 对象
- 指向 0 个或多个父 Commit
- 包含作者、提交者、时间戳、消息

```bash
# 查看 commit 对象
git cat-file -p HEAD
# tree 1a2b3c4d5e...
# parent f6e5d4c3b2...
# author User <email> 1234567890 +0800
# committer User <email> 1234567890 +0800
#
# commit message
```

### Tag（标签）
- 轻量标签：直接指向 Commit 的引用
- 附注标签（Annotated Tag）：独立的 Tag 对象，包含消息、签名等

```bash
git tag v1.0                    # 轻量标签
git tag -a v1.0 -m "v1.0"      # 附注标签
git tag -s v1.0 -m "v1.0"      # GPG 签名标签
```

## 对象存储结构

```
.git/objects/
├── ab/                         # 前两个字符作为目录名
│   └── cdef1234...             # 剩余 38 字符作为文件名
│                               # 内容 = zlib 压缩后的对象数据
├── pack/
│   ├── pack-*.idx              # 包索引
│   └── pack-*.pack             # 包文件（增量压缩）

# Git 2.x 可能引入其他后端（如 reftable），但对象模型不变
```

## 引用（References）

引用是指向 Commit 的命名指针，存储在 `.git/refs/` 下：

```
.git/refs/
├── heads/
│   ├── main       # 内容: commit-hash
│   └── feature    # 内容: commit-hash
├── tags/
│   └── v1.0       # 内容: commit-hash 或 tag-object-hash
└── remotes/
    └── origin/
        └── main   # 内容: commit-hash
```

**特殊引用**：
- `HEAD`：当前检出的分支或提交
- `ORIG_HEAD`：危险操作前的旧 HEAD 备份
- `FETCH_HEAD`：最近 `git fetch` 的分支和提交
- `MERGE_HEAD`：正在合并的分支

## Pack 文件（包文件）

Git 定期将松散对象打包为 Pack 文件以减少磁盘占用：

```bash
git gc                    # 手动触发垃圾回收
git verify-pack <pack>    # 查看包文件内容
```

**打包策略**：
- 选择最近的若干对象作为 Base（完整存储）
- 其余对象存储为 Delta（与 Base 的差异）
- Delta 链长度影响解压性能

```bash
git count-objects -v
# 查看：count（松散对象数）、size、in-pack（包内对象数）等
```

## Reflog（引用日志）

记录 HEAD 和分支引用的变更历史，是 Git 的"安全网"：

```bash
git reflog                  # 查看 HEAD 的移动历史
git reflog main            # 查看 main 分支的历史
git reflog --all           # 查看所有引用的历史

# 恢复"丢失"的提交
git reflog
git checkout HEAD@{2}      # 回到两次操作前的状态
```

Reflog 默认保留 90 天。

## Git 如何存储差异

Git 的策略是**快照流**——每次提交都是完整文件快照，而非差异：

```
Commit 1:    file1 (v1)    file2 (v1)
Commit 2:    file1 (v1)    file2 (v2)  # file1 未变，复用
Commit 3:    file1 (v2)    file2 (v2)  # file2 未变，复用
```

未更改的文件在不同提交间共享同一 Blob。更改的文件产生新 Blob。Pack 文件在打包时做增量压缩。

## Git 对象完整生命周期

```
文件修改 → git add → 创建 Blob + Index 更新
              ↓
        git commit → 创建 Tree + Commit 对象
              ↓
        git push → 对象传输到远程仓库
              ↓
        git gc → 松散对象打包为 .pack 文件
```
