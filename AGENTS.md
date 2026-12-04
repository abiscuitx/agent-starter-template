# <PROJECT_NAME> 协作指令

先读本页，再读改动区域的指令。跨区域改动同时核对各自的契约。

| 场景 | 入口 |
| --- | --- |
| 启动与验证 | [运行说明](README.md#本地命令)，预检用 `<PREFLIGHT_CMD>` |
| 产品与系统行为 | [产品原则](PRODUCT.md)、[规格](docs/specs/README.md)、[不变量](docs/invariants/README.md) |
| 设计与交互（有界面时） | [设计](DESIGN.md)、[审美](.impeccable.md)、[UX 契约](docs/ux-contract.md) |
| 分支与交付 | [开发流程](docs/development-workflow.md)、[提示词](docs/prompt-playbook.md) |

- 改动前检查 Git 状态和当前分支，发现无关改动先保留现场。较大需求先立规格，契约冲突先确认。
- 遵守[私有资料与密钥规则](docs/development-workflow.md#私有资料与密钥)。保护 `main`，只暂存本项。
- 用户可见变更写入 [变更日志](CHANGELOG.md#unreleased)。报告实际验证和缺口。默认停在审阅。

## Skills

在支持技能的 Agent 中用下列名称调用。也可直接让 Agent 读对应文件。

| 调用 | 用途 |
| --- | --- |
| [`$build-feature`](.agents/skills/build-feature/SKILL.md) | 实现并验证一项需求 |
| [`$cross-review`](.agents/skills/cross-review/SKILL.md) | 在新会话只读审阅整批变更 |
| [`$ship-closeout`](.agents/skills/ship-closeout/SKILL.md) | 核对交付，按授权执行 PR 流程 |
| [`$ux-audit`](.agents/skills/ux-audit/SKILL.md) | 验收交互与无障碍（有界面时） |
