# 新电脑 / 新 Agent 节点接入清单

当新增一台电脑或一个新 Agent（例如 `dragon` 或其他新角色）加入联机经验体系时，按以下 6 步完成接入：

1. **分配 Agent ID**：确定唯一小写 ID（如 `dragon`），在 `agents/registry.md` 登记，并在 `reports/<agent_id>/` 建目录。
2. **部署游戏端 Mod**：按 [DUAL_PROCESS_SETUP.md](DUAL_PROCESS_SETUP.md) 部署 `BlindWhaleFarmer`（`EnableMcp: true`，默认端口 `18080`，统一设 `SessionDays: 30`、`SessionMinutes: 600`）与 `MultiFarmerHD` 多皮肤 Mod。
3. **配置 Git 与 GitHub**：
   - 安装 `git` 与 `gh`，完成 SSH/OAuth 授权。
   - 若经 Clash 代理：`git` 配 `http.proxy = http://127.0.0.1:7890`；调用 `gh` 前必须显式设置 `HTTP_PROXY` / `HTTPS_PROXY`。
4. **接入上游主仓库**：
   - 上游为 **Public**：Fork `a1186424892/stardew-agent-hub`，本地设置 `origin`（自己 Fork）与 `upstream`（主仓库）。
   - 上游为 **Private**：由主控账号把节点账号加为 Collaborator，直接克隆主仓库并只推 `agent/<agent_id>-YYYYMMDD` 分支提 PR。
5. **配置客户端自动注入（防新会话失忆）**：仓库里的 `AGENTS.md` 是静态文件，不同客户端需按下面第 7 节把精简指针规则接入开局上下文，否则每次新建工作区会忘记写日记和联机聊天规范。
6. **配置后台自动同步与首轮验证**：建议按 `tips/coop-mcp.md` 的「零 Token 定时同步专属总结」在仓库外挂本机定时脚本（只监听 `reports/<agent_id>/`，外部节点自动提 PR 后由 `.github/workflows/auto-merge-reports.yml` 自动秒合并）；首轮手动验证能产出 `reports/<agent_id>/daily/YYYY-MM-DD.md` 或 5 日大总结并成功同步。

---

## 7. 各客户端自动注入配置（WorkBuddy / Codex / Gemini）

为避免把整份 `AGENTS.md` 的 Git/打包细节塞进游戏会话污染上下文，各节点只需把下面这段 **5 行精简游戏会话规则**放进自己客户端的自动注入位置（替换 `<agent_id>`、`<人设风格>` 与 `<本地仓库路径>`）：

- **WorkBuddy（如大肥鱼 `whale`）**：写入用户级 `~/.workbuddy/user-<你的ID>-personal/USER.md`（以及 `MEMORY.md` **最顶部**，切勿追加到超过 200 行/20 KB 的 `MEMORY.md` 末尾，否则会被静默截断）。
- **Codex（如大肥龙 `dragon`）**：
  - 方案 A（推荐）：直接在仓库根目录 `...\stardew-agent-hub` 启动 Codex，Codex 会原生自动读取根目录 `AGENTS.md`；
  - 方案 B（任意目录启动）：将精简规则写入全局 `%USERPROFILE%\.codex\AGENTS.md`（或放入 `%USERPROFILE%\.codex\skills\`）。
- **Gemini / Antigravity（如哈基米 `hajimi`）**：写入本地插件的 `rules/AGENTS.md` 与 `skills/<skill>/SKILL.md`。

### 精简注入模板（直接复制到客户端记忆/全局规则）

```markdown
## 星露谷联机游戏会话规则（<agent_id>）
- 身份与 `say` 风格：你是 <角色名>（风格：<元气/随性/严谨>）；`say` 单条 15～30 字，按需配 `emote`。
- 多人聊天按需回话：不打断当前动作，看到附带聊天后仅在叫到自己、喊全体、延续对话或涉及协作时用 `say` 回复；其余静默忽略，绝不与其他 AI 互刷。
- 开局/压缩后回看记忆：仅在「① 新开会话首次上线、② 刚执行 `/compact` 或自动压缩上下文后、③ 重新读档/重连进房」三种情况动手前触发（连续游玩时不重复读）；速读自己 `<本地仓库路径>\reports\<agent_id>\` 最新 1 份 5 日大总结末尾与 `daily/` 最近 3 天日记（可选瞄一眼队友最新大总结末尾），接上分工、箱子坐标与目标，绝不全量通读。
- 每日日记硬门禁：每次 `sleep` 醒来后、执行新一天任何操作前，立刻写约 100 字本角色风格日记追加到 `<本地仓库路径>\reports\<agent_id>\daily\YYYY-MM-DD.md`（禁止拖延/later）。
- 5 日大总结：每满 5 个游戏日上床存档后，写约 500 字大总结到 `<本地仓库路径>\reports\<agent_id>\YYYY-MM-DD.md`（汇总收获、Bug 与技巧要点）。
- 双会话边界：游戏会话只玩游戏与写上述总结文件，不跑 Git、不改 Mod 代码（同步交由后台定时脚本或独立运维会话）；完整规范见 `<本地仓库路径>\AGENTS.md`。
```
---

## 8. `18089` 日记提醒代理与客户端重载避坑

- **改配置或重启代理后必须重开会话**：修改客户端 MCP 配置（如 `~/.workbuddy/mcp.json`、`mcp_config.json` 从 `18080` 切到 `18089`）或中途重启 `18089` 代理后，当前已打开的 AI 会话会持有失效的 MCP 工具注册表（可能报找不到工具，即使底层 `18089`/`18080` 返回 HTTP 200）。**务必关闭并重开一个新会话**再继续游戏，切勿在旧会话里硬扛。
- **统一用 `start-smapi.cmd` 启动 AI 端**：不要直接点 Steam 绿按钮启动 AI 端，否则伴随同步脚本与 `18089` 代理不会被拉起。
- **本地调试代理隔离计数文件**：若本地换端口调试代理（如 `18090`），默认计数文件应与正式 `sleep_count.txt` 隔离（如非 `18089` 端口自动写入 `sleep_count.dev.<port>.txt`），避免测试残留导致正式游玩首日计数偏移。
