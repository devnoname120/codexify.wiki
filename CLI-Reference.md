# CLI Reference

Everything Codexify accepts on the command line. The public commands are `config`, `doctor`, `quickstart`, `projects list`, and `service …`, plus the default (no subcommand) **server mode** that runs the MCP bridge directly.

> **Precedence:** CLI flags always override values from `codexify.config.json`. A missing config file is tolerated; built-in defaults are used and the startup banner says so.

---

## `codexify` (server mode)

Running with no subcommand starts the MCP bridge server. This is the mode ChatGPT connects to.

```bash
codexify --work-dir /path/to/your/project
```

### Server flags

| Flag | Required | Default | What it does |
|------|----------|---------|--------------|
| `--work-dir <DIR>` | Conditional | `workDir` | The project directory. With `--multi-project` (or `projects list`) it becomes an **access root** instead of the active project. Required only when the selected config does not set `workDir`. |
| `--multi-project` | No | Disabled | Turn `--work-dir` into an access root: each ChatGPT conversation binds once to a project beneath it. Other clients fall back to a transport-session binding. See **[[Multi-Project Mode]]**. |
| `--worktree-mode <MODE>` | No | `auto` | Worktree policy in multi-project mode: `auto`, `always`, or `never`. See **[[Worktree Isolation]]**. |
| `--worktree-root <DIR>` | No | Codex worktree location | Parent directory for managed conversation worktrees. |
| `--project-clone-dir <DIR>` | No | Multi-project access root | Directory where `set_project_root` clones requested Git repositories that have no matching local checkout. It must resolve inside the access root. |
| `--port <PORT>` | No | `3000` | Server port (legacy/external mode). Native tunnel mode binds loopback regardless. |
| `--api-key <KEY>` | No | — | Require `Authorization: Bearer <key>` on all requests except `/health`. **Cannot** be combined with native tunnel mode (which owns its own token). |
| `--config <PATH>` | No | `CODEXIFY_CONFIG`, then `~/.codexify/codexify.config.json` | Explicit config file path (highest priority). Relative paths resolve from the startup directory; tolerated if missing. See **config discovery** below. |
| `--codex-cli` | No | Auto when available | *Require* successful Codex CLI-backed MCP discovery. Without it, a discovery failure is only a warning and direct `config.toml` parsing remains the fallback. |
| `-v`, `--verbose` | No | Info logs | Enable debug diagnostics; repeat (`-vv`) for trace. `--log-tool-calls` is an alias. See **[[Audit Logging]]**. |
| `--log-tool-payloads [MODE]` | No | `off`; bare flag means `all` | Log bounded, redacted tool payload previews through tracing. `MODE` is `off`, `requests`, `responses`, or `all`. Applies to native and bridged tools. |
| `--tool-log-level <LEVEL>` | No | `info` | Severity for tool lifecycle/payload events: `trace`, `debug`, `info`, `warn`, or `error`. |
| `--tool-log-max-request-bytes <BYTES>` | No | `2048` | Request-preview byte budget; accepted range `64`–`65536`. |
| `--tool-log-max-response-bytes <BYTES>` | No | `4096` | Response-preview byte budget; accepted range `64`–`65536`. |
| `--tool-log-redact-env <NAME>` | No | — | Redact the current value of an environment variable from payload previews. Repeatable; values merge with config. |
| `--audit <FILE>` | No | Disabled | Append privacy-preserving tool-activity events to a JSONL file. `--audit-log` is an alias. |
| `--audit-command-preview` | No | Disabled | Add bounded, redacted previews of `exec_command` to the audit log. |
| `--audit-redact-env <NAME>` | No | — | Redact the current value of an env var from command previews. Repeatable. |
| `--openai-tunnel-id <ID>` | No | — | Existing OpenAI Secure MCP Tunnel ID; enables native tunnel mode. |
| `--openai-tunnel-api-key-ref <REF>` | No | `env:CONTROL_PLANE_API_KEY` | Runtime key reference: `env:NAME` or `file:/path`. Literal keys are rejected. |
| `--openai-tunnel-client <PATH>` | No | Managed pinned runtime | Use an explicit `tunnel-client` / `tunnel-client-runtime` binary instead of the managed one. |
| `--openai-tunnel-organization-id <ID>` | No | — | Optional OpenAI organization ID sent by the tunnel client. |

### Project root requirement

Codexify needs a project root from either `--work-dir` or the top-level `workDir` config key. In **single-project** mode that value is the project root; in **multi-project** mode it is the access boundary beneath which projects are selected. Background-service launches normally use `workDir` from the config. Nothing a structured filesystem tool does can escape the active project root (with one bounded, read-only exception for `AGENTS.md` discovery — see **[[Security Model]]**).

### Common invocations

```bash
# Simplest: single project, native tunnel configured in codexify.config.json
codexify --work-dir ~/code/myapp

# Many projects from one server
codexify --work-dir ~/code --multi-project

# Verbose diagnostics while debugging a connector
codexify -v --work-dir ~/code/myapp

# With an audit trail (safe subset by default)
codexify --work-dir ~/code/myapp --audit ~/.codexify/audit/tools.jsonl

# Native tunnel entirely from flags (no config file)
codexify --work-dir ~/code/myapp \
  --openai-tunnel-id tunnel_0123... \
  --openai-tunnel-api-key-ref env:CONTROL_PLANE_API_KEY
```

### Logging levels

The default tracing level is `info`.

