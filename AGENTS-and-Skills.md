# AGENTS.md and skills

`AGENTS.md` records project conventions; a `SKILL.md` package describes a reusable workflow. Codexify includes their discoverable instructions in the brief and exposes tools to read them. These are model instructions, not an OS security boundary.

## Project instructions

**The selected workspace is the discovery boundary in v2.3.24. Codexify does not scan its parents for project instructions.** This replaces the older wiki's description of walking to an ancestor `.git` root.

Within the selected directory, precedence is:

1. `AGENTS.override.md`;
2. `AGENTS.md`;
3. the configured `projectDoc.fallbackFilenames`.

The first matching document is read under a **32 KiB** default byte budget. `projectDoc.maxBytes: 0` disables loading. Whitespace-only content is omitted; truncation is reported. `get_project_doc` includes the source paths and truncation flags, and `get_agent_brief` combines the result with environment, state, and skills.

`projectDoc.rootMarkers` remains accepted for compatibility, but the current workspace-scoped discovery does not use it to walk outside the selection. If a monorepo subproject needs root-level conventions, put the applicable instructions in that selected workspace or arrange an intentional local convention.

After a workspace switch the agent must read the new brief before project operations. Editing instructions does not rewrite an already-delivered model context; request a fresh brief when the change matters.

## Skill packages

A package normally contains:

```text
.agents/skills/release/
  SKILL.md
  references/versioning.md
  scripts/release.sh
```

```markdown
---
name: release
description: Validate, version, and publish this project's releases
---

Read references/versioning.md, run the documented checks, and follow the
project's release procedure. Ask before any action the user has not authorized.
```

The description tells the model when the package applies. The body and supporting files are loaded only when needed.

## Discovery and precedence

| Scope | Current sources |
| --- | --- |
| Project | `.agents/skills` and `.codex/skills` under the selected workspace. |
| User | `~/.agents/skills` and `~/.codex/skills`, unless `skills.dirs` replaces the user roots. |
| Plugin | Enabled installed Codex plugin packages and generated MCP gateway skills. |
| Claude compatibility | `.claude/skills` and Claude plugin skills only when `experimental.claudeSkills` is true. |

Project names take precedence over user names; shadowing and malformed skills are reported. Plugin skills use names such as `plugin:skill`. Discovery reads configured Codex plugin manifests and enablement rules rather than assuming every cache directory is active.

`skills.enabled` defaults true. `skills.includePlugins` normally defaults true, but specifying explicit `skills.dirs` disables plugin discovery unless `includePlugins: true` is also explicit. Enabling Claude compatibility is independent of ordinary Codex skills.

## Read instructions and supporting files

`skills_list` gives the catalogue. `skills_read` reads the selected package; pass its relative `resource` to read a reference, script, or asset inside that package. This works for user/plugin packages outside the workspace, where ordinary `read_file` is not authorized. Traversal outside the discovered skill package is rejected.

Discovery is refreshed for new sessions and fresh brief/catalogue reads as applicable. A skill describing an external tool does not itself install or authenticate that tool.

See [Configuration](https://github.com/devnoname120/codexify/wiki/Configuration), [Tools reference](https://github.com/devnoname120/codexify/wiki/Tools-Reference), and [Bridging MCP servers](https://github.com/devnoname120/codexify/wiki/Bridging-MCP-Servers).

---

Reviewed against **v2.3.24** on **29 October 2026**. Source: [src/project_doc.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/project_doc.rs) · [src/skills.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/skills.rs).
