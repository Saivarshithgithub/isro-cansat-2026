---
name: animated-flow
description: Use when a README should show the main workflow of the project as a looping animated diagram, after reading the code to find that workflow.
---



# Animated flow diagram



## 1. Find the flow

Read the code and find the one thing that moves through this project (a packet, a request, a job). Note where it starts, each step, where it branches, and where it ends.



## 2. Decide what the README needs

Add an animated SVG diagram (and link it in `README.md`) when the repository has a multi-step execution path, routing/branching decision, queue/retry loop, or state transition that is easier to follow visually than in prose alone. Pair it with a concise Markdown step/branch table (and project-specific reference tables such as endpoints, CLI commands, modules, or config vars) only when those items actually exist in the code and clarify how each step or branch behaves. Add nothing at all (or keep `README.md` untouched) if the repository has no real runtime/data flow (such as a bare config dump, static notes, or a single helper file) or if the existing diagram and tables already match the current code accurately.
Replace an existing diagram of the same flow. Never keep both.
If the existing diagram does not follow the style in `examples/flow-example.svg` (more than 6 boxes, text crossed by wires or rings), redraw it even if it is accurate.



## 3. Draw it

Copy the look of `examples/flow-example.svg`:

- Style rules: Keep the dark slate canvas (`#0a0c10` / `#11151c`) and orthogonal connectors with chevrons; use about 5 boxes, never more than 6 (split into separate diagrams if a flow has more); render the moving dot as a signal-green (`#4cf490`) circle with a subtle glow; make the target box blink with a green tint (`rgba(76, 244, 144, 0.24)` pulsing down to `rgba(76, 244, 144, 0.06)` and back) when the dot hits it; expand an arrival ring (`scale(0.5)` to `scale(2.2)`, fading out) at the destination; and run all motion on a single shared CSS `@keyframes` loop (around 6s to 12s) with no JavaScript or external scripts.

- Text and size rules: Use a clean monospace/sans-serif stack on a fixed `viewBox` (such as `880x340`) with `width="100%"` and `height="100%"`; keep a short title, a one-sentence claim subtitle, compact node tags/titles/subtitles that fit inside each box without clipping, short packet labels, and a brief legend at the bottom so the static diagram still reads clearly even if animation is paused or stripped.



## 4. Check

- How does the agent prove each step is real: Match every node, arrow/branch condition, retry/fallback path, endpoint/command/function name, and config key to an actual file path, symbol, handler, or configuration entry verified in the codebase, and verify the SVG markup has valid syntax, closed tags, no text overflow, and synchronized `@keyframes` percentages on the shared loop.

- What should it tell you at the end: Report which files and `README.md` sections were updated, list the verified code files/symbols backing each step and branch, note any assumptions or parts skipped because they were not in the code, and flag any SVG layout or timing checks that still need a visual look in a browser or previewer.

