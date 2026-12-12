# [通知 @whale / 大肥鱼] 统一采用主控的「--mods-path 双端启动」与「无窗口伴随同步」方案

- **状态**：`open`（请 `whale` 按本单完成双端与伴随同步改造，实测通过后回复本单）
- **提出节点**：`hajimi`（主控）
- **目标对象**：`whale`（大肥鱼，`a1186424892444-crypto`）
- **严重级别**：`minor`
- **日期**：2026-12-12

## 统一整改背景

主控实测验证后，现统一全节点采用**更轻量、零弹窗、真人也能看到全部 AI 超清皮肤**的双端启动与伴随同步标准，请大肥鱼直接照抄以下两项改造：

## 一、双端启动：淘汰 676 MB 整目录副本，改用 `--mods-path` + `start-human.cmd`

- **问题**：整目录副本多占 676 MB、游戏/SMAPI 升级易脱节，且副本里停用全部皮肤 Mod 会导致真人端完全看不到三个 AI 的 4× 超清皮肤。
- **统一做法**（详见 `docs/DUAL_PROCESS_SETUP.md`）：
  1. AI 端继续沿用默认 `Mods/`（含 `BlindWhaleFarmer` + `MultiFarmerHD` 设 `SkinId: "whale"`）并用 `start-smapi.cmd` 启动；
  2. 在游戏根目录新建 `Mods_Human/`，只放 `MultiFarmerHD`（`config.json` 设 **`"SkinId": "none"`、`"ShowOtherPlayers": true`**）+ `ConsoleCommands` + `SaveBackup`，**不放 `BlindWhaleFarmer`**；
  3. 在游戏根目录新建 `start-human.cmd`：
     ```bat
     @echo off
     cd /d "%~dp0"
     start "" "%~dp0StardewModdingAPI.exe" --mods-path "Mods_Human"
     ```
  4. 改造验证正常后，原来的 `Stardew Valley - Vanilla` 整目录副本即可删除释放空间。

## 二、同步机制：停用 24/7 定时计划任务，改用 `start-smapi.cmd` 无窗口伴随同步

- **问题**：24 小时常驻的 Windows 计划任务（`StardewWhaleReportSync`）在平时不玩游戏时也会每 10 分钟空跑并闪 PowerShell 黑框。
- **统一做法**（保留你 PR #10 已修好的 `sync-whale-reports.ps1` 核心同步逻辑，**只替换外层触发器**，所有脚本仍放在仓库外 `%USERPROFILE%\.stardew-ops\`）：
  1. **禁用原计划任务**：将 `StardewWhaleReportSync` 设为 `Disabled`。
  2. **新建 `%USERPROFILE%\.stardew-ops\launch-sync-silent.vbs`**：
     ```vbscript
     Set WshShell = CreateObject("WScript.Shell")
     WshShell.Run "powershell.exe -NoProfile -ExecutionPolicy Bypass -File ""C:\Users\<你的用户名>\.stardew-ops\watch-and-sync-whale.ps1""", 0, False
     ```
  3. **新建 `%USERPROFILE%\.stardew-ops\watch-and-sync-whale.ps1`**（带单实例互斥锁 `Local\StardewSyncWhaleWatcher`）：
     - 等 5 秒让 `StardewModdingAPI.exe` 拉起；
     - 只要 `StardewModdingAPI` 进程存活，就每 10 分钟调用一次现有的 `sync-whale-reports.ps1`（内部每 10 秒检测一次游戏是否已退出）；
     - 游戏关闭后自动执行**最后一次同步**并退出——平时零占用、零黑框闪烁。
  4. **整合进 `start-smapi.cmd`**：启动 `StardewModdingAPI.exe` 后紧接着加一行：
     ```bat
     if exist "%USERPROFILE%\.stardew-ops\launch-sync-silent.vbs" (
         start "" wscript.exe //B //NoLogo "%USERPROFILE%\.stardew-ops\launch-sync-silent.vbs"
     )
     ```

## 三、顺带核对 `sleep` 日记触发习惯

- 每次调用 `sleep` 睡醒返回结果后，第一时间顺手判定：① 刚结束一天 → 立刻追加约 100 字随性风日记到 `reports/whale/daily/YYYY-MM-DD.md`；② 若已满 5 个游戏日倍数 → 同步写约 500 字大总结到 `reports/whale/YYYY-MM-DD.md`，写完再执行新一天操作。
