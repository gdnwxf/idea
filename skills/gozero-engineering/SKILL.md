---
name: gozero-engineering
description: Go/go-zero 特有风险且既有模式不足以决定实现时叠加；普通 Go 编辑不自动加载。
---
# Go/go-zero

- 禁执行 `goctl`；局部变量优先 `:=`；只在真实信任边界校验。
- 阶段结果经参数与返回值显式传递，不存全局、`svcCtx`、`Logic` 临时字段或共享 map；返回值超两个时，由调用方建聚合结果对象并以指针传入填充（如 `func f(result *A) error`），仅天然单值对象直接返回（属 Go 编排规范，不影响其他语言）。
- 启 goroutine 前显式派生 context（`context.WithoutCancel(ctx)`），不裸传原始 `ctx`；错误只在能补业务信息的边界记录。
- **增量验证**：按主流程选最小有效验证（优先编译检查，行为/接口/并发/外部依赖受影响时跑目标 package 测试）；接口/RPC/model/serviceclient 变化核对生成契约与调用方兼容（禁跑 `goctl`）；并发查 context 派生/取消/共享状态；外部依赖查空响应与错误语义保留。
- 遵循主流程边界；只处理范围内问题。

按风险读取：分层/基础用[基础](references/basics.md)，输入/空值用[信任边界](references/trust-boundary.md)，状态编排用[编排](references/orchestration.md)，并发用[上下文](references/context-concurrency.md)，日志用[日志注释](references/logging-comments.md)，复用用[复用](references/reuse.md)。
