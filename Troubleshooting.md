# Troubleshooting

Common problems and where to look. When in doubt, **read the startup banner** — it reports the effective config, every discovered/bridged MCP server, and every failure.

---

## The connector doesn't appear / ChatGPT can't reach it

- **Is the server still running?** The process must stay up for connector discovery *and* every tool call. If you started it from the wizard's "start now" step, keep that terminal open.
- **Native tunnel:** does the banner say **ready**? It reports ready only after `/readyz` passes and a control-plane poll succeeds. If not, check the runtime key and tunnel ID.
- **Right tunnel ID?** In ChatGPT the connector must select the *same* tunnel ID Codexify reports. Set **Connection type: Tunnel** and **Authentication: None** (native mode).
- **External mode:** is your proxy up and pointing at port `3000`, with the connector URL ending in `/mcp`?

## Tools are missing or the model won't use them

- **Onboard the chat:** ChatGPT Web isn't reliable about reading `instructions`. Open with *"Call get_agent_brief and follow it for the rest of this chat."* If it drifts, ask for the brief again.
- **Multi-project:** project-scoped tools are unavailable until you bind a project. Call `set_project_root` (exact path) or `list_projects` (by intent) first. See **[[Multi-Project Mode]]**.
- **No repository needed:** choose **Chat without a project** in the setup app, or call `set_project_root` with `withoutProject: true`, to get a private scratch workspace. This choice cannot later be changed into a project binding in the same chat.
- **`import_host_file` gone?** It's removed when `artifactIngress.enabled` is `false`.
- **No setup/diff/updater cards?** `uiWidgets: false` deliberately removes Codexify's built-in MCP Apps and their widget metadata. The underlying tools remain available.
- **Large bridged tool set not surfacing?** Some clients (ChatGPT included) won't show many bridged tools — use **gateway mode**. See **[[Bridging MCP Servers]]**.

## A bridged MCP server didn't load

**Check the banner first.** The most common cause is a wrong `command` path:

```text
Upstream MCP servers:
  idasql -> FAILED: could not launch 'D:/wrong/path.exe': The system cannot find the path specified.
```

- A failed upstream is **skipped**, never blocking startup or native tools.
- `disabled: true` shows as `-> disabled`.
- OAuth-only servers need a bearer token via `bearerTokenEnvVar` or an env-backed `Authorization` header — OAuth login isn't implemented.
- Legacy SSE/WebSocket transports are rejected explicitly.
- Missing plugin-provided servers? The CLI discovery step may have failed — the banner warns. Pass `--codex-cli` to make it mandatory, or set `codexMcp.useCli`.

## A command was rejected

`exec_command` is unrestricted by default. When `exec.mode` is `"allowlist"`, every command position must appear in the complete `exec.extraAllowedCommands` list, and command substitution (`$(...)`, backticks) is rejected outright. Add the executable there or return to unrestricted mode only if you trust the caller. The removed `run_command`/`allowedCommands` surface does not affect current execution. See **[[Security Model]]**.

## Output looks cut off

That's intentional. Tools stop at a budget and say so on the last line:

```
(showing lines 1-1000 of 4820 — call again with offset=1000 for the rest)
```

Call again with the named argument (`offset`, etc.). Raise the caps in the `output` block if you must. See **[[Context and Memory]]**.

## The wrong shell is running commands

The shell is picked by name from `$SHELL` (not the host platform). Starting from Git Bash on Windows gets bash; starting from PowerShell gets PowerShell. Override with `exec.defaultShell` or a per-call `shell` argument. Check `get_environment` to see what's active. See **[[Tools Reference]]**.

## A new chat "forgot" everything

- **Task state persists** in `~/.codexify/projects/<name>-<hash>/memory.json`. Single-project chats receive it through `instructions`; multi-project chats receive it after selecting or resuming the same absolute workspace and calling `get_agent_brief`/`recall`. If `memory.enabled` is `false`, nothing is saved.
- **Multi-project bindings** live in `~/.codexify/conversation-projects/`. A conversation cannot switch projects. To continue the exact current workspace in a new ChatGPT conversation, use the setup app's continuation prompt and its exact `resumePath`; choosing the source project normally may create a different worktree and therefore a different memory namespace. A stale/missing workspace fails closed. Delete the binding file only when you intentionally want to clear it.
- **Conversation context is separate.** `resumePath` preserves files, index state, HEAD, and project-root-keyed memory, but not chat messages, resident process handles, or the previous conversation's diff checkpoints. Save a `continuation-handoff` note first when the task context matters.

