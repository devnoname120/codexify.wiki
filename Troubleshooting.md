# Troubleshooting

Check each layer separately: installation, supervisor, server/tunnel readiness, connector schema, conversation/task selection, and optional browser automation. A green service process does not prove every later layer is ready.

## First checks

```sh
codexify service status
codexify doctor
codexify service logs
codexify browser status
```

The last command is relevant only when using the companion. `doctor --json` and `service status --json` are read-only machine-readable alternatives. Do not post raw config, owner-chat URLs/tokens, API keys, or unsanitized logs.

Read each `doctor` result. When no native service is installed, its health check can be skipped while the overall report remains healthy. Check the configured MCP port directly when diagnosing a foreground process. For the default port:

```sh
curl -q --fail http://127.0.0.1:3000/health
```

Windows PowerShell:

```powershell
Invoke-RestMethod http://127.0.0.1:3000/health
```

Use the actual response/readiness and process identity, not just a process count or Task Scheduler state.

## Plugin missing or unreachable

- Confirm the service/tunnel is ready, not merely installed or starting.
- Confirm the tunnel identity, workspace association, and runtime/app-creator permissions. [Connecting to ChatGPT](https://github.com/devnoname120/codexify/wiki/Connecting-to-ChatGPT) links the current host instructions.
- For external HTTP, verify authenticated ingress routes to `/mcp` and the auth mode is supported by the host.
- A missing upstream tool can be an upstream discovery/auth problem rather than a missing Codexify connection. Check the named server's startup result.

## Updated server, old tools or old browser behavior

Server version, connector schema, conversation schema, and companion build are different things.

1. Wait for update/restart readiness; MCP/plugin discovery can still be loading after reconnect.
2. Apply any required connector refresh. Settings shows queued/waiting/active state; opening ChatGPT settings alone does not prove completion.
3. With verified browser automation, a mismatched conversation schema triggers automatic replacement/re-pairing before sends, retries, queued delivery or turn renewal. A conversation-length-limit alert does the same. Preserve the logical task and wait for pairing verification; use the full task continuation prompt when taking over manually.
4. For browser changes, run `codexify browser install` after the server update, then **Settings → Browser → Stop browser → Start browser**. Inspect the actual reported build in status rather than assuming a server restart replaced the companion.

An explicit Stop browser remains stopped across server restarts. Update/restart maintenance should preserve automatic-start intent. Press Start when you deliberately stopped it. A queued connector refresh shares the browser action queue and can wait while another owned action runs; do not keep pressing Refresh or opening extra tabs.

## ChatGPT conversation temporarily not accessible

A load-failure page is distinct from expired sign-in. Retry navigates to its exact paired URL, or reloads it once if already open. A healthy open page is reused. Sign-in recovery checks account identity again before sending.

Eligible confirmed-unsent access, sign-in, and editor-insertion failures default to **3, 5, 10, 20, 30, and 60 minutes**, plus 0–10% jitter, then stop; `agentChat.automation.retryTimings` can change these schedules after restart. Other action classes use different bounded schedules. ChatGPT may separately rate-limit conversation loads; frequent manual retries can make that worse. Cached model choices do not cache a full ChatGPT conversation response.

**Pause retries** retains the error; **Dismiss** clears it and cancels retries. Global **Automatic retries** changes policy immediately. Fresh activity can clear stale goal-only continuation errors, including exhausted ones, without replaying accepted/uncertain user messages. See [Browser automation](https://github.com/devnoname120/codexify/wiki/Browser-Automation).

## Waiting for browser cooldown or an offline agent

An existing shared-browser cooldown is not a failed attempt and consumes no retry. A gray spinning hourglass and waiting bar show time remaining and position in queue. **Do now** overrides the local cooldown for that attempt; **Cancel** removes queued wake-up work. These controls also appear when the chat has no goal. Genuine failures keep Retry/Continue and their bounded retry policy.

Presence uses `agentChat.offlineTimeoutMinutes` (default 5; whole minutes 1–1,440; restart required) for display and offline recovery. A saved active goal can still show an offline agent. The status only proves when a tool call was observed; ChatGPT may be thinking or may have stopped. Queued/sending/waiting-for-first-tool-call indicators distinguish browser dispatch from a tool-connected agent.

A new message submitted after an offline goal became blocked can wake it. Older requests queued before that block remain private. Read the inline blocker report's required next steps rather than manually releasing the older queue.

## Model discovery, pairing, or unexpected fallback

Install and start the current companion, not just the server. Effort-only/localized pickers, lazy model submenus, portaled lists and replaced submenu triggers are supported in v2.3.24. A failure should report its picker stage; capture that exact stage and a sanitized image of the open picker. Enlarging the display alone does not fix missing submenu discovery.

The model catalogue is cached globally and refreshed at startup/daily. A failed refresh keeps the last good options. Confirmed fallback updates the conversation's model/effort picker and statistics, including renewals; a newer manual selection is preserved. A cached model list does not prove that ChatGPT accepted the last Send.

Work-mode conversations are unsupported. Use ordinary Chat mode; the dedicated companion applies compatibility handling for ChatGPT's changing default, including project conversations.

## Materialization is blocking an apparently offline agent

Look for a current connector/file-materialization approval. With auto-approval enabled and matching account, pairing, connector/app, and menu, Codexify selects the conversation-scoped permission. It waits for that existing turn to resume instead of sending another Continue immediately.

The first native tool call can take a minute or two; the resume grace is three minutes plus jitter. Old/unrelated/ambiguous cards are not automatically approved. File materialization defaults off for new resources; a previously issued request or old conversation schema can still show an existing approval.

To avoid future file-resource prompts, keep `artifactEgress.enabled` false, apply the required restart/connector refresh, and start a fresh conversation if its old schema still advertises the export tool. Uploading a screenshot or reading inline text does not require materialization.

## Stop immediately reloads, or sends seem interrupted

Use the updated companion, not just the new server. Stop has up to 20 seconds per click, and confirmation starts its own fresh 20-second window. Genuine stuck-response recovery follows those waits. Send keeps ownership for at least five seconds before the next chat can take the browser. Check the reported runtime build if older behavior persists.

## Windows service installation, updates, or unexpected exits

Use the current server and companion. Native installation now retains its exact registration/launcher scripts under `~/.codexify/service/`; error output includes their paths. A `Register-ScheduledTask` access-denied result can differ from a simplified manual task. Preserve the generated definition for comparison rather than assuming that elevation or a generic Task Scheduler reset resolves it. [Issue #14](https://github.com/devnoname120/codexify/issues/14) tracks the affected-machine report.

In v2.3.24, PowerShell status writes use a typed .NET null instead of the plain `$null` string conversion that left earlier updater records scheduled. Unicode script paths are preserved. A confirmed stopped/missing worker can now become a terminal failure with its scheduler result. Inspect the status record and service log; a download or scheduled receipt alone does not prove installation completed.

A successful `service stop`/`disable` or Task Scheduler Ready state can still leave a supervisor/server child running. Verify HTTP health and the matching executable/configuration before retrying an update. If necessary, use Task Manager to identify and end only those verified Codexify processes, then rerun the official installer or service command. Preserve configuration, credentials, pairings and chat state.

For an unexpected exit, capture the matching PID's service-log interval and audit stages/worker records. Windows logs now distinguish console close/logoff/shutdown, Rust panic, Ctrl+C and ordinary runtime return. A missing `tool_worker_exit` or `tool_finish` proves an incomplete record, not its cause. The cause of the reported Windows 10 1 MiB PowerShell termination is still unconfirmed; successful controlled tests on another Windows version do not establish that it is resolved.

## Wrong project or worktree

Standalone **New chat** accepts non-Git folders and Git repositories without commits directly when a worktree cannot be made. **New project** creates a fresh folder under the configured access root. Repository URLs without `.git` are probed, with an appended `.git` retry after initial failure. Cloning/copying/worktree preparation shows progress text and a bar.

Use **Switch to another project**; do not delete binding records as normal navigation. Read the new brief before further project operations. Reusing a listed checkout preserves dirty files; **New from here** copies its current commit, not its uncommitted edits. Registered bases outside the access root require a validated authorized source project.

If an exact `continue_task` or `resumePath` fails, do not silently clone/reset/select another checkout. Recover the original workspace/binding or report that continuation cannot be validated. See [Workspace selection](https://github.com/devnoname120/codexify/wiki/Multi-Project-Mode) and [Context and memory](https://github.com/devnoname120/codexify/wiki/Context-and-Memory).

## Unread dots or attachment problems

Unread state is shared on the server. Own messages and receipt changes do not create dots. Only displayed incoming entries are acknowledged; a newer entry can remain unread even if you just opened a history page.

For uploads, keep the draft, inspect the actual upload error, and retry the attachment rather than sending a message without it. Clipboard screenshots hide generated names, while dragged/picked files keep their names. Thumbnail caching does not replace the original download. An agent can use `chat_get_attachment` for inline content/local path; materialization is a separate optional feature.

## Tools or files are missing

Read the brief after selection. Check feature switches: ingress controls host-file import, egress controls materialization/export, agent chat controls its tools, and `uiWidgets` controls app presentation/helpers. A legacy `multiProject: false` does not disable selectors. Upstream filters/modes and authorization can also change the schema.

For reads/searches, use the stated offset/limit or narrow the query after truncation. Filesystem worker deadlines and input-scan limits are separate from output caps. Existing ignored paths can sometimes be inspected explicitly, but traversal/symlink escapes remain rejected.

`exec_command` has no command allowlist. Check the recognized installed shell, validated working directory, and session/output limits. It uses pipes; `tty: true` is rejected. A lost response does not prove no side effect occurred.

## Memory or journal seems absent

Check that you selected the expected canonical workspace and read `get_agent_brief`/`recall`. Project notes, task chat, journal, and ChatGPT model context are different stores. `memory.enabled` does not disable chat persistence. Journal rotation preserves archives. New independent worktrees normally have distinct project notes.

Do not clear cursors or overwrite CHAT.md to fix an error. Preserve the transcript and its boundaries, especially with an external editor. A full task continuation keeps task history; workspace-only resumption does not.

## Disk usage

Reproducible build output (`target/`), downloaded release archives and unused browser runtimes can be large. Check the actual running browser build/process paths before removing old runtimes; keep the active runtime and a usable rollback copy. Preserve `chrome-profile`, credentials, `projects/`, attachments, bindings, and any database backups you still need.

The service log rotates, while the append-only audit can grow indefinitely. Use [Audit logging](https://github.com/devnoname120/codexify/wiki/Audit-Logging) to adjust collection and manage inactive archives. Build-cache cleanup does not require resetting the conversation or deleting a browser login profile.

## Collect a useful report

Include server and companion versions, OS/architecture, the failing layer, exact error, whether automatic retry is pending, and sanitized logs. New defaults already include payload previews and command audit; inspect them before enabling more disclosure. See [Audit logging](https://github.com/devnoname120/codexify/wiki/Audit-Logging).

Use the [issue tracker](https://github.com/devnoname120/codexify/issues). Keep credentials, private conversation URLs, source content, and screenshots containing secrets out of public reports.

---

Reviewed against **v2.3.24** on **29 October 2026**. Source: [src/doctor.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/doctor.rs) · [browser-companion/src/chatgpt-driver.ts](https://github.com/devnoname120/codexify/blob/v2.3.24/browser-companion/src/chatgpt-driver.ts).
