# Lipa

Collaboration tool for teams: shared pages built from blocks (in the spirit of Microsoft Loop)
with an integrated issue tracker. Sync with external trackers such as GitLab comes after the
app itself works.

- **Developer:** one person. Optimise for that person understanding every part of the code.
- **Deployment:** must work both self-hosted and as SaaS.
- **Stack:** web UI + Python backend. Everything else is undecided until recorded as an ADR.
- **Status:** planning. There is no application code yet.

## Where things are

| Path | Contents |
| --- | --- |
| `docs/product/vision.md` | What Lipa is, who it is for, non-goals |
| `docs/product/mvp.md` | Scope of the first usable version |
| `docs/product/glossary.md` | The one meaning of each domain word. Use these words in code. |
| `docs/architecture/overview.md` | Current system picture and list of open decisions |
| `docs/architecture/adr/` | One file per architecture decision |
| `docs/plans/roadmap.md` | Milestones in order |
| `docs/plans/active/`, `done/` | One plan per feature |

## Workflow

1. A feature starts as a plan: `/plan-feature`. No feature code without a plan in `docs/plans/active/`.
2. The plan is implemented step by step: `/implement-plan`.
3. A decision that is hard to reverse (a dependency, a data model, a protocol) is recorded with `/adr`
   before the code that relies on it is written.
4. A finished plan moves to `docs/plans/done/`.

Small fixes and refactors do not need a plan.

## Code rules

The owner must be able to read and understand all of it. When simple and clever disagree, simple wins.

- Write the obvious version first. No abstraction until there are at least two real uses for it.
- One responsibility per module, and a name that says what it is. No `utils`, `helpers`, `manager`, `common`.
- Short functions with explicit inputs and outputs. No hidden global state, no magic (metaclasses,
  implicit registration, monkey-patching, heavy decorators).
- Full type hints in Python, strict types in the UI code.
- Names come from `docs/product/glossary.md`. A new domain concept is added to the glossary first.
- Comments explain why, not what. Every module starts with one or two lines saying what it is for.
- Few dependencies. Adding one needs a reason stated to the owner; a significant one needs an ADR.
- No speculative features, config options or extension points that no plan asks for.
- Every behaviour has a test that would fail if the behaviour broke.
- Do not leave dead code, commented-out code or TODOs without a plan reference.

When introducing a technique or library the owner may not know, explain it in a few sentences in
the conversation: what it is, why it is used here, and where to look in the code.

## Hard rules

- Do not commit or push unless asked.
- Do not change an accepted ADR. Write a new one that supersedes it.
- Keep `docs/architecture/overview.md` true: update it in the same change that makes it outdated.

## Commands

None yet. Build, test, lint and run commands are added here when the project is scaffolded.
