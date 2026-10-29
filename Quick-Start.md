# Quick start

## 1. Install

macOS/Linux:

```sh
curl -q -fsSL https://codexify.dev/install.sh | sh
```

Windows PowerShell:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://codexify.dev/install.ps1 | iex"
```

Open a new terminal, then run:

```sh
codexify quickstart
```

The wizard asks for your project access root, guides you through the native tunnel and runtime key, saves the configuration, and installs or restarts the background service. It prints the current ChatGPT connection instructions. See [Installation](https://github.com/devnoname120/codexify/wiki/Installation) for manual and source installs and [Connecting to ChatGPT](https://github.com/devnoname120/codexify/wiki/Connecting-to-ChatGPT) for account/tunnel permissions.

## 2. Connect the plugin

Create and install the custom MCP plugin using the tunnel selected by quickstart. Keep the Codexify service running. Use a regular ChatGPT **Chat** with the plugin selected; this workflow does not start a Codex or Work agent.

If you configured `conversationAuthToken`, follow the printed instruction to call `setup` with the exact `ref` before other tools. Do not post that value in issues or screenshots.

## 3. Select a workspace

Use the setup card to choose a project, an existing worktree, a Git URL, or **Chat without a project**. An ordinary greeting does not select scratch automatically. The worktree checkbox controls whether a new checkout is created. In standalone New chat, **New project** creates a folder under the configured access root; ordinary folders and Git repositories without commits are used directly when a worktree is unavailable. Cloning/copying/preparation shows live progress.

Start with a read-only request:

```text
Call get_agent_brief and follow the project's instructions.
Explain how this project is organized. Do not change any files.
```

Then ask for a concrete task:

```text
Fix the failing test, run it again, and show me the diff. Do not commit yet.
```

Use **Switch to another project** in setup when needed; the agent must reload the new brief before resuming project work. See [Workspace selection](https://github.com/devnoname120/codexify/wiki/Multi-Project-Mode) and [Worktree isolation](https://github.com/devnoname120/codexify/wiki/Worktree-Isolation).

## 4. Open agent chat

Agent chat is enabled by default. Run this on the service computer:

```sh
codexify chat
```

Open the printed private URL. Do not share it: its fragment is an access credential. The interface lists persisted chats, messages, attachments, receipts, goals, settings, and statistics. The default listener is `127.0.0.1:3120`, separate from the MCP tunnel.

Messages default to **Queue**. When the agent asks for an answer, Return sends your answer immediately. Shift+Return inserts a newline; Cmd+Return on macOS or Ctrl+Return elsewhere uses the other send mode for one message. Hold the send button to choose Steer or Queue for a single message. See [Agent chat and goals](https://github.com/devnoname120/codexify/wiki/Agent-Chat).

## 5. Optional offline continuation

For automatic sends to an offline ChatGPT conversation:

```sh
codexify browser install
codexify browser login
codexify browser status
```

Set the **exact plugin/connector name** in global Browser settings, pair the intended ChatGPT conversation URL, and complete its verification call. Automation is configured on by default, but requires the installed, signed-in companion and verified pairing to work. ChatGPT Project placement is optional.

While the agent is online, messages use the normal chat tools. When it becomes offline, pending messages or an active goal can use the shared browser queue. See [Browser automation](https://github.com/devnoname120/codexify/wiki/Browser-Automation) for pairing, retries, and their limits.

## 6. Check the installation

```sh
codexify service status
codexify doctor
codexify browser status
```

The last command is relevant only if using the companion. [Troubleshooting](https://github.com/devnoname120/codexify/wiki/Troubleshooting) separates service, tunnel, startup, sign-in, pairing, connector-schema, and conversation errors.

---

Reviewed against **v2.3.24** on **29 October 2026**. Source: [src/quickstart.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/quickstart.rs) · [src/owner_chat.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/owner_chat.rs).
