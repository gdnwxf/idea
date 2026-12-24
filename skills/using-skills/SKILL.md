---
name: using-skills
description: 仅在 Skill 元数据无法唯一匹配交付物，或用户点名时使用；选择主流程与必要专项。
---
# Skill 路由

## 主流程

按最终交付物选择，不按工作阶段切换：

| 交付物 | Skill |
|---|---|
| 文件、代码、配置或测试修改 | `code-change-closure` |
| 只评审、不修复 | `code-review-closure` |
| 只复现、定位根因或给修复建议 | `bug-investigation-closure` |
| 只分析调用链、数据流或影响面 | `callchain-analysis` |

复合请求含修改授权直接进修改流程；轻量读取、解释或单独命令不自动加载主流程。

## 专项索引

只叠加命中实际风险的专项，边界以目标 Skill 为准：

- 接口兼容：`api-contract-compatibility`；业务边界日志：`business-logging`。
- 残留取证：`dead-logic-cleanup`；原语复用：`primitive-reuse-first`；职责重构：`code-snippet-refactoring`；独立能力接入：`plugin-first-design`。
- 链路变更验证：`callchain-change-verification`（入口、调用方、异步时序或状态流转变化时叠加）。
- 并发与分布式静态扫描：`concurrency-static-scan`（默认只读，不写不跑测试；按需细分 `concurrency-race-analysis`、`concurrency-atomicity`、`concurrency-commit-point`、`concurrency-idempotency`、`concurrency-ordering`、`concurrency-cancellation-timeout`）。
- 并发与分布式测试：`concurrency-test-design`、`concurrency-test-execution`（默认不触发，仅用户明确要求设计或执行并发/分布式用例时使用）。
- 注释：`comment-style`；语言风险：`gozero-engineering`、`python-engineering`、`rust-engineering`；存储：`database-operations`、`redis-operations`。
- 增改 Skill：修改主流程 + `skill-creation`（遵循平台自带 skill 创建约定）。
- Git 提交/推送：`git-commit-push`；分支合流：`feature-branch-merge-policy`、`intermediate-branch-merge`；仅提交已有改动或纯分支合流不加载修改主流程。

不同风险可叠加；专项不新增修改授权、不重复执行主流程。纯分析不因「清理」转为删除，复用建议不覆盖存储约束。

## 读取

沿用 `AGENTS.md` 路径与权限规则；会话 locator 不可用时，可查本 Skill 的 `../<name>/SKILL.md` 或已知项目路径，仅限已选中名称。用户点名的可用 Skill 均需读取；无法消解的路由或规则冲突先说明原因并等确认，不得静默替代。
