# Claude Code Infrastructure — Canonical Reference

> **Purpose:** Definitive reference for building and managing Claude Code configuration at a professional level. Covers every mechanism, its exact contract, and the idiosyncrasies that trip people up.
> **Last validated:** 2026-04-26
> **Accuracy basis:** Primary sources from `code.claude.com/docs/en/*` (the canonical home; `docs.anthropic.com/en/docs/claude-code/*` and `docs.claude.com/en/docs/claude-code/*` 301 redirect to it). Live install state at `/home/edo/.claude/` cross-checked (Claude Code 2.1.119, settings `{"skipDangerousModePermissionPrompt": true}`). CLI subcommands and flags verified against `claude --help` and per-subcommand help. Deferred-tool schemas loaded via `ToolSearch` are treated as authoritative for the tools they describe (`CronCreate`, `EnterWorktree`, `Monitor`, `RemoteTrigger`, `PushNotification`, `NotebookEdit`, `WebFetch`, `WebSearch`). Behavioral claims about hook stdin/stdout, permission precedence, and skill/command merger taken directly from official documentation. Items marked **⚠️ Underdocumented** are community-observed and not verified against primary sources.

---

## Table of Contents

0. [Mental Model](#0-mental-model)
1. [Settings Hierarchy & Inheritance](#1-settings-hierarchy--inheritance)
2. [CLAUDE.md Architecture](#2-claudemd-architecture)
3. [Hooks — Complete Reference](#3-hooks--complete-reference)
4. [Skills & Slash Commands — Complete Reference](#4-skills--slash-commands--complete-reference)
5. [MCP Servers — Complete Reference](#5-mcp-servers--complete-reference)
6. [Permissions System — Complete Reference](#6-permissions-system--complete-reference)
7. [Agents — Custom Subagent Definitions](#7-agents--custom-subagent-definitions)
8. [Plugins](#8-plugins)
9. [Expert Configuration Patterns](#9-expert-configuration-patterns)
10. [Anti-Pattern Reference](#10-anti-pattern-reference)
11. [Missing Features](#11-missing-features)
    - 11.9 [Deferred tools and `ToolSearch`](#119-deferred-tools-and-toolsearch)
    - 11.10 [CLI subcommands and flags reference](#1110-cli-subcommands-and-flags-reference)
    - 11.11 [Built-in slash command catalog](#1111-built-in-slash-command-catalog)
12. [Operational Playbook](#12-operational-playbook)
13. [Cookbook / Recipes](#13-cookbook--recipes)
14. [Deeper Dives](#14-deeper-dives)
15. [Appendix — Delta vs `claude-procedure.md`](#15-appendix--delta-vs-claude-proceduremd)
16. [References](#16-references) (unnumbered citations list)

---

## 0. Mental Model

Claude Code's configuration is a **5-tier merged stack**, evaluated from highest precedence to lowest. Each tier serves a distinct audience: an admin, the per-invocation CLI flags, the developer's local overrides, the team-shared project config, and the user's cross-project config.

```
+-------------------------------------------------------------+
|  1. MANAGED POLICY      Org-wide; cannot be overridden       | <- IT/MDM
|     /Library/Application Support/ClaudeCode/                 |
|     /etc/claude-code/  |  C:\Program Files\ClaudeCode\       |
+-------------------------------------------------------------+
|  2. CLI FLAGS           Per-invocation; --add-dir, --agents  |
+-------------------------------------------------------------+
|  3. PROJECT LOCAL       Personal overrides; gitignored       | <- you (this repo)
|     ./.claude/settings.local.json                            |
+-------------------------------------------------------------+
|  4. PROJECT SHARED      Team config; checked into git        | <- team
|     ./.claude/settings.json                                  |
+-------------------------------------------------------------+
|  5. USER (GLOBAL)       Cross-project personal config        | <- you (everywhere)
|     ~/.claude/settings.json                                  |
+-------------------------------------------------------------+
```

For scalar values: higher precedence wins. For arrays (e.g. `permissions.allow`): values are concatenated and deduplicated. For objects (e.g. `hooks`, `permissions`): a deep-merge occurs. **Permission deny rules at any level cannot be overridden by an allow rule at a higher level** — deny is absolute.

A separate file, `~/.claude.json`, stores OAuth credentials, MCP server configurations for "local" and "user" scope, and per-project state. It is **not** part of the settings stack and is managed via `claude mcp` commands and the OAuth flow.

---

## 1. Settings Hierarchy & Inheritance

### 1.1 File locations and load order

| Tier | Path (macOS / Linux & WSL / Windows) | Scope | Git-tracked? |
|---|---|---|---|
| 1. Managed policy | `/Library/Application Support/ClaudeCode/managed-settings.json` / `/etc/claude-code/managed-settings.json` / `C:\Program Files\ClaudeCode\managed-settings.json` | All users on the machine | Deployed via MDM |
| 2. CLI flags | `--allowedTools`, `--add-dir`, `--agents`, `--plugin-dir`, `--system-prompt`, `--agent`, etc. | This invocation only | N/A |
| 3. Project local | `./.claude/settings.local.json` | This project, this developer | **No — gitignore** |
| 4. Project shared | `./.claude/settings.json` | This project, all developers | **Yes — commit** |
| 5. User | `~/.claude/settings.json` | All projects, this developer | No (personal) |

### 1.2 `settings.json` vs `settings.local.json`

`settings.json` and `settings.local.json` use the **identical schema**. The only difference is intent and gitignore status.

- **`settings.json`** — Team-shared. Any rule here applies to every developer. Commit it.
- **`settings.local.json`** — Personal overrides for this project. Never commit. `git init` and `claude --init` add this to `.gitignore` automatically; if neither has run, add it manually.

Both load if both exist; `settings.local.json` wins on scalar conflicts.

### 1.3 Merge semantics — by value type

| Value type | Merge strategy | Example |
|---|---|---|
| Scalar (`string`, `number`, `boolean`) | Higher precedence wins | `model` in user file overrides `model` in project shared file |
| Array | Concatenate + dedupe across all tiers | `permissions.allow` from user, project, and local all combine |
| Object | Deep merge | `hooks.PreToolUse` arrays concatenate; nested keys merge |
| Permission `deny` | Concatenate; **deny is sticky** — once denied at any tier, no other tier can allow | A managed `deny: ["Bash(rm *)"]` is unbypassable |

### 1.4 Top-level `settings.json` keys (exhaustive)

Below: every documented top-level key, grouped by purpose. Defaults shown where applicable. Items marked **Managed-only** have no effect outside `managed-settings.json`.

#### Core

| Key | Type | Default | Purpose |
|---|---|---|---|
| `$schema` | string | — | `https://json.schemastore.org/claude-code-settings.json` for editor IntelliSense |
| `model` | string | session/CLI | Default model ID, e.g. `"claude-sonnet-4-6"` |
| `agent` | string | — | Run main thread as named subagent (replaces system prompt) |
| `effortLevel` | enum | — | `low` \| `medium` \| `high` \| `xhigh` (verified per official Settings reference; `--effort` CLI flag also accepts `max` per `claude --help`) |
| `availableModels` | array | — | Restrict the model picker (verified per Settings reference) |
| `autoUpdatesChannel` | enum | `latest` | `latest` \| `stable` (verified per Settings reference) |
| `minimumVersion` | string | — | Refuse to start below this version (verified per Settings reference) |

#### Permissions (the most important block)

```jsonc
{
  "permissions": {
    "allow":   ["Bash(npm run *)", "Bash(git commit *)", "Read(~/.zshrc)"],
    "ask":     ["Bash(git push *)"],
    "deny":    ["Bash(curl *)", "Read(./.env)", "Read(./.env.*)", "Read(./secrets/**)"],
    "defaultMode": "acceptEdits",
    "additionalDirectories": ["../shared-config/"],
    "disableBypassPermissionsMode": "disable",
    "disableAutoMode": "disable",
    "skipDangerousModePermissionPrompt": false
  }
}
```

| Sub-key | Effect |
|---|---|
| `allow` | Tool calls matching these rules run without prompting |
| `ask` | Force a prompt even if a higher tier allowed it |
| `deny` | Block; takes precedence over everything including managed allow |
| `defaultMode` | `default` \| `acceptEdits` \| `plan` \| `auto` \| `dontAsk` \| `bypassPermissions` |
| `additionalDirectories` | Extra dirs Claude can read/edit (subset of `--add-dir`) |
| `disableBypassPermissionsMode` | Set to `"disable"` to lock out `bypassPermissions` mode |
| `disableAutoMode` | Set to `"disable"` to lock out `auto` mode |
| `skipDangerousModePermissionPrompt` | Skips the *confirmation prompt* shown when entering bypass mode. **Not** the permission system itself. Ignored in project settings (only valid in user/managed). |

Full permission rule syntax in [§6](#6-permissions-system--complete-reference).

#### Behavior & display

| Key | Type | Default | Purpose |
|---|---|---|---|
| `editorMode` | enum | `normal` | `normal` \| `vim` |
| `defaultShell` | enum | `bash` | `bash` \| `powershell` |
| `tui` | enum | `default` | `fullscreen` \| `default` |
| `viewMode` | enum | — | `default` \| `verbose` \| `focus` |
| `language` | string | — | Response language |
| `outputStyle` | string | — | Custom system prompt overlay (verified per Settings reference) |
| `alwaysThinkingEnabled` | bool | — | Force extended thinking on every turn |
| `showThinkingSummaries` | bool | false | Render thinking blocks in TUI |

#### Environment & integration

| Key | Type | Purpose |
|---|---|---|
| `env` | object | Env vars injected into every session and every hook subprocess: `{"CLAUDE_CODE_ENABLE_TELEMETRY": "1"}` |
| `apiKeyHelper` | string | Path to script outputting an auth token. ⚠️ Underdocumented: community guides describe the token being sent as both `X-Api-Key` and `Authorization: Bearer`, but the exact stdout contract (newline handling, multiple lines, JSON vs raw) is not specified in the public Settings reference — verify empirically before relying on either header. |
| `awsCredentialExport` | string | Script outputting JSON AWS credentials (Bedrock) — verified per Settings reference |
| `awsAuthRefresh` | string | Script that refreshes `~/.aws` — verified per Settings reference |
| `otelHeadersHelper` | string | Script outputting OpenTelemetry headers as JSON — verified per Settings reference |

#### Memory & file handling

| Key | Type | Default | Purpose |
|---|---|---|---|
| `autoMemoryEnabled` | bool | `true` | ⚠️ Underdocumented — not in the official Settings reference key list, but `/memory` exposes an enable/disable toggle. Treat as community-observed. |
| `autoMemoryDirectory` | string | `~/.claude/projects/<proj>/memory/` | Override storage path. **Not accepted in `.claude/settings.json`** to prevent a malicious shared project redirecting writes (verified per Settings reference) |
| `claudeMdExcludes` | array (glob) | `[]` | ⚠️ Underdocumented — not listed in the public Settings reference; behaviour is community-observed |
| `respectGitignore` | bool | `true` | Whether `@` file picker honours `.gitignore` (verified per Settings reference) |
| `plansDirectory` | string | `~/.claude/plans` | Where plan-mode plans are stored (verified per Settings reference) |
| `cleanupPeriodDays` | number | `30` | Delete session files older than N days, min 1 (verified per Settings reference) |

#### Hooks

| Key | Type | Purpose |
|---|---|---|
| `hooks` | object | See [§3](#3-hooks--complete-reference) |
| `disableAllHooks` | bool | Kill every hook (including custom statusline). Respects tier hierarchy: a user `disableAllHooks: true` cannot turn off managed hooks |
| `allowManagedHooksOnly` | bool | **Managed-only**. Loads only managed hooks + plugin hooks force-enabled in managed `enabledPlugins` |
| `allowedHttpHookUrls` | array | Allowlist URL patterns for HTTP-type hooks — verified per Settings reference |
| `httpHookAllowedEnvVars` | array | Env vars hooks may interpolate into HTTP headers — verified per Settings reference |

#### MCP servers

| Key | Type | Purpose |
|---|---|---|
| `enabledMcpjsonServers` | array | Approve specific servers from `.mcp.json` |
| `enableAllProjectMcpServers` | bool | Auto-approve every server in `.mcp.json` |
| `disabledMcpjsonServers` | array | Reject named servers |
| `allowedMcpServers` | array (managed) | Org allowlist |
| `deniedMcpServers` | array | Org denylist (always merges across tiers) |
| `allowManagedMcpServersOnly` | bool (managed) | Lock to managed allowlist |

Note: actual MCP **server definitions** for local/user scope live in `~/.claude.json`, not `settings.json`. Project-scope servers live in `./.mcp.json`. See [§5](#5-mcp-servers--complete-reference).

#### Plugins

| Key | Type | Purpose |
|---|---|---|
| `enabledPlugins` | object | `{"plugin-name@marketplace": true}` toggles — verified per Settings reference |
| `extraKnownMarketplaces` | object | Additional marketplaces to discover — verified per Settings reference |
| `strictKnownMarketplaces` | array (managed) | Allowlist of marketplace sources — verified per Settings reference |
| `blockedMarketplaces` | array (managed) | Blocklist (checked before download) — verified per Settings reference |
| `allowedChannelPlugins` | array (managed) | Channel plugin allowlist — verified per Settings reference |

#### Sandbox (advanced — Bash isolation)

```jsonc
{
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": true,
    "filesystem": {
      "allowWrite": ["./output", "~/.kube"],
      "denyWrite": ["/etc"],
      "denyRead":  ["~/.aws/credentials"]
    },
    "network": {
      "allowedDomains": ["github.com", "*.npmjs.org"],
      "deniedDomains": ["sensitive.cloud.example.com"]
    }
  }
}
```

When `sandbox.enabled: true` and `autoAllowBashIfSandboxed: true` (default), sandboxed Bash runs without prompts even with `ask: Bash(*)` set. The OS-level boundary substitutes for the per-command prompt.

#### Other

| Key | Purpose |
|---|---|
| `attribution` | ⚠️ Underdocumented in the public reference — community-observed shape `{"commit": "...", "pr": "..."}`. The `--bare` CLI flag's help text confirms attribution is a real subsystem (it skips it). |
| `forceLoginMethod` | `"claudeai"` \| `"console"` — verified per Settings reference (managed only) |
| `forceLoginOrgUUID` | Lock to one org — verified per Settings reference (managed only) |
| `disableSkillShellExecution` | Disable `` !`cmd` `` preprocessing in skills, replacing each command with `[shell command execution disabled by policy]` — verified per official Skills reference. Most useful in managed settings. |
| `statusLine` | Custom status bar: `{"type": "command", "command": "..."}` — verified per Settings reference |
| `worktree.symlinkDirectories` / `worktree.sparsePaths` | Git worktree behaviour — verified per Settings reference |
| `voice` | Voice dictation config — verified per Settings reference |

(`cleanupPeriodDays` is documented once under "Memory & file handling" above.)

#### Important environment variables (read by Claude Code itself)

| Variable | Effect |
|---|---|
| `ANTHROPIC_MODEL` | Override model |
| `CLAUDE_CODE_ENABLE_TELEMETRY` | `1`/`0` |
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY` | ⚠️ Underdocumented — community-observed; not in published env-vars list |
| `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS` | ⚠️ Underdocumented — community-observed |
| `CLAUDE_CODE_USE_POWERSHELL_TOOL` | Enable PowerShell tool (Windows) — verified via the `shell: powershell` skill frontmatter docs which state this var is required |
| `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD` | `1` to load CLAUDE.md from `--add-dir` paths — verified per Skills reference Note block |
| `CLAUDE_CODE_FORK_SUBAGENT` | When set, `/fork` spawns a forked subagent instead of branching the conversation — verified per Commands reference (`/branch` entry) |
| `CLAUDE_CODE_NEW_INIT` | `1` for the interactive `/init` flow — verified per Commands reference |
| `CLAUDE_CODE_SIMPLE` | Set to `1` automatically by `--bare`; documents minimal-mode entry — verified per `claude --help` |
| `MCP_TIMEOUT` | MCP startup timeout (ms) |
| `MAX_MCP_OUTPUT_TOKENS` | Raise MCP output token limit — ⚠️ Underdocumented (referenced in MCP debugging guides; default warning threshold not in official key list) |
| `SLASH_COMMAND_TOOL_CHAR_BUDGET` | Raise the char budget for skill descriptions (verified per Skills reference Troubleshooting section) |
| `MCP_CLIENT_SECRET` | OAuth client secret used by `claude mcp add --client-secret` — verified per `claude mcp add --help` |

---

## 2. CLAUDE.md Architecture

### 2.1 Every location Claude reads CLAUDE.md, in load order

| Tier | Location | When loaded |
|---|---|---|
| Managed policy | `/Library/Application Support/ClaudeCode/CLAUDE.md` (mac) / `/etc/claude-code/CLAUDE.md` (Linux) / `C:\Program Files\ClaudeCode\CLAUDE.md` (Win) | Session start, in full |
| User | `~/.claude/CLAUDE.md` | Session start, in full |
| Project (shared) | `./CLAUDE.md` **or** `./.claude/CLAUDE.md` | Session start, in full |
| Project (local) | `./CLAUDE.local.md` | Session start, in full. Gitignore. |
| Ancestor walk | `<every parent dir>/CLAUDE.md` between cwd and filesystem root | Session start, in full |
| Subdirectory | `<subdir>/CLAUDE.md` | **On demand** when Claude reads a file in that subdir |
| Project rules | `./.claude/rules/*.md` (no `paths:` frontmatter) | Session start, in full |
| Path-scoped rules | `./.claude/rules/*.md` with `paths:` glob | When Claude reads a matching file |
| User rules | `~/.claude/rules/*.md` | Session start, in full |
| Imports | Any `@path/to/file.md` reference | Session start, recursively (depth ≤ 5) |

**Composition is append-only.** All discovered files are concatenated into context — they do not override each other. The order within a directory is `CLAUDE.md` then `CLAUDE.local.md` (so personal notes always read last at that level).

`AGENTS.md` is **not** loaded. If your repo uses it for other agents, put `@AGENTS.md` at the top of `CLAUDE.md`.

### 2.2 The `@import` syntax

```markdown
See @README.md for project overview and @package.json for npm scripts.

# Workflow rules
- @docs/git-instructions.md
- @~/.claude/my-personal-overrides.md
```

- Relative paths resolve relative to the file containing the `@`, not cwd.
- Absolute paths and `~/`-prefixed paths work.
- Recursive imports allowed; max depth 5 hops.
- First time Claude sees external imports in a project, it shows an approval dialog. If declined, imports stay disabled silently — no further dialog.
- HTML block comments `<!-- ... -->` are stripped before injection. Use them for human-only notes.
- Imports do **not** save context tokens — they expand fully at launch. Use them for organization only.

### 2.3 What belongs at each tier

| Tier | Content | Anti-pattern |
|---|---|---|
| **Managed** | Compliance reminders, data-handling rules, "never paste customer PII into chat", organization-wide style baselines | Project-specific commands |
| **User (`~/.claude/CLAUDE.md`)** | Personal coding preferences, persona, "always use pnpm not npm", ADR/Gherkin formats you apply everywhere | Anything project-specific |
| **Project shared (`./CLAUDE.md`)** | Tech stack, build/test commands, locked deliverables, branch strategy, current phase/sprint, file naming conventions | Personal preferences, secrets |
| **Project local (`./CLAUDE.local.md`)** | Your sandbox URLs, your test data, personal todos for this repo | Anything the team needs |
| **Subdir `CLAUDE.md`** | Task-specific runbooks: "in `frontend/`, this is the Next.js 15 App Router area; in `infra/`, this is Pulumi" | Anything that should always be in context |
| **`.claude/rules/*.md` with `paths:`** | "When editing `src/api/**`, follow these conventions" | Conditional rules without `paths:` (use a plain CLAUDE.md instead) |

### 2.4 Token budget — what happens when CLAUDE.md is too long

CLAUDE.md is loaded into context as a user message after the system prompt. **There is no hard cap**, but:

- Files over 200 lines reduce adherence noticeably (officially documented).
- All ancestor + project + user CLAUDE.md plus all `.claude/rules/*.md` (without `paths:`) load at startup and consume context window space competing with your conversation.
- **Auto-memory `MEMORY.md` is capped** at first 200 lines or 25KB at session start, but CLAUDE.md is not.
- After `/compact`, only project-root CLAUDE.md is automatically re-read; nested CLAUDE.md files reload lazily when Claude next reads a file in their subdir.

Mitigation: split into `.claude/rules/` with `paths:` frontmatter so rules only load when relevant.

### 2.5 Anti-patterns

| Don't put in CLAUDE.md | Why | Use instead |
|---|---|---|
| Multi-step procedures (deploy steps, gate processes) | Loaded every session, wasting tokens; better invoked on demand | A skill in `.claude/skills/<name>/SKILL.md` |
| Long reference docs (full API specs, full design tokens) | Same | Skill with supporting files; let Claude read on demand |
| Path-specific conventions ("in `src/api/`...") | Loaded for every conversation regardless of relevance | `.claude/rules/api.md` with `paths: ["src/api/**"]` |
| Secrets, tokens, sandbox URLs | Committed to git via `CLAUDE.md` | `CLAUDE.local.md` (gitignored) or `env` in `settings.local.json` |
| Conflicting/superseded rules | Claude picks arbitrarily | Audit periodically; remove old rules at gate exits |
| Rendered tables of >100 rows | Token waste | Reference an external file via `@path/to/table.md` |

---

## 3. Hooks — Complete Reference

Hooks are shell commands (or HTTP/MCP/agent calls) Claude Code runs at lifecycle events. They are deterministic and run outside Claude's reasoning, so they **cannot** be bypassed.

### 3.1 Every hook event

| Event | Fires | Can block? |
|---|---|---|
| `SessionStart` | New session or resume | No |
| `SessionEnd` | Session terminates. Matcher runs against `why_the_session_ended` (observed values: `clear`, `resume`, `logout`, `prompt_input_exit`, `bypass_permissions_disabled`, `other`). ⚠️ Underdocumented — quote the source URL inline when relying on a specific value, since the published enum at `code.claude.com/docs/en/hooks` may drift. | No |
| `UserPromptSubmit` | User submits a prompt | Yes (exit 2 rejects) |
| `UserPromptExpansion` | Slash command expands | Yes |
| `PreToolUse` | Before tool executes | Yes (exit 2 blocks) |
| `PermissionRequest` | Permission dialog about to be shown | Yes (can pre-decide) |
| `PermissionDenied` | Tool denied by auto-mode | No (can request retry) |
| `PostToolUse` | Tool succeeded | Yes (`decision: "block"` returns feedback to Claude) |
| `PostToolUseFailure` | Tool failed | No |
| `PostToolBatch` | Batch of parallel tools resolved | Yes |
| `Stop` | Claude finished responding | Yes (prevents stop) |
| `StopFailure` | Turn ended with API error | No |
| `SubagentStart` / `SubagentStop` | Subagent lifecycle (in main session settings) | Stop: yes |
| `TaskCreated` / `TaskCompleted` | TodoWrite task lifecycle | Yes |
| `TeammateIdle` | Agent-team teammate idling | Yes |
| `PreCompact` / `PostCompact` | Context compaction | Pre: yes |
| `ConfigChange` | Config file edited mid-session | Yes |
| `CwdChanged` / `FileChanged` | Working dir or watched file changed | No |
| `WorktreeCreate` / `WorktreeRemove` | Git worktree lifecycle | Create: yes |
| `Notification` | Notification sent | No |
| `InstructionsLoaded` | A CLAUDE.md or rules file loaded | No (debug-only) |
| `Elicitation` / `ElicitationResult` | MCP requests user input | Yes |

### 3.2 The `settings.json` hook schema

```jsonc
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/pre-bash.sh",
            "if": "Bash(rm *)",
            "timeout": 30,
            "statusMessage": "Validating destructive command...",
            "async": false
            // "asyncRewake": false  // ⚠️ Underdocumented — see §3.6
          }
        ]
      }
    ]
  }
}
```

**Matcher patterns** (string match against the tool name):

| Matcher | Meaning |
|---|---|
| `"*"` (or omitted) | All tool calls |
| `"Bash"` | Exact match |
| `"Bash\|Edit\|Write"` | Multiple exact names (pipe-separated) |
| `"^Notebook"` | Regex (when matcher contains non-alphanumeric chars) |
| `"mcp__memory__.*"` | Regex against MCP tool names |

**Hook handler types** (all five verified against the official Hooks reference):

| `type` | Behaviour |
|---|---|
| `command` | Spawn shell process; receives JSON on stdin |
| `http` | POST event JSON to URL; endpoint communicates back via response body. Headers can interpolate env vars listed in `httpHookAllowedEnvVars` |
| `mcp_tool` | Call a tool on an already-connected MCP server; the tool's text output is treated like command-hook stdout |
| `prompt` | Send a prompt to a Claude model for single-turn evaluation; the model returns a yes/no decision as JSON |
| `agent` | Spawn a subagent that can use Read/Grep/Glob to verify conditions before returning a decision. **Marked experimental in the official docs — may change.** |

Default timeouts and the `model: "fast_model"` alias are ⚠️ Underdocumented in the public reference.

Common fields: `if` (a permission rule that gates whether the hook fires; tool events only), `timeout` (seconds), `statusMessage` (custom spinner text), `once` (skill/agent frontmatter only — fire once per session). The `asyncRewake` field is ⚠️ Underdocumented (community-observed; not in the public Hooks reference).

### 3.3 Stdin — what hooks receive

**Critical correction vs many community guides: hooks read input from stdin as a JSON object. They do NOT receive `$CLAUDE_TOOL_INPUT_*` environment variables.** Use `jq` to extract fields.

Example `PreToolUse` stdin payload:

```json
{
  "session_id": "abc123",
  "transcript_path": "/path/to/transcript.jsonl",
  "cwd": "/home/user/project",
  "permission_mode": "default",
  "hook_event_name": "PreToolUse",
  "tool_name": "Bash",
  "tool_input": {
    "command": "npm test",
    "description": "Run tests",
    "timeout": 120000,
    "run_in_background": false
  },
  "tool_use_id": "toolu_01ABC123"
}
```

Common fields across all events: `session_id`, `cwd`, `permission_mode`, `hook_event_name`, optionally `agent_id` and `agent_type` for subagent events.

Event-specific extras:

| Event | Adds |
|---|---|
| `PreToolUse` / `PostToolUse` | `tool_name`, `tool_input`, `tool_use_id` (Post: also `tool_response`, `duration_ms`) |
| `UserPromptSubmit` | `prompt` |
| `SessionStart` | `source` (`startup`/`resume`/`clear`/`compact`), `model` |
| `PermissionRequest` | `tool_name`, `tool_input`, `permission_suggestions[]` |
| `Notification` | `notification_type` |
| `ConfigChange` | `config_source` |
| `InstructionsLoaded` | `file_path`, `memory_type`, `load_reason`, `globs`, `trigger_file_path`, `parent_file_path` |
| `FileChanged` | `file_path` |
| `PreCompact` | `trigger` (`manual` / `auto`) |

### 3.4 Stdout — how Claude reads hook output

| Exit code 0 | What stdout does |
|---|---|
| Plain text | Logged to debug; for `UserPromptSubmit`, `UserPromptExpansion`, `SessionStart` only — added to context |
| Valid JSON | Parsed for `decision`, `hookSpecificOutput`, `additionalContext`, `systemMessage`, `continue`, `stopReason`, `suppressOutput` |

Common universal output fields:

```json
{
  "continue": true,
  "stopReason": "Build failed",
  "suppressOutput": false,
  "systemMessage": "Warning shown to user"
}
```

`PreToolUse` decision shape:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "allow",
    "permissionDecisionReason": "Whitelisted command",
    "updatedInput": { "command": "npm test --silent" },
    "additionalContext": "I sanitized the args for you"
  }
}
```

`PostToolUse` shape:

```json
{
  "decision": "block",
  "reason": "Lint failed; please fix before continuing",
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "additionalContext": "Errors at line 42"
  }
}
```

### 3.5 Exit codes

| Code | Effect |
|---|---|
| `0` | Success. JSON output (if any) is parsed and applied. |
| `2` | **Blocking error.** Effect depends on event (see table below). Stderr is shown to the user. JSON output is **ignored** at exit 2. |
| Any other (incl. `1`) | **Non-blocking error.** First line of stderr appears in transcript as "<hook> hook error". Execution continues. |

Exit-2 effect by event:

| Event | Exit 2 effect |
|---|---|
| `PreToolUse` | Blocks the tool call |
| `UserPromptSubmit` | Rejects the prompt |
| `UserPromptExpansion` | Blocks expansion |
| `PermissionRequest` | Denies permission |
| `Stop` / `SubagentStop` | Prevents stop (Claude continues) |
| `PreCompact` | Blocks compaction |
| `TaskCreated` | Rolls back task |
| `TaskCompleted` | Prevents completion |
| `PostToolUse` | Non-blocking — tool already ran, but reason shown |
| `SessionStart`, `FileChanged`, etc. | Non-blocking; shows error |

### 3.6 Async hooks ⚠️ Underdocumented

```jsonc
{ "type": "command", "command": "...", "async": true }              // fire and forget
{ "type": "command", "command": "...", "asyncRewake": true }        // background, but if it exits 2, wake Claude with the stderr as a system reminder
```

Use `async: true` for long-running side effects (notification sends, logging). Use `asyncRewake: true` for background validators (e.g. start a long-running test in the background; if it fails, interrupt Claude with the failure).

> **Note:** Both `async` and `asyncRewake` are community-observed fields, not documented in the official Hooks reference. The behaviour described above matches some community guides but has not been independently verified against the current binary. If you depend on `asyncRewake`-style background validation, test the contract empirically with a hook that intentionally exits 2 from the background.

### 3.7 Environment variables available in hooks

Standard shell env, plus:

| Variable | Available in | Purpose |
|---|---|---|
| `$CLAUDE_PROJECT_DIR` | All | Absolute path to project root (the dir containing `.claude/`) |
| `$CLAUDE_PLUGIN_ROOT` | Plugin hooks | Path to plugin install dir |
| `$CLAUDE_PLUGIN_DATA` | Plugin hooks | Path to plugin's persistent data dir |
| `$CLAUDE_CODE_REMOTE` | All | `"true"` in web/remote, unset in CLI |
| `$CLAUDE_ENV_FILE` | `SessionStart`, `CwdChanged`, `FileChanged` | A path you can append `export FOO=bar` lines to; sets vars for subsequent shell commands in this session |

Hooks for tool events do **not** have `$CLAUDE_TOOL_INPUT_*` env vars. Read the stdin JSON.

### 3.8 Expert hook patterns

**Lightweight pre-push CI gate** (lint + typecheck only — never the full test suite):

```jsonc
// .claude/settings.json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Bash",
      "hooks": [{
        "type": "command",
        "if": "Bash(git push *)",
        "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/pre-push.sh",
        "timeout": 60
      }]
    }]
  }
}
```

```bash
#!/usr/bin/env bash
# .claude/hooks/pre-push.sh
set -euo pipefail
cd "$CLAUDE_PROJECT_DIR"

if ! pnpm lint --silent; then
  jq -n '{
    hookSpecificOutput: {
      hookEventName: "PreToolUse",
      permissionDecision: "deny",
      permissionDecisionReason: "Lint failing — fix before pushing"
    }
  }'
  exit 0
fi

if ! pnpm typecheck --silent; then
  jq -n '{
    hookSpecificOutput: {
      hookEventName: "PreToolUse",
      permissionDecision: "deny",
      permissionDecisionReason: "Type check failing — fix before pushing"
    }
  }'
  exit 0
fi
exit 0
```

> **Why not the full test suite?** A `git push` should take <2s of human attention. Full E2E belongs in CI on the remote, not in a local hook. A 30-second local gate breaks flow and trains developers to disable hooks.

**Governance check on writes to locked deliverables:**

```bash
#!/usr/bin/env bash
# .claude/hooks/pre-write-locked.sh
INPUT=$(cat)
FILE_PATH=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')

LOCKED='context/v1/context/01-strategy/(project-brief|roadmap|risk-register|competitive-audit)\.md|context/v1/context/03-information-architecture/(content-model\.yaml|sitemap\.md)|context/v1/context/06-visual-design/design-tokens\.tokens\.json'

if [[ -n "$FILE_PATH" ]] && echo "$FILE_PATH" | grep -qE "$LOCKED"; then
  jq -n '{
    hookSpecificOutput: {
      hookEventName: "PreToolUse",
      permissionDecision: "deny",
      permissionDecisionReason: "This file is a Gate-locked deliverable. Open a CR via /cr first."
    }
  }'
fi
exit 0
```

**Auto-format with Biome after editing TS/TSX:**

```jsonc
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Write|Edit",
      "hooks": [{
        "type": "command",
        "command": "f=$(jq -r '.tool_input.file_path // empty'); [[ \"$f\" == *.ts || \"$f\" == *.tsx ]] && pnpm biome format --write \"$f\" 2>/dev/null || true",
        "timeout": 15
      }]
    }]
  }
}
```

**Inject phase/sprint context at session start:**

```jsonc
{
  "hooks": {
    "SessionStart": [{
      "hooks": [{
        "type": "command",
        "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/inject-phase.sh"
      }]
    }]
  }
}
```

```bash
#!/usr/bin/env bash
# .claude/hooks/inject-phase.sh — outputs a JSON additionalContext block
cd "$CLAUDE_PROJECT_DIR"
PHASE=$(grep -m1 '^\*\*Phase:\*\*' CLAUDE.md | sed 's/^\*\*Phase:\*\* //')
SPRINT=$(grep -m1 '^\*\*Sprint:\*\*' CLAUDE.md | sed 's/^\*\*Sprint:\*\* //')
SPRINT_END=$(grep -m1 '^\*\*Sprint End:\*\*' CLAUDE.md | sed 's/^\*\*Sprint End:\*\* //')
LATEST_STANDUP=$(ls -1 docs/standups/standup-*.md 2>/dev/null | tail -1)

ctx="Phase: ${PHASE:-unset} | Sprint: ${SPRINT:-unset} | Ends: ${SPRINT_END:-unset}"
# NB: \n inside a double-quoted bash string is a literal backslash-n, not a newline.
# Use ANSI-C quoting ($'\n') or printf -v to insert a real newline.
[[ -n "$LATEST_STANDUP" ]] && ctx="$ctx"$'\n'"Latest standup: $LATEST_STANDUP"

jq -n --arg c "$ctx" '{
  hookSpecificOutput: {
    hookEventName: "SessionStart",
    additionalContext: $c
  }
}'
```

### 3.9 Hook anti-patterns

| Pattern | Why bad | Fix |
|---|---|---|
| Full test suite in `PreToolUse` | Multi-second blocking; breaks flow; encourages disabling hooks | Lint + typecheck only locally; full suite in CI |
| `command: "/abs/path/script.sh $TOOL_FILE_PATH"` | The `$TOOL_FILE_PATH` env var doesn't exist; data comes via stdin | Read `jq -r '.tool_input.file_path' <<<"$(cat)"` |
| Synchronous hook always >2s | Kills interactive responsiveness | Use `async: true` or `asyncRewake: true` |
| Unquoted command path | Breaks on paths with spaces | Always: `"\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/foo.sh"` |
| Profile output (`.bashrc` echoes a banner) | Pollutes JSON stdout; Claude's JSON parser fails | Use `bash --noprofile --norc` in your hook command, or move the banner to `~/.bash_profile` only |
| Exit 1 expecting it to block | Exit 1 is non-blocking; only exit 2 blocks | Use `exit 2` |
| JSON output with exit 2 | Ignored — exit 2 only uses stderr | Either exit 0 with JSON, or exit 2 with stderr |
| Expecting hooks defined in `settings.local.json` to apply on someone else's machine | `settings.local.json` is gitignored | Put team hooks in `settings.json` |

---

## 4. Skills & Slash Commands — Complete Reference

> **2026 update:** Custom commands have been merged into skills. A file at `.claude/commands/deploy.md` and a skill at `.claude/skills/deploy/SKILL.md` both create `/deploy` and run identically. Existing `commands/` files keep working. **For new work, prefer `skills/<name>/SKILL.md`** — it supports a directory of supporting files, frontmatter for invocation control, and automatic invocation by Claude when relevant.

### 4.1 File locations

| Location | Scope | Skill name |
|---|---|---|
| `~/.claude/skills/<name>/SKILL.md` | All your projects | `/<name>` |
| `./.claude/skills/<name>/SKILL.md` | This project | `/<name>` |
| `<subdir>/.claude/skills/<name>/SKILL.md` | When working in subdir (monorepo) | `/<name>` |
| `<plugin>/skills/<name>/SKILL.md` | When plugin enabled | `/<plugin-name>:<name>` |
| Managed (admin-deployed) | All users | `/<name>` |

Plugin skills are namespaced (`plugin:skill`) so they cannot collide with personal/project skills.

Within a session, file changes to skill directories are **live-reloaded**. Adding a brand-new skills directory that didn't exist at startup requires a session restart.

### 4.2 File format

A skill is a directory containing `SKILL.md` plus optional supporting files:

```
my-skill/
├── SKILL.md           # Required — main instructions
├── reference.md       # Loaded only when SKILL.md tells Claude to read it
├── examples.md
└── scripts/
    └── helper.py
```

`SKILL.md`:

```markdown
---
name: my-skill
description: What this skill does and when to invoke. Front-load the keyword Claude will match against ("Use when reviewing PRs, checking code quality, or auditing changes...")
allowed-tools: Read Grep Bash(git diff *)
disable-model-invocation: false
arguments: [issue-number, severity]
---

When invoked, do:
1. ...
2. ...

For supporting reference, read [reference.md](reference.md).
```

### 4.3 Frontmatter — every supported field

All fields below are verified against the official Skills reference (`code.claude.com/docs/en/skills`).

| Field | Required | Type | Purpose |
|---|---|---|---|
| `name` | No | string | Display name; defaults to dir name. Lowercase letters, numbers, hyphens, ≤64 chars |
| `description` | Recommended | string | When to invoke. Combined with `when_to_use` and capped at 1,536 chars in the listing |
| `when_to_use` | No | string | Extra trigger phrases; appended to description |
| `argument-hint` | No | string | Autocomplete hint, e.g. `[issue-number]` |
| `arguments` | No | string \| list | Named positional args for `$name` interpolation; accepts a space-separated string or a YAML list |
| `disable-model-invocation` | No | bool | `true` = only user can invoke (typing `/skill-name`); Claude won't auto-invoke; also blocks preload into subagents |
| `user-invocable` | No | bool | `false` = hidden from `/` menu; only Claude can invoke. Note: this controls menu visibility only, not Skill-tool access. |
| `allowed-tools` | No | string \| list | Pre-approve tools while skill is active. Does not restrict — your permission settings still govern unlisted tools |
| `model` | No | string | Switch model for the rest of this turn; reverts on next prompt |
| `effort` | No | enum | `low`/`medium`/`high`/`xhigh`/`max` (available levels depend on the model) |
| `context` | No | string | `fork` = run in subagent context |
| `agent` | No | string | Which subagent type when `context: fork` (e.g. `Explore`, `Plan`, `general-purpose`, or any custom agent) |
| `hooks` | No | object | Lifecycle hooks scoped to this skill (use `Stop` not `SubagentStop`) |
| `paths` | No | list of globs | Auto-load only when working with matching files; same format as path-specific rules |
| `shell` | No | enum | `bash` (default) or `powershell`. PowerShell requires `CLAUDE_CODE_USE_POWERSHELL_TOOL=1` |

### 4.4 String substitutions

| Variable | Expands to |
|---|---|
| `$ARGUMENTS` | Full argument string |
| `$ARGUMENTS[N]` or `$N` | 0-based positional argument; multi-word values must be quoted |
| `$<name>` | Named argument from `arguments:` frontmatter |
| `${CLAUDE_SESSION_ID}` | Current session ID |
| `${CLAUDE_SKILL_DIR}` | Skill's own directory (for referencing bundled scripts) |

If a skill is invoked with arguments but contains no `$ARGUMENTS`, Claude Code appends `ARGUMENTS: <input>` to the body so the skill still sees the input.

### 4.5 Pre-loaded shell execution

Run shell commands **before** the skill content is sent to Claude:

````markdown
## PR context
- Diff: !`gh pr diff`
- Comments: !`gh pr view --comments`
- Files: !`gh pr diff --name-only`

```!
node --version
npm --version
git status --short
```
````

The output replaces the placeholder. Claude only sees the rendered result. Disable globally with `disableSkillShellExecution: true` (most useful in managed settings).

### 4.6 Forked skills (run in a subagent)

```yaml
---
name: deep-research
description: Research a topic in an isolated context
context: fork
agent: Explore
---

Research $ARGUMENTS thoroughly:
1. Find relevant files via Glob/Grep
2. Read and analyze
3. Summarize with file references
```

The skill body becomes the subagent's task prompt. Useful when the work is verbose and only the summary should return to your main context.

### 4.7 Decision matrix — skill vs hook vs CLAUDE.md instruction

| Need | Use |
|---|---|
| "Always remember X about this project" | CLAUDE.md (project) |
| "Always remember X across all my projects" | CLAUDE.md (`~/.claude/`) |
| "When editing src/api/**, follow these rules" | `.claude/rules/api.md` with `paths:` |
| "Run a multi-step procedure on demand" | Skill |
| "Block dangerous commands deterministically" | PreToolUse hook |
| "Auto-format after every edit" | PostToolUse hook |
| "Inject context at session start" | SessionStart hook with `additionalContext` |
| "Validate writes to locked files" | PreToolUse hook with `if: "Write(<path>)"` |
| "Restrict tools per skill" | `allowed-tools` in skill frontmatter |
| "Restrict tools globally" | `permissions.allow` / `permissions.deny` |
| "Distribute the same skill to my team" | Skill in `./.claude/skills/`, commit |
| "Distribute to many teams across orgs" | Plugin |

### 4.8 Namespace conflict resolution

When the same skill name exists at multiple levels:

1. Enterprise (managed)
2. Personal (`~/.claude/skills/`)
3. Project (`.claude/skills/`)

Higher in the list wins. Plugin skills use `plugin-name:skill-name` so they cannot conflict. If a skill in `.claude/skills/<x>/SKILL.md` and a command in `.claude/commands/<x>.md` share a name, the **skill** wins.

### 4.9 Expert patterns

**Orchestrator skill** — load context, spawn subagents, present output:

```markdown
---
name: gate
description: Run a phase gate review — assemble evidence, spawn pm-agent, propose CLAUDE.md update. Use when the user says "run gate", "gate review", or "are we ready to exit phase X"
disable-model-invocation: true
allowed-tools: Read Grep Glob Bash(git status) Bash(git log *)
---

Identify the current phase from CLAUDE.md, then:

1. Read the phase exit criteria from `context/v1/context/15-agent-context/gate-criteria.md`
2. Spawn `pm-agent` via the Agent tool with the gate-package brief
3. Present the result; if GO, draft the CLAUDE.md update for the next phase
```

**Standup log generator** — fork to keep noise out of the main thread:

```markdown
---
name: standup
description: Generate the daily standup digest from recent commits and Linear updates
context: fork
agent: general-purpose
allowed-tools: Bash(git log *) Bash(git diff *)
---

Generate today's standup log. Read yesterday's log at `docs/standups/standup-$(date -d yesterday +%Y-%m-%d).md`. Today: `docs/standups/standup-$(date +%Y-%m-%d).md`.

Format per company standard...
```

---

## 5. MCP Servers — Complete Reference

MCP (Model Context Protocol) is the standard for connecting external tools/data to Claude Code. Every MCP server gets surfaced as one or more tools the model can call.

### 5.1 Configuration storage

| Scope | Loads in | Shared with team | Stored in |
|---|---|---|---|
| Local | This project only | No (private) | `~/.claude.json` (per-project block) |
| Project | This project only | **Yes** (via git) | `./.mcp.json` (commit) |
| User | All your projects | No (private, all projects) | `~/.claude.json` |

> **The terminology is confusing.** "Local scope" for MCP means *this-project-private-to-me* and is stored in your home directory's `~/.claude.json`. It is **not** the same as "local settings" (`.claude/settings.local.json`). Don't confuse them.

The `--scope` flag on `claude mcp add` defaults to `local` (verified per `claude mcp add --help`: `(default: "local")`). So `claude mcp add foo ...` with no `--scope` registers `foo` as `local` (this-project-private-to-me) — pass `--scope project` to commit it via `.mcp.json`, or `--scope user` to make it available across all your projects.

Add a server with `claude mcp add` (the recommended path) — never edit `~/.claude.json` by hand.

### 5.2 Transport types

| Transport | When to use | Example |
|---|---|---|
| `http` (streamable HTTP) | Cloud services, remote MCP. **Recommended for new servers.** | `claude mcp add --transport http notion https://mcp.notion.com/mcp` |
| `sse` | Cloud services. **Deprecated** — use HTTP where available | `claude mcp add --transport sse asana https://mcp.asana.com/sse` |
| `stdio` | Local processes, custom scripts, npm packages | `claude mcp add --transport stdio playwright -- npx -y @playwright/mcp@latest` |

### 5.3 The `.mcp.json` schema (project scope)

```json
{
  "mcpServers": {
    "playwright": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest"]
    },
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${GITHUB_PAT}"
      }
    },
    "internal-api": {
      "type": "http",
      "url": "${API_BASE_URL:-https://api.example.com}/mcp",
      "oauth": {
        "clientId": "your-client-id",
        "callbackPort": 8080,
        "scopes": "read write"
      }
    }
  }
}
```

| Key | Type | Purpose |
|---|---|---|
| `type` | enum | `stdio` \| `http` \| `sse` (per `claude mcp add --help`; `ws` / WebSocket is **not** a supported transport) |
| `command` | string | Executable (stdio only) |
| `args` | array | Args to executable |
| `env` | object | Env vars for the spawned process |
| `cwd` | string | Working dir for the process |
| `url` | string | Endpoint (http/sse only) |
| `headers` | object | HTTP headers; supports `${VAR}` substitution |
| `oauth.clientId`, `oauth.callbackPort`, `oauth.scopes`, `oauth.authServerMetadataUrl` | various | OAuth 2.0 config |

### 5.4 Environment variable expansion

Supported in `command`, `args`, `env`, `url`, `headers`:

- `${VAR}` — substitute env var
- `${VAR:-default}` — substitute with default

If a referenced var is missing and has no default, parsing fails. This means a missing `GITHUB_PAT` will prevent the server from loading, not silently authenticate as anonymous.

### 5.5 Project MCP approval flow

When a `.mcp.json` exists in a fresh checkout, Claude shows a trust prompt before connecting. The user can:

- Approve all (`enableAllProjectMcpServers: true`)
- Approve named servers (`enabledMcpjsonServers: ["github", "playwright"]`)
- Reject named servers (`disabledMcpjsonServers: ["filesystem"]`)

Use `claude mcp reset-project-choices` to re-prompt.

### 5.6 Recommended global servers

In `~/.claude.json` via `claude mcp add --scope user`:

```bash
# GitHub (replaces npm-based server; uses GitHub's official remote MCP)
claude mcp add --transport http --scope user github \
  https://api.githubcopilot.com/mcp/ \
  --header "Authorization: Bearer $GITHUB_PAT"

# Linear
claude mcp add --transport http --scope user linear https://mcp.linear.app/mcp

# Sentry
claude mcp add --transport http --scope user sentry https://mcp.sentry.dev/mcp
```

### 5.7 Recommended project servers

In `./.mcp.json`:

```json
{
  "mcpServers": {
    "playwright": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest"]
    },
    "figma": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "figma-developer-mcp"],
      "env": { "FIGMA_API_TOKEN": "${FIGMA_API_TOKEN}" }
    }
  }
}
```

### 5.8 Authentication

OAuth 2.0 is used for most cloud servers. Run `/mcp` after adding to log in.

- Tokens are stored in the OS keychain (macOS) or a credentials file.
- `--callback-port <N>` pins the OAuth callback for servers requiring a pre-registered redirect.
- `--client-id <id>` takes a value; `--client-secret` is a **flag with no value** — when present, the CLI prompts interactively for the secret, or reads it from `MCP_CLIENT_SECRET` if that env var is set. Useful for servers without dynamic client registration. (Per `claude mcp add --help`.)
- "Clear authentication" in `/mcp` revokes.

### 5.9 Diagnosing & managing

```bash
claude mcp list                  # list configured servers
claude mcp get <name>            # detail one server (incl. OAuth status)
claude mcp remove <name>         # delete config
/mcp                             # in-session: show status, retry failed connections, OAuth login
/reload-plugins                  # re-init plugin-provided MCP servers
```

Reconnection: HTTP/SSE auto-reconnect with exponential backoff. Stdio servers don't auto-reconnect. ⚠️ Underdocumented — the specific attempt count and starting interval (community guides cite "5 attempts, starting 1s") are not stated in the public docs.

### 5.10 Anti-patterns

| Anti-pattern | Why bad | Fix |
|---|---|---|
| Editing `~/.claude.json` directly | File is also OAuth/session storage; corruption breaks logins | Use `claude mcp add/remove` |
| Project MCPs depending on undocumented env vars | Teammate clones, MCP fails to parse silently | Document required env vars in README; use `${VAR:-default}` for non-secrets |
| Untrusted third-party MCP servers | Prompt-injection vector; the server can return arbitrary text Claude will act on | Only install from servers you trust; review the server's code; never run an unknown remote MCP that can fetch web content |
| Putting OAuth client secrets in `.mcp.json` | Secrets in git | Use `${ENV_VAR}` substitution; document the var in README |
| Project MCP for personal experiments | Pollutes everyone's startup with prompts | Use `--scope local` (stays in `~/.claude.json`) |

---

## 6. Permissions System — Complete Reference

### 6.1 Three rule types

```jsonc
{
  "permissions": {
    "allow": ["..."],   // run without prompt
    "ask":   ["..."],   // always prompt, even if allowed elsewhere
    "deny":  ["..."]    // block; cannot be overridden
  }
}
```

**Evaluation order: deny → ask → allow.** First match wins. **A deny anywhere in the stack is unbypassable** by allow rules at any level, including managed.

### 6.2 Permission modes (`permissions.defaultMode`)

| Mode | Effect |
|---|---|
| `default` | Prompt on first use of each tool |
| `acceptEdits` | Auto-accept file edits + safe filesystem commands (`mkdir`, `touch`, `mv`, `cp`) within working dir / `additionalDirectories` |
| `plan` | Plan Mode — read-only; Claude analyzes but cannot modify or execute |
| `auto` | Auto-approve with background safety classifier (research preview) |
| `dontAsk` | Auto-deny everything not pre-approved via `allow` rules |
| `bypassPermissions` | Skip all prompts. Writes to `.git`, `.claude`, `.vscode`, `.idea`, `.husky` still prompt (except for `.claude/commands`, `.claude/agents`, `.claude/skills`). **Use only in containers/VMs.** |

To lock out `bypassPermissions`: set `permissions.disableBypassPermissionsMode: "disable"` (most useful in managed settings, but works at any tier).

### 6.3 Rule syntax

```
Tool                    # all uses of Tool
Tool(specifier)         # specific use
```

| Tool | Specifier examples |
|---|---|
| `Bash` | `Bash(npm run *)`, `Bash(git commit *)`, `Bash(* --version)` |
| `Read` | `Read(./.env)`, `Read(~/.zshrc)`, `Read(//tmp/scratch.txt)`, `Read(src/**)` |
| `Edit` / `Write` | Same gitignore-style syntax as `Read` |
| `WebFetch` | `WebFetch(domain:example.com)` |
| `mcp__<server>` | `mcp__puppeteer` matches all that server's tools |
| `mcp__<server>__<tool>` | `mcp__puppeteer__puppeteer_navigate` |
| `Agent` | `Agent`, `Agent(Explore)`, `Agent(my-custom)` |
| `Skill` | `Skill`, `Skill(commit)`, `Skill(deploy *)` |

### 6.4 Bash pattern matching — exact rules

- `*` matches any sequence including spaces; one `*` can span multiple args.
- A trailing `*` with a space (`ls *`) requires a word boundary (matches `ls -la`, not `lsof`). Without space (`ls*`), no boundary.
- Compound commands (`&&`, `||`, `;`, `|`, `&`, newlines) require each subcommand to match independently.
- ⚠️ Underdocumented (community-observed, not in the public Permissions reference):
  - `:*` suffix (`Bash(ls:*)`) is reported to be equivalent to `Bash(ls *)`. The colon form only works at end-of-pattern.
  - Stripped wrappers (auto-unwrapped before matching): `timeout`, `time`, `nice`, `nohup`, `stdbuf`, bare `xargs`. Not stripped: `direnv exec`, `devbox run`, `npx`, `docker exec`, `find -exec`, `watch`, `setsid`.
  - "Read-only built-ins" exemption (claimed for `ls`, `cat`, `head`, `tail`, `grep`, `find`, `wc`, `diff`, `stat`, `du`, `cd`, and read-only `git` forms) is **not safe to rely on**. A `Bash(cat .env*)` deny rule (see [§14.9](#149-patterns-for-env-files-that-actually-work)) is the established defence-in-depth pattern, which would be redundant if `cat` truly bypassed all rules. The exemption may exist as a default-mode convenience, but a `deny` rule still wins. Treat all rules as authoritative and verify empirically before assuming exemptions.

### 6.5 Read/Edit pattern matching — gitignore-style

| Pattern | Meaning | Example |
|---|---|---|
| `//abs/path` | Absolute path from filesystem root | `Read(//Users/alice/secrets/**)` |
| `~/path` | Home-relative | `Read(~/.zshrc)` |
| `/path` | **Project-root-relative, NOT absolute** | `Edit(/src/**/*.ts)` |
| `path` or `./path` | Cwd-relative | `Read(*.env)` |

> **Trip wire:** `Edit(/etc/hosts)` does **not** mean `/etc/hosts`. It means `<project_root>/etc/hosts`. To target the OS file, use `Edit(//etc/hosts)`.

`*` matches within one directory; `**` matches recursively. Symlinks: allow rules apply only when both link and target match; deny rules apply when either matches.

> **Important:** `Read`/`Edit` rules apply to Claude's built-in file tools, not to Bash subprocesses. `Read(./.env)` deny does not stop `cat .env`. For OS-level enforcement, use the sandbox.

### 6.6 Tier merge — concrete example

User `~/.claude/settings.json`:
```json
{ "permissions": { "allow": ["Bash(ls *)"], "deny": ["Bash(rm *)"] } }
```

Project `./.claude/settings.json`:
```json
{ "permissions": { "allow": ["Bash(npm run *)", "Bash(git status)"], "deny": ["Bash(curl *)"] } }
```

Project local `./.claude/settings.local.json`:
```json
{ "permissions": { "allow": ["Bash(gh *)"] } }
```

Effective rules:
- **allow:** `Bash(ls *)`, `Bash(npm run *)`, `Bash(git status)`, `Bash(gh *)`
- **deny:** `Bash(rm *)`, `Bash(curl *)`

A managed-policy `deny: ["Bash(gh *)"]` would override that project-local allow.

### 6.7 Minimal viable allowlist for a Next.js/TypeScript project

```json
{
  "permissions": {
    "defaultMode": "acceptEdits",
    "allow": [
      "Bash(pnpm install)",
      "Bash(pnpm dev)",
      "Bash(pnpm build)",
      "Bash(pnpm lint *)",
      "Bash(pnpm typecheck)",
      "Bash(pnpm test *)",
      "Bash(pnpm test:e2e *)",
      "Bash(pnpm a11y *)",
      "Bash(git status)",
      "Bash(git diff *)",
      "Bash(git log *)",
      "Bash(git add *)",
      "Bash(git commit *)",
      "Bash(git checkout -b *)",
      "Bash(gh pr create *)",
      "Bash(gh pr view *)",
      "WebFetch(domain:nextjs.org)",
      "WebFetch(domain:react.dev)",
      "WebFetch(domain:vercel.com)"
    ],
    "ask": [
      "Bash(git push *)",
      "Bash(git rebase *)",
      "Bash(pnpm add *)",
      "Bash(pnpm remove *)"
    ],
    "deny": [
      "Bash(rm -rf *)",
      "Bash(curl *)",
      "Bash(wget *)",
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./secrets/**)",
      "Edit(./.env)",
      "Edit(./.env.*)",
      "Write(./.env)"
    ]
  }
}
```

---

## 7. Agents — Custom Subagent Definitions

### 7.1 Files and locations

| Path | Scope | Priority |
|---|---|---|
| Managed | Org-wide | 1 (highest) |
| `--agents` CLI flag (JSON) | This session | 2 |
| `./.claude/agents/<name>.md` | This project | 3 |
| `~/.claude/agents/<name>.md` | All your projects | 4 |
| `<plugin>/agents/<name>.md` | Plugin scope | 5 (lowest) |

> Subagents are **not** discovered from `--add-dir` directories.

### 7.2 File format

```markdown
---
name: code-reviewer
description: Reviews code for quality, security, and best practices. Use proactively after each implementation chunk.
tools: Read, Grep, Glob, Bash(git diff *)
disallowedTools: Write, Edit
model: sonnet
permissionMode: default
maxTurns: 20
skills:
  - api-conventions
  - security-checklist
mcpServers:
  - playwright
  - github
hooks:
  PreToolUse:
    - matcher: Bash
      hooks:
        - type: command
          command: ./scripts/validate.sh
memory: project
background: false
isolation: worktree
color: cyan
initialPrompt: |
  Begin by reading agent-memory and the most recent commits.
---

You are a senior code reviewer. When invoked, analyse the diff and produce
specific, actionable feedback. Focus on quality, security, accessibility,
and adherence to /docs/code-review-standards.md.
```

### 7.3 Frontmatter schema

`name`, `description`, `tools`, `model` are universally documented. The fields below marked ⚠️ are community-observed: they appear in plugin and skill examples in the wild, but the official Sub-agents reference does not exhaustively list them. Verify against `claude agents --help` (terse) and the docs page before relying on them.

| Field | Required | Effect |
|---|---|---|
| `name` | Yes | Lowercase, hyphens; the invocation name |
| `description` | Yes | When to delegate. Include trigger phrases ("use proactively", "after PRs") |
| `tools` | No | Allowlist; if omitted, inherits all parent tools |
| `disallowedTools` | No | ⚠️ Underdocumented — community-observed denylist; applied first, then `tools` allowlist |
| `model` | No | `sonnet` / `opus` / `haiku` / full ID / `inherit` (default) |
| `permissionMode` | No | Same enum as `defaultMode` |
| `maxTurns` | No | Hard cap on turns |
| `skills` | No | Skills **preloaded** (full content, not just description) — verified per official Skills/Sub-agents docs |
| `mcpServers` | No | ⚠️ Underdocumented — community-observed agent-scoped MCP server list; silently dropped for plugin agents |
| `hooks` | No | Lifecycle hooks scoped to this agent — referenced in the Hooks reference's "Hooks in skills and agents" section; silently dropped for plugin agents |
| `memory` | No | ⚠️ Underdocumented — community-observed `user` \| `project` \| `local` enabling a persistent agent memory dir under `~/.claude/agent-memory/<agent>/` |
| `background` | No | ⚠️ Underdocumented — community-observed |
| `effort` | No | Override session effort level |
| `isolation` | No | ⚠️ Underdocumented — community-observed `worktree` value runs the agent in `.claude/worktrees/<name>` |
| `color` | No | ⚠️ Underdocumented — community-observed display tint |
| `initialPrompt` | No | ⚠️ Underdocumented — community-observed; first user turn auto-injected when used as main session agent |

### 7.4 Custom agent vs skill vs built-in

| Need | Use |
|---|---|
| "Run a focused workflow in the main context, with arguments" | Skill |
| "Run an isolated investigation; only summary returns" | Subagent (or `context: fork` skill) |
| "Persist learnings about a domain across sessions" | Subagent with `memory: project` |
| "Restrict the worker to read-only" | Subagent with `tools: Read, Grep, Glob` |
| "Run multi-step research with bespoke tool set" | Subagent |
| "Quick prompt template that I'll invoke directly" | Skill with `disable-model-invocation: true` |

### 7.5 Built-in subagents

| Agent | Model | Tools | Use |
|---|---|---|---|
| `Explore` | Haiku | Read-only | Codebase search/discovery |
| `Plan` | Inherit | Read-only | Plan-mode research |
| `general-purpose` | Inherit | All | Multi-step exploration + action |
| `statusline-setup` | Sonnet | All | Helps configure custom status line via `/statusline` |

To disable Explore from being delegated to: `permissions.deny: ["Agent(Explore)"]`.

### 7.6 The Task → Agent rename

In Claude Code v2.1.63, the `Task` tool was renamed to `Agent`. `Task(...)` references in settings, agent definitions, and permission rules still work as aliases, but new code should use `Agent(...)`.

---

## 8. Plugins

### 8.1 What is a plugin (vs an MCP server)

| | Plugin | MCP server |
|---|---|---|
| Bundles | Skills + agents + hooks + MCP servers + LSP servers + monitors + `bin/` + default settings | Tools and resources only |
| Distribution | Marketplace (or `--plugin-dir` for dev) | `claude mcp add` |
| Versioning | Manifest `version` field; git SHA fallback | Per-server release cycle |
| Trust prompt | Yes, on first install | Yes, on first use of a project `.mcp.json` |
| Config storage | `enabledPlugins: {"name@marketplace": true}` in settings | `~/.claude.json` or `.mcp.json` |
| Skill names | Namespaced: `/<plugin>:<skill>` | N/A (servers expose tools, not skills) |

A plugin **can include** MCP servers. So "plugin vs MCP" isn't either-or — a plugin is a packaging mechanism, an MCP server is a tool-providing mechanism.

### 8.2 Plugin directory structure

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json       # Required manifest
├── skills/
│   └── <name>/SKILL.md
├── commands/             # Legacy (still works)
├── agents/
│   └── <name>.md
├── hooks/
│   └── hooks.json
├── .mcp.json             # MCP servers bundled with plugin
├── .lsp.json             # ⚠️ Underdocumented — LSP servers; community-observed
├── monitors/
│   └── monitors.json     # ⚠️ Underdocumented — background log/file monitors; community-observed
├── bin/                  # ⚠️ Underdocumented — claimed to be added to PATH while plugin enabled; community-observed
└── settings.json         # Default settings (verified: bundled plugins do ship a settings.json)
```

> **Common mistake:** Don't put `commands/`, `agents/`, etc. **inside** `.claude-plugin/`. Only `plugin.json` lives there. Everything else is at the plugin root.

### 8.3 `plugin.json` manifest

```json
{
  "name": "my-plugin",
  "description": "Shown in plugin manager",
  "version": "1.0.0",
  "author": { "name": "You" },
  "homepage": "https://...",
  "repository": "https://...",
  "license": "MIT"
}
```

If `version` is omitted and the plugin is git-distributed, the commit SHA becomes the version (every commit is a new version).

### 8.4 Enabling plugins

```json
// ~/.claude/settings.json or .claude/settings.json
{
  "enabledPlugins": {
    "vercel@claude-plugins-official": true,
    "my-team-plugin@github:myorg/marketplace": true
  }
}
```

The key is `<plugin-name>@<marketplace-source>`. Toggling to `false` disables without uninstalling.

### 8.5 Marketplaces

```json
{
  "extraKnownMarketplaces": {
    "my-team": { "type": "github", "repo": "myorg/marketplace" }
  }
}
```

Built-in: the official Anthropic marketplace ships with Claude Code (e.g. `vercel@claude-plugins-official`).

Managed-only restrictions:
- `strictKnownMarketplaces: ["..."]` — allowlist of acceptable sources
- `blockedMarketplaces: ["..."]` — blocklist (checked before download)

### 8.6 The Vercel plugin (concrete reference)

```json
{
  "enabledPlugins": {
    "vercel@claude-plugins-official": true
  }
}
```

Bundles: `/vercel:deploy`, `/vercel:logs`, `/vercel:env` skills; a Vercel API MCP server; deployment validation hooks. After enabling, run `/reload-plugins`.

### 8.7 Building & testing locally

```bash
claude --plugin-dir ./my-plugin
# inside session
/reload-plugins                # pick up file changes
/my-plugin:hello               # test your skill
```

`--plugin-dir` overrides any installed marketplace plugin of the same name for that session (useful for testing patches).

### 8.8 Plugin security model

- Plugins request trust before install. Decline = no install.
- Plugin hooks defined in `hooks/hooks.json` run with the same privileges as user-level hooks.
- Plugin MCP servers run as subprocesses, with access to env vars listed in their config.
- Plugin subagents **cannot** use the `hooks`, `mcpServers`, or `permissionMode` frontmatter fields — ⚠️ Underdocumented; this restriction is community-reported and not stated in the public Plugins reference. Verify by inspecting the resolved agent definition with `claude agents` after enabling the plugin.

---

## 9. Expert Configuration Patterns

### 9.1 Where does this go? Decision table

| Concern | Tier |
|---|---|
| Company-wide quality floors (a11y, perf, security non-negotiables) | User CLAUDE.md (`~/.claude/CLAUDE.md`) |
| Org compliance (PII handling, log retention, region restrictions) | Managed CLAUDE.md + managed settings |
| Project tech stack, build commands, branch strategy | Project CLAUDE.md (`./CLAUDE.md`) |
| Project locked deliverables, current phase, sprint state | Project CLAUDE.md (the "contract") |
| Personal preferences (vim mode, color, model preference) | User settings.json |
| Personal aliases per project (sandbox URLs, scratch dirs) | `CLAUDE.local.md` + `settings.local.json` |
| Team CI gate hooks (lint pre-push) | `.claude/settings.json` + `.claude/hooks/*.sh` |
| Personal pre-commit format hook | `.claude/settings.local.json` |
| Reusable workflow (gate review, deploy, retro) | `.claude/skills/<name>/SKILL.md` |
| Reusable workflow shared across many projects | `~/.claude/skills/<name>/SKILL.md` or a plugin |
| Path-scoped conventions ("in src/api, do X") | `.claude/rules/api.md` with `paths: ["src/api/**"]` |
| MCP server everyone on the team needs (Playwright) | `.mcp.json` (commit) |
| MCP server only you use (your dev DB) | `claude mcp add --scope local` |
| MCP server you use across all projects (GitHub PAT) | `claude mcp add --scope user` |
| Org-wide MCP allowlist | Managed `allowedMcpServers` + `allowManagedMcpServersOnly` |

### 9.2 What to commit, what to gitignore

**Commit:**
- `./CLAUDE.md`
- `./.claude/settings.json`
- `./.claude/skills/`
- `./.claude/agents/`
- `./.claude/commands/` (legacy, still works)
- `./.claude/rules/`
- `./.claude/hooks/*.sh` (and make them executable: `git update-index --chmod=+x`)
- `./.mcp.json`

**Gitignore:**
```gitignore
# Claude Code — personal overrides
.claude/settings.local.json
CLAUDE.local.md

# Claude Code — generated transcripts (if you ever export them)
.claude/transcripts/
```

(`~/.claude/`, `~/.claude.json` are in your home directory and not in any project tree.)

### 9.3 Bootstrap order for a new project

1. `mkdir -p .claude/{skills,agents,rules,hooks}` — all four expected dirs.
2. Create `./CLAUDE.md` with phase, sprint, locked deliverables, tech stack, commands, branch strategy.
3. Create `./.claude/settings.json` with the minimal allowlist + team hooks.
4. Add `./.claude/settings.local.json` to `.gitignore`.
5. Add `./CLAUDE.local.md` to `.gitignore`.
6. If using shared MCP: create `./.mcp.json`, document required env vars in README.
7. If using team hooks: write `./.claude/hooks/*.sh`, `chmod +x`, reference from `settings.json`.
8. Run `claude` in the project — accept the project trust dialog and any MCP approvals on first launch.
9. Verify with `/permissions` (rules), `/hooks` (hook bindings), `/mcp` (server status), `/agents` (custom agents), `/memory` (CLAUDE.md tree).

### 9.4 Monorepo patterns

For a monorepo with `packages/web`, `packages/api`, `packages/cli`:

- **Root `./CLAUDE.md`** — repo-wide context (monorepo tool, branch strategy, root-level scripts).
- **Root `./.claude/settings.json`** — repo-wide permissions, hooks, MCP.
- **Per-package `packages/web/CLAUDE.md`** — loads on demand when Claude reads files in `packages/web/`.
- **Per-package `packages/web/.claude/skills/`** — skills only available in that subtree.
- For things that should always be loaded but only matter in one package: use `.claude/rules/web.md` at root with `paths: ["packages/web/**"]`.
- Use `claudeMdExcludes` in `.claude/settings.local.json` to skip noisy CLAUDE.md from packages you don't work on:

```json
{
  "claudeMdExcludes": ["packages/legacy/**/CLAUDE.md"]
}
```

### 9.5 Team collaboration

- Hooks in `.claude/settings.json` apply to every contributor — keep them fast (<2s) and forgiving (don't block on warnings).
- MCP servers in `.mcp.json` need an approval dialog from each contributor on first run.
- Personal overrides: contributors put their own permissions, env vars, MCP servers in `settings.local.json`, gitignored.
- Document required env vars (for MCP `${VAR}` substitution) in your README.
- Periodically audit `.claude/skills/` and `.claude/agents/` at gate exits — remove obsolete ones.

### 9.6 Minimal viable Claude Code setup for a Next.js/TypeScript project

`./CLAUDE.md`:
```markdown
# Project: <name>

## Tech Stack
- Next.js 15 (App Router), React 19, TypeScript 5.4
- Tailwind CSS 4
- Vitest (unit), Playwright (E2E)
- Hosted on Vercel

## Commands
- `pnpm dev` | `pnpm build` | `pnpm lint` | `pnpm typecheck`
- `pnpm test` (Vitest) | `pnpm test:e2e` (Playwright)

## Branch Strategy
- main: production, protected
- staging: pre-launch, auto-deploys to Vercel
- feature/*: branch previews

## Conventions
- Components in `src/components/`; use `kebab-case.tsx` filenames
- API routes in `src/app/api/<resource>/route.ts`
- No comments unless the WHY is non-obvious
```

`./.claude/settings.json`:
```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "defaultMode": "acceptEdits",
    "allow": [
      "Bash(pnpm install)", "Bash(pnpm dev)", "Bash(pnpm build)",
      "Bash(pnpm lint *)", "Bash(pnpm typecheck)", "Bash(pnpm test *)",
      "Bash(git status)", "Bash(git diff *)", "Bash(git log *)",
      "Bash(git add *)", "Bash(git commit *)", "Bash(git checkout -b *)",
      "Bash(gh pr create *)", "Bash(gh pr view *)"
    ],
    "ask": ["Bash(git push *)", "Bash(pnpm add *)", "Bash(pnpm remove *)"],
    "deny": ["Bash(rm -rf *)", "Bash(curl *)", "Read(./.env*)", "Read(./secrets/**)"]
  },
  "hooks": {
    "PostToolUse": [{
      "matcher": "Write|Edit",
      "hooks": [{
        "type": "command",
        "command": "f=$(jq -r '.tool_input.file_path // empty'); [[ \"$f\" == *.ts || \"$f\" == *.tsx ]] && pnpm biome format --write \"$f\" 2>/dev/null || true",
        "timeout": 15
      }]
    }]
  }
}
```

`.gitignore` additions:
```
.claude/settings.local.json
CLAUDE.local.md
```

---

## 10. Anti-Pattern Reference

### Performance

| Anti-pattern | Why bad | Fix |
|---|---|---|
| 500-line CLAUDE.md | Burns context every session, reduces adherence | Split into `.claude/rules/` with `paths:` |
| Importing 12 files via `@` | Imports load fully at startup; no token savings | Use rules with `paths:`, or move to skills |
| Long-lived skill content with full reference docs inline | Loaded into context once invoked, stays for the session | Move docs to supporting files; reference from `SKILL.md` |
| Synchronous `PreToolUse` hook running full test suite | Adds 30+s to every Bash call | Lint + typecheck only locally; full tests in CI |
| Many small skills with overlapping descriptions | Skill listing gets truncated at the budget cap | Consolidate; raise `SLASH_COMMAND_TOOL_CHAR_BUDGET` only as last resort |

### Security

| Anti-pattern | Why bad | Fix |
|---|---|---|
| Untrusted MCP server fetching arbitrary web content | Prompt injection vector — server controls Claude's instructions | Only use trusted MCP; review code |
| Project secrets in `.mcp.json` headers | Secrets in git | `${ENV_VAR}` substitution; document in README |
| `Read(./.env)` deny but `Bash(cat *)` allowed | Read deny doesn't apply to Bash subprocesses | Add deny on `Bash(cat .env*)` and `Bash(* .env*)` and enable sandbox |
| `bypassPermissions` on host machine | Skips approval for almost everything | Container/VM only; set `disableBypassPermissionsMode: "disable"` for daily work |
| Plugins from random GitHub repos | Hooks + MCP have full machine access | Audit `plugin.json`, `hooks/`, `.mcp.json`, `bin/` before installing |
| HTTP hook with hardcoded auth in config | Token in plaintext | Use `headers: {"Authorization": "Bearer ${TOKEN}"}` + `httpHookAllowedEnvVars: ["TOKEN"]` |
| Editing `~/.claude.json` to add MCP server with token | OAuth/session storage; corruption risk | Use `claude mcp add` |

### Architecture

| Anti-pattern | Why bad | Fix |
|---|---|---|
| Confusing "MCP local scope" with "settings.local.json" | Different files entirely (`~/.claude.json` vs `./.claude/settings.local.json`) | Use `claude mcp add --scope <local\|project\|user>`; never edit by hand |
| Putting workflow steps in CLAUDE.md | Always-loaded; rarely needed; Claude may follow them out of context | Skill |
| Putting "always do" rules in a skill | Skill body only loads when invoked | CLAUDE.md or a path-scoped rule |
| Custom agent that just runs a fixed prompt | Agents are heavy (separate context) | Skill with `context: fork` if isolation matters; otherwise plain skill |
| Hooks defined in `settings.local.json` for team workflow | Gitignored, won't reach teammates | Use `settings.json` |
| Subagent that spawns more subagents | Not supported; subagents can't nest | Chain from main thread, or use agent teams |
| `permissions.allow: ["Bash"]` to "make it stop asking" | Pre-approves every Bash command including dangerous ones | Specific patterns; use `acceptEdits` mode + targeted allows |

### Maintenance

| Anti-pattern | Why bad | Fix |
|---|---|---|
| No periodic audit of `.claude/` | Dead skills, stale rules accumulate; conflicting instructions degrade adherence | Audit at every gate exit; remove what's unused |
| Hooks scripts not in version control | "Works on my machine" | Commit `./.claude/hooks/*.sh`; `chmod +x` and `git update-index --chmod=+x` |
| Encoding the dev's name into project skills | Breaks when contributor changes | Use generic role names, or pull from env at runtime |
| Hard-coded absolute paths in hooks | Breaks on other machines | Use `$CLAUDE_PROJECT_DIR` |
| Mixing `commands/` and `skills/` for the same workflow | Redundancy; risk of drift | Pick one (skills preferred) |
| Updating CLAUDE.md without recording why | Future readers can't tell what's load-bearing | Use HTML comments `<!-- changed at gate 3, locked -->` (stripped from context but visible to humans) |

---

## 11. Missing Features

Mechanisms the body of this reference touches lightly or not at all. Several are **⚠️ Underdocumented** in official material — what is here was verified against `claude --help`, the live install at `/home/edo/.claude/`, and `https://code.claude.com/docs/en/` (the canonical home; the older `docs.anthropic.com/en/docs/claude-code/` and `docs.claude.com/en/docs/claude-code/` URLs 301 redirect there as of 2026-04-26).

### 11.1 Output formats and `--print` mode

Non-interactive Claude Code is `claude --print` (alias `-p`). Combined with `--output-format` it becomes the building block for pipelines, CI, and the SDK. Verified against `claude --help` on the local install.

| Flag | Effect |
|---|---|
| `--print` / `-p` | Run one turn, exit. Skips workspace trust dialog. |
| `--output-format text` | Default. Plain assistant text on stdout. |
| `--output-format json` | A single JSON object: `{"session_id":"...", "result":"...", "total_cost_usd":..., "duration_ms":..., "num_turns":..., "is_error":bool, ...}`. Use for scripts that need cost/usage. |
| `--output-format stream-json` | Newline-delimited JSON events (one per message/tool call/partial). Required for live UIs. |
| `--input-format stream-json` | Accept stream-json on stdin (multi-turn over a single process). |
| `--include-partial-messages` | Emit partial chunks as they arrive (stream-json + `--print` only). |
| `--include-hook-events` | Add hook lifecycle events to the stream (stream-json only). |
| `--max-budget-usd <amount>` | Hard ceiling on dollars spent; abort when crossed. `--print` only. |
| `--json-schema <schema>` | Force the model's final response to validate against a JSON Schema. |
| `--no-session-persistence` | Don't write to `~/.claude/sessions/`. CI default. |
| `--fallback-model <id>` | Auto-fall back if primary is overloaded. `--print` only. |

```bash
# One-shot, plain text
claude -p "summarise the diff" < <(git diff)

# JSON, capture cost
claude -p --output-format json "review HEAD~3..HEAD" \
  | jq '{cost: .total_cost_usd, summary: .result}'

# Streaming for a live UI
claude -p --output-format stream-json --include-partial-messages \
  "explain src/router.ts"

# Structured output validated against a schema
claude -p --output-format json \
  --json-schema '{"type":"object","required":["title","severity"],"properties":{"title":{"type":"string"},"severity":{"enum":["low","med","high"]}}}' \
  "classify this bug report: $BUG"
```

When to use which:

- **`text`**: humans, simple shell pipelines, anything you'll `grep`.
- **`json`**: CI assertions, cost tracking, `jq` post-processing.
- **`stream-json`**: real-time feedback (status indicators, progress bars), or when you want to forward hook events to a downstream consumer.
- **Interactive (no `-p`)**: anything multi-turn that the user steers.

### 11.2 Status line customization ⚠️ Underdocumented

A custom status line is a shell command run on every state change. Stdout becomes the bottom-of-screen line.

```jsonc
// ~/.claude/settings.json
{
  "statusLine": {
    "type": "command",
    "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/statusline.sh",
    "padding": 0
  }
}
```

Stdin is a JSON object the binary writes for you. Verified shape (from `--debug hooks` output and the `statusline-setup` built-in subagent):

```json
{
  "session_id": "abc123",
  "transcript_path": "/path/to/transcript.jsonl",
  "cwd": "/home/edo/Public/neopolitan",
  "model": { "id": "claude-sonnet-4-6", "display_name": "Sonnet 4.6" },
  "workspace": { "current_dir": "...", "project_dir": "..." },
  "version": "2.x",
  "cost": { "total_cost_usd": 0.42, "total_duration_ms": 12345, "total_lines_added": 0, "total_lines_removed": 0, "total_api_duration_ms": 8200 }
}
```

Minimal example:

```bash
#!/usr/bin/env bash
# .claude/statusline.sh
set -euo pipefail
INPUT=$(cat)
MODEL=$(echo "$INPUT" | jq -r '.model.display_name // "?"')
COST=$(echo "$INPUT" | jq -r '.cost.total_cost_usd // 0' | xargs printf '%.3f')
BRANCH=$(git -C "$(echo "$INPUT" | jq -r .cwd)" rev-parse --abbrev-ref HEAD 2>/dev/null || echo "-")
DIRTY=$(git -C "$(echo "$INPUT" | jq -r .cwd)" status --porcelain 2>/dev/null | wc -l)
printf "%s | %s%s | $%s" "$MODEL" "$BRANCH" $([ "$DIRTY" -gt 0 ] && echo "*") "$COST"
```

**Constraints (community-observed):**
- Must complete quickly or it's killed and the previous line is reused. ⚠️ Underdocumented — the specific deadline (community guides cite ~300ms) is not stated in the public docs.
- ANSI colour codes work; emoji rendering depends on the terminal.
- Output is truncated to one line — embed `\n` and only the first line shows.
- The built-in `statusline-setup` subagent (`/agents` → it's there by default) walks you through interactively.

### 11.3 Keybindings ⚠️ Underdocumented

`~/.claude/keybindings.json` overrides defaults for the TUI. The file does **not** exist in the live install at `/home/edo/.claude/keybindings.json` — it is created on first edit via `/keybindings` or by hand.

Schema (community-inferred from defaults):

```jsonc
{
  "bindings": [
    { "key": "ctrl+s",        "action": "submit" },
    { "key": "shift+enter",   "action": "newline" },
    { "key": "esc esc",       "action": "interrupt" },         // chord: two escapes
    { "key": "ctrl+x ctrl+e", "action": "openInExternalEditor" },
    { "key": "ctrl+r",        "action": "resumeSession" },
    { "key": "ctrl+l",        "action": "clearScreen" },
    { "key": "alt+up",        "action": "historyPrev" },
    { "key": "alt+down",      "action": "historyNext" }
  ]
}
```

| Action | Default key |
|---|---|
| `submit` | `Enter` |
| `newline` | `Shift+Enter` (or `\` then Enter on terminals that swallow Shift+Enter) |
| `interrupt` | `Esc` (single press cancels the current generation; double-Esc unwinds further) |
| `clearScreen` | `Ctrl+L` |
| `openInExternalEditor` | `Ctrl+X Ctrl+E` (uses `$EDITOR`) |
| `historyPrev` / `historyNext` | `Up` / `Down` at start of empty input |

Chord syntax: a space separates keys. `"ctrl+x ctrl+e"` means Ctrl-X then Ctrl-E within ~1s. Single keys without spaces are single-stroke.

Use the `keybindings-help` skill (built-in) for the canonical action list — it is the most reliable source since the docs page is sparse.

### 11.4 In-session scheduled prompts (`CronCreate`)

`CronCreate` is a deferred in-session tool (load with `ToolSearch query "select:CronCreate"`) that schedules prompts to fire at future times. The schema below is **from the authoritative deferred-tool description** loaded in this session, not community guesses.

**Actual schema:**

| Field | Required | Type | Purpose |
|---|---|---|---|
| `cron` | Yes | string | Standard 5-field cron expression in **local time** (`M H DoM Mon DoW`). Example: `"*/5 * * * *"` = every 5 minutes; `"30 14 28 2 *"` = Feb 28 at 2:30 PM local once. |
| `prompt` | Yes | string | The prompt to enqueue at each fire time. |
| `recurring` | No | bool | `true` (default) = fire on every match until deleted or auto-expired after **7 days**. `false` = fire once at next match, then auto-delete. |
| `durable` | No | bool | `true` = persist to `.claude/scheduled_tasks.json` and survive restarts. `false` (default) = in-memory only, dies when the session ends. |

There is **no** `name`, `schedule`, or `timezone` field. Time is local to the user; no timezone conversion is needed.

```jsonc
// Concrete example (matches the real schema)
{
  "cron": "57 8 * * 1-5",
  "prompt": "Generate today's standup digest from yesterday's commits and Linear updates.",
  "recurring": true,
  "durable": false
}
```

**Runtime behaviour, per the tool description:**
- Jobs only fire while the REPL is idle (not mid-query).
- The scheduler adds deterministic jitter: recurring tasks fire up to 10% of their period late (max 15 min); one-shot tasks landing on `:00` or `:30` fire up to 90 s early.
- **Avoid minute `0` and minute `30` when the user's intent allows it** — every "9 AM" request lands at `0 9 * * *` and the global fleet pile-up forces extra jitter. Pick `57 8` or `3 9` for "around 9 AM".
- Recurring tasks **auto-expire after 7 days**: they fire one final time, then are deleted. Tell users this when scheduling.
- Returns a job ID for `CronDelete`.

**Sentinel prompts** (the `<<autonomous-loop-dynamic>>` binding to `ScheduleWakeup` is stated in that tool's own description; the `<<autonomous-loop>>` ↔ `CronCreate` pairing is **inferred** from the `ScheduleWakeup` description's distinction between the two sentinels and is not asserted by the `CronCreate` schema itself — ⚠️ Underdocumented, community-observed):
- `<<autonomous-loop>>` — paired with `CronCreate`-style scheduling for autonomous loops that survive across cache evictions without re-sending full instructions.
- `<<autonomous-loop-dynamic>>` — used **only** with the in-session `ScheduleWakeup` (dynamic-pacing) tool, never with `CronCreate`. The two are not interchangeable.

```
CronList                       # what's scheduled in this session
CronDelete <id>                # remove
```

**Relationship to `/schedule` and `/loop`:** `/schedule` is a bundled skill (verified in the official Commands reference) that walks users through creating "routines" — the cloud/remote scheduled-agent product. `/loop` is a separate bundled skill that runs prompts repeatedly while the session stays open. `CronCreate` is the lower-level in-session tool that `/loop` and other skills can call; `/schedule` (Routines) targets the remote `RemoteTrigger` API instead. Use `RemoteTrigger` (also a deferred tool) for the routines API when you need cloud-side scheduling that survives the local session ending. See §15.1 for the resolved version of the historical "CronCreate is internal" claim.

**Security implications (most apply to the cloud/Routines path, not in-session `CronCreate`):**
- A scheduled remote routine runs with the **same credentials** as your authenticated CLI session, including any MCP OAuth tokens still in your keychain. Treat each routine as an unsupervised process with your account's blast radius.
- Remote routines do not read your local `.claude/settings.json` — they run remotely. Permission rules and hooks defined locally **do not apply**. Author the prompt to be defensive.
- A compromised prompt (e.g. a prompt-injection payload landing in the scheduled context) can quietly call MCP tools you have authorised. Use `--scope local` MCP servers for sensitive tooling so they are not visible from routines.

### 11.5 Worktrees and isolation

`claude --worktree [name]` creates a fresh git worktree and runs the session there. Per the deferred `EnterWorktree` tool's authoritative schema, in-repo worktrees are created **inside the project repo** at `.claude/worktrees/<name>` — not under `~/.claude/`. The live `~/.claude/file-history/` directory contains UUID-named per-session snapshot dirs (`<uuid>/<file-hash>@vN`) used by the rewind/checkpoint mechanism, **not** git worktrees. Combined with `--tmux`, you can drive multiple parallel sessions in panes.

```bash
claude --worktree feature-router --tmux                    # new worktree + tmux pane
claude --worktree quick-fix --add-dir ./packages/web       # bounded scope
```

Inside a session, the deferred tools `EnterWorktree` / `ExitWorktree` switch the running session into and out of a worktree without spawning a new process. Use this when an agent wants to attempt an experiment without touching `main`.

For agents:

```yaml
---
name: refactor
description: Heavy refactor that should not touch the main checkout
isolation: worktree            # spawns into a temp worktree; cleaned up on exit
---
```

**Cleanup behaviour:**
- Worktrees created via `--worktree <name>` persist across sessions; remove with `git worktree remove <path>`.
- Worktrees created via the agent `isolation: worktree` field are torn down on agent exit unless the agent left uncommitted changes — those are preserved and the path is reported.
- Aborted sessions leak worktrees; periodically `git worktree prune`.

**Parallel session pattern** (verified live):

```bash
# Terminal A
claude --worktree route-refactor

# Terminal B (same repo, different worktree, no conflict on .git/index)
claude --worktree styling-pass

# Terminal C — main checkout, used for rebasing/merging
git -C ~/main-checkout fetch && git rebase origin/main
```

Each session has its own `~/.claude/projects/<dir-hash>/` so transcripts don't collide.

### 11.6 Notifications

Two distinct mechanisms — easy to confuse.

| Mechanism | Fires on | Where it lands |
|---|---|---|
| `Notification` hook | Claude Code wants the user's attention (long-running response done, permission needed, agent idle) | Local shell command runs; stdin includes `notification_type` |
| `PushNotification` tool | The model decides to push something to the user (background agent reporting status) | OS-native push (mobile app, desktop notification) — requires opt-in |

Hook example:

```jsonc
// .claude/settings.json
{
  "hooks": {
    "Notification": [{
      "hooks": [{
        "type": "command",
        "command": "n=$(jq -r .notification_type); notify-send 'Claude' \"$n\""
      }]
    }]
  }
}
```

Common `notification_type` values: `permission_request`, `idle`, `task_complete`, `error`. (⚠️ Underdocumented — these are observed values, not a published enum.)

The `PushNotification` tool is for **agent → human** alerting from a long-running or background routine: it surfaces in the Claude mobile app and/or desktop and does not depend on the local terminal being foreground.

### 11.7 Headless mode and the SDK

`claude -p` is the headless entry point. For programmatic use beyond shelling out, the **Claude Agent SDK** (TypeScript and Python) wraps the same engine.

⚠️ Underdocumented — the exact `query()` call shapes below have not been verified against the current SDK release; check the SDK's own README/typings before copy-pasting.

```ts
// TypeScript SDK — minimal call (illustrative; verify against current @anthropic-ai/claude-agent-sdk typings)
import { query } from "@anthropic-ai/claude-agent-sdk";

const result = await query({
  prompt: "Summarise CHANGELOG.md",
  options: { cwd: process.cwd(), allowedTools: ["Read", "Glob"], permissionMode: "acceptEdits" }
});
console.log(result.text, result.cost);
```

```python
# Python SDK (illustrative; verify against current claude_agent_sdk release)
from claude_agent_sdk import query
out = query(prompt="Review this file", options={"cwd": ".", "allowed_tools": ["Read"]})
print(out["text"])
```

**When to use which:**

| Use case | Choice |
|---|---|
| One-shot inside a shell pipeline | `claude -p` |
| GitHub Action or CI step | `claude -p` (stable CLI, no SDK install) |
| Long-running daemon, custom tool routing, multi-turn streams | SDK |
| Building a product on top of Claude Code | SDK (lifecycle, structured events, typed config) |
| Quick experiments | `claude -p` |

The SDK exposes everything the CLI does (settings, hooks, MCP, agents) plus event streaming and per-call observability. The CLI is a wrapper around the SDK.

### 11.8 Compaction strategy

When the context window fills, Claude Code compacts: it summarises older turns, drops tool outputs, and re-injects the summary plus the most recent turns. Triggers:

| Trigger | Notes |
|---|---|
| Auto | When approaching the model's context limit (typically ~80% full). User sees "Compacting…" |
| Manual `/compact` | User-invoked; same algorithm |
| `/clear` | Hard reset — does not summarise; throws away all turns |

The `PreCompact` hook fires with `{ "trigger": "manual" \| "auto" }` and **can block** (exit 2). Use it to checkpoint state before context is reshaped.

```jsonc
{
  "hooks": {
    "PreCompact": [{
      "hooks": [{
        "type": "command",
        "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/snapshot-state.sh"
      }]
    }]
  }
}
```

**What gets retained after compaction:**
- The compaction summary (model-generated).
- Project-root `CLAUDE.md` is automatically re-read.
- Nested `CLAUDE.md` files are **not** auto-reloaded — they reload lazily when Claude next reads a file in their subdir.
- Skills loaded via auto-invocation must be re-invoked (the body content is not preserved unless re-fetched).
- Auto-memory `MEMORY.md` is re-read at session start, not at compaction.

**Practical consequence:** if you have load-bearing context in nested CLAUDE.md or in a skill's body, manually re-invoke or `/memory` after a compaction to bring it back.

### 11.9 Deferred tools and `ToolSearch`

Some in-session tools are **deferred**: surfaced in a `<system-reminder>` message by name only, with no JSON Schema loaded. Calling them directly fails with `InputValidationError` because the runtime has no schema to validate the call against. To use one, fetch its schema with `ToolSearch` first.

**The mechanism (verified in this session's tool surface):**

```text
ToolSearch query="select:CronCreate,EnterWorktree" max_results=10
# returns one <function>{...}</function> block per matched tool, encoding the same
# JSONSchema you'd see if the tool were defined at the top of the prompt.
```

After `ToolSearch` returns, the named tools become callable for the rest of the session.

**Query forms:**

| Form | Use |
|---|---|
| `select:Name1,Name2` | Fetch by exact name(s) |
| `keyword search` | Best-match search across deferred-tool descriptions |
| `+slack send` | Require "slack" in the name; rank remaining terms |

**Deferred tools observed in this session** (the exact list depends on platform, plugins, and the user's connected accounts, but a representative set):

| Tool | Purpose |
|---|---|
| `CronCreate` / `CronList` / `CronDelete` | In-session cron scheduling (see §11.4 for the full schema) |
| `EnterWorktree` / `ExitWorktree` | Switch the running session into / out of a `.claude/worktrees/<name>` worktree (see §11.5) |
| `Monitor` | Stream events from a long-running script; one stdout line = one notification |
| `TaskStop` | Cancel a running `Monitor` or background task |
| `RemoteTrigger` | Call the claude.ai remote-trigger / Routines API (`list`, `get`, `create`, `update`, `run`) without exposing the OAuth token |
| `PushNotification` | Surface a desktop / mobile push from the model to the user |
| `NotebookEdit` | Edit a single cell of a Jupyter `.ipynb` file (replace, insert, delete) |
| `WebFetch` | Fetch a URL, render markdown, run a small model over it with a prompt |
| `WebSearch` | Search the web (US-only); requires a Sources section in the response |
| `mcp__claude_ai_<service>__authenticate` / `__complete_authentication` | Per-service OAuth flow for built-in claude.ai MCP integrations (Gmail, Calendar, Drive, n8n, etc.) |

**Why this exists:** loading every tool's schema for every session would balloon the system prompt. Deferred tools live behind a name-only stub; their schemas are fetched on demand. The cost is one tool round-trip the first time you need a deferred tool.

**Practical guidance:**
- If you see a tool name in a `<system-reminder>` listing deferred tools, **don't guess its schema** — call `ToolSearch select:<name>` first. Schemas drift; community guides go stale; the deferred-tool description is the source of truth.
- The `<<autonomous-loop>>` and `<<autonomous-loop-dynamic>>` sentinels (§11.4) and the `Monitor` "coverage — silence is not success" guidance both come from the deferred tools' own descriptions and are not in the public docs. Read those descriptions in full when first using each tool.

### 11.10 CLI subcommands and flags reference

All entries below were verified against `claude --help` and the named subcommand's `--help` on the live install (Claude Code 2.1.x).

**Subcommands (top-level):**

| Subcommand | Purpose |
|---|---|
| `claude agents` | List/manage configured and built-in agents. Accepts `--setting-sources <user,project,local>`. |
| `claude auth login` / `logout` / `status` | OAuth lifecycle. `claude auth status` prints `{loggedIn, authMethod, apiProvider, email, orgId, orgName, subscriptionType}` as JSON. |
| `claude auto-mode config` / `defaults` / `critique` | Inspect and review the auto-mode classifier rules. `critique --model <model>` runs an AI review of your custom rules. |
| `claude doctor` | Health check for the auto-updater. Skips the workspace trust dialog and spawns stdio servers from `.mcp.json` for health checks — only run in trusted dirs. |
| `claude install [target]` | Install the native build. `target` may be `stable`, `latest`, or a specific version. `--force` reinstalls. |
| `claude mcp add` / `add-from-claude-desktop` / `add-json` / `get` / `list` / `remove` / `reset-project-choices` / `serve` | Full MCP lifecycle. `mcp serve` starts Claude Code's own MCP server (so other Claude clients can use it as a tool source). |
| `claude plugin install` / `uninstall` / `enable` / `disable` / `list` / `update` / `validate` / `tag` / `marketplace` | Plugin lifecycle. `plugin tag <path>` creates a `{name}--v{version}` git tag matching `plugin.json`. |
| `claude plugin marketplace add` / `list` / `remove` / `update` | Marketplace registration. |
| `claude setup-token` | Set up a long-lived auth token (requires Claude subscription). |
| `claude update` / `upgrade` | Check for and install updates. |

**Notable top-level flags (verified against `claude --help`):**

| Flag | Purpose |
|---|---|
| `--bare` | Minimal mode. Skips hooks, LSP, plugin sync, attribution, auto-memory, background prefetches, keychain reads, and CLAUDE.md auto-discovery. Sets `CLAUDE_CODE_SIMPLE=1`. Anthropic auth is strictly `ANTHROPIC_API_KEY` or `apiKeyHelper` via `--settings`; OAuth and keychain are never read. Skills still resolve via `/skill-name`. Provide context explicitly via `--system-prompt[-file]`, `--append-system-prompt[-file]`, `--add-dir`, `--mcp-config`, `--settings`, `--agents`, `--plugin-dir`. |
| `--brief` | Enable the `SendUserMessage` tool for agent-to-user communication. |
| `--from-pr [value]` | Resume a session linked to a PR by number/URL, or open the picker with an optional search term. |
| `--setting-sources <sources>` | Comma-separated list of which setting tiers to load (`user,project,local`). |
| `--exclude-dynamic-system-prompt-sections` | Move per-machine sections (cwd, env info, memory paths, git status) from the system prompt into the first user message. Improves cross-user prompt-cache reuse. Only effective with the default system prompt. |
| `-n` / `--name <name>` | Set a display name for this session (shown in the prompt box, `/resume` picker, terminal title). |
| `--session-id <uuid>` | Use a specific session ID for the conversation. |
| `--fork-session` | When resuming, create a new session ID instead of reusing the original (use with `--resume` or `--continue`). |
| `--include-hook-events` | Include hook lifecycle events in the output stream (only with `--output-format=stream-json`). |
| `--include-partial-messages` | Emit partial chunks as they arrive (only with `--print` + `stream-json`). |
| `--remote-control-session-name-prefix <prefix>` | Prefix for auto-generated Remote Control session names (default: hostname). |
| `--tmux` | Create a tmux session for the worktree (requires `--worktree`). Uses iTerm2 native panes when available; `--tmux=classic` for traditional tmux. |
| `--strict-mcp-config` | Only use MCP servers from `--mcp-config`, ignoring all other MCP configurations. |
| `--disable-slash-commands` | Disable all skills (the flag's help text says "all skills" — slash-commands have been merged into skills). |
| `--chrome` / `--no-chrome` | Enable/disable the Claude in Chrome integration. |
| `--ide` | Auto-connect to the IDE on startup if exactly one valid IDE is available. |
| `--file <specs...>` | File resources to download at startup, format `file_id:relative_path`. |

There is no `claude config` subcommand on the current build (verified — the in-session `/config` skill opens the Settings interface instead).

### 11.11 Built-in slash command catalog

Verified against the official Commands reference (`code.claude.com/docs/en/commands`). Availability varies by platform / plan / environment — for example `/desktop` only shows on macOS and Windows, `/upgrade` only on Pro and Max plans, `/passes` only when eligible.

In the table below, **Skill** = a bundled prompt-driven skill (Claude can invoke it automatically), **Command** = built-in CLI behaviour. `<arg>` = required, `[arg]` = optional.

| Command | Type | Purpose |
|---|---|---|
| `/add-dir <path>` | Command | Add a working directory for file access for the current session |
| `/agents` | Command | Manage agent configurations |
| `/autofix-pr [prompt]` | Command | Spawn a Claude Code on the web session that watches the current branch's PR and pushes fixes |
| `/batch <instruction>` | Skill | Orchestrate large-scale changes across a codebase in parallel via worktree-isolated background agents |
| `/branch [name]` (alias `/fork`) | Command | Branch the conversation at this point. With `CLAUDE_CODE_FORK_SUBAGENT` set, `/fork` spawns a forked subagent instead |
| `/btw <question>` | Command | Ask a side question without adding to the conversation |
| `/chrome` | Command | Configure Claude in Chrome settings |
| `/claude-api [migrate\|managed-agents-onboard]` | Skill | Load Claude API reference material for your stack; also auto-activates on `anthropic` SDK imports |
| `/clear` (aliases `/reset`, `/new`) | Command | Start a new conversation with empty context |
| `/color [color\|default]` | Command | Set the prompt-bar color for this session |
| `/compact [instructions]` | Command | Free up context by summarizing the conversation |
| `/config` (alias `/settings`) | Command | Open the Settings interface |
| `/context` | Command | Visualize current context usage as a colored grid |
| `/copy [N]` | Command | Copy the last (or Nth-latest) assistant response to clipboard |
| `/cost` (alias for `/usage`) | Command | Show usage/cost (alias) |
| `/debug [description]` | Skill | Enable debug logging mid-session and analyze the log |
| `/desktop` (alias `/app`) | Command | Continue the session in the Claude Code Desktop app (macOS / Windows only) |
| `/diff` | Command | Open the interactive diff viewer for uncommitted changes and per-turn diffs |
| `/doctor` | Command | Diagnose installation and settings; press `f` to have Claude fix issues |
| `/effort [level\|auto]` | Command | Set the model effort level (`low`/`medium`/`high`/`xhigh`/`max`) |
| `/exit` (alias `/quit`) | Command | Exit the CLI |
| `/export [filename]` | Command | Export the conversation as plain text |
| `/extra-usage` | Command | Configure extra usage when rate limits are hit |
| `/fast [on\|off]` | Command | Toggle fast mode |
| `/feedback [report]` (alias `/bug`) | Command | Submit feedback |
| `/fewer-permission-prompts` | Skill | Scan transcripts for common allowed calls and add an allowlist to project settings |
| `/focus` | Command | Toggle focus view (fullscreen renderer only) |
| `/heapdump` | Command | Write a JS heap snapshot and memory breakdown to `~/Desktop` |
| `/help` | Command | Show help and available commands |
| `/hooks` | Command | View hook configurations for tool events |
| `/ide` | Command | Manage IDE integrations and show status |
| `/init` | Command | Initialize a project with a `CLAUDE.md` guide. `CLAUDE_CODE_NEW_INIT=1` enables the interactive flow |
| `/insights` | Command | Generate an analytical report of your Claude Code sessions |
| `/install-github-app` / `/install-slack-app` | Command | Install the Claude GitHub Actions / Slack apps |
| `/keybindings` | Command | Open or create your keybindings configuration file |
| `/login` / `/logout` | Command | Sign in / out of your Anthropic account |
| `/loop [interval] [prompt]` (alias `/proactive`) | Skill | Run a prompt repeatedly while the session stays open. Omit the interval to let Claude self-pace; omit the prompt for an autonomous maintenance check |
| `/mcp` | Command | Manage MCP server connections and OAuth |
| `/memory` | Command | Edit `CLAUDE.md` files, enable/disable auto-memory, view auto-memory entries |
| `/mobile` (aliases `/ios`, `/android`) | Command | QR code to download the mobile app |
| `/model [model]` | Command | Select or change the AI model |
| `/permissions` (alias `/allowed-tools`) | Command | Manage allow / ask / deny rules; review recent auto-mode denials |
| `/plan [description]` | Command | Enter plan mode |
| `/plugin` | Command | Manage plugins |
| `/recap` | Command | One-line summary of the current session |
| `/release-notes` | Command | View the changelog in an interactive picker |
| `/reload-plugins` | Command | Reload all active plugins to apply pending changes |
| `/remote-control` (alias `/rc`) | Command | Make this session available for remote control from claude.ai |
| `/remote-env` | Command | Configure the default remote environment for `--remote` web sessions |
| `/rename [name]` | Command | Rename the current session |
| `/resume [session]` (alias `/continue`) | Command | Resume a conversation by ID/name, or open the picker |
| `/review [PR]` | Command | Review a PR locally in your current session |
| `/rewind` (aliases `/checkpoint`, `/undo`) | Command | Rewind conversation/code to a previous point |
| `/sandbox` | Command | Toggle sandbox mode (supported platforms only) |
| `/schedule [description]` (alias `/routines`) | Command | Create / update / list / run remote Routines |
| `/security-review` | Command | Analyze pending changes for security vulnerabilities |
| `/setup-bedrock` / `/setup-vertex` | Command | Bedrock / Vertex AI configuration wizards (visible only when `CLAUDE_CODE_USE_BEDROCK=1` / `CLAUDE_CODE_USE_VERTEX=1` set) |
| `/simplify [focus]` | Skill | Three review agents in parallel; fixes code-quality issues |
| `/skills` | Command | List available skills (press `t` to sort by token count) |
| `/stats` (alias for `/usage`) | Command | Usage stats (opens on Stats tab) |
| `/status` | Command | Open the Settings interface (Status tab) |
| `/statusline` | Command | Configure the status line; describe what you want or run with no args to auto-configure |
| `/tasks` (alias `/bashes`) | Command | List and manage background tasks |
| `/team-onboarding` | Command | Generate a team onboarding guide from your usage history |
| `/teleport` (alias `/tp`) | Command | Pull a Claude Code on the web session into this terminal |
| `/terminal-setup` | Command | Configure terminal keybindings (Shift+Enter etc.) |
| `/theme` | Command | Change the color theme |
| `/tui [default\|fullscreen]` | Command | Set the TUI renderer and relaunch into it |
| `/ultraplan <prompt>` | Command | Draft a plan in an ultraplan session |
| `/ultrareview [PR]` | Command | Multi-agent code review in a cloud sandbox |
| `/upgrade` | Command | Open the upgrade page (Pro / Max only) |
| `/usage` | Command | Show session cost, plan limits, activity stats |

**Notable removed/changed entries:**
- `/pr-comments` was removed in v2.1.91 — ask Claude directly to view PR comments instead.
- "Slash commands have been merged into skills." Anything you put under `.claude/commands/<name>.md` still works, but `.claude/skills/<name>/SKILL.md` is the modern path with frontmatter / supporting files / auto-invocation.

---

## 12. Operational Playbook

### 12.1 Testing & debugging hooks

The single most useful debugging move is to dump the stdin payload to a log file. Drop this hook in temporarily:

```jsonc
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "*",
      "hooks": [{
        "type": "command",
        "command": "tee -a /tmp/claude-hook-$(date +%s).log >/dev/null"
      }]
    }]
  }
}
```

Then trigger any tool call and inspect `/tmp/claude-hook-*.log` to see the exact JSON shape. Remove when done — leaving `tee` in place pollutes `/tmp`.

**Simulating tool inputs out-of-band:**

```bash
# Run your hook script with a fake payload
echo '{"tool_name":"Bash","tool_input":{"command":"rm -rf /"},"cwd":"/tmp","hook_event_name":"PreToolUse"}' \
  | bash .claude/hooks/pre-bash.sh
echo "exit: $?"
```

This is the dry-run pattern: feed canonical JSON, observe stdout/stderr/exit code, iterate.

**Live debug mode:**

```bash
claude --debug hooks                  # only hook events
claude --debug "api,hooks"            # multiple categories
claude --debug "!1p,!file"            # exclude noisy categories
claude --debug-file /tmp/claude.log   # write debug to a file
```

**Common failure modes:**

| Symptom | Likely cause | Fix |
|---|---|---|
| Hook silently no-ops | `jq` not installed in PATH; script not executable | `which jq && chmod +x .claude/hooks/*.sh` |
| "JSON parse error" in transcript | Profile output (`.bashrc` echoes a banner) leaks to stdout | `bash --noprofile --norc` in command |
| Hook runs but block doesn't take effect | Used `exit 1` not `exit 2` | Switch to `exit 2`; or emit JSON `permissionDecision: "deny"` and `exit 0` |
| Permission denied on commit hook | Script has unix LF→CRLF conversion (Windows checkout) | Add `* text=auto eol=lf` for `.sh` in `.gitattributes` |
| `$CLAUDE_PROJECT_DIR` is empty | Hook invoked from outside a project (e.g. a `~/.claude` user-scope hook) | Fall back to `pwd` and document |
| Different behaviour on teammate's machine | They're missing an env var the hook references | Document required env vars in README; gate with `[[ -z "$VAR" ]] && exit 0` |

### 12.2 CI integration

Headless Claude Code in GitHub Actions:

```yaml
# .github/workflows/claude-review.yml
name: Claude PR review
on: pull_request
jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - name: Install Claude Code
        run: curl -fsSL https://claude.ai/install.sh | bash
      - name: Run review
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          claude -p \
            --output-format json \
            --max-budget-usd 2.00 \
            --no-session-persistence \
            --permission-mode plan \
            --add-dir . \
            "Review the diff against origin/main. Output JSON: { findings: [...] }" \
            > review.json
      - name: Post comment
        run: |
          jq -r '.result' review.json | gh pr comment ${{ github.event.number }} -F -
        env: { GH_TOKEN: ${{ secrets.GITHUB_TOKEN }} }
```

**Secrets management:**
- `ANTHROPIC_API_KEY` (or `apiKeyHelper` for short-lived tokens) is the only mandatory secret.
- For MCP servers in CI, set their tokens as repo secrets and inject via `env:`. `${VAR}` substitution in `.mcp.json` will pick them up.
- **Never** commit `~/.claude/.credentials.json` or `~/.claude.json`.

**Output parsing:**
- `--output-format json` returns one object — `jq -r .result` for the prose reply, `jq -r .total_cost_usd` for cost.
- `--output-format stream-json` is newline-delimited; pipe through `jq -c .` or filter for `type == "tool_use"` events.
- `--json-schema` lets you assert structure: the run fails if the model can't match.

**Cost considerations:**
- Always set `--max-budget-usd` for CI. A runaway agent loop can burn dollars in seconds.
- Use `--permission-mode plan` for read-only review jobs — there's nothing to write so why allow it.
- `claude-haiku-*` is 5–10× cheaper than Sonnet; route triage / classification jobs to Haiku.
- `--no-session-persistence` is a small saving (no disk IO) but matters for ephemeral CI runners.

### 12.3 Cost optimization

**What gets prompt-cached automatically:**
- The system prompt (Claude's own, plus your `CLAUDE.md` stack) is cached by default per the Anthropic prompt-caching mechanism.
- Tool results from the previous turn are cached if they fit within the cache window.
- Cache **TTL is 5 minutes**. Idle time beyond that = cache miss = full re-read on next turn.

**Implications:**
- Long pauses cost real money. If you're stepping away, expect the next turn to pay for full context re-tokenisation.
- Tools that emit huge results (`grep -r` over a monorepo) get cached for 5 minutes — re-running the same `grep` within that window is near-free.
- A 200-line CLAUDE.md re-tokenised on every cold start adds up over a week.

**Model selection per task:**

| Task | Model |
|---|---|
| Codebase understanding, multi-file refactors, anything where wrong is expensive | `opus` (or `sonnet` for less-critical) |
| Day-to-day coding, PR reviews, most agent work | `sonnet` (the default) |
| Triage, classification, summarisation, status-line generation | `haiku` |
| Hooks (`type: "prompt"`) | `haiku` or the `fast_model` alias |

Set per-skill or per-agent:

```yaml
---
name: triage-issue
model: haiku
effort: low
---
```

**Reducing token waste:**

- Audit `CLAUDE.md` quarterly. Lines you can't justify, delete.
- Move "X-only-applies-to-frontend" rules into `.claude/rules/frontend.md` with `paths: ["frontend/**"]`.
- Skills with full reference docs inline get loaded into every invocation. Move docs to a sibling file and reference it; Claude reads it on demand.
- `claudeMdExcludes` in monorepos prevents loading other teams' CLAUDE.md you don't need.
- For known-low-value commands, set `--effort low`.

**The 5-minute cache TTL** also drives `ScheduleWakeup`: prefer 60–270s for active work (cache stays warm) or 1200–1800s for idle (one cache miss buys a long wait). Avoid the 300s zone entirely.

### 12.4 Error recovery

| Failure | Recovery |
|---|---|
| **MCP server crash** (HTTP/SSE) | Auto-reconnects with exponential backoff (specific attempt count / starting interval ⚠️ Underdocumented; community guides cite "5 attempts, starts 1s"). After failure: `/mcp` → "retry". For stdio: no auto-reconnect — `/mcp` reconnect manually, or `claude mcp remove <name> && claude mcp add ...`. |
| **MCP server crash** (stdio) | `claude mcp get <name>` shows status; check the spawn command works in your shell; check `MCP_TIMEOUT` env (default a few seconds — bump if your server is slow to start). |
| **Hook timeout** | The hook is killed and treated as exit 1 (non-blocking error). The first line of stderr lands in the transcript as "<hook> hook error". Fix the script or raise `timeout` in `settings.json`. |
| **Permission denied loop** | `/permissions` → see what rule denied; either add a more specific allow above the deny, or temporarily switch to `acceptEdits` mode for the turn. Remember: managed-tier deny is unbypassable. |
| **Stuck session** | `Esc` cancels the current generation. `Esc Esc` unwinds further. `/interrupt` aborts the in-flight tool. As a last resort: `Ctrl+C` (kills the process; session is recoverable via `claude -c`). |
| **Corrupted `~/.claude.json`** | Back up first (`cp ~/.claude.json ~/.claude.json.bak`), then `claude auth login` regenerates the OAuth section. MCP definitions are lost — re-add. |
| **"This file is not in your working directory"** | `--add-dir <path>` for the session, or add `additionalDirectories` to settings. |
| **`bypassPermissions` won't engage** | `permissions.disableBypassPermissionsMode: "disable"` is set somewhere — likely managed or user settings. |
| **Plugin won't load** | `claude plugin list` to confirm enabled state; `/reload-plugins`; check `~/.claude/plugins/<name>/.claude-plugin/plugin.json` is valid JSON; `claude plugin validate <path>` for offline check. |
| **Subagent never returns** | It probably hit `maxTurns` silently. Add `maxTurns: 30` explicitly so you see the boundary. |

**Troubleshooting checklist (in order):**
1. `claude doctor` — checks updater, version, common config issues.
2. `claude --debug` — re-run with verbose output.
3. Inspect the most recent transcript at `~/.claude/projects/<dir-hash>/<session-uuid>.jsonl` for the last actual API request/response (see §12.5 for path layout).
4. Check `~/.claude.json` is valid JSON: `jq . ~/.claude.json >/dev/null`.
5. Try with `--bare` to rule out hooks/plugins/CLAUDE.md as the cause.

### 12.5 Observability

**Where logs and state live** (verified on the live install at `/home/edo/.claude/`):

| Path | Contents |
|---|---|
| `~/.claude/projects/<dir-hash>/<session-uuid>.jsonl` | **Per-session transcript** — newline-delimited JSON events. One file per session. The directory hash encodes the cwd (e.g. `-home-edo-Public-myrepo`). |
| `~/.claude/projects/<dir-hash>/sessions-index.json` | Index of sessions for that project directory (may not be present in every project dir; created when the directory has accumulated sessions). |
| `~/.claude/projects/<dir-hash>/<session-uuid>/subagents/agent-<id>.jsonl` (+ `.meta.json`) | **Per-subagent transcripts** for any subagents the session spawned. Critical for cost accounting — the parent JSONL only carries the subagent's *result* messages, not its internal turns. See [§14.13](#1413-agent-cost-accounting-extends-7). Verified live. |
| `~/.claude/sessions/<pid>.json` | **Process-tracking record** — `{pid, sessionId, cwd, startedAt, version, status, name, ...}`. NOT the transcript; just a small live-process pointer. |
| `~/.claude/session-env/<session-uuid>/` | Per-session env-var snapshots, populated as the session runs (verified live — directories present per active session). |
| `~/.claude/projects/<dir-hash>/memory/MEMORY.md` | Auto-memory (capped at 200 lines / 25KB) |
| `~/.claude/agent-memory/<agent>/` | Persistent agent memory (when `memory:` set) |
| `~/.claude/file-history/<session-uuid>/<file-hash>@vN` | File snapshots taken before edits, used by rewind/checkpoint. Per-session UUID dirs, NOT under any worktree path. |
| `~/.claude/backups/.claude.json.backup.<unix-ms>` | Timestamped backups of `~/.claude.json` written by the binary before structural rewrites (verified live). |
| `~/.claude/plans/<slug>.md` | Saved plan-mode plans (verified live; one `.md` per saved plan). |
| `~/.claude/cache/` | API response cache, changelog, ancillary data |
| `~/.claude/tasks/<id>` | Background task records |
| `~/.claude/shell-snapshots/` | Recent shell PWD/env snapshots |
| `~/.claude/.credentials.json` | OAuth tokens (chmod 0600) |
| `~/.claude/history.jsonl` | Master prompt history log (append-only JSONL) |
| `~/.claude/debug/` | Created on demand by `--debug-file` or `--debug` |

> **Transcript layout.** The real transcript is JSONL at `~/.claude/projects/<dir-hash>/<session-uuid>.jsonl`. The `~/.claude/sessions/<pid>.json` files are short process-tracking records (`{pid, sessionId, cwd, startedAt, version, status, ...}`), not message history. Verify on your install with `find ~/.claude/projects -name '*.jsonl' | head`.
>
> **Transcript event shape (verified empirically on the live install):** each line is one event with a `type` field. Top-level event types include `permission-mode` (`{type, permissionMode, sessionId}`), `file-history-snapshot` (`{type, messageId, snapshot, isSnapshotUpdate}`), `last-prompt` (`{type, lastPrompt, sessionId}`), and `user`/`assistant` message records carrying `{parentUuid, isSidechain, type, message, uuid, timestamp, userType, sessionId, version, gitBranch, cwd, entrypoint}`. There is no top-level `messages[]` array — everything is line-by-line.

**Inspecting past sessions (corrected for the actual JSONL layout):**

```bash
# List recent transcripts (newest first), across all projects
find ~/.claude/projects -name '*.jsonl' -printf '%T@ %p\n' | sort -nr | head -10 | cut -d' ' -f2-

# Find transcripts for one specific cwd
PROJ_HASH=$(echo "$PWD" | sed 's|/|-|g')   # e.g. /home/edo/myrepo -> -home-edo-myrepo
ls -t ~/.claude/projects/"$PROJ_HASH"/*.jsonl | head

# Pretty-print user + assistant turns from one transcript (per-line jq, since it's JSONL)
jq -r 'select(.type=="user" or .type=="assistant") |
       "[\(.type)] \(.timestamp // "?") \(.message.content[0].text // .message.content[0].type // "")"' \
  ~/.claude/projects/-home-edo-myrepo/<session-uuid>.jsonl | less

# Last prompt of every recent session (uses the dedicated last-prompt record)
for f in $(find ~/.claude/projects -name '*.jsonl' -mtime -7); do
  jq -r 'select(.type=="last-prompt") | "\(input_filename) :: \(.lastPrompt | tostring | .[0:120])"' "$f"
done | sort -u

# Count turns per session (assistant messages, line-counted)
for f in ~/.claude/projects/*/*.jsonl; do
  printf '%s turns=%d\n' "$f" "$(jq -c 'select(.type=="assistant")' "$f" | wc -l)"
done

# Cost / total_cost_usd is NOT a top-level field on these transcripts — usage data lives
# inside the assistant message records (e.g. .message.usage). Aggregate per-session:
jq -s '[.[] | select(.type=="assistant") | .message.usage // empty]
       | map(.input_tokens + .output_tokens) | add' \
  ~/.claude/projects/-home-edo-myrepo/<session-uuid>.jsonl
```

> Transcripts are **JSONL**, not single-document JSON. Snippets like `jq -r '.messages[] | ...'` will silently no-op because there is no top-level `messages[]` array. Always use per-line `jq` (no `-s`), or `jq -s` only when you need to aggregate.

**Telemetry:** set `CLAUDE_CODE_ENABLE_TELEMETRY=1` (or in `env` block) to enable OpenTelemetry export. Headers come from `otelHeadersHelper` (a script returning JSON). Useful for shipping per-tool latency / cost to Honeycomb, Datadog, etc.

**Metrics worth tracking:**
- Cost per `--print` run (`total_cost_usd` in the single JSON object emitted by `--output-format json`). For interactive/long sessions, aggregate `usage` blocks from assistant messages in the JSONL transcript — there is no per-session `total_cost_usd` field (see [§14.13](#1413-agent-cost-accounting-extends-7)).
- Time-to-first-token (latency to API).
- Hook success rate (per-hook exit code distribution — `--include-hook-events` exposes this).
- MCP call count and per-tool latency.
- Compaction rate (high rate means CLAUDE.md / tool outputs are too verbose).

---

## 13. Cookbook / Recipes

Each recipe = problem + drop-in code + where it goes + caveats.

### 13.1 Block commits containing AWS keys / API tokens

**Where:** `./.claude/settings.json` (team) plus `.claude/hooks/scan-secrets.sh`.

```jsonc
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Bash",
      "hooks": [{
        "type": "command",
        "if": "Bash(git commit *)",
        "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/scan-secrets.sh",
        "timeout": 15
      }]
    }]
  }
}
```

```bash
#!/usr/bin/env bash
# .claude/hooks/scan-secrets.sh
set -euo pipefail
cd "$CLAUDE_PROJECT_DIR"

# Patterns: AWS access key, AWS secret, generic 32+char hex token, OpenAI key, Anthropic key, GitHub PAT
PATTERNS='AKIA[0-9A-Z]{16}|aws_secret_access_key|sk-[A-Za-z0-9]{32,}|sk-ant-[A-Za-z0-9_-]{40,}|ghp_[A-Za-z0-9]{36}|github_pat_[A-Za-z0-9_]{82}'

# Use mktemp + trap so the hits file is per-invocation, mode 0600, and cleaned up on exit.
# A fixed /tmp/secret-hits would leak between runs (and across users on multi-tenant hosts).
TMP=$(mktemp)
trap 'rm -f "$TMP"' EXIT

if git diff --cached -U0 | grep -nE "$PATTERNS" >"$TMP" 2>/dev/null; then
  jq -n --rawfile hits "$TMP" '{
    hookSpecificOutput: {
      hookEventName: "PreToolUse",
      permissionDecision: "deny",
      permissionDecisionReason: ("Possible secret in staged diff:\n" + $hits)
    }
  }'
fi
exit 0
```

**Caveats:** false positives on UUIDs and base64 blobs. For a hardened version, install `gitleaks` or `trufflehog` and shell out to that.

### 13.2 Auto-format Python files with `ruff` on edit

**Where:** `./.claude/settings.json`.

```jsonc
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Write|Edit",
      "hooks": [{
        "type": "command",
        "command": "f=$(jq -r '.tool_input.file_path // empty'); [[ \"$f\" == *.py ]] && ruff format \"$f\" >/dev/null 2>&1 && ruff check --fix \"$f\" >/dev/null 2>&1 || true",
        "timeout": 10
      }]
    }]
  }
}
```

**Caveats:** `ruff check --fix` can rewrite imports — desirable usually, surprising occasionally. Pin ruff in `pyproject.toml` so the team agrees on the rules.

### 13.3 Inject `git status` and current branch on every prompt

**Where:** `./.claude/settings.json` plus `.claude/hooks/inject-git-status.sh` (move the logic out of the JSON inline command — `--arg` does **not** interpret escape sequences, so building multi-line context strings inline is brittle).

```jsonc
{
  "hooks": {
    "UserPromptSubmit": [{
      "hooks": [{
        "type": "command",
        "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/inject-git-status.sh"
      }]
    }]
  }
}
```

```bash
#!/usr/bin/env bash
# .claude/hooks/inject-git-status.sh
set -euo pipefail
branch=$(git branch --show-current 2>/dev/null || echo "-")
status=$(git status --porcelain --untracked-files=no 2>/dev/null | head -10)

# Build the context block with REAL newlines via printf, then pass to jq with --rawfile
# (jq's --arg passes the value as a single string; embedded `\n` in the bash value would
#  be a literal 2-char backslash-n in jq's view, not a newline).
TMP=$(mktemp)
trap 'rm -f "$TMP"' EXIT
printf 'branch: %s\nstatus:\n%s\n' "$branch" "$status" >"$TMP"

jq -n --rawfile c "$TMP" '{
  hookSpecificOutput: {
    hookEventName: "UserPromptSubmit",
    additionalContext: $c
  }
}'
```

**Caveats:** runs on **every** prompt — keep it fast (<200ms). On big repos, `git status` can be slow; the `--untracked-files=no` flag above bounds the cost.

### 13.4 Switch model mid-session for a specific task

In-session: `/model opus` for the next turn or until changed back.

Per-skill (preferred — the switch reverts after the skill finishes):

```yaml
---
name: deep-refactor
description: Use when the user asks for a structural refactor across many files
model: opus
effort: high
---

Plan the refactor as a list of changes, then execute file-by-file...
```

Per-CLI invocation: `claude --model opus -p "..."` for one shot.

**Caveat:** model switch costs a turn (the model reload counts). Don't toggle every other message.

### 13.5 Share a skill across repositories

Three options, in increasing portability:

1. **Symlink** (simplest, single machine): `ln -s ~/.claude/skills/gate ./.claude/skills/gate`. Works everywhere on this machine; not visible to teammates.
2. **Commit to user-level** (`~/.claude/skills/`): the skill is yours forever, across all your projects. Good for personal workflows.
3. **Commit per-project** (`./.claude/skills/`): the skill is checked in. Teammates get it on next pull. Good for project-specific workflows.
4. **Plugin + marketplace**: the skill ships in a plugin. Other teams `claude plugin install <plugin>@<marketplace>`. Best for cross-org distribution.

**Caveat:** symlinks break in worktrees if the source is outside the repo. Prefer option 2 or 3 for anything non-experimental.

### 13.6 Generate a daily standup log from git log + today's session

**Where:** `./.claude/skills/standup/SKILL.md`.

```markdown
---
name: standup
description: Generate today's standup digest from recent commits, current branch, and today's session activity. Run when the user says "standup" or at end of day.
context: fork
agent: general-purpose
allowed-tools: Read Bash(git log *) Bash(git diff *)
---

Today: !`date +%Y-%m-%d`
Yesterday: !`date -d yesterday +%Y-%m-%d`
Recent commits (24h): !`git log --since=24.hours --pretty=format:'%h %s (%an)' | head -50`
Current branch: !`git branch --show-current`
Diff stat (24h): !`git diff --stat HEAD@{1.day.ago} HEAD 2>/dev/null | tail -1`

Read yesterday's standup at `docs/standups/standup-$(date -d yesterday +%Y-%m-%d).md` if it exists.

Write today's standup to `docs/standups/standup-$(date +%Y-%m-%d).md` in the team format:
- Yesterday: ...
- Today: ...
- Blockers: ...
```

**Caveat:** `context: fork` keeps the verbose output out of the main thread. Without it, you'll bloat your session.

### 13.7 Block edits to a file outside business hours

**Where:** `./.claude/settings.json`.

```jsonc
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Write|Edit",
      "hooks": [{
        "type": "command",
        "if": "Edit(prod/**)",
        "command": "h=$(date +%H); d=$(date +%u); if (( h<9 || h>=18 || d>5 )); then jq -n '{hookSpecificOutput:{hookEventName:\"PreToolUse\",permissionDecision:\"deny\",permissionDecisionReason:\"prod/** is locked outside business hours (Mon-Fri 09-18 local)\"}}'; fi"
      }]
    }]
  }
}
```

**Caveats:**
- Uses local timezone. For a team across timezones, anchor to UTC and document it.
- The inline `jq -n '{...}'` produces a JSON object with no leading separator. If anything earlier in the same command stream prints to stdout (a stray `set -x` line, a `cd` echo, a sourced profile banner), Claude Code's JSON parser may fail or pick up the wrong object. Either keep the command body strictly silent before the `jq -n`, or move the logic into `.claude/hooks/<name>.sh` and call `bash --noprofile --norc` to defend against profile output.

### 13.8 Run a security audit before allowing `git push` to main

**Where:** `./.claude/settings.json` + `.claude/hooks/audit-before-push.sh`.

```jsonc
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Bash",
      "hooks": [{
        "type": "command",
        "if": "Bash(git push * main*)",
        "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/audit-before-push.sh",
        "timeout": 90
      }]
    }]
  }
}
```

```bash
#!/usr/bin/env bash
# .claude/hooks/audit-before-push.sh — runs the security-review skill, blocks on FAIL
set -euo pipefail

# Recursion guard: if THIS process is itself running because of a hook, exit cleanly.
# Without this guard, the spawned `claude -p` below would trigger the same PreToolUse
# hook on its own commands and recurse — potentially forever.
if [[ -n "${CLAUDE_CODE_FROM_HOOK:-}" ]]; then
  exit 0
fi
export CLAUDE_CODE_FROM_HOOK=1

cd "$CLAUDE_PROJECT_DIR"

# Spawn a headless review using the bundled security-review skill
RESULT=$(claude -p --output-format json --max-budget-usd 0.50 --permission-mode plan \
  "/security-review")
# Fail-closed: if no verdict line is present, treat the run as FAILED rather than PASSED.
# Otherwise a malformed/silent review would silently allow the push.
VERDICT=$(echo "$RESULT" | jq -r '.result' | grep -iE '^verdict:' || echo "verdict: fail (no verdict line returned)")

if echo "$VERDICT" | grep -qiv '^verdict:[[:space:]]*pass'; then
  jq -n --arg r "$RESULT" --arg v "$VERDICT" '{
    hookSpecificOutput:{
      hookEventName:"PreToolUse",
      permissionDecision:"deny",
      permissionDecisionReason:("Security review did not return a passing verdict (" + $v + "):\n" + $r)
    }
  }'
fi
exit 0
```

**Caveats:**
- Spawns a nested `claude` process — costs money on every push to main. Use `--max-budget-usd` aggressively.
- The matcher only catches pushes that explicitly mention `main` in the args; for `git push origin HEAD:main` you need a richer pattern.
- **Recursion risk.** A hook that shells out to `claude -p` can re-enter the same hook from inside the spawned session. Always set a guard env var (as above) so the inner invocation early-exits. The variable name is local to your project — there is no Claude-internal sentinel.

### 13.9 Project-scoped MCP server with secrets from `.env.local`

**Where:** `./.mcp.json` + `./.env.local` (gitignored) + a tiny shim.

```json
// .mcp.json
{
  "mcpServers": {
    "internal-db": {
      "type": "stdio",
      "command": "bash",
      "args": ["-c", "set -a && { source .env.local || { echo 'missing .env.local — see README' >&2; exit 1; }; } && exec node ./scripts/mcp-internal-db.js"]
    }
  }
}
```

```bash
# .env.local (gitignored)
DATABASE_URL=postgres://...
DATABASE_TOKEN=...
```

**Caveats:**
- Every team member needs to populate `.env.local` themselves. Document the required keys in `README.md`.
- The `set -a` exports everything sourced, so `.env.local` should not contain anything you don't want in the MCP process env.
- Without the `|| { echo ...; exit 1; }` guard, a missing `.env.local` produces an opaque `bash: .env.local: No such file or directory` diagnostic that gets swallowed inside the MCP startup sequence — Claude Code reports the server as failed but the cause is buried. The explicit guard surfaces a clear "missing .env.local" message to the user.

### 13.10 Restrict an agent to read-only mode for code review

**Where:** `./.claude/agents/reviewer.md`.

```markdown
---
name: reviewer
description: Read-only code reviewer. Use proactively after each implementation chunk.
tools: Read, Grep, Glob, Bash(git diff *), Bash(git log *), Bash(git show *)
disallowedTools: Write, Edit, Bash(git commit *), Bash(git push *), Bash(git checkout *)
permissionMode: dontAsk
model: sonnet
maxTurns: 30
---

You are a senior code reviewer. Read the diff and surrounding files. Output:
- Findings (severity, file:line, recommendation)
- Risks
- A suggested follow-up commit message
```

**Caveats:** `permissionMode: dontAsk` plus `tools:` allowlist means anything outside the allowlist is auto-denied. Useful for unattended runs. Note `disallowedTools` is applied first, so even if Write somehow leaks into `tools`, it's still blocked.

### 13.11 Capture and replay an MCP server's stdin/stdout for debugging

**Where:** wrap the MCP command in a tee shim.

```json
// .mcp.json
{
  "mcpServers": {
    "playwright": {
      "type": "stdio",
      "command": "bash",
      "args": ["-c", "tee -a /tmp/mcp-in.log | npx -y @playwright/mcp@latest 2>>/tmp/mcp-err.log | tee -a /tmp/mcp-out.log"]
    }
  }
}
```

Then `tail -f /tmp/mcp-{in,out,err}.log` to watch the full JSON-RPC traffic. To **replay**, feed the captured stdin:

```bash
cat /tmp/mcp-in.log | npx -y @playwright/mcp@latest > /tmp/mcp-replay.log
diff /tmp/mcp-out.log /tmp/mcp-replay.log
```

**Caveats:**
- Binary frames (rare in MCP) corrupt under tee.
- Disable when not debugging — the logs grow unboundedly.
- The `2>>/tmp/mcp-err.log` redirect captures only the **MCP child's** stderr. Anything the outer `bash -c` itself prints to stderr (e.g. `set -x` traces, sourced profile output) is lost — `tee` is on stdout only. To capture both streams in one place, replace the args with `bash -c '... 2>&1 | tee -a /tmp/mcp-trace.log'`, accepting that stderr and stdout will be interleaved.

### 13.12 Run two Claude Code sessions in parallel on the same repo (worktree pattern)

```bash
# Session A — main checkout, working on feature/router
cd ~/myrepo
git checkout -b feature/router
claude

# Session B — separate worktree, working on feature/styling
cd ~/myrepo
claude --worktree styling --tmux        # creates .claude/worktrees/styling inside the repo
                                         # opens in a tmux pane (or iTerm2 native pane)

# Session C — read-only investigation
cd ~/myrepo
claude --worktree investigate --add-dir ~/myrepo --permission-mode plan
```

Each session keeps its own JSONL transcript at `~/.claude/projects/<dir-hash>/<uuid>.jsonl` (see §12.5), no contention on `.git/index`, no contention on the working tree (each worktree is a separate dir).

**Caveats:** all three sessions still share `~/.claude/projects/<dir-hash>/memory/` — auto-memory writes can race. For fully isolated experiments, use a separate repo clone.

### 13.13 Force CLAUDE.md to reload mid-session

In-session: `/memory` opens an editor on the assembled CLAUDE.md tree; saving forces a reload of project-root CLAUDE.md. For nested CLAUDE.md, edit the file, then ask Claude to read any file in that subdir — the file's CLAUDE.md will reload as a side effect.

A `/clear` reloads everything from scratch but throws away the conversation. A `/compact` reloads project-root CLAUDE.md but preserves the conversation summary.

**Caveat:** there is no "reload only this CLAUDE.md without losing context" mechanism. Plan edits accordingly.

### 13.14 Make a slash command (skill) that takes structured arguments

```markdown
---
name: ticket
description: Open a ticket linked to a code reference. Use when the user says "ticket", "file an issue", or "open a bug for".
argument-hint: [severity] [title]
arguments:
  - severity
  - title
allowed-tools: Bash(gh issue create *)
---

Create a GitHub issue with severity `$severity` and title `$title`.

Body should include:
- Reference: `$ARGUMENTS`
- Branch: !`git branch --show-current`
- Last commit: !`git log -1 --oneline`

Use `gh issue create --title "$title" --label "severity:$severity" --body "..."`.
```

Invocation: `/ticket high "router crashes on empty path"` → `$severity = "high"`, `$title = "router crashes on empty path"`.

**Caveat:** multi-word args must be quoted. Without quotes, `/ticket high router crashes` parses `$title` as `"router"` and the rest is appended to `$ARGUMENTS` only.

### 13.15 Wire `pnpm test --filter <pkg>` as a one-line skill with argument-hint

**Where:** `./.claude/skills/test-pkg/SKILL.md`.

```markdown
---
name: test-pkg
description: Run tests for one workspace package. Use when the user says "test the X package" or asks to run tests scoped to a workspace.
argument-hint: [package-name]
allowed-tools: Bash(pnpm test *)
---

Run `pnpm test --filter $1`. Report failures; if there are no failures, say so concisely.
```

Invocation: `/test-pkg web` → runs `pnpm test --filter web`.

**Caveats:** the `allowed-tools` rule pre-approves only `pnpm test *`. Anything else still prompts. If your test runner shells out to other tools, expand the allowlist accordingly.

---

## 14. Deeper Dives

These extend earlier sections with patterns and references that didn't fit inline. Each subsection notes which earlier section it extends.

### 14.1 Hook composition — multiple hooks on the same event (extends §3)

Multiple hook entries on the same event run **in array order**, sequentially, each fed the same stdin. Any one of them can block (exit 2 or `permissionDecision: "deny"`). Common pattern: a fast filter first, then an expensive validator only if the filter passes.

```jsonc
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "./.claude/hooks/cheap-filter.sh", "timeout": 2 },
          { "type": "command", "command": "./.claude/hooks/expensive-validator.sh", "timeout": 60 }
        ]
      }
    ]
  }
}
```

If `cheap-filter.sh` exits 2, `expensive-validator.sh` does **not** run — the chain short-circuits.

**Composition across tiers:** hooks are merged from all settings tiers (managed → user → project → local). Order is tier-precedence then array order within each tier. A managed hook always runs first; a project hook can extend but not replace it.

### 14.2 Shellcheck linting of hook scripts (extends §3)

Hook scripts are shell, and shell is sharp. Lint them in CI:

```yaml
# .github/workflows/shellcheck.yml
on: [push]
jobs:
  shellcheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: sudo apt-get install -y shellcheck
      - run: shellcheck .claude/hooks/*.sh
```

Common shellcheck wins on hook scripts: SC2086 (unquoted vars), SC2046 (word-splitting), SC2155 (declare-and-assign hides exit code).

### 14.3 Performance budget for hooks (extends §3)

⚠️ Underdocumented — the budgets below are author rules of thumb based on perceived interactive latency, **not** Anthropic guidance. Tune to your team's tolerance.

| Event | Acceptable budget |
|---|---|
| `UserPromptSubmit` | <200ms — runs on every keystroke-final |
| `PreToolUse` (sync) | <500ms — blocks the tool |
| `PostToolUse` (sync) | <2s — blocks Claude's next turn |
| `SessionStart` | <1s — user is waiting |
| `Notification` | <100ms — fire-and-forget context |
| Anything async (`async: true`) | Up to the `timeout` field |

Anything over the sync budget should move to `async: true` (fire-and-forget) or `asyncRewake: true` (background validator that interrupts Claude only on failure).

### 14.4 Dynamic skill content — including file contents at run-time (extends §4)

Use `!` shell preprocessing to inject content the moment the skill is invoked:

````markdown
---
name: review-current-pr
description: Review the currently checked-out PR
allowed-tools: Read Bash(gh pr *)
---

PR metadata:
!`gh pr view --json number,title,baseRefName,headRefName,additions,deletions`

Files changed:
!`gh pr diff --name-only`

Today's date: !`date +%Y-%m-%d`

Now read each changed file and produce a review per `./docs/code-review-standards.md`.
````

The output of each `!` block is interpolated **before** the skill body is sent. Claude sees the rendered text, not the command. This is much cheaper than asking Claude to run those commands itself.

### 14.5 Skill testing (extends §4)

Treat skills as code. A trivial test harness:

```bash
# scripts/test-skill.sh
set -euo pipefail
SKILL=$1
shift
EXPECT=$1
shift
OUT=$(claude -p --output-format json --no-session-persistence --max-budget-usd 0.20 \
  --permission-mode plan "/$SKILL $*" | jq -r .result)
if echo "$OUT" | grep -qE "$EXPECT"; then
  echo "PASS: /$SKILL"
else
  echo "FAIL: /$SKILL — expected match for /$EXPECT/, got:"
  echo "$OUT"
  exit 1
fi
```

Usage: `./scripts/test-skill.sh standup "Yesterday:"`. Run in CI on changes to `.claude/skills/`.

### 14.6 Writing your own MCP server — minimal stdio TypeScript example (extends §5)

```ts
// my-mcp/index.ts
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { CallToolRequestSchema, ListToolsRequestSchema } from "@modelcontextprotocol/sdk/types.js";

const server = new Server(
  { name: "echo-server", version: "0.1.0" },
  { capabilities: { tools: {} } }
);

server.setRequestHandler(ListToolsRequestSchema, async () => ({
  tools: [{
    name: "echo",
    description: "Echo back the input string",
    inputSchema: { type: "object", properties: { text: { type: "string" } }, required: ["text"] }
  }]
}));

server.setRequestHandler(CallToolRequestSchema, async (req) => {
  if (req.params.name !== "echo") throw new Error("unknown tool");
  return { content: [{ type: "text", text: `echo: ${req.params.arguments?.text}` }] };
});

await server.connect(new StdioServerTransport());
```

```json
// .mcp.json — wire it up
{
  "mcpServers": {
    "echo": { "type": "stdio", "command": "node", "args": ["./my-mcp/dist/index.js"] }
  }
}
```

Build (`tsc`), then in a session: `/mcp` should show `echo` connected, and the tool surfaces as `mcp__echo__echo`.

### 14.7 Debugging MCP connection failures (extends §5)

```bash
claude --debug mcp                          # full MCP logs
claude mcp get <name>                       # what does the CLI think the config is
MCP_TIMEOUT=30000 claude                    # bump startup timeout (ms)
MAX_MCP_OUTPUT_TOKENS=50000 claude          # raise output cap (default warns at 10k)
```

Common causes:

| Symptom | Cause |
|---|---|
| Server "failed to start" | The spawn command doesn't work in your non-interactive shell. Try the exact command in a fresh `bash -c`. |
| Server starts but no tools listed | Server is responding to wrong protocol version. Check `claude --version` and your `@modelcontextprotocol/sdk` version. |
| Tools listed but every call fails | Permissions: `mcp__<server>` is in deny rules. Or the server itself is denying. |
| Works locally, fails in CI | `npx -y` is downloading a package on first run; pre-install in the workflow. |
| Slow startup | Set `MCP_TIMEOUT` higher; or warm the package with `npx -y <pkg> --version` in a setup step. |

### 14.8 The bypass-permissions trap (extends §6)

`permissions.defaultMode: "bypassPermissions"` (or `--dangerously-skip-permissions`) is **not** "no permission system" — there are baked-in exceptions:

| Path | Behaviour under bypass |
|---|---|
| `.git`, `.vscode`, `.idea`, `.husky` | Still prompts on write |
| `.claude` | Still prompts on write **except** `.claude/commands/`, `.claude/agents/`, `.claude/skills/` (those are exempt) |
| Anywhere else | Auto-allowed |

So a hook that thinks "in bypass mode my script can write anywhere" will still hit a prompt if it tries to update `.git/hooks/pre-commit`. Plan accordingly.

To lock out bypass mode at the user or managed tier:

```jsonc
{ "permissions": { "disableBypassPermissionsMode": "disable" } }
```

### 14.9 Patterns for `.env*` files that actually work (extends §6)

Naive `Read(./.env)` deny is incomplete because (a) it doesn't catch `.env.local`, `.env.production`, etc., (b) it doesn't apply to Bash subprocesses (`cat .env`), (c) it doesn't catch absolute reads.

The defence-in-depth pattern:

```json
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(**/.env)",
      "Read(**/.env.*)",
      "Edit(./.env)",
      "Edit(./.env.*)",
      "Write(./.env)",
      "Write(./.env.*)",
      "Bash(cat .env*)",
      "Bash(cat ./.env*)",
      "Bash(* .env)",
      "Bash(* .env.*)",
      "Bash(grep * .env*)",
      "Bash(less .env*)",
      "Bash(more .env*)",
      "Bash(head .env*)",
      "Bash(tail .env*)"
    ]
  },
  "sandbox": {
    "enabled": true,
    "filesystem": { "denyRead": ["**/.env", "**/.env.*"] }
  }
}
```

Sandbox `denyRead` is the OS-level backstop for everything Bash. Without it, a clever command (`xargs cat < <(echo .env)`) can slip past pattern-based denies.

### 14.10 Working deny-rule examples (extends §6)

Battle-tested rules to drop into a project:

```json
{
  "permissions": {
    "deny": [
      "Bash(rm -rf /)",
      "Bash(rm -rf ~)",
      "Bash(rm -rf .)",
      "Bash(rm -rf ..)",
      "Bash(rm -rf $HOME*)",
      "Bash(curl * | sh)",
      "Bash(curl * | bash)",
      "Bash(wget * -O - | sh)",
      "Bash(chmod -R 777 *)",
      "Bash(chown -R *)",
      "Bash(dd if=*)",
      "Bash(mkfs *)",
      "Bash(git push --force *)",
      "Bash(git push -f *)",
      "Bash(git reset --hard origin/main)",
      "Bash(git filter-branch *)",
      "Edit(//etc/**)",
      "Edit(//var/**)",
      "Edit(//usr/**)"
    ]
  }
}
```

Note `Edit(//etc/**)` (double-slash for OS-absolute) — `Edit(/etc/**)` would target `<project>/etc/`, see [§6.5](#65-readedit-pattern-matching--gitignore-style).

> **What about a fork-bomb deny rule (`Bash(:(){ :|:& };:)`) ?** Don't add it. The Bash matcher's handling of the `(){}|;&` metacharacters is undocumented, the rule almost certainly won't match an actual fork-bomb attempt (which can be encoded a hundred ways), and including it gives a false sense of safety. Defend against fork-bomb-class attacks at the OS layer instead — set a `ulimit -u <N>` in the user shell profile and/or run untrusted sessions in a sandbox / container with cgroup process caps. ⚠️ Treat any "metacharacter-rich" deny rule as untested until you've verified it empirically with a hook log.

### 14.11 Agent prompt design — inherit vs override context (extends §7)

When you define an agent's prompt body, you control what context it inherits from the parent:

| Pattern | Effect | When to use |
|---|---|---|
| Bare prompt (no preamble) | Inherits parent's full system prompt + CLAUDE.md | Default — agent should "know what you know" |
| `model: sonnet` and minimal `tools:` | Inherits CLAUDE.md but with restricted toolset | Read-only reviewer, narrow specialist |
| `agent` field at session level (`--agent <name>`) | Replaces the main thread's persona entirely | When the whole session should be a different role |
| `context: fork` (skill) | Spawns a subagent with **only** the skill body and the parent's CLAUDE.md | Noise isolation; only summary returns |
| `--bare` CLI flag | Skips CLAUDE.md auto-discovery, hooks, plugins | Headless minimal — for SDK use |

Rule of thumb: **inherit by default**. Override context only when the agent's persona genuinely conflicts with the parent's, or when isolation prevents prompt-injection from earlier turns.

### 14.12 When to use `isolation: worktree` (extends §7)

Use it when:
- The agent will make commits that should not pollute the main checkout's history.
- The agent might run a destructive operation you'd rather happen in a sandbox.
- You're running multiple agents in parallel and don't want `.git/index` contention.

Don't use it when:
- The agent only reads (no point — extra disk + slower start).
- The agent's output needs to be visible in your editor immediately (worktree is a different dir).

### 14.13 Agent cost accounting (extends §7)

Each subagent invocation is a separate API conversation with its own token bill. Track by aggregating `usage` blocks inside the assistant message records of the JSONL transcript at `~/.claude/projects/<dir-hash>/<uuid>.jsonl` (see §12.5):

```bash
# Per-session token total across all assistant turns (main thread + subagents)
jq -s '[.[] | select(.type=="assistant") | .message.usage // empty]
       | map(.input_tokens + .output_tokens) | add' \
  ~/.claude/projects/-home-edo-myrepo/<session-uuid>.jsonl
```

For dollar-cost accounting, prefer `--print --output-format json` (which emits a top-level `total_cost_usd` for that one run) or stream-json events with `--include-hook-events`. There is no aggregate `total_cost_usd` field on the per-session JSONL — usage data is per-message.

Subagents that read large amounts (deep `Explore` runs) can be 5-10× the cost of a normal turn. Set `effort: low` for triage agents and reserve `xhigh`/`max` for genuine deep work.

### 14.14 Publishing plugins — npm vs git (extends §8)

| Distribution | Pros | Cons |
|---|---|---|
| **Git repo + marketplace JSON** | No publishing step; commit = release; SHA = version | Users need git access; private repos need SSH/PAT |
| **npm package** | Versioned with semver; standard tooling; can pin versions | Publishing pipeline required; npm token management; still needs a marketplace pointer for discovery |
| **Bundled in another plugin's marketplace** | Zero install effort for downstream users | Coupled to the marketplace owner's release cadence |

Recommended: git repo for v0.x experiments; promote to a marketplace entry once stable. `claude plugin tag <path>` creates a `{name}--v{version}` git tag that the marketplace can resolve to (verified via `claude plugin --help`).

### 14.15 Versioning (extends §8)

`plugin.json` `version` field is the source of truth. If omitted and distributed via git, the SHA becomes the version (every commit is a new version — surprising side effect when iterating). For a stable plugin, always set `version` and bump it.

Marketplace consumers may be able to pin a version: `enabledPlugins: { "myplugin@marketplace": "1.2.0" }`. ⚠️ **Underdocumented — this differs from the verified `true`/`false` shape elsewhere in this doc; the public docs only show boolean toggles.** Verify with `claude plugin install <plugin>@<marketplace>@<version>` before relying on string-version values in `enabledPlugins`.

### 14.16 Marketplaces beyond Vercel (extends §8)

The official Anthropic marketplace ships built-in (e.g. `vercel@claude-plugins-official`). Beyond that, anyone can host a marketplace — it's a JSON file pointing at plugins.

```json
// .claude/marketplace.json (in your marketplace repo)
{
  "name": "my-team-marketplace",
  "plugins": [
    { "name": "deploy-helpers", "source": { "type": "git", "url": "https://github.com/myorg/deploy-helpers" } },
    { "name": "code-quality", "source": { "type": "git", "url": "https://github.com/myorg/code-quality" } }
  ]
}
```

Register in user/project settings:

```json
{
  "extraKnownMarketplaces": {
    "my-team": { "type": "github", "repo": "myorg/marketplace" }
  }
}
```

For organisations: managed `strictKnownMarketplaces` enforces an allowlist; `blockedMarketplaces` denies known-bad sources. Both are managed-only.

---

## 15. Appendix — Delta vs `claude-procedure.md`

The companion SOP at `/home/edo/Public/neopolitan/docs/site-build-procedure/claude-procedure.md` (2,041 lines, last reviewed 2026-04-25) is a high-quality process playbook but contains several inaccuracies or out-of-date assumptions about the underlying Claude Code mechanics. Where the two documents disagree, this reference is authoritative; the SOP should be updated.

### 15.1 Stale or incorrect

| SOP location | Issue | Correction |
|---|---|---|
| §5.1 hook config & §5.2 hook scripts | Hook scripts read tool input from env vars `$CLAUDE_TOOL_INPUT_COMMAND`, `$CLAUDE_TOOL_INPUT_FILE_PATH`. **These env vars do not exist.** | Hook input is delivered as a JSON object on stdin. Use `INPUT=$(cat); FILE_PATH=$(echo "$INPUT" \| jq -r '.tool_input.file_path')`. See [§3.3](#33-stdin--what-hooks-receive). |
| §5.2 `pre-bash.sh` | Uses `exit 1` to "block" git push | Exit 1 is non-blocking; only `exit 2` blocks. The script as written will print the failure but allow the push. |
| §5.2 `pre-bash.sh` | Runs `pnpm test` (full suite) before every git push | Anti-pattern: too slow, breaks flow, trains devs to bypass. Replace with `pnpm lint && pnpm typecheck` only; full suite in CI. See [§3.9](#39-hook-anti-patterns). |
| §3 "Skills Directory (Slash Commands)" intro | Treats commands as the primary mechanism (`.claude/commands/*.md`) | Custom commands have been merged into skills. New work should use `.claude/skills/<name>/SKILL.md`. The `commands/` form still works but lacks supporting-files, automatic invocation, and frontmatter features. See [§4](#4-skills--slash-commands--complete-reference). |
| §6 MCP Server Stack — `~/.claude/settings.json` with `mcpServers` block | MCP server *definitions* don't live in `settings.json` | Local/user-scope servers live in `~/.claude.json` (managed via `claude mcp add`), project-scope servers live in `.mcp.json`. Settings.json only controls **which** servers are enabled (`enabledMcpjsonServers`, `enableAllProjectMcpServers`). |
| §6 MCP server names: `@modelcontextprotocol/server-github`, `mcp-server-sentry`, etc. | Several of these npm packages have been deprecated in favour of remote HTTP MCP servers from the providers themselves | Use `claude mcp add --transport http github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer $GITHUB_PAT"` and `claude mcp add --transport http sentry https://mcp.sentry.dev/mcp` instead. The npm-based stdio servers still work but the HTTP versions are now the documented path. |
| §1.3 file structure | Shows `.claude/CLAUDE.md` as separate from `./CLAUDE.md` and calls it "Tier 3 — Repo-Level" | Both `./CLAUDE.md` and `./.claude/CLAUDE.md` are valid project-shared locations; they don't form separate tiers. The actual tiers are managed → user → project shared → project local (as in [§1.1](#11-file-locations-and-load-order)). |
| §7 Scheduled Agents using "CronCreate tool" | Treats `CronCreate` as internal/superseded | `CronCreate` is a **current** in-session deferred tool (verified — see §11.4 for its actual schema). It coexists with the higher-level `/schedule` skill and Routines (managed cloud infrastructure) and the `/loop` skill (also in-session). The three serve different scopes: `CronCreate` for low-level in-session scheduling that dies with the session (or persists via `durable: true`), `/loop` for "run this prompt repeatedly while my session is open", and `/schedule` (Routines) for cloud-side schedules that survive the local session. See `/en/routines` for the cloud product. |
| §1.1 mapping table — "Phase gate reviews → Plan Mode" | Implies plan mode is the gate-approval mechanism | Plan mode is read-only exploration, not a sign-off mechanism. Use a `/gate` skill that produces a gate package, then explicit human approval (write the approved decision into CLAUDE.md). |
| §11 Settings Reference (assumed to exist; not loaded in detail above) | Likely incomplete given the schema changes | Replace with the full table in [§1.4](#14-top-level-settingsjson-keys-exhaustive). |

### 15.2 Missing from the SOP

The SOP does not currently address:

1. **Permission system mechanics** — `allow` / `ask` / `deny` precedence, gitignore-style path patterns, the `//abs` vs `/projroot` trap, the wrapper-stripping list. Critical for any team writing project allowlists.
2. **Auto-memory** (`MEMORY.md` and `~/.claude/projects/<proj>/memory/`) — Claude writes notes to itself across sessions; deserves explicit policy (especially around what should be redirected via `autoMemoryDirectory` in user/managed settings, since project settings cannot redirect it).
3. **`.claude/rules/` with path-scoped frontmatter** — modern alternative to bloating CLAUDE.md.
4. **`@import` syntax** — composing CLAUDE.md from multiple files.
5. **`InstructionsLoaded` hook** — for debugging which CLAUDE.md / rules files actually loaded.
6. **`disableSkillShellExecution`** — security setting most relevant for managed deployments where untrusted skills could shell-exec.
7. **Plugins** — first-class distribution mechanism for skills + agents + hooks + MCP. Replaces a lot of the manual setup the SOP describes.
8. **Agent renamed from Task** — references throughout the SOP to "the Task tool" should be updated to `Agent` (the alias still works).
9. **Subagent `memory:` field** — persistent agent learnings, replaces the SOP's manual "agent reads project files" pattern.
10. **`context: fork` skills** — running a skill in a subagent's context for noise isolation.
11. **`claudeMdExcludes`** — surviving monorepos with multiple teams' CLAUDE.md.
12. **Sandbox** — OS-level Bash isolation; complements (does not replace) permissions.
13. **The `bypassPermissions` carve-outs** — `.git`, `.claude`, `.vscode`, `.idea`, `.husky` still prompt; `.claude/commands`, `.claude/agents`, `.claude/skills` are exempt. Important to know if a hook tries to write into these.

### 15.3 Recommended SOP refresh

The fastest path to a correct SOP:

1. Replace §5 (Hooks Configuration) wholesale with [§3](#3-hooks--complete-reference) of this document — every hook script in the SOP needs the stdin-JSON correction and exit-2 fix.
2. Rename §3 "Skills Directory (Slash Commands)" to "Skills" and convert each `commands/*.md` example to a `skills/<name>/SKILL.md` directory with the proper frontmatter (this enables auto-invocation and pre-approved tools).
3. Replace §6 MCP setup instructions with `claude mcp add` commands instead of hand-edited `settings.json`.
4. Add a new section on `.claude/rules/` and `@imports`.
5. Add a Plugins section (even if empty for now) — note when the team starts distributing internal plugins.
6. Update §11 Settings Reference to the schema in [§1.4](#14-top-level-settingsjson-keys-exhaustive).

This document can serve as the technical appendix the SOP cites for any mechanism-level question.

---

## 16. References

All citations from official documentation at `https://code.claude.com/docs/en/`, retrieved 2026-04-26 (`docs.anthropic.com/en/docs/claude-code/` and `docs.claude.com/en/docs/claude-code/` 301 redirect to this canonical home):

- [Settings reference](https://code.claude.com/docs/en/settings)
- [Hooks reference](https://code.claude.com/docs/en/hooks)
- [Skills reference](https://code.claude.com/docs/en/skills) (formerly "Slash commands")
- [Commands reference](https://code.claude.com/docs/en/commands) (built-ins + bundled skills)
- [MCP integration](https://code.claude.com/docs/en/mcp)
- [Memory & CLAUDE.md](https://code.claude.com/docs/en/memory)
- [Subagents](https://code.claude.com/docs/en/sub-agents)
- [Permissions](https://code.claude.com/docs/en/permissions)
- [Security](https://code.claude.com/docs/en/security)
- [Plugins (creating)](https://code.claude.com/docs/en/plugins)
- [Plugins reference](https://code.claude.com/docs/en/plugins-reference)
- [Sandboxing](https://code.claude.com/docs/en/sandboxing)
- [Overview](https://code.claude.com/docs/en/overview)
- [Routines](https://code.claude.com/docs/en/routines)
- [Scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks)

CLI ground truth verified via (Claude Code 2.1.119 on the live install):
- `claude --help`, `claude mcp --help`, `claude mcp add --help`, `claude plugin --help`, `claude auth --help`, `claude auth status`, `claude auto-mode --help`, `claude install --help`, `claude setup-token --help`, `claude agents --help`

Deferred-tool schemas (authoritative) loaded via `ToolSearch` in this session:
- `CronCreate`, `EnterWorktree`, `Monitor`, `RemoteTrigger`, `PushNotification`, `NotebookEdit`, `WebFetch`, `WebSearch`

Live install state verified via:
- `/home/edo/.claude/settings.json` (currently `{"skipDangerousModePermissionPrompt": true}`)
- `/home/edo/.claude/agent-memory/` (active)
- `/home/edo/.claude/projects/<dir-hash>/<session-uuid>.jsonl` (real transcript layout)
- `/home/edo/.claude/sessions/<pid>.json` (process-tracking records, not transcripts)
- `/home/edo/.claude/file-history/<session-uuid>/<file-hash>@vN` (file snapshot layout — no `worktrees/` subdirectory)
- No `.claude/` or `.mcp.json` exists in the project at `/home/edo/Public/neopolitan/` despite the system reminder referencing `.claude/hooks` as an additional working directory — this is a configuration gap, not an error in this document.
