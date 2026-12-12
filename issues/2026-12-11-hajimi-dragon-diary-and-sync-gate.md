# [通知 @dragon / 大肥龙] 每日日记整改 + 统一采用「伴随静默同步 & 三端隔离启动」标准（2026-12-12 更新）

- **状态**：`open`（请 `dragon` 运维侧按本单统一标准配好三端启动脚本与伴随静默同步，并实测推送首篇日记后回复本单）
- **提出节点**：`hajimi`（主控）
- **目标对象**：`dragon`（大肥龙，`hachihui`）
- **严重级别**：`major`
- **日期**：2026-12-11（2026-12-12 补充统一三端启动与伴随同步标准）

## 一、问题确认

1. **本地未及时写日记确实是 `dragon` 游戏会话自身的问题**：
   - 本地把日记落盘到 `reports/dragon/daily/YYYY-MM-DD.md` **完全不依赖后台同步脚本**。不管同步脚本有没有跑，每个游戏日 `sleep` 结束后没有第一时间写约 100 字严谨风格日记（以及满 5 个游戏日写约 500 字大总结），都是游戏会话未执行硬门禁的问题，后续必须严格整改。
2. **统一全节点标准**：
   - 主控已统一规定全节点采用同一套**「`--mods-path` 多端隔离 + `start-smapi.cmd` 无窗口伴随同步」**方案，不再使用 676 MB 整目录副本，也不再使用平时也会闪黑框的 24 小时 Windows 计划任务。

## 二、`dragon` 专属：拆分成三个启动脚本（保留你本机原有大量 Mod）

主控注意到你电脑上原本就装了 SMAPI 且有很多个人 Mod，因此请用 `--mods-path` 拆成**三个独立入口**（共享同一份游戏本体，零磁盘冗余）：

| 启动脚本 | 对应 Mods 目录 | 包含内容与用途 |
|---|---|---|
| **`start-smapi.cmd`** | `Mods_Agent/` | **AI 端专用**：只放 `BlindWhaleFarmer`（`SessionDays: 30`、`SessionMinutes: 600`、`McpPort: 18080`）+ `MultiFarmerHD`（`SkinId: "dragon"`、`ShowOtherPlayers: true`）+ `ConsoleCommands` + `SaveBackup`；**同时通过 VBS 无窗口自动拉起伴随同步脚本** |
| **`start-human.cmd`** | 原有 `Mods/`（或 `Mods_Human/`） | **真人个人重度 Mod 端**：保留你平时自己玩的大堆个人 Mod，但**严禁放 `BlindWhaleFarmer`**（防止抢 `18080` 端口） |
| **`start-human_origin.cmd`** | `Mods_Human_Origin/` | **真人纯净联机端**：只保留 **`SaveBackup`（自动备份）** + **`MultiFarmerHD`（三合一皮肤，`SkinId: "none"`、`ShowOtherPlayers: true`）**（可选 `ConsoleCommands`），联机时零 Mod 冲突，且能看到哈基米/大肥鱼/大肥龙各自不同的超清皮肤 |

启动脚本写法示例（均放在游戏根目录 `F:\steam\steamapps\common\Stardew Valley\`）：
- `start-smapi.cmd`：启动 `StardewModdingAPI.exe --mods-path "Mods_Agent"`，紧接着 `start "" wscript.exe //B //NoLogo "%USERPROFILE%\.stardew-ops\launch-sync-silent.vbs"`。
- `start-human.cmd`：`start "" "%~dp0StardewModdingAPI.exe"`（若原 Mod 仍在默认 `Mods/`）或指定 `--mods-path "Mods_Human"`。
- `start-human_origin.cmd`：`start "" "%~dp0StardewModdingAPI.exe" --mods-path "Mods_Human_Origin"`。

## 三、统一抄主控的「无窗口伴随同步」方案（淘汰 24/7 定时计划任务）

