# test-first-workflow

A set of Claude Code skills for delivering a ticket with quality outcomes. Testing is never
an isolated step: it starts in planning and finishes with a coverage check
against the ticket.  Any work delivered will be built to make it more efficient to refactor or extend.

```
 ┌──────────────┐   ┌──────────────────────┐   ┌──────────────┐   ┌────────────────────┐
 │ 1. Plan the  │──▶│ 2. Plan acceptance   │──▶│ 3. Build with│──▶│ 4. Review          │
 │    work      │   │    tests (risk-based)│   │    TDD and AT│   │    Coverage        │
 └──────┬───────┘   └──────────┬───────────┘   └──────────────┘   └────────────────────┘
        │ engineer agrees      │ engineer approves                                
        ▼ breakdown            ▼ test plan                                        
                                                            
```

## Skills

| Skill | What it does | Output |
|---|---|---|
| `feature-workflow` | Runs the phases in order, with engineer checkpoints between them. Start here. | — |
| `work-planning` | Checks the scope of the ticket including ACs and data requirements. Analyses any existing implementation and forms a build plan | `plan.md` |
| `acceptance-test-planning` | Decides whether acceptance tests are needed, ranks risk, and places each test at the lowest level that can prove it (integration or e2e). | `test-plan.md` |
| `acceptance-tdd` | The build's outer loop: writes one acceptance test at a time, watches it fail, gets it confirmed and locked, then drives `isolated-tdd` until it passes. | Acceptance tests + statuses in `test-plan.md` |
| `isolated-tdd` | The build's inner loop: red-green-refactor on small, isolated units. Collaborators are mocked behind explicit contracts, with deliberate test data. | Code + tests |
| `coverage-review` | Maps every acceptance criterion and mocked contract to a real test. Excludes non-functional testing. | `coverage-review.md` |

Each phase writes its output to `docs/work/<ticket-id>/` in the project, so the
next phase (and you) can read it. Every skill also works on its own, e.g. run
`coverage-review` on an existing branch.

## Subagents

Two subagents keep the main session small and the review honest:

| Agent | What it does | Used by |
|---|---|---|
| `codebase-scout` | Read-only. Surveys the code and existing tests a ticket touches and returns a short summary: relevant code, data shapes, house test style, reusable helpers. | `work-planning`, `acceptance-tdd`, `isolated-tdd` |
| `coverage-reviewer` | Runs `coverage-review` in a fresh context that never saw the build, so the code isn't marked by the agent that wrote it. | `feature-workflow` phase 4 |

Each phase also saves its output to `docs/work/<ticket-id>/`, so you can start
a fresh session (`/clear`) between phases without losing anything.

## Testing approach

Unit tests follow the **mockist (London-school)** style: a unit is a small part
of the application, tested in isolation. Collaborators are mocked, and every
mock stands for an explicit contract (inputs, outputs, errors, data shape).

Mockist testing has two known weaknesses, and the workflow covers both:

1. **Mocks can drift from the real component.** Every mocked contract must be
   confirmed by an integration or contract test. `coverage-review` checks this.
2. **Tests can lock in the implementation.** `isolated-tdd` mocks roles, not
   values; wraps third-party code in adapters; and asserts on outcomes, checking
   interactions only when the interaction *is* the behaviour.

## Install

From a private GitHub repo (needs git access to the repo):

```
/plugin marketplace add <your-github-user>/test-first-workflow
/plugin install test-first-workflow@test-first-workflow
```

Or for local development, from a clone:

```
/plugin marketplace add /path/to/test-first-workflow
/plugin install test-first-workflow@test-first-workflow
```

## Usage

Ask Claude to start work on a ticket, for example:

> Start the feature workflow for PAY-142: customers can save a card for later.

Or run a single phase: "Review test coverage for this branch against PAY-142".

## Licence

MIT. See [LICENSE](LICENSE).
