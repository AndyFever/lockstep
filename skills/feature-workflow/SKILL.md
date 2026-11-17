---
name: feature-workflow
description: Use when starting work on a ticket, feature, user story, or bug fix that will change production code. Runs the full test-first workflow in order - plan the work, plan acceptance tests, build from acceptance tests with isolated-unit TDD inside, review coverage - with engineer checkpoints between phases. Start here instead of jumping straight into code or TDD.
---

# Feature Workflow

Planning delivery into the beginning of the development is key for effective delivery. This
set of skills enables the engineer to use agents to plan and execute the feature workflow in collaboration with each
other with the agreed goals in mind.

This skill allows the engineer to run a combination of workflows that fits with their development goals 
and the risk associated with the feature.

## Phases

| # | Skill to load | Output (in `docs/work/<ticket-id>/`) | Checkpoint |
|---|---|---|---|
| 1 | `work-planning` | `plan.md` | Engineer agrees the component breakdown |
| 2 | `acceptance-test-planning` | `test-plan.md` | Engineer approves risks and test levels |
| 3 | `acceptance-tdd` (drives `isolated-tdd`) | Code + tests; statuses in `test-plan.md` | Engineer confirms each new failing acceptance test before it is built |
| 4 | `coverage-review` (run by the `coverage-reviewer` subagent) | `coverage-review.md` | Engineer reviews gaps before calling it done |

When installed as a plugin, the skills are namespaced, e.g.
`test-first-workflow:work-planning`. Load each skill when its phase starts,
not before; follow its instructions in full.

## How to run it

1. **Find the ticket.** Get the ticket number and title, description, and acceptance
   criteria. If the engineer gave only a summary, ask for the acceptance criteria
   or agree them in phase 1. Use a short slug if there is no ticket ID.
2. **Check for an understanding of the data.** Analyse the ticket and any type files for the data model. 
   Make sure we have a good understanding of what any mocks or fixtures would look like.
3. **Run phases 1 and 2**, stopping at each checkpoint. Do not write
   production code or tests during planning.
4. **Phase 3: build.** Load `acceptance-tdd` and follow it for each component
   in the agreed order. It is the outer loop: one acceptance test at a time,
   written and failing first, confirmed by the engineer, then built with
   `isolated-tdd` (the inner loop) until it passes.
5. **Phase 4.** Don't review your own work. Ask the `coverage-reviewer`
   subagent to review the ticket, giving it the ticket ID and base branch.
   It works in a fresh context and writes `coverage-review.md`. Show the
   engineer its gaps, fix the agreed ones with the same test-first loop, then
   ask the subagent to review again.
6. **Finish** with a short summary: what was built, the test counts per level,
   the full-suite result, and anything left open.

## Checkpoints

A checkpoint means: show the engineer the output file's key points, ask the
specific questions it raises, and wait. A checkpoint is passed only when the
engineer says so in the conversation. Record the approval (date and any changes)
at the top of the output file.

After each approved checkpoint, suggest starting a fresh session before the
next phase (`/clear` in Claude Code). Everything the next phase needs is in
`docs/work/<ticket-id>/`, so a long conversation only costs tokens. In a new
session, read `docs/work/<ticket-id>/` first and resume from the first phase
whose output is missing or not approved. Tell the engineer where you are
resuming.

If the engineer wants to skip a phase, that is their call. Record it and why in
`plan.md` so the coverage review knows.

## Rules

- No production code before phase 3.
- No production code without a failing acceptance test above it.
- Don't edit a locked acceptance test to make it pass. Ask the engineer.
- Planning outputs are living documents. If phase 3 shows the plan was wrong,
  update `plan.md` / `test-plan.md` and tell the engineer, rather than quietly
  drifting from it.
- Keep the outputs short. They are working notes, not reports.
- Keep the main context small. Send codebase reading to `codebase-scout` and
  record what it finds in `plan.md`, rather than reading whole files here.
