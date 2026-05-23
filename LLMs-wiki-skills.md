# LLMs Wiki — 标准化操作技能（Skills）

> 独立功能模块：定义 Agent Code 工具操作 LLMs Wiki 的五大核心技能。每个技能包含完整的标准指令模板，可直接复制给 CLI Agent 执行。
>
> 前置依赖：本文档基于 **[LLMs-wiki-basic.md]** 定义的四层架构和页面规范。

---

## 一、目录结构规范

所有操作严格遵循以下目录结构：

```
my-wiki/
├── 1-Raw/                          # 原始数据层（Agent 只读）
│   ├── articles/                   # 文章、博客、新闻报道
│   ├── papers/                     # 学术论文、技术白皮书
│   ├── datas/                      # 数据集、CSV、JSON
│   └── assets/                     # 图片、图表、附件
│
├── 2-Wiki/                         # 编译输出层（Agent 可读写）
│   ├── index.md                    # 全局目录（空间维度）
│   ├── log.md                      # 活动日志（时间维度，Append-only）
│   ├── overview.md                 # 全局综合判断
│   ├── concepts/                   # 概念页面
│   ├── entities/                   # 实体页面
│   ├── sources/                    # 来源摘要
│   └── comparisons/                # 对比分析
│
├── 3-Output/                       # 成果输出层（Agent 生成草稿，人类审校定稿）
│   ├── 1-Slides/                   # PPT 输出
│   │   ├── syllabus-*.md           # 课程/主题大纲
│   │   └── slides-*.md             # Marp 格式幻灯片
│   └── 2-Papers/                   # 文章与论文输出
│       ├── outlines/               # 文章大纲
│       ├── drafts/                 # 文章草稿
│       └── final/                  # 定稿文章
│
└── AGENTS.md                       # Schema 控制协议
```

### 权限规则

| 目录 | 人类权限 | Agent 权限 |
|:--|:--|:--|
| `1-Raw/` | 读写 | **只读** |
| `2-Wiki/` | 读 | 读写 |
| `3-Output/` | 审校定稿 | 生成草稿 |
| Schema 文件 | 读写 | 读取 |

---

## 二、页面 Frontmatter 规范

### Wiki 层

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

### Output 层

```yaml
---
title: "输出标题"
type: slides-outline | slides-content | paper-outline | paper-draft | paper-final
sources:
  - "2-Wiki/concepts/xxx.md"
related:
  - "[[相关 Wiki 页面]]"
created: YYYY-MM-DD
updated: YYYY-MM-DD
status: draft | review | final
version: "1.0"
audience: "目标受众"
tags:
  - 输出
---
```

> 字段详细规则参见 **[LLMs-wiki-basic.md]** 第三章。

---

## 三、五大核心技能

---

### Skill 1：Ingest（摄入与编译）

**触发条件**：新素材进入 `1-Raw/` 文件夹。

**标准指令模板**：

```
请执行以下 Ingest 流程：

1. 读取原始素材：[文件路径]
2. 提取核心要点，识别关键概念和实体
3. 与已有知识体系建立双向链接
4. 在 2-Wiki/sources/ 创建或更新来源摘要页
5. 在 2-Wiki/concepts/ 或 2-Wiki/entities/ 创建或更新相关主题页
6. 更新 2-Wiki/index.md（全局目录）
7. 在 2-Wiki/log.md 追加活动记录

注意：
- 每个新页面必须包含完整的 YAML frontmatter
- confidence 标注原则：直接来自原始来源用 high，推导性判断用 medium，猜测用 low
- 发现与已有内容的矛盾时，在页面中标注矛盾并保留双方来源
```

---

### Skill 2：Query（查询与沉淀）

**触发条件**：用户向 Wiki 提问。

**标准指令模板**：

```
请执行以下 Query 流程：

1. 读取 2-Wiki/index.md 定位相关页面
2. 读取相关页面内容
3. 综合生成带引用的答案（使用 [[wiki-link]] 标注来源）
4. 如果答案中产生了"涌现性洞察"（即单独阅读任何单个来源时不会获得的新认识），
   主动询问用户是否要归档为新的 Wiki 页面

注意：
- 引用必须精确到具体页面
- 涌现性洞察是 Wiki 复利增长的关键来源
```

---

### Skill 3：DeepResearch（深度研究）

**触发条件**：用户要求对某主题进行系统性深度研究。

**标准指令模板**：

