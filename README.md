# LLMs Wiki References

> 面向 Agent Code 工具（Kimi Code / Claude Code / Kiro / Codex / Deepseek TUI）的结构化知识库参考文档集。
>
> 每份文档都是**独立的功能模块**，可以按需单独使用。basic.md 是核心基础，其他模块基于它构建。

---

## 文档模块

| 模块 | 文件名 | 定位 | 篇幅 | 建议 |
|:--|:--|:--|:--:|:--|
| **基础** | `LLMs-wiki-basic.md` | 架构、哲学、规范、设计原则 | 12 KB | ⭐ 必读 |
| **技能** | `LLMs-wiki-skills.md` | 5 大标准操作技能（含指令模板） | 15 KB | ⭐ 必读 |
| **MCP** | `LLMs-wiki-MCP.md` | 外部数据源集成（13 个 MCP Server） | 10 KB | 按需 |
| **反哺** | `LLMs-wiki-feedback-loop.md` | 知识反哺机制与案例 | 10 KB | 按需 |
| **配置** | `LLMs-wiki-config.md` | Agent 工具配置方法（.claude/.kimi/.kiro） | 12 KB | 初始化前 |

---

## 模块关系

```
                    LLMs-wiki-basic.md
                  （架构 + 规范 + 哲学）
                    ↑         ↑         ↑
          依赖     │         │         │     依赖
     ┌─────────────┘         │         └─────────────┐
     ▼                      ▼                       ▼
LLMs-wiki-skills.md   LLMs-wiki-MCP.md      LLMs-wiki-config.md
（如何操作 Wiki）      （如何接入数据源）      （如何配置工具）
     │                      │                       │
     └──────────────────────┼───────────────────────┘
                            ▼
               LLMs-wiki-feedback-loop.md
               （如何反哺知识，形成复利）
```

**阅读建议**：
- basic.md → skills.md 是所有人的必读路径
- MCP.md、config.md、feedback-loop.md 是即用即查的参考模块
- 每个模块都是独立的，不需要全部读完才上手

---

## 新手入门路径

```
basic.md ──→ skills.md
  ①             ②
 理解架构       开始操作
```

| 步骤 | 做什么 | 产出 |
|:--|:--|:--|
| ① 读 basic.md | 理解四层架构、页面规范、设计原则 | 脑子里的认知模型 |
| ② 用 skills.md | 复制 AGENTS.md 模板、初始化目录、执行 Ingest | **可运行的 Wiki 仓库** |

> 两步之后你就可以开始用了。MCP、Config、Feedback 按需查阅。

---

## 项目初始化流程

```
config.md ──→ skills.md ──→ MCP.md
   ①             ②             ③
 配置工具       搭建 Wiki     接入数据源
```

| 步骤 | 任务 | 打开文档 |
|:--|:--|:--|
| ① | 配置 Agent 工具的 Schema | **config.md** → 对应工具章节 |
| ② | 搭建目录 + 复制 Skills | **skills.md** → 目录初始化 + AGENTS.md 模板 |
| ③ | 接入 MCP Server | **MCP.md** → 场景组合 → 配置 mcp.json |

---

## 使用场景速查

```
你的目标          → 打开              → 看哪里
──────────────────────────────────────────────────────
理解架构和哲学    basic.md            全部
初始化目录结构    skills.md           目录初始化命令
开始摄入第一个来源 skills.md           Skill 1：Ingest
日常查询          skills.md            Skill 2：Query
深度研究          skills.md            Skill 3：DeepResearch
写 PPT/文章       skills.md            Skill 4：Produce
健康检查          skills.md            Skill 5：Lint
配置 Claude Code  config.md           `.claude/` 章节
配置 Kimi Code    config.md           `.kimi/` 章节
配置 Kiro         config.md           `.kiro/` 章节
接入学术搜索      MCP.md              场景 A + Arxiv/ScholarAI
接入网络搜索      MCP.md              场景 B + Brave Search/Fetch
知识反哺判断      feedback-loop.md    黄金规则 + CheckList
多工具协同        config.md           多工具协同章节
```

---

## Agent 路线指南：发给 CLI 辅助建 Wiki

这 5 份文档是发给 CLI Agent 的通用参考。选择对应路线，告诉 Agent 读哪些文档即可。

### Route A：从零构建主题 Wiki（全部文档）

```
请先阅读 References/ 目录下以下文档：
- LLMs-wiki-basic.md（架构与规范）
- LLMs-wiki-skills.md（操作流程）
- LLMs-wiki-MCP.md（数据源）
- LLMs-wiki-config.md（配置文件）

然后为我构建一个主题为「[你的主题]」的 Wiki：
1. 按 skills.md 初始化四层目录结构和 Schema 文件
2. 按 config.md 配置当前工具的配置文件
3. 搜索 5-10 篇高质量来源，下载到 1-Raw/
4. 按 skills.md 的 Ingest 流程摄入所有来源
5. 建立 index.md 全局目录，确保双向链接
6. 提交第一个 Git commit
```

### Route B：快速原型验证（3 份文档）

```
请阅读 basic.md、skills.md、config.md，
为「[主题]」快速搭建最小 Wiki：
1. 创建 1-Raw/ 和 2-Wiki/ 目录
2. 用我提供的 3-5 个来源执行 Ingest
3. 创建当前工具的 Schema 文件
4. 不接 MCP，不做 DeepResearch，先看效果
```

