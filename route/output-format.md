# 最终产出目录结构

蒸馏完成后，工作台的完整目录结构应为：

```
<project-root>/
  AGENTS.md                           # 全局路由入口
  
  .codex/skills/                      # Codex 格式（如选择生成）
    <theme-a>-writer/
      SKILL.md
      agents/openai.yaml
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
        <栏目1>/
          playbook.md
          structure.md
          hooks.md
          phrase-bank.md
          sample-map.md
          checklist.md
        <栏目2>/
          ...
    <theme-b>-writer/
      ...
  
  .claude/skills/                     # Claude Code 格式（如选择生成）
    <theme-a>-writer/
      SKILL.md
      references/
        ...
      columns/
        ...
    <theme-b>-writer/
      ...
  
  shared/
    expression-methods/
      hook-patterns.md
      oral-rhythm.md
      reversal-techniques.md
      emotional-lift.md
      ending-patterns.md
      engagement.md
  
  data/
    cleaned/<blogger>/                # 阶段 1 产出
      <date>-<title>.txt
    <blogger>/
      theme-map.md                    # 阶段 2 产出
      <theme>-pattern-analysis.md     # 阶段 3 产出
  
  text_agent/                         # 原始素材（按题材分类后）
    <题材1>/
      <栏目1>/
        <原始文件>.srt
      <栏目2>/
        ...
    <题材2>/
      ...
  
  outputs/
    drafts/                           # 草稿输出
    rewrites/                         # 改稿输出
    topic-plans/                      # 选题规划输出
```

## 检查清单

- [ ] AGENTS.md 存在且路由表完整
- [ ] 每个正式题材有对应的 Skill 目录
- [ ] 每个 Skill 的 SKILL.md 有完整的 frontmatter 和工作流
- [ ] 每个正式栏目有完整的 6 文件套件
- [ ] shared/ 只包含跨题材公共手法
- [ ] data/ 保留了中间分析产物
- [ ] text_agent/ 的素材按题材和栏目归类
- [ ] outputs/ 目录结构就绪
