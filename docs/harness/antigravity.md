# pstack in Antigravity

pstack skills use Cursor names. In Antigravity (`agy`), read this file once per session, then map each Cursor name in a skill with the tables below. `<pstack>` means the installed plugin directory that holds `skills/`, `agents/`, and `docs/`. If a Cursor field has no row, drop it and say so. Never pass a field or value the tool schema rejects.

## Tools

| Cursor | Antigravity |
| --- | --- |
| `Read`, `Write`, `Edit` | `read_file`, `write_file`, `edit_file` |
| `Shell` / `Bash` | `run_command` (and `manage_task` to inspect, send input to, or kill background tasks) |
| `Grep`, `Glob` | `run_command` with `rg` / `rg --files` / `fd` |
| `WebSearch`, `WebFetch` | `search_web`, or `curl` via `run_command` |
| `Task` | `invoke_subagent` (`TypeName`, `Role`, `Prompt`, `Model`, `Workspace`) |
| Dispatch N parallel subagents | N `invoke_subagent` calls in one turn, then end the turn (no polling; Antigravity wakes you on completion) |
| `AskQuestion` | `ask_question` (`questions`: `question`, `options`, `is_multi_select`) |
| Open a todolist, or copy steps into the todolist tool | `update_steps` (max 12 steps, 2–6 word titles, statuses `pending`, `in_progress`, `done`, `skipped`, `failed`). For longer verbatim playbooks, keep a local `todo.md` alongside `update_steps`. |
| `/loop` or recurring wake-up | `schedule` (`DurationSeconds` or `CronExpression` + `Prompt`) |
| Run another pstack skill (`/name` or "the **name** skill") | `read_file` on `<pstack>/skills/<name>/SKILL.md` in full and follow it. Always read `poteto-mode/SKILL.md` in full (native skill loading truncates at 24 KB). |

## Subagent fields

| Cursor | Antigravity |
| --- | --- |
| `subagent_type: generalPurpose` | `TypeName: "self"` |
| `poteto-agent` | `TypeName: "self"` (built-in `self`/`research` run at standard quota rate; do not define or pass custom plugin agent names). Pass the absolute path to `<pstack>/skills/poteto-mode/SKILL.md` in `Prompt` and tell the delegate to read it in full first. |
| `comment-sicko` | `TypeName: "self"` with `Prompt` telling it to read `<pstack>/agents/comment-sicko.md` in full first. |
| `thermo-nuclear-review-subagent`, `thermo-nuclear-code-quality-review-subagent` | `TypeName: "research"` (or `"self"` with no-edit instruction if shell/`gh` is needed) reading the matching `<pstack>/skills/thermo-nuclear-*/SKILL.md` in full first. |
| `readonly: true` | `TypeName: "research"` when no shell, network, or MCP tools are needed; otherwise `TypeName: "self"` with an explicit "do not edit files" instruction in `Prompt`, and verify `git status` afterward. |
| `readonly: false` | `TypeName: "self"` |
| `environment: "cloud"` | `Workspace: "share"` (shared repo storage) or `Workspace: "branch"` (isolated clone), or a manual `git worktree add` path named in `Prompt`. |
| `environment: "local"` | `Workspace: "inherit"` (default) |
| `cloud_base_branch: <b>` | Tell the delegate to check out `<b>` first. |
| `run_in_background: true` | Omit. `invoke_subagent` runs asynchronously by default. |
| `resume` | `send_message` with `Recipient` set to the subagent's `conversationId`. |
| `file_attachments` | List the file paths in `Prompt`. |

## Models

| Cursor | Antigravity |
| --- | --- |
| `claude-opus-*`, `claude-fable-*`, or strongest-model roles | `Model: "pro"` (or `"inherit"` when the parent already runs on your preferred frontier model) |
| Fast / worker roles (`sonnet`, `flash`) | `Model: "flash"` (or `"inherit"`) |
| Trivial / high-volume roles (`haiku`) | `Model: "flash_lite"` |
| `auto` or `inherit-parent` | `Model: "inherit"` (or omit `Model`) |
| `~/.cursor/rules/pstack-models.mdc` | `~/.gemini/config/pstack-models.md`. Read it before skills that select role models (`poteto-mode`, `arena`, `interrogate`, `swarm`). |

`invoke_subagent`'s `Model` enum accepts only `inherit`, `pro`, `flash`, and `flash_lite`. For diverse-model panels (`arena`, `interrogate`), use distinct available tiers where useful and note when candidates share a model family.

## setup-pstack

Follow `setup-pstack` with these changes:

- **Detect**: available `Model` values are `inherit`, `pro`, `flash`, `flash_lite`.
- **Write**: write `~/.gemini/config/pstack-models.md` (with no `.mdc` frontmatter).

## Paths

| Cursor | Antigravity |
| --- | --- |
| `.cursor/skills/`, `~/.cursor/skills/` | `.agents/skills/`, `~/.gemini/config/skills/` |
| `~/.cursor/plugins/`, `.cursor-plugin/plugin.json` | `~/.gemini/config/plugins/`, root `plugin.json` |
| `.cursor/rules/*.mdc`, always-applied rules | `AGENTS.md` or `GEMINI.md` (workspace), or `~/.gemini/config/AGENTS.md` (global) |
| `https://github.com/cursor/plugins/blob/main/pstack/<path>` | `<pstack>/<path>` when that file exists locally. |
| Transcripts in `~/.cursor/projects/<slug>/agent-transcripts/` | `<appDataDir>/brain/<conversation-id>/.system_generated/logs/transcript.jsonl` (typically under `~/.gemini/antigravity-cli/`, `~/.gemini/antigravity/`, or `~/.gemini/antigravity-ide/`). |

## Cursor-only features

Antigravity has no Cursor Automations, Bugbot, Cursor cloud agents, or built-in PR tool. When a step needs one, put one line in your reply, `Skipped in Antigravity: <step>. <reason>.`, then continue to the next step. Do not stop, ask, or retry.

| Cursor | Antigravity |
| --- | --- |
| Cursor Automations (routines, `update_state`, `api2.cursor.sh/automations`, `SendToUser`) | Skip with the line. |
| Bugbot | Triage existing Bugbot PR comments via `gh` as normal review threads. Skip steps that trigger or wait for Bugbot when absent. |
| Cursor cloud agents | Map `environment: "cloud"` to `Workspace: "share"`/`"branch"` or a worktree. Skip steps needing the Cursor cloud dashboard. |
| Built-in PR tool | Use `gh` (e.g. `gh pr create`). Not a skip. |
