---
title: "GitHub 生态"
type: concept
related:
  - "[[github-actions]]"
  - "[[github-pull-request]]"
  - "[[entity-github-inc]]"
  - "[[comparison-gitlab-vs-github]]"
created: 2026-05-23
updated: 2026-05-23
confidence: high
tags:
  - github
  - ecosystem
  - open-source
---

# GitHub 生态

## 概述

GitHub 是全球最大的代码托管平台（2025 年超过 1.5 亿开发者、4 亿+ 仓库），围绕代码托管构建了完整的开发者生态。2018 年被微软以 75 亿美元收购。

## 核心平台功能

### 代码托管
- 无限私有/公共仓库
- Git LFS（大文件存储）
- 仓库模板
- 代码搜索（基于 AI 的语义搜索）
- 分支保护规则
- 代码所有者（CODEOWNERS）

### GitHub Issues
- Issue 模板
- Labels/Milestones/Projects
- Issue Forms（结构化表单）
- Issue 自动化
- 与 PR 的自动关联

### GitHub Projects
GitHub 的原生项目管理工具：
- **Board View**：看板（To Do / In Progress / Done）
- **Table View**：表格视图（类似电子表格）
- **Roadmap View**：时间线视图
- **Custom Fields**：自定义字段（状态、迭代、优先级）
- **Automation**：自动移动卡片

### GitHub Wiki
每个仓库可关联 Wiki，用于文档协作（独立 Git 仓库）。

### GitHub Pages
静态网站托管，支持 Jekyll：

```bash
# 站点来源
# - 仓库的 docs/ 目录
# - main 分支的根目录
# - gh-pages 分支

# 自定义域名支持
# HTTPS 自动启用
```

## GitHub 安全

### Dependabot
自动化依赖管理：
- 自动检测依赖漏洞
- 自动创建修复 PR
- 依赖版本更新提醒
- 安全公告接收

### Secret Scanning
自动检测仓库中的密钥泄露：
- 支持 200+ 种令牌格式（AWS、GitHub Token、NPM 等）
- Push 时实时扫描
- 自动通知服务提供商

### CodeQL
语义代码分析引擎：
- C/C++、C#、Go、Java、JavaScript/TypeScript、Python、Ruby
- 在 CI 中运行（GitHub Actions）
- 安全查询和自定义查询

### DDoS 防护
GitHub 拥有完善的 DDoS 防护和 WAF（Web Application Firewall）。

## GitHub API 与集成

### REST API
```bash
curl -H "Authorization: Bearer <token>" \
  https://api.github.com/repos/owner/repo
```

### GraphQL API
```graphql
query {
  repository(owner: "owner", name: "repo") {
    pullRequests(first: 10, states: OPEN) {
      nodes {
        title
        url
      }
    }
  }
}
```

### GitHub App / OAuth App
- 自定义集成到仓库/账户
- Webhook 接收事件通知
- 集成 CI 工具、ChatOps 等

## Marketplace

三大类别：

| 类别 | 内容 | 示例 |
|:--|:--|:--|
| Actions | CI/CD 和自动化 Action | `actions/checkout`、`actions/setup-node` |
| Apps | 集成到 GitHub 的第三方服务 | CircleCI、Slack、Codecov |
| Copilot Extensions | AI 扩展 | 各种 Copilot 插件 |

## GitHub Copilot

AI 编程助手，GitHub 当前最核心的 AI 产品：

| 产品 | 功能 |
|:--|:--|
| Copilot Individual | 个人代码补全 |
| Copilot Business | 团队管理 + 企业级安全 |
| Copilot Enterprise | 定制化 + 知识库关联 |
| Copilot Chat | 对话式编码帮助 |
| Copilot Workspace | AI 驱动的 Issue → PR 全流程 |
| Copilot Code Review | AI 代码审查 |

## 开源生态

GitHub 是开源世界的中心：

- **Star**：收藏/关注度指标
- **Fork**：代码分叉（上游/下游协作模式）
- **GitHub Sponsors**：开源赞助机制
- **GitHub Archive Program**：代码存档（北极圈）—— 详见 [github.com/github/archive-program](https://github.com/github/archive-program)
- **GitHub Discussions**：社区讨论空间
- **GitHub Universe**：年度开发者大会

## 与 GitLab 的差异

详见完整的 [[comparison-gitlab-vs-github]]。核心定位差异：

| 维度 | GitHub | GitLab |
|:--|:--|:--|
| 定位 | 代码协作 + 开发者生态 | 一体化 DevOps 平台 |
| 商业模式 | 微软旗下，侧重生态 | 独立公司，侧重 DevOps |
| AI 产品 | Copilot（面向个人开发者）| GitLab Duo（面向 DevOps 团队）|
| 自托管 | GitHub Enterprise Server | GitLab Self-Managed |
| 开源 | 核心闭源 | 核心开源（CE/EE） |
