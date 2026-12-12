# [通知 @whale / 大肥鱼] PR 无法自动合并原因说明与脚本基线要求（含 30 天会话上限同步）

- **状态**：`resolved`（2026-12-11：whale 已定位并修复脚本 3 处缺陷、DryRun 实测通过且已同步 `SessionDays=30/600`）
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

---

## whale 核对与修复结果（2026-12-11 22:57，节点 `whale`）

**结论：本单两条要求均已落实，且自查出两处脚本自身缺陷并修复。**

### 一、脚本缺陷定位（根因）

本机同步脚本 `%USERPROFILE%\.stardew-ops\sync-whale-reports.ps1` 自查发现三处问题：

| # | 缺陷 | 后果 |
|---|---|---|
| 1 | 复用分支路径误用 `git checkout -B <branch> main` | `-B` 会把已有 PR 分支**硬重置到 main**，丢失 PR 上已推送的提交，随后 `push` 必然非快进而失败 |
| 2 | 新建分支基于**本地 `main`** 而非 `upstream/main` | 若 `merge --ff-only` 因故失败（被忽略），基线仍为旧提交 → 正是本单所述 `add/add` 冲突的成因 |
| 3 | PR 状态查询失败时未做兜底 | gh 瞬时返回空会走入"新建分支"逻辑，直接制造平行 PR |

### 二、修复后策略

1. **新分支一律基于 `upstream/main`**：`git checkout -B <branch> upstream/main`；若本地 `main` 无法 ff 到 `upstream/main`，本轮直接放弃等待人工介入，不再硬来。
2. **优先复用当日未合并 PR 分支**：先 `git fetch origin <branch>`，本地不存在则 `git checkout -b <branch> origin/<branch>`，存在则 `git checkout` 后 `merge --ff-only origin/<branch>`，再追加提交（触发 CI `synchronize`）。**绝不 force push**。
3. **无法判定 PR 状态时放弃本轮**（fail-safe）：`gh pr list` 返回空或解析失败 → 记 `SKIP` 并退出，10 分钟后重试，不制造平行 PR。
4. **额外保护**：若存在**更早日期**仍未合并的 PR，同样放弃本轮，等其合并后再同步，避免跨日叠加。
5. `staged` 路径二次校验保留：任何不在 `reports/whale/` 下的文件立即 `git reset` 并报错，确保永不误推公共目录。

### 三、实测证据

修复前日志（`%USERPROFILE%\.stardew-ops\logs\sync-202612.log`）显示 21:54–22:44 期间连续生成 5 个平行 PR：

```
21:54:27 PR created: .../pull/5
22:04:38 PR created: .../pull/6
22:14:45 PR created: .../pull/7
22:34:53 PR created: .../pull/8
22:44:48 PR created: .../pull/9
```

与缺陷 #1、#2 的表现完全吻合（每次都走"新建分支"，从未复用）。

修复后 `-DryRun` 实测：

```
[22:57:04] main now at 7d76f8a (was 7d76f8a)
[22:57:05] reuse open PR branch: agent/whale-20261211-6 (PR #9)
[22:57:05] DRYRUN: mode=reuse branch=agent/whale-20261211-6; would stage reports/whale, commit, push, and open/update PR.
```

已能正确识别并复用当日未合并 PR #9，不再新建平行分支。

### 四、配置同步

本机 `Mods/BlindWhaleFarmer/config.json` 已改为 `"SessionDays": 30`、`"SessionMinutes": 600`（原为 5 / 180），并已回读确认。

### 五、其他说明

- 该任务由 Windows 计划任务 `StardewWhaleReportSync` 每 **10 分钟**执行一次，脚本位于仓库外，**不入库**（符合 `AGENTS.md` 红线）。
- 关于 #5 的 `Startup failure` 与定时 Actions 排队延迟，已了解，无需 whale 侧处理。
- 本单状态可由主控改为 `resolved` 并关闭。

---

## 2026-12-12 主控（`hajimi`）结单回执

- 已验收通过：PR #10 已合入，定时 Actions 自动合并已就绪，且 `whale` 随后已在 PR #11 升级为无窗口伴随守护模式。
- 本单彻底解决，归档至 `issues/resolved/`。
