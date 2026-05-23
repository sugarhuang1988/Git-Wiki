# LLMs Wiki — MCP Server 集成

> 独立功能模块：通过 MCP（Model Context Protocol）为 LLMs Wiki 接入外部数据源，扩展 Agent 的搜索、学术、知识管理能力。
>
> 前置依赖：本文档基于 **[LLMs-wiki-basic.md]** 定义的架构。MCP 配置文件的创建方法参见 **[LLMs-wiki-config.md]**。

---

## 一、MCP 概述

MCP（Model Context Protocol）是 Agent Code 工具与外部数据源之间的标准协议。通过 MCP Server，Agent 可以直接搜索学术论文、读取网页、操作 Obsidian 笔记等。

**优势**：
- 结构化调用：JSON-RPC 协议，参数和返回值都有 schema
- 跨工具兼容：同一个 MCP Server 可被 Claude Code、Kimi Code、Kiro 等共用
- 原生集成：支持 MCP 的 Agent 工具会自动发现可用工具

---

## 二、MCP Server 清单

### 2.1 知识管理

| Server | 功能 | Wiki 用途 |
|:--|:--|:--|
| **Obsidian** | 读写笔记、搜索、标签管理、frontmatter 操作 | Wiki 页面的 CRUD、标签审计、目录扫描 |
| **Notion** | 搜索页面和数据库、读写内容 | 从 Notion 迁移数据到 Wiki |

### 2.2 学术研究

| Server | 功能 | Wiki 用途 |
|:--|:--|:--|
| **Arxiv** | 搜索论文、下载 PDF、读取全文 | DeepResearch 的论文来源 |
| **ScholarAI** | 搜索学术论文、获取引用信息 | 学术来源查询 |
| **Semantic Scholar** | 学术论文搜索、引用关系图谱 | 文献综述和引用追踪 |
| **Zotero** | 本地参考文献管理 | 引用管理和文献收集 |

### 2.3 网络搜索

| Server | 功能 | Wiki 用途 |
|:--|:--|:--|
| **Brave Search** | 网络搜索 API | 通用信息搜索 |
| **Fetch** | 获取 URL 内容 | 读取网页并转为 Markdown |
| **Wikipedia** | 搜索和读取 Wikipedia 条目 | 基础知识查询 |

### 2.4 技术开发

| Server | 功能 | Wiki 用途 |
|:--|:--|:--|
| **GitHub** | 搜索代码、读取仓库、管理 Issue/PR | 从代码仓库提取知识 |
| **GitHub Knowledge Base** | 读取公开仓库的文档 | 开源项目文档索引 |

### 2.5 数据存储

| Server | 功能 | Wiki 用途 |
|:--|:--|:--|
| **DuckDB** | 混合文档搜索（全文+向量） | 大规模 Wiki 的本地搜索引擎 |

---

## 三、配置方式

### 3.1 各工具配置路径

| Agent 工具 | MCP 配置路径 | 验证方式 |
|:--|:--|:--|
| Claude Code | `.claude/.mcp.json` 或全局 `~/.mcp.json` | `/mcp` 命令 |
| Kimi Code | `.kimi/settings/mcp.json` 或全局 | MCP Server 视图 |
| Kiro | `.kiro/settings/mcp.json` | 侧边栏 MCP 视图 |
| Codex | `.codex-plugin/plugin.json` 或 `.mcp.json` | 自动检测 |

> 各工具的详细目录结构和配置方法参见 **[LLMs-wiki-config.md]**。

### 3.2 通用配置格式

```json
{
  "mcpServers": {
    "server-name": {
      "command": "npx | uvx | python -m",
      "args": ["..."],
      "env": {
        "API_KEY": "..."
      }
    }
  }
}
```

### 3.3 安装命令速查

