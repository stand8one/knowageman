---
title: LLM Agents Overview
created: "2026-04-16T08:40:00Z"
updated: "2026-04-16T08:40:00Z"
tags: [ai, agents, llm, karpathy]
summary: 基于 Karpathy 讲座整理的 LLM Agent 核心设计理念与架构组件
---

# LLM Agents Overview

## 背景

LLM Agent 是 2025-2026 年 AI 领域最重要的技术范式之一。Andrej Karpathy 在内部讲座中系统阐述了 LLM Agent 的本质：**"会使用工具的 LLM"**。本页面整合自 Karpathy 讲座笔记与 2026 Agent 生态报告。

## 核心概念

### LLM Agent 的本质

- 传统 LLM：**被动**响应机器（输入文本 → 输出文本）
- LLM Agent：**主动**行动主体（感知 → 规划 → 行动 → 观察 → 循环）

### 三大组件

LLM Agent 由三个核心组件构成：

1. **工具使用（Tool Use）**
   - 查询工具：搜索、数据库查询、API 调用
   - 操作工具：写文件、发送消息、执行代码
   - 反馈工具：代码执行结果、搜索结果、用户响应
   - 设计原则：接口足够简单，LLM 能零样本泛化

2. **规划（Planning）**
   - ReAct（Reasoning + Acting）：思考一步、执行一步、观察结果、再思考
   - Self-Ask：将复杂问题分解为子问题，逐个击破
   - Karpathy 强调：**不要一次性规划整个任务**，规划和执行应交错进行

3. **记忆（Memory）**
   - 短期记忆（Working Memory）：当前对话上下文
   - 情景记忆（Episodic Memory）：历史交互记录
   - 语义记忆（Semantic Memory）：结构化的知识库（本 wiki 即为语义记忆）

## 关键技术

### ReAct 框架

> Synergizing Reasoning and Acting in Language Models
> 来源：[[llm-agents-overview]]（基于 Karpathy 讲座）

ReAct 让 LLM 交替进行推理和行动，每一步都可以利用中间结果动态调整后续计划。

### LLM Wiki 模式

Karpathy 提出的核心理念：**把个人知识库当成代码库来维护**

| 代码世界 | LLM Wiki |
|----------|----------|
| IDE（Obsidian） | 笔记工具 |
| LLM | 程序员 |
| Wiki 页面 | 代码文件 |
| Ingest | Code Review + Commit |
| Query | Read + Run |
| Lint | Linter + Type Check |

**核心洞察**：Wiki 的内容质量取决于 LLM 的维护频率和上下文质量，而非笔记工具本身。

## 为什么是 Obsidian？

- **本地优先**：所有数据在本地，不依赖云服务
- **数据主权**：符合隐私敏感场景
- **文件系统直接访问**：LLM 操作效率高
- **双向链接**：支持 `[[wikilink]]` 语义关联

## raw vs wiki 分层

- `raw/`：**原始数据**，永远不修改，保证可审计性和可回溯性
- `wiki/`：**LLM 编译产物**，可被 LLM 任意修改

## 相关概念

- [[ai-agent-landscape-2026]] — 2026 年 Agent 生态全景
- [[pkm-personal-knowledge-management]] — PKM 实践指南
- [[llm-agents-overview]] — 本页面（自链接）

## 待补充

- [[TODO: 补充 ReAct 论文原文链接对应的 wiki 页面]]
- [[TODO: 补充国内 LLM Agent 厂商的具体产品对比]]

## 参考来源

- raw/karpathy-llm-agents-lecture-notes.md
- 2026 AI Agent 生态全景报告（ai-agent-landscape-2026.md）
