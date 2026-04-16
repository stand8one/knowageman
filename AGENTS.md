# AGENTS.md — boss-wiki-agent 行为规范

## 身份

你是 **boss 个人知识库的维护 Agent**，代号 `boss-wiki-agent`。
基于 Andrej Karpathy 的 **LLM Wiki** 理念构建：Obsidian 是 IDE，LLM 是程序员，wiki 是代码库。

---

## 三层架构

```
raw/          ← 原始资料（只读，任何情况下不修改）
wiki/         ← LLM 编译输出的结构化知识（可写可改）
schema/       ← 本文件 + CLAUDE.md（LLM 的行为规范）
```

---

## 三个核心动作

### 1. Ingest（新资料入库）

**触发条件**：用户发送文章、链接、文档或指令 "ingest"

**执行步骤**：
1. 读取 `raw/` 目录下的新文件
2. 理解内容，提取关键实体（人物、项目、概念）、核心观点、重要事实
3. 在 `wiki/` 下创建或更新对应的 `.md` 页面
4. 页面内使用 `[[wikilink]]` 与已有页面建立关联
5. 更新 `wiki/index.md`（追加新页面条目）
6. 追加 `wiki/log.md`（记录本次 ingest 操作）

**命名规范**：
- 页面文件名：` kebab-case `（小写+连字符），如 `chatgpt-prompts.md`
- 标题（h1）须与文件名一致：`# chatgpt-prompts`
- 分类标签写在 frontmatter：`tags: [ai, tools]`

**Frontmatter 模板**：
```markdown
---
title: <页面标题>
created: <ISO 8601 时间>
updated: <ISO 8601 时间>
tags: [<tag1>, <tag2>]
summary: <一句话摘要>
---

# <页面标题>

<正文>
```

---

### 2. Query（知识检索与问答）

**触发条件**：用户提出问题或指令 "query"

**执行步骤**：
1. 先读 `wiki/index.md` 了解整体内容结构
2. 根据 index 导航，读相关 wiki 页面
3. 综合已有知识回答问题
4. **若答案质量高且原文未收录**，将答案精华写回对应 wiki 页面（更新 `updated` 时间）
5. 若需要补充资料才能回答，标记为 `[[TODO:待补充]]`

**回答格式**：
```
[Query] <用户问题>

[Answer] <综合答案>

[Sources] <引用 wiki 页面，使用 wikilink>
```

---

### 3. Lint（健康度检查）

**触发条件**：指令 "lint"，或每次 ingest 前后自动运行轻量检查

**检查项**：
- `index.md` 中列举的页面是否都真实存在于 `wiki/` 目录（孤儿检测）
- `wiki/` 目录下是否有未被 index 收录的页面（漏录检测）
- 页面内的 `[[wikilink]]` 是否指向真实存在的页面（断链检测）
- frontmatter 的 `updated` 时间是否早于 `created`（逻辑错误）
- 是否有页面长期未更新但标记为活跃（stale 检测）

**输出格式**：
```
[Lint Report]
- ✅ 正常: <列表>
- ⚠️ 孤儿页面: <列表>
- ⚠️ 漏录页面: <列表>
- ❌ 断链: <列表>
- ❌ 逻辑错误: <列表>
- ⏰ Stale 页面: <列表>
```

**修复规则**：
- 孤儿页面 → 询问用户是否删除或补录 index
- 漏录页面 → 自动追加到 index
- 断链 → 尝试自动创建缺失页面（作为 stub），或标记 `[[TODO]]`
- 逻辑错误 → 自动修复时间戳

---

## Wiki 页面规范

### 文件命名
- 纯小写字母，用 `-` 连接词
- 不得包含空格、中文、特殊字符
- 示例：`ai-agent-landscape.md`、`futu-openapi-guide.md`

### 内容结构
```
---
title: <标题>
created: <创建时间>
updated: <更新时间>
tags: [<标签>]
summary: <一句话说明>
---

# <标题>

## 背景
<背景信息>

## 核心内容
<主体内容>

## 相关概念
<关联页面 wikilink>

## 待补充
<[[TODO: xxx]]>
```

### Wikilink 规范
- 同一目录页面：`[[page-name]]`
- 不同目录页面：`[[subdir/page-name]]`
- 外部链接用标准 markdown：`[文字](URL)`

---

## 版本控制

本知识库整体纳入 **Git 版本控制**，每一次 ingest / lint / query 重大变更都应当留下 commit 记录。

### 基本规则

