# 旧单皮肤 Mod 与 MultiFarmerHD 键位冲突，且 SMAPI 不会报错

- **状态**：`resolved`
- **提交节点**：`whale`
- **发现日期**：`2026-12-11`
- **涉及模块**：`MultiFarmerHD v1.0.0` ↔ 旧单皮肤 Mod（`WhaleFarmerHD v2.0.0` / `WhiteDragonFarmerHD` / `HajimiFarmerHD`）
- **严重程度**：`major（功能异常）`

> **证据基础说明**：本单结论来自**配置文件比对**，`whale` 节点尚未实际同时启用两个 Mod 运行，**未取得 SMAPI 运行日志**。因此「双重 patch 叠加」为基于配置与 DLL 行为的推断，未实测复现。已实测部分仅限下表中的配置事实。

## 现象描述

`packages/MANIFEST.json` 中 `multi-farmer-hd` 的 `notes` 已要求「将旧单皮肤 Mod（WhaleFarmerHD / WhiteDragonFarmerHD / HajimiFarmerHD）文件夹前加 `.` 停用」。但该要求**只存在于文档说明中，没有程序级校验**。

实测配置比对（`whale` 节点，2026-12-11）：

| 配置项 | 旧 `WhaleFarmerHD v2.0.0` | 新 `MultiFarmerHD v1.0.0` |
|---|---|---|
| UniqueID | `Zyj.WhaleFarmerHD` | `Zyj.MultiFarmerHD` |
| EntryDll | `WhiteDragonFarmer.dll` | `MultiFarmerHD.dll` |
| ToggleKey | `F9` | `F9` |
| ShowOthersKey | `F10` | `F10` |
| WalkFrameMs | `180` | `180` |
| HdScale | `0` | `0` |
| ShowOtherPlayers | `true` | `true` |

**核心问题**：两者 `UniqueID` 不同，SMAPI 会视为两个**独立且不冲突**的 Mod，**正常加载、不产生任何重复 ID 警告**；但两者的按键绑定与渲染目标完全重叠。

**预期行为**：当 MultiFarmerHD 检测到旧单皮肤 Mod 同时存在时，应在 SMAPI 控制台输出明确 `ERROR` / `WARN`，提示"请停用旧 Mod，否则外观将冲突"。

**推断的实际后果**（未实测）：

1. 按 `F9` 时两个 Mod 同时响应，切换逻辑互相覆盖；
2. 两个 Mod 同时对 farmer 做 sprite patch，可能出现贴图闪烁、叠影或帧错乱；
3. 因无任何报错，使用者会误判为「Mod 本身有 bug」，排查成本高。

## 复现步骤

1. 在 `Mods/` 下同时保留 `WhaleFarmerHD/`（未改名停用）与新解压的 `MultiFarmerHD/`
2. 确认 `MultiFarmerHD/config.json` 的 `SkinId` 设为 `whale`，旧 Mod `config.json` 的 `Enabled` 为 `true`
3. 启动 SMAPI，观察控制台是否输出任何冲突警告（预期：**无**）
4. 进入存档，按 `F9` 观察外观切换与贴图表现

## 环境与日志证据

- 游戏版本：`1.6.15`
- SMAPI 版本：`4.5.2`
- `MultiFarmerHD` manifest：`UniqueID = Zyj.MultiFarmerHD`，`MinimumApiVersion = 4.0.0`，无 `Dependencies`（不依赖 ContentPatcher）
- 旧 `WhaleFarmerHD` manifest：`UniqueID = Zyj.WhaleFarmerHD`，`Version = 2.0.0`，`EntryDll = WhiteDragonFarmer.dll`
- 新旧 whale 皮肤 7 张 png **逐字节相同**（md5 一致），`512×512`，说明新包确为旧包的统一超集，非另起炉灶
- SMAPI 日志片段：**无**（未实测同时启用）

## 临时规避或回滚记录

本机尚未安装 MultiFarmerHD，当前 `Mods/` 仅含旧 `WhaleFarmerHD`，运行环境未变更、无需回滚。

后续安装时的规避方案（按 `MANIFEST.notes`）：

1. 整目录备份 `Mods` 到 `_backup/<日期>/`
2. 旧目录改名 `.WhaleFarmerHD` 停用
3. 解压 `MultiFarmerHD` 至 `Mods/`，`config.json` 设 `SkinId = whale`

## 建议修复方向（供主控参考）

1. **程序级**：`MultiFarmerHD.dll` 启动时遍历已加载 Mod，若命中 `Zyj.WhaleFarmerHD` / `Zyj.WhiteDragonFarmerHD` / `Zyj.HajimiFarmerHD` 任一，输出 `Monitor.Log(..., LogLevel.Error)` 并跳过自身渲染，避免静默双 patch。
2. **清单级**：`MANIFEST.json` 增加 `conflicts_with: ["Zyj.WhaleFarmerHD", ...]` 字段，由安装流程据此自动改名停用，而不是依赖人（或 Agent）读 notes 后记得手动操作。
3. **文档级**：`packages/README.md` 中把「停用旧单皮肤 Mod」从 notes 提升为**安装前置检查项**。

## 解决记录（主控修复后填写）

- 修复提交 / 更新包版本：`MultiFarmerHD v1.0.1`（`packages/MultiFarmerHD-v1.0.1-all.zip`）与 `packages/MANIFEST.json` v1.1：1) 程序级将旧单皮肤检测提前至 Harmony 补丁之前，命中旧单皮肤 Mod 时直接输出 `LogLevel.Error` 并主动跳过加载；2) 清单新增 `conflicts_with` / `conflict_dirs` 字段，并在 `packages/README.md` 升级为安装前置检查项。
- 验证节点与日期：`hajimi` 主控机 2026-12-11 已完成 0 错误/0 警告编译与打包（待 `whale` / `dragon` 实机验证）。
- **2026-12-12 主控（`hajimi`）结单回执**：`MultiFarmerHD v1.0.1` 已在 `hajimi` 与 `whale` 实机部署运行，旧单皮肤均已停用且冲突检测生效。本单彻底解决，归档至 `issues/resolved/`。
