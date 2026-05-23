# Git/GitLab/GitHub 知识库 — 操作规则

基于 LLMs Wiki 架构的结构化知识库，主题为 Git 版本控制、GitLab DevOps 平台、GitHub 协作生态。

## 权限边界

- `1-Raw/` **只读**——禁止创建、修改、删除其中任何文件
- `2-Wiki/` 和 `3-Output/` **可写目录**
- `2-Wiki/log.md` **仅追加**——禁止删除或修改已有条目

## 会话启动流程

1. 读取 `2-Wiki/log.md` 最近条目，了解知识库当前状态
2. 如需定位页面，读取 `2-Wiki/index.md`

## 页面 Frontmatter 规范

```yaml
title: "页面标题"
type: concept | entity | source-summary | comparison
sources:
  - 1-Raw/articles/example.md
related:
  - "[[其他页面]]"
created: YYYY-MM-DD
updated: YYYY-MM-DD
confidence: high | medium | low
tags:
  - git
  - workflow
```

## 工作流

### 摄入（"摄入 [文件名]"）
1. 从 1-Raw/ 读取 → 提取要点 → 与用户确认
2. 在 2-Wiki/sources/ 创建/更新来源摘要
3. 在 2-Wiki/concepts/ 或 entities/ 创建/更新主题页
4. 更新 index.md、追加 log.md

### 查询（用户提问时触发）
1. 读 index.md 定位页面 → 综合回答
2. 涌现性洞察提议归档

### Lint（"lint"）
检测矛盾、孤岛、缺失概念、过时结论

### DeepResearch（"deep research"）
扫描 Wiki → 搜索补充 → 标准摄入 → 综合报告

### Produce（"produce PPT/文章 [主题]"）
生成大纲 → 人类审校 → 撰写草稿 → 反哺检查
