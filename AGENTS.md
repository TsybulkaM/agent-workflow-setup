# AGENTS.md

## Purpose

Concise agent-facing handbook combining architecture overview, spec usage, development workflow, and testing requirements for AI agents and automation working in this repository.

---

## Before Starting

1. `.ai/memory/MEMORY.md` — prior feedback, project decisions, and user preferences _(read only if the file exists)_
2. `.ai/specs/SPECS-FOR-AGENTS.md` — short guide on how to read and use specs
3. `.ai/specs/{feature-name}/` — spec for the feature to implement (`requirements.md` → `design.md` → `tasks.md`)

---

## Essential Rules

- Always check for an existing spec under `.ai/specs/{feature-name}/` before implementing.
- If a spec does not exist for a non-trivial feature, create one and ask the user for explicit approval before writing any code.
- Read all details in `.ai/specs/SPECS-FOR-AGENTS.md` on how to read and use specs properly.
- Reference requirement numbers and the spec directory in any implementation PR.

---

## Workflow: Develop → Test → Refactor

1. **Develop** (from spec) — implement tasks in order; make small, focused commits that map to single tasks.
2. **Test** — unit tests cover all business logic; integration tests for DB, messaging, or inter-service flows.
3. **Refactor** — only after tests are green; update the spec if design changes.

---

## Context & Memory Management

### "Just in Time" Context Strategy

Maintain lightweight identifiers (file paths, memory references) and load data dynamically using tools as needed. Do not pre-load all potentially relevant files at the start of a session — fetch only what the current task requires.

### Task Tracking

Mark each task `[x]` in `tasks.md` **immediately** when it is complete — not at the end of the session. If a task is skipped, changed, or superseded, update its description to reflect the actual outcome rather than leaving it unchecked.

### Memory File Usage

Save memory files **during work**, not only at the end. Trigger points:
- User rejects an approach or corrects your direction → save a `feedback` memory immediately.
- A non-obvious design decision is made → save a `project` memory.
- You learn something about the user's preferences or background → save a `user` memory.

Keep the active context narrowly scoped — store details that can be retrieved on demand rather than pre-loading everything upfront.

### Context Overflow

When context utilization is high or the active task is shifting significantly, **write a message to the user** — do not continue silently. Example:

> "The context window is nearing its limit. I recommend starting a new session. In the new session, re-read the relevant spec and resume from the last completed task in `tasks.md`."

---

## CI / Deployment

Infra/pipeline/manifest changes must be coordinated with platform owners and referenced from the spec. Keep infra changes scoped and reviewed separately when required.

---

## Best Practices

- Small PRs — one concern per commit.
- Tests-first mindset for acceptance criteria.
- Keep unit tests fast; tag slow integration tests.
- Keep secrets out of code; use env/secret manager.
- Use feature flags for risky, large changes.
- Document design rationale in the spec or PR description.
