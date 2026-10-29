# Tools reference

This reference is reviewed against the **v2.3.24 native registry and input schemas**. The default configuration has **47 model-visible native tools** and **15 private app-only helpers**, before bridged servers. Experimental agent tickets add `ticket_wait`; egress adds `export_host_file`; switches, authorization, widgets, and upstream exposure affect the live surface. There is no separate current single-project/multi-project tool count.

The argument column lists required fields first, followed by optional fields in parentheses. Consult the live input schema for types and validation. All names are case-sensitive; model-facing dotted Codex names use underscores in MCP.

## Workspace, setup, and task context

| Tool | Arguments | Purpose |
| --- | --- | --- |
| `setup` | `ref` when gated; optional `connectorVersion` | Authorize with ref when the conversation gate is configured; otherwise provide setup/status UI. |
| `list_projects` | None (`limit`, `query`) | Find candidate projects without binding or reading their contents. |
| `set_project_root` | None (`createWorktree`, `path`, `resumePath`, `withoutProject`) | Choose path, explicit scratch, or a validated workspace-only resume; an explicit UI switch is needed to replace a current selection. |
| `continue_task` | `continuationToken` | Claim the generated full-task continuation token before ordinary selection. |
| `get_agent_brief` | None | Load environment, workspace rules, state, and skills; required after a switch. |
| `get_environment` | None | Inspect the effective environment and command authority. |
| `get_project_doc` | None | Read workspace-scoped AGENTS.md/override/fallback instructions. |

## Files, edits, search, and images

| Tool | Arguments | Purpose |
| --- | --- | --- |
| `read_file` | `path` (`limit`, `offset`, `timeoutMs`) | Read a bounded, paginated file window. |
| `write_file` | `path`, `content` | Write content inside the selected workspace. |
| `apply_patch` | `input` | Apply a Codex-format patch carried in the JSON input string. |
| `glob` | `pattern` (`path`, `timeoutMs`) | Search paths with a glob and shared ignore rules. |
| `grep` | `pattern` (`context`, `filesOnly`, `ignoreCase`, `include`, `maxResults`, `path`, `timeoutMs`) | Search file text with bounded results/context and include globs. |
| `list_directory` | None (`path`, `timeoutMs`) | List bounded directory entries. |
| `tree` | None (`depth`, `path`, `timeoutMs`) | Show a bounded directory tree. |
| `view_image` | `path` (`detail`) | Inspect a local image at high or original detail. |
| `import_host_file` | `file`, `path` | Import the declared ChatGPT host attachment safely to a workspace path. |
| `export_host_file` | `path` | Opt-in materialized file export; absent while artifactEgress.enabled is false. |

## Git and review

| Tool | Arguments | Purpose |
| --- | --- | --- |
| `git_status` | None | Inspect working tree/index state. |
| `git_log` | None (`count`, `oneline`) | Read recent commit history. |
| `git_commit` | `message` (`all`) | Commit, optionally staging tracked changes; user authorization still governs the action. |
| `git_push` | None (`branch`, `remote`) | Push an existing branch to the same branch name on a configured remote; arbitrary force/delete refspec syntax is rejected. |
| `show_diff` | None (`advance`, `include_patch`, `since`) | Render task or incremental diff while maintaining private checkpoints. |

## Commands and time

| Tool | Arguments | Purpose |
| --- | --- | --- |
| `exec_command` | `cmd` (`max_output_tokens`, `shell`, `tty`, `workdir`, `yield_time_ms`) | Run an unrestricted recognized shell with pipes, optionally returning a resident session. |
| `write_stdin` | `session_id` (`chars`, `max_output_tokens`, `yield_time_ms`) | Write to or poll the owned resident session. |
| `clock_curr_time` | None | Read UTC time. |
| `clock_sleep` | `duration_ms` | Wait with cancellation; capped at five minutes. |

## Plan, project notes, and skills

| Tool | Arguments | Purpose |
| --- | --- | --- |
| `update_plan` | `plan` (`explanation`) | Persist the plan. |
| `remember` | `key`, `value` | Create a new keyed note. |
| `update_memory_note` | `key`, `value` | Replace an existing note. |
| `forget_memory_note` | `key` | Delete an existing note. |
| `recall` | None | Read notes and plan. |
| `skills_list` | None | List applicable skills. |
| `skills_read` | `name` (`limit`, `offset`, `resource`) | Read a skill or bounded supporting resource inside its package. |

## Agent chat, progress, and attachments

| Tool | Arguments | Purpose |
| --- | --- | --- |
| `chat_read` | None | Deliver unread user input and advance its cursor. |
| `chat_write` | `message` (`event`) | Append agent Markdown; event can identify completion/input requests for UI/notifications. |
| `chat_await` | None | Wait for needed user input without releasing private queued requests. |
| `turn_completed` | None | Complete the current request and release eligible queued work, or wait. |
| `rollout_read` | None | Read up to five recent complete progress reports. |
| `rollout_update` | `request_id`, `status`, `progress`, `next_steps` | Append an idempotent progress checkpoint. |
| `chat_list_attachments` | None (`limit`, `offset`, `query`) | List this conversation's submitted attachments, excluding drafts. |
| `chat_search_attachments` | `query` (`limit`, `offset`) | Search submitted attachment metadata, not arbitrary paths. |
| `chat_get_attachment` | `attachment_id` (`include_content`) | Read attachment metadata, local path, and optional inline text/image or opt-in file resource. |

