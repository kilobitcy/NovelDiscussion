# 小说多 Agent 深度讨论系统

## 项目概述
纯 Claude Code 原生的多 Agent 讨论系统，通过 Skills 流水线对小说创意进行深度讨论和打磨。

## 使用方式
```
/novel-discuss --input input/story-idea.md --depth 3 --extra-agents "阿加莎·克里斯蒂,马伯庸"
```

## 项目结构
- `skills/novel/agents/` — 角色定义文件
- `input/` — 小说思路输入文件
- `docs/novel-discussion/` — 讨论输出目录
- `~/.claude/skills/novel-*/` — Skill 定义文件（用户本地）

## 设计文档
- `docs/superpowers/specs/2026-04-07-novel-multi-agent-discussion-design.md`

# github repo url：git@github.com:kilobitcy/NovelDiscussion.git