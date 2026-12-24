# Go / go-zero 抽取与复用

通用代码抽取条件见 `code-change-closure` 的[复用](../../code-change-closure/references/code-reuse.md)，此处补充 Go/go-zero 特有边界：

- `logic` helper 仅在业务语义一致时抽取，不把不同接口规则揉成复杂参数函数，且不吞掉原错误包装、日志字段和返回码语义。
- `model`/`rpc`/`serviceclient` 调用包装仅在错误处理、日志字段、重试、降级、错误码与 ctx 语义一致时复用，否则保持局部实现。
- 抽取公共函数保持入参显式，禁止通过全局状态、隐式上下文、`Logic` 临时字段或过宽 `struct` 传递依赖。