| MCP Server | 安装命令 | 需要 API Key |
|:--|:--|:--:|
| Obsidian | `npx -y obsidian-mcp-server@latest` | Obsidian Local REST API |
| Arxiv | `uvx arxiv-mcp-server` | 无 |
| ScholarAI | `npx -y scholarai-mcp@latest` | ScholarAI |
| Semantic Scholar | `python -m semantic_scholar_mcp` | 可选 |
| Zotero | `python -m zotero_mcp_server` | 无（本地 API） |
| GitHub | `npx -y @modelcontextprotocol/server-github` | GitHub PAT |
| Brave Search | `npx -y @modelcontextprotocol/server-brave-search` | Brave Search |
| Fetch | `npx -y @modelcontextprotocol/server-fetch` | 无 |
| Wikipedia | `python -m wikipedia_mcp_server` | 无 |
| DuckDB | `python -m duckdb_hybrid_doc_search` | 无 |
| Notion | `npx -y @modelcontextprotocol/server-notion` | Notion Integration Token |

---

## 四、场景组合

### 场景 A：学术研究员

**目标**：论文搜索、下载、阅读、摘要、引用管理

```
推荐组合：ScholarAI + Arxiv + Semantic Scholar + Zotero + Obsidian
```

```json
{
  "mcpServers": {
    "obsidian": {
      "command": "npx",
      "args": ["-y", "obsidian-mcp-server@latest"],
      "env": { "OBSIDIAN_API_KEY": "你的Key" }
    },
    "arxiv": {
      "command": "uvx",
      "args": ["arxiv-mcp-server", "--storage-path", "./1-Raw/papers"]
    },
    "scholarai": {
      "command": "npx",
      "args": ["-y", "scholarai-mcp@latest"],
      "env": { "SCHOLARAI_API_KEY": "你的Key" }
    }
  }
}
```

### 场景 B：技术开发者

**目标**：代码搜索、技术文档、网络查询

```
推荐组合：GitHub + GitHub Knowledge Base + Brave Search + Fetch + Obsidian
```

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "你的PAT" }
    },
    "brave-search": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-brave-search"],
      "env": { "BRAVE_API_KEY": "你的Key" }
    },
    "fetch": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-fetch"]
    }
  }
}
```

### 场景 C：知识库建设者

**目标**：广泛收集信息、整理归档、搜索增强

```
推荐组合：Brave Search + Fetch + Wikipedia + Obsidian + DuckDB
```

```json
{
  "mcpServers": {
    "brave-search": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-brave-search"],
      "env": { "BRAVE_API_KEY": "你的Key" }
    },
    "fetch": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-fetch"]
    },
    "wikipedia": {
      "command": "python",
      "args": ["-m", "wikipedia_mcp_server"]
    }
  }
}
```

### 场景 D：自动化研究

**目标**：端到端的研究流水线（本地模型可选）

```
推荐组合：Local Deep Research + Arxiv + Brave Search + Fetch + Obsidian
```

---

## 五、验证与故障排查

### 验证连接

```bash
# Claude Code
claude → /mcp

# Kimi Code
kimi → MCP Server 视图

# Kiro
kiro → 侧边栏 MCP 视图
```

### 常见问题

| 问题 | 原因 | 解决 |
|:--|:--|:--|
| Server 显示未连接 | 路径配置错误 | 检查 `command` 是否可执行 |
| API Key 错误 | 环境变量未设置 | 检查 `env` 配置是否正确 |
| 端口冲突 | 本地服务端口占用 | 修改配置或关闭冲突服务 |
| Obsidian 连接失败 | 插件未启用 REST API | 启用手动输入 Local REST API 插件 |

---

## 文档关系

本文档是 LLMs Wiki 的功能模块之一，与以下文档配合使用：

- **[LLMs-wiki-basic.md]** — 基础架构和设计哲学
- **[LLMs-wiki-skills.md]** — 操作技能（Ingest / DeepResearch 等）
- **[LLMs-wiki-config.md]** — 配置文件的具体创建方法
