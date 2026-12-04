# Vision

Status: draft. Sections marked (open) are still to be decided.

## What Lipa is

A collaboration tool for small companies that combines documents and work tracking in one place:
pages built from blocks that several people edit together in real time, and an issue tracker that
lives in the same workspace.

## Who it is for

Small companies that build software, where engineers, testers, product managers and similar roles
work together. They use Lipa to file tasks and bugs, make plans and write documents.

This means Lipa must be comfortable for people who are not developers. Nothing in the main flows
may assume knowledge of Git or developer tooling.

## Core decisions

- **Real-time co-editing.** Several people edit the same page at once and see each other's changes
  and cursors live, as in Microsoft Loop.
- **Issues are separate from pages.** Issues live in their own tracker with their own fields
  (type, state, assignee and so on). A page can embed or mention an issue and shows its current
  status. Issues are not pages and not blocks.
- **Self-hosted and SaaS** from the same codebase.
- **Web UI with a Python backend.**
- **External tracker sync** (GitLab first) is wanted, but only after the app works on its own.

## Connecting pages, projects and issues

Pages, projects and issues should feel like one connected system, not three tools side by side.
The model:

- **Project** groups work inside a workspace. Every issue belongs to one project, and each project
  has its own board. A page can belong to a project or sit at workspace level.
- **Tag** is a workspace-wide label that can be put on both pages and issues, across projects.
  Opening a tag shows everything that carries it.
- **Mentions create backlinks.** When a page mentions or embeds an issue, the issue shows the
  pages that refer to it, and the same in the other direction.
- **Shared block.** One block can appear in several pages and stays in sync everywhere, like a
  Loop component. Editing it in one page changes it in all of them.

## Notifications

In the app only for the MVP. Email is the first addition after the MVP, so notifications are
built as one stored record per event, with delivery kept separate, and adding email does not
change how notifications are created.

## Non-goals

- Chat.
- Video calls.
- A Git forge (hosting repositories, merge requests, CI).
- Native mobile apps.

## Confirmed limits for the MVP

- Online only. No offline editing.
- Two roles in a workspace: admin and member. No per-page access control.
- One fixed set of issue states, the same for every project.

## Open questions

- What makes Lipa better than using Loop or Notion next to GitLab issues?
- Can a page belong to more than one project, or is tagging enough for that?
