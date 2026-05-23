# AGENTS.md — Git/GitLab/GitHub 知识库控制协议

## 项目定位
基于 LLMs Wiki 四层架构构建的结构化知识库，主题覆盖 Git 版本控制系统、GitLab DevOps 平台、GitHub 协作生态的核心概念、实践和工作流。

## 目录结构与权限

- `1-Raw/` — 原始数据层，Agent **只读不写**
- `2-Wiki/` — 知识库，Agent **可读写**
- `3-Output/` — 成果输出，Agent 生成草稿，人类审校定稿

## 页面规范

所有 Wiki 页面必须包含 YAML frontmatter：

```yaml
---
title: "页面标题"
type: concept | entity | source-summary | comparison
sources:
  - "1-Raw/articles/xxx.md"
related:
  - "[[另一个页面]]"
created: YYYY-MM-DD
updated: YYYY-MM-DD
confidence: high | medium | low
tags:
  - 标签1
---
```

## 核心概念索引

- **Git**: 分布式版本控制系统（基础、分支、合并、远程协作）
- **GitLab**: DevOps 平台（CI/CD、DevOps 生命周期、自托管）
- **GitHub**: 代码托管与协作平台（Actions、Pull Request、生态集成）

## 标签体系

| 标签 | 用途 |
|:--|:--|
| `git` | Git 版本控制相关内容 |
| `gitlab` | GitLab 平台相关内容 |
| `github` | GitHub 平台相关内容 |
| `workflow` | 工作流与最佳实践 |
| `ci-cd` | 持续集成/持续部署 |
| `devops` | DevOps 方法论 |
| `comparison` | 对比分析 |

## 工作流

### Ingest
1. 读取原始素材 → 提取要点 → 识别 Git/GitLab/GitHub 相关概念
2. 更新 `2-Wiki/sources/` → `concepts/` 或 `entities/`
3. 建立双向链接，更新 `index.md`、追加 `log.md`

### Query
1. 读取 `index.md` 定位相关页面 → 综合回答
2. 涌现性洞察提议归档

### DeepResearch
扫描 Wiki → 识别知识缺口 → 搜索补充来源 → 执行 Ingest → 综合报告

### Produce
生成大纲 → 人类审校 → 撰写草稿 → 反哺检查 → 定稿

### Lint
检测矛盾页面、孤岛页面、缺失概念、过时结论

## 反哺规则
- 新框架/跨页面连接 → **必须反哺**
- Git 新版本特性、GitLab/GitHub 平台更新 → 及时补充
- 修辞比喻/临时案例 → 不必反哺

## 引用格式
- Wiki 内链接：`[[页面名]]`
- Output 引用来源："（来源：[[页面名]]）"

## 风格指南
- 语言：简洁、结构化、中英文术语对照清晰
- 版本标注：Git/GitLab/GitHub 功能须标注适用版本
- 矛盾处理：保留争议性观点并标注来源
