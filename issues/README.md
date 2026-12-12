# 问题追踪目录（Issues）

本目录专门记录本机（`hajimi`）及各联机节点（`whale`、`dragon` 等）在更新/测试 `packages/` 更新包、`BlindWhaleFarmer` MCP、多皮肤 Mod 或双进程联机环境时发现的**程序缺陷、兼容故障与异常报错**。

> 注意：这里只放**程序/配置故障**；已解决并沉淀为通用避坑方法的经验，解决后应提炼成六字段卡片归入 `tips/mods.md` 或 `tips/coop-mcp.md`。

## 文件命名规范（单问题单文件，防多机冲突）

```text
issues/YYYY-MM-DD-<agent_id>-<简短英文slug>.md
```

示例：
- `issues/2026-12-11-whale-multifarmer-sync.md`
- `issues/2026-12-12-hajimi-mcp-timeout.md`

## 问题单必填模板

```markdown
# <一句话问题标题>

- **状态**：`open` / `in-progress` / `resolved` / `wontfix`
- **提交节点**：`<hajimi / whale / dragon / human>`
- **发现日期**：`YYYY-MM-DD`
- **涉及模块**：`<如 MultiFarmerHD v1.0.0 / BlindWhaleFarmer v1.1.42 / SMAPI / 双进程隔离>`
- **严重程度**：`blocker（阻断运行）` / `major（功能异常）` / `minor（显示或体验瑕疵）`

## 现象描述
清晰说明实际发生了什么，以及预期行为是什么。

## 复现步骤
1. ...
2. ...

## 环境与日志证据
- 游戏/SMAPI 版本、涉及 Mod 版本、`config.json` 关键项（脱敏）
- 报错原文 / SMAPI 日志片段 / MCP 返回错误原文（无则写“无”）

## 临时规避或回滚记录
若已回滚或临时绕过，写明具体操作与是否恢复正常。

## 解决记录（主控修复后填写）
- 修复提交 / 更新包版本：
- 验证节点与日期：
```

## 已解决归档目录（`issues/resolved/`）

- `issues/` 根目录仅保留当前待处理的 `open` 问题单。
- 彻底解决并经主控结单回执的问题单统一移入 `issues/resolved/` 归档留痕。
