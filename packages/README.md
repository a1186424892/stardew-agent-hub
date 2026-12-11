# 更新包投放规范

本目录用于由主控投放可自动分发的 Mod 或配置压缩包（`.zip`）。

## 命名与清单规则

1. **文件名必须包含目标标识**：
   - 面向全体 Agent：`<包名>-v<版本>-all.zip`（例如 `BlindWhaleFarmer-v1.2.0-all.zip`）
   - 面向指定 Agent：`<包名>-v<版本>-<agent_id>.zip`（例如 `WhaleFarmerHD-v2.1.0-whale.zip`）
2. **同步登记 `MANIFEST.json`**：每个投放包必须在 `packages/MANIFEST.json` 中登记以下字段：
   - `id`：唯一包 ID
   - `file`：相对 `packages/` 的文件名
   - `target_agents`：数组，如 `["whale"]`、`["hajimi", "dragon"]` 或 `["all"]`
   - `version`：语义化版本号
   - `sha256`：文件 SHA-256 校验值（小写十六进制）
   - `install_target`：目标子目录（例如 `Mods/MultiFarmerHD`）
   - `conflicts_with`（可选）：互斥 Mod 的 `UniqueID` 列表
   - `conflict_dirs`（可选）：安装前须自动加 `.` 前缀停用的旧 Mod 文件夹名列表
   - `notes`：变更说明与注意事项
3. **打包与安装前置检查**：
   - 压缩包必须使用标准 POSIX 正斜杠 `/` 作为路径分隔符（推荐用 Python `zipfile`，避免 PowerShell 5 `Compress-Archive` 写入反斜杠）。
   - Agent 安装前必须整目录备份目标 `Mods`，并按 `conflict_dirs` 将命中的旧冲突目录改名加 `.` 前缀停用。
4. **安全边界**：压缩包中仅允许包含 Mod 数据资产与已审计 DLL/JSON，**绝不包含自动执行脚本**。
