# Python 实现细则

通用注释、业务日志与数据库事务约束分别遵循 `comment-style`、`business-logging`、`database-operations`，此处聚焦 Python 特有语义：

## 基础与边界

- 沿用项目既有 Python 版本、框架、格式化、类型、异常与测试方案；不擅自升级依赖、切换框架或新增全局中间件/插件（确有必要先说明影响与替代方案）。
- 不以 `# TODO:`、空实现或占位返回交付（仅用户明确要求时新增可执行 TODO）；不引入未用 import、无意义装饰器/泛型或过宽的 `dict[str, Any]`。
- 生产代码禁用 `assert` 做业务校验；禁用裸 `except`、`except: pass`、吞异常返回默认值或无上下文 `raise Exception`；转换异常始终用 `raise ... from exc` 保留异常链；除非既有 CLI 协议要求，禁用 `print`（失败日志用 `exception` 或 `exc_info=True`）。
- 仅在外部/跨包/配置/可空查询边界校验 `None` 与空值，入口 schema 或容器启动期已保证的对象不重复防御；`Optional[T]` 只表达业务缺失不掩盖错误；`None`/`0`/`""`/`[]` 语义不同时显式判断，不得用 `if not value` 混淆。

## 类型、数据流与资源

- 公开 API、复杂业务与跨层数据须有清晰 type hints；`Any`、裸 `dict`/`list` 只用于动态边界，内部业务用 dataclass、Pydantic、TypedDict、Enum 或领域类型。
- 阶段结果通过参数或返回值传递，不写入全局/可变单例/实例临时属性/隐藏缓存/闭包外可变值/共享 dict；输入默认只读，修改须复制或显式隔离所有权；**禁止可变默认参数**；DTO/ORM/response 转换留在边界不跨层共享。
- 文件、连接、锁、临时目录、session 或事务优先用 context manager 管理生命周期。

## 异步并发与模块

- 使用 `create_task`、线程池/进程池、队列、定时或后台任务时，显式处理取消、超时、异常和生命周期；传不可变上下文快照，不隐式依赖请求可变对象。
- `async` 函数中阻塞 IO 或 CPU 密集工作改用异步 client、线程池或进程池；**禁止跨 `await` 持有非必要锁、事务、句柄或共享可变值**；并发写检查幂等、锁粒度、唯一约束、状态机、重复消费与背压。
- 不用装饰器隐藏业务/错误/副作用，不用局部 import 掩盖循环依赖，不引入猴子补丁、动态属性或动态改类行为。
