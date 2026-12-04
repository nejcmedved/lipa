---
name: adr
description: Record an architecture decision as a numbered ADR in docs/architecture/adr/. Use when a decision is hard to reverse, such as a framework, a significant dependency, a data model or a protocol.
---

# Record an architecture decision

Input: the decision to make or record.

1. Read `docs/architecture/overview.md` and the existing ADRs, so the new one is consistent with
   them and uses the next free number.
2. If the decision is not made yet, lay out two to four realistic options for the user. For each,
   say what it makes easy and what it makes hard for this project in particular: one developer who
   must understand the code, self-hosted and SaaS, Python backend. Give a recommendation. Wait for
   the user's choice.
3. Copy `_template.md` to `NNNN-short-kebab-title.md` and fill it in. Write it so that someone who
   was not in the conversation understands why the choice was made. Status is `accepted` only
   after the user has agreed.
4. If it replaces an earlier ADR, set that one's status to `superseded by NNNN`. Never rewrite the
   content of an accepted ADR.
5. Update `docs/architecture/overview.md`: move the item out of "Open decisions" and describe the
   decision in the system picture with a link to the ADR.
