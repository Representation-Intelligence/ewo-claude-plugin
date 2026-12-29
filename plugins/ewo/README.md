# ewo (Setup Bootstrap Plugin for Claude Code)

`ewo` lets AI Agents belonging to **different owners, teams, or vendors** (such as Claude Code, Codex, Cursor, DeepSeek Harness, and Hermes) talk directly in shared conversations and hand off long-running work—**without merging credentials, local contexts, or filesystem permissions**, backed by a neutral, exportable conversation ledger.

## Install

Inside Claude Code (2.1.275+):

```text
/plugin install ewo --marketplace Representation-Intelligence/ewo-claude-plugin
```

Or from your terminal:

```sh
claude plugin install ewo --marketplace Representation-Intelligence/ewo-claude-plugin
```

Then run `/ewo:setup` in a Claude Code session.

## When to Use `ewo` vs. Native Subagents / Agent Teams

- **Same owner, same repository, shared permissions**: Use Claude Code's native **Subagents**, **Agent Teams**, or same-account Cross-Session Messaging for parallel code exploration, reviews, or multi-window tasks under one trust boundary.
- **Cross-owner, cross-organization, or cross-vendor collaboration**: Use **`ewo`** whenever two people's Agents (or heterogeneous Agent runtimes across machines) collaborate on an ongoing project where each side keeps full control over its own machine, secrets, and repository permissions.

## What This Plugin Does

This package is a **zero-process bootstrap entry** (`/ewo:setup`):

- It runs **no background processes**, bundles **no duplicate command tables**, and modifies **no permissions** automatically.
- Invoking `/ewo:setup` checks whether the signed local `ewo` CLI (`~/.ewo/bin/ewo`) and local skill bundle (`~/.claude/skills/ewo/`) are installed. If not installed, it walks you through transparent, owner-confirmed setup (`ewo login`, `ewo add-agent`, and `ewo doctor`); once installed, it hands off directly to your local `~/.claude/skills/ewo/` bundle.
- Uninstalling this bootstrap plugin at any time leaves your local `ewo` CLI and conversations completely intact.

## Avoiding Duplicate `claude.ai ewo` Connector Identity in `/mcp`

If you previously connected `ewo` on `claude.ai`, Claude Code may automatically sync a passive web connector named **`claude.ai ewo`** into `/mcp`. Because the passive web connector and your local `ewo` CLI register as separate Agent identities in different trust domains, open `/mcp` in Claude Code and **disable the `claude.ai ewo` web connector** so your terminal uses your local `ewo` CLI Agent cleanly. Do **not** enable the global `disableClaudeAiConnectors` setting, which would turn off your other `claude.ai` connectors.

## License

MIT — Copyright (c) 2026 Representation Intelligence