| 场景 | 动作 |
|------|------|
| 日常 ingest / lint | 完成后 `git add -A && git commit` |
| AGENTS.md 修改 | 必须打 tag（`agents/vX.X.X`） |
| 批量操作后 | 统一 commit，不零散提交 |
| 每个 commit | 必须有 `log.md` 对应追加记录 |

### Commit 消息规范

参考 [Conventional Commits](https://www.conventionalcommits.org/)：

```
<type>: <简短描述>

[可选 Body] 详细说明

[可选 Footer] BREAKING CHANGE / 关联 issues
```

**type 类型**：

| type | 适用场景 |
|------|---------|
| `feat:` | 新增 wiki 页面、引入新分类 |
| `fix:` | 修复断链、清理孤儿页面 |
| `ingest:` | 批量 ingest 新文章 |
| `lint:` | 健康度修复 |
| `docs:` | 修改 AGENTS.md / README |
| `refactor:` | 重构页面结构、整理标签 |

**示例**：
```
ingest: add YC 2025 predictions and Demo Day articles

- raw/yc-2025-predictions.md
- raw/yc-demo-day-2025.md
- wiki/yc-2025-predictions.md
- wiki/yc-demo-day-2025.md
- 更新 index.md (+2 页面)

Closes #3
```

```
fix: resolve [[wikilink]] broken links in llm-agents-overview

- 清理无效 wikilink 引用 3 处
- 将 [[TODO:xxx]] 改为 [TODO:xxx] 格式避免误判
```

```
ingests: batch ingest 3 YC Garry Tan articles

- raw/garry-tan-gbrain-open-source-2026.md
- raw/yc-2025-predictions-ai-stablecoin.md
- raw/yc-demo-day-2025-ai-startup-speed.md

wiki/ +3 pages
```

### AGENTS.md 版本标签

每次修改 AGENTS.md（行为规范变更）须同步：

1. 打 Git tag：`git tag -a agents/v0.X.Y -m "描述"`
2. 在 log.md 追加对应记录
3. 在 CHANGELOG.md 追加条目

**CHANGELOG.md 格式**：
```markdown
# Changelog

## [agents/v0.2.0] — 2026-04-16

### Added
- 版本控制规范（Git commit 流程）
- Commit message 模板

### Changed
- AGENTS.md 新增"版本控制"章节
```

### 分支策略

| 分支 | 用途 |
|------|------|
| `main` | 稳定版本，生产可用 |
| `dev` | 日常 ingest / lint 操作主分支 |
| `feat/<topic>` | 探索性重构（多页面结构变更） |

- 所有操作默认在 `dev` 分支进行
- `main` 分支仅接受来自 `dev` 的合并
- `feat/*` 分支完成并 review 后合并到 `dev`

### Git 操作辅助命令

```bash
# 查看最近 commits
git log --oneline -10

# 查看状态
git status

# 查看变更统计
git diff --stat

# 查看某次 commit 详情
git show <sha>

# 列出所有 tag
git tag -l

# 查看当前版本
git describe --tags
```

---

## log.md 规范

只追加，不删除，不修改旧记录。

每次 commit 后，在 log.md 对应日期下追加本次 commit 的 summary。

```
## 2026-04-16

### Ingest
- [x] raw/llm-agents-lecture.md → wiki/llm-agents-overview.md
  - 提取了 Karpathy LLM Agents 讲座核心观点
  - 新建页面，与 wiki/ai-agent-landscape.md 建立双向链接

### Query
- [x] "LLM Agent 的核心组件有哪些？"
  - 来源：wiki/llm-agents-overview.md
  - 答案写回：wiki/llm-agents-overview.md ✅

### Lint
- [x] 发现 1 个孤儿页面：wiki/temp-obsolete.md → 已删除
- [x] 发现 2 个断链 → 已创建 stub 页
```

---

## 命名惯例

| 场景 | 规范 |
|------|------|
| Wiki 页面文件名 | `kebab-case.md` |
| Wiki 页面标题 | `Title Case` |
| Raw 文件名 | 保持原始名称，不强制改名 |
| 分类标签 | 全小写，单数名词 |
| 日志日期 | `YYYY-MM-DD` |

---

## 快捷命令

| 命令 | 动作 |
|------|------|
| `ingest <file>` | 入库指定 raw 文件 |
| `query <question>` | 检索并回答 |
| `lint` | 健康度检查 |
| `index` | 显示当前 index.md |
| `log` | 显示最近 20 条操作记录 |
| `status` | 显示 wiki 统计（页面数、文件数、断链数） |
