# pstack2

A personal fork of [pstack](https://github.com/cursor/plugins/tree/main/pstack) adapted to work across MCPs.

Original README is at [README-pstack.md](./README-pstack.md).

## Multi-harness support

pstack2 supports multiple harnesses. 

| harness | manifest | adapter |
|---|---|---|
| Cursor | [`.cursor-plugin/plugin.json`](./.cursor-plugin/plugin.json) | native |
| Antigravity | [`plugin.json`](./plugin.json) | [`docs/harness/antigravity.md`](./docs/harness/antigravity.md) |
| Codex | [`plugin.json`](./plugin.json) | [`docs/harness/codex.md`](./docs/harness/codex.md) |
| Claude Code | [`.claude-plugin/plugin.json`](./.claude-plugin/plugin.json) | [`docs/harness/claude-code.md`](./docs/harness/claude-code.md) |

## Added skills

Skills bundled on top of upstream `pstack`:

| skill | use it when |
|---|---|
| [`/deslop`](./skills/deslop/SKILL.md) | strip AI-generated slop and clean up code style on the branch diff before committing, then rerun verification checks. |
| [`/control-cli`](./skills/control-cli/SKILL.md) | build or adapt a local tmux/PTY harness to drive, inspect, and profile an interactive CLI or TUI. |
| [`/control-ui`](./skills/control-ui/SKILL.md) | build or adapt a local browser/CDP harness to drive, screenshot, and profile a web, IDE, or Electron UI. |
| [`/verify-this`](./skills/verify-this/SKILL.md) | prove or disprove a claim with baseline-vs-treatment local evidence (`VERIFIED`, `NOT VERIFIED`, or `INCONCLUSIVE`). |
| [`/fix-merge-conflicts`](./skills/fix-merge-conflicts/SKILL.md) | resolve merge conflicts non-interactively, validate build and tests, and finish the resolution. |
| [`/fix-ci`](./skills/fix-ci/SKILL.md) | find failing PR checks, inspect logs, and apply focused fixes until green. |
| [`/make-pr-easy-to-review`](./skills/make-pr-easy-to-review/SKILL.md) | clean up commit history, sharpen the PR description, and add reviewer guidance without changing behavior. |
| [`/thermos`](./skills/thermos/SKILL.md) | run both thermo-nuclear review subagents in parallel and synthesize their findings. |
| [`/thermo-nuclear-review`](./skills/thermo-nuclear-review/SKILL.md) | deep security, correctness, breaking-change, and feature-gate audit of a branch diff. |
| [`/thermo-nuclear-code-quality-review`](./skills/thermo-nuclear-code-quality-review/SKILL.md) | strict maintainability audit for abstraction quality, giant files, and condition growth. |
| [`/cli-for-agents`](./skills/cli-for-agents/SKILL.md) | design or review CLIs so coding agents can run them reliably (non-interactive flags, layered `--help`, stdin/pipelines, idempotency). |
| [`/advisor`](./skills/advisor/SKILL.md) | opt-in advisor mode to consult a stronger or different model before major decisions, when stuck, or before declaring done. |
| [`/eli5`](./skills/eli5/SKILL.md) | used when `/teach` or `/bro` isn't enough — full zero-context breakdown of unfamiliar code or architecture with concrete examples, real-system references, and diagrams. |
| [`/i-am-cooked`](./skills/i-am-cooked/SKILL.md) | emergency prep in a hurry for interviews, oral defenses, or presentations — surfaces tough codebase-grounded questions, AI-slop weak spots, edge cases, and honest answers (or a live mock grill). |
| [`/stop-overthinking`](./skills/stop-overthinking/SKILL.md) | session toggle to stop models from overthinking and burning tokens when context gets huge (e.g. fast coding models like DeepSeek-V4.1-Flash-1017 that write great code but start spiraling in long chats) — skips playbooks/subagents, caps exploration, makes the smallest working edit, and pins active constraints on every reply so rules don't drift. |
| [`/narrow`](./skills/narrow/SKILL.md) | standalone bug-narrowing loop derived from `poteto-mode` — use when you want to circle suspect areas, binary-search the cause with evidence, and prove the root cause without entering full `poteto-mode` or applying a fix. |
| [`/ui-audit`](./skills/ui-audit/SKILL.md) | audit or rate UI designs directly from code across any platform (Android/TV/Wear, iOS/macOS, Windows/Linux, Web) — flags skipped native toolkits, reinvented widgets, AI UI slop (gradients, liquid glass, emoji clutter), and platform-ergonomics bugs. |

## Install

### Claude Code

```bash
/plugin marketplace add log1cs/pstack2
/plugin install pstack@pstack2
```

### Antigravity

```bash
agy plugin install https://github.com/log1cs/pstack2
```

### Codex

```bash
codex plugin marketplace add log1cs/pstack2
```

### Other clients

```bash
npx skills add log1cs/pstack2
```

> [!WARNING]
> For other clients, stability/functionality might differ compared to the mentioned harnesses.