## Pairing, goals, and updating

| Tool | Arguments | Purpose |
| --- | --- | --- |
| `automation_verify_pairing` | `reference` | Verify the exact candidate ChatGPT conversation using its one-time reference. |
| `goal_read` | None | Read current objective, revision, and status. |
| `goal_set` | `requestId`, `expectedRevision`, `markdown` | Create/update and activate a goal with request/revision checks. |
| `goal_resume` | `requestId`, `expectedRevision` | Resume a paused/blocked goal with request/revision checks. |
| `goal_finish` | `expectedRevision`, `status`, `nextSteps`; `summary` for completed or `reason` for blocked | Publish the required work/results/verification or blocker/unblock report inline; the formatted report is capped at 4,096 UTF-8 bytes. |
| `self_update` | `confirm` | Explicitly authorized verified server update; requires confirm true. |

## Files and materialization

`artifactIngress.enabled` defaults true. `import_host_file` takes the host's native `file` object and a destination `path`; it is not a general URL downloader.

`artifactEgress.enabled` defaults **false**. Without it, `export_host_file` is absent and new downloadable resource results from attachments/upstreams are unavailable. Ordinary chat uploads, inline attachment text up to 64 KiB, and image previews still work. `chat_get_attachment` takes `attachment_id` and optional `include_content`; use its returned local path for authorized inspection of large/binary or truncated files.

When enabled, native export can retain an immutable disk snapshot; durable capability/source-fallback behavior differs from expiring bridged-resource links. A file export does not remove ChatGPT's materialization approval policy. See [Security model](https://github.com/devnoname120/codexify/wiki/Security-Model).

## Execution and output semantics

`apply_patch` carries the raw patch as a JSON `input` string. `exec_command` uses plain pipes; `tty: true` is rejected. A model-provided shell is restricted to recognized installed shell types by basename, but the command itself is unrestricted as the service account. Windows pipe-based commands and management probes use console isolation. The initial Windows `exec_command` yield budget is at least 10 seconds (up to the 30-second cap), with early return when the command finishes; this is a response-wait budget rather than an execution timeout.

Resident handles are scoped to task/conversation identity and kept in memory. `write_stdin` can poll with no input; idle expiry and shutdown reap sessions. A live full-task handoff can transfer ownership. A workspace-only resume does not transfer handles, and a server restart does not recreate them.

Filesystem reads/searches/listing have optional `timeoutMs`, default 30 seconds (1–120,000 ms), including queue/spawn/work. Worker input budgets and output token/file/entry limits are separate. Truncation is explicit; page or narrow the query rather than assuming the result is complete.

## App-only controls

Private helpers serve UI interactions; they are not extra tools the model should invent calls to:

- `check_for_updates`
- `setup_status`
- `doctor`
- `self_update_status`
- `chat_ui_send`
- `chat_ui_state`
- `chat_ui_file`
- `chat_ui_queue`
- `setup_ui_prepare_continuation`
- `setup_ui_update`
- `setup_ui_list_projects`
- `setup_ui_select_project`
- `setup_ui_switch_project`
- `setup_ui_list_worktrees`
- `setup_ui_reuse_worktree`

With `uiWidgets: false`, built-in app resources and relevant UI helpers/payloads are removed; ordinary tool authorization is unchanged. `doctor` is an app-only MCP helper, while `codexify doctor` is the public read-only CLI command. `check_for_updates` and `setup_status` do not independently prove a connector refresh.

## Bridged tools and experimental tickets

Catalog-mode upstreams share `mcp_list_sources`, `mcp_search_tools`, `mcp_get_tool`, and `mcp_call_tool`. Direct/gateway tools depend on actual upstream discovery and filters. See [Bridging MCP servers](https://github.com/devnoname120/codexify/wiki/Bridging-MCP-Servers).

`experimental.agentTickets: true` adds the read-only, ticketless **`ticket_wait`** tool with no arguments, as well as `codexify_ticket` / `new_codexify_ticket` coordination fields. A rejected branch repeats `ticket_wait` until it receives a renewed ticket, then reads recent progress before continuing. It uses `agentChat.maxWaitMs` and does not extend the winner's lease, claim user messages, or count as work. Normal authorization/ownership checks still apply. Calls remain serial; tickets do not provide authentication or exactly-once side effects.

Chat writes, questions, rollout updates, goal reports and wait timeouts are non-terminal protocol operations. A completed goal directs `turn_completed`; a blocked goal directs `chat_await` for needed input. Descriptions and replies require continued work or repeated appropriate waits rather than a normal final answer based only on elapsed time. See [Context and memory](https://github.com/devnoname120/codexify/wiki/Context-and-Memory#agent-ticket-recovery).

See [Agent chat](https://github.com/devnoname120/codexify/wiki/Agent-Chat), [Diff checkpoints](https://github.com/devnoname120/codexify/wiki/Diff-Checkpoints), [Configuration](https://github.com/devnoname120/codexify/wiki/Configuration), and [CLI reference](https://github.com/devnoname120/codexify/wiki/CLI-Reference).

---

Reviewed against **v2.3.24** on **29 October 2026**. Source: [src/registry.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/registry.rs) · [src/tools/mod.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/tools/mod.rs) · [src/tools/goal.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/tools/goal.rs) · [src/tools/ticket_wait.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/tools/ticket_wait.rs).
