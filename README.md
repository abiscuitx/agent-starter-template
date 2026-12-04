# <PROJECT_NAME>

新仓库复制模板后，打开 [BOOTSTRAP.md](BOOTSTRAP.md) 完成初始化。Agent 从 [AGENTS.md](AGENTS.md) 开始。

| 位置 | 用途 |
| --- | --- |
| [根目录](AGENTS.md) | 协作入口、运行说明和产品原则 |
| [`docs/`](docs/development-workflow.md) | 流程、需求规格与系统不变量 |
| [`.agents/skills/`](.agents/skills/) | 实现、审阅、交付与 UX 检查 |
| [`.github/`](.github/) | PR 模板 |

## 本地命令

从仓库根目录执行适用的命令。初始化时填入实际命令。

| 用途 | 命令 |
| --- | --- |
| 安装依赖 | `<INSTALL_CMD>` |
| 启动或运行 | `<START_CMD>` |
| 本地预检 | `<PREFLIGHT_CMD>` |
| 测试 | `<TEST_CMD>` |
| 构建 | `<BUILD_CMD>` |

## 工作流

从 `main` 开单主题分支。逐项实现、验证并按授权做本地原子提交，整批审阅后交付。 [开发流程](docs/development-workflow.md)
