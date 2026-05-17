# Codex 格式 Skill 脚手架

## 目录结构

```
.codex/skills/<theme>-writer/
  SKILL.md
  agents/
    openai.yaml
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

## 说明

- `agents/openai.yaml`：Codex 平台的 agent 配置，指定模型和系统提示。
- `references/`：题材级总控文档，所有栏目共享。
- `columns/README.md`：栏目索引，列出所有栏目及其一句话定位。
- `columns/<栏目>/`：每个栏目独立的写稿模块。

## 注意

- 题材名用英文 kebab-case 命名（如 `history-figures-writer`）。
- 栏目名用中文（如 `反差纠偏`）。
- 如果博主的内容领域不是中文，栏目名跟随博主语言。
