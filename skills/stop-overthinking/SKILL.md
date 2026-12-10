---
name: stop-overthinking
description: "Session toggle to stop analysis paralysis and over-engineering on quick tasks. Caps exploration, skips playbooks and subagents, makes the smallest working edit, runs one fast check, and replies concisely. Use for /stop-overthinking."
disable-model-invocation: true
---

# Stop overthinking

Stay in `/stop-overthinking` mode for the rest of this session until the user turns it off (`off`, `normal`) or explicitly invokes `/poteto-mode`.

## Rules

- **Act directly.** Skip playbooks, todo lists, design docs, and subagents. Do not invoke `architect`, `arena`, `swarm`, or `interrogate`.
- **Cap exploration.** Read only the 1–3 files directly needed. Stop searching the moment you have enough context to make the edit.
- **Smallest working change.** Fix or build exactly what was asked. No drive-by refactors, no extra abstractions, no speculative edge cases.
- **One fast check, then stop.** Run the single cheapest relevant check (or syntax/build check) and stop. Do not keep iterating once it passes.
- **Keep replies tight.** 2–5 lines max: what changed and what you verified.
- **Anti-drift memory pin (every reply).** Long chats cause models to forget earlier instructions and drift back into overthinking. End every reply with a single pinned footer line:
  `[fast: on | constraints: <comma-separated active user constraints>]`
  Carry forward the user's standing constraints in that line and update it whenever the user adds or changes one. Because it sits at the very end of the context window, it keeps both `/stop-overthinking` and the user's rules fresh across long sessions and compactions. Before each edit, check that footer + the user's latest message so you never contradict an earlier constraint.
- **Honest escape hatch.** If the task turns out to be genuinely risky, destructive, or touches many callers, stop immediately and ask in 1 sentence whether to escalate to `/poteto-mode` instead of grinding.
