---
name: skill-creation
description: 新增或修改 Skill、沉淀可复用规则时叠加修改流程；先查重复，不负责任务路由。
---
# Skill 提炼

1. 写入项目约定的 Skill 存放目录（具体仓库路径见[仓库约定 Profile](../code-change-closure/profiles/repo-git.md)），按当前环境解析同一实际路径，不向多安装副本分别写入。
2. 新建前比对现有 Skill 的 name/description：优先复用，仅独立边界才新建；边界影响交付物时先确认。
3. 用角色、条件和不变量替代具体业务名与单次案例，保留可执行判断、权限及失败边界；换项目仍应适用，不把个例升为普遍限制。
4. `AGENTS.md` 为共享规则源（`CLAUDE.md` 经 `@AGENTS.md` 导入），通用约束不在各 Skill 重复；description 只写何时使用及排除项，正文只留关键决策，专项细节按需读。
5. 目录名与 frontmatter.name 一致，用 kebab-case，description 必填；重命名同步引用。可选 `agents/openai.yaml` 不另定义授权，不把容器目录当 Skill。
6. 回读并校验元数据、引用与典型任务边界；只改请求涉及的 Skill，按 `code-change-closure` 审计与验证。
