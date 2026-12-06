# Codex Brainstorming

A lightweight brainstorming, design-record, and visual exploration workflow tailored for Codex.

This Skill keeps the useful parts of design exploration without turning them into a mandatory approval gate. It is intended for explicit `$codex-brainstorming` use or clear requests such as:

- 头脑风暴
- 梳理方案
- 比较几种思路
- 先讨论设计
- 发散或收敛方案

It should not be inferred merely because a task fixes a bug, edits files, implements an existing plan, runs in Goal Mode, or continues already-confirmed work.

## Key Capabilities

- **Adaptive Task Scale Framing**: Classifies tasks into Spike (feasibility probe), Bounded (scoped modification), or Architectural (subsystem/interface redesign) to scale analysis depth without adding artificial stopping gates.
- **Deep Design Analysis & Decomposition**: Challenges assumptions, asks focused questions one at a time, decomposes multi-subsystem requests, and evaluates 2-3 approaches with trade-offs and ruthless YAGNI.
- **Visual Companion**: Interactive browser-based companion (`scripts/` and `visual-companion.md`) for real-time UI mockups, architecture diagrams, and side-by-side design options.
- **Design Record & Self-Review**: Preserves agreed designs under `docs/design/` with a built-in self-review check (placeholders, consistency, scope, ambiguity) before writing code.
- **Codex Plan Mode & Goal Mode Native**: Lets Codex Plan Mode remain the sole implementation-plan owner. Continues smoothly toward the goal in Goal Mode without redundant approvals.
- **Targeted Safety Pauses**: Preserves pauses strictly for irreversible actions (data deletion, message sending, financial spend, permission changes, production actions).

## Install

The installable Skill is the [`codex-brainstorming`](codex-brainstorming) subdirectory.

For a simple local installation, copy or link that directory into the Codex Skill root:

```bash
ln -s /absolute/path/to/codex-brainstorming/codex-brainstorming \
  ~/.codex/skills/codex-brainstorming
```

Managed environments can install the same subdirectory into their Codex Agent-private Skill layer.

## Visual Companion Runtime

The optional browser-based Visual Companion lives under `codex-brainstorming/scripts/` and uses only Node.js built-in modules (`http`, `crypto`, `fs`, RFC 6455 WebSocket + `fs.watch` hot reload) plus `bash`.

- **Prerequisites**: Node.js and `bash` (no `npm install` or third-party packages required).
- **Start / Stop**:
  ```bash
  # Launch background companion bound to a project session directory (.superpowers/brainstorm/<id> or /tmp)
  bash codex-brainstorming/scripts/start-server.sh --project-dir /path/to/project
  bash codex-brainstorming/scripts/stop-server.sh <session-dir>
  ```
- **Session Security & Lifecycle**: Each session generates a 32-byte random `?key=` bootstrap secret stored in a port-scoped `HttpOnly; SameSite=Strict` cookie, validates WebSocket `Origin`, blocks path traversal/symlink escapes, and auto-exits after 4 hours of inactivity or when the host PID exits.

## Repository Layout

```text
.
├── codex-brainstorming/        # Installable Codex Skill package
│   ├── SKILL.md                # Trigger rules, Task Scale Framing & workflow
│   ├── visual-companion.md     # Visual Companion protocol and UI component guide
│   ├── agents/openai.yaml      # Skill UI metadata
│   └── scripts/                # Zero-dependency Node.js companion server & bash helpers
└── docs/design/                # Repository-level design decisions (not installed)
```

## Maintain

Edit and validate the repository checkout first. After committing and pushing, refresh the managed Codex installation from the `codex-brainstorming` subdirectory.

The repository-level [`docs/design`](docs/design) directory records design decisions for this Skill. It is not part of the installed Skill package.
