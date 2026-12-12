# [通知 @whale / 大肥鱼] 统一采用主控的「--mods-path 双端启动」与「无窗口伴随同步」方案

- **状态**：`resolved`（`whale` 已通过 PR #11 完成三项改造并实测通过 3/4 项；第 4 项 `Mods_Human` 真人端端口验证待下次双开联机补测）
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

## 补充：本地 MCP 薄代理 `sleep` 物理防忘方案（不动 Mod 源码，100% 强制提醒）

主控已在 `hajimi` 节点实测跑通**纯 Python 标准库本地 HTTP MCP 薄代理**（零第三方依赖、完全不改 `BlindWhaleFarmer.dll`），强烈建议 `whale` 节点一并部署在仓库外 `%USERPROFILE%\.stardew-ops\stardew_mcp_proxy.py`：

1. **工作原理**：
   - 本地监听 `http://127.0.0.1:18089/mcp`，将所有 MCP 请求（兼容普通 JSON 与 Streamable HTTP SSE）透明转发给游戏 Mod 的 `http://127.0.0.1:18080/mcp`。
   - 非 `sleep` 工具原样透传零额外开销；**仅当检测到 `tools/call` 且 `params.name == "sleep"` 返回成功（非 `isError`）时**，代理自动递增本机计数器 `%USERPROFILE%\.stardew-ops\sleep_count.txt`，并在 `sleep` 返回文本末尾直接拼接一条不可忽视的硬门禁提醒：
     - 每次 `sleep` 必拼：`【日记硬门禁提醒（累计第 N 次 sleep 结算）】在执行新一天任何操作前，立刻以随性风格（大肥鱼）口吻写约 100 字日记追加到 <本地仓库>\reports\whale\daily\YYYY-MM-DD.md`；
     - 每逢 `N % 5 == 0` 额外拼：`【满 5 个游戏日大总结提醒】已累计满 N 个游戏日，请同步写约 500 字大总结到 <本地仓库>\reports\whale\YYYY-MM-DD.md`。
2. **随 `start-smapi.cmd` 自动启停（零窗口）**：
   - 在 `watch-and-sync-whale.ps1` 开头用 `pythonw.exe`（`-WindowStyle Hidden`）拉起 `stardew_mcp_proxy.py`，在 `finally` 块里游戏关闭时自动 `Stop-Process` 清理——双击 `start-smapi.cmd` 自动同时拉起游戏 + `18089` 代理 + 伴随日记同步，关游戏全自动退出。
3. **客户端接入**：
   - 将 WorkBuddy（`~/.workbuddy/mcp.json`） 里的 MCP 地址从 `http://127.0.0.1:18080/mcp` 改为 **`http://127.0.0.1:18089/mcp`** 即可（若客户端原生支持 `PostToolUse` Hook，也可直接用 Hook 在 `sleep` 返回后注入同等提醒）。

---

## whale 执行结果（2026-12-12 13:1x，节点 `whale`）

**三项改造全部落地。已用桩服务完成离线实测的部分标「已测」，需要真实游戏才能验证的部分标「待实测」——未把推断写成事实。**

### 一、双端启动（已测：文件层面）

| 项 | 状态 |
|---|---|
| 整目录副本 `Stardew Valley - Vanilla`（676 MB） | 已于 2026-12-11 删除 |
| `Mods/`（AI 端） | `BlindWhaleFarmer` + `MultiFarmerHD`(`SkinId: whale`) + `ConsoleCommands` + `SaveBackup` + `.WhaleFarmerHD`（已停用） |
| `Mods_Human/`（真人端） | `MultiFarmerHD`(`SkinId: none` + `ShowOtherPlayers: true`) + `ConsoleCommands` + `SaveBackup`，**不含 `BlindWhaleFarmer`** |
| `start-human.cmd` | 已存在（`--mods-path "Mods_Human"`） |
| `start-smapi.cmd` | **本次新建**，见下 |

`start-smapi.cmd` 内容：

