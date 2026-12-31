# glossary-467

这是 AI 术语 2960 词表中 **467 条 `DIVERGENT`（多模型分歧）记录**的发布包，源快照日期为 2026-12-26。

## 内容

- `divergent_terms.json`：从最终 2960 词表 JSON 中筛选出的 467 条原始记录，保留 `term`、`domain`、`consensus`、`consensus_note`、`sources` 等字段，并新增 `zh_explanation`、`zh_definition`、`zh_misunderstanding`。
- `divergent_review.md`：467 个分歧词的复核清单，包含各模型对术语偏差的诊断。
- `divergent_terms_zh.md`：467 条词条的完整中文可读清单，每条包含中文解释、常见误读、分歧说明及全部来源诊断。

## 说明

`DIVERGENT` 表示不同生成/校验来源对该词的语义偏差判断不一致，不代表该词条本身有错误。部分英文术语会因所属领域不同而出现多条记录，因此 467 条记录对应 448 个不同术语。

统一中文解释以 `gen1_rigorous` 的 `core_anchor` 作为定义基础，以其 `bias_diagnosis` 作为常见误读；`zh_explanation` 再拼接原始 `consensus_note`。所有来源的原始诊断仍保留在 `sources` 中，方便核对分歧。

源文件：`glossary-2960-final-20261226.json`（2960 条）与 `divergent_review.md`。
