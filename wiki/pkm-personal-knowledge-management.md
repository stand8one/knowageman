---
title: PKM Personal Knowledge Management
created: "2026-04-16T08:44:00Z"
updated: "2026-04-16T08:44:00Z"
tags: [pkm, productivity, knowledge, tools]
summary: PKM个人知识管理实践指南，基于Tiago Forte BASB体系与LLM增强策略
---

# PKM Personal Knowledge Management

## 背景

PKM（Personal Knowledge Management）是一套个人用于捕获（Capture）、组织（Organize）、提炼（Distill）和输出（Express）知识的系统性方法论。核心目标：**让知识在需要时能够被快速找到，而不是被"存储后遗忘"**。

## 核心理念

### BASB 体系（Tiago Forte "Building a Second Brain"）

CODE 四阶段：
- **Capture**：捕获有价值的知识点（"Everything is a draft"）
- **Organize**：按项目/领域/资源分类整理
- **Distill**：渐进式提炼核心观点
- **Express**：输出成果（文章、项目、决策）

### PARA 体系（组织策略）

- **Project**：当前正在进行的项目（有明确截止日期）
- **Area**：长期责任领域（健康、财务、技术）
- **Resource**：感兴趣但暂不行动的主题
- **Archive**：已完成或暂时搁置的内容

### 信息过载的解法

**核心原则**：不要试图记住所有东西，而是建立一个**可靠的检索系统**。将大脑的记忆负担外包给外部系统，让大脑专注于思考和创造。

## 渐进式总结（Progressive Summarization）

Tiago Forte 提出的知识提炼方法：

1. 第一遍：标注关键段落
2. 第二遍：对关键段落加粗
3. 第三遍：为加粗内容写一句话总结
4. 第四遍：提炼到能回答"这篇文章讲了什么"的程度

**核心洞察**：知识的价值不在于存储，而在于**被调用和连接的次数**。

## PKM 与 LLM 的结合

### 传统 PKM 的瓶颈
- 人工标注成本高
- 检索依赖精确关键词
- 难以发现隐藏关联

### LLM 能解决的问题
- **自动摘要**：无需人工渐进式总结
- **语义检索**：用自然语言而非关键词搜索
- **关系发现**：自动发现页面间潜在联系
- **知识补全**：识别 wiki 空白并建议补充

### LLM Wiki 的独特价值

基于 Karpathy 的 LLM Wiki 理念：
- Wiki 是**语义记忆**的外部存储
- LLM 是**语义检索和推理**的引擎
- Ingest = 将外部知识编译进语义记忆
- Query = 从语义记忆中检索和推理

**本质**：LLM Wiki 不是更高级的笔记工具，而是一个**会自我维护的知识活体**。

## 推荐工具栈（2026年）

| 场景 | 工具 | 说明 |
|------|------|------|
| 笔记存储 | Obsidian | 本地优先，Markdown 原生 |
| 知识库 | Notion | 结构化，适合团队 |
| 阅读标注 | Readwise + Reader | 跨平台高亮同步 |
| AI 增强 | OpenClaw / Claude | LLM 语义检索和写入 |
| 快速笔记 | Apple Notes / Notion Quick Add | 瞬时捕获 |
| 卡片盒 | Logseq / Roam Research | 双链笔记，适合 Zettelkasten |

## 常见误区

1. **工具崇拜**：花太多时间选工具，而不是积累知识
2. **完美主义**：追求"完美的笔记系统"，永远不开始使用
3. **过度结构化**：建立过于复杂的分类体系，难以维护
4. **只存不看**：捕获了很多，但从不回顾
5. **缺乏输出**：把笔记当成终点，而不是起点

**核心原则**：一个"足够好且一直在用"的系统，远比"完美但不用"的系统有价值。

## 相关概念

- [[llm-agents-overview]] — LLM Agent 的语义记忆架构
- [[ai-agent-landscape-2026]] — 编码 Agent 产品生态
- [[pkm-personal-knowledge-management]] — 本页面（自链接）

## 待补充

- [[TODO: 补充 Logseq vs Obsidian 具体对比]]
- [[TODO: 补充实际 PKM 工作流示例]]


## 参考来源

- raw/pkm-personal-knowledge-management-guide.md
