---
name: feature-branch-merge-policy
description: 准备把其他分支合并或同步到功能、开发分支，或功能分支落后需要取上游改动时使用；仅允许按 origin/main 合流，禁止其他分支直连。目标为环境分支、发布分支或 main/master 时不使用。
---
# 功能分支合流策略

## 适用范围

- 目标为功能/开发分支（`feature/*`、`feat/*`、`dev/*` 或需求指向的功能分支）时适用；目标为 `test`/`pre`/`release` 等环境/发布分支或 `main`/`master` 时不用。
- 「同步上游」与「合入来源分支」受同约束，不因提交写成 chore/merge 放宽。

## 合流红线

- 功能/开发分支仅允许从 `origin/main` 同步或合入；严禁合入 `test`、`pre`、`release`、`merge/*` 及其他功能分支，禁 cherry-pick 整批搬运替代合并。
- 所需改动仅在非 main 分支时，等其进 `origin/main` 再合，或由用户针对该次合并明确授权（「别的分支已有这版代码」非合入理由）。用户点名例外合并时，先说明来源分支、冲突与影响面，获单次明确授权后执行并在报告标注例外（单次授权不改默认禁止）。
- 合并前须 fetch 并核对 source 为 `origin/main`，禁以未 fetch 的本地 `main` 替代；source 与目标相同或目标已是其上游时停止。
- 禁反向合并（功能分支 → `test`/`pre`）绕过限制；不擅自 revert、reset、stash 或 force push。

## 协同关系

本策略为合流前置门禁：`intermediate-branch-merge` 只解冲突，不放宽 source 合法性；提交推送从 `git-commit-push`。
