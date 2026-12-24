---
name: intermediate-branch-merge
description: 仅在按最新 source/target 预检实际存在合并冲突且目标分支非 main/master 时，通过中间分支解决冲突；source 合法性先过 feature-branch-merge-policy。无冲突（含历史冲突已消除）直接用源分支提 MR，目标为 main/master 时不适用。
---
# 中间分支安全合并

## 触发与门禁

- **合流前置门禁**：先过 `feature-branch-merge-policy`——target 为功能/开发分支时 source 仅允许 `origin/main`；本技能只解冲突，不放宽 source 合法性。
- **适用条件**：仅当最新 `source` → `target` 合并实际冲突，且目标分支名非 `main`/`master`（如 `origin/main` 对应 `main`）时触发；一次只处理一个 `<source>` → 一个 `<target>`（不可相同）。分支受保护或需隔离验证不触发本技能。
- **MR 路径每次重判**：提 MR 前及交付前均先 fetch 复检最新冲突；当前无冲突（含目标已合入改动致历史冲突消失）时，直推 `source` 创建 `source` → `target` 的 MR，不新建也不复用中间分支。

## 核心红线

- **保留双方边界**：保留 target 已有他人代码，只带入 source 授权变更（按提交和补丁判，不只看作者）；**禁反向合并 `<target>` → `<source>`** 消冲突（用户明确要求 `main` → 功能分支时 `main` 为 source、应保留该方向）。
- **中间分支纯净且一次性**：只承载合并与冲突解决提交，禁直接改业务代码或产生功能提交。命名带唯一后缀（时间戳 + 短随机串），派生前后用 `git branch --list` 与 `git ls-remote --heads` 确认本地/远程无同名；已推送或有 MR 的中间分支视为已消费，严禁复用、重合或追加提交。
- **禁破坏性操作**：不整批用 `ours`/`theirs`，不擅自 stash、reset、revert、删分支或 force push；交付后须 `git switch <source>` 切回原开发分支并在报告注明。

7 步流程与报告要求见[操作流程](references/workflow.md)。
