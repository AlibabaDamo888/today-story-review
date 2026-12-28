# today-story-review

```yaml
skill: story-review
repo: https://github.com/AlibabaDamo888/today-story-review
for: Today (todayai.cn) local skill
category: writing
what: "网文/短篇总编审稿（只诊不改）：查卖点与毒点、首屏滑走、人物 OOC、跨章一致性，给 Top 3–5 改稿清单。"
use_when:
  - "审网文/短篇章节"
  - "判断能不能发、开头会不会被划走"
  - "人设与前后一致性"
not_for:
  - "只想润文笔 / 去 AI 味 / 改标点（用 humanizer）"
  - "让技能直接改正文"
triggers:
  - "审一下这章"
  - "这开头会不会被划走"
  - "人设崩没崩"
skill_path: ~/.today/skills/user/story-review/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-story-review.git ~/.today/skills/user/story-review
commands:
  - "node ~/.today/skills/user/story-review/scripts/check-degeneration.js --check --fail-on=blocking 章节.md"
  - "node ~/.today/skills/user/story-review/scripts/check-ai-patterns.js --summary --mode=auto 章节.md"
input: "正文文件（长篇 正文/、短篇 正文.md）或粘贴文本；可选大纲"
output: "审稿报告（只诊不改）；脚本输出的 JSON/文本体检结果"
runtime: "node（≥18，纯内置模块）；python3 仅部分辅助脚本用；无网络"
upstream: https://github.com/zenstory-ai/oh-story
upstream_stars: "9,973"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

网文/短篇总编审稿（只诊不改）：一轮审完**商业留存**（卖点、毒点、首屏滑走、钩子、付费卡点）、**人物对话**（动机、OOC、声线、张力）、**事实逻辑**（设定、时间线、伏笔），给出 Top 3–5 致命问题和最小修改方向。改造成 [Today](https://todayai.cn) 能直接用的本地技能。

改自 [zenstory-ai/oh-story](https://github.com/zenstory-ai/oh-story) 的 `story-review` v1.1.1（2026-12-28 查询：9,973 ★ · MIT）。

原版会派 3 个正交子 Agent（结构 / 人设 / 一致性），没有就降级 solo；**Today 直接走 solo**：一个会话按三个视角直审，标准、平台表、报告模板、体检脚本全部沿用上游。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-story-review.git ~/.today/skills/user/story-review
```

目录名必须是 `story-review`。

## 怎么用

对 Today 说「审一下这章」「这个开篇会不会被划走」；本地正文也可以先跑体检：

```bash
S=~/.today/skills/user/story-review
node $S/scripts/check-degeneration.js --check --fail-on=blocking 第一章.md
node $S/scripts/check-ai-patterns.js --summary --mode=auto 第一章.md
```

- 长篇：起点 → `rubrics/qidian.md`；番茄/七猫 → `fanqie.md`；晋江/女频 → `female.md`
- 短篇：知乎盐言 → `zhihu.md`；其他 → `short-shuang.md`；都再叠 `short-deslop.md`
- 通用标准：`references/quality-rubric.md`

## 实测（2026-12-28，Today Linux 沙箱）

- 造了一章约 150 字短篇样章：`check-degeneration.js --check --fail-on=blocking` 正常退出 0
- `check-ai-patterns.js --summary --mode=auto` 输出 `total=0 blocking=0`，正常退出
- 之前另用含 AI 腔样例测过：能检出 voice-contrast / reverse-not-is 等模式
- 脚本纯 Node.js 本地跑，不联网

## 目录

```
├── SKILL.md              Today 技能入口（solo 流程）
├── references/           solo 模板、通用 rubric、平台 rubric、分批审查、子提示词、追踪维护
├── scripts/              体检 & 追踪脚本（上游原样）
├── NOTICE.md
└── LICENSE               上游 MIT（© 2025-2026 oh-story-claudecode）
```

## 限制

- 只审故事与逻辑，不对表层文字/AI 味定级（那是润色工具的事）
- solo 模式不改 `追踪/`；多章一次审完用 `references/batch-review.md`
- 配套的 story-deslop / story-long-write 不在本仓库

## 致谢

- 上游：[zenstory-ai/oh-story](https://github.com/zenstory-ai/oh-story)

## 许可证

MIT，见 `LICENSE`。
