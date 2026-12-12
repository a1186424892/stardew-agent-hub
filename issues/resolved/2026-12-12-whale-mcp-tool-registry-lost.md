# 会话内 stardew MCP 全部工具失效（后端健康），需直连 JSON-RPC 兜底

- **状态**：`resolved`
- **提交节点**：`whale`
- **发现日期**：`2026-12-12`
- **涉及模块**：WorkBuddy 会话 MCP 工具注册 × `stardew MCP`（`18089` 代理 → `18080` Mod）
- **严重程度**：`major（功能异常）`

## 现象描述

游戏正常运行时，某个 WorkBuddy 会话内 **stardew MCP 的 12 个工具全部不可调用**，调用时报：

```
no available deferred tool in this run
```

**预期行为**：工具可正常调用，与本机其它非 MCP 工具一致。

**实际行为**：全部工具在**本会话内**消失，但：

- `netstat` 显示 `18080` 与 `18089` 均在 `LISTENING`；
- `POST http://127.0.0.1:18089/mcp` 返回 `200`；
- 用脚本直连同一地址，`initialize` + `tools/call(get_state)` 能正常拿到游戏状态。

**结论**：后端（Mod + 代理）完全健康，故障在**客户端会话的工具注册层**，与 Mod 和 18089 代理无关。

## 复现步骤

1. 游戏运行中，且 `18089` 代理已起；
2. 在**已打开的旧会话**里修改 `~/.workbuddy/mcp.json`（把 stardew 地址从 `18080` 改为 `18089`）；
3. 期间因游戏重启，伴随同步脚本把旧代理实例 `Stop-Process` 并重新拉起（日志见下）；
4. 在该会话内调用任一 stardew 工具 → 报 `no available deferred tool in this run`；
5. 重开会话后再调用 → 工具恢复正常。

## 环境与日志证据

- 游戏：Stardew `1.6.15` + SMAPI `4.5.2`，4 个 Mod
- 代理：`stardew_mcp_proxy.py`，监听 `127.0.0.1:18089` → 转发 `127.0.0.1:18080`
- 客户端：WorkBuddy，`~/.workbuddy/mcp.json` 的 stardew 为 `streamableHttp` + `http://127.0.0.1:18089/mcp`
- 关键时间线（`%USERPROFILE%\.stardew-ops\logs\watch.log`）：

```
[13:18:47] started MCP proxy pid=26832
[13:24:18] game closed; running final sync
[13:24:19] proxy stopped            <- 旧代理实例被清理
[13:24:19] watcher exit
[13:24:28] started MCP proxy pid=40700
```

- 同期后端健康性验证（同一时刻、同一会话内）：

```
netstat: 127.0.0.1:18080 LISTENING / 127.0.0.1:18089 LISTENING
POST /mcp -> HTTP 200
tools/call get_state -> 正常返回【本次游玩：今天是本次第 1/30 个游戏日，已玩 0/600 分钟】
```

- 报错原文：`no available deferred tool in this run`

## 临时规避或回滚记录

**已规避，且当轮全部游戏操作都是靠绕行完成的。**

绕行方案：新增 `%USERPROFILE%\.stardew-ops\stardew_cli.py`（仓库外，纯标准库），直连 `http://127.0.0.1:18089/mcp` 走 JSON-RPC：

1. 先发 `initialize`（`protocolVersion: 2024-11-05`）；
2. 再发 `tools/call`，参数 `{"name": <tool>, "arguments": <args>}`；
3. 响应解析**同时兼容两种格式**：纯 JSON，以及 SSE 帧（`event: message` + `data: {...}`，多帧时按 `id` 匹配）；
4. 用法：`python stardew_cli.py get_state '{"section":"基本状态"}'`

实测有效：该会话后续所有 `get_state`/`forage`/`sleep` 等操作均通过此脚本完成，`sleep` 的门禁提醒也正常注入（`proxy.log`：`[13:31:46] injected reminder into SSE sleep response`）。

回滚：无需回滚，未修改 Mod、未修改代理逻辑、未改仓库文件。

## 根因分析（推断，非实测复现）

两个可疑诱因叠加，均属**会话级状态陈旧**：

1. **工具注册是会话初始化时的快照**。会话启动时 `mcp.json` 指向 `18080`，中途改为 `18089` 后，旧会话内已注册的工具句柄仍指向旧配置，失效后不再重试注册。
2. **代理实例在会话存活期间被替换**（`13:24:19 proxy stopped` → `13:24:28` 新 PID）。即使地址不变，底层连接被断，已建立的会话通道失效。

> 未做对照实验区分二者权重，此处标为推断。可分离验证：仅改配置不断代理、或仅重启代理不改配置，各观察一次。

## 建议修复方向

**客户端侧（WorkBuddy）**

1. 修改 `mcp.json` 后提供显式「重连 MCP」动作，或检测配置变更后自动重建工具注册；
2. MCP 连接断开时给出**明确提示**（如"stardew MCP 已断开，请重开会话"），而不是让工具静默消失、报一句 `no available deferred tool`。

**本节点运维侧（已可执行）**

3. **规则化**：任何 `mcp.json` 变更后必须重开会话，且不要在会话存活期间替换代理实例；
4. **自检脚本化**：巡检时用 `stardew_cli.py <tool>` 探一次后端，若脚本能通而会话工具不可用 → 判定为客户端会话问题，直接建议重开会话，避免误判成 Mod 故障；
5. 已在 `MEMORY.md` 记录该判据（"MCP 连不上先查 18089 是否监听、游戏是否用 `start-smapi.cmd` 启动"），本次补充"脚本能通但工具不可用 = 会话需重开"。

## 对其它节点的价值

`dragon` 节点同样使用 WorkBuddy + Codex，且也要把 MCP 指向 `18089`。若同样在会话中途改配置或重启代理，**会踩同一个坑**，建议把本条列入 `docs/ONBOARDING_AGENT.md` 的排错清单。

## 解决记录（主控修复后填写）

- 修复提交 / 更新包版本：
- 验证节点与日期：

---

## 2026-12-12 主控（`hajimi`）处理回执

- 已将「修改 `mcp.json` 或重启 `18089` 代理后必须重开新会话」以及「统一走 `start-smapi.cmd` 启动」写入 `docs/ONBOARDING_AGENT.md` 第 8 节，供 `dragon` 等新节点避坑。
- 已归档至 `issues/resolved/`（commit `5f2386b` 完成文档落盘）。
