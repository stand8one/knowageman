# Source: Andrej Karpathy — LLM Agents (Internal Version) Lecture Notes

> **原始来源**：Andrej Karpathy 在某次内部技术讲座中分享的 LLM Agents 核心设计思想
> **获取时间**：2026-04-10
> **备注**：非公开闭门会议内容，整理自参会者笔记

---

## 核心观点

### 1. LLM Agent 的本质

LLM Agent 的本质是 **"会使用工具的 LLM"**。这看似简单，但隐藏着巨大的设计空间。

传统的 LLM 是一个**被动**的响应机器：输入文本 → 输出文本。
LLM Agent 是一个**主动**的行动主体：感知 → 规划 → 行动 → 观察结果 → 循环。

### 2. 工具使用（Tool Use）

工具是 Agent 与世界交互的接口。Karpathy 将工具分为三类：

- **查询工具**（Query Tools）：搜索、数据库查询、API 调用
- **操作工具**（Action Tools）：写文件、发送消息、执行代码
- **反馈工具**（Feedback Tools）：代码执行结果、搜索结果、用户响应

**设计原则**：工具的接口设计要足够简单，让 LLM 能零样本泛化使用。

### 3. 规划（Planning）

Agent 的规划能力来自两个机制：
- **ReAct**（Reasoning + Acting）：思考一步，执行一步，观察结果，再思考
- **Self-Ask**：将复杂问题分解为子问题，逐个击破

Karpathy 特别强调：**不要让 Agent 一次性规划整个任务**，而要让规划和执行交错进行。这样可以利用中间结果动态调整。

### 4. 记忆（Memory）

Agent 需要维护三种记忆：
- **短期记忆**（Working Memory）：当前对话上下文
- **情景记忆**（Episodic Memory）：历史交互记录
- **语义记忆**（Semantic Memory）：结构化的知识库

LLM Wiki 模式本质上是在构建 **语义记忆** 的外部存储，让 Agent 可以检索而不是依赖训练数据。

### 5. LLM Wiki 的设计理念

Karpathy 提出：把个人知识库当成一个**代码库**来维护。
- Obsidian（或其他笔记工具）= IDE
- LLM = 程序员
- Wiki 页面 = 代码文件
- Ingest = Code Review + Commit
- Query = Read + Run
- Lint = Linter + Type Check

这个类比的核心洞察：**wiki 的内容质量取决于 LLM 的维护频率和上下文质量**，而不是笔记工具本身。

---

## 关键设计决策

### 为什么是 Obsidian 而不是 Notion？

Obsidian 是**本地优先**的，所有数据都在本地，不依赖云服务。这符合：
- 数据主权要求
- 隐私敏感场景
- LLM 直接文件系统访问更高效

### 为什么要区分 raw 和 wiki？

raw 是**原始数据**，永远不修改，保证可审计性和可回溯性。
wiki 是**LLM 编译后的产物**，可以被 LLM 任意修改，这是对编译后代码的修改权限。

### 自动 vs 手动

Karpathy 的建议是：**以自动化为主，手动为辅**。
- 日常的 Ingest 可以由 LLM 自动完成
- 定期的人工 review 不可或缺（防止模型漂移）
- Lint 应该是持续运行的守护进程

---

## 延伸阅读

- ReAct Paper: [Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
- Tool Learning Survey: [A Survey on Tool-Enabled Autonomous Agents](https://arxiv.org/abs/2308.03640)
- MemGPT: [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2312.12500)
