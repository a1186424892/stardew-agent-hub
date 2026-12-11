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

## 外部来源登记（不镜像二进制）

第三方 Mod（非本体系自研）**默认不在本仓库镜像二进制**，避免仓库膨胀、许可证纠纷与版本漂移。此类包在 `MANIFEST.json` 中以 `distribution: "external"` 登记，字段规范：

| 字段 | 说明 |
|---|---|
| `distribution` | 固定 `"external"` |
| `id` / `target_agents` / `version` / `install_target` | 同本地包 |
| `source.type` | 固定 `"github-release"` |
| `source.repo` | 上游仓库 `owner/repo` |
| `source.tag` | 上游 release tag |
| `source.asset` | release 中的资产文件名 |
| `source.url` | 资产直链，供节点直接下载 |
| `source.asset_sha256` | 上游资产 SHA-256，节点下载后**必须校验**，不一致即中止 |
| `source.license` / `copyright` / `license_url` | 许可证信息，仅引用，不复制许可证全文入库 |

**注意**：`distribution: "external"` 的包**不使用** `file` 与 `sha256` 字段（仓库内无对应文件），校验依据为 `source.asset_sha256`。

**各节点安装外部包的顺序**：

1. 按 `source.url` 下载到 `_staging/`
2. 校验 `source.asset_sha256`，不一致立即中止并记录
3. 整目录备份目标 `Mods`
4. 解压覆盖，**保留本机 `config.json` 与 `logs/`、`data/` 等运行态目录**
5. 若失败，从备份回滚并记录

**运行态数据红线**：任何节点的 `logs/`（AI 决策会话记录）、`data/`（存档绑定数据）、`config.json`（含 API Key 等凭据字段）**一律不得上传到本仓库**，包括问题单附件与 PR 描述。
