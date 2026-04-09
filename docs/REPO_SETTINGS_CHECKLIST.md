# 仓库设置检查清单

下面这些项目需要在 GitHub 网页设置中手动开启。

## 1. 保护主分支

进入：`Settings -> Rules` 或 `Settings -> Branches`

建议至少开启：

- `main` 只能通过 Pull Request 合并
- Require approvals
- Require status checks
- Require conversation resolution
- Block force pushes
- Restrict deletions

## 2. 将 CI 设为必需检查

在分支保护或 Ruleset 中，把 `ci` 相关检查设为 required。

## 3. 控制合并权限

建议只允许维护者拥有最终合并权限。
对普通参与者，优先采用 Fork + PR 模式。

## 4. 代码所有者审阅

仓库已提供 `.github/CODEOWNERS`。
若设置页支持，请开启 code owners review requirement。

## 5. 安全建议

建议开启以下能力：

- Secret scanning
- Push protection
- Dependabot alerts

## 6. 命名建议

如果你希望仓库对外展示为中文名“人类群力”，
可在 GitHub 仓库设置页手动重命名仓库。
当前连接器不支持直接改仓库名。
