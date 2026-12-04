---
name: plan-feature
description: Turn a feature idea into a written plan in docs/plans/active/. Use when the user wants to plan, design or scope a feature before it is built.
---

# Plan a feature

Input: a feature idea, given as the argument or in the conversation.

1. Read `docs/product/glossary.md`, `docs/product/mvp.md`, `docs/architecture/overview.md` and the
   accepted ADRs in `docs/architecture/adr/`. Read the code the feature will touch.
2. If the idea is unclear in a way that changes the design, ask the user before writing. Ask only
   what cannot be answered from the docs or the code.
3. Copy `docs/plans/_template.md` to `docs/plans/active/<short-kebab-name>.md` and fill it in.
   - Use glossary terms. If the feature needs a new term, propose it in the plan's open questions.
   - If it needs a decision that is hard to reverse, say so and propose an ADR. Do not decide it
     silently inside the plan.
   - Steps are small, ordered, and each leaves the app working. Each step names the files it
     touches and the test that proves it.
   - Choose the simplest design that meets the goal. List anything left out under "Out".
4. Do not write feature code. Finish by summarising the plan and its open questions for the user,
   and leave the status as `draft` until the user approves it.
