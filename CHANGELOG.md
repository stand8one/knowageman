# Changelog

All notable changes to boss-wiki-agent are documented here.

## [agents/v0.1.0] — 2026-04-16

### Added
- 初始化 boss-wiki-agent 知识库
- 三层架构：raw/ / wiki/ / AGENTS.md (Schema)
- Karpathy LLM Wiki 模式：Ingest / Query / Lint 三大动作
- 初始内容：5篇 raw 文章，6个 wiki 页面
- Obsidian 兼容的 frontmatter + wikilink 规范

## [agents/v0.2.0] — 2026-04-16

### Added
- 版本控制规范（Git commit 流程 + Conventional Commits）
- 分支策略：main / dev / feat/*
- AGENTS.md 版本标签（git tag）机制
- CHANGELOG.md
- Commit message 模板

### Changed
- AGENTS.md 新增"版本控制"章节

## [agents/v0.2.1] — 2026-04-16

### Added
- .gitignore 文件
- TEST_REPORT.md（63场景测试报告）
