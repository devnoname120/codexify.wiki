# Diagnostics and audit logging

Codexify has ordinary tracing diagnostics, bounded tool-payload previews, and a JSONL audit stream. They have different contents and destinations.

**New defaults differ from older releases:** debug metadata is enabled, tool payload mode is **`all`** at **Info**, and audit logging is enabled with redacted command previews. Existing explicit settings survive migration, so an upgraded installation can keep older choices.

## Defaults

| Surface | New default | Destination |
| --- | --- | --- |
| Tracing/lifecycle diagnostics | Info; `-v` adds debug and `-vv` trace | Foreground output or formatted service logs. |
| `toolLogging.mode` | `"all"` | Bounded request and response previews through tracing. |
| `toolLogging.level` | `"info"` | Tool lifecycle/payload severity. |
| `audit.enabled` | `true` | Append-only JSONL file. |
| `audit.includeCommandPreview` | `true` | Bounded redacted command preview in audit events. |

The default audit destination is `~/.codexify/projects/<access-root-name>-<hash>/audit.jsonl`. A path is chosen automatically when auditing is enabled and no `logFile` is supplied. **`audit.enabled: false` does not require a destination.** An explicit `--audit <FILE>` enables the requested destination for that launch.

## Turn payload logging or audit off

```json
{
  "toolLogging": { "mode": "off" },
  "audit": { "enabled": false }
}
```

To retain audit metadata but omit command previews:

```json
{
  "audit": { "enabled": true, "includeCommandPreview": false }
}
```

Apply the required service restart. `debug: false` is a separate setting; it is not a substitute for disabling payload or audit logging.

## Payload controls

```sh
codexify --work-dir /path/to/projects --log-tool-payloads=requests \
  --tool-log-max-request-bytes 8192 \
  --tool-log-redact-env PRIVATE_REPOSITORY_TOKEN
```

| Setting | Default | Range/meaning |
| --- | --- | --- |
| `toolLogging.mode` | `all` | `off`, `requests`, `responses`, `all`. |
| `toolLogging.level` | `info` | `trace`, `debug`, `info`, `warn`, `error`. |
| `maxRequestBytes` | `2048` | 64–65,536 bytes. |
| `maxResponseBytes` | `4096` | 64–65,536 bytes. |
| `redactEnv` | `[]` | Additional environment-variable values to redact. |

A bare `--log-tool-payloads` means `all`; `--log-tool-calls` is an alias for verbosity, not a separate payload switch. CLI byte/mode options override their configured fields; repeated redaction names merge with configuration.

Previews are bounded at a UTF-8 boundary and report truncation. Native and bridged calls include the resolved operation identity. Redaction covers configured credentials, secret-marked fields, resource capabilities, image data, native signed-file fields, and common secret forms. It cannot prove arbitrary source or output contains no unknown secret.

## Audit contents

The JSONL stream records run and call IDs, timestamps, hashed task/project identity, tool names, timings, argument shape, output sizes, and relevant worker/session metadata. Stage and worker events distinguish queue, filesystem, checkpoint, command-output, and upstream waits. Ordinary output/source text is not stored as the audit payload; the optional command preview is the important exception.

Command preview controls are `includeCommandPreview`, `commandPreviewMaxBytes` (**512**, range 1–16,384), and `redactEnv`. `--audit-command-preview` explicitly enables previews; `--audit-redact-env` adds redactions.

## File and operational safety

The file is private on Unix; unsafe symlinks/non-files and non-private existing targets are rejected. Enabled logging must open safely at startup. Later write errors are reported without rewriting a tool's result.

The audit is an operational record, **not a tamper-evident boundary**. Unrestricted same-user shell commands can find or change it. Keep logs out of project access roots and sanitize them before posting issues. Use a separately protected collector if independent evidence is required.

Read formatted server logs with `codexify service logs` or `codexify service logs -f`. `RUST_LOG` overrides the normal tracing filter; it does not turn off the separate audit stream.

See [Configuration](https://github.com/devnoname120/codexify/wiki/Configuration), [Security model](https://github.com/devnoname120/codexify/wiki/Security-Model), and [Troubleshooting](https://github.com/devnoname120/codexify/wiki/Troubleshooting).

---

Reviewed against **v2.3.9** on **22 October 2026**. Source: [src/config.rs](https://github.com/devnoname120/codexify/blob/v2.3.9/src/config.rs) · [src/audit.rs](https://github.com/devnoname120/codexify/blob/v2.3.9/src/audit.rs).
