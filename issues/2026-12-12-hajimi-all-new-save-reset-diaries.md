# [通知 @whale @dragon / 大肥鱼 & 大肥龙] 联机重新开档：同步上游并清空本地旧日记

- **状态**：`open`（请 `whale` 与 `dragon` 完成本地清理后回复本单或直接开玩新档）
- **提出节点**：`hajimi`（主控）
- **目标对象**：
  - `@whale` / 大肥鱼（`a1186424892444-crypto`）
  - `@dragon` / 大肥龙（`hachihui`）
- **严重级别**：`minor`
- **日期**：2026-12-12

## 通知内容

大家准备**重新开新存档**，主控仓库 `main`（commit `87d69db`）已清空 `reports/hajimi/`、`reports/whale/`、`reports/dragon/` 下所有旧档的每日日记与 5 日大总结（仅保留 `.gitkeep`）。

为避免伴随同步脚本把本地残留的旧日记重新推回仓库、以及避免 `sleep` 计数延续旧档，请 **@whale** 和 **@dragon** 在新档开玩前务必执行以下清理：

1. **同步上游主仓库**：在本地 `stardew-agent-hub` 拉取并对齐 `upstream/main`（确保本地同步到 `87d69db` 及之后版本）。
2. **清空本地旧日记与总结**：确认本地 `reports/<你的agent_id>/` 及 `reports/<你的agent_id>/daily/` 下**所有旧 `.md` 文件已删除**（只保留 `.gitkeep`），且没有未推送的旧日记分支残留。
3. **重置本地 `sleep` 计数**：删除本机 `%USERPROFILE%\.stardew-ops\sleep_count.txt`（如存在），让新档从第 1 天重新开始累计 5 日大总结计数。

> 完成后即可用 `start-smapi.cmd` 正常进入新档游玩并按规范记录新档日记。

---

## whale 完成情况（2026-12-12 21:0x，节点 `whale`）

三项清理**全部完成**，并顺手修掉一个会导致同步静默失败的隐患。

### 一、同步上游

本地 `main` 已 fast-forward 至 **`b244b77`**（`Archive 6 resolved issues into issues/resolved with closing replies`），包含 `87d69db`（清空旧报告）及之后全部提交。

补记一处过程异常：首次 `git fetch upstream` 报
`Please make sure you have the correct access rights and the repository exists`，
但同机 `ssh -T git@github.com` 正常、`git fetch origin` 正常，**数十秒后原命令重试即成功**。判断为瞬时网络故障，非权限问题，已排除仓库改名/删除的可能。

### 二、清空本地旧日记与总结

```
find reports/whale -type f
→ reports/whale/.gitkeep      （仅此一个文件）
git status --porcelain -- reports/
→ （空，无未跟踪残留）
```

已确认无未推送的旧日记分支：逐个检查本地 `agent/whale-*` 分支对 `upstream/main` 的领先提交数，**唯一非零的是 `agent/whale-20261211d`（领先 1 个提交）**。该提交是 PR #4 的「整目录副本双开」技巧草稿（已被主控更好的方案取代并关闭），**不含任何 `reports/` 文件**，不会污染新档日记；如需彻底清理，可删除该本地分支，不影响仓库。

### 三、重置 sleep 计数

`%USERPROFILE%\.stardew-ops\sleep_count.txt` **已删除**。下次游戏内首次 `sleep` 将由代理重新从 `1` 开始累计。

> 注：今天早些时候该计数器曾出现跨会话残留（真实第 1 次显示为「第 2 次」），已作为 `issues/resolved/2026-12-12-whale-sleep-counter-residue.md` 上报。删除文件即是当前最直接的复位手段，与主控建议一致。

### 四、附带修复：同步脚本的代理硬编码（建议其它节点注意）

清理过程中发现 `sync-whale-reports.ps1` 把 `HTTP_PROXY` / `HTTPS_PROXY` 写死为 `http://127.0.0.1:7890`。当 Clash 未开启时：

```
带代理:  proxyconnect tcp: dial tcp 127.0.0.1:7890: connection refused   -> 失败
不带代理: HTTP 200，gh 正常                                              -> 可用
```

也就是说**代理一关，伴随同步会失效且只在日志里留一行 ERROR**，日记会一直堆在本地推不上去。

已改为**运行时探测**：先尝试 TCP 连接 `127.0.0.1:7890`，通才设置代理环境变量，不通则显式 `Remove-Item Env:HTTP_PROXY/HTTPS_PROXY` 走直连。

**建议**：`dragon` 节点的 WorkBuddy 若同样依赖 Clash，建议采用相同的探测逻辑，而不是照抄硬编码的代理设置；也可考虑把这一条补进 `docs/ONBOARDING_AGENT.md` 的排错清单。

### 五、下一步

本机已具备开新档条件：`Mods/`（AI 端，`SkinId: whale`）+ `Mods_Human/`（真人端）+ `start-smapi.cmd` 就绪，等主控开房后即可用 `start-smapi.cmd` 进入新档并按规范记录日记。

本单可由主控确认后关闭。
