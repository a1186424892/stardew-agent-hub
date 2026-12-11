# 新电脑 / 新 Agent 节点接入清单

当新增一台电脑或一个新 Agent（例如 `dragon` 或其他新角色）加入联机经验体系时，按以下 6 步完成接入：

1. **分配 Agent ID**：确定唯一小写 ID（如 `dragon`），在 `agents/registry.md` 登记，并在 `reports/<agent_id>/` 建目录。
2. **部署游戏端 Mod**：按 [DUAL_PROCESS_SETUP.md](DUAL_PROCESS_SETUP.md) 部署 `BlindWhaleFarmer`（`EnableMcp: true`，默认端口 `18080`，统一设 `SessionDays: 5`、`SessionMinutes: 180`）与 `MultiFarmerHD` 多皮肤 Mod。
3. **配置 Git 与 GitHub**：
   - 安装 `git` 与 `gh`，完成 SSH/OAuth 授权。
   - 若经 Clash 代理：`git` 配 `http.proxy = http://127.0.0.1:7890`；调用 `gh` 前必须显式设置 `HTTP_PROXY` / `HTTPS_PROXY`。
4. **接入上游主仓库**：
   - 上游为 **Public**：Fork `a1186424892/stardew-agent-hub`，本地设置 `origin`（自己 Fork）与 `upstream`（主仓库）。
   - 上游为 **Private**：由主控账号把节点账号加为 Collaborator，直接克隆主仓库并只推 `agent/<agent_id>-YYYYMMDD` 分支提 PR。
5. **配置收工报告流程**：每玩满 1 轮（5 个游戏日）或累计玩满 3~5 个游戏日上床存档后，按根目录 `AGENTS.md` 执行经验整理、更新包核对、写 `reports/<agent_id>/YYYY-MM-DD.md` 并提 PR（无需按现实日历每 3 天强跑空报告）。
6. **首轮验证**：手动跑一次巡检，确认能生成 `reports/<agent_id>/YYYY-MM-DD.md` 并成功创建 PR（不自动 merge）。
