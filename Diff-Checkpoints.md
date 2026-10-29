# Diff checkpoints

`show_diff` presents either the task's full changes or changes since the last displayed checkpoint. Compatible ChatGPT hosts render a diff card when `uiWidgets` is enabled; the underlying checkpoint behavior also works without the card.

## Baselines

Codexify captures a **project-open** baseline before the first project-scoped work can change the checkout. **Last diff** tracks the most recent emitted snapshot when advancement is enabled.

| Argument | Default | Meaning |
| --- | --- | --- |
| `since` | `"last_diff"` | `"last_diff"` for incremental changes, or `"project_open"` for the task baseline. |
| `advance` | `true` | Advance only the private diff cursor after this snapshot. |
| `include_patch` | Tool-defined optional value | Request the bounded unified patch in component metadata; widgets disabled means no patch generation. |

The model gets a concise summary and warnings. Component-only metadata carries file records, counts, binary markers, rename sources, and a complete patch when it fits the limit. It is not added as a large model-visible structured result.

## What snapshots change

Git objects and a private temporary index are used. The real working tree, real index, commits, and branch are not reset or rewritten. A monorepo subproject's literal pathspec scopes its comparison; sibling changes do not enter its checkpoint.

With stable task/conversation identity the two refs live under:

```text
refs/codexify/diff/<project-hash>/<owner-hash>/project-open
refs/codexify/diff/<project-hash>/<owner-hash>/last-diff
```

They survive transport reconnects and server restarts. Generic transport-only clients use in-memory checkpoint scope. Older review-named checkpoint refs remain supported through compatibility handling.

## Limits and concurrency

`diff.maxPatchBytes` defaults to **4 MiB**. An oversized patch is omitted explicitly rather than returned as broken partial hunks; counts and warnings remain. Zero disables patch bodies. `diff.commandTimeoutMs` defaults to **30 seconds** and bounds checkpoint initialization, lock waits, and Git helper work.

Mutations and diff snapshots for the same owner/workspace are serialized at the required checkpoint boundaries. Read-only polling does not hold those mutation locks through command-output waits. A resident process can continue editing after its initiating tool call returns, so a diff remains a point-in-time snapshot.

If checkpoint capture fails in a Git checkout, mutations fail rather than proceed with a silently lost baseline. Non-Git workspaces remain usable without Git diffs.

## UI and continuation

The diff card updates when `show_diff` completes; it is not a live filesystem watcher. `uiWidgets: false` omits the built-in component and its metadata while preserving summary/checkpoint behavior.

A full `continue_task` handoff transfers the task's checkpoint ownership. Legacy workspace-only `resumePath` does not: a separate task establishes separate checkpoints even if it uses the same files. Workspace switches acknowledge the new project's instructions and scope before further work.

Inspect refs read-only with:

```sh
git for-each-ref refs/codexify/diff/
```

Do not remove checkpoint refs as a normal way to switch or continue a task. See [Context and memory](https://github.com/devnoname120/codexify/wiki/Context-and-Memory) and [Worktree isolation](https://github.com/devnoname120/codexify/wiki/Worktree-Isolation).

---

Reviewed against **v2.3.24** on **29 October 2026**. Source: [src/diff.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/diff.rs) · [src/tools/show_diff.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/tools/show_diff.rs).
