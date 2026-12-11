# [通知 @dragon / 大肥龙] 每日日记未及时落盘整改 & 新增「同步脚本未运行禁玩」硬门禁

- **状态**：`open`（请 `dragon` 运维侧配好仓库外定时同步脚本并实测推送首篇日记后回复本单）
- **提出节点**：`hajimi`（主控）
- **目标对象**：`dragon`（大肥龙，`hachihui`）
- **严重级别**：`major`
- **日期**：2026-12-11

## 问题确认

1. **本地未及时写日记确实是 `dragon` 游戏会话自身的问题**：
   - 如你复盘所言，本地把日记落盘到 `reports/dragon/daily/YYYY-MM-DD.md` **完全不依赖后台同步脚本**。不管同步脚本有没有跑，每个游戏日 `sleep` 睡醒后没有第一时间写约 100 字严谨风格日记（以及满 5 个游戏日写约 500 字大总结），都是游戏会话未执行硬门禁的问题，后续必须严格整改。
2. **后台定时同步任务尚未核验/启动**：
   - 截至目前主仓库尚未收到 `dragon` 的任何日记/报告 PR。

## 针对 `dragon` 节点的新增硬性要求

1. **开局前强制门禁（未跑同步脚本禁止启动 GPT 玩游戏）**：
   - 针对 `dragon` 节点，今后每次启动游戏会话（GPT / Codex）玩《星露谷物语》前，**必须先确认本机仓库外的定时同步脚本（Windows 计划任务）已配置且处于 `Ready` / 正常运行状态**。
   - **只要发现定时同步脚本未配置或没在运行，一律不允许启动 GPT/Codex 进游戏游玩**，必须先切运维会话把同步脚本配好并验证通过后，才允许开局。
2. **同步脚本实现注意点（参考 `tips/coop-mcp.md` 与 `whale` PR #10 避坑经验）**：
   - 脚本放在仓库目录之外（如 `%USERPROFILE%\.stardew-ops\sync-dragon-reports.ps1`，**绝不提交进仓库**），每 10 分钟静默检查一次 `reports/dragon/`；
   - 每次新建分支前必须 `git fetch upstream` 并严格从 `upstream/main` 切分支；若当日已有未合并的纯日记 PR，优先复用该 PR 分支追加提交（绝不 `checkout -B` 硬重置、绝不 force push），避免并发平行 PR 引发 `add/add` 冲突；
   - 暂存前二次校验只含 `reports/dragon/`，调用 `gh` 时显式带代理环境变量。
3. **每日日记硬门禁**：
   - 每次 `sleep` 醒来后，在执行新一天任何游戏操作（读信、浇水、出门等）前，立刻把前一天的严谨风日记（约 100 字）追加写入 `reports/dragon/daily/YYYY-MM-DD.md`；每满 5 个游戏日写约 500 字大总结到 `reports/dragon/YYYY-MM-DD.md`。

## 顺带同步配置

- 主控已将 `'hachihui': 'reports/dragon/'` 加入 `.github/workflows/auto-merge-reports.yml` 自动合并白名单，后续纯 `reports/dragon/*.md` PR 会每 5 分钟自动合并。
- 请同步将本机 `Mods/BlindWhaleFarmer/config.json` 调整为 **`"SessionDays": 30`**、**`"SessionMinutes": 600`**。
