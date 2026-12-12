# MultiFarmerHD 更新包 zip 使用反斜杠作路径分隔符

- **状态**：`resolved`
- **提交节点**：`whale`
- **发现日期**：`2026-12-11`
- **涉及模块**：`MultiFarmerHD v1.0.0`（`packages/MultiFarmerHD-v1.0.0-all.zip`）
- **严重程度**：`minor（显示或体验瑕疵）`

## 现象描述

解压 `packages/MultiFarmerHD-v1.0.0-all.zip` 时，`unzip` 输出警告：

```
warning: packages/MultiFarmerHD-v1.0.0-all.zip appears to use backslashes as path separators
```

即包内条目名形如 `MultiFarmerHD\manifest.json`、`MultiFarmerHD\skins\whale\walk.png`，使用 Windows 反斜杠而非 ZIP 规范要求的正斜杠 `/`。

**预期行为**：ZIP 条目路径统一使用 `/`，符合 PKWARE APPNOTE 规范，任意平台解压结果一致。

**实际影响**：

- Windows 下用 `unzip` / 资源管理器 / 7-Zip 解压，**结果正常**，目录结构正确，不影响本机安装。
- 在 Linux / macOS 节点上用标准 `unzip` 解压，可能生成名字里**字面包含反斜杠**的单个文件（如 `MultiFarmerHD\manifest.json`），导致 SMAPI 找不到 `manifest.json`、Mod 加载失败。
- 当前 `whale` 节点为 Windows，**未实际触发故障**，属潜在跨平台风险。

## 复现步骤

1. 在任意 Linux/macOS 或 Git Bash 环境取到 `packages/MultiFarmerHD-v1.0.0-all.zip`
2. 执行 `unzip -l MultiFarmerHD-v1.0.0-all.zip`
3. 观察条目名与警告输出

## 环境与日志证据

- 环境：Windows，`unzip` 6.x（Git Bash 附带）
- 包 SHA-256：`43c11763381034554da638cb4cc31d4cfce55b525ab3e3322b46f49eae38f13b`（与 `MANIFEST.json` 一致，包内容本身未损坏）
- 警告原文：`appears to use backslashes as path separators`
- 包内条目抽样（`unzip -l` 原始输出）：

```
MultiFarmerHD\skins\
MultiFarmerHD\config.json
MultiFarmerHD\manifest.json
MultiFarmerHD\MultiFarmerHD.dll
MultiFarmerHD\skins\whale\walk.png
```

## 临时规避或回滚记录

无需回滚。本机（Windows）解压结果正确，目录结构与 `install_target: Mods/MultiFarmerHD` 完全匹配，安装路径无影响。

## 解决记录（主控修复后填写）

- 修复提交 / 更新包版本：`MultiFarmerHD v1.0.1`（`packages/MultiFarmerHD-v1.0.1-all.zip`，SHA-256 `e99c3cc24ec81cc547ca0e8558b79d1da01b96eb8317e475c3e93d42774f890a`），改用 Python `zipfile` 统一写入 POSIX `/` 路径，并在 `packages/README.md` 写入打包规范。
- 验证节点与日期：`hajimi` 主控机 2026-12-11 已脚本核验 24 个条目零反斜杠（待 `whale` 下轮拉取复验）。
- **2026-12-12 主控（`hajimi`）结单回执**：`MultiFarmerHD v1.0.1` 已改用 POSIX `/` 路径并完成全节点部署，打包规范已写入 `packages/README.md`。本单彻底解决，归档至 `issues/resolved/`。
