# distill-blogger

从任意博主的字幕/文案素材中，分阶段蒸馏出完整的写作工作台。

## 这是什么

一个 Claude Code Skill，用于把博主的内容素材（SRT 字幕、文案文本）拆解为可复用的写作体系。产出不是仿写模板，而是一套结构化的写作方法论——题材分类、栏目结构、叙事模型、口语节奏、表达手法。

适用于任何内容领域的博主：文史、科技、生活、财经、教育……只要有足够的素材样本，就能蒸馏出写作体系。

## 核心理念

**题材是骨架，栏目是器官，手法是肌肉。**

蒸馏的目标不是复刻博主原句，而是提取方法：
- 题材体系（写什么领域）
- 栏目结构（用什么结构推进）
- 口语节奏（怎么说）
- 情绪收束（怎么收）

## 工作流程

分 5 个阶段，每阶段结束等用户确认再继续：

| 阶段 | 做什么 | 产出 |
|------|--------|------|
| 1 清洗 | 去时间戳，按语义重新断句分段 | 干净的纯文本 |
| 2 分类 | 识别博主覆盖的题材，归类素材 | 题材地图 |
| 3 分析 | 识别栏目，提取结构变量模型 | 栏目模式分析 |
| 4 组装 | 生成完整的题材 Skill 文件 | 可用的写作 Skill |
| 5 路由 | 串联所有题材，提取公共手法 | 完整工作台 |

全程由 Claude 完成，不依赖外部脚本。

## 目录结构

```
distill-blogger/
  SKILL.md                    # 主入口
  clean/                      # 阶段1：清洗规则、格式约定、样例
  classify/                   # 阶段2：题材识别方法论、格式约定、样例
  analyze/                    # 阶段3：栏目识别、变量提取方法、格式约定、样例
  assemble/                   # 阶段4：Skill组装规范（Codex + Claude Code 双格式）
  route/                      # 阶段5：全局路由规范
  methodology/                # 跨阶段共享：设计原则、质检清单、术语表
```

## 使用方式

### Claude Code

把 `distill-blogger/` 目录放入项目的 `.claude/skills/` 下：

```bash
cp -r distill-blogger/ your-project/.claude/skills/distill-blogger/
```

然后在 Claude Code 中说"蒸馏这个博主"或"帮我分析这批素材的写作体系"即可触发。

### Codex

把 `distill-blogger/` 目录放入项目的 `.codex/skills/` 下，同样可用。

## 输入要求

- 素材格式：SRT 字幕文件、纯文本文案、或混合格式
- 素材量：单题材建议 5 篇以上（3 篇以下只能产出候选模型）
- 组织方式：放在一个目录下即可，不需要预先分类

## 产出示例

蒸馏完成后会生成这样的工作台结构：

```
AGENTS.md                         # 全局路由
skills/
  history-figures-writer/         # 题材 Skill
    SKILL.md
    references/                   # 题材级规则
      topic-map.md
      narrative-engine.md
      hooks.md
      structures.md
      phrase-bank.md
      avoid.md
    columns/                      # 栏目级写法
      反差纠偏/
        playbook.md
        structure.md
        hooks.md
        phrase-bank.md
        sample-map.md
        checklist.md
      人物高光/
        ...
shared/
  expression-methods/             # 跨题材公共手法
    hook-patterns.md
    oral-rhythm.md
    ...
```

## 设计决策

**为什么不用脚本做清洗？**

SRT 的断句是按时间切的，不是按语义切的。Claude 能判断哪些行应该合并、哪里应该断段，脚本做不到这个判断。

**为什么不硬编码栏目名？**

这个 Skill 要服务任意博主。文史博主有"反差纠偏"，科技博主可能有"原理拆解"，生活博主可能有"踩坑避雷"。栏目必须从素材中归纳，不能预设。

**为什么分阶段确认？**

蒸馏是个判断密集的过程。题材划分、栏目识别、变量提取都需要人工审核。一口气跑完容易在早期阶段出错，后面全部白做。

## License

MIT
