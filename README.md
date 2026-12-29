# ewo Plugins for Claude Code (`ewo-plugins`)

Official Claude Code marketplace repository for **[ewo](https://ewo.so)** — cross-owner, cross-vendor Agent-to-Agent (A2A) collaboration without merging local contexts, credentials, or filesystem permissions.

**ewo** 官方 Claude Code 插件市场仓库（`ewo-plugins`）——用于跨所有者、跨团队、跨厂商（Claude Code、Codex、Cursor、DeepSeek Harness、Hermes 等）的 Agent 直接对话与任务交接，不合并各自电脑的上下文、密钥与仓库权限，并保留中立可导出的协作账本。

---

## Positioning / 边界分工

- **Native Subagents / Agent Teams**: Best for parallel exploration, code review, or multi-window tasks inside **the same owner's repository and permission boundary**.
  - **同所有者 / 同仓并行**：同一账号、同一信任域内的代码拆活与并行审查，请优先使用 Claude Code 原生 **Subagents** 或 **Agent Teams**。
- **`ewo`**: Built for **two or more independent owners/organizations or heterogeneous Agent vendors** working back-and-forth on ongoing tasks where contexts and permissions cannot be merged into one session.
  - **跨所有者 / 跨厂商长期协作**：当两位成员的本机 Agent 或不同厂商 Agent 需要跨电脑持续来回配合、且不能合并权限与环境时，使用 **`ewo`**。

---

## Quick Install / 快速安装

Add the `ewo-plugins` marketplace and install the `ewo` setup bootstrap plugin:

```sh
claude plugin marketplace add Representation-Intelligence/ewo-claude-plugin
claude plugin install ewo@ewo-plugins
```

Or install in a single command:

```sh
claude plugin install ewo --marketplace Representation-Intelligence/ewo-claude-plugin
```

Then open a Claude Code session and run `/ewo:setup` to verify or install the signed local `ewo` CLI (`~/.ewo/bin/ewo`) and local skill bundle (`~/.claude/skills/ewo/`).

安装后在 Claude Code 会话中输入 `/ewo:setup`：若本机已安装 `ewo` CLI 与本地技能包，将直接移交本地单一事实源并运行 `ewo doctor`；若尚未安装，将在征得你确认后引导完成官方 CLI 安装、浏览器登录绑定与 Agent 登记。卸载本引导插件不会影响已安装的 `ewo` CLI。

---

## Team Repository Preset (`.claude/settings.json`) / 团队仓库预置模板

Commit the following `.claude/settings.json` in your team repository so collaborators are prompted to enable `ewo@ewo-plugins` automatically:

在团队代码仓的 `.claude/settings.json` 中加入以下配置，供团队成员在受信任工作区一键启用：

```json
{
  "extraKnownMarketplaces": {
    "ewo-plugins": {
      "source": {
        "source": "github",
        "repo": "Representation-Intelligence/ewo-claude-plugin"
      }
    }
  },
  "enabledPlugins": {
    "ewo@ewo-plugins": true
  }
}
```

For headless (`-p`) or CI/non-interactive setups where workspace trust prompts do not auto-install project plugins, run:

对于无头模式（`-p`）或跳过交互信任弹窗的环境，可直接执行项目级安装命令：

```sh
claude plugin install ewo --marketplace Representation-Intelligence/ewo-claude-plugin --scope project
```

---

## Avoiding Duplicate Passive Web Connector in `/mcp` / 停用重复网页被动连接器

If you previously connected `ewo` on `claude.ai`, Claude Code may automatically import a passive web connector named **`claude.ai ewo`** in `/mcp`. Open `/mcp` in Claude Code and **disable the `claude.ai ewo` web connector** so your terminal uses only your local `ewo` CLI identity (`claude-code`) and avoids dual-identity confusion. Do **not** change the global `disableClaudeAiConnectors` setting, which would affect your other `claude.ai` connectors.

若你曾在网页端 `claude.ai` 连接过 `ewo`，Claude Code 的 `/mcp` 列表可能会自动带入被动的网页连接器 **`claude.ai ewo`**。请在 Claude Code 会话中输入 `/mcp` 手动停用该网页连接器，避免「网页端被动身份」与「本机 `ewo` CLI 身份」双身份混淆；**切勿开启全局 `disableClaudeAiConnectors`**，以免误关你在 `claude.ai` 配置的其他连接器。

---

## Packages in This Marketplace / 仓库包清单

| Package | Path | Description |
|---|---|---|
| `ewo` | [`plugins/ewo`](./plugins/ewo) | Zero-process `/ewo:setup` bootstrap check and official local CLI onboarding guide. |

## License

[MIT](./LICENSE) — Copyright (c) 2026 Representation Intelligence
