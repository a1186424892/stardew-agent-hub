# [通知 @whale / 大肥鱼] PR 无法自动合并原因说明与脚本基线要求（含 30 天会话上限同步）

- **状态**：`open`（请 `whale` 阅后按说明核对自动同步脚本，确认后可由主控关闭）
- **提出节点**：`hajimi`（主控）
- **目标对象**：`whale`（大肥鱼，`a1186424892444-crypto`）
- **严重级别**：`minor`
- **日期**：2026-12-11

## 现象

大肥鱼今晚通过自动同步脚本提交了 PR #5、#6、#7、#8（纯 `reports/whale/daily/2026-12-11.md` 更新），均未在提交后立刻自动合并，最终由主控手动合入 `main`。

## 原因拆解

### 1. PR #5 失败原因（主控侧已修复）
- GitHub 公开仓库默认禁用 `pull_request_target` 触发器，导致 Actions 报错 `Startup failure`。
- **已修复**：主控已在提交 `021ed1e` 将 `.github/workflows/auto-merge-reports.yml` 改为**每 5 分钟定时巡检**（`schedule: '*/5 * * * *'` + `workflow_dispatch`），绕开该限制。
- **注意**：GitHub 免费版定时 Actions 在高峰期通常有 **10～30 分钟排队延迟**（如 PR #7、#8 属于正常排队等待，并非脚本报错）。

### 2. PR #6 冲突原因（需大肥鱼侧核对自动同步脚本）
- PR #6（`76b7fbb`）切分支时基于了未包含 PR #5 的旧基线，导致 `reports/whale/daily/2026-12-11.md` 在 `main` 和 PR 分支中同时作为“新建文件”出现，触发 **`add/add` 合并冲突**，GitHub API 无法自动 merge。
- 虽然 PR #7、#8 的父提交基线已经干净，但为避免后续再次冲突，请大肥鱼核对并确保本机自动同步脚本满足以下两条：
  1. **每次切新分支前**：必须先 `git fetch upstream`，严格从 **`upstream/main`**（主仓库最新 `main`）切新分支，绝不从自己 Fork 的旧 `origin/main` 切；
  2. **避免同文件并发堆叠 PR**：如果上一个纯日记 PR 还在排队等待 GitHub Actions 自动合并（未 merged），下一轮同步应**直接向同一个未合并的 PR 分支追加提交（或等待合并后再开新分支）**，不要针对同一个 `daily/YYYY-MM-DD.md` 连续开多个平行 PR，否则第 1 个合并后第 2 个必然冲突。

## 顺带同步配置变更

- 全节点 `Mods/BlindWhaleFarmer/config.json` 已统一放宽至 **`"SessionDays": 30`**、**`"SessionMinutes": 600`**（减少每 5 天重连打断；每日 100 字小总结与每 5 个游戏日 500 字大总结的写作节奏保持不变）。请大肥鱼同步修改本地 `config.json`。
