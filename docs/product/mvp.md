# MVP

Status: draft. Feature list agreed on 2026-12-04; details and "done when" still to be refined.

The MVP is the smallest version one small company could use for real work.

## In scope

Accounts and workspaces
- Sign up, sign in, create a workspace, invite members.

Pages
- Create, rename, organise and delete pages.
- Basic text blocks: paragraph, headings, lists, checklists, code, quote.
- Table block with rows and columns.
- Real-time co-editing: live changes and cursors of other members.
- Embed or mention an issue in a page, showing its current status.
- Shared blocks: one block shown in several pages and kept in sync. Built last, but block
  storage is designed for it from the start.

Projects
- Create projects in a workspace. Each project holds issues and, optionally, pages.

Issues
- Every issue belongs to one project.
- Create and edit issues with a type (at least task and bug), state, assignee and description.
- Issue list with filtering.
- Kanban board per project: issues as cards in columns by state, with drag and drop.

Across both
- Comments on pages and issues.
- Mentions of members, with a notification inside the app.
- Tags on pages and issues, and a view of everything carrying a tag.
- Backlinks: an issue shows the pages that mention it, and a page shows the issues it mentions.
- Full-text search across pages and issues in a workspace.

## Out of scope for the MVP

- Sync with GitLab or other external trackers.
- Email notifications. First addition after the MVP.
- Offline editing.
- Roles beyond admin and member, and per-page access control.
- Configurable issue states.
- The non-goals in `vision.md`.

## Risk

This is a large MVP for one developer. Real-time co-editing is the hardest part and tables inside
a real-time editor add to it. The roadmap should order the work so that something usable exists
early: pages with real-time text first, then issues and the board, then tables, comments and
search, and shared blocks last.

## Done when

A team of three can, without help:
- write a plan together on one page at the same time,
- file a bug and a task, assign them, and move them across the board,
- mention an issue in the plan page and see its state change there,
- comment on the page, mention a colleague, and the colleague is notified,
- find the page and the issues again by searching for a word in them.