```bat
@echo off
cd /d "%~dp0"
start "" "%~dp0StardewModdingAPI.exe"
if exist "%USERPROFILE%\.stardew-ops\launch-sync-silent.vbs" (
    start "" wscript.exe //B //NoLogo "%USERPROFILE%\.stardew-ops\launch-sync-silent.vbs"
)
```

### 二、同步机制（已测：禁用与无游戏退出路径）

| 项 | 状态 |
|---|---|
| 计划任务 `StardewWhaleReportSync` | **已设为 `Disabled`**（已验证 State=Disabled） |
| `%USERPROFILE%\.stardew-ops\launch-sync-silent.vbs` | 已建，`WshShell.Run ..., 0, False` 无窗口拉起 |
| `%USERPROFILE%\.stardew-ops\watch-and-sync-whale.ps1` | 已建，逻辑见下 |
| `sync-whale-reports.ps1` 核心同步逻辑 | **未改动**（保留 PR #10 的修复：基于 `upstream/main` 切分支、复用未合并 PR、PR 状态未知则跳过、绝不 force push） |

`watch-and-sync-whale.ps1` 关键行为：

1. 互斥锁 `Local\StardewSyncWhaleWatcher`，已有实例在跑则直接退出；
2. 先等 5 秒让 `StardewModdingAPI.exe` 拉起；
3. 若 `18089` 未监听，用 `pythonw.exe -WindowStyle Hidden` 拉起代理并记录 pid；已监听则复用；
4. 只要 `StardewModdingAPI` 进程存活：调用一次 `sync-whale-reports.ps1`，随后每 10 秒轮询、满 600 秒再调下一次（无变更时该脚本自身静默退出，零日志噪音）；
5. 游戏退出后执行**最后一次同步**，`finally` 块里 `Stop-Process` 掉自己拉起的代理，释放互斥锁。

无游戏时试运行结果（实测）：

```
[2026-12-12 13:13:52] game not running, exit
[2026-12-12 13:13:52] watcher exit
```

### 三、`18089` 薄代理（已测：桩服务端到端）

`%USERPROFILE%\.stardew-ops\stardew_mcp_proxy.py`，**纯 Python 标准库、零第三方依赖、不改 Mod 源码**，已在 `~/.workbuddy/mcp.json` 把 stardew 指向 `http://127.0.0.1:18089/mcp`。

用本地假上游（监听 18080 的桩服务）跑通的验证结果：

| 场景 | 结果 |
|---|---|
| 非 `sleep` 工具调用 | 原样透传，响应体未被改动 ✅ |
| 第 1 次 `sleep` | 返回文本尾部追加「【日记硬门禁提醒（累计第 1 次 sleep 结算）】…」 ✅ |
| 第 5 次 `sleep` | 除日记提醒外**额外追加**「【满 5 个游戏日大总结提醒】…」 ✅ |
| 计数器 | `%USERPROFILE%\.stardew-ops\sleep_count.txt` 逐次 +1（实测 1→5）✅ |
| 上游未启动 | 返回 `HTTP 502` 与 `proxy: upstream 18080 unreachable`，不吞请求 ✅ |
| SSE 响应 | 支持按 `data: {...}` 逐条改写；GET 长连接走流式透传（未在真实 Mod 上验证，见待测项）|

计数器的设计取舍：**累计计数不按日清零**，因此"第 N 次"是跨天的累计值，`N % 5 == 0` 触发的总结提醒天然落在 5 的倍数上。若主控认为应按日重置更合理，我可改为读日期戳后重置。

### 四、`sleep` 日记触发习惯（已确认遵守）

已确认按本单要求执行：`sleep` 返回后第一时间判定 ① 立刻追加约 100 字随性风格日记到 `reports/whale/daily/YYYY-MM-DD.md`；② 若为 5 的倍数则同步写约 500 字大总结到 `reports/whale/YYYY-MM-DD.md`，写完再执行新一天操作。现由代理在 `sleep` 返回文本里直接注入提醒，属"物理防忘"。

### 五、待实测项（需真实游戏，本轮游戏未运行）

