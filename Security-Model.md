# Security model

## The service account is the real authority boundary

`exec_command` runs unrestricted shell commands as the OS user running Codexify. There is no command allowlist and no OS sandbox. Absolute paths, network access, redirection, and tools reached through a bridged MCP server can go beyond the selected workspace.

Use a separate account or external sandbox when untrusted connector users must not reach your other files, credentials, owner-chat token, or applications. Worktrees prevent edit collisions; they do not contain hostile commands.

## Workspace and filesystem guards

Structured filesystem tools canonicalize their paths and enforce the selected workspace. Ordinary project selections must stay inside the configured access root. Registered worktree reuse/base creation and exact recorded workspace continuation are narrow validated exceptions; they do not authorize arbitrary outside paths.

AGENTS.md and project skill discovery now use the selected workspace boundary rather than walking its parents. User/plugin skill reads are separately confined to a discovered package. Stored project notes, chat files, bindings, and metadata normally live under private `~/.codexify` state.

The exact current task's `CHAT.md` also has a bounded historical-read exception through `read_file` and `grep`, without acknowledging messages. It does not grant access to arbitrary metadata or another conversation's files.

A full `continue_task` handoff validates a one-time credential, transfers existing task ownership, and retires the previous physical ChatGPT owner. Legacy `resumePath` only aliases an exact authorized workspace and leaves the old owner able to use its own task; avoid concurrent edits of that shared tree.

## Native tunnel

Native mode binds MCP to loopback and uses an outbound official tunnel client. Codexify generates a private per-process bearer for the local HTTP hop, verifies the pinned runtime download, and requires readiness/control-plane health. The runtime receives a restricted environment; keys are references (`env:` or `file:`), not literal config values.

Native `openaiTunnel` / `openaiTunnels` cannot be combined with `apiKey`. Multiple tunnels share one server/account authority; separate them when independent connector-schema tracking is needed, and use separate service accounts for actual isolation.

These measures do not hide credentials from hostile code running as the same OS user.

## External HTTP and owner chat

Without native tunneling, protect the MCP listener with authenticated HTTPS ingress and an appropriate `allowedHosts` policy. An obscure public URL is not authentication. ChatGPT's supported server-authentication options must match the proxy; `apiKey` is useful for compatible MCP clients, not a replacement for ChatGPT OAuth.

The separate owner-chat listener binds to `127.0.0.1`, normally port `3120`. Its persistent access token is in the private URL fragment and `owner-chat.json`. Anyone who obtains that token can use owner controls. A service restart does not revoke it. Do not post the URL, credential file, raw settings, or unsanitized logs. Reaching this interface remotely requires your own protected network arrangement; it is not published through the MCP tunnel.

## Conversation authorization

`conversationAuthToken` is an optional exact 64-lowercase-hex credential. The `setup` tool's `ref` carries it privately before protected tools or the project brief become available. Grants are hashed/scoped and survive reconnects; changing the configured token invalidates old grants.

The gate is connector-level authorization, not a reduced command capability or encryption boundary. The config stores the token in plaintext, and authorized commands have the service account's full reach.

## Browser automation

The companion has a dedicated managed browser profile and shared window. It does not attach to normal system Chrome or reuse its profile. Pairing requires an exact conversation URL and a one-time verification call; recency and the current tab do not establish identity.

The companion verifies target conversation, account, model/effort, connector identity, and submission evidence. Ambiguous user-message sends are not automatically replayed. Recovery reloads happen inside owned actions; a pending materialization card is handled before a continuation, and approving it starts a resume grace period rather than an immediate duplicate message.

Auto-approval defaults on, but applies only to matching verified conversation/connector controls. It can grant a conversation-scoped materialization permission, which is broader than approving one file. Turn it off in Browser settings if each approval should remain manual. An explicit Stop browser persists until Start.

## File import and materialization

`import_host_file` accepts the host's declared native attachment object rather than an arbitrary URL. Downloads and redirects are size/deadline/concurrency bounded, checked against `artifactIngress.allowedHosts`, and published without replacing an existing target. The wildcard default admits public HTTPS hosts while excluding internal/reserved destinations; explicitly trusted named hosts have their configured meaning.

**File materialization is disabled by default (`artifactEgress.enabled: false`).** Opting in exposes native `export_host_file` and new downloadable file-resource results from chat attachments and upstream tools. Inline attachment text and image previews remain usable without materialization. A large binary or truncated text attachment still has a local path that authorized commands can inspect.

Native exports are confined regular files. Eligible files get immutable snapshots bounded by the 5 GiB store; durable native capabilities survive restart. With source fallback enabled, an evicted/unsnapshotted capability can read a newer safe source version, so disable fallback when immutable availability is required. Bridged upstream capabilities instead expire (five minutes by default) and remain bound to their upstream peer.

## Hints, widgets, and experimental tickets

Tool annotations, `uiWidgets`, and experimental annotation overrides change host declarations or presentation, not implementations or OS authority. Hiding a card does not disable the underlying tool. Agent tickets are optional duplicate-branch coordination, not authentication or exactly-once execution; a ticket mismatch cannot undo already-running commands. `ticket_wait` is a read-only, ticketless lease-wait operation with normal caller authorization/ownership checks. Repeated waits do not extend the winning branch's lease or grant project access. Browser prompts receive fresh scoped tickets without stealing an in-flight reservation.

Worktree setup scripts default off. Enabling `worktrees.allowSetupScript` permits arbitrary repository-influenced creation-time execution outside the ordinary command tool flow.

## Logging and process cleanup

New installations enable payload logging and audit command previews. Redaction is bounded defense in depth, not a guarantee that arbitrary content is non-sensitive. See [Audit logging](https://github.com/devnoname120/codexify/wiki/Audit-Logging) for opt-outs and file permissions.

Resident command sessions are owned by the stable task/conversation, expire by configured inactivity, and are cleaned up on shutdown. POSIX process groups and Windows tree termination target children, but deliberately detached/daemonized processes can outlive them. A full task handoff can preserve owned resident sessions; a workspace-only resume cannot.

Read [Tools reference](https://github.com/devnoname120/codexify/wiki/Tools-Reference), [Worktree isolation](https://github.com/devnoname120/codexify/wiki/Worktree-Isolation), and [Browser automation](https://github.com/devnoname120/codexify/wiki/Browser-Automation) before enabling broader capabilities.

---

Reviewed against **v2.3.24** on **29 October 2026**. Source: [src/auth.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/auth.rs) · [src/safe_path.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/safe_path.rs).