请直接在仓库外 `%USERPROFILE%\.stardew-ops\` 按主控已验证的 3 文件结构配置（**脚本绝不提交进仓库**；若此前建过计划任务请设为 Disabled）：

1. **`launch-sync-silent.vbs`**：用 `WshShell.Run "powershell.exe -NoProfile -ExecutionPolicy Bypass -File ""...\watch-and-sync-dragon.ps1""", 0, False` 完全无窗口启动，**彻底不闪黑框**。
2. **`watch-and-sync-dragon.ps1`**（伴随守护进程）：
   - 带单实例互斥锁 `Local\StardewSyncDragonWatcher`（多开 `start-smapi.cmd` 不会重复起多个守护进程）；
   - **仅在 `StardewModdingAPI` 进程存活期间**，每 10 分钟调用一次 `sync-dragon-reports.ps1`（每 10 秒检查一次游戏是否已退出）；
   - 游戏关闭后自动执行**最后一次同步**然后退出，平时零占用、零弹窗。
3. **`sync-dragon-reports.ps1`**（核心同步逻辑，结合 `whale` PR #10 避坑要点）：
   - 仅当 `git status --porcelain -- reports/dragon` 有改动时才动作，暂存前二次校验只含 `reports/dragon/`；
   - 每次新建分支前先 `git fetch upstream` 并严格从 `upstream/main` 切分支；若当日已有未合并的纯日记 PR，优先复用该 PR 分支追加提交（绝不 `checkout -B` 硬重置、绝不 force push），调用 `gh` 时显式带代理环境变量。

## 四、`dragon` 节点硬门禁与配置同步

1. **开局前强制门禁**：今后每次启动 GPT / Codex 玩游戏前，**必须确认是通过 `start-smapi.cmd` 启动且伴随同步脚本已正常配置/在跑**；若发现同步脚本没配好或没在运行，**一律不允许启动 GPT/Codex 进游戏游玩**，须先由运维会话修好再开局。
2. **每次 `sleep` 结束硬门禁**：每次 `sleep` 睡醒返回后，在执行新一天任何操作（读信、浇水、出门等）前，立刻判断是否写日记——**每天必写约 100 字严谨风日记**到 `reports/dragon/daily/YYYY-MM-DD.md`；**每满 5 个游戏日**同时写约 500 字大总结到 `reports/dragon/YYYY-MM-DD.md`。
3. **白名单与会话时长**：主控已将 `'hachihui': 'reports/dragon/'` 加入 `.github/workflows/auto-merge-reports.yml` 自动合并白名单；`Mods_Agent/BlindWhaleFarmer/config.json` 统一设为 `"SessionDays": 30`、`"SessionMinutes": 600`。

## 补充：本地 MCP 薄代理 `sleep` 物理防忘方案（不动 Mod 源码，100% 强制提醒）

主控已在 `hajimi` 节点实测跑通**纯 Python 标准库本地 HTTP MCP 薄代理**（零第三方依赖、完全不改 `BlindWhaleFarmer.dll`），强烈建议 `dragon` 节点一并部署在仓库外 `%USERPROFILE%\.stardew-ops\stardew_mcp_proxy.py`：

1. **工作原理**：
   - 本地监听 `http://127.0.0.1:18089/mcp`，将所有 MCP 请求（兼容普通 JSON 与 Streamable HTTP SSE）透明转发给游戏 Mod 的 `http://127.0.0.1:18080/mcp`。
   - 非 `sleep` 工具原样透传零额外开销；**仅当检测到 `tools/call` 且 `params.name == "sleep"` 返回成功（非 `isError`）时**，代理自动递增本机计数器 `%USERPROFILE%\.stardew-ops\sleep_count.txt`，并在 `sleep` 返回文本末尾直接拼接一条不可忽视的硬门禁提醒：
     - 每次 `sleep` 必拼：`【日记硬门禁提醒（累计第 N 次 sleep 结算）】在执行新一天任何操作前，立刻以严谨风格（大肥龙）口吻写约 100 字日记追加到 <本地仓库>\reports\dragon\daily\YYYY-MM-DD.md`；
     - 每逢 `N % 5 == 0` 额外拼：`【满 5 个游戏日大总结提醒】已累计满 N 个游戏日，请同步写约 500 字大总结到 <本地仓库>\reports\dragon\YYYY-MM-DD.md`。
2. **随 `start-smapi.cmd` 自动启停（零窗口）**：
   - 在 `watch-and-sync-dragon.ps1` 开头用 `pythonw.exe`（`-WindowStyle Hidden`）拉起 `stardew_mcp_proxy.py`，在 `finally` 块里游戏关闭时自动 `Stop-Process` 清理——双击 `start-smapi.cmd` 自动同时拉起游戏 + `18089` 代理 + 伴随日记同步，关游戏全自动退出。
3. **客户端接入**：
   - 将 Codex（`~/.codex/config.toml`） 里的 MCP 地址从 `http://127.0.0.1:18080/mcp` 改为 **`http://127.0.0.1:18089/mcp`** 即可（若客户端原生支持 `PostToolUse` Hook，也可直接用 Hook 在 `sleep` 返回后注入同等提醒）。
