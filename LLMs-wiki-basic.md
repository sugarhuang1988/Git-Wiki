# LLMs Wiki — 基础架构与设计哲学

> 核心参考文档：理解"为什么"和"是什么"。本文档定义 LLMs Wiki 的架构、规范和设计原则，所有功能模块（Skills / MCP / Feedback-Loop / Config）都基于本文档构建。

---

## 一、核心哲学

### 1.1 根本洞察

**不要优化"检索"，而是从源头出发，"写出更好的文档"。**

传统知识管理（Notion、Roam、Obsidian 纯手动维护、RAG 系统）的共同缺陷：知识被存储后缺乏持续的维护与交叉引用，最终沦为"知识墓地"。LLM Wiki 的核心理念是——让大模型在后台持续构建、维护一个结构化、相互链接的本地知识库，而非每次提问时临时检索。

> **关键洞察**：人类放弃维护知识库，不是因为不想记录，而是因为维护成本太高。LLM 最不怕的就是体力活——它没有耐心限制，不会漏掉一个超链接，一次操作就能并行处理几十个文件。当维护成本接近于零时，知识库就能真正实现**复利式**增长。

### 1.2 核心公式

```
知识库 = 人类策划 + LLM 维护
```

| 角色 | 职责 |
|:--|:--|
| **人类** | 寻找优质信息源、把握研究方向、提出好的问题、做最终综合判断、审校输出成果 |
| **LLM** | 摘要、交叉引用、归档、记账、矛盾检测、健康检查 |

---

## 二、四层架构

整个系统没有复杂的向量数据库，没有中间件，只有四个纯文本层：

### 2.1 1-Raw（原始数据层）

你的"真理之源"。文章、论文、图片、数据文件——统统丢进来。这一层是**不可变的（Immutable）**，LLM 只读不写。

```
1-Raw/
  articles/        # 文章、博客、新闻报道、访谈记录
  papers/          # 学术论文、技术白皮书、书籍章节（置信度最高）
  datas/           # 数据集、CSV、JSON、实验结果
  assets/          # 图片、图表、附件、截图
```

**设计要点**：
- 你永远保有原始来源用于验证
- 如果 LLM 在 Wiki 中犯错，你可以追溯到原始数据进行纠正
- 本地化所有外部资源（图片下载到本地，避免链接失效）

### 2.2 2-Wiki（编译输出层）

纯粹由 LLM 生成和维护的知识库文件夹。**你读它；LLM 写它。**

```
2-Wiki/
  index.md              # 全局目录（空间维度）
  log.md                # 活动日志（时间维度，Append-only）
  overview.md           # 全局综合判断
  concepts/             # 概念页面：抽象主题、方法论、框架
  entities/             # 实体页面：人物、公司、产品、工具
  sources/              # 来源摘要：对 Raw 层素材的提炼
  comparisons/          # 对比分析：多方案横向比较
```

### 2.3 3-Output（成果输出层）

基于 Wiki 知识库进行深加工，产出可直接使用的交付物。这一层是人类与 LLM **协同创作**的区域——LLM 负责草稿生成，人类负责审校定稿。

```
3-Output/
  1-Slides/             # PPT 输出：大纲、讲义、幻灯片源文件
    syllabus-*.md       # 课程/主题大纲
    slides-*.md         # Marp / Reveal.js 格式的幻灯片内容
  2-Papers/             # 文章与论文输出
    outlines/           # 文章大纲
    drafts/             # 文章草稿
    final/              # 定稿文章
```

**与 Wiki 层的区别**：

| 维度 | 2-Wiki | 3-Output |
|:--|:--|:--|
| 内容性质 | 原子化知识节点 | 综合性交付物 |
| 目标读者 | 知识库使用者（自己和 Agent） | 外部受众（听众、读者） |
| 人类介入 | 低（LLM 自治维护） | 高（人类审校定稿） |
| 更新频率 | 持续增量更新 | 项目制、版本化发布 |
| 链接关系 | 密集的双向链接 | 引用 Wiki 页面作为来源 |

### 2.4 The Schema（控制协议层）

一份告诉 LLM "这个 Wiki 该怎么维护"的配置文档。它定义了目录结构、标签规范、页面格式和操作流程。

各 Agent 工具的 Schema 载体：

| 工具 | Schema 文件 | 自动加载 |
|:--|:--|:--|
| Claude Code | `.claude/CLAUDE.md` | 进入项目自动读取 |
| Kimi Code | 根 `AGENTS.md` + `.kimi/AGENTS.md` | 启动时自动合并到上下文 |
| Kiro | `.kiro/steering/Agents.md`（inclusion: always） | Workspace 加载时自动注入 |

> 详细配置方法参见 **[LLMs-wiki-config.md]**

**Schema 是核心开关**：没有它，每次新会话 LLM 都从零开始；有了它，LLM 就能跨会话保持一致性。你和 LLM 会随着使用不断共同演化这份 Schema。

---

## 三、页面规范（Frontmatter）

### 3.1 Wiki 层 Frontmatter

每个 Wiki 页面必须包含 YAML frontmatter，保持统一元数据结构：

