---
name: concurrency-static-scan
description: 对并发、异步或分布式业务链路做只读静态扫描时使用（如入口→服务→MQ/Worker→落库）；默认只做静态分析，不编写也不运行测试用例。
---
# 并发与分布式静态扫描

默认只读代码与配置，**不主动编写或运行测试用例**（仅用户明确要求测试时叠加 `concurrency-test-design` / `concurrency-test-execution`）。具体部署拓扑（多实例）、存储主从读写分离及接口并发维度默认假设见[架构 Profile](../code-change-closure/profiles/architecture.md)。

## 扫描流程

1. **划定链路边界**：从真实入口（HTTP/RPC/MQ 消费/定时任务/异步回调）追至落库、缓存、外部调用与消息发布终态，标出共享状态、异步边界与重试/补偿路径。
2. **按风险调用子项**：
   - 共享状态读写交错、TOCTOU、重复投递/并发处理：`concurrency-race-analysis`
   - 多步状态跃迁、锁与事务边界、部分失败：`concurrency-atomicity`
   - 落库提交前后副作用顺序、提交后崩溃/补偿：`concurrency-commit-point`
   - 幂等键、唯一约束、重试/重复消费去重：`concurrency-idempotency`
   - 并发覆盖、乱序消息、状态版本单调性：`concurrency-ordering`
   - 上下文取消传播、超时边界、跨等待持锁与清理：`concurrency-cancellation-timeout`
3. **输出失败路径与方案**：每条问题须给**具体触发/失败路径**（入口 + 并发/故障交错点 + 错误状态或重复副作用）及**对应修改方案**（改哪、用何种分布式锁/原子条件/幂等/补偿/超时方案，只给方案不改代码），不输出无证据猜测；未覆盖的动态/跨仓链路列待确认。

遵循 `AGENTS.md` 只读与精简输出；不擅自改代码。