```
请对「[研究主题]」执行 DeepResearch 流程：

## Step 1 — 选题与边界定义
- 读取 Wiki 中与该主题相关的所有页面
- 确定研究范围和深度

## Step 2 — 知识缺口识别
- 对比现有 Wiki 内容与研究目标，列出缺失信息
- 分类：A) 可补充的来源、B) 需要人类指导的方向

## Step 3 — 定向补充摄入
- 对 A 类缺口：使用网络搜索或 MCP 工具查找高质量来源
- 新来源走标准 Ingest 流程进入 Wiki
- 对 B 类缺口：向人类提问，请求指导

## Step 4 — 综合研究报告
- 基于完整 Wiki 内容撰写深度研究报告
- 格式：Markdown，带 Wiki 页面引用
- 报告归档为 2-Wiki/concepts/ 下的新主题页
  或 3-Output/2-Papers/ 下的研究文章

## Step 5 — 归档与记录
- 更新 2-Wiki/index.md
- 在 2-Wiki/log.md 记录完整研究过程
```

---

### Skill 4：Produce（内容生产）

#### 4.1 PPT 生产

**标准指令模板**：

```
请对「[主题]」执行 PPT 生产流程：

## 第一步：大纲生成
1. 读取 Wiki 中所有相关页面
2. 设计课程/演讲大纲（含章节结构、叙事流、时间分配）
3. 每页标注信息来源（引用 [[Wiki 页面]]）
4. 输出到 3-Output/1-Slides/syllabus-[主题].md

## 第二步：内容生成
1. 基于大纲生成 Marp 格式幻灯片内容
2. 每页包含标题、要点、引用来源
3. 输出到 3-Output/1-Slides/slides-[主题].md

## 第三步：人类审校
等待人类审校大纲和幻灯片，根据反馈修改。
```

Marp 格式示例：

```markdown
---
marp: true
theme: default
paginate: true
---

# 演讲标题

副标题

---

## 章节标题

- 要点一（来源：[[concept-a]]）
- 要点二（来源：[[entity-x]]）

> 引用来源：[[comparison-ab]]
```

#### 4.2 文章/论文生产

**标准指令模板**：

```
请对「[主题]」执行文章生产流程：

## 第一步：大纲生成
1. 基于 Wiki 相关页面生成文章结构
2. 包含标题、摘要、章节安排
3. 每节标注论点与支撑材料（引用 Wiki 页面）
4. 输出到 3-Output/2-Papers/outlines/[主题]-outline.md

## 第二步：草稿撰写
1. 逐节展开为完整文章
2. 自动插入引用标注
3. 输出到 3-Output/2-Papers/drafts/[主题]-draft.md

## 第三步：人类审校定稿
等待人类审校修改后，移至 final/ 并更新 frontmatter status: final
```

#### 4.3 知识反哺检查

每次 Produce 定稿后必须执行：

```
定稿后检查以下内容是否需要反哺到 Wiki：
1. 写作中是否发现了新的系统性框架 → 必须反哺
2. 是否发现跨页面的新连接 → 必须反哺
3. 是否有仅为修辞流畅做的比喻 → 不必反哺
4. 是否有临时性案例 → 不必反哺
```

---

### Skill 5：Lint（自动化健康检查）

**触发条件**：用户要求检查 Wiki 健康度，或定期维护。

**标准指令模板**：

```
请对 Wiki 执行 Lint 健康检查：

1. 检测内容自相矛盾的地方
2. 找出没有被任何页面引用的"孤岛页面"
3. 列出被多次提及但还没有独立页面的重要概念
4. 标记被新来源取代的过时结论
5. 检查 Output 层与 Wiki 层的引用链接是否失效
6. 建议值得调查的新问题和值得寻找的新来源
7. 在 2-Wiki/log.md 记录检查结果
```

---

## 四、反哺规范

### 黄金规则

> **这个洞察是否对知识库的长期积累和复用有价值？**

### 反哺决策表

| 情况 | 处理 |
|:--|:--|
| 新系统性框架或跨页面连接 | **必须反哺** |
| Query 中产生的涌现性洞察 | 建议反哺 |
| DeepResearch 中涌现的理论模型 | **必须反哺** |
| 写作中发现的知识缺口 | 补充 Wiki 后再引用 |
| 修辞比喻或临时案例 | 不必反哺 |
| 仅用于当前输出的一次性内容 | 不必反哺 |

### Agent 自检指令

```
操作完成后请自检：
1. 本次操作是否产生了任何 Wiki 之前没有的新连接？
2. 如果有，这些新连接是否对后续理解有价值？
3. 如果是 → 归档为 Wiki 新页面或更新现有页面
4. 完成归档后在 log.md 记录反哺动作
```

---

## 五、场景化工作流模板

### 场景 A：日常知识积累

