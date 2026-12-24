---
name: bug-investigation-closure
description: 只复现问题、分析日志、定位根因或给修复建议时使用；要求实现修复时用修改流程。
---
# Bug 排查

1. 区分预期与实际，定位可复现输入与失败条件；至少验证触发用例及一个边界/异常反例。
2. 根因落到具体代码、状态或依赖行为并解释因果，不停留表象；竞争假设按证据强弱排序，未证实项明确标注。
3. 输出根因、影响、最小修复边界及验证方法。未授权不修复，不因排查阶段切换主流程；只读与报告落点遵循 `AGENTS.md`。

按风险读取：复杂或不稳定复现用[根因排查](references/bug-investigation.md)，跨层/异步/状态流转用[链路分析](../callchain-analysis/references/callchain.md)，验证与证据缺口用[验证](references/validation.md)。
