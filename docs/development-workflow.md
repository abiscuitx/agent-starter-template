# 开发工作流

从 [根指令](../AGENTS.md) 找到本次工作涉及的契约。可直接使用 [提示词手册](prompt-playbook.md)。

## 单主题分支

1. 检查 `git status --short --branch`。发现无关改动时先保留现场，与用户确认工作位置。
2. 从最新干净的 `main` 开短期分支，如 `feat/short-name`。较大需求先按 [规格流程](specs/README.md)确认范围和验收。
3. 重复「实现一项 → 验证 → 本地原子提交」。同主题放在同一分支，提交范围以可独立验证为准。
4. 在新会话运行 [`$cross-review`](../.agents/skills/cross-review/SKILL.md)。修复确认的问题并重跑相关验证。
5. 运行 [`$ship-closeout`](../.agents/skills/ship-closeout/SKILL.md)。整批共用一个 PR。

## 本地验证与提交

- 按 [本地命令](../README.md#本地命令)跑预检和受影响区域的测试。记录实际执行、结果和缺口。
- 用户可见变更写进 [Unreleased](../CHANGELOG.md#unreleased) 的对应类别。
- 获准本地提交后，只暂存本项。核对 `git status`、`git diff --cached --check`，并确认 `git ls-files -- _local/` 无输出。用 Conventional Commit 标题写一个本地原子提交，如 `fix: preserve draft on retry`。

## 远程交付

保护 `main`，通过 PR 合并。将 `<REQUIRED_CHECK>` 设为必过门禁，并按团队规则要求审阅。若门禁未配置，先补齐配置再合并。

默认停在本地审阅。获准后按 [CLI 交付步骤](../.agents/skills/ship-closeout/SKILL.md#按授权交付)逐项执行。部署或上传按独立授权处理。

## 私有资料与密钥

- `_local/` 整体忽略，存放私有参考、临时分析和未获准公开的资产。参考材料按权限使用，跟踪文档只写获准公开的信息。
- Agent 禁止读取、打印、复制或提交 `.env.local` 中的密钥。日志、截图、测试样例和 PR 描述也不得包含真实凭据或私有数据。
- 测试与示例使用合成数据。公共配置示例只列变量名和安全示例值。
