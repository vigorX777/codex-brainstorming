---
name: codex-brainstorming
description: "Clarify and record a design only when the user explicitly invokes $codex-brainstorming or clearly asks to 头脑风暴, 梳理方案, 比较几种思路, 先讨论设计, or 发散/收敛方案. Do not infer usage merely from routine fixes, direct edits, implementation of an existing plan, PLEASE IMPLEMENT THIS PLAN, Goal Mode, or already-confirmed work."
---

# Codex Brainstorming

Use brainstorming as a design-analysis workflow, not as an approval gate.

## Core workflow

1. Inspect the relevant project context before proposing a design.
2. Restate the goal, challenge material assumptions, and ask only questions whose answers would change the design.
3. Present the recommended design with scope, main approach, trade-offs, risks, and acceptance criteria.
4. Follow the user's requested outcome:
   - For discussion only, return the design without writing files or implementing.
   - For a build or change in Default or Goal Mode, save the design record, create only the implementation plan the project needs, self-review both, and implement directly in the same task.
   - For an existing or already-confirmed plan, do not reopen design or create another plan unless the user explicitly asks for design review.

Never require a fixed design confirmation or a second execution confirmation. In Goal Mode, treat design and planning as internal phases and continue toward the goal.

## Codex Plan Mode

Treat Codex Plan Mode as the sole owner of the implementation plan.

- Follow Plan Mode restrictions: inspect and discuss, but do not write files or implement.
- Contribute design analysis to the final Plan Mode plan; do not generate a separate Skill implementation plan.
- When implementation starts after Plan Mode, first save the agreed design record, then execute the final Plan Mode plan directly.
- Do not re-plan, duplicate the Plan Mode plan in a project file, or request another approval.

## Design record

When implementation will occur in a writable project, preserve the agreed design before changing the product or code.

- Follow the project's existing documentation convention.
- If none exists, write `docs/design/YYYY-MM-DD-<topic>.md`.
- Record the background and goal, confirmed facts and constraints, selected approach and trade-offs, scope and non-goals, key structure or data flow, risks, and acceptance criteria.
- Keep step-by-step implementation tasks out of the design record.
- If no persistent project exists, keep the design in the task unless the user names a destination.

Outside Plan Mode, write a separate implementation plan only when the project convention or task complexity requires it. Follow the existing convention or use `docs/plans/YYYY-MM-DD-<topic>.md`, then implement without waiting.

## Required pauses

Pause only when:

- a material unknown cannot be safely resolved from context;
- the action deletes data without recovery;
- the user has not yet authorized publishing, pushing, sending messages, spending money, changing permissions, or operating production systems.

Ask one targeted question or request the specific approval needed. Do not turn these exceptions into a general workflow gate.

## Design standard

- Keep the design proportional to the task.
- Prefer the smallest solution that meets the confirmed goal.
- Preserve project rules and existing user changes.
- Include concrete verification or acceptance checks.
