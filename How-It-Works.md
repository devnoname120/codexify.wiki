# How it works

ChatGPT chooses tool calls. Codexify receives them through MCP, resolves the selected task/workspace, and runs the implementation locally. The optional browser companion provides a separate UI path for offline sends and verified approvals.

## Components

```mermaid
flowchart LR
    Chat["ChatGPT conversation"] <-->|MCP| Tunnel["OpenAI Secure MCP Tunnel"]
    Tunnel <-->|Outbound HTTPS| Client["Managed tunnel client"]
    Client <-->|Authenticated loopback /mcp| Server["Codexify service"]
    Server --> Tools["Native tools and MCP bridge"]
    Tools --> Workspace["Selected project / worktree / scratch"]
    Server --> State["Private task state"]
    Owner["Private owner chat"] <-->|Loopback token API| Server
    Server <-->|Owned browser action queue| Companion["Isolated browser companion"]
    Companion --> Chat
```

Without a native tunnel, an authenticated external proxy can reach the HTTP MCP listener. Owner chat remains a separate loopback service. Workspace selection is not a transport mode: it is available with either connection style.

## Startup and configuration

The server selects and validates configuration, applies CLI overrides, migrates old schemas with backup when appropriate, discovers optional MCP upstreams, and prepares its listeners/state. A native tunnel uses the pinned checksum-verified official runtime and is ready only after readiness and control-plane checks succeed.

Configured MCP/plugin discovery and companion readiness can take time after the server process appears. Update/restart UI tracks those stages; a running service supervisor alone is not proof that all tools are ready.

Normal startup can clean eligible old managed worktrees. Dirty or referenced worktrees are preserved. Optional upstream failures are reported rather than silently advertised as ready.

## Conversation, task, and workspace

Stable ChatGPT conversation metadata identifies the physical caller. Codexify hashes identity for persisted lookup and resolves the stable task owner, authorization grant, and selected workspace. Generic MCP clients fall back to transport-scoped identity for features needing a caller.

An unselected conversation receives a project/scratch picker and selection guidance. `list_projects` does not bind automatically. `set_project_root` selects a valid root; an explicit UI switch retains previous records and requires a fresh brief. Full `continue_task` handoff changes physical ownership while preserving the logical task.

## A tool request

1. Validate the MCP request, conversation authorization, and current owner.
2. Resolve workspace/selection state and require the new brief after a switch.
3. Validate the tool's input and applicable path, resource, worker, and concurrency limits.
4. Capture a required diff baseline before mutation.
5. Run the native tool or resolved upstream call with cancellation and output limits.
6. Add relevant chat messages/notices, structured results, or app-only presentation metadata.
7. Record configured diagnostics/audit events and return the result.

`exec_command` is unrestricted shell execution; its starting directory is not a sandbox. Filesystem workers and checkpoint helpers have separate resource/time budgets. See [Tools reference](https://github.com/devnoname120/codexify/wiki/Tools-Reference) and [Security model](https://github.com/devnoname120/codexify/wiki/Security-Model).

## Chat delivery and automation

Online messages use `CHAT.md`, chat tools, and native tool-result delivery. Queue mode keeps future requests private until eligible release. New input submitted after a goal is already blocked can wake that offline task, while requests queued before the block remain private. `chat_await` means user input is needed; `turn_completed` means the current request is finished unless a goal still requires work.

Offline eligibility can queue a browser action for a verified pairing. The shared companion navigates only as needed, verifies account/model/connector, handles a current approval before considering continuation, and proves semantic submission acceptance. Stop and confirmation each have up to 20 seconds to settle; Send has a five-second ownership hold. It releases the queue after submission rather than observing the whole response forever.

An existing global browser cooldown is a queued wait, not a failed attempt or an extra backoff. Its countdown/queue-position controls are separate from the configured failure retry schedules and offline inactivity timeout.

Error retry state is persisted. A deliberate user pause/dismiss or global retry disable is honored. Fresh native activity can retire stale goal-only continuation failures. Accepted/uncertain user messages are not treated as unsent and automatically repeated.

## Connector schema state

The server, connector, and current conversation can carry different schema versions. Native tunnel routes track the version actually served by `tools/list` per tunnel, including anonymous discovery; external routes use identifiable caller scope. Widget polling and opening settings do not count as refresh.

A connector refresh updates host discovery. Pairing records the physical conversation's connector schema; mismatched schemas and conversation-length limits cause automatic replacement/re-pairing before normal sends, retries, queued delivery or renewal. The logical task/workspace/goal and pending messages remain, and normal submission waits for current-schema pairing. Manual full-task continuation remains available. Schema-affecting edits queue a debounced refresh, with restart-required changes waiting for restart first.

## Persistent and transient state

Project notes/plans, task chat/journal, bindings, automation/goal/retry records, attachments/thumbnails, analytics, and capability records persist in private metadata. Native exported snapshots can survive restart when materialization is enabled. Resident command processes are in memory; full live task handoff can preserve their ownership, but a server restart cannot preserve a process session as a resident in-memory handle.

See [Context and memory](https://github.com/devnoname120/codexify/wiki/Context-and-Memory), [Browser automation](https://github.com/devnoname120/codexify/wiki/Browser-Automation), and [Audit logging](https://github.com/devnoname120/codexify/wiki/Audit-Logging).

---

Reviewed against **v2.3.24** on **29 October 2026**. Source: [src/server.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/server.rs) · [src/agent_automation/supervisor.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/agent_automation/supervisor.rs).