- `-v` → `codexify=debug,rmcp=warn`: adds tool-start events, hashed conversation/project context, argument *field names*, duration, and output accounting — without dumping protocol traffic.
- `-vv` → `codexify=trace`, `rmcp` stays at `warn`: adds a fully redacted argument-shape summary.
- An explicit `RUST_LOG` env var overrides `-v`/`-vv` when you need protocol-level detail:

  ```bash
  RUST_LOG=codexify=trace,rmcp=warn codexify --work-dir ~/code/myapp
  ```

Payload logging is a separate opt-in from verbosity. It records bounded, redacted request/response previews and remains sensitive operational data; use `--log-tool-payloads` only when ordinary lifecycle diagnostics are insufficient. See **[[Audit Logging]]**.

---

## `codexify config`

Inspect or edit the selected JSON configuration without starting the server:

```bash
codexify config
codexify config path
codexify config get agentChat.enabled
codexify config set agentChat.enabled true
codexify config unset agentChat.notifications
codexify config edit
```

| Command | What it does |
|---------|--------------|
| `config` / `config get [KEY]` | Print the raw JSON document or one escaped dotted setting. |
| `config path` | Print the selected path without creating the file. |
| `config set KEY VALUE` | Store valid JSON as JSON, otherwise store a string. |
| `config unset KEY` | Remove one dotted setting. |
| `config edit` | Open a staging copy through `VISUAL`, `EDITOR`, or the platform default, then replace the source only when the result is a JSON object. |

Mutations preserve unrelated and unknown fields, refuse symlink/non-file targets, preserve existing permissions, and use atomic replacement; new Unix configs use mode `0600`. If the input uses an older schema, a mutation first applies the same schema migration as startup and saves a byte-for-byte backup. Printing, path lookup, validation, and `doctor` remain read-only. Escape literal dots and backslashes in dotted keys with a backslash.

---

## `codexify quickstart`

Interactive setup wizard. Configures project scope, native OpenAI tunnel credentials, the JSON config, and the ChatGPT developer-mode connector — and can start the server when done. See **[[Quick Start]]**.

| Flag | Default | What it does |
|------|---------|--------------|
| `--config <PATH>` | `CODEXIFY_CONFIG`, then `~/.codexify/codexify.config.json` | Which config file the wizard writes. By default it writes the user-level config (creating `~/.codexify/` if needed); pass `--config` or set `CODEXIFY_CONFIG` to write elsewhere. |
| `--work-dir <DIR>` | — | Initial value for the project-directory prompt. |

```bash
codexify quickstart
codexify quickstart --config ~/servers/codexify.config.json --work-dir ~/code/myapp
```

---

## `codexify doctor`

Run deterministic, read-only diagnostics against the selected installation/configuration without starting the MCP server or changing anything.

```bash
codexify doctor
codexify doctor --json
```

| Flag | Default | What it does |
|------|---------|--------------|
| `--json` | Off | Emit one stable machine-readable JSON document instead of the human report. |

The setup app's private `doctor` helper invokes the same diagnostic engine asynchronously and can hand warnings/failures back to ChatGPT through **Autofix**.

---

## `codexify projects list`

A **local diagnostic** for the project catalogue used in multi-project mode. It does **not** start the HTTP server, the tunnel, or any bridged MCP children — it just prints what would be selectable.

```bash
codexify projects list --work-dir /path/to/projects
codexify projects list --work-dir /path/to/projects --query "codexify"
codexify projects list --work-dir /path/to/projects --json
codexify projects list --work-dir /path/to/projects --show-skipped
```

| Flag | Default | What it does |
|------|---------|--------------|
| `--work-dir <DIR>` | `workDir` | The access root whose catalogue to enumerate. Required only when the selected config does not set `workDir`. |
| `--query <TEXT>` | — | Filter candidates by name, alias, description, or relative selector. |
| `--limit <N>` | `200` | Cap the number of results; accepted range `1`–`200`. |
| `--json` | Off | Emit machine-readable JSON. |
| `--show-skipped` | Off | Also print paths rejected as missing, untrusted, or outside the access root, plus merged duplicates. |

`--show-skipped` is deliberately **local-only**: normal CLI output and the `list_projects` tool expose only aggregate warnings, so an agent never learns absolute paths it cannot select.

---

## `codexify service …`

The release installers register a per-user service. These commands manage it directly:

| Command | What it does |
|---|---|
| `codexify service install` | Create/update the native per-user service using the selected config and start it. |
| `codexify service enable` | Enable and start an installed service. |
| `codexify service disable` | Stop and disable an installed service. |
| `codexify service logs` | Print the rotating service log. |
| `codexify service logs -f` | Follow the service log. |
| `codexify service remove` | Stop and remove the service definition. |

`service install` uses the normal config selection (`--config`, then `CODEXIFY_CONFIG`, then `~/.codexify/codexify.config.json`). The internal `service run` command is what the OS service manager launches; it is not the normal way to start Codexify manually. See **[[Installation]]**.

---

## See also

- **[[Configuration]]** — the `codexify.config.json` equivalents of these flags, and everything that has no flag.
- **[[Security Model]]** — what `--work-dir` and `--api-key` bound, and why unrestricted `exec_command` is not a sandbox.
- **[[Connecting to ChatGPT]]** — the `--openai-tunnel-*` flags in context.
- **[[Audit Logging]]** — ordinary diagnostics, opt-in payload previews, and the separate audit JSONL stream.
