# Bridging other MCP servers

Codexify aggregates local stdio and remote Streamable HTTP MCP servers. Their tools are available through the same connector with three exposure modes.

| Mode | Default for | Model-facing surface |
| --- | --- | --- |
| `catalog` | Servers automatically imported from Codex config or CLI/plugin discovery | Four shared search/schema/call tools; full definitions are disclosed on demand. |
| `direct` | Standalone entries declared only in `mcpServers` | Individual `<server>__<tool>` tools. |
| `gateway` | Explicit opt-in | One dispatcher plus a generated skill containing the function definitions. |

The upstream has its real delegated authority. Keep enabled servers and tools limited to what you intend to expose.

## Read-only Codex discovery

Codexify reads `$CODEX_HOME/config.toml` (normally `~/.codex/config.toml`) without rewriting it. It imports launch fields, HTTP/auth settings, enablement, timeouts, and tool filters. By default it also uses bounded `codex mcp list/get --json` discovery to include plugin-contributed servers.

If CLI enrichment is unavailable, startup normally continues with config-file imports and a warning. `--codex-cli` makes that step mandatory. `codexMcp.useCli: false` disables only CLI discovery; `codexMcp.enabled: false` disables auto-import while retaining explicit entries. These switches do not disable the separate project catalogue.

## Explicit entries

Local process:

```json
{
  "mcpServers": {
    "local-tools": {
      "command": "my-mcp-server",
      "args": ["--stdio"],
      "cwd": "/absolute/path/to/server",
      "mode": "catalog"
    }
  }
}
```

Remote HTTP:

```json
{
  "mcpServers": {
    "remote-docs": {
      "url": "https://mcp.example.com/mcp",
      "bearerTokenEnvVar": "REMOTE_MCP_TOKEN",
      "envHttpHeaders": { "X-Tenant": "REMOTE_MCP_TENANT" },
      "startupTimeoutSec": 20,
      "toolTimeoutSec": 60,
      "mode": "catalog"
    }
  }
}
```

Supply environment values to the actual service process. Do not configure both `bearerTokenEnvVar` and a separate Authorization header. Env-backed headers override matching static headers.

An explicit entry matching an imported raw server name is a field-by-field overlay. For example, `{ "mcpServers": { "existing-server": { "mode": "gateway" } } }` can change exposure without duplicating its launch credentials.

Supported options include `disabled`, `type`, `tools`, `disabledTools`, timeouts, and bounded `requestLimits`. Filters are applied before direct advertising or private indexing. Unsupported SSE/WebSocket upstream transports and interactive OAuth login are not implemented; supply supported stdio/Streamable HTTP access and available bearer/header credentials.

## Catalogue workflow

1. `mcp_list_sources` identifies available indexed servers.
2. `mcp_search_tools` finds relevant functions.
3. `mcp_get_tool` retrieves the exact definition and schema.
4. `mcp_call_tool` invokes the opaque source/tool IDs with `arguments`.

The model is not given raw server commands, environment secrets, routing URLs, or authentication headers. The server resolves IDs against the stored catalogue; unknown IDs and filtered tools fail rather than being reconstructed from model input.

Gateway mode exposes `{ "function": "name", "arguments": { ... } }` and a skill readable through `skills_read`. Direct mode retains the upstream's schema. All modes apply output limits and tool logging around dispatch.

## Resources and file materialization

With `artifactEgress.enabled` true, upstream `resource_link` results are rewritten to opaque, peer-bound Codexify capabilities. Reads are size/timeout bounded; references expire according to `referenceTtlMs` (five minutes by default) and `maxReferences` (64). These are not the durable disk snapshots used by native file export.

**File materialization is off by default.** Disabled egress means new upstream file-resource links are unavailable, while ordinary text and image tool content remains usable. Do not enable it just to read a small text result. See [Tools reference](https://github.com/devnoname120/codexify/wiki/Tools-Reference) and [Security model](https://github.com/devnoname120/codexify/wiki/Security-Model).

## Startup and troubleshooting

The startup banner and logs show each imported/explicit server, effective mode, tool counts, and failures. An optional failed upstream is skipped rather than making all native tools unavailable. Required discovery or invalid configuration can still fail startup.

After changing schema-affecting MCP settings, apply any required restart and refresh the ChatGPT connector. Verified browser automation detects a mismatched conversation schema and re-pairs a fresh physical ChatGPT conversation before normal sends, retries or renewals, preserving the logical task and pending messages. Use the generated full continuation prompt for a manual takeover. Settings tracks queued refresh progress. See [Troubleshooting](https://github.com/devnoname120/codexify/wiki/Troubleshooting) and [Audit logging](https://github.com/devnoname120/codexify/wiki/Audit-Logging).

---

Reviewed against **v2.3.24** on **29 October 2026**. Source: [src/bridge.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/bridge.rs) · [src/types.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/types.rs).
