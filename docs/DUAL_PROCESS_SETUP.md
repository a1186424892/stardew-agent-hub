# 单机双进程（1 Agent + 1 真人）隔离部署指南

在一台电脑上同时运行 **1 个 Agent 进程** 与 **1 个真人进程** 联机玩《星露谷物语》时，如果两个进程共用默认 `Mods/` 目录，会触发三类典型冲突：

1. **MCP 端口冲突**：两个进程都加载 `BlindWhaleFarmer` 并监听 `127.0.0.1:18080`。
2. **控制与热键互扰**：真人按 `F7`/`F8`/`F9` 或窗口焦点切换影响 Agent。
3. **外观串台**：真人和 Agent 被迫共用同一个 4× HD 外观 Mod。

## 推荐方案：用 SMAPI `--mods-path` 拆分双目录

在星露谷游戏根目录（如 `E:\SteamLibrary\steamapps\common\Stardew Valley`）下建立两个独立目录：

```text
Stardew Valley/
├── Mods_Agent/                 # Agent 进程专用
│   ├── BlindWhaleFarmer/       # EnableMcp: true, McpPort: 18080, McpCanStartAi: false
│   ├── HajimiFarmerHD/         # 本机 Agent 对应的 4× HD 外观
│   ├── ConsoleCommands/
│   └── SaveBackup/
└── Mods_Human/                 # 真人进程专用（不放 BlindWhaleFarmer！）
    ├── WhiteDragonFarmerHD/    # 可选：真人外观（或放队友外观包后按 F9 关自己、F10 看队友）
    ├── ConsoleCommands/
    └── SaveBackup/
```

## 启动方式

分别创建两个桌面快捷方式（或终端命令）启动 `StardewModdingAPI.exe`：

- **Agent 进程**：
  ```text
  "E:\SteamLibrary\steamapps\common\Stardew Valley\StardewModdingAPI.exe" --mods-path "Mods_Agent"
  ```
- **真人进程**：
  ```text
  "E:\SteamLibrary\steamapps\common\Stardew Valley\StardewModdingAPI.exe" --mods-path "Mods_Human"
  ```

## 联机注意事项

- **不要双开同一个存档文件**：由其中一端开局域网主机（Host），另一端通过「合作 → 加入局域网游戏（`127.0.0.1` 或局域网 IP）」加入。
- **失焦不暂停**：确保 Agent 进程游戏设置里关闭“窗口失焦暂停”，否则切回真人窗口时 Agent 端会卡住。
- **单机双 Agent（进阶）**：若同一台电脑要跑 2 个 Agent，再建 `Mods_Agent2/`，把其中 `BlindWhaleFarmer/config.json` 的 `McpPort` 改为 `18081` 即可。
