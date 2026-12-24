---
name: redis-operations
description: Redis 读写、过期、缓存、锁、Lua 或 pipeline 改动时叠加；删除必须单 key 执行。
---
# Redis 操作

- 复用既有客户端、key、序列化与错误处理约定，不新增无关抽象。
- 多 key 操作独立且不改顺序、错误或原子性时用 pipeline，每条命令只对应一 key；有结果依赖或条件分支时逐步执行。
- 删除必须单 key：禁多 key DEL/UNLINK；每次 Lua 只收并删一个 key，禁遍历或展开 KEYS 批删。
- 多次删除或脚本调用仅满足独立性才入 pipeline。既有逻辑需多 key 原子性时停止确认，不可静默拆分或用 pipeline 替代。
- **主从与从库读约束**：默认 Redis 为主从架构且读走从库（存在异步复制延迟）；写/删后强一致回读、前置状态校验与判重不得依赖从库读，须改走主库原子写（`SET NX`/Lua）或显式读主库；分布式锁/幂等 key 存在主从异步切换丢失风险，强一致终态须由 DB 唯一约束/CAS 兜底。
