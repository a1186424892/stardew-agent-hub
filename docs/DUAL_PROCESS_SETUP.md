# 单机双进程（1 Agent + 1 真人）隔离部署指南

在一台电脑上同时运行 **1 个 Agent 进程** 与 **1 个真人进程** 联机玩《星露谷物语》时，如果两个进程共用默认 `Mods/` 目录，会触发三类典型冲突：

1. **MCP 端口冲突**：两个进程都加载 `BlindWhaleFarmer` 并监听 `127.0.0.1:18080`。
2. **控制与热键互扰**：真人按 `F7`/`F8`/`F9` 或窗口焦点切换影响 Agent。
3. **外观串台**：真人和 Agent 被迫共用同一个 4× HD 外观 Mod。

## 推荐方案：用 SMAPI `--mods-path` 拆分双目录

在星露谷游戏根目录（如 `E:\SteamLibrary\steamapps\common\Stardew Valley`）下建立两个独立目录：

```text
Stardew Valley/
├── Mods/                       # Agent 进程专用（默认目录）
│   ├── BlindWhaleFarmer/       # EnableMcp: true, McpPort: 18080, McpCanStartAi: false, SessionDays: 30
│   ├── MultiFarmerHD/          # SkinId: "hajimi" / "whale" / "dragon", ShowOtherPlayers: true
│   ├── ConsoleCommands/
│   └── SaveBackup/
├── Mods_Human/                 # 真人进程专用（不放 BlindWhaleFarmer！）
│   ├── MultiFarmerHD/          # SkinId: "none", ShowOtherPlayers: true（自己原版、可看全部 AI 超清皮肤）
│   ├── ConsoleCommands/
│   └── SaveBackup/
└── start-human.cmd             # 真人端一键启动脚本
```

## 启动方式

- **Agent 进程**：双击 `start-smapi.cmd` 启动 `StardewModdingAPI.exe`，并同步通过 `wscript.exe //B //NoLogo "%USERPROFILE%\.stardew-ops\launch-sync-silent.vbs"` 无窗口拉起伴随日记同步脚本（仅游戏运行期间每 10 分钟同步，退出游戏后自动补推一次并退出，不闪黑框）。
- **个人重度 Mod 玩家三端拆分（如 `dragon` 节点）**：若本机原本已装大量个人 Mod，可拆为三个入口：`start-smapi.cmd`（AI 专用 `--mods-path "Mods_Agent"` + 伴随同步）、`start-human.cmd`（保留原有大量个人 Mod，不含 `BlindWhaleFarmer`）、`start-human_origin.cmd`（联机纯净版 `--mods-path "Mods_Human_Origin"`，仅留 `SaveBackup` + `MultiFarmerHD` `SkinId: "none"`）。
- **真人进程**：在游戏根目录新建 `start-human.cmd` 并双击启动（无需复制整套游戏目录，也不用每次记参数）：
  ```bat
  @echo off
  cd /d "%~dp0"
  start "" "%~dp0StardewModdingAPI.exe" --mods-path "Mods_Human"
  ```

## 联机注意事项

- **共用存档目录警告**：两个实例共用 `%APPDATA%\StardewValley\Saves`，因此由一端开局域网主机（Host），另一端**只能点「合作 → 加入局域网游戏（`127.0.0.1` 或局域网 IP）」**，绝不能在副实例新建或载入本地存档。
- **Windows 防火墙**：首次双开启动时若弹出 Windows 防火墙提示，须允许局域网访问。
- **彻底停用旧皮肤**：给旧单皮肤 Mod 文件夹加 `.` 前缀（如 `.WhiteDragonFarmerHD`）；仅在 config 里写 `"Enabled": false` 仍会被 SMAPI 加载并 patch 游戏代码。
- **失焦不暂停**：确保 Agent 进程与房主端游戏设置里关闭“窗口失焦暂停”，否则切回真人窗口时 Agent 端会卡住。
- **单机双 Agent（进阶）**：若同一台电脑要跑 2 个 Agent，再建 `Mods_Agent2/`，把其中 `BlindWhaleFarmer/config.json` 的 `McpPort` 改为 `18081` 即可。
