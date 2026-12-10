---
name: narrow
description: "Scientifically narrow down a bug or unknown failure to its root cause by circling suspect areas, splitting the search space, and proving the mechanism with evidence — without entering full poteto-mode or applying a fix. Use for /narrow."
disable-model-invocation: true
---

# Narrow

Circle and narrow down the cause of a bug, crash, regression, or weird behavior until the exact root cause is proven — without kicking off full `poteto-mode` ceremony or shipping a fix. Diagnosis only: do not apply a fix unless the user asks afterward, and clean up any temporary debug logging/instrumentation when done.

## Ground rules

- **Evidence over guessing.** Every elimination must come from a real observation (repro output, logs, trace, profiler, `git bisect`, `gdb`/`frida`/`adb logcat`/tombstone, or temporary instrumentation). Never cross off a suspect by intuition alone.
- **Keep tracing backward.** Do not stop where the symptom surfaced — trace back to the first wrong decision or invalid state that caused it.
- **Attack the premise if stuck.** If two probes sharing the same assumption fail to explain the symptom, stop, write down the shared assumption in one sentence, and test that assumption directly before probing further.
- **Stay honest.** If a region cannot be observed locally (e.g. requires hardware/device input you cannot reach), narrow right up to that boundary and state the exact probe needed next.

## Narrowing loop

1. **Anchor the symptom.** Pin down the exact failure and the cheapest repro or live signal (failing command, test, log, crash dump, or trace).
2. **Circle the suspect region.** Name the candidate layers, files, or functions between input and symptom (check `git log` / `git bisect` if it looks like a regression).
3. **Pick the highest-leverage split.** On each pass, choose the single probe, log, assertion, or breakpoint that cuts the largest share of the remaining search space.
4. **Eliminate and tighten.** Run the probe, record what was **ruled out** vs. what **survived**, and repeat inside the surviving region until only one mechanism remains.
5. **Prove and clean up.** Confirm the surviving mechanism with concrete output, map it to the exact `file:line` / symbol, and revert any temporary instrumentation.

## Output

- **Suspected / proven cause:** exact `file:line` and symbol (or the narrowed boundary if blocked).
- **Elimination trail:** compact step-by-step list of each split → observed evidence → ruled out vs. survived.
- **Proof:** the exact command/log/trace snippet confirming the mechanism.
- **Next step:** 1-line pointer to what the fix would touch (no fix applied yet).
