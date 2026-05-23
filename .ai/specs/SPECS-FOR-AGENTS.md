# Spec-Driven Development: Agent Guidelines

## What is a Spec?

A **spec** is a formal design document created **before implementation** for any new feature, module, or significant change. Specs live in `.ai/specs/` directory and serve as the single source of truth for what is being built and why.

Each spec contains three documents:
1. **requirements.md** — What must be built (acceptance criteria in EARS format)
2. **design.md** — How it will be built (architecture, APIs, data models, error handling)
3. **tasks.md** — Ordered, granular implementation steps

---

## Spec Directory Structure

```
.ai/specs/
├── {feature-name}/
│   ├── requirements.md          ← acceptance criteria (EARS format)
│   ├── design.md                ← technical architecture & design decisions
│   └── tasks.md                 ← ordered implementation steps [x] mark complete
└── templates/                   ← templates for new specs
    ├── requirements-template.md
    ├── design-template.md
    └── tasks-template.md
```

---

## What You (the Agent) Should Do

### When Creating a New Feature

1. **Check if a spec already exists** in `.ai/specs/`
   - If it does, read it fully before starting implementation
   - Extract: requirements, design decisions, API contracts, task list
   
2. **If no spec exists, create one first**
   - Create directory: `.ai/specs/{feature-name}/` (kebab-case, lowercase)
   - Copy three templates: `cp .ai/specs/templates/*.md` into your directory
   - Rename: `requirements-template.md` → `requirements.md`, same for design and tasks
   - Author the spec following the rules below
   - **Present the spec to the user and ask for explicit approval before writing any code**

---

## How to Read a Spec (for implementation)

### Read in this order:

1. **requirements.md**
   - Each criterion uses ONE EARS pattern: THE, WHEN, WHILE, IF...THEN, or WHERE
   - All acceptance criteria must pass for the feature to be complete
   - Glossary defines all domain terms — check it if terminology is unfamiliar

2. **design.md**
   - Overview section explains the technical approach and why it was chosen
   - Architecture section shows how components interact (new/modified modules, dependencies)
   - Component Design section describes each component's responsibility and interface
   - Data Models section defines new or modified data structures
   - Error Handling section lists edge cases and expected behavior
   - Testing Strategy section lists properties that must be verified
   - If applicable: API Contract specifies REST endpoints and message schemas

3. **tasks.md**
   - Numbered hierarchically (1, 1.1, 1.2, 2, 2.1, etc.)
   - Each task produces one verifiable artifact (code, test, API endpoint, etc.)
   - Tasks are **ordered** — later tasks may depend on earlier ones
   - Each task references the requirement or design section it satisfies
   - Mark `[x]` as you complete them for tracking

---

## Key Rules While Implementing from a Spec

### ✓ DO

- **Follow the task order exactly** — later tasks may depend on earlier ones
- **Update task checkboxes** (`[x]`) as you complete them
- **Reference requirements by number** in your commit messages and PR descriptions
- **Test every acceptance criterion** — write unit/integration tests that verify each one
- **Use component names from the design document** — consistency matters
- **Check the Testing Strategy section** for properties you must verify
- **Handle error scenarios** listed in Error Handling section

### ✗ DON'T

- *Skip requirements* or assume you know better — if a requirement seems wrong, raise it with the user
- *Reorder tasks* without understanding dependencies
- *Change contracts* (APIs, messages, schemas) after the spec is approved without a new spec PR
- *Add features not in the spec* — scope creep breaks the design
- *Ignore acceptance criteria* — each one must pass

---

## Typical Agent Workflow

```
1. User asks: "Implement feature X"
   ↓
2. Check: Does X have a spec in .ai/specs/?
   ├─ YES → Read spec fully (requirements → design → tasks)
   └─ NO  → Create spec → present to user → ask for approval → wait for confirmation → implement
   ↓
3. Extract the task list from tasks.md
   ↓
4. Implement tasks in order:
   - Write code
   - Write tests to verify acceptance criteria
   - Mark [x] in tasks.md as you complete each task
   ↓
5. When all tasks are [x], feature is complete
   ↓
6. Open PR linking to approved spec
```

---

## How to Know a Spec is Good

A well-formed spec has:

- **No placeholders** — all `<!-- REPLACE THIS -->` markers are replaced
- **Clear glossary** — every domain term is defined
- **EARS-formatted criteria** — start with THE, WHEN, WHILE, IF...THEN, or WHERE
- **No vague language** — no "quickly", "reasonably", "as appropriate", etc.
- **Design references requirements** — each design section explains why it exists
- **Tasks reference design** — each task can be traced back to a requirement
- **Tests specified** — testing strategy section exists and is concrete
- **No escape clauses** — no "where possible", "if feasible", "ideally"

---

## EARS Patterns Reference

| Pattern | Keyword | Example |
|---|---|---|
| Ubiquitous | `THE` | `THE UserService SHALL return user profile data in JSON format.` |
| Event-driven | `WHEN` | `WHEN a payment is received, THE NotificationService SHALL send a confirmation email.` |
| State-driven | `WHILE` | `WHILE an export is in progress, THE System SHALL reject duplicate export requests.` |
| Unwanted-event | `IF … THEN` | `IF required fields are missing, THEN THE ValidationService SHALL return HTTP 400.` |
| Optional-feature | `WHERE` | `WHERE audit logging is enabled, THE AuditService SHALL record all data modifications.` |

## Example Requirement (EARS Format)

❌ **Bad:**
```
The system should process data efficiently.
```

✓ **Good:**
```
WHEN a user submits a record with all required fields, THE ValidationService SHALL 
return a success response within 5 seconds and store the record in the database.
```

---

## File Locations Reference

| What | Where |
|---|---|
| Spec templates | `.ai/specs/templates/` — Copy when creating new spec |
| Approved specs | `.ai/specs/{feature-name}/` — Read before implementing |
| Agent SDD guide | `.ai/specs/SPECS-FOR-AGENTS.md` — Quick guide for agents |

---

## Quick Checklist: Before You Start Coding

- [ ] Spec exists in `.ai/specs/{feature-name}/`
- [ ] I've read requirements.md fully
- [ ] I've read design.md fully
- [ ] I understand all components, APIs, and messages
- [ ] I have the task list from tasks.md
- [ ] I understand the testing strategy
- [ ] I know what error scenarios to handle

If any checkbox is unchecked, read the spec more carefully first.
