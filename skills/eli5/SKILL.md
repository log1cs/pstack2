---
name: eli5
description: "Explain unfamiliar architecture, protocols, or code from zero assumed context with clear visuals and diagrams. Use for /eli5 when /teach or /bro isn't enough or you're brand new to an area."
disable-model-invocation: true
---

# ELI5

Explain how a piece of code, subsystem, or architecture actually works so a newcomer can follow it end to end. Read-only: explain, do not edit code.

## Ground rules

- **Read the real code first.** Ground every step in the actual files, symbols, and data flows in the workspace.
- **Do not invent stuff. Be honest.** Never fill gaps with plausible guesses or bend reality to fit an analogy. If a part is missing, dynamic, or unverified, say so explicitly.
- **Write for a newcomer.** Assume zero prior context on this subsystem. Use plain English and define any unavoidable jargon in one short sentence the first time it appears.
- **Make it concrete.** Use a concrete example with real values (or a short story/analogy when it clarifies the mental model) and map every piece back to the actual code.
- **Anchor to a real reference when it helps.** Compare the subsystem to a real, familiar system (an everyday system or a well-known software counterpart) and explicitly note where the comparison breaks down.
- **Visualize whenever possible.** Include a clean Mermaid or ASCII diagram for any flow, architecture, state transition, or data layout. Keep each diagram small and readable rather than cramming everything into one giant graph.

## Structure

1. **Big picture (2–3 sentences)**: What this thing does, what problem it solves, and where it sits in the system.
2. **Visual breakdown**: A clean Mermaid or ASCII diagram showing the moving parts and how data or control flows between them.
3. **Concrete walkthrough**: Pick one real scenario with concrete inputs/values (or a simple analogy mapped 1-to-1 to the code) and trace it step by step through the actual files and functions.
4. **Component map**: A short table mapping each concept/part to its real file path and symbol so the reader can jump straight into the code.
5. **Terms & caveats**: 1-line definitions for unavoidable terms, plus any real edge cases or parts you could not verify from the code.
6. **Where to go next**: Anticipate the 2–3 most likely follow-up questions a newcomer would hit next and point to the exact files or areas to zoom into if they want to dig deeper.
