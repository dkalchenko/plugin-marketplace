# Plugin Marketplace

Independently installable Claude Code and Codex plugins for `dkalchenko/plugin-marketplace`. Registering the marketplace makes plugins discoverable; install the ones you want.

| Plugin | Skills | Install selector |
| --- | --- | --- |
| Code Architecture | [Unity feature boundaries](plugins/code-architecture/skills/dkalchenko-unity-code-architecture/SKILL.md), [stale code removal](plugins/code-architecture/skills/dkalchenko-stale-code-removal/SKILL.md) | `code-architecture@plugin-marketplace` |
| Project Architecture | Unity [file placement](plugins/project-architecture/skills/dkalchenko-unity-file-placement/SKILL.md), [file naming](plugins/project-architecture/skills/dkalchenko-unity-file-naming/SKILL.md), [assemblies](plugins/project-architecture/skills/dkalchenko-unity-assemblies/SKILL.md), [stale file removal](plugins/project-architecture/skills/dkalchenko-unity-stale-files/SKILL.md) | `project-architecture@plugin-marketplace` |
| Code Style | [C# naming and formatting](plugins/code-style/skills/dkalchenko-dotnet-code-style/SKILL.md), with project conventions taking precedence | `code-style@plugin-marketplace` |
| Git Repository | [Commit task changes](plugins/git-repository/skills/dkalchenko-git-commit/SKILL.md), [create local branches](plugins/git-repository/skills/dkalchenko-git-branch/SKILL.md), [push existing commits](plugins/git-repository/skills/dkalchenko-git-push/SKILL.md) | `git-repository@plugin-marketplace` |
| GitHub | [Create a pull request](plugins/github/skills/dkalchenko-github-pull-request-creation/SKILL.md), [resolve review comments](plugins/github/skills/dkalchenko-github-pull-request-comments-resolve/SKILL.md) | `github@plugin-marketplace` |
| User Prompt Handling | [Confirm coding intent and review proposed corrections](plugins/user-prompt-handling/skills/dkalchenko-code-generating-prompt-handling/SKILL.md) before implementation | `user-prompt-handling@plugin-marketplace` |

Code Architecture owns logical responsibilities; Project Architecture owns file and assembly organization. Their cleanup skills address different evidence: symbol reachability versus whole-file and Unity asset references. Plugins remain independently installable.

Both hosts use the same plugin folders and skills; each has its own catalog and manifests.

## Install or refresh in Claude Code

Register the published marketplace, or use `.` instead of the repository name to register a local checkout from its root:

```powershell
claude plugin marketplace add dkalchenko/plugin-marketplace
```

Install a plugin using its selector from the table, for example:

```powershell
claude plugin install git-repository@plugin-marketplace
```

The same commands work inside a session as `/plugin marketplace add` and `/plugin install`. After published changes, refresh the marketplace and the installed plugin, then restart Claude Code:

```powershell
claude plugin marketplace update plugin-marketplace
claude plugin update git-repository@plugin-marketplace
```

Claude Code discovers skills from enabled plugins itself, so it does not need the routing reminders below.

## Install or refresh in Codex

Requirements: a Codex CLI supporting `codex plugin marketplace` and `codex plugin add`, plus Git with access to the repository. Node.js is needed for source validation and optional reminders; the reminder installer requires PowerShell 7.

Register the published marketplace using HTTPS:

```powershell
codex plugin marketplace add dkalchenko/plugin-marketplace
```

Or use SSH:

```powershell
codex plugin marketplace add "ssh://git@github.com/dkalchenko/plugin-marketplace.git"
```

For local development, register the checkout instead, from its root:

```powershell
codex plugin marketplace add .
```

Install a plugin using its selector from the table, for example:

```powershell
codex plugin add git-repository@plugin-marketplace
```

After published changes, refresh the marketplace and the installed plugin:

```powershell
codex plugin marketplace upgrade plugin-marketplace
codex plugin add git-repository@plugin-marketplace
```

Refresh or restart the Codex host to load updated plugins. Editing marketplace source alone does not update installed copies. This local Codex marketplace is separate from the public ChatGPT plugin directory.

## Optional AGENTS routing reminders (Codex only)

The [installer](global-reminders/install.ps1) copies the reminder hook and [routing helper](global-reminders/skills/dkalchenko-manage-agents/SKILL.md) into the user's Codex home. It merges SessionStart, UserPromptSubmit, PreToolUse, and SubagentStart events into `hooks.json`, preserving unrelated hooks and backing up existing configuration. It does not grant hook trust.

Run from the repository root in PowerShell 7:

```powershell
./global-reminders/install.ps1
```

The installer uses `CODEX_HOME`, or `~/.codex` when unset. For another home, use `-TargetCodexHome <directory>` and launch Codex with the same `CODEX_HOME`. Restart Codex and review/trust the four hooks. Rerun the installer after changing the user-level hook or helper source.

The hooks inspect workspace/ancestor `AGENTS.md` decisions and remind the assistant to check more specific instructions. They do not edit routing. The helper:

- Asks once before first-time setup and records acceptance or the disclosed decline.
- After acceptance, synchronizes the managed block at session start and before new prompts, using verified enabled skills from this marketplace only.
- Preserves handwritten instructions, skips unchanged writes, and never treats a partial or stale inventory as evidence of disablement.
- Honors refusals to write `AGENTS.md`; those cannot persist to later chats without a file.

For enabled routing, `SessionStart` records a quiet baseline and `UserPromptSubmit` compares the current enabled `plugin-marketplace` skills with that chat's previous snapshot. The hook queries the local Codex app-server's `skills/list` API with `forceReload`, using the workspace configuration and verified plugin IDs. It tracks each skill's declared and resolved path, plugin version, and SHA-256 file hashes. Hashes cover the entire skill directory, including references, and recursively linked Markdown files inside the supplying plugin. Remote links and files outside that plugin are not read.

When a version, path, or file changes, the next prompt receives a notice such as:

> code-style@plugin-marketplace: code-style:dkalchenko-dotnet-code-style changed from "0.3.1" to "0.3.2". Re-read its current SKILL.md and references before applying its rules.

The actual notice includes the current absolute skill path. New or removed enabled skills also produce a notice. Unchanged prompts produce no skill-change notice, and tool/subagent hooks do not consume changes. Resuming or compacting an existing chat preserves pending changes for the next user prompt. Existing routing reminders still run as before.

Snapshots contain only paths, versions, and hashes under `<CODEX_HOME>/state/dkalchenko-skill-routing/<hashed-session-id>/<hashed-workspace>.json`. Each chat and workspace has independent state; deleting a snapshot resets its baseline. The hook keeps the last good snapshot on inventory or file errors, logs a diagnostic to stderr, and allows the prompt to proceed. A failed or incomplete inventory is never treated as removal. Snapshot reads are limited to 2,000 files and 32 MiB per skill.

Change tracking requires a local `codex` executable supporting `app-server` and `skills/list` with `enabled` and `pluginId` metadata. Set `DKALCHENKO_CODEX_BIN` to an executable path if it is not on `PATH`. The inventory request has a three-second timeout within the existing five-second hook timeout. It starts an inventory-only app-server process, without creating a chat or running a model. This local inventory can differ from a desktop/cloud host or session-specific overrides; the assistant must reconcile such differences with its current host inventory. Updating source alone still does not refresh an installed plugin.

Invoke `$dkalchenko-manage-agents` to reconcile routing explicitly. Installed plugin folders and the source catalog are not proof of enablement; new skills enter routing only after the host exposes them. Hooks require Node.js and a host that executes and trusts them. Neither hooks nor skill instructions guarantee model compliance.

## Repository layout

```text
.agents/plugins/marketplace.json     # Codex catalog
.claude-plugin/marketplace.json      # Claude Code catalog
AGENTS.md
README.md
plugins/
  <plugin>/
    plugin.json                      # Codex; or the existing .codex-plugin/plugin.json
    .claude-plugin/plugin.json       # Claude Code
    skills/<skill>/
      SKILL.md
      agents/openai.yaml             # Codex only
      references/                    # Only when supporting detail is useful
global-reminders/
  install.ps1
  hooks/remind.cjs
  hooks/skill-changes.cjs
  skills/dkalchenko-manage-agents/
tests/marketplace.test.cjs
tests/skill-changes.test.cjs
```

Each plugin owns its manifest, version, and skills. There is no root `plugin.json`; catalog paths resolve from the repository root. Keep skill references inside their supplying plugin so installations remain self-contained.

## Add a plugin

1. Add `plugins/<name>/plugin.json` and usable skills or tools. Use the portable Agent Plugins manifest for a new skills-only plugin; preserve an existing compatibility manifest unless a migration is needed.
2. Add a unique entry to `.agents/plugins/marketplace.json` with the matching name, local source `./plugins/<name>`, installation policy `AVAILABLE`, authentication policy `ON_INSTALL`, and an appropriate category.
3. Add `plugins/<name>/.claude-plugin/plugin.json` with the same name, version, and description, and a matching entry in `.claude-plugin/marketplace.json` in the same order.
4. Validate the source, publish through the repository's normal workflow, then refresh and install using `<name>@plugin-marketplace`.

Keep names and existing skill invocation policies stable during ordinary edits. Bump only the versions of plugins whose packaged content changes, in both the Codex and Claude manifests.

## Validate source

```powershell
node tests/marketplace.test.cjs
node --test tests/skill-changes.test.cjs
claude plugin validate .
```

These checks validate the catalogs, keep the Codex and Claude manifests in sync, and exercise skill changes, reference files, upgrades, per-chat state, inventory failures, the app-server protocol, and hook output. Also check edited skill metadata and relative links. Source checks do not verify installation, hook trust, credentials, or interactive model behavior.

References: [Claude Code plugin marketplaces](https://code.claude.com/docs/en/plugin-marketplaces), [plugin packaging and marketplaces](https://developers.openai.com/plugins/build/plugins), [Codex hooks](https://learn.chatgpt.com/docs/hooks).
