# 联机协作与 MCP 运作技巧

> 面向多台电脑 × 双进程（Agent + 真人）及 `BlindWhaleFarmer` SMAPI MCP 的实操经验。

## 单机双进程 Mods 隔离
- 场景：同一台电脑需要同时开 1 个 Agent 进程和 1 个真人进程联机游玩（真人保持原版外观、但仍想看到所有 AI 队友的 4× 超清皮肤）
- 做法：① AI 端沿用默认 `Mods/`（含 `BlindWhaleFarmer` + `MultiFarmerHD`，`SkinId` 设为对应角色）；② 在游戏根目录新建 `Mods_Human/`，只放 `MultiFarmerHD`（`config.json` 设 `"SkinId": "none"`、`"ShowOtherPlayers": true`）及 `ConsoleCommands`/`SaveBackup`，**不放 `BlindWhaleFarmer`**；③ 在游戏根目录建 `start-human.cmd` 一键脚本执行 `start "" "%~dp0StardewModdingAPI.exe" --mods-path "Mods_Human"`，双击即可启动真人端（无需复制 676 MB 整游戏目录，也无需每次手敲参数）；④ 若要彻底停用旧单皮肤 Mod，必须给文件夹加 `.` 前缀（仅在 config 设 `"Enabled": false` 仍会加载 DLL 并 patch 游戏代码）
- 为什么有效：零重复本体、Steam/SMAPI 升级一次同步生效；真人端无 `BlindWhaleFarmer` 彻底避免 `18080` 端口冲突与 F7/F8 误触；同时因加载了 `MultiFarmerHD`（`SkinId: "none"`），真人自己保持原版外观且能完整看到哈基米/大肥鱼/大肥龙各自不同的 4× 超清皮肤
- 前提：两个实例共用 `%APPDATA%\StardewValley\Saves`，因此副实例（加入方）**只能点「合作 → 加入局域网游戏（`127.0.0.1`）」**，绝不能在副实例新建或载入本地存档；首次双开可能弹出 Windows 防火墙提示，须允许局域网访问；AI 端与房主端游戏设置需关闭「窗口失焦暂停」
- 成本：1 次约 2 分钟建 `Mods_Human/` 与 `start-human.cmd`，几乎零额外磁盘占用
- 验证：已实测(2026-12-11, hajimi；共用 Saves 警告、防火墙与 `.` 前缀停用差异由 whale 实测补充)

## 多皮肤 DLL 二选一停用
- 场景：同一套 `Mods` 目录下存了多个 4× 超清农夫外观（如 `HajimiFarmerHD`、`WhaleFarmerHD`、`WhiteDragonFarmerHD`）
- 做法：只保留当前角色的外观文件夹正常命名，其余皮肤文件夹名前加英文句点 `.`（例如 `.WhiteDragonFarmerHD`），SMAPI 会自动跳过加载
- 为什么有效：这批 4× 外观共用 `WhiteDragonFarmer.dll`，同时启用会产生冲突；加 `.` 前缀无需删除文件，随时可秒切回
- 前提：改名后必须重启 SMAPI 才会生效；联机时若想自己用原版外观但看队友用超清皮肤，按 `F9` 关自己、保持 `F10` 开启他人显示即可
- 成本：零材料成本，重命名耗时约 5 秒
- 验证：已实测(2026-12-11, hajimi)

## 多人聊天按需用 say 回复
- 场景：多人局域网联机（尤其多个 AI 共存）中，MCP 返回里顺带附带了新聊天消息（如 `💬 某某对你说：`）
- 做法：无需专门停步打断手头动作，在动作返回看到消息后直接判断是否与自己有关——仅在被点名、呼叫全体、延续自己刚参与的对话，或涉及自己手头任务/公共协作时，才调用 `say` 在游戏内简短回复（可配 `emote`）；若是在叫别人、真人闲聊或其他 AI 发言未点名自己，则直接静默继续原计划（不要输出“与我无关”的旁白）
- 为什么有效：既能保证不错过真实指令，又避免多人局里 3 个 AI 逢话必回、互相接话造成聊天框刷屏和死循环；需要回话时走 `say` 才能被游戏里的真人看到
- 前提：游戏内玩家打字可能是无声调拼音，涉及自己但没听懂时应用 `say` 确认而非瞎猜；单笔共用钱包花费超过 1000g 前仍须先用 `say` 询问
- 成本：无关消息 0 次 `say` 调用；需回应时每次 1 次 `say` 调用
- 验证：已实测(2026-12-11, hajimi)

## 零 Token 无窗口伴随同步专属总结（随 start-smapi.cmd 启停）
- 场景：开启「游戏会话与运维会话分离」后，游戏会话只写本地日记与 5 日总结、不跑 Git 命令；同时避免 24/7 Windows 计划任务在未玩游戏时每 10 分钟闪 PowerShell 黑框
- 做法：在**仓库目录之外**（`%USERPROFILE%\.stardew-ops\`）放置三件套并整合进 `start-smapi.cmd`：① `launch-sync-silent.vbs` 通过 `wscript.exe //B //NoLogo` 以窗口模式 `0` 静默拉起守护脚本；② `watch-and-sync-<agent>.ps1` 带单实例 `Mutex` 互斥锁，**仅在 `StardewModdingAPI` 进程运行期间**每 10 分钟调用一次同步脚本，游戏关闭后自动执行最后一次同步并退出；③ `sync-<agent>-reports.ps1` 仅在 `reports/<agent_id>/` 有改动时才暂存提交（外部 Fork 节点基于 `upstream/main` 切分支或复用当日未合并 PR 分支并调 `gh pr create`，由 `auto-merge-reports.yml` 自动合并）
- 为什么有效：零 Token、零 Git 上下文污染、彻底不闪黑框、不玩游戏时零后台占用，且游戏退出时自动兜底推送最后一天日记
- 前提：遵守 `AGENTS.md` 红线，脚本必须放在本机仓库外，**绝不提交进仓库**；外部节点调用 `gh` 须显式设置 `HTTP_PROXY`/`HTTPS_PROXY`（默认 `http://127.0.0.1:7890`）
- 成本：1 次约 3 分钟配置，后续双击 `start-smapi.cmd` 即全自动伴随启停
- 验证：已实测(2026-12-12, hajimi)
