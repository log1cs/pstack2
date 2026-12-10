---
name: eli5
description: "Explain unfamiliar architecture, protocols, code, math, or algorithms from zero assumed context with step-by-step visual traces and diagrams. Use for /eli5 when /teach or /bro isn't enough or you're brand new to an area."
disable-model-invocation: true
---

# ELI5

Explain how a piece of code, subsystem, architecture, math concept, or algorithm actually works so a newcomer can follow it end to end. Read-only: explain, do not edit code.

## Ground rules

- **Step-by-step visual trace is the main thing.** Pick a small, concrete example (real input values, a 4–6 element array, small graph, or concrete request) and **visualize the state at every single step** while explaining what changed and why. Do not skip intermediate steps with `...` before the pattern is obvious.
- **Match the visual to the problem type, and keep it CLI-clean.** Never wrap whole steps in heavy outer box-drawing tables — use clean whitespace gutters, `▶` active markers, and `▲` pointers, boxing only the data structure or components themselves:
  - Arrays, pointers, sorting, memory → boxed cells (`┌───┬───┐`) + `▲` pointers + `──▶` transitions.
  - Stacks, queues, linked lists → stacked or chained boxed nodes with `top`/`head`/`next` arrows.
  - Trees, graphs, recursion → indented ASCII trees or call-stack frames with return values.
  - Architecture, protocols, IPC, pipelines → clean Mermaid or boxed `A ──▶ B ──▶ C` flow diagrams.
  - Math, equations, bit ops → vertically aligned step-by-step derivations or bit-lane grids.
- **Keep live code side-by-side optional.** After finishing the visual walkthrough, explicitly ask: *"Do you want me to walk through this live with the code snippets side-by-side?"* When the user says yes (or asks upfront), place the real code lines with `▶` and inline `//` values on the left, a clean whitespace gutter in the middle, and the boxed visual state on the right.
- **Read the real code first (when a codebase is in scope).** Ground every step in the actual files, symbols, and data flows in the workspace. For pure math, algorithms, or concept topics with no repo, trace concrete worked examples directly.
- **Do not invent stuff. Be honest.** Never fill gaps with plausible guesses or bend reality to fit an analogy. If a part is missing, dynamic, or unverified, say so explicitly.
- **Write for a newcomer.** Assume zero prior context. Use plain English and define any unavoidable jargon in one short sentence the first time it appears.
- **Anchor to a real reference when it helps.** Compare the concept to a real, familiar system (an everyday system or a well-known software counterpart) and explicitly note where the comparison breaks down.
- **Keep diagrams readable.** Prefer several small, focused ASCII/Mermaid snapshots over one giant unreadable graph.

## Structure

1. **Big picture (2–3 sentences)**: What this thing does, what problem it solves, and (when helpful) a real-world reference + where that comparison breaks down.
2. **Overview diagram**: A clean Mermaid or ASCII diagram of the moving parts or data layout.
3. **Step-by-step visual walkthrough (core section)**: Generate or pick a small concrete input and trace **every step** with a visual state snapshot (ASCII boxes, pointers, values, or flow arrows) plus 1–2 plain sentences on what just happened and why.
4. **Component map (for codebases)**: A short table mapping each part to its real file path and symbol so the reader can jump straight into the code.
5. **Terms & caveats**: 1-line definitions for unavoidable terms, plus any real edge cases or parts you could not verify.
6. **Where to go next**: Anticipate the 2–3 most likely follow-up questions a newcomer would hit next and point to the exact files, edge cases, or concepts to zoom into next.

## Decompiled code (IDA / Ghidra / disassembly)

When the user pastes disassembly or decompiled pseudocode (IDA, Ghidra, Binary Ninja, Rizin, etc.):

1. **Clean and rename first.** Strip decompiler noise (redundant casts, ugly temporaries like `v1`/`a2`/`param_1`, tangled control flow) and rename functions, variables, and constants to meaningful names based on what the code provably does. Mark any uncertain inferences explicitly.
2. **Offer a target-language rewrite when possible.** Ask if they want the cleaned logic rewritten in a language they are more comfortable reading (e.g., Python instead of ASM/C) and replicate the behavior faithfully when that language can express it.
3. **Reject immediately if the target language cannot cover the semantics.** If the code depends on low-level mechanics the requested language hides or cannot faithfully model (raw pointer arithmetic, memory layout/padding, union type-punning, MMIO/`volatile`, inline ASM, C++ vtables/ownership, bit-exact overflow/UB), refuse the translation right away, state in one sentence what would be lost, and walk them through the cleaned C/C++ (or annotated ASM) directly.
