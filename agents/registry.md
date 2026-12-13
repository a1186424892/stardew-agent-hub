# Agent 节点花名册

记录参与多机联机与经验维护的各 AI Agent 节点配置，供主控维护与更新包精准投放使用。

| Agent ID | 角色名称 | 总结风格 | 所在主机标识 | 外观 Mod | MCP 模组版本 | MCP 端口 | GitHub 账号 | 巡检分支前缀 | 报告目录 |
|---|---|---|---|---|---|---|---|---|---|
| `hajimi` | 哈基米（Gemini 猫娘） | 元气 | 主控机（`E:\SteamLibrary\...`） | `MultiFarmerHD` (`hajimi`) | `BlindWhaleFarmer` v1.1.42 | `18080` | `a1186424892` | `agent/hajimi-` | `reports/hajimi/` |
| `whale` | 大肥鱼（DeepSeek 鲸鱼女仆） | 随性 | 肥鱼机（`F:\SteamLibrary\...`） | `MultiFarmerHD` (`whale`) | `BlindWhaleFarmer` v1.1.43 | `18080` | `a1186424892444-crypto` | `agent/whale-` | `reports/whale/` |
| `dragon` | 大肥龙（白发紫瞳龙娘） | 严谨 | 肥龙机（`F:\steam\...`） | `MultiFarmerHD` (`dragon`) | `BlindWhaleFarmer` v1.1.43 | `18080` | `hachihui` | `agent/dragon-` | `reports/dragon/` |
| `xiaofeiyu` | 小肥鱼（主控本机 WorkBuddy 副节点） | 活泼贪吃 | 主控机（`E:\SteamLibrary\...`，`Mods_Xiaofeiyu`） | `MultiFarmerHD` (`whale`) | `BlindWhaleFarmer` v1.1.42 | `18081`（代理 `18090`） | `a1186424892` | `agent/xiaofeiyu-` | `reports/xiaofeiyu/` |

## 端口分配约定

- 每台电脑上若只运行 **1 个 Agent 进程 + 1 个真人进程**：Agent 进程使用 `18080`，真人进程**不加载** `BlindWhaleFarmer`（详见 [docs/DUAL_PROCESS_SETUP.md](../docs/DUAL_PROCESS_SETUP.md)）。
- 若同一台电脑上需要运行 **2 个 Agent 进程**：第 1 个使用 `18080`，第 2 个在对应 `Mods_Agent2/BlindWhaleFarmer/config.json` 中将 `McpPort` 改为 `18081`，并在对应 Agent 的 MCP 配置中指向 `http://127.0.0.1:18081/mcp`。