### Route C：深度研究

```
请参考 advanced.md 的 DeepResearch 流程和 skills.md 的 Skill 3，
对「[主题]」执行深度研究：
1. 扫描现有 Wiki，列出知识缺口
2. 搜索补充来源，走标准 Ingest
3. 撰写综合研究报告
4. 按 feedback-loop.md 的反哺规则归档
```

### Route D：内容生产

```
请参考 skills.md 的 Skill 4（Produce），
基于 Wiki 中「[主题]」相关内容：
- [PPT] 生成大纲 → Marp 格式幻灯片 → 输出到 3-Output/1-Slides/
- [文章] 生成大纲 → 草稿 → 输出到 3-Output/2-Papers/
完成后检查反哺需求。
```

### Route E：日常摄入 & 维护

```
摄入：请参考 skills.md 的 Skill 1（Ingest），
      摄入以下新来源：[路径]，按反馈-loop.md 检查反哺。

检查：请参考 skills.md 的 Skill 5（Lint），
      对 Wiki 执行全面健康检查。
```

---

## 文档内容速查

### LLMs-wiki-basic.md

| 章节 | 核心内容 |
|:--|:--|
| 核心哲学 | 不要优化检索，要写出更好的文档 |
| 四层架构 | 1-Raw / 2-Wiki / 3-Output / Schema |
| 页面规范 | Wiki 层 + Output 层 Frontmatter 全部类型 |
| 两个索引 | index.md（空间）/ log.md（时间）|
| vs RAG | 对比表 |
| 设计原则 | 本地优先、版本控制、渐进复杂度、认知摩擦、反哺 |
| 工具链 | 推荐工具及角色 |
| 快速搭建 | 最小步骤从零初始化 |
| Idea File | 知识分享新形态 |

### LLMs-wiki-skills.md

| 章节 | 核心内容 |
|:--|:--|
| 目录结构 | 四层目录 + 权限规则 |
| Frontmatter | Wiki 层 + Output 层模板 |
| Skill 1 Ingest | 标准摄入六步指令模板 |
| Skill 2 Query | 查询与沉淀指令模板 |
| Skill 3 DeepResearch | 深度研究五步法 |
| Skill 4 Produce | PPT + 文章生产工作流 |
| Skill 5 Lint | 健康检查指令模板 |
| 反哺规范 | 黄金规则 + 决策表 + Agent 自检 |
| 场景模板 | A 积累 / B 查询 / C 研究 / D 生产 / E 维护 |
| AGENTS.md | 通用 Schema 模板 |
| 命令速查 | Git / 目录 / Marp |

### LLMs-wiki-MCP.md

| 章节 | 核心内容 |
|:--|:--|
| MCP 概述 | 协议介绍 + 优势 |
| Server 清单 | 13 个 Server 按类组织（学术/搜索/技术/知识/存储）|
| 配置方式 | 各工具配置路径 + 通用格式 + 安装命令 |
| 场景组合 | 学术 / 技术 / 知识库 / 自动化研究 |
| 验证排查 | 连接验证 + 常见问题 |

### LLMs-wiki-feedback-loop.md

| 章节 | 核心内容 |
|:--|:--|
| 为什么需要反哺 | 复利增长的引擎 |
| 黄金规则 | 三大判断问题 |
| Query 反哺 | 涌现性洞察的识别与归档 |
| DeepResearch 反哺 | 新框架/模型的沉淀 |
| Produce 反哺 | 写作中背景知识的补充 |
| CheckList | 各场景自检清单 |
| 不必反哺 | 选择性原则 |

### LLMs-wiki-config.md

| 章节 | 核心内容 |
|:--|:--|
| `.claude/` | CLAUDE.md / settings.json / commands / agents |
| `.kimi/` | 双层 Schema / skills / hooks 权限 / agents |
| `.kiro/` | steering inclusion 机制 / MCP |
| 三工具对照 | 加载机制、权限、命令、增量提示对比 |
| 多工具协同 | 同仓库维护多套配置 |
| 最小化配置 | 每个工具只需 1 个文件 |

---

## 外部参考

- [Model Context Protocol 官方文档](https://modelcontextprotocol.io/)
- [MCP Servers 官方仓库](https://github.com/modelcontextprotocol/servers)
- [Smithery.ai - MCP Server 注册表](https://smithery.ai/)
- [Karpathy - I build my LLM-based wiki](https://karpathy.ai/blog/llm-wiki.html)

---

## 目录结构（本仓库）

```
References/
├── README.md                           # 本文档：总览与导航
├── LLMs-wiki-basic.md                  # 基础：架构与设计哲学
├── LLMs-wiki-skills.md                 # 技能：5 大标准化操作
├── LLMs-wiki-MCP.md                    # MCP：外部数据源集成
├── LLMs-wiki-feedback-loop.md          # 反哺：知识复利机制
└── LLMs-wiki-config.md                 # 配置：Agent 工具配置方法
```

---

> **使用建议**：这些文档不是一次性读完的教材，而是即用即查的参考手册。
> - 新手上路 → **basic.md** + **skills.md** 就够用了
> - 需要配置工具 → 看 **config.md**
> - 需要接入数据源 → 看 **MCP.md**
> - 不确定要反哺什么 → 看 **feedback-loop.md**
>
> 用最简单的方式开始，用持续迭代的方式演化。
