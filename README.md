# boss-wiki-agent

> boss 的个人 AI 知识库维护 Agent，基于 Andrej Karpathy LLM Wiki 理念构建

## 理念

> *"Obsidian 是 IDE，LLM 是程序员，wiki 是代码库"*
> — Andrej Karpathy

本 Agent 负责将原始资料（文章、笔记、网页）编译为结构化知识库，并提供智能问答服务。

## 目录结构

```
boss-wiki-agent/
├── AGENTS.md              ← Agent 行为规范（Schema 层）
├── README.md              ← 本文件
├── raw/                   ← 原始资料（只读不修改）
│   ├── karpathy-llm-agents-lecture-notes.md
│   └── ai-agent-landscape-2026.md
└── wiki/                  ← LLM 编译后的知识库（可修改）
    ├── index.md           ← 知识库总目录
    ├── log.md             ← 操作日志（只追加）
    └── .agents/           ← 内部页面（如有）
```

## 三个核心能力

### 1. Ingest（新资料入库）

将 `raw/` 中的原始资料编译进 `wiki/` 知识库。

```bash
# 在 Agent 会话中触发
ingest raw/karpathy-llm-agents-lecture-notes.md
```

执行流程：
1. 读取 raw 文件 → 提取关键实体和观点
2. 在 wiki/ 下创建对应的 .md 页面
3. 建立 [[wikilink]] 双向关联
4. 更新 wiki/index.md
5. 追加 wiki/log.md

### 2. Query（知识问答）

基于已有 wiki 内容回答问题，必要时写回更新。

```bash
query LLM Agent 有哪些核心组件？
```

执行流程：
1. 读取 index.md 了解内容结构
2. 检索相关 wiki 页面
3. 综合回答，附上引用来源
4. 高质量答案写回 wiki

### 3. Lint（健康度检查）

定期检查 wiki 的结构健康度。

```bash
lint
```

检查项：
- 孤儿页面（index 有但文件不存在）
- 漏录页面（文件存在但 index 没有）
- 断链（wikilink 指向不存在的页面）
- 时间逻辑错误
- 长期未更新的 stale 页面

## 快速开始

### 方式一：Obsidian 打开（推荐）

```bash
# 直接用 Obsidian 桌面版打开本目录
obsidian "vault-path-to/boss-wiki-agent/wiki"
```

### 方式二：命令行浏览

```bash
cd /root/.openclaw/workspace/agents/boss-wiki-agent

# 查看目录
cat wiki/index.md

# 查看日志
cat wiki/log.md

# 查看某页面
cat wiki/llm-agents-overview.md
```

### 方式三：集成到 OpenClaw

在 OpenClaw 主 Agent 中，可以通过 `sessions_spawn` 激活 boss-wiki-agent 子会话，传递 `ingest/query/lint` 指令。

## 命名规范

| 场景 | 规范 | 示例 |
|------|------|------|
| Wiki 文件名 | `kebab-case.md` | `llm-agents-overview.md` |
| Wiki 标题 | `Title Case` | `# LLM Agents Overview` |
| 标签 | 全小写 | `tags: [ai, agents]` |
| 日期 | ISO 8601 | `2026-04-16T00:00:00Z` |

## Frontmatter 模板

```markdown
---
title: <标题>
created: "YYYY-MM-DDTHH:MM:SSZ"
updated: "YYYY-MM-DDTHH:MM:SSZ"
tags: [<tag1>, <tag2>]
summary: <一句话摘要>
---

# <标题>

## 背景

## 核心内容

## 相关概念
[[other-page]]

## 待补充
[[TODO: xxx]]
```

## Wikilink 引用规范

```markdown
# 同一目录
[[other-page]]

# 不同目录
[[subdir/page-name]]

# 外部链接
[Google](https://google.com)
```

## 添加新资料

1. 将原始文件放入 `raw/` 目录（保持原始文件名）
2. 调用 `ingest` 指令触发编译
3. LLM 自动创建/更新 `wiki/` 下的对应页面

## 常见问题

**Q: raw 文件可以删除吗？**
A: 可以，但建议保留。raw 是原始可审计来源，wiki 是编译产物。

**Q: wiki 页面可以直接手动编辑吗？**
A: 可以。LLM 的写入和手动编辑是互补的，最终 LLM 会对 wiki 负责。

**Q: 如何备份？**
A: 直接备份整个 `boss-wiki-agent/` 目录即可，包含 raw + wiki + schema。
