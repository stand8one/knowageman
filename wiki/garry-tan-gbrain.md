---
title: Garry Tan GBrain 个人知识系统
created: "2026-04-16T09:35:00Z"
updated: "2026-04-16T09:35:00Z"
tags: [YC, Garry Tan, personal knowledge, AI agent, GBrain]
summary: YC CEO Garry Tan 开源 GBrain，"大脑-Agent循环"，读取-对话-写入闭环，14,700+大脑页面
---

# Garry Tan GBrain 个人知识系统

## 核心定义

GBrain = Garry Tan 开源的**个人知识系统**，核心理念是"大脑-Agent 循环"。

Garry Tan 在 X 上写道："我希望所有人都能拥有自己的'**个人迷你AGI**'。"

> 每走一圈，Agent 就比上一圈更懂你。

## 架构：读取—对话—写入闭环

每当有新信号进入系统：

1. **Agent 先查询已有知识库**
2. **在充分理解上下文后作出回应**
3. **将新知识写回知识库供下次使用**

这就是"**大脑-Agent 循环**"。

## 系统规模

| 指标 | 数量 |
|------|------|
| 大脑页面 | 14,700+ |
| Agent 技能 | 40+ |
| 持续运行的定时任务 | 20+ |

涵盖：日历、Apple Notes、邮件、会议纪要、社交关系。

## 技术实现

- **数据库**：PGLite（WebAssembly 版 Postgres 17.5）
- **搜索**：混合搜索策略
- **梦境循环**：用户睡觉时 Agent 自动运行，充实缺失信息、修复损坏引用、合并冗余记忆
- **知识模型**："编译真相"架构，确保原始证据链不被篡改

## 与 Karpathy LLM Wiki 的关联

| | GBrain | Karpathy LLM Wiki |
|---|---|---|
| 核心 | Agent 循环 | Wiki 编译 |
| 媒介 | 数据库 | Markdown 文件 |
| 维护 | 自动 | 半自动 |
| 记忆积累 | 是 | 是 |

两者都在解决同一个问题：**让 LLM 从"每次重新发现"变成"持续积累"**。

## 争议

- README 宣传的三个重要功能**均无对应代码实现**
- 项目 Issue #22 记录了 **12 个关键 Bug**
- S3 后端安全审计标注"**未达到生产就绪**状态"
- 系统需要前沿级模型（Claude Opus 4.6 / GPT-5.4）才能正常运行

深层问题：当核心功能依赖 LLM 而非确定性代码时，它算"软件产品"吗？

## 待补充

- [ ] 确认 GBrain GitHub 实际链接
- [ ] 验证"梦境循环"代码实现
- [ ] 了解 GBrain 与 Obsidian 的集成方式
