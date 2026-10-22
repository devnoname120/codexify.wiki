# FAQ

## What is Codexify?

A local MCP service that gives a ChatGPT conversation programming tools on your machine. ChatGPT reasons; Codexify runs files, commands, Git, diffs, skills, and configured upstream tools. The private owner interface adds persistent chats and optional browser-assisted goals. See [Home](https://github.com/devnoname120/codexify/wiki/Home).

## Does it consume Codex quota or remove ChatGPT limits?

The ordinary ChatGPT Chat workflow does not start a Codex/Work agent. It still uses the selected ChatGPT model's allowance and is subject to OpenAI's account/service limits. Calling another metered service through a tool can incur that service's normal usage. There is no guaranteed unlimited model access.

## Is a particular paid plan sufficient?

Custom MCP plugin access and native tunnel permissions must both be available to the account/workspace. They are separate permissions, so an old fixed plan table is not a reliable setup prerequisite. Follow [Connecting to ChatGPT](https://github.com/devnoname120/codexify/wiki/Connecting-to-ChatGPT).

## Do I need Rust or Codex installed?

No Rust toolchain is needed for release binaries. Codex is optional: Codexify can read its existing user config for MCP/project/skill discovery and optionally use the CLI, but explicit configuration works without it. Source builds need Rust; see [Installation](https://github.com/devnoname120/codexify/wiki/Installation).

## Does it expose my computer publicly?

The recommended tunnel connection is outbound-only, with a local authenticated MCP listener. The owner interface is also loopback-only. External HTTP mode needs your own authenticated ingress. None of these replace OS isolation from a connector user who can run unrestricted commands. See [Security model](https://github.com/devnoname120/codexify/wiki/Security-Model).

## Can I switch projects in one conversation?

Yes, using the setup card's **Switch to another project**. The agent must read the new brief. Running commands stay in their original directory; pending messages retain their destinations. The legacy statement that every conversation must remain bound forever is obsolete. See [Workspace selection](https://github.com/devnoname120/codexify/wiki/Multi-Project-Mode).

## Can I create a worktree based on another worktree?

Yes. Choose **Worktrees → New from here**, or a validated registered base with the worktree choice enabled. The new checkout starts at that base's current commit, without copying its uncommitted files. Selecting the checkout name itself reuses it. See [Worktree isolation](https://github.com/devnoname120/codexify/wiki/Worktree-Isolation).

## How do I continue in a fresh ChatGPT conversation?

Use the generated full continuation prompt and `continue_task`. It transfers the existing task and retires its old physical owner. The legacy `resumePath` option only reuses the workspace; it does not transfer chat/process/diff ownership. See [Context and memory](https://github.com/devnoname120/codexify/wiki/Context-and-Memory).

## Where are the chat controls, and why does Return queue?

Run `codexify chat` for the private owner interface. Queue is the default mode; Steer is immediate. While the agent waits for your answer, Return and the modified Return send the answer directly. See [Agent chat](https://github.com/devnoname120/codexify/wiki/Agent-Chat).

## Are unread dots shared across browsers?

Yes. Owner read positions persist on the server. Your own messages, tool calls, and receipt changes do not create unread dots. This is distinct from the agent's read cursor.

## Why is file materialization unavailable?

It defaults off because ChatGPT may request confirmation for generated downloadable files. Ordinary chat attachments, inline text/images, and local inspection still work. Enable `artifactEgress.enabled` only when you want native exports and file-resource results, then apply the required restart/schema refresh. See [Tools reference](https://github.com/devnoname120/codexify/wiki/Tools-Reference).

## Why did an update leave older browser behavior?

The server and companion are separate installations/processes. An older protocol-compatible companion can remain running. Update the server, run `codexify browser install`, then Stop/Start browser in global settings. See [Installation](https://github.com/devnoname120/codexify/wiki/Installation).

## Why do retries reload an already-open ChatGPT conversation?

A known access/sign-in/no-composer failure needs a fresh load; healthy pages are reused. Rechecking the same failed document would fail forever. Auth/account checks still precede Send. See [Browser automation](https://github.com/devnoname120/codexify/wiki/Browser-Automation).

## Can I pause or dismiss retries?

Yes. Pause retries retains the error; Dismiss clears it and cancels retries. Global Automatic retries controls the policy immediately. The active goal and unsent user messages are not deleted. See [Browser automation](https://github.com/devnoname120/codexify/wiki/Browser-Automation).

## What do Thinking hours and achievements measure?

Thinking hours is the stats card label for estimated active time, not private reasoning or billed usage. Statistics supports Today/1 day through Lifetime; seven days is default. See [Analytics](https://github.com/devnoname120/codexify/wiki/Analytics).

## How many tools are available?

The v2.3.9 default registry has 47 model-visible native tools plus 15 app-only helpers before upstream imports. Materialization adds an export tool; disabled features, authorization, widgets, and MCP exposure change the surface. Use the live schema and [Tools reference](https://github.com/devnoname120/codexify/wiki/Tools-Reference), not the old single-project/multi-project counts.

## Why are there logs without an explicit audit filename?

New defaults enable audit, redacted command previews, and Info-level payload logging. The audit destination is chosen automatically. Existing explicit opt-outs survive upgrades. [Audit logging](https://github.com/devnoname120/codexify/wiki/Audit-Logging) shows how to disable each surface.

## Is Codexify an official OpenAI product?

No. It is an independent MIT-licensed project using MCP and the official tunnel runtime. The browser companion is an unofficial UI integration. [Report issues](https://github.com/devnoname120/codexify/issues) with sanitized diagnostics.

---

Reviewed against **v2.3.9** on **22 October 2026**. Source: [src/config.rs](https://github.com/devnoname120/codexify/blob/v2.3.9/src/config.rs) · [src/registry.rs](https://github.com/devnoname120/codexify/blob/v2.3.9/src/registry.rs).