```
人类：将这篇文章保存到 Wiki
  ↓
Agent：执行 Ingest
  1. 读取 1-Raw/articles/new-article.md
  2. 提取要点，更新 sources/、concepts/、entities/
  3. 更新 index.md、log.md
  4. 汇报：创建了 X 个页面，更新了 Y 个页面
```

### 场景 B：快速查询

```
人类：Wiki 中关于 [主题] 的资料怎么说？
  ↓
Agent：执行 Query
  1. 读取 index.md 定位相关页面
  2. 读取相关页面内容
  3. 综合生成带引用的答案
  4. （可选）询问是否归档涌现性洞察
```

### 场景 C：深度研究

```
人类：对 [主题] 做深度研究
  ↓
Agent：执行 DeepResearch
  1. 扫描 Wiki，识别知识缺口
  2. 搜索补充来源
  3. 执行 Ingest 摄入新来源
  4. 撰写研究报告
  5. 归档到 Wiki + log.md
```

### 场景 D：内容生产

```
人类：基于 Wiki 生成一份 [主题] 的 PPT
  ↓
Agent：执行 Produce
  1. 读取相关 Wiki 页面
  2. 生成大纲 → 人类确认
  3. 生成幻灯片 → 人类审校
  4. 检查反哺需求
  5. 输出到 3-Output/1-Slides/
```

### 场景 E：定期维护

```
人类：跑一次 Lint
  ↓
Agent：执行 Lint
  1. 扫描全部页面
  2. 检测矛盾、孤岛、缺失概念
  3. 生成修复建议
  4. 人类选择采纳哪些
  5. 在 log.md 记录
```

---

## 六、AGENTS.md Schema 模板

项目根目录的 Schema 文件定义 Wiki 的维护规则。以下通用模板适用于所有工具：

```markdown
# AGENTS.md — LLMs Wiki 控制协议

## 目录结构与权限

- `1-Raw/` — 原始数据，Agent 只读不写
- `2-Wiki/` — 知识库，Agent 可读写
- `3-Output/` — 成果输出，Agent 生成草稿，人类审校定稿

## 页面规范

所有 Wiki 页面必须包含 YAML frontmatter：
- title, type, sources, related, created, updated, confidence, tags
- 类型：concept | entity | source-summary | comparison

## 核心操作

### Ingest
1. 读取原始素材 → 提取要点 → 建立双向链接
2. 更新 sources/、concepts/、entities/
3. 更新 index.md、log.md

### Query
1. 读取 index.md 定位相关页面
2. 综合生成带引用的答案
3. 涌现性洞察建议归档

### DeepResearch
1. 扫描 Wiki → 识别缺口 → 补充来源 → 综合研究 → 归档报告

### Produce
1. 读取 Wiki → 生成大纲 → 人类审校 → 撰写草稿 → 知识反哺 → 定稿

### Lint
1. 定期扫描全部页面
2. 检测矛盾、孤岛、过时内容、失效链接
3. 生成修复建议

## 反哺规则

- 新框架/新连接 → 必须反哺
- 修辞比喻/临时案例 → 不必反哺
- 每次 Produce 定稿后检查反哺需求

## 引用格式

- Wiki 内链接：[[页面名]]
- Output 引用来源："（来源：[[页面名]]）"
- 外部来源：标注原始出处

## 风格指南

- 写作风格：简洁、结构化、避免冗余
- 不确定性标注：使用 confidence 字段
- 矛盾处理：保留矛盾并标注来源，不要过早闭合
```

---

## 七、命令速查

### Git 操作

```bash
# 每次 Ingest/Produce/Lint 后提交
git add .
git commit -m "ingest: [标题]"
git commit -m "produce: [输出标题]"
git commit -m "deepresearch: [研究主题]"
git commit -m "lint: 修复 X 个问题"
```

### 目录初始化

```bash
mkdir -p my-wiki/1-Raw/{articles,papers,datas,assets}
mkdir -p my-wiki/2-Wiki/{concepts,entities,sources,comparisons}
mkdir -p my-wiki/3-Output/1-Slides
mkdir -p my-wiki/3-Output/2-Papers/{outlines,drafts,final}
touch my-wiki/2-Wiki/{index,log,overview}.md
touch my-wiki/AGENTS.md
cd my-wiki && git init
```

### Marp PPT 编译

```bash
npm install -g @marp-team/marp-cli
marp slides-topic.md -o slides-topic.html   # HTML
marp slides-topic.md --pdf -o slides-topic.pdf  # PDF
marp slides-topic.md --pptx -o slides-topic.pptx # PPTX
```