```yaml
---
title: "页面标题"
type: concept | entity | source-summary | comparison
sources:
  - "1-Raw/articles/xxx.md"
  - "1-Raw/papers/xxx.pdf"
related:
  - "[[另一个页面]]"
  - "[[再一个页面]]"
created: YYYY-MM-DD
updated: YYYY-MM-DD
confidence: high | medium | low
tags:
  - 标签1
  - 标签2
---
```

### 3.2 Output 层 Frontmatter

输出层使用扩展 frontmatter，增加 `audience`、`status`、`version` 字段：

```yaml
---
title: "PPT 标题或文章标题"
type: slides-outline | slides-content | paper-outline | paper-draft | paper-final
sources:
  - "2-Wiki/concepts/xxx.md"
  - "2-Wiki/entities/yyy.md"
related:
  - "[[相关 Wiki 页面]]"
created: YYYY-MM-DD
updated: YYYY-MM-DD
status: draft | review | final
version: "1.0"
audience: "目标受众描述"
tags:
  - 输出
  - PPT
---
```

### 3.3 页面类型总览

| 层级 | 类型 | 用途 | 示例 |
|:--|:--|:--|:--|
| Wiki | `concept` | 抽象概念、方法论、框架、理论 | 上下文工程、注意力机制 |
| Wiki | `entity` | 具体实体：人物、公司、产品、工具 | OpenAI、Karpathy、某开源项目 |
| Wiki | `source-summary` | 对原始素材的摘要和解读 | 某论文笔记、某文章总结 |
| Wiki | `comparison` | 多方案对比分析 | A vs B 平台对比 |
| Output | `slides-outline` | PPT 课程/演讲大纲 | 某主题大纲 |
| Output | `slides-content` | Marp 格式幻灯片内容 | 某主题幻灯片 |
| Output | `paper-outline` | 文章/论文大纲 | 某文章大纲 |
| Output | `paper-draft` | 文章/论文草稿 | 某文章草稿 |
| Output | `paper-final` | 审校后的定稿 | 某文章定稿 |

---

## 四、两个极简索引文件

在中小规模（约 100 个来源、数百个页面）下，依靠两个纯文本文件就足够 LLM 掌控全局，**完全不需要向量数据库**。

### 4.1 index.md（空间维度）

知识库的全局目录。每个实体、概念都附带一行简短说明和链接，按类别组织。LLM 回答问题前先扫一眼这个文件，就能精准定位该去读哪些详情页。

```markdown
# 知识库目录

## 概念（Concepts）
- [[concept-a]] — 概念 A 的简短描述
- [[concept-b]] — 概念 B 的简短描述

## 实体（Entities）
- [[entity-x]] — 实体 X 的简短描述

## 输出物（Outputs）
- [[slides-xxx]] — PPT：xxx 主题演讲
- [[paper-yyy]] — 文章：yyy 主题综述
```

### 4.2 log.md（时间维度）

纯粹的 Append-only 日志。记录每一次操作的时间和内容。新会话开始时，LLM 读一下最近几条日志就能理解当前状态。

```markdown
## [2026-05-09] ingest | 文章标题
- 创建页面：concepts/xxx.md, entities/yyy.md
- 更新页面：index.md, overview.md

## [2026-05-09] lint
- 发现 3 类问题：(1) 悬空链接 [[zzz]]；(2) 过时结论需更新；(3) 概念 "abc" 被 5 个页面提及但无独立页面
```

---

## 五、Wiki vs 传统 RAG

| 维度 | 传统 RAG | LLM Wiki |
|:--|:--|:--|
| 知识处理时机 | 查询时（每次提问都重新处理） | 摄入时（每个来源只处理一次） |
| 交叉引用 | 每次查询临时发现 | 预先构建并持续维护 |
| 矛盾检测 | 可能完全不会被注意到 | 摄入时主动标记 |
| 知识积累 | 无——每次从零开始 | 复利式增长 |
| 输出格式 | 聊天回复（转瞬即逝） | 持久化文件（可复用、可传播） |
| 维护者 | 系统黑箱 | LLM（透明、可编辑、可追溯） |
| 人类角色 | 上传文件 + 提问 | 策划信息源、决定探索方向、提出关键问题 |

---

## 六、设计原则

### 6.1 本地优先与数据主权

纯文本文件存在于你的本地设备上，你完全拥有它们。可以移动、备份、用本地模型处理、多年后交给更好的 AI 工具。Markdown 格式在未来几十年都会被人类和机器可读。

### 6.2 版本控制

Wiki 就是一个文件的 Git 仓库。你免费获得：
- 版本历史（`git log` 看知识演进）
- 差异对比（`git diff` 看每次摄入改了什么）
- 回滚能力（`git revert` 回滚一次糟糕的编译）
- 追溯能力（`git blame` 追溯某个结论何时加入）

### 6.3 渐进式复杂度

| 规模 | 策略 |
|:--|:--|
| 0-10 个来源 | 搭建目录，创建 Schema，熟悉 Ingest 流程 |
| 10-50 个来源 | 依赖 `index.md` 做全局导航，开始 Query |
| 50-100 个来源 | 引入 MCP 和搜索工具辅助，启动 DeepResearch |
| 100+ 个来源 | 开始 Produce 输出物（PPT、文章），引入更高级搜索 |

### 6.4 认知摩擦的辩证看待

LLM Wiki 消除了维护知识库的摩擦，但也可能消除"用自己的话重新表述"这一思考机制。最佳实践是**混合方案**：

- **用 LLM 做地图层**：构建互联图谱、发现缺口、维护索引、识别跨来源的意外连接
- **把综合层留给自己**：当 LLM 告诉你两个想法有关联时，不要读它的综合文章——自己写
- **把审校层留给自己**：Output 层的所有交付物必须经过人类审校
- **重新定位健康检查**：不要让 LLM 去解决不一致——让它发现不一致然后停下来。张力本身就是礼物

### 6.5 知识反哺原则

知识从"用"中产生新洞察，新洞察必须**反向更新**到知识库：

```
Wiki（知识库） → 操作 → 新洞察
                      ↑________↓
                         反哺
```

这是维持知识库"活"的关键机制。每次操作后都要问："有没有新的结论需要更新到 Wiki 中？"

---

## 七、工具链

| 工具 | 角色 | 必需性 |
|:--|:--|:--:|
| Markdown 编辑器（Obsidian / VS Code） | 浏览 Wiki 的前端 IDE | 推荐 |
| Web Clipper（Obsidian / 浏览器扩展） | 一键将网页转为 Markdown | 推荐 |
| LLM Agent（Claude Code / Kimi Code / Kiro / Codex / Deepseek-tui） | Wiki 的维护者和查询接口 | **必需** |
| MCP Server（Obsidian / Arxiv / ScholarAI / 等） | 扩展数据获取能力 | 按需 |
| Git | 版本控制 | 推荐 |
| Marp CLI | Markdown 转幻灯片 | Produce 时使用 |

> MCP Server 的完整列表和配置参见 **[LLMs-wiki-MCP.md]**。

---

## 八、快速搭建（最小步骤）

```bash
# 1. 创建目录结构
mkdir -p my-wiki/1-Raw/{articles,papers,datas,assets}
mkdir -p my-wiki/2-Wiki/{concepts,entities,sources,comparisons}
mkdir -p my-wiki/3-Output/1-Slides
mkdir -p my-wiki/3-Output/2-Papers/{outlines,drafts,final}
touch my-wiki/2-Wiki/{index,log,overview}.md

# 2. 初始化版本控制
cd my-wiki && git init

# 3. 创建 Schema 文件（根据你的工具选择配置文件）
# Claude Code → .claude/CLAUDE.md
# Kimi Code  → AGENTS.md
# Kiro       → .kiro/steering/Agents.md

# 4. 摄入第一批来源
# 收集 5-10 篇同主题文章到 1-Raw/，然后运行 Ingest

# 5. 首次提交
git add . && git commit -m "init: 初始化 Wiki 知识库"
```

> 各工具的 Schema 配置详情参见 **[LLMs-wiki-config.md]**。
> 标准操作流程（Ingest / Query / DeepResearch / Produce / Lint）参见 **[LLMs-wiki-skills.md]**。

---

## 九、常见问题

| 问题 | 建议 |
|:--|:--|
| LLM 生成的内容有错误 | Schema 中要求标注 `confidence: low`，定期人工抽查关键页面 |
| Wiki 变得过于庞大 | 按主题拆分子库，或引入本地搜索工具 |
| 感觉自己在"外包思考" | 采用混合方案：LLM 做地图，自己做综合；Output 必须人工审校 |
| 旧结论被新来源推翻 | Lint 流程中专门检测"过时结论"，frontmatter 中标记 `updated` 时间 |
| 多个来源矛盾 | 在页面中保留矛盾本身并标注来源，不要过早闭合 |

---

## 十、Idea File 范式

LLM Wiki 本身是一种 "Idea File"——不是具体的代码或应用，而是一份故意保持抽象的概念文档，设计目的是让接收者的 Agent 根据具体需求去实例化。

> 在 LLM Agent 时代，分享具体的代码或应用已经不那么必要了。你只需要分享想法，然后对方的 Agent 会根据具体需求去定制和构建。

这是知识分享的新形态：**不是 open code，而是 open ideas。**

---

## 文档关系

```
┌──────────────────────────────────────────────────────────┐
│                    LLMs-wiki-basic.md                     │
│           基础架构与设计哲学（理解"为什么"）               │
└──────────────────────────────────────────────────────────┘
          │                    │                    │
          ▼                    ▼                    ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│ skills.md       │  │ MCP.md          │  │ config.md       │
│ 如何操作        │  │ 如何接入数据源  │  │ 如何配置工具    │
└─────────────────┘  └─────────────────┘  └─────────────────┘
          │                    │                    │
          └────────────────────┼────────────────────┘
                               ▼
                    ┌─────────────────┐
                    │ feedback-loop   │
                    │ 如何反哺知识    │
                    └─────────────────┘
```

每个功能模块都是独立的，可以按需阅读。所有模块都基于 basic.md 定义的架构和规范。
