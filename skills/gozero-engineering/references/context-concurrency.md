# 并发与 context

## goroutine context 规则

- `goroutine` 内禁止裸传原始 `ctx`。
- 禁止直接将 `context.Background()` 传给后续逻辑；仅当上游没有传入 `context` 时允许使用。
- 默认先用 `subCtx := context.WithoutCancel(ctx)`，再将 `subCtx` 传给后续逻辑；超时或截止时间也必须基于 `subCtx` 派生，不能直接对原始 `ctx` 操作。若业务需继承父截止时间，同样先隔离取消信号，再显式设置截止时间。

## 并发自检

- 检查共享变量、共享 map、闭包捕获外层可变变量是否会产生状态冲突。
- 检查异步任务是否可能重复执行、漏执行或吞掉错误。
- 检查日志是否能定位异步任务的业务标识、触发入口和失败原因。
