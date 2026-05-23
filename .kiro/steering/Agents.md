---
inclusion: always
---

# Git/GitLab/GitHub Wiki — 操作规则

基于 LLMs Wiki 四层架构构建的结构化知识库，主题覆盖 Git 版本控制系统、GitLab DevOps 平台、GitHub 协作生态。

## 权限边界

- `1-Raw/` **只读**
- `2-Wiki/` 和 `3-Output/` **可写**
- `2-Wiki/log.md` **仅追加**

## 页面 Frontmatter

type: concept | entity | source-summary | comparison
confidence: high | medium | low
sources: 引用 1-Raw/ 路径
related: [[wiki-link]]

## 工作流

### 摄入："摄入 [文件名]"
1. 从 1-Raw/ 读取 → 提取要点 → 用户确认
2. 在 2-Wiki/ 创建/更新页面 → 更新 index.md → 追加 log.md

### 查询：用户提问时
读 index.md → 读相关页面 → 综合回答 → 新概念提议创建

### 健康检查："lint"
检测矛盾、孤岛、缺失概念、过时结论