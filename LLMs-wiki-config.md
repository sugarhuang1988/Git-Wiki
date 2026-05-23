# LLMs Wiki — Agent 工具配置方法（Config）

> 独立功能模块：各 Agent Code 工具（Claude Code / Kimi Code / Kiro）的 Schema 层实现指南——如何用工具的 Native 配置目录承载 LLMs Wiki 的控制协议。
>
> 前置依赖：本文档基于 **[LLMs-wiki-basic.md]** 定义的 Schema 概念。操作技能参见 **[LLMs-wiki-skills.md]**。

---

## 一、配置总览

| Agent 工具 | 配置目录 | Schema 文件 | 自动加载机制 | MCP 配置路径 |
|:--|:--|:--|:--|:--|
| **Claude Code** | `.claude/` | `CLAUDE.md` | 进入项目自动读取 | `.claude/.mcp.json` 或全局 `~/.mcp.json` |
| **Kimi Code** | `.kimi/` | 根 `AGENTS.md` + `.kimi/AGENTS.md` | 启动时自动合并到上下文 | `.kimi/settings/mcp.json` 或全局 |
| **Kiro** | `.kiro/` | `steering/Agents.md`（inclusion: always） | Workspace 加载时自动注入 | `.kiro/settings/mcp.json` |

**通用后备方案**：无论使用哪种工具，根目录的 `AGENTS.md` 都可以作为 Schema 文件被所有工具读取。

---

## 二、`.claude/`——Claude Code 配置

### 2.1 目录结构

```
.claude/
├── CLAUDE.md              # [必需] 项目指令：Wiki 操作规则（Schema 层）
├── settings.json          # [推荐] 权限护栏 + 环境变量
├── .mcp.json              # [可选] 项目级 MCP Server 配置
├── agents/                # [可选] 角色型 Agent
│   ├── wiki-curator.md
│   ├── kg-engineer.md
│   └── skill-runner.md
└── commands/              # [可选] Slash 命令
    ├── ingest.md
    ├── lint-wiki.md
    └── workflows.md
```

### 2.2 `CLAUDE.md`——Schema 核心

`CLAUDE.md` 是 Claude Code 的**项目级指令文件**。在 Wiki 根目录下运行 `claude` 时自动加载。

**LLMs-Wiki 的 `CLAUDE.md` 模板**：

```markdown
# LLM Wiki — 操作规则

基于 Karpathy LLM Wiki 设计哲学的结构化知识库。

## 权限边界（严格执行）

- `1-Raw/` **只读**——禁止创建、修改、删除其中任何文件。
- `2-Wiki/` 和 `3-Output/` 是**可写目录**。
- `2-Wiki/log.md` **仅追加**——禁止删除或修改已有条目。

## 会话启动流程

1. 读取 `2-Wiki/log.md` 最近条目，了解知识库当前状态。
2. 如需定位页面，读取 `2-Wiki/index.md`。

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
  - 标签1
```

## 工作流

### 摄入（触发词："摄入 [文件名]"）
1. 从 1-Raw/ 读取 → 提取要点 → 与用户确认
2. 在 2-Wiki/sources/ 创建/更新来源摘要
3. 在 2-Wiki/concepts/ 或 entities/ 创建/更新主题页
4. 更新 index.md、追加 log.md

### 查询（用户提问时触发）
1. 读 index.md 定位页面 → 综合回答
2. 涌现性洞察提议归档

### Lint（触发词："lint"）
检测矛盾、孤岛、缺失概念、过时结论

### DeepResearch（触发词："deep research"）
扫描 Wiki → 搜索补充 → 标准摄入 → 综合报告

### Produce（触发词："produce PPT/文章 [主题]"）
生成大纲 → 人类审校 → 撰写草稿 → 反哺检查
```

### 2.3 `settings.json`——权限护栏

```json
{
  "permissions": {
    "deny": [
      "Edit(1-Raw/**)",
      "Write(1-Raw/**)",
      "Bash(git push:*--force*)",
      "Bash(git reset:*--hard*)"
    ],
    "allow": [
      "Read(**)",
      "Edit(2-Wiki/**)",
      "Write(2-Wiki/**)",
      "Edit(3-Output/**)",
      "Write(3-Output/**)",
      "Edit(AGENTS.md)",
      "Bash(git status:*)",
      "Bash(git add:*)",
      "Bash(git commit:*)"
    ]
  }
}
```

---

## 三、`.kimi/`——Kimi Code 配置

### 3.1 目录结构

```
.kimi/
├── README.md                    # 目录结构说明
├── AGENTS.md                    # [推荐] 项目记忆增量提示（自动注入）
├── settings/
│   └── mcp.json                 # [可选] MCP Server 配置
├── skills/                      # [可选] 项目级 Skills（/skill:xxx）
│   ├── ingest/SKILL.md
│   ├── lint-wiki/SKILL.md
│   └── wiki-curator/SKILL.md
├── agents/                      # [可选] 自定义 Agent YAML
│   ├── wiki-pump.yaml
│   └── wiki-curator-sub.yaml
├── prompts/                     # [可选] Agent 系统提示模板
└── hooks/                       # [可选] 权限护栏脚本（需在 config.toml 注册）
    ├── protect-raw.sh           # 拦截写入 1-Raw/
    ├── guard-shell.sh           # 拦截危险命令
    └── check-log-append-only.sh # 强制 log.md 仅追加
```

### 3.2 双层 Schema 机制

Kimi Code 有**两层 Schema**：

1. **根目录 `AGENTS.md`**——全局规约（与 2.2 节模板内容一致）
2. **`.kimi/AGENTS.md`**——增量提示，只放 Kimi CLI 特有要点

**.kimi/AGENTS.md 模板**：

```markdown
# .kimi/AGENTS.md — Kimi Code CLI 增量提示

> 完整规约请阅读根 `AGENTS.md`；此文件只放 Kimi CLI 特有要点。

## 本项目的 Kimi CLI Skills

| 命令 | 作用 |
|:--|:--|
| /skill:ingest | 引导新素材标准摄入 |
| /skill:lint-wiki | Wiki 健康检查 |

## 子代理调用

- 探索型 → subagent_type=explore
- 规划型 → subagent_type=plan
- 执行型 → subagent_type=coder

## 目录权限

1-Raw/     ❌ 禁止 WriteFile（hook 保护）
2-Wiki/    ✅ 读写
3-Output/  ✅ 读写（草稿，由人类审校）
```

### 3.3 Hook 注册——权限护栏

Kimi Code 通过 PreToolUse Hook 实现权限控制。在 `~/.kimi/config.toml` 注册：

```toml
[[hooks]]
event = "PreToolUse"
matcher = "WriteFile|StrReplaceFile"
command = "bash ${KIMI_WORK_DIR}/.kimi/hooks/protect-raw.sh"
timeout = 5
```

Hook 脚本示例（`protect-raw.sh`）：

```bash
#!/usr/bin/env bash
input=$(cat)
path=$(echo "$input" | python3 -c "import sys,json; print(json.load(sys.stdin).get('path',''))" 2>/dev/null)
if [[ "$path" == *"1-Raw/"* ]]; then
  echo "1-Raw/ is read-only. Write to 2-Wiki/ instead."
  exit 2
fi
exit 0
```

---

## 四、`.kiro/`——Kiro 配置

### 4.1 目录结构

```
.kiro/
├── steering/                    # [必需] 方向文件（Schema 层）
│   ├── Agents.md                #   inclusion: always（每次对话自动加载）
│   ├── structure.md             #   inclusion: manual（手动触发）
│   └── wiki-frontmatter.md      #   inclusion: manual
└── settings/
    └── mcp.json                 # [可选] MCP Server 配置
```

### 4.2 Steering 文件机制

Kiro 的 steering 文件通过 frontmatter 的 `inclusion` 字段控制加载：

| inclusion | 加载行为 | 适用内容 |
|:--|:--|:--|
| `always` | 每次对话自动加载 | 核心规则、权限边界 |
| `manual` | 通过 `#文件名` 手动触发 | 详细规范、模板 |
| `fileMatch` | 匹配文件时自动注入 | 目录规范、代码风格 |

**`steering/Agents.md` 模板**（inclusion: always）：

```markdown
---
inclusion: always
---

# LLM Wiki — 操作规则

基于 Karpathy LLM Wiki 设计哲学的结构化知识库。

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
```

---

## 五、三工具配置对照

| 维度 | `.claude/`（Claude Code） | `.kimi/`（Kimi Code） | `.kiro/`（Kiro） |
|:--|:--|:--|:--|
| Schema 主文件 | `CLAUDE.md` | 根 `AGENTS.md` + `.kimi/AGENTS.md` | `steering/Agents.md`（always） |
| 自动加载 | 进入项目自动读取 | 启动时合并 AGENTS.md | always 文件自动注入 |
| 权限护栏 | `settings.json` → permissions | `.kimi/hooks/*.sh`（需注册） | steering 约束（无内置 deny） |
| Slash 命令 | `.claude/commands/*.md` | `.kimi/skills/*/SKILL.md` | steering manual 文件 |
| 角色 Agent | `.claude/agents/*.md` | `.kimi/agents/*.yaml` | — |
| MCP 配置 | `.claude/.mcp.json` | `.kimi/settings/mcp.json` | `.kiro/settings/mcp.json` |
| 增量提示 | 不支持 | `.kimi/AGENTS.md` 自动合并 | fileMatch 条件注入 |

---

## 六、多工具协同

当同一个 Wiki 仓库需要同时支持多个 Agent 工具时：

### 6.1 目录共存

```
my-wiki/
├── AGENTS.md                 # [通用 Schema] 所有工具都读取
├── .claude/                  # Claude Code 配置
│   ├── CLAUDE.md
│   ├── settings.json
│   └── commands/
├── .kimi/                    # Kimi Code 配置
│   ├── AGENTS.md             # 增量提示
│   ├── settings/mcp.json
│   └── skills/
└── .kiro/                    # Kiro 配置
    ├── steering/Agents.md
    └── settings/mcp.json
```

### 6.2 同步维护原则

```
AGENTS.md（根目录，真相源）
  ├── → .claude/CLAUDE.md        # 同步通用规则 + Claude 特有
  ├── → .kimi/AGENTS.md          # 同步通用规则 + Kimi 特有
  └── → .kiro/steering/Agents.md # 同步通用规则 + Kiro 特有
```

修改根 `AGENTS.md` 后同步刷新各工具的专属配置。各工具的增量配置只放该工具特有的内容。

---

## 七、MCP 配置统一

MCP 配置在不同工具间高度相似：

| 工具 | 配置位置 | 相对路径处理 |
|:--|:--|:--|
| Claude Code | `.claude/.mcp.json` | 相对于项目根 |
| Kimi Code | `.kimi/settings/mcp.json` | 相对于项目根 |
| Kiro | `.kiro/settings/mcp.json` | 相对于项目根 |

可以在三个位置维护相同的 JSON 内容，或使用符号链接指向同一文件。

---

## 八、最小化配置

每个工具只需**最小 1 个文件**即可运行 LLMs Wiki：

- **Claude Code**：`.claude/CLAUDE.md`
- **Kimi Code**：根目录 `AGENTS.md`
- **Kiro**：`.kiro/steering/Agents.md`（`inclusion: always`）

---

## 文档关系

本文档是 LLMs Wiki 的功能模块之一，与以下文档配合使用：

- **[LLMs-wiki-basic.md]** — 基础架构和设计哲学（Schema 概念）
- **[LLMs-wiki-skills.md]** — 操作技能
- **[LLMs-wiki-MCP.md]** — MCP Server 列表和配置
