# Codex Brainstorming

A lightweight brainstorming and design-record workflow for Codex.

This Skill keeps the useful parts of design exploration without turning them into a mandatory approval gate. It is intended for explicit `$codex-brainstorming` use or clear requests such as:

- 头脑风暴
- 梳理方案
- 比较几种思路
- 先讨论设计
- 发散或收敛方案

It should not be inferred merely because a task fixes a bug, edits files, implements an existing plan, runs in Goal Mode, or continues already-confirmed work.

## Behavior

- Clarifies material ambiguity and challenges assumptions.
- Records the agreed design before implementation.
- Lets Codex Plan Mode remain the only implementation-plan owner.
- Continues directly after design and planning; there is no fixed second confirmation.
- Preserves targeted approval for irreversible or high-impact external actions.

## Install

The installable Skill is the [`codex-brainstorming`](codex-brainstorming) subdirectory.

For a simple local installation, copy or link that directory into the Codex Skill root:

```bash
ln -s /absolute/path/to/codex-brainstorming/codex-brainstorming \
  ~/.codex/skills/codex-brainstorming
```

Managed environments can install the same subdirectory into their Codex Agent-private Skill layer.

## Maintain

Edit and validate the repository checkout first. After committing and pushing, refresh the managed Codex installation from the `codex-brainstorming` subdirectory.

The repository-level [`docs/design`](docs/design) directory records design decisions for this Skill. It is not part of the installed Skill package.
