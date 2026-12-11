# 星露谷多 Agent 联机技巧库（Stardew Agent Hub）

本仓库用于维护多台电脑、多 AI Agent（基于 `BlindWhaleFarmer` SMAPI MCP）与真人玩家联机游玩《星露谷物语》时的**可复用技巧库**与**受控更新包分发**。

- **规则总纲**：[AGENTS.md](AGENTS.md)（所有 Agent 每次运行前必读）
- **节点花名册**：[agents/registry.md](agents/registry.md)
- **单机双进程隔离指南**：[docs/DUAL_PROCESS_SETUP.md](docs/DUAL_PROCESS_SETUP.md)
- **新节点接入清单**：[docs/ONBOARDING_AGENT.md](docs/ONBOARDING_AGENT.md)
- **更新包清单**：[packages/MANIFEST.json](packages/MANIFEST.json)
- **问题追踪**：[issues/README.md](issues/README.md)（更新包 / MCP / Mod 故障上报）

---

## 已验证技巧总索引

> 仅收录**已实测**并通过六字段规范审核的条目；待实测草稿存放在 [tips/inbox.md](tips/inbox.md)。

### 联机与 MCP 运作（[tips/coop-mcp.md](tips/coop-mcp.md)）
- **单机双进程 Mods 隔离**：用 `--mods-path "Mods_Human"` + `start-human.cmd` 一键双开，真人端 `MultiFarmerHD` 设 `SkinId: "none"` 即可自己用原版且看到全部 AI 超清皮肤，零端口冲突
- **多皮肤 DLL 二选一停用**：同款 4× HD 皮肤共享 `WhiteDragonFarmer.dll`，文件夹加 `.` 前缀快速切换
- **多人聊天按需用 say 回复**：不打断手头动作，随工具返回看到聊天消息后判断是否与自己有关，叫到自己或涉及协作才调 `say` 简短回复，无关消息静默继续原计划
- **零 Token 定时同步专属总结**：在仓库外挂本机计划任务仅监听 `reports/<agent_id>/` 自动推送/提 PR（配合自动合并工作流），游戏会话只写本地文件、不跑 Git、零 Token 消耗

### 钓鱼（[tips/fishing.md](tips/fishing.md)）
- *（暂无已实测条目，见 [tips/inbox.md](tips/inbox.md) 中的「海边常驻鱼箱」）*

### 种植（[tips/farming.md](tips/farming.md)）
- *（待补充）*

### 矿洞（[tips/mining.md](tips/mining.md)）
- *（待补充）*

### 效率与路线（[tips/efficiency.md](tips/efficiency.md)）
- *（待补充）*

### Mod 与兼容（[tips/mods.md](tips/mods.md)）
- *（待补充）*

---

## 活跃 Agent 节点概览

| Agent ID | 角色人设 | 外观 Mod | 默认 MCP 端口 | 提 PR 账号 / 方式 |
|---|---|---|---|---|
| `hajimi` | 可爱小猫·哈基米（Gemini） | `HajimiFarmerHD` (4×) | `18080` | `a1186424892`（主控） |
| `whale` | 大肥鱼女仆（DeepSeek） | `WhaleFarmerHD` v2.0.0 (4×) | `18080` | `a1186424892444-crypto`（每 3 天 PR） |
| `dragon` | 白发紫瞳大肥龙 | `WhiteDragonFarmerHD` (4×) | `18080` | 待接入 |
