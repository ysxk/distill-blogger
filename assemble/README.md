# 阶段 4：Skill 组装

## 目标

把阶段 3 的分析结果转化为完整的题材 Skill 目录结构，可以直接用于出稿。

## 输入

- `data/<blogger>/<theme>-pattern-analysis.md`（已确认的栏目模型）
- `data/<blogger>/theme-map.md`（题材边界定义）

## 执行步骤

1. 逐题材组装。每次处理一个题材。
2. 确定产出格式（Codex / Claude Code / 两者都要）。
3. 按对应的 scaffold 文档创建目录结构。
4. 按各 spec 文档填写每个文件的内容。
5. 向用户报告：该题材 Skill 的完整文件列表和各文件摘要。
6. 等待用户确认后处理下一个题材。

## 完成标准

- 每个题材有完整的 Skill 目录结构。
- SKILL.md 有清晰的定位、路由和工作流。
- references/ 覆盖题材级的选题、叙事、钩子、结构、语感和禁忌。
- columns/ 下每个正式栏目有完整的 6 文件套件。
- 候选栏目（样本不足）只生成 playbook.md 和标注，不强行补全其他文件。
