# Go 日志与注释补充

通用业务日志与注释规范分别遵循 `business-logging` 与 `comment-style`，此处仅补充 Go/go-zero 约定：

- 日志带关键上下文与业务标识：入口、重要状态提交或排障关键分支用 `Infof`（不逐步骤刷正常流程）；能补充业务上下文的边界层用 `Errorf`，内部层保留并返回错误，同一错误只记录一次完整日志。
- 函数注释沿用项目既有 Go doc 格式，不强制 `@description`/`@param`/`@returns`；复杂逻辑可按需补 `@example`。
