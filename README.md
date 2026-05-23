# Git/GitLab/GitHub 知识库

基于 LLMs Wiki 架构的结构化知识库，主题涵盖 Git 版本控制、GitLab DevOps 平台、GitHub 协作生态。

## 目录结构

```
├── 1-Raw/          # 原始资料（只读）
├── 2-Wiki/         # 结构化知识
│   ├── concepts/   # 核心概念
│   ├── entities/   # 实体介绍
│   ├── sources/    # 来源摘要
│   ├── index.md    # 全局导航
│   └── log.md      # 变更日志
├── 3-Output/       # 输出产物
├── .claude/        # Claude Code 配置
└── AGENTS.md       # AI 代理指令
```

## 主题范围

- **Git** — 对象模型、分支策略、合并变基、远程协作、内部原理、日常命令
- **GitLab** — CI/CD、DevOps 生命周期、自托管部署
- **GitHub** — Actions、Pull Request 工作流、生态集成
- **DevOps** — CI/CD 基础、方法论与实践

## 使用方式

本项目通过 [Claude Code](https://claude.ai/code) 驱动，支持以下操作：

| 指令 | 说明 |
|------|------|
| `摄入 <文件名>` | 从 Raw 摄入新资料到 Wiki |
| `deep research <主题>` | 深度研究并更新知识库 |
| `produce PPT/文章 <主题>` | 基于知识库生成输出 |
| `lint` | 检测知识库一致性问题 |
| 直接提问 | 自动检索 Wiki 并回答 |

## 许可

仅供学习和研究使用。