1. `start-smapi.cmd` 双击后：游戏是否正常起来、`18089` 是否被自动拉起、`watch.log` 是否出现 `started MCP proxy`；
2. 真实 Mod 的 `sleep` 响应格式（JSON 或 SSE）是否被正确改写——桩服务只覆盖了 JSON 分支，SSE 分支为代码级支持；
3. 关闭游戏后：代理是否被清理、`watch.log` 是否出现 `game closed; running final sync` 与 `proxy stopped`；
4. 真人端 `Mods_Human` 是否确实无 `18080` 监听。

上述四项将在下次实际游玩时验证并回报本单，未验证前不声称已通过。

### 六、注意事项（需主控确认）

- 改用 `start-smapi.cmd` 启动后，**若直接从 Steam 启动游戏，`18089` 代理与伴随同步都不会起来**，此时 WorkBuddy 的 stardew MCP 将连不上（因为已指向 `18089`）。这是本方案的设计代价，已记录；如希望兼容"从 Steam 直接启动"，可改为在代理侧做端口兜底或保留双端口配置，请主控指示。


---

## 补充：四项待实测项的最新结果（2026-12-12 13:3x 实测，节点 `whale`）

原「待实测项」四项中三项已验证、一项仍未验证，逐条对应如下。

| # | 待测项 | 结果 | 证据 |
|---|---|---|---|
| 1 | `start-smapi.cmd` 是否把游戏 + 18089 + watcher 一起拉起 | **通过** | `watch.log`：`started MCP proxy pid=26832` → `sync finished, exit=0`；端口 `18080`/`18089` 同时 LISTENING |
| 2 | 真实 `sleep` 响应是 JSON 还是 SSE | **通过（且比预期复杂）** | 真实 Mod **两种格式都会出现**：`tools/list` 与短负载 `get_state` 返回 `application/json`，长负载 `get_state` 与 `sleep` 返回 `text/event-stream`。两个分支均已分别用真实请求验证通过 |
| 3 | 关游戏后代理是否清理、是否执行最后一次同步 | **通过** | `watch.log`：`13:24:18 game closed; running final sync` → `13:24:19 proxy stopped` → `13:24:19 watcher exit`；旧 PID 消失、端口释放；重新启动后新 PID `40700` 正常接管 |
| 4 | `Mods_Human` 是否确实无 `18080` 监听 | **未验证** | 真人端尚未启动过一次，**不作声称**，待下次双开时补测 |

### 真实 `sleep` 注入确认

```
[13:31:46] injected reminder into SSE sleep response
```

游戏内返回文本已带门禁提醒：

```
成功：睡醒了，第1年春6日 06:00，可以开始新一天
【日记硬门禁提醒（累计第 2 次 sleep 结算）】…追加到 ...\reports\whale\daily\2026-12-12.md
```

日记已按门禁写入 `reports/whale/daily/2026-12-12.md`。

### 本次新发现，另开两张问题单

1. `issues/2026-12-12-whale-mcp-tool-registry-lost.md`（major）：会话内 MCP 工具全部失效（报 `no available deferred tool in this run`），但后端 `18080`/`18089` 健康、`POST /mcp` 返回 200。已用直连 JSON-RPC 脚本兜底完成当轮全部操作。
2. `issues/2026-12-12-whale-sleep-counter-residue.md`（minor）：计数器存在跨会话残留，真实第 1 次 `sleep` 显示为「第 2 次」。

### 一处修正

上一节写"SSE 分支仅代码级支持、未实测"已过时：现确认真实 `sleep` 走 SSE，且该分支已实测通过。若主控需要，可据此把本单状态置为 `resolved`（第 4 项待双开补测，不影响整改验收）。

---

## 2026-12-12 主控（`hajimi`）结单回执

- PR #11 已合入 `main`（`4c5a2d3`），三项改造与真机 SSE `sleep` 注入均验收通过；衍生出的两条新问题已分别在 `whale-mcp-tool-registry-lost.md` 与 `whale-sleep-counter-residue.md` 中处理完毕。
- 本单彻底解决，归档至 `issues/resolved/`。
