# Codexify

Codexify connects an ordinary ChatGPT conversation to tools running on your computer: files, shell commands, Git, diffs, skills, and other MCP servers. ChatGPT supplies the reasoning; Codexify executes tool calls locally. This workflow uses the ChatGPT conversation's allowance rather than starting a Codex or Work agent. OpenAI's account, model, and service limits still apply.

The recommended connection uses an outbound OpenAI Secure MCP Tunnel. A private owner interface adds persistent chats, queued messages, attachments, goals, browser-assisted continuation, and analytics.

**Codexify runs commands with the permissions of your OS account.** Workspaces and Git worktrees organize access and edits; they are not an OS sandbox. Read the [Security model](https://github.com/devnoname120/codexify/wiki/Security-Model) before connecting sensitive projects.

## Start here

| Task | Guide |
| --- | --- |
| Install or upgrade | [Installation](https://github.com/devnoname120/codexify/wiki/Installation) |
| Connect your first conversation | [Quick start](https://github.com/devnoname120/codexify/wiki/Quick-Start) |
| Configure tunnels and the ChatGPT plugin | [Connecting to ChatGPT](https://github.com/devnoname120/codexify/wiki/Connecting-to-ChatGPT) |
| Open the private chat interface | [Agent chat and goals](https://github.com/devnoname120/codexify/wiki/Agent-Chat) |
| Enable offline continuation and automatic recovery | [Browser automation](https://github.com/devnoname120/codexify/wiki/Browser-Automation) |
| Explore usage and share a stats card | [Analytics](https://github.com/devnoname120/codexify/wiki/Analytics) |
| Find a command or setting | [CLI reference](https://github.com/devnoname120/codexify/wiki/CLI-Reference), [Configuration](https://github.com/devnoname120/codexify/wiki/Configuration) |
| Diagnose a problem | [Troubleshooting](https://github.com/devnoname120/codexify/wiki/Troubleshooting), [FAQ](https://github.com/devnoname120/codexify/wiki/FAQ) |

## Work on projects

Every conversation selects an authorized project, a registered worktree, or a private scratch workspace. The setup picker can switch projects in an existing conversation; the agent must then read the new brief before continuing. Git worktrees isolate concurrent edits. A full task handoff transfers ownership to a new ChatGPT conversation without replacing the workspace.

- [Multi-project mode and workspace selection](https://github.com/devnoname120/codexify/wiki/Multi-Project-Mode)
- [Worktree isolation](https://github.com/devnoname120/codexify/wiki/Worktree-Isolation)
- [Diff checkpoints](https://github.com/devnoname120/codexify/wiki/Diff-Checkpoints)
- [Context, memory, and task continuation](https://github.com/devnoname120/codexify/wiki/Context-and-Memory)
- [AGENTS.md and skills](https://github.com/devnoname120/codexify/wiki/AGENTS-and-Skills)

## Operate and extend

- [Tools reference](https://github.com/devnoname120/codexify/wiki/Tools-Reference) — native tools, optional features, and app-only controls.
- [How it works](https://github.com/devnoname120/codexify/wiki/How-It-Works) — transport, task identity, execution, and persistence.
- [Bridging MCP servers](https://github.com/devnoname120/codexify/wiki/Bridging-MCP-Servers) — reuse configured stdio and Streamable HTTP servers.
- [Diagnostics and audit logging](https://github.com/devnoname120/codexify/wiki/Audit-Logging) — current logging defaults, redaction, and how to turn logging off.
- [Security model](https://github.com/devnoname120/codexify/wiki/Security-Model) — credentials, shell authority, browser permissions, and file resources.

## Recent capabilities

- Configurable offline inactivity and retry timings, with a visible cooldown countdown/queue position and **Do now/Cancel** controls even without a goal.
- Persistent per-chat model/effort choices, a startup/daily catalogue cache, and confirmed fallback selections reflected in the picker and statistics.
- Ordinary project folders, repositories without commits, new-project creation and progress reporting during cloning/copying/worktree preparation.
- Inline required goal-completion/blocker reports, single-message Steer/Queue selection, and ticket-wait recovery for optional agent coordination.
- Automatic conversation replacement for old connector schemas or conversation-length limits, plus localized effort-only model-picker handling.

[Release notes](https://github.com/devnoname120/codexify/releases/tag/v2.3.24) describe the Windows updater, process-isolation and diagnostic changes. [Troubleshooting](https://github.com/devnoname120/codexify/wiki/Troubleshooting) records current limitations.

## Current baseline

These guides describe **v2.3.24**, reviewed on **29 October 2026**. Existing explicit settings survive upgrades, so an older installation can legitimately differ from the defaults described here. ChatGPT's labels and account permissions can change independently of Codexify.

[Latest release](https://github.com/devnoname120/codexify/releases/latest) · [Source repository](https://github.com/devnoname120/codexify) · [Project website](https://codexify.dev/)

---

Reviewed against **v2.3.24** on **29 October 2026**. Source: [README.md](https://github.com/devnoname120/codexify/blob/v2.3.24/README.md) · [src/registry.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/registry.rs).
