---
name: ui-audit
description: "Audit or compare UI implementations directly from code (and screenshots when available) for any platform. Flags skipped native UI toolkits, reinvented widgets, AI UI slop (gradients, liquid-glass gimmicks, emoji clutter), hardcoded styling, and platform ergonomics bugs. Use for /ui-audit."
disable-model-invocation: true
---

# UI audit

**Audit first, read-only. Never edit, delete, or create any project files until the user explicitly tells you to apply proposed changes.**

Audit a UI — or compare and rate multiple UI designs — directly from the code (and read-only screenshots via `control-ui` / `adb` when available).

## Ground rules

- **Strict two-phase boundary (audit vs. apply).**
  - **During the audit:** strictly read-only. Do not modify files or add temporary debug edits — only inspect, capture read-only screenshots, and report findings with concrete proposed changes.
  - **Only if the user explicitly tells you to apply the proposed changes:** touch **only** the exact items you proposed and the user approved. **Never silently delete, refactor, or "clean up" unmentioned code.** If you are uncertain whether a piece of code is used or how it works, **leave it untouched and ask** — never nuke code out of uncertainty.

- **Detect the target platform and native toolkit first (never cap to a fixed list).** Read the repo's manifest/build files to identify whatever stack it targets — mobile/TV/wearable (Android Compose/Views, Android TV `tv-material`/Leanback, Wear OS, SwiftUI/UIKit), desktop (AppKit, WinUI 3/Fluent, WPF/Avalonia, GTK4/Libadwaita, Qt/Kirigami, Tauri/Electron), cross-platform (Flutter, React Native, Compose Multiplatform, Rust Iced/Slint/egui), web (whatever design system/tokens the repo uses), embedded (LVGL), or TUI — and hold the UI to **that platform's native idioms, standard components, and input model** (touch, D-pad/10-foot, mouse+keyboard, or terminal).
- **Separate intentional styling from AI slop.** Do not flag a cohesive, deliberate custom design language (shared tokens, strong contrast, intact platform ergonomics — e.g. a Metro homage, media player, or game HUD) just because it isn't stock Material/HIG. Flag **AI UI slop** with exact `file:line`: skipped native widgets replaced by hand-rolled containers/drawables, gratuitous gradients or liquid-glass/blur gimmicks that hurt legibility, emoji-stuffed labels instead of vector icons, scattered hardcoded hex colors or magic font sizes bypassing theme tokens, and generic filler copy.
- **Check platform ergonomics in code.** Flag missing D-pad/keyboard focus indicators, inaccessible/unlabeled controls, broken dark/system theme support, undersized hit targets, or layout/overflow hazards.
- **Never give a verdict when uncertain.** Separate **code-proven findings** from visual judgments that cannot be verified from source alone (rendered spacing, clipping, contrast feel). If you are uncertain without seeing the live UI, **do not guess or emit a verdict** — ask the user nicely if you can inspect it live (via `control-ui` / local run, or for Android/TV/Wear devices, ask them to connect the device over `adb` so you can capture a real screenshot). If they decline, **abort immediately** instead of guessing.
- **Be blunt and honest.** Do not praise slop. If a design skipped the platform's toolkit and needs a reset to native components, say so plainly.

## Output

- **Detected platform & expected toolkit:** what the repo targets and which native system it should follow.
- **Slop verdict / rating:** clear call on whether the UI is **Native / clean**, **Mildly slopped**, or **Heavily AI-slopped**. When comparing multiple designs, rank them using the same 4 axes: **Native toolkit fit**, **Platform ergonomics**, **Visual restraint / token discipline**, and **Maintainability**.
- **Findings (`file:line`):** code-proven violations grouped by **Skipped native components**, **AI UI slop**, and **Platform ergonomics**, naming the exact native component or theme token that replaces each one (plus a short **Needs screenshot to verify** note if visual checks couldn't run).
- **Design-system & aesthetic options:** give 2–4 concrete, proven design systems or classic visual directions the user can adopt instead (matched to their platform and app type — e.g. Material 3 / Compose for TV, Microsoft Fluent / WinUI 3 or classic Metro UI, Apple HIG / SwiftUI, GTK4 / Libadwaita, Flutter Material/Cupertino, or clean minimal/typographic web systems like shadcn/Radix), with 1 line on the vibe and tradeoff of each.
- **Proposed changes (do not apply until approved):** the exact 2–3 changes (naming files/components) that would make the UI look and feel intentional fastest.
