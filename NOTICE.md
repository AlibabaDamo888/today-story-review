# NOTICE

本仓库是 **Today 改造版**，以 [zenstory-ai/oh-story](https://github.com/zenstory-ai/oh-story) 的 `skills/story-review` v1.1.1 为上游改写（MIT，© 2025-2026 oh-story-claudecode；2026-12-28 查询 9,973 ★）。

## 改了什么

- `SKILL.md`：重写为 Today 版入口——**默认直接走原版 solo 模式**（单会话三视角直审），删掉宿主派发子 Agent 的 Phase 2/3 与各宿主角色探测表；保留审稿标准、场景分流、平台表、体检命令、面向作者的报告要求与严重度白话映射；把上游 `/story-deslop`、`/story-long-write` 等配套技能改用白话指路（本仓库不含这些技能）。
- `references/solo.md`、`references/quality-rubric.md`、`references/rubrics/*.md`、`references/short-deslop.md`、`references/batch-review.md`、`references/agent-prompts.md`、`references/review-tracking.md`、`references/style-resolution.md`：**原样保留**。
- `scripts/*.js`（check-degeneration、check-ai-patterns、ai-patterns-long/short、style-whitelist、wordcount_core、tracking_commit）：**原样保留**。

## 与上游的差异

- 不依赖宿主子 Agent；`full`/`lean` 多视角并行在 Today 里以单会话三视角直审（solo）替代。
- 不提供 `/story-setup`、`/story-deslop`、`/story-long-write` 等配套技能。

## 版权

- 上游：© 2025-2026 oh-story-claudecode，MIT，见 `LICENSE`。
- Today 适配改动同样以 MIT 发布。
