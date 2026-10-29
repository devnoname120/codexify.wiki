# Worktree isolation

Managed Git worktrees let conversations edit independent checkouts of the same repository. They isolate files, not OS permissions. Non-Git projects and private scratch workspaces do not gain Git worktrees.

## Policy and explicit choice

| `worktrees.mode` | When `createWorktree` is omitted |
| --- | --- |
| `auto` (default) | The first ordinary assignment can use the source checkout; later assignments to the same logical project receive a detached managed worktree. |
| `always` | Create a managed worktree for each ordinary assignment. |
| `never` | Reuse the selected source checkout without creating a managed worktree. |

`set_project_root` with `path` can pass `createWorktree: true` or `false` for that selection. This does not rewrite the configured policy. The setup checkbox starts checked for `auto`/`always` and unchecked for `never`; its explicit value overrides the omitted-argument policy. Choosing a listed existing checkout reuses it directly.

For an exact GitHub branch/PR/commit selection, `createWorktree: false` is accepted only if the source checkout is already at the requested commit. Codexify does not reset it to make the selection fit.

Standalone **New chat** uses non-Git folders and repositories without commits directly when a worktree is unavailable. Creating a project folder does not implicitly initialize or commit a repository. The Projects sidebar groups linked worktrees under their base project while preserving each chat's actual path.

## Reuse, copy from a commit, or continue a task

| Choice | Result |
| --- | --- |
| **Worktrees → checkout name** | Reuse that checkout, including its dirty files. |
| **Worktrees → New from here** | Create a fresh worktree at that checkout's current commit. Uncommitted changes are not copied. |
| Full continuation prompt / `continue_task` | Transfer ownership of the existing task and exact workspace to a new ChatGPT conversation. |
| Legacy `set_project_root.resumePath` | Reuse an exact recorded workspace only; no transfer of chat, diff, or command ownership. |

A pasted standard linked-worktree path can be used as a base outside the access root only when its Git registration and backlink validate against an authorized source project. The base commit is pinned; Codexify does not replace it with a refreshed upstream commit.

Reusing a checkout or using `resumePath` can leave multiple conversations with access to the same files. Use separate worktrees for independent concurrent edits.

## Identity and placement

A logical project is identified by Git's common directory plus the selected path relative to the Git root. Linked worktrees of one repository are recognized together; separate monorepo subprojects remain distinct.

Placement is selected by explicit `--worktree-root`, configuration, and inherited Codex Desktop worktree settings. Without an override, the root normally falls under `$CODEX_HOME/worktrees` (usually `~/.codex/worktrees`). The Settings UI shows the effective path. Worktree and clone roots are separate: `projectCloneDir` remains inside the project access root.

## Upstream refresh

`worktrees.upstreamRefreshMode` defaults to **`best-effort`**, with native Codex Desktop preferences used when present. `never` disables refresh. A best-effort fetch failure does not by itself prevent ordinary worktree creation. Explicit **New from here** bases retain their pinned commit rather than substituting an upstream target.

## Cleanup

Startup cleanup defaults to enabled and retains the newest **15 unreferenced** managed worktrees. It skips dirty worktrees and checkouts still referenced by a binding. Switching a conversation retains prior workspace records; a full task handoff transfers responsibility without deleting its checkout.

Do not manually delete binding files as a normal workspace-switch procedure. Use the UI. Removing or repairing internal records is an administrative recovery operation and can change cleanup eligibility.

## Setup scripts

`worktrees.allowSetupScript` defaults to **false**. Enabling it allows a configured Codex environment setup script to run an arbitrary command during creation, outside the ordinary `exec_command` tool path. Source repository Git configuration can influence that environment/script choice. Enable it only for trusted projects where you intend this execution.

```json
{
  "worktrees": {
    "mode": "auto",
    "upstreamRefreshMode": "best-effort",
    "autoCleanupEnabled": true,
    "keepCount": 15,
    "allowSetupScript": false
  }
}
```

See [Workspace selection](https://github.com/devnoname120/codexify/wiki/Multi-Project-Mode), [Diff checkpoints](https://github.com/devnoname120/codexify/wiki/Diff-Checkpoints), and [Security model](https://github.com/devnoname120/codexify/wiki/Security-Model).

---

Reviewed against **v2.3.24** on **29 October 2026**. Source: [src/worktrees.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/worktrees.rs) · [src/project_bindings.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/project_bindings.rs).
