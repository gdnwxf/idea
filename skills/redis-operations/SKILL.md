---
name: redis-operations
description: Redis 读写、过期、缓存、锁、Lua 或 pipeline 改动时叠加；删除必须单 key 执行。
---
# Redis 操作

- 复用既有客户端、key、序列化与错误处理约定，不新增无关抽象。
- 多 key 操作独立且不改顺序、错误或原子性时用 pipeline，每条命令只对应一 key；有结果依赖或条件分支时逐步执行。
- **删除单 key 红线**：遵循[编码门禁 Profile](../code-change-closure/profiles/coding-gates.md)单 key 删除约定（禁多 key DEL/UNLINK 及 Lua 批量删）。
- 多次删除或脚本调用仅满足独立性才入 pipeline。既有逻辑需多 key 原子性时停止确认，不可静默拆分或用 pipeline 替代。
- **主从与从库读约束**：若项目命中[架构 Profile](../code-change-closure/profiles/architecture.md)的 Redis 主从读写分离前提，写/删后强一致回读、前置校验与判重不得依赖从库读，须走主库原子写（`SET NX`/Lua）或显式读主库；分布式锁/幂等 key 的主从切换丢失风险须由持久化唯一约束/CAS 兜底。
