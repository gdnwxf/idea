---
name: python-engineering
description: Python 特有语义风险且既有模式不足时叠加；不因 .py 扩展名自动使用。
---
# Python

- 默认用 `uv` 管理环境、依赖与命令（项目已有强约定优先）；执行前读[实现约束](references/implementation.md)，按风险查类型/状态、异常、资源及异步生命周期。
- **增量验证**：按主流程选最小有效验证（优先 `compileall`、类型检查或 lint，仅行为/接口/异常/并发/序列化风险需要时跑目标 `pytest`，不机械全跑）；公开 API/CLI/schema/异常变化查调用方兼容，async/worker/资源管理查取消/超时/阻塞调用/清理，序列化/ORM/client 查空值与错误映射。
- 遵循主流程边界；只处理范围内问题。
