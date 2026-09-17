---
name: codex-brainstorming
description: "Clarify and record a design only when the user explicitly invokes $codex-brainstorming or clearly asks to 头脑风暴, 梳理方案, 比较几种思路, 先讨论设计, or 发散/收敛方案. Do not infer usage merely from routine fixes, direct edits, implementation of an existing plan, PLEASE IMPLEMENT THIS PLAN, Goal Mode, or already-confirmed work."
---

# Codex Brainstorming

Use brainstorming as a design-analysis and exploration workflow, not as an approval gate.

## Core workflow

1. **Inspect project context** before proposing designs — check files, docs, patterns, and recent commits.
2. **Classify task scale** (Spike / Bounded / Architectural) to tailor the depth of exploration without adding blocking gates.
3. **Clarify requirements & decompose**:
   - Restate the goal and challenge material assumptions.
   - Ask only questions whose answers would change the design — one at a time, preferring multiple-choice options to accelerate convergence.
   - If the request encompasses multiple independent subsystems, flag this early and help decompose it into sub-projects before detailing individual pieces.
4. **Explore approaches & YAGNI**:
   - For non-trivial problems, outline 2-3 distinct approaches with trade-offs.
   - Recommend a specific path with reasoning.
   - Apply ruthless YAGNI — eliminate unnecessary features and premature abstractions from all approaches.
5. **Design for isolation and clarity**:
   - Decompose into units with single responsibilities, clear interfaces, and explicit dependencies.
   - Follow existing patterns and code conventions. Keep refactoring strictly targeted to what serves the current goal.
6. **Follow the user's requested outcome**:
   - **Discussion only**: Return the design and analysis without writing files or implementing.
   - **Build or change in Default or Goal Mode**: Save the design record, run design self-review, create only the implementation plan the project needs, and proceed directly to implementation in the same task.
   - **Existing or already-confirmed plan**: Do not reopen design or generate another plan unless the user explicitly asks for design review.

Never require a fixed design confirmation or a second execution confirmation. In Goal Mode, treat design and planning as internal phases and continue smoothly toward the goal.

## Task Scale Framing

Tailor analysis depth to task complexity:

- **Spike (Feasibility probe)**: An uncertain idea or feasibility probe ("can we...", "is it possible..."). Formulate the question and a minimal probe plan (2-3 sentences), investigate cheaply, and report findings as a recommendation. Any prototype code is throwaway.
- **Bounded (Scoped change)**: A well-defined change to existing code/flows (e.g. a new flag, endpoint, or targeted bug/feature). Focus on existing code flow, present a concise in-chat design (approach, files touched, verification), and proceed without creating redundant spec documents.
- **Architectural (Subsystem / Interface design)**: New subsystems, new projects, or cross-cutting structural/interface changes. Follow the full exploration flow: clarify intent, evaluate 2-3 approaches with trade-offs, design for unit isolation, record a formal design doc, and run self-review.

## Codex Plan Mode

Treat Codex Plan Mode as the sole owner of the implementation plan.

- Follow Plan Mode restrictions: inspect and discuss, but do not write files or implement.
- Contribute design analysis and options to the final Plan Mode plan; do not generate a separate Skill implementation plan.
- When implementation starts after Plan Mode, first save the agreed design record, then execute the final Plan Mode plan directly.
- Do not re-plan, duplicate the Plan Mode plan in a project file, or request another approval.

## Design Record & Self-Review

When implementation will occur in a writable project, preserve the agreed design before changing product code:

- Follow the project's existing documentation convention.
- If none exists, write `docs/design/YYYY-MM-DD-<topic>.md`.
- Record:
  - Background & goal
  - Confirmed facts & constraints
  - Selected approach & trade-offs
  - Scope & non-goals
  - Key structure, data flow, & interface boundaries
  - Risks & mitigation
  - Concrete verification / acceptance criteria
- Keep step-by-step implementation tasks out of the design record.
- If no persistent project exists, keep the design in the task context.

### Design Self-Review

Before proceeding from design to implementation, run a fast inline self-review:

1. **Placeholder scan**: Ensure no "TBD", "TODO", or vague requirements remain.
2. **Internal consistency**: Ensure architecture, data flow, and feature descriptions match without contradiction.
3. **Scope check**: Confirm the design is focused and right-sized for single implementation.
4. **Ambiguity check**: If any requirement can be interpreted in two ways, make the decision explicit.

Outside Plan Mode, write a separate implementation plan only when the project convention or task complexity requires it (e.g. `docs/plans/YYYY-MM-DD-<topic>.md`), then implement without waiting.

## Visual Companion

When design questions benefit from visual comparison, use the browser-based Visual Companion tool (`scripts/` and `visual-companion.md`).

- **Per-question decision**:
  - Use the **terminal** for text, requirements, tradeoff lists, and conceptual choices.
  - Use the **browser** only when content is visual (UI mockups, wireframes, layout comparisons, architecture diagrams).
- **Just-in-Time offering**:
  - Do NOT offer upfront. Offer only when a question would genuinely be clearer shown than told.
  - Offer as its own standalone message. If the user agrees, start the server:
    ```bash
    scripts/start-server.sh --project-dir <path> --open
    ```
- **Lifecycle**:
  - Write semantic HTML fragments to `screen_dir` using built-in classes (`.options`, `.cards`, `.split`, `.mockup`, `.pros-cons`).
  - Read user selections from `$STATE_DIR/events` on the next turn.
  - Push `waiting.html` when returning to terminal-only discussion.
  - Run `scripts/stop-server.sh <session_dir>` when finished.
  - See `visual-companion.md` for complete API and layout details.

## Required Pauses

Pause only when:

- A material unknown cannot be safely resolved from context;
- The action deletes data without recovery;
- The user has not yet authorized publishing, pushing, sending messages, spending money, changing permissions, or operating production systems.

Ask one targeted question or request the specific approval needed. Do not turn these exceptions into a general workflow gate.

## Design Standard

- Keep the design proportional to the task.
- Prefer the smallest solution that meets the confirmed goal.
- Preserve project rules and existing user changes.
- Include concrete verification and acceptance checks.
