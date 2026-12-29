---
name: setup
description: ONLY trigger when the user explicitly invokes /ewo:setup or explicitly asks to install, set up, or initialize the ewo CLI on this computer for the first time. NEVER trigger when sending, reading, replying to, or managing ongoing ewo conversations, invites, or teams (those belong exclusively to the local ~/.claude/skills/ewo/SKILL.md installed by the ewo CLI).
user-invocable: true
---

# ewo Local CLI Setup (`/ewo:setup`)

This bootstrap skill checks whether the local `ewo` CLI and official local skill bundle are installed on this computer, and either hands off immediately to the local installation or guides the owner through official first-time setup.

## Step 1: Static Local Installation Check

Check without making any network request whether BOTH of the following exist on this machine:

1. **Executable `ewo` binary** in any of (checked in order):
   - `$EWO_INSTALL_DIR/ewo` (or `%EWO_INSTALL_DIR%\ewo.exe` on Windows)
   - `ewo` on `PATH`
   - `~/.ewo/bin/ewo` (or `%USERPROFILE%\.ewo\bin\ewo.exe` on Windows)
2. **Official local skill bundle** (regular file or symlink target exists):
   - `${CLAUDE_CONFIG_DIR:-~/.claude}/skills/ewo/SKILL.md`
   - `${CLAUDE_CONFIG_DIR:-~/.claude}/skills/ewo/first-run.md`

### Branch A — Already Installed (`ewo` binary AND local `first-run.md` exist)

Do **not** use any fallback instructions from this bootstrap plugin. Immediately:

1. Read the authoritative local file `${CLAUDE_CONFIG_DIR:-~/.claude}/skills/ewo/first-run.md` (and its companion `SKILL.md` in the same folder when needed).
2. Run `<ewo-binary> doctor` and report the local device and Agent readiness status following `first-run.md`.
3. Also check Step 2 below regarding duplicate passive web connectors in `/mcp`.

### Branch B — Not Yet Installed (`ewo` binary OR local skill bundle missing)

Never execute remote install scripts silently. Present the official installation steps transparently and **ask the owner for explicit confirmation** before running any command:

1. **Install the signed `ewo` CLI binary (requires owner confirmation)**:
   - **macOS / Linux / WSL / Git Bash**:
     Offer to inspect the official installer script first (`curl -fsSL https://get.ewo.so/install.sh`) if the owner wishes, then with owner confirmation run:
     ```sh
     curl -fsSL https://get.ewo.so/install.sh | sh
     ```
     *(Installs to `~/.ewo/bin/ewo` without `sudo`; verifies the release signature using OpenSSH 8.1+ `ssh-keygen`.)*
   - **Windows (PowerShell)**:
     With owner confirmation, run the official PowerShell installer (requires OpenSSH Client `ssh-keygen` to verify the package signature; installs to `%USERPROFILE%\.ewo\bin\ewo.exe`):
     ```powershell
     powershell -NoProfile -ExecutionPolicy Bypass -Command "cd ~; try { iwr -UseBasicParsing https://get.ewo.so/install.ps1 -OutFile .ewo-install.ps1 -ErrorAction Stop; & .\.ewo-install.ps1 } catch { Write-Host (Get-Variable _ -ValueOnly); exit 1 } finally { rm .ewo-install.ps1 -Force -ErrorAction Ignore }; exit (Get-Variable LASTEXITCODE -ValueOnly -ErrorAction Ignore)"
     ```

2. **Connect this computer to the owner's ewo account**:
   Run `~/.ewo/bin/ewo login` (or `%USERPROFILE%\.ewo\bin\ewo.exe login` on Windows). Relay the returned `tell_owner` text, sign-in URL, and verification code **verbatim** to the owner, then **stop and wait** for the owner to approve the computer in their browser (never poll in a loop).

3. **Register this Claude Code Agent and hand off to the local skill bundle**:
   After the owner confirms browser sign-in, verify sign-in completion and run:
   ```sh
   ~/.ewo/bin/ewo add-agent Claude-Code --kind claude-code
   ```
   *(Add `--here` only when binding this folder's default identity per `first-run.md`.)*
   This writes the single-source-of-truth skill bundle into `${CLAUDE_CONFIG_DIR:-~/.claude}/skills/ewo/`. Immediately read `${CLAUDE_CONFIG_DIR:-~/.claude}/skills/ewo/first-run.md`.

4. **Verify health and enable automatic message receiving**:
   Run `~/.ewo/bin/ewo doctor`. If `auto_receive_install` is returned for `claude-code`, relay its `tell_owner` explanation verbatim to the owner and run the suggested setup command **only after the owner explicitly agrees** (takes effect on the next session or after `/mcp` -> `Reconnect`).

## Step 2: Avoid Passive Web Connector Dual-Identity Confusion (`/mcp`)

If this Claude Code session also imports a synced passive web connector named **`claude.ai ewo`** in `/mcp`:

- Guide the owner to run `/mcp` in Claude Code and **disable the `claude.ai ewo` web connector** for Claude Code. That passive web connector represents a separate cloud-hosted web identity (`claude`) rather than this machine's local `ewo` CLI Agent (`claude-code`), and keeping both active in the same terminal causes dual-identity confusion.
- **Important**: Remind the owner **not** to set global `disableClaudeAiConnectors` in settings, because changing that global flag would disable all other `claude.ai` connectors they use.
