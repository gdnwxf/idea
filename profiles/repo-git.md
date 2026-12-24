# 仓库与 Git 工作流约定 Profile

本文件定义特定团队/仓库的 Git 分支命名、合流红线与 Skill 存放路径约定，换项目时可独立替换。

## 1. 分支命名与保护约定
- **非功能/保护分支示例**：`merge/*`、`test`、`pre`、`release`、`main`、`master`。
- **合流红线**：功能/开发分支仅允许从 `origin/main` 同步或合入；存在冲突且目标非 `main`/`master` 时，通过唯一中间分支解决。
- **专用扩展 Skill**：[feature-branch-merge-policy](../skills/feature-branch-merge-policy/SKILL.md)、[intermediate-branch-merge](../skills/intermediate-branch-merge/SKILL.md)

## 2. Skill 仓库落点
- **目标写入路径**：默认写入 `GlobalCodePrompt` 仓库 `skills` 目录（按当前环境解析同一实际路径，不向多安装副本分别写入）；如在独立项目维护，改为当前项目约定的 `skills` 目录。
