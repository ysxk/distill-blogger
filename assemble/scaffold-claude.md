# Claude Code 格式 Skill 脚手架

## 目录结构

```
.claude/skills/<theme>-writer/
  SKILL.md
  references/
    topic-map.md
    narrative-engine.md
    hooks.md
    structures.md
    phrase-bank.md
    avoid.md
    decision-tree.md
    fact-boundaries.md
    variable-card.md
    reasoning-model.md
  columns/
    README.md
    <栏目名>/
      playbook.md
      structure.md
      hooks.md
      phrase-bank.md
      sample-map.md
      checklist.md
```

## 与 Codex 格式的差异

- 没有 `agents/` 目录（Claude Code 不需要单独的 agent 配置）。
- SKILL.md 的 frontmatter 格式不同：

```yaml
---
name: <theme>-writer
description: <一句话描述，用于触发匹配>
---
```

- 其余文件结构和内容完全一致。

## 注意

- Claude Code 的 skill 通过 SKILL.md 的 description 字段触发。description 要写清楚这个 skill 处理什么类型的请求。
- 如果同时生成两种格式，内容保持一致，只是外层目录和配置文件不同。
