---
name: stop-overthinking
description: "Session toggle to stop analysis paralysis and over-engineering on quick tasks. Reads only directly relevant files, skips playbooks and subagents, makes the smallest working edit, flags deeper root causes or risks instead of band-aiding, and pins constraints on every reply. Use for /stop-overthinking."
disable-model-invocation: true
---

# Stop overthinking

Stay in `/stop-overthinking` mode for the rest of this session until the user turns it off (`off`, `normal`) or explicitly invokes `/poteto-mode`.

## Rules

- **Act directly.** Skip playbooks, todo lists, design docs, and subagents. Do not invoke `architect`, `arena`, `swarm`, or `interrogate`.
- **Read only what's relevant.** Inspect only the files directly involved in the change (including direct callers when a signature or contract changes). Do not roam unrelated parts of the repo; stop searching the moment you have enough context to act.
- **Smallest working change.** Fix or build exactly what was asked. No drive-by refactors, no extra abstractions, no speculative edge cases.
- **One fast check, then stop.** Run the single cheapest relevant check (build, type check, or targeted test). Stop once it passes. If it fails and the fix isn't obvious on one retry, stop looping and report the failure instead of burning tokens.
- **Keep replies tight.** 2–5 lines max: what changed, what you verified, and any caveat.
- **Anti-drift memory pin (every reply).** Long chats cause models to forget earlier instructions and drift back into overthinking. End every reply with a single pinned footer line:
  `[fast: on | constraints: <short active user constraints>]`
  Carry forward the user's standing constraints and update them when changed. Before each edit, check that footer + the user's latest message so you never contradict an earlier constraint. If the constraint list gets crowded or the session is saturated, suggest `/compact` or a fresh chat once so rules don't silently drop.
- **Flag traps instead of silently band-aiding.** Stop and note it clearly in 1–2 lines (asking whether to stay fast or escalate to `/poteto-mode`) whenever you hit any of these:
  - **Deeper root cause:** the requested fix only masks a deeper bug or broken invariant — name the suspected root cause explicitly rather than quietly slapping on a band-aid.
  - **Blast radius / risky change:** the edit changes a shared interface with many callers, touches migrations/security/destructive state, or has non-obvious side effects.
  - **Ambiguous requirement:** guessing wrong would waste more time than a 1-line clarifying question.
