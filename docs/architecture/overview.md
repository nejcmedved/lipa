# Architecture overview

Status: nothing is built. This file lists what is fixed and what is still open. Once decisions are
made, it becomes the living picture of the system and links to the ADRs behind it.

## Fixed constraints

- One developer, who must understand all of the code. Prefer boring, well-documented technology.
- Runs both self-hosted and as SaaS from the same codebase.
- Web UI and a Python backend.
- External tracker sync (GitLab first) comes later, but the issue model must leave room for it.
- Real-time co-editing of pages with live cursors is a product requirement (see `../product/vision.md`).
- Online only; no offline editing.
- A block can be shared between several pages and stay in sync, so blocks need an identity and
  storage that is independent of a single page.
- Issues are their own entities with their own storage, not pages and not blocks. Pages reference them.

## Open decisions

Each becomes an ADR in `adr/`. Rough order, because earlier ones constrain later ones:

1. **Collaboration technique.** Real-time co-editing is required; the open part is how: which
   CRDT or other sync approach, and which library. This is the largest decision in the project.
2. **Editor.** Which editor framework the UI builds on, and how blocks are represented.
3. **Content and issue data model.** How pages, blocks and issues are stored and how they relate,
   including shared blocks, tags and backlinks.
4. **Backend framework and API style.** Python framework, REST or something else, how real-time
   messages travel.
5. **Database.**
6. **UI framework.**
7. **Auth and tenancy.** One model that serves both a single self-hosted team and many SaaS teams.
8. **Repository layout and tooling.** Monorepo structure, package managers, lint, tests, CI.
9. **Packaging for self-hosting.**

## Reserved for later: external sync

To avoid a painful retrofit, the issue model should from the start allow an issue to carry a
reference to an external counterpart (which system, which ID, when last synced), and sync should
sit behind one adapter interface. Nothing beyond that is built before the app works on its own.
