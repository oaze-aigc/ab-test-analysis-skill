# AB测试分析 Skill · A/B Test Analysis

触发词：**「帮我分析AB测试」**

A/B 测试全流程：假设与主指标、样本量与功效、随机化与 SRM 检查、显著性与置信区间、偷看与多重比较，上线决策如实呈现不确定性。A/B test analysis: power, SRM checks, significance with confidence intervals, no peeking tricks.

这是「百个 Skill」计划中的数据分析类通用中文 skill，适用于 Muse / Claude Code 等支持 Agent Skills 的工具。把数据、口径与目标说清，agent 会按 SKILL.md 的边界、步骤、公式口径与质量检查执行，并如实报告样本量、显著性与不确定性。

## 安装

```bash
git clone https://github.com/oaze-aigc/ab-test-analysis-skill.git
# 方式一：把仓库里的 SKILL.md 放进你的 skills 目录（目录名用下划线名）
mkdir -p ~/workspace/custom-skills/ab_test_analysis
cp ab-test-analysis-skill/SKILL.md ab-test-analysis-skill/skill.yaml ~/workspace/custom-skills/ab_test_analysis/
# 方式二：支持 skills/<name>/SKILL.md 布局的工具，直接使用仓库内镜像
cp -r ab-test-analysis-skill/skills/ab-test-analysis ~/.claude/skills/  # 路径按你的工具调整
```

安装后对 agent 说「帮我分析AB测试」并附上数据与目标即可触发。

## 仓库结构

- `SKILL.md` — skill 本体（边界 / 需求确认 / 步骤流程与公式口径 / 输出格式 / 质量检查）
- `skills/ab-test-analysis/SKILL.md` — 同内容镜像，兼容按目录发现的工具
- `skill.yaml` — 元数据（版本 0.1.0）
- `examples/example.md` — 使用示例（示例数据为虚构演示，已标注）
- `CHANGELOG.md` / `LICENSE`（MIT）

## 边界

- 不编造数据：无来源数字不写成事实，估算标注方法与区间。
- 样本量、显著性、覆盖范围如实说明；结论分级（事实/推断/不能得出）。
- 个人数据只做聚合与脱敏。



## License

MIT © 2026 oaze-aigc
