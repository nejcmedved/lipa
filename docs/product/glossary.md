# Glossary

Each word has one meaning, and code uses exactly these words. Add a term here before using it in
code. Entries marked (draft) are proposals still to confirm.

| Term | Meaning |
| --- | --- |
| Workspace (draft) | The top-level space a company or team works in. Holds pages, issues and members. |
| Member (draft) | A user who belongs to a workspace. |
| Project | A group of work inside a workspace. Holds issues and optionally pages, and has one board. |
| Page | A document in a workspace, made of an ordered list of blocks. Edited by several members in real time. |
| Block | One unit of content in a page: a paragraph, heading, list, table, issue embed and so on. |
| Issue | A tracked piece of work. Belongs to one project, separate from pages. Has a type, state, assignee and description. |
| Shared block (draft name) | A block that appears in several pages and stays in sync in all of them. Loop calls this a component. |
| Issue type (draft) | The kind of issue. At least task and bug. |
| Issue state (draft) | Where an issue is in its workflow, for example open, in progress, done. A board column shows one state. |
| Board | A view of one project's issues as cards in columns by state. |
| Issue embed (draft) | A block that shows an issue and its current status inside a page. |
| Mention | A reference to a member or an issue inside page text or a comment. Mentioning a member notifies them. |
| Tag | A workspace-wide label that can be put on pages and issues, across projects. |
| Backlink | The reverse of a mention: the list, shown on an issue or page, of the places that refer to it. |
| Comment | A remark attached to a page or an issue. |
| Notification (draft) | A stored record telling a member that something concerns them, such as a mention or an assignment. Shown in the app; email delivery comes later. |

## Words to avoid

- "Component" for a domain concept. It already means a UI component. The Loop concept is called
  a shared block here.
