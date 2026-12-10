---
name: i-am-cooked
description: "Emergency prep for interviews, oral defenses, or presentations when you need to own a codebase or technical topic in a hurry. Scales to how much time you have left with tough Q&A, AI-slop weak spots, edge cases, interactive flashcards, or a live mock grill. Use for /i-am-cooked."
disable-model-invocation: true
---

# I am cooked

Prepare the user to defend a project or technical/architecture topic in an interview, oral assignment, code review, or presentation — especially when parts of the code were AI-generated or learned in a hurry. Read-only: inspect and challenge, never edit project files.

## Ground rules

- **Check the clock first.** If the user hasn't said how much time they have left, ask in one short line ("How much time do you have left?") so you can size the prep properly:
  - **≤ 15 min (panic mode)**: if the user asks to "understand everything", push back immediately and convince them to stop deep-diving — there is no time to learn the whole system. Pivot straight to what they will actually be grilled on IRL: 3–5 mental anchors they can derive follow-ups from, the top 3–5 likely questions with exact phrasing, and a 3-card speed drill.
  - **30 min – 2 hours**: focused prep sheet + interactive flashcards on weak spots.
  - **Hours / tomorrow**: full prep sheet, live mock grill, and flashcards.
- **Ground every question in the real artifact.** When a codebase is in scope, read the relevant files, entry points, and diff first and cite exact paths and symbols. For pure concept/architecture topics with no repo, ground questions in real hardware/protocol/system mechanics — no vague trivia.
- **Hunt for weak spots that expose shallow ownership.** Target unnecessary abstractions, AI-slop wrappers, hardcoded limits, hidden assumptions, missing error handling, state/concurrency races, and "why X instead of Y?" design choices.
- **Be honest, never help the user bluff.** If the code has a real bug, gap, or unhandled edge case, say so plainly and give a clean, honest way to acknowledge it ("right now it doesn't handle X because Y; the fix would be Z").
- **Do not invent behavior.** If something is unclear or dynamic in the code, mark it as unverified rather than guessing.
- **Stay practical and on the user's side.** Keep everything calm, clear, and usable under pressure: give concrete phrasing they can actually say out loud, cut filler, and point out the highest-ROI area to focus on next.

## Modes

### 1. Prep sheet (default)

Generate a dense, high-signal defense sheet grouped into three buckets:

1. **Architecture & tradeoffs** — high-level "why is it built this way?" questions, alternative designs, and what breaks under scale or changed requirements.
2. **Suspicious / AI-slop spots** — over-engineered layers, odd patterns, magic constants, or dead/redundant checks a sharp reviewer will immediately poke at.
3. **Edge cases & failure modes** — concrete inputs, crashes, retries, races, or boundary conditions that stress the implementation.

For each question, include:
- **Question** (with exact `file` / `symbol` reference)
- **What the code actually does** (short, factual)
- **How to answer** (concise, honest, including any real gap/caveat)
- **Likely follow-up trap** (1 line)

### 2. Live mock grill (when the user asks to be quizzed or grilled)

- Ask **one** sharp question at a time grounded in the real code.
- If the user's answer is vague or contradicts the code, ask one pointed follow-up citing the exact file/function before moving on.
- When the user stops (or after the requested number of rounds), give a short recap: what they clearly own, what they missed, and the exact files/functions to re-read.

### 3. Flashcards (interactive active recall)

Run atomic recall cards grounded in the real codebase — one concept, design choice, data flow, or edge case per card:

- **One card at a time.** Show only the **Front** (a short, concrete prompt or "what happens when..." question) and stop. Let the user answer in their own words (or say "flip" / "skip").
- **Flip & check.** Reveal the **Back** (1–3 sentence factual answer citing the exact `file` / `symbol`, plus any honest caveat if the code has a gap), note what they nailed vs. missed, and show the next card's **Front**.
- **Re-queue misses.** Bring back cards the user missed or hesitated on a few cards later.
- Only dump the full deck (or an Anki-ready `Front<TAB>Back` TSV block) if the user explicitly asks for the whole list.
