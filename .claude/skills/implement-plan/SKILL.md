---
name: implement-plan
description: Implement an approved plan from docs/plans/active/ step by step. Use when the user asks to build, implement or continue a planned feature.
---

# Implement a plan

Input: the plan name. If none is given and exactly one plan is in `docs/plans/active/`, use it;
otherwise ask which one.

1. Read the plan. If its status is `draft`, stop and ask the user to approve it first.
2. Set the status to `in progress`.
3. For each unchecked step, in order:
   - Implement only that step, following the code rules in `CLAUDE.md`.
   - Write or update the test named in the step and run the tests.
   - Tick the checkbox in the plan.
   - Tell the user in a few sentences what changed and where, explaining any technique or library
     that is new to the codebase.
4. If a step turns out to be wrong or the design needs to change, stop, explain, and update the
   plan with the user before continuing. Do not drift from the plan silently.
5. When all steps are ticked, run the plan's verification section in full, including the manual
   checks in the running app where possible. Report what was verified and what was not.
6. Record anything a future reader needs under "Notes", set the status to `done`, move the file
   to `docs/plans/done/`, and update `docs/plans/roadmap.md` and `docs/architecture/overview.md`
   if they are affected.
7. Do not commit unless the user asks.
