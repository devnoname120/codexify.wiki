# Context, memory, and continuation

ChatGPT context, Codexify project notes, the persistent chat transcript, and the progress journal are different stores. Keeping files on disk does not copy a previous model's private reasoning into a new conversation.

## Project plan and notes

| Tool | Purpose |
| --- | --- |
| `update_plan` | Persist the task plan. |
| `remember` | Create a note under a new key; refuses to overwrite one. |
| `update_memory_note` | Replace an existing note; refuses a missing key. |
| `forget_memory_note` | Delete an existing note. |
| `recall` | Read saved notes and the plan. |

The default namespace is based on the canonical active workspace root, under `~/.codexify/projects/<name>-<hash>/memory.json`. Separate checkouts normally have separate project memory. `memory.enabled` defaults true; `maxBytes` defaults to **16 KiB** for notes. Oversized notes are rejected rather than silently evicted. With an explicit `memory.dir`, workspace scoping still applies.

The agent gets the applicable environment, saved state, skills, and project instructions through `get_agent_brief`. It must read that brief after selection or switching. An unselected conversation receives selection guidance, not another project's instructions.

## Chat transcript and progress journal

Each task's agent-chat metadata includes `CHAT.md` and, by default, `rollout.md`. `chat_read`, `chat_write`, `chat_await`, and `turn_completed` implement message delivery; these are not project-memory note operations.

`rollout_read` returns recent complete progress reports. `rollout_update` appends an idempotent checkpoint with `request_id`, `status`, `progress`, and `next_steps`. A checkpoint reminder follows **25 work calls** by default; app-only polling, `chat_await`, `turn_completed`, `goal_finish`, `ticket_wait` and pairing verification are excluded. Writing a report directs the agent to keep working or perform its required next action rather than ending its turn. The journal rotates at 256 KiB or 50 reports into dated archives; recent reads span rotations, returning up to five reports within 64 KiB. `agentChat.rolloutEnabled` disables journal collection without deleting existing history.

See [Agent chat](https://github.com/devnoname120/codexify/wiki/Agent-Chat) for queues, receipts, attachment retrieval, and notifications.

## Full handoff to a new ChatGPT conversation

For manual takeover, use the setup card's **Prepare handoff** and copied continuation prompt when the old conversation is full or has an obsolete tool schema. Verified browser automation can also handle those replacement cases automatically, as described below.

1. Prepare handoff asks the current agent to save a useful summary: goal, constraints, workspace, completed work, pending work, changed files, commits, tests, and next steps. It does not itself commit or implement anything.
2. Start the new ChatGPT conversation with the same intended connector. Complete its normal `setup` authorization if configured.
3. Follow the copied prompt's **`continue_task`** call before making an ordinary workspace selection.
4. Read `get_agent_brief`, recent progress, and saved context, then inspect the actual workspace before continuing.

The one-time continuation token transfers the stable Codexify task identity, exact existing workspace, agent-chat transcript, automation/goal state, diff ownership, and resident command ownership. It does not clone, reset, pull, create another worktree, or run setup scripts. The former physical ChatGPT conversation becomes read-only for this task; it must not continue changing it.

The transfer does not import ChatGPT's complete UI transcript, hidden reasoning, or model context. Save important conclusions in the handoff, journal, notes, or files. Tokens are credentials: only their digests are persisted, a newer issued token revokes an older one, and the successful claim is idempotent after a lost response. Invalid or changed workspaces fail without selecting a replacement.

## Automatic conversation replacement

With browser automation and verified pairing, Codexify can replace the physical ChatGPT conversation when it reaches the conversation-length limit or has another connector-schema version. This applies before normal sends, retries, queued delivery, and goal/turn continuation. The logical task, exact workspace, goal and pending messages remain; submission waits for current-schema pairing verification. Re-pairing retains browser ownership through the first normal prompt within bounded cleanup limits.

A connector refresh updates host discovery, but does not rewrite a conversation's already-loaded model context. Saved progress and fresh brief reads remain necessary after a handoff.

## Agent-ticket recovery

When `experimental.agentTickets` is enabled, accepted calls hand off a scoped single-use ticket. Browser prompts include a fresh ticket for initialization, normal sends, retries and renewals. A duplicate branch with an old ticket calls **`ticket_wait`** without any parameters or ticket and repeats it until renewal is granted.

The fixed lease is five minutes since the last completed ticket handoff, independently of the offline timeout. An in-flight reservation is never stolen. Ticket waits and rejected calls do not extend the active lease, consume messages, record work activity, or trigger progress reminders. Each wait uses `agentChat.maxWaitMs` (55 seconds by default); a pending/interrupted result requires another wait. On renewal the agent reads recent `rollout_read` reports (or the brief when chat is disabled) before continuing.

Tickets coordinate branches; they are not authentication or an exactly-once guarantee for commands that may already have executed. A retired owner after full task handoff remains distinct from a branch waiting for a ticket.

## Legacy workspace-only continuation

The exact object below remains a compatibility option for `set_project_root`:

```json
{ "resumePath": "/absolute/path/to/a/previously/recorded/workspace" }
```

It must match a valid recorded workspace under the same access-root namespace. It can reuse a managed worktree or scratch root outside the access root only because that exact root was already authorized. It does not transfer chat history, diff checkpoints, resident commands, or task ownership, and the old conversation retains its authority. Prefer the generated full continuation prompt when taking over the same task.

Do not replace a failed continuation with an ordinary `path` selection: it can create a different checkout and load a different memory namespace.

## Output budgets

`output.maxToolOutputTokens` defaults to **10,000 approximate tokens**, applied independently to text and model-visible structured content. File, match, entry, worker scan, and patch budgets add separate limits. A truncation notice explains how to page or narrow the request. UI-only metadata does not consume the same model-visible output ceiling.

Project conventions belong in [AGENTS.md and skills](https://github.com/devnoname120/codexify/wiki/AGENTS-and-Skills). Notes and progress reports capture the task's changing state.

---

Reviewed against **v2.3.24** on **29 October 2026**. Source: [src/memory.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/memory.rs) · [src/conversation_continuations.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/conversation_continuations.rs) · [src/tools/ticket_wait.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/tools/ticket_wait.rs) · [src/agent_tickets.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/agent_tickets.rs).