## Two chats are colliding on the same repo

For independent work, use **worktrees**. In multi-project mode with `mode: auto`, a later ordinary binding gets its own managed worktree; `createWorktree: true/false` can override one selection. If you set `mode: never`, force `createWorktree: false`, or continue with `resumePath`, the conversations may share a checkout. `resumePath` intentionally aliases the exact old workspace, so stop editing from the old conversation. See **[[Worktree Isolation]]**.

## The background service or self-update failed

Start with the rotating service log:

```bash
codexify service logs
codexify service logs -f
```

- `codexify service enable` starts an installed service; `service install` recreates/updates its definition from the selected config.
- `self_update` accepts only the standard `~/.codexify/bin` installation and requires `confirm=true` after an explicit update request.
- A service-supervised successful update intentionally disconnects MCP while the detached worker swaps the executable and restarts the service.
- After the updated server restarts, open ChatGPT Settings, select the Codexify connector, scroll to the bottom of its tool list, and click **Refresh** so ChatGPT reloads the updated connector schema. The existing conversation can still retain its old model-visible tool set; once setup reports the connector current but the conversation stale, continue in a new conversation.
- With `uiWidgets: false`, `self_update` does not emit the updater component or component-only changelog payload; follow progress with `codexify service logs -f`.
- Windows self-update requires the background service; use the release installer first if Codexify was installed another way.
- A fixed update lock rejects overlapping updates. If an earlier updater really is no longer running, the log identifies the stale lock path and remediation.

## The setup app reports warnings or stale tools

- **Check for updates** performs a fresh release check instead of reusing the normal latest-version cache.
- **Doctor** runs structured diagnostics asynchronously. Healthy automatic results stay hidden; warnings are summarized, failures expand into individual checks, and **Autofix** sends the findings to ChatGPT for remediation.
- Status is live, not just the setup card's creation-time snapshot. The app calls private `setup_status` after mounting, on activation/focus/page-show, and every 30 seconds while visible. It suppresses cached version actions during an in-flight or failed check; an unknown connector identity is hidden rather than mislabeled stale.
- **Connector stale:** use the row-local **Refresh** action. The app accepts a connector slug only from a same-origin `asdk_app_<slug>.web-sandbox.oaiusercontent.com` ancestor, then opens the relative `#settings/Plugins/plugin_asdk_app_<slug>:~:text=Information-,Refresh,-Connected` route through ChatGPT's link-opening API; if that sandbox identity is unavailable it falls back to `#settings/Plugins`. Opening settings is not itself proof of refresh — the next `tools/list` records the loaded server version.
- **Connector current, conversation stale:** the host has reloaded the connector, but this conversation cannot acquire the replacement model-visible schema. Use **Prepare handoff**, copy the continuation prompt, and start a new conversation with the same connector. Clipboard denial merely selects the prompt for manual copying.

## `resumePath` failed

Do not replace it with `path`, select the source checkout, clone, pull, reset, or create a worktree. `resumePath` must be the exact absolute canonical workspace from an existing valid ChatGPT binding under the same multi-project access root. It rejects relative, unrecorded, deleted, wrong-scope, malformed, and metadata-tampered paths, as well as generic transport-only clients. It also rejects a destination conversation already bound to another workspace. Repair or recover the original binding/workspace, or report that exact continuation is no longer possible; silently falling back would risk losing dirty state and loading a different memory namespace.

## Diagnosing anything else

Turn up logging:

```bash
codexify -v --work-dir /path/to/project        # debug
codexify -vv --work-dir /path/to/project       # trace
RUST_LOG=codexify=trace,rmcp=warn codexify --work-dir /path/to/project   # protocol level
```

And consider an **[[Audit Logging|audit log]]** to see the exact sequence of tool calls (shapes and timings, no payloads).

---

## Still stuck?

- **[[FAQ]]** for conceptual questions.
- [Open an issue](https://github.com/devnoname120/codexify/issues) with your startup banner (redact secrets) and what you expected.
