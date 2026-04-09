# 人类群力

> Collective Human Strength

这是一个面向公众协作创作的公共仓库。
任何人都可以通过 Fork + Pull Request 参与贡献，
但仓库最终的合并、发布与治理权由维护者统一把控。

## 目标

- 为广大网友提供一个可持续的公共创作空间
- 鼓励公开、友善、可复用的协作方式
- 在开放参与的同时，保持仓库内容质量与治理可控

## 基本协作规则

1. 外部贡献请使用 Fork 后提交 Pull Request
2. 默认不接受直接向 `main` 分支推送
3. 所有变更都应经过审阅与自动检查后再合并
4. 维护者对是否合并、如何修改与何时发布拥有最终决定权

## 仓库文件

- `CONTRIBUTING.md`：贡献方式与提交流程
- `GOVERNANCE.md`：治理与合并规则
- `.github/CODEOWNERS`：默认审阅责任人
- `.github/ISSUE_TEMPLATE/`：问题与提案模板
- `.github/PULL_REQUEST_TEMPLATE.md`：PR 模板
- `.github/workflows/ci.yml`：基础自动检查

## 当前状态

本仓库已按“公开协作但可控”的思路初始化。
根据治理方案，推荐后续在 GitHub 设置页手动开启：

- 受保护主分支或 Ruleset
- 必须通过 Pull Request 合并
- 必需审查与必需状态检查
- 禁止强推与删除主分支

详细说明见 `docs/REPO_SETTINGS_CHECKLIST.md`。

## 许可证说明

当前暂未写入正式许可证文件。
在许可证明确前，请先阅读贡献指南并默认尊重维护者治理规则。
