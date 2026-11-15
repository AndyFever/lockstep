---
name: acceptance-tdd
description: Use in the build phase to drive work from acceptance tests - write one acceptance test from test-plan.md, watch it fail for the right reason, have the engineer confirm it, then build with isolated-tdd until it passes. Also use on its own to pin down an observable behaviour with an acceptance test before implementing it.
---

# Acceptance TDD (outer loop)

This is the outer loop of the build. Each acceptance test states one behaviour
the ticket promises, in the problem's own language. It is written first, fails
first, and is only allowed to pass once the behaviour really exists. The inner
loop (`isolated-tdd`) builds the units that make it pass.

```
pick next AT ─▶ write it ─▶ RED (right reason) ─▶ engineer confirms ─▶ lock
     ▲                                                                  │
     │                                                                  ▼
 commit ◀─ refactor ◀─ AT GREEN + full suite ◀─ isolated-tdd (inner loop)
```

One acceptance test at a time. Don't write the whole test plan up front: a wall
of red tests hides progress and invites big steps.

## Inputs

- `docs/work/<ticket-id>/test-plan.md`: the acceptance tests, their level,
  data and status. If it doesn't exist, agree the behaviour, level and data
  with the engineer first and note them in the output file.
- `docs/work/<ticket-id>/plan.md`: components, build order and contracts.

## The loop

### 1. Pick the next acceptance test

Take the first test in `test-plan.md` with status `planned` that the current
component makes reachable (see the build order in `plan.md`). If none is
reachable yet, say so and move to the next component.

### 2. Write it

- **Name it as the behaviour**, in domain language:
  `saves card and returns token for valid card`, not `test_post_cards_201`.
- **Use the project's normal test framework** (`describe`/`it`, test
  functions, etc.). This is behaviour-driven without Cucumber: the domain
  language lives in test names and helpers, not in a separate feature file.
- **Keep three layers apart**, so a change of API or UI doesn't mean rewriting
  the test:
  1. *Test case:* Given / When / Then in domain terms, a few lines long.
  2. *Domain helpers:* reusable actions and checks (`aCustomer()`,
     `saveCard(...)`, `expectTokenReturned(...)`).
  3. *Driver:* the only layer that knows about HTTP, the DB, the queue or
     the UI.
  Reuse existing helpers and drivers; add to them only what this test needs.
- **Run it at the planned level** (integration, contract or e2e) with the real
  components the plan says are real. Third parties are stubbed at the network
  edge, not mocked in code.
- **The test sets up its own data** with builders or the API, using the data
  described in `test-plan.md`, and cleans it up.

### 3. Watch it fail for the right reason

Run it. It must fail on its assertion because the behaviour is missing, for
example "expected a token, got 404". A setup error, import error or timeout
is not a red: fix the test and run it again.

If it passes straight away, stop. Either the behaviour already exists or the
test can't fail. Find out which and tell the engineer before going on.

### 4. Engineer confirms, then lock

Show the engineer the test and the failure message, and ask: *does this test
say what the ticket means?* Change it until they agree.

Once agreed, set its status in `test-plan.md` to `locked` and give the test
file path. **From here on, do not edit a locked acceptance test to make it
pass.** If it turns out to be wrong, stop and ask the engineer; any change
needs their agreement and goes back through step 3.

### 5. Build it with the inner loop

Load `isolated-tdd` and build the units this test needs, one behaviour at a
time, until this acceptance test passes. Tell `isolated-tdd` which test is the
target.

Re-run the acceptance test now and then to see how far it has got. A new
failure message is progress; the same one means the inner loop is building the
wrong thing.

### 6. Green

- The acceptance test passes **without having been changed** since it was
  locked.
- The project's full test suite passes.
- Set the status in `test-plan.md` to `green`.

### 7. Refactor and commit

Tidy the domain helpers and drivers as well as the production code, re-running
the tests after each change. Then commit: one acceptance test and the code
that made it pass. Go back to step 1.

When every acceptance test for a component is `green`, tick the component off
in `plan.md`.

## When it gets hard

| Symptom | Likely cause | Try |
|---|---|---|
| Can't write the test without knowing the implementation | Test is at the wrong level, or the behaviour isn't clear | Move it up a level, or agree the behaviour with the engineer |
| Test needs huge setup | Missing builders or domain helpers | Add a helper; keep the test case short |
| Test breaks when the API shape changes | Test case talks to the driver directly | Move the detail into the driver layer |
| Inner loop is green but the AT is still red | A contract mock doesn't match the real collaborator | Compare the mock with the real response; fix the contract in `plan.md` |
| Tempted to change the AT to pass | The code or the test is wrong | Stop and ask the engineer |

## Done

- Every acceptance test in scope is `green`, and none was changed after it was
  locked without the engineer's agreement.
- The full suite passes.
- `test-plan.md` statuses are up to date.
