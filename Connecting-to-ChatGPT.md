# Connecting to ChatGPT

The recommended connection is an **OpenAI Secure MCP Tunnel**. Codexify's MCP listener stays on loopback; the managed tunnel client makes the outbound connection. The optional browser companion is a different component: it drives ChatGPT's composer for offline continuation, not MCP transport.

## Access and permissions

ChatGPT custom-MCP access and Platform tunnel permissions are separate. Tunnel creation needs **Tunnels Read + Manage**; the runtime principal and app creator selecting a tunnel need **Tunnels Read + Use**. Associate the tunnel with the intended ChatGPT workspace as well as the relevant Platform organization. A workspace administrator may need to enable custom servers. See the [official Secure MCP Tunnel guide](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels).

Avoid relying on old plan-specific availability claims. The account's current permissions and security policy determine access.

## Guided connection

Run `codexify quickstart`. It prints the relevant Platform and ChatGPT links, asks for the tunnel ID and runtime key, writes a private key file, and saves only its `file:` reference in configuration. It preserves unrelated settings and asks for the actual connector name.

The current ChatGPT flow is **Plugins → plus → Add custom MCP server**. Name it, choose **Tunnel** under Connection, select or paste the tunnel ID, configure authentication, create the plugin, and install it. Select the installed plugin with `@` in a conversation. ChatGPT's tool-details page also provides tool toggles and refresh. These host controls can change; see [OpenAI's custom MCP instructions](https://developers.openai.com/api/docs/guides/custom-mcp-server).

For Codexify's native tunnel connection, choose **No authentication** at the ChatGPT server-auth layer: Codexify supplies its private per-process bearer on the tunnel's local HTTP hop. This does not disable Platform tunnel authorization or the optional conversation gate.

## Manual native tunnel

```json
{
  "workDir": "/absolute/path/to/projects",
  "openaiTunnel": {
    "tunnelId": "tunnel_REPLACE_WITH_YOUR_ID",
    "apiKeyRef": "file:/absolute/private/path/tunnel-key"
  }
}
```

Use a restricted runtime key. `apiKeyRef` accepts `env:NAME` or `file:/path`, not a literal key. The runtime client is downloaded from the pinned official release, checksum-verified, and supervised. Ready means both its local readiness check and control-plane health succeeded. `openaiTunnel.clientPath` selects an existing compatible official client instead.

To serve several accounts/workspaces from one process, use **`openaiTunnels`** with a separate tunnel/key-reference object per connection. It cannot be combined with `openaiTunnel` or tunnel CLI overrides. All these connections share the service account's tools and project access; they are not independent sandboxes. Schema-refresh tracking is scoped per tunnel.

## Optional per-conversation gate

`conversationAuthToken` is an optional 64-character lowercase hexadecimal secret. When configured, ordinary tools and the brief stay unavailable until that conversation authorizes:

```text
To use this connector in a chat, call its setup tool once with ref [REF].
```

Replace `[REF]` privately with the exact configured value. It is a credential despite the `ref` name. Quickstart preserves an existing gate but does not create one automatically. Grants survive reconnects and restarts for stable ChatGPT conversation identities; rotating the configured token invalidates them. Generic clients receive transport-scoped grants. See [Security model](https://github.com/devnoname120/codexify/wiki/Security-Model).

## Select the project and load its instructions

The setup card offers local projects, Git URLs, registered worktrees, and scratch. The `list_projects` and `set_project_root` tools are available regardless of the legacy multi-project switch. After a selection or switch, call `get_agent_brief` before project operations. See [Workspace selection](https://github.com/devnoname120/codexify/wiki/Multi-Project-Mode).

A useful opening request is:

```text
Call get_agent_brief and follow it for the rest of this chat.
Task: explain the project structure without modifying files.
```

## Refreshing tools and continuing a task

Server, connector schema, and conversation schema are separate states:

- A server upgrade or schema-affecting setting can require connector refresh.
- A refreshed connector can still leave an existing conversation with its older tool schema.
- Initialization, opening settings, and widget polling do not prove a refresh; a fresh `tools/list` observation does.

Settings queue schema refresh after a ten-second debounce. Changes requiring restart wait until **Restart Codexify** applies them. The companion owns its existing shared window from refresh preparation through completion and restoration; subscription checks, model discovery and sends wait rather than navigating it away or opening another tab. The interface shows queued, active, or completed refresh state. Manual host settings remain available if automatic refresh cannot run.

Verified browser automation stores the connector schema with its conversation metadata and automatically creates/re-pairs a fresh ChatGPT conversation before a send, retry or renewal when the old conversation has another schema. Conversation-length limits also trigger replacement. The logical task, workspace, goal and pending messages are kept, and a normal prompt waits for verified current-schema pairing.

For manual takeover, use **Prepare handoff** and its copied continuation prompt. New prompts use the one-time **`continue_task`** token to transfer the existing task, transcript, workspace, and owned process/diff state; the old ChatGPT conversation becomes read-only for that task. Complete any normal `setup` gate first. Do not replace this with an ordinary project selection. [Context and memory](https://github.com/devnoname120/codexify/wiki/Context-and-Memory) explains the full handoff and the narrower legacy `resumePath` option.

## External HTTPS connection

Without a native tunnel, Codexify's MCP listener uses the external/local HTTP mode. Protect it with an authenticated HTTPS proxy and use its `/mcp` URL in the host. `apiKey`/`--api-key` can protect MCP clients that support a static bearer, but is not interchangeable with ChatGPT OAuth. ChatGPT cannot simply present an arbitrary custom API key; see [OpenAI's authentication guide](https://developers.openai.com/plugins/build/auth).

Do not combine `apiKey` with native tunnel configuration. Do not expose the external listener using URL secrecy alone. See [Security model](https://github.com/devnoname120/codexify/wiki/Security-Model) for the trust boundary and host allowlist.

---

Reviewed against **v2.3.24** on **29 October 2026**. Source: [src/openai_tunnel.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/openai_tunnel.rs) · [src/conversation_auth.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/conversation_auth.rs).
