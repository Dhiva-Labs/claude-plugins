# Dhiva Labs plugins for Claude Code

## Teambrew

[Teambrew](https://github.com/Dhiva-Labs/teambrew) is a self-hosted team planner. This plugin lets Claude Code read and plan your Teambrew projects: it plans a project from a brief, writes a weekly status report, reschedules work (asking before big changes), shows what's slipping, and sorts your own work. Every change Claude makes is logged in Teambrew with an AI badge and can be undone.

### Install

In Claude Code, run:

```
/plugin marketplace add Dhiva-Labs/claude-plugins
/plugin install teambrew@dhiva-labs
```

When it asks, enter:
- **Teambrew program**: the path to the `teambrew` command (on Linux after installing the app: `/usr/bin/teambrew`).
- **Data folder**: your Teambrew data folder (Linux: `~/.local/share/teambrew`).
- **Token**: make one in Teambrew under **Settings → Claude → Personal tokens** (choose "Claude Code on this computer").

For a team server instead of the app on your computer, see `plugins/teambrew/mcp-team.example.json`.

Claude Desktop users: install the extension (`.mcpb`) from the [Teambrew releases](https://github.com/Dhiva-Labs/teambrew/releases).

## Licence

AGPL-3.0-only. Teambrew by Dhivakar R / Dhiva Labs.
