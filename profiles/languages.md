# 语言与工具链专项 Profile

本文件抽象通用 Skill 中的特定语言、框架与工具链细节，按项目实际技术栈按需加载。

## 1. Go / go-zero
- **注释与格式**：改前读同包声明与 `go.mod`，改后跑 `gofmt`（公开 API 用 `go doc` 与项目 lint 验证）；包注释唯一且以 `Package <name>` 开头，导出声明注释紧邻声明并以标识符开头，弃用标 `Deprecated:` 并给替代方案，保留 `//go:` 指令和可解析链接。
- **编排与返回值**：禁执行 `goctl`；阶段结果不存全局/`svcCtx`/`Logic` 临时字段；返回值超两个时由调用方建聚合结果对象并以指针传入填充（如 `func f(result *A) error`）。
- **并发与测试**：启 goroutine 前显式派生 context（`context.WithoutCancel(ctx)` + 新超时）；进程内并发验证使用 `go test -race` 或 `braid` 等调度探索器。
- **专用扩展 Skill**：[gozero-engineering](../skills/gozero-engineering/SKILL.md)

## 2. Python
- **工具与验证**：默认 `uv` 管理环境与命令；增量验证优先 `compileall`、类型检查/lint，按风险跑目标 `pytest`。
- **专用扩展 Skill**：[python-engineering](../skills/python-engineering/SKILL.md)

## 3. Rust
- **工具与验证**：增量验证优先 `cargo check`、`clippy` 或格式检查，按风险跑目标 crate/模块测试；重点查跨 `.await` 持锁与无必要 `clone`。
- **专用扩展 Skill**：[rust-engineering](../skills/rust-engineering/SKILL.md)
