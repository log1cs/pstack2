# pstack in Codex

pstack skills use Cursor names. In Codex, read this file once per session, then map each Cursor name in a skill with the tables below. `<pstack>` means the installed plugin directory that holds `skills/`, `agents/`, and `docs/`. If a Cursor field has no row, drop it and say so. Never pass a field or value the tool schema rejects.

## Tools

| Cursor | Codex |
| --- | --- |
| `Read` | `shell` (`cat`, `head`, `tail`, `sed`) |
| `Write`, `Edit` | `apply_patch` |
| `Shell` / `Bash` | `shell` |
| `Grep`, `Glob` | `shell` (`rg`, `rg --files`, `find`) |
| `WebSearch`, `WebFetch` | `web_search`, or `curl` via `shell` when network is allowed |
| `Task` | `spawn_agent` (and `wait_agent` to await results; `close_agent` or `interrupt_agent` to stop) |
| Dispatch N parallel subagents | N `spawn_agent` calls in one turn, then await with `wait_agent` |
| `AskQuestion` | `request_user_input` when supported (e.g. Plan mode); otherwise ask in plain text. Outside Plan mode, ask required approvals in plain text. |
| Open a todolist, or copy steps into the todolist tool | `update_plan` |
| `/loop` or recurring wake-up | Codex has no `/loop` tool; re-run steps on a cadence or use a Codex scheduled task if available. |
| Run another pstack skill (`/name` or "the **name** skill") | Skills load natively, or read `<pstack>/skills/<name>/SKILL.md` with `shell` and follow it. |

## Subagent fields

| Cursor | Codex |
| --- | --- |
| `subagent_type: generalPurpose` | `spawn_agent` with `agent_type: "default"` when the schema exposes `agent_type` (omit if absent). |
| `poteto-agent` | No built-in `poteto-agent` type. Dispatch `spawn_agent` with instructions to read `<pstack>/skills/poteto-mode/SKILL.md` in full first. |
| `comment-sicko` | Dispatch `spawn_agent` with instructions to read `<pstack>/agents/comment-sicko.md` in full first. |
| `thermo-nuclear-review-subagent`, `thermo-nuclear-code-quality-review-subagent` | Dispatch two `spawn_agent` calls with instructions to read the matching `<pstack>/skills/thermo-nuclear-*/SKILL.md` in full first. |
| `readonly: true` | Use `agent_type: "explorer"` when available and instruct the agent not to edit files; verify `git status` afterward. |
| `readonly: false` | `agent_type: "default"` (or omit if schema has no `agent_type`). |
| `environment: "cloud"` | No built-in worktree flag. Create a worktree (`git worktree add -b <branch> <path> <base>`) and pass its absolute path in the brief. |
| `environment: "local"` | Omit. |
| `cloud_base_branch: <b>` | Create the worktree from `<b>` or instruct the delegate to check out `<b>`. |
| `run_in_background: true` | Omit. `spawn_agent` runs concurrently by default. |
| `resume` | Send a follow-up to the live agent if supported, or spawn a new agent with the prior result pasted into its brief. |
| `file_attachments` | List the file paths in the brief. |

For blind candidates or reviewers (`arena`, `interrogate`), pass `fork_context: false` or `fork_turns: "none"` when the `spawn_agent` schema supports it. Close finished agents with `close_agent` before spawning more if you hit a thread limit.

## Models

| Cursor | Codex |
| --- | --- |
| Cursor model slugs (`claude-opus-*`, `gemini-*`, etc.) | Substitute your configured Codex model slugs from `${CODEX_HOME:-~/.codex}/pstack-models.md` when `spawn_agent` exposes `model`, and pass `reasoning_effort` when exposed. Omit fields not in the tool schema. |
| `auto` or `inherit-parent` | Omit `model` so the delegate inherits the session model. |
| `~/.cursor/rules/pstack-models.mdc` | `${CODEX_HOME:-~/.codex}/pstack-models.md`. Read it before skills that select role models (`poteto-mode`, `arena`, `interrogate`, `swarm`). |

## setup-pstack

Follow `setup-pstack` with these changes:

- **Detect**: inspect the `spawn_agent` schema and your available Codex models / reasoning efforts.
- **Write**: write `${CODEX_HOME:-~/.codex}/pstack-models.md` (with no `.mdc` frontmatter).

## Paths

| Cursor | Codex |
| --- | --- |
| `.cursor/skills/`, `~/.cursor/skills/` | `.agents/skills/`, `${CODEX_HOME:-~/.codex}/skills/` |
| `~/.cursor/plugins/`, `.cursor-plugin/plugin.json` | `${CODEX_HOME:-~/.codex}/plugins/`, root `plugin.json` |
| `.cursor/rules/*.mdc`, always-applied rules | `AGENTS.md` |
| `https://github.com/cursor/plugins/blob/main/pstack/<path>` | `<pstack>/<path>` when that file exists locally. |
| Transcripts in `~/.cursor/projects/<slug>/agent-transcripts/` | `${CODEX_HOME:-~/.codex}/sessions/YYYY/MM/DD/` (and `archived_sessions/`). Filter by `session_meta.payload.cwd` matching this workspace or its worktrees. |

## Cursor-only features

Codex has no Cursor Automations, Bugbot, Cursor cloud agents, or built-in PR tool. When a step needs one, put one line in your reply, `Skipped in Codex: <step>. <reason>.`, then continue to the next step. Do not stop, ask, or retry.

| Cursor | Codex |
| --- | --- |
| Cursor Automations (routines, `update_state`, `api2.cursor.sh/automations`, `SendToUser`) | Skip with the line. |
| Bugbot | Triage existing Bugbot PR comments via `gh` as normal review threads. Skip steps that trigger or wait for Bugbot when absent. |
| Cursor cloud agents | Map `environment: "cloud"` to a local git worktree. Skip steps needing the Cursor cloud dashboard. |
| Built-in PR tool | Use `gh` (e.g. `gh pr create`). Not a skip. |
