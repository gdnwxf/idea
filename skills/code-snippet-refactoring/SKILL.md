---
name: code-snippet-refactoring
description: 保持行为的职责拆分、语义抽取或跨模块重构时叠加；普通重命名和局部清理沿用修改流程。
---
# 语义重构

- 保持行为与外部契约；改接口、数据或协议前先说明影响并按主流程确认。
- 只处理目标内的职责、重复与隐式依赖；输入输出明确且确有复用或职责隔离价值才提取，不为形式加抽象。
- 复用修改流程的边界、Diff 与验证，不重复闭环或全仓扫描。

执行前读[重构流程](references/refactoring-workflow.md)；涉分层、循环依赖或公共职责加读[语义架构](references/semantic-architecture.md)。
