# 活动日志

> Append-only 日志，记录知识库的所有操作。

---

## [2026-05-23] init | 知识库初始化
- 创建四层目录结构（1-Raw / 2-Wiki / 3-Output / Schema）
- 创建 Schema 控制协议文件：AGENTS.md、.claude/CLAUDE.md
- 创建核心索引文件：index.md、log.md、overview.md
- 创建 Git 基础概念页面：git-basics.md、git-branching.md、git-merge-rebase.md
- 创建 Git 内部原理页面：git-internals.md、git-remote.md
- 创建 GitLab 核心页面：gitlab-ci-cd.md、gitlab-devops-lifecycle.md
- 创建 GitHub 核心页面：github-actions.md、github-pull-request.md
- 创建实体页面：entity-git.md、entity-gitlab-inc.md、entity-github-inc.md
- 创建对比分析：comparison-gitlab-vs-github.md、comparison-git-workflows.md
- 首次 Git 提交

## [2026-05-23] deepresearch | Git 命令知识体系补充
- 知识缺口识别：现有 5 个 Git 页面覆盖了架构/分支/合并/远程/内部原理，但缺少日常命令深度指南、stash、bisect/blame、worktree、config/hooks、submodule 六大主题
- 补充 6 个新概念页：
  - git-commands-daily.md — status/add/commit/log/diff/clean/grep 每日命令
  - git-stash.md — 临时保存工作现场，涵盖所有 stash 操作和场景
  - git-bisect-blame.md — bisect 二分查 Bug + blame 逐行追溯
  - git-worktree.md — 多工作目录并行开发
  - git-config-hooks.md — 三层配置系统 + 客户端/服务端 hooks
  - git-submodules.md — submodule 与 subtree 的对比与选型
- 创建深度研究报告：3-Output/2-Papers/drafts/git-commands-deepresearch-report.md
- 更新索引：index.md、overview.md
