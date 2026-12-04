---
name: ship-closeout
description: 核对分支交付条件，并按用户授权通过 CLI 交付。
---

# 交付收尾

## 审阅与本地预检

1. 阅读 [根指令](../../../AGENTS.md)和[开发流程](../../../docs/development-workflow.md)，核对提交和工作树。用户可见行为、运行方式或契约变化时，同步相关文档。
2. 对照 [规格索引](../../../docs/specs/README.md)核对各阶段验收。确认归档范围后移动已验收规格，并校验移动文件的出站链接和其他文件的入站链接。
3. 跑[本地预检](../../../README.md#本地命令)和受影响区域的验证，核对 [提交卫生](../../../docs/development-workflow.md#本地验证与提交)及 [PR 模板](../../../.github/pull_request_template.md)。
4. 报告实际验证、缺口、变更日志处理和提交信息。默认停在审阅。

## 按授权交付

命令默认使用 GitHub、`origin` 和 `main`。先核对远程和目标仓库。从 Git 取得工作分支名 `branch` 和已审阅的本地提交，从创建结果取得 PR 编号 `pr`。

| 顺序 | 做法 |
| --- | --- |
| 1. 推送 | 预检通过且工作树干净后执行 `git push -u origin "$branch"`。 |
| 2. 建 PR | 执行 `gh pr create --base main --head "$branch"`，按模板填写验证和回滚。已有同主题 PR 时继续使用它。 |
| 3. 等门禁 | 用 `gh pr view "$pr" --json headRefOid --jq .headRefOid` 读取 PR 提交到 `head_sha`，并确认它等于已审阅的本地提交。用 `gh pr checks "$pr" --required --watch --fail-fast` 等待，确认[必过门禁](../../../docs/development-workflow.md#远程交付)在该提交上通过，且必需审阅已完成。 |
| 4. 合并 | 复核 PR 仍指向已验证的 `head_sha`，再执行 `gh pr merge "$pr" --merge --match-head-commit "$head_sha"`。门禁失败、缺失或提交变化时，在合并前停下并报告。 |
| 5. 更新本地 | 用 `gh pr view "$pr" --json state --jq .state` 确认状态为 `MERGED`。工作树干净后执行 `git switch main` 和 `git pull --ff-only origin main`。 |
| 6. 清理 | 按下文核对本地与远程分支后，删除获准清理的工作分支。 |

分支清理按以下顺序进行。

1. 用 `git merge-base --is-ancestor "$head_sha" main` 确认 PR 提交已进入本地 `main`。本地工作分支仍存在时，也用 `git merge-base --is-ancestor "$branch" main` 核对其分支尖端，再用 `git branch -d "$branch"` 清理。
2. 用 `git ls-remote --exit-code --heads origin "refs/heads/$branch"` 核对远程分支。退出码为 2 时说明远程分支已不存在。若远程尖端仍是 `head_sha`，用 `git push --force-with-lease="refs/heads/$branch:$head_sha" origin ":refs/heads/$branch"` 带提交校验地删除。远程已变化或无法核实时保留分支并报告。

推送、建 PR、合并和清理都按用户给出的范围执行。报告 PR 链接、已验证提交、合并结果和分支清理状态。
