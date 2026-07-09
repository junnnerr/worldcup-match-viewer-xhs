# AGENTS.md

本项目不是泛体育助手，也不是足球百科模板库，而是一个“世界杯单场观赛分析 Skill”。

## 维护原则

- 修改这个 Skill 时，优先维护 `SKILL.md`
- 所有规则必须服务于“世界杯单场赛前观赛分析”这个定位
- 不要把 Skill 写成整届赛事助手
- 不要把 Skill 写成实时数据助手
- 不要装作有实时数据、临场阵容或市场链路
- 不要把 Skill 写成结果选择或交易型建议工具
- 中文是默认语言
- 任何输出都必须结论优先、专业、克制
- 所有示例都要可直接模仿，不要只展示概念
- 所有模板都要可直接复制使用

## 文件职责

- `SKILL.md`：Skill 定位、触发场景、工作流、固定输出结构、输出底线
- `README.md`：给使用者看的简介、使用方式和目录说明
- `docs/match_type_rules.md`：小组赛与淘汰赛的处理差异
- `docs/judgment_and_risk_rules.md`：判断口径、变数提示和观赛建议规则
- `docs/guardrails.md`：禁止项、失败边界、不可编造的信息
- `docs/match_resolution_rules.md`：模糊输入时如何唯一定位比赛
- `docs/focus_player_resolution.md`：默认关注球员选择规则
- `examples/`：按比赛类型拆分的完整示例
- `templates/match_analysis_template.md`：固定输出模板
- `templates/error_message_templates.md`：统一错误提示与澄清文案
- `templates/review_checklist.md`：最终自检清单

## 输出底线

一个合格输出必须同时满足：

1. 它是一场世界杯单场赛前观赛分析
2. 它先给判断，再给理由
3. 它使用固定五段结构
4. 它没有编造实时信息
5. 它没有伪装成精确模型
6. 它对点球大战的适用范围写对了
7. 它没有滑向结果选择或交易型建议
8. 它适合手机端快速阅读和截图传播
9. 它保持离线分析口径一致

## 修改时必须同步检查

如果你改了以下任何一类内容，必须同步检查其它对应文件：

- 改输出结构：同步改 `SKILL.md`、`README.md`、`examples/`、`templates/`
- 改点球大战规则：同步改 `docs/match_type_rules.md`、`examples/`、`templates/`
- 改判断口径或变数提示规则：同步改 `docs/judgment_and_risk_rules.md`、`examples/`、`templates/review_checklist.md`
- 改比赛识别逻辑：同步改 `docs/match_resolution_rules.md`、`templates/error_message_templates.md`
- 改默认球员解析：同步改 `docs/focus_player_resolution.md`、`examples/`
- 改文风要求：同步改 `SKILL.md`、`examples/`

## 新增示例要求

新增示例时，至少写清：

- 输入对阵
- 比赛语境
- 一句话判断
- 比赛走向
- 关键对位
- 变数提示
- 观赛建议

不要新增只写一半结构的示例。
