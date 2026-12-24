# Rust 实现细则

通用注释、业务日志与数据库事务约束分别遵循 `comment-style`、`business-logging`、`database-operations`，此处聚焦 Rust 特有语义：

## 基础与边界

- 沿用项目 edition、workspace、crate 分层、错误、日志与测试方案；不擅自升级依赖、切换 async runtime 或新增 feature/宏体系（确有必要先说明影响与替代方案）。
- 不以 `// TODO:`、`todo!()`、`unimplemented!()` 或占位返回交付（仅用户明确要求时新增可执行 TODO）；不引入未用 import/feature、无意义 newtype 或过度泛型/宏。
- **生产代码禁用** `unwrap`、`expect`、`panic!`、`todo!()`、`unimplemented!()`（测试按项目规范）。
- 仅在外部/跨 crate/配置/可空查询边界做校验，typed request 或 validated newtype 已保证的不重复防御；`Option` 只表达业务缺失，不掩盖错误；读配置区分缺失、格式错误与业务默认值。

## 所有权与错误

- 阶段结果通过参数或返回值按所有权流转，不写入全局可变状态、隐藏缓存、闭包外可变值或无谓共享锁包装；输入默认只读，独占修改用 `&mut T`，跨边界/异步移动用拥有所有权的 command/result。
- `clone` 只用于所有权边界、任务移动、快照或小型 Copy-like 数据，不为绕过借用检查大范围 clone；生命周期标注须反映真实借用，过于复杂时评估改为拥有所有权。
- 遵循项目错误体系（`thiserror` 用于库/领域层，`anyhow` 用于应用边界，不随意混用）；使用 `?` 时按需用 `map_err`/`context` 补充业务标识。

## 异步、并发、Trait 与序列化

- 使用 `tokio::spawn`、`spawn_blocking`、channel、stream、定时任务或 worker 时，显式处理取消、超时、错误和生命周期；向任务传入拥有所有权的上下文快照，不隐式借用请求局部值。
- **禁止跨 `.await` 持有非必要的 `MutexGuard`、`RwLock` guard、事务锁或可变借用**（先缩小作用域或提取数据）；共享状态优先不可变配置、连接池、actor 或 channel，`Arc<Mutex<_>>` 只用于真实共享可变状态；CPU 密集或阻塞 IO 用 `spawn_blocking` 或专用线程池；并发写查幂等、锁粒度、唯一约束、状态机、重复消费与背压。
- 仅存在多实现、测试替身、跨 crate API 或稳定边界时新增 trait，泛型约束贴近调用方且公开 API 不泄漏实现细节；修改 `serde` 字段名、默认值、跳过字段或反序列化行为时保持兼容，领域类型/DTO/DB model 转换留在边界不跨层共享可变结构。
