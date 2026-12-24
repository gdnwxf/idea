---
name: rust-engineering
description: Rust 特有语义风险且既有模式不足时叠加；不因 .rs 扩展名自动使用。
---
# Rust

- 执行前读[实现约束](references/implementation.md)，按风险查所有权、错误、trait、资源及异步取消。
- **增量验证**：按主流程选最小有效验证（优先 `cargo check`、`clippy` 或格式检查，仅行为/公开 API/async/并发风险需要时跑目标 crate/模块测试）；公开 API/feature/serde/错误类型变化查下游兼容；async/channel/锁查取消、背压与跨 `.await` 持锁；所有权调整查无必要 `clone` 与共享状态扩大。
- 遵循主流程边界；只处理范围内问题。
