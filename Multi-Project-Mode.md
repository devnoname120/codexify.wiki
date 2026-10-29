# Workspace selection and multi-project mode

Every conversation can select a project, worktree, or private scratch workspace. The legacy `multiProject` key and `--multi-project` flag are accepted for compatibility, but cannot turn selection off in v2.3.24. The historical page URL is retained so existing links still work.

`workDir` / `--work-dir` is the **access root** for ordinary project selection. One service can handle several projects and conversations.

```json
{
  "workDir": "/absolute/path/to/projects",
  "worktrees": { "mode": "auto" }
}
```

## Choosing a workspace

The setup card offers:

- Searchable local projects, with a **Worktrees** action for each project.
- A project path or supported Git repository/PR/branch/commit URL.
- In standalone **New chat**, **New project** creates and selects a new folder directly under the configured access root. Existing names and path separators are rejected; it does not create a Git commit.
- **Create a worktree for the selected project**.
- **Chat without a project** for an explicitly requested scratch workspace.

`list_projects` searches candidates without selecting one or reading their source files. If several match, ask the user which one to use. A greeting or vague request leaves selection open; `chat_await` can wait for a choice without selecting scratch.

Tool examples:

```json
{ "path": "my-app", "createWorktree": true }
```

```json
{ "withoutProject": true }
```

Pass one of these objects to `set_project_root`, then call `get_agent_brief`. Ordinary paths must canonicalize inside the configured access root. Arbitrary outside paths, traversal, and symlink escapes are rejected.

Standalone **New chat** also accepts ordinary non-Git folders and repositories with `git init` but no commit. They are used directly when a Git worktree cannot be created. Cloning, copying, worktree preparation and new-chat creation show progress text/bars, elapsed time and the latest update.

In the Projects sidebar, linked worktrees are grouped under their base project; the chat header still identifies its actual workspace.

## Git URLs

Provider-independent HTTPS/SSH repository URLs work with or without `.git`, including supported SCP-style SSH forms. For a suffixless candidate, Codexify probes it with Git and retries with `.git` appended if the first probe fails; an arbitrary web page is not accepted merely because it looks like a URL. GitHub also supports branch URLs, pull-request URLs, and full-40-hex commit URLs.

A unique matching local checkout is reused when possible; otherwise cloning uses `projectCloneDir`, which must stay inside the access root. An exact requested GitHub target is fetched and verified. Codexify does not reset an unrelated source checkout to satisfy it: a managed worktree can hold the target, or a no-worktree selection must already match it. Multiple matching checkouts are an ambiguity, not permission to pick one.

Credential-bearing HTTPS URLs, plain HTTP, `file://`, `git://`, and arbitrary transports are rejected. SSH access uses the service account's configured Git/SSH environment.

## Existing worktrees and new worktrees from them

**Worktrees** lists registered Git checkouts, branches, paths, and recorded last use. Choosing a checkout reuses its existing files and uncommitted changes. **New from here** instead creates a fresh managed worktree at that checkout's current commit; uncommitted changes remain in the base checkout and are not copied.

A registered linked-worktree path outside the access root can be used only after its Git registration/backlink is validated against an authorized source project. This is not general permission to select outside directories. See [Worktree isolation](https://github.com/devnoname120/codexify/wiki/Worktree-Isolation).

## Switching an existing conversation

Use **Switch to another project** in the setup card. It is an explicit user action scoped to the displayed workspace; a stale card cannot switch a different current selection.

The old binding is retained under `previous-workspaces`. Files, scratch directories, and existing commands are not deleted. Running commands keep their original working directory. Pending or uncertain messages retain their original destination and request ID; they are not redirected to the new workspace.

After the switch, project operations are blocked until the agent calls `get_agent_brief`. The `workspace_changed` notice tells it to reload the new environment, AGENTS.md, skills, and saved state. A pending `chat_await` wakes for the switch. This works with agent chat disabled too.

`set_project_root` itself still does not silently repoint an already-selected workspace; use the explicit switch action first. Repeating the same selection is idempotent.

## Scratch workspaces

**Chat without a project** creates a private persistent workspace outside the project access root. It supports files, commands, notes, and instructions without a repository. A stable ChatGPT conversation recovers its binding across reconnects and restarts. Generic transports receive private scratch contents that remain on disk, but their binding is transport-scoped and is not automatically reattached later.

Scratch is not a sandbox: commands still run as the service account. An explicit workspace switch can later select a real project.

## Catalogue providers

Candidates come from Codex's user-level `[projects]` trust table and optional `projectCatalog.entries`. Entries can supply `path`, `name`, `aliases`, and `description`. Native candidates are trusted-only by default. Every candidate still needs a valid authorized path; Codex trust does not grant access outside the root.

The catalogue is read live. Project-local Codex config is not scanned to build it, and rejected paths are omitted from model-facing results. Local diagnostics can show skipped paths:

```sh
codexify projects list --work-dir /path/to/projects --query app
codexify projects list --work-dir /path/to/projects --show-skipped
```

## Continuing instead of switching

A full handoff uses `continue_task` to transfer the existing task to a new physical ChatGPT conversation. It preserves task history and ownership rather than just selecting another checkout. Legacy `resumePath` reuses only an exact previously authorized workspace and does not transfer the full task. See [Context and memory](https://github.com/devnoname120/codexify/wiki/Context-and-Memory).

Bindings and worktrees provide logical organization. Shell commands remain unrestricted; see [Security model](https://github.com/devnoname120/codexify/wiki/Security-Model).

---

Reviewed against **v2.3.24** on **29 October 2026**. Source: [src/project_bindings.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/project_bindings.rs) · [src/tools/workspace_ui.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/tools/workspace_ui.rs).
