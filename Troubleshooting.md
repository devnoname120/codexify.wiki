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

## Plugin missing or unreachable

- Confirm the service/tunnel is ready, not merely installed or starting.
- Confirm the tunnel identity, workspace association, and runtime/app-creator permissions. [Connecting to ChatGPT](https://github.com/devnoname120/codexify/wiki/Connecting-to-ChatGPT) links the current host instructions.
- For external HTTP, verify authenticated ingress routes to `/mcp` and the auth mode is supported by the host.
- A missing upstream tool can be an upstream discovery/auth problem rather than a missing Codexify connection. Check the named server's startup result.

## Updated server, old tools or old browser behavior

Server version, connector schema, conversation schema, and companion build are different things.

1. Wait for update/restart readiness; MCP/plugin discovery can still be loading after reconnect.
2. Apply any required connector refresh. Settings shows queued/waiting/active state; opening ChatGPT settings alone does not prove completion.
3. If the connector is current but this conversation has old tools, use its full task continuation prompt in a new ChatGPT conversation.
4. For browser changes, run `codexify browser install` after the server update, then **Settings → Browser → Stop browser → Start browser**. Inspect the actual reported build in status rather than assuming a server restart replaced the companion.

An explicit Stop browser remains stopped across server restarts. Update/restart maintenance should preserve automatic-start intent. Press Start when you deliberately stopped it. A queued connector refresh shares the browser action queue and can wait while another owned action runs; do not keep pressing Refresh or opening extra tabs.

## ChatGPT conversation temporarily not accessible

A load-failure page is distinct from expired sign-in. Retry navigates to its exact paired URL, or reloads it once if already open. A healthy open page is reused. Sign-in recovery checks account identity again before sending.

Eligible confirmed-unsent access, sign-in, and editor-insertion failures use **3, 5, 10, 20, 30, and 60 minutes**, plus 0–10% jitter, then stop. Other action classes use different bounded schedules. ChatGPT may separately rate-limit conversation loads; frequent manual retries can make that worse. Cached model choices do not cache a full ChatGPT conversation response.

**Pause retries** retains the error; **Dismiss** clears it and cancels retries. Global **Automatic retries** changes policy immediately. Fresh activity can clear stale goal-only continuation errors, including exhausted ones, without replaying accepted/uncertain user messages. See [Browser automation](https://github.com/devnoname120/codexify/wiki/Browser-Automation).

## Materialization is blocking an apparently offline agent

Look for a current connector/file-materialization approval. With auto-approval enabled and matching account, pairing, connector/app, and menu, Codexify selects the conversation-scoped permission. It waits for that existing turn to resume instead of sending another Continue immediately.

The first native tool call can take a minute or two; the resume grace is three minutes plus jitter. Old/unrelated/ambiguous cards are not automatically approved. File materialization defaults off for new resources; a previously issued request or old conversation schema can still show an existing approval.

To avoid future file-resource prompts, keep `artifactEgress.enabled` false, apply the required restart/connector refresh, and start a fresh conversation if its old schema still advertises the export tool. Uploading a screenshot or reading inline text does not require materialization.

## Stop immediately reloads, or sends seem interrupted

Use the updated companion, not just the new server. Stop has up to 20 seconds per click, and confirmation starts its own fresh 20-second window. Genuine stuck-response recovery follows those waits. Send keeps ownership for at least five seconds before the next chat can take the browser. Check the reported runtime build if older behavior persists.

## Wrong project or worktree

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

## Collect a useful report

Include server and companion versions, OS/architecture, the failing layer, exact error, whether automatic retry is pending, and sanitized logs. New defaults already include payload previews and command audit; inspect them before enabling more disclosure. See [Audit logging](https://github.com/devnoname120/codexify/wiki/Audit-Logging).

Use the [issue tracker](https://github.com/devnoname120/codexify/issues). Keep credentials, private conversation URLs, source content, and screenshots containing secrets out of public reports.

---

Reviewed against **v2.3.9** on **22 October 2026**. Source: [src/doctor.rs](https://github.com/devnoname120/codexify/blob/v2.3.9/src/doctor.rs) · [browser-companion/src/chatgpt-driver.ts](https://github.com/devnoname120/codexify/blob/v2.3.9/browser-companion/src/chatgpt-driver.ts).
