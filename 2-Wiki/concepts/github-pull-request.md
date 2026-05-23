---
title: "GitHub Pull Request 工作流"
type: concept
related:
  - "[[github-actions]]"
  - "[[github-ecosystem]]"
  - "[[git-branching]]"
  - "[[git-merge-rebase]]"
  - "[[comparison-gitlab-vs-github]]"
  - "[[entity-github-inc]]"
created: 2026-05-23
updated: 2026-05-23
confidence: high
tags:
  - github
  - workflow
  - collaboration
---

# GitHub Pull Request 工作流

## 什么是 Pull Request

Pull Request（PR）是 GitHub 的核心协作机制——开发者通知团队"我的代码已经完成，请审查并入主干"。

## 标准 PR 流程

```
创建 Feature Branch
    ↓
开发 + 本地提交
    ↓
Push 到远程
    ↓
创建 Pull Request ───→ 触发 CI（GitHub Actions）
    ↓                        ↓
Code Review ←───────── 等待 CI 通过
    ↓
更新（根据反馈修改）
    ↓
Merge（合并到主干） ──→ 删除 Feature Branch
```

## PR 的组成部分

### 1. PR Description（描述）

```markdown
## Summary
<!-- 简要说明改动内容和动机 -->

## Changes
- 新增 X 功能
- 修复 Y Bug
- 重构 Z 模块

## Test Plan
- [ ] 单元测试通过
- [ ] 手动测试验证
- [ ] 没有回归

## Related Issues
Closes #123, Fixes #456
```

### 2. Diff（变更内容）

逐文件对比，支持语法高亮和内联评论。

### 3. Conversation（讨论）

团队成员可以：
- 对特定行添加评论
- 发起 Review Thread（审查线程）
- 使用 Suggest Changes（建议修改，可直接 Commit）

### 4. Checks（检查）

CI 状态自动显示在 PR 页面，包括：
- GitHub Actions Workflow 状态
- Required status checks
- 合并前必须全部通过

## Code Review 最佳实践

### Reviewer 视角
- **理解上下文**：先读 Description 和 Related Issues
- **功能正确性**：逻辑是否合理、边界条件是否处理
- **代码质量**：可读性、可维护性、测试覆盖
- **安全**：输入验证、凭证泄露、注入风险
- **性能**：不必要的循环、大对象传递

### Author 视角
- **PR 保持小型**：一个 PR 只做一件事
- **写好的 Description**：说明"为什么"而非"是什么"
- **在收到反馈前不要 push**：批量修改减少通知噪音
- **及时回应评论**：24 小时内回复

## PR 合并策略

| 策略 | GitHub 操作 | 效果 |
|:--|:--|:--|
| **Merge Commit** | `Create a merge commit` | 保留完整分支拓扑，适合团队协作 |
| **Squash and Merge** | `Squash and merge` | 将整个分支压缩为 1 个提交，线性历史 |
| **Rebase and Merge** | `Rebase and merge` | 逐提交变基后合并，保留原始提交粒度 |

### 选型建议

| 场景 | 推荐策略 |
|:--|:--|
| 多开发者协作分支 | Merge Commit（保留作者归属）|
| 个人特性分支 | Squash（"1 个 PR = 1 个提交"）|
| 需要保留提交历史粒度 | Rebase and Merge |
| 有自动化 Changelog 生成 | Conventional Commits + Squash |

## PR 自动化

### 通过 GitHub Actions 自动管理 PR

```yaml
name: PR Automation
on:
  pull_request:
    types: [opened, ready_for_review]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/labeler@v5
      - uses: actions/semantic-pull-request@v5
      - run: |
          echo "PR size: $(git diff --stat | tail -1)"
```

### 分支保护规则

在仓库 Settings > Branches 中配置：

- **Require a pull request before merging**：强制 PR 流程
  - Require approvals（1-N 个审批）
  - Dismiss stale reviews（新提交后撤销旧审批）
  - Require review from Code Owners
- **Require status checks**：CI 必须通过
- **Require linear history**：禁止 Merge Commit
- **Require signed commits**：GPG 签名验证
- **Include administrators**：管理员也受保护

## Draft PR（草稿 Pull Request）

用于标记"尚未准备好审查"的 PR：

```markdown
# 创建方式
1. GitHub UI 创建时选择 "Create draft pull request"
2. 或 PR 标题前加 "WIP: "（但 Draft PR 是正式机制）

# 状态转换
Draft PR → "Ready for review" → 正常 PR 流程
```

## Linked Issues（关联 Issue）

在 PR 描述中使用关键词自动关联 Issue：

| 关键词 | 效果 |
|:--|:--|
| `Closes #123` | 合并时自动关闭 Issue |
| `Fixes #456` | 合并时自动关闭 Bug Issue |
| `Resolves #789` | 合并时自动关闭 Issue |
| `Refs #000` | 引用关联但不关闭 |
