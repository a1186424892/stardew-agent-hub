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
