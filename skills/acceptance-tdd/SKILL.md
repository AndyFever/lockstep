---
name: acceptance-tdd
description: Use in the build phase to drive work from acceptance tests - write one acceptance test from test-plan.md, prove it can fail, have the engineer confirm it, then build with isolated-tdd until it passes. Also use on its own to pin down a behaviour with an acceptance test, including adding acceptance tests to code that already exists.
---

# Acceptance TDD (outer loop)

This is the outer loop of the build. Each acceptance test states one behaviour
the ticket promises, in the problem's own language. It is written first, fails
first, and is only allowed to pass once the behaviour really exists. The inner
loop (`isolated-tdd`) builds the units that make it pass.

```
pick next AT ─▶ write it ─▶ prove it can fail ─▶ engineer confirms ─▶ lock
     ▲                                                                 │
     │                                                                 ▼
 commit ◀─ refactor ◀─ AT GREEN + full suite ◀─ isolated-tdd (inner loop)
```

## Ground rules

- **One acceptance test at a time.** Never start a second test until the
  engineer has confirmed the first. Don't write the whole test plan up front:
  a wall of tests hides progress and invites big steps.
- **Stop and wait at every STOP.** Show what is asked for, then end your turn
  and wait for the engineer's reply. Don't carry on in the same turn.
- **Never edit a locked acceptance test to make it pass.**
- **Never create or edit `.env` files yourself.**

## Before you start

### a. Is there an agreed plan? (STOP if not)

Read `docs/work/<ticket-id>/test-plan.md` and `plan.md`.

If `test-plan.md` doesn't exist, don't write any tests yet. Get the acceptance
criteria from the ticket or the engineer and list the behaviours you intend to
test: one line each, with the level (integration, contract or e2e) and the
data each needs. Work from the acceptance criteria, **not from existing
code**: tests read off the implementation only confirm what the code already
does. **STOP** and wait for the engineer to agree the list, then save it as a
minimal `test-plan.md`. For a full risk-ranked plan, use
`acceptance-test-planning` instead.

### b. Learn the house style

Use the `House style` section of `plan.md` if it exists. If it doesn't, or
doesn't cover this test level, ask the `codebase-scout` subagent how tests at
this level are written here: the framework, folder layout, file and test
naming, how test data is built (builders, factories, fixtures), and the
helpers and drivers already available. Follow that style and reuse those
helpers. If you need something
new, say so when you show the test.

### c. Check the tests can run

Run one existing test at the planned level. If it can't run locally (missing
env vars, services not up), use the `local-test-runner` skill if it is
available. Otherwise **STOP** and tell the engineer exactly what is missing.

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

### 3. Prove it can fail

Run it. It must fail on its assertion because the behaviour is missing, for
example "expected a token, got 404". A setup error, import error or timeout
is not a failure that counts: fix the test and run it again.

If it passes straight away, either the behaviour already exists or the test
can't fail. If the code already exists, see
[When the code already exists](#when-the-code-already-exists). Otherwise find
out which, and report it at step 4.

### 4. Engineer confirms, then lock (STOP)

**Always stop here, whether or not the test failed.** Show the engineer:

- the test
- how it was proven to fail, and the failure message
- any new helpers, builders or drivers you added

Ask: *does this test say what the ticket means?* End your turn and wait.
Change the test until they agree.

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

## When the code already exists

Sometimes tests are added after the implementation. The rules still apply,
but a test that passes at once proves nothing, so prove it can fail another
way, in this order of preference:

1. **Against the code before the change.** Run the test on the base branch
   (or with the change stashed). It should fail there and pass on this
   branch.
2. **By breaking the behaviour.** Temporarily remove or invert the line that
   delivers it, confirm the test fails, then restore the code exactly and
   check `git diff` shows nothing left over.

Say which method you used at step 4. A test that still passes with the
behaviour gone can't catch a bug: fix it or remove it. Skip step 5 when
there is nothing left to build.

## When it gets hard

| Symptom | Likely cause | Try |
|---|---|---|
| Can't write the test without knowing the implementation | Test is at the wrong level, or the behaviour isn't clear | Move it up a level, or agree the behaviour with the engineer |
| Test needs huge setup | Missing builders or domain helpers | Add a helper; keep the test case short |
| Test breaks when the API shape changes | Test case talks to the driver directly | Move the detail into the driver layer |
| Inner loop is green but the AT is still red | A contract mock doesn't match the real collaborator | Compare the mock with the real response; fix the contract in `plan.md` |
| Tempted to change the AT to pass | The code or the test is wrong | Stop and ask the engineer |
| Tests can't run locally | Missing env vars or services | Use `local-test-runner` if available; otherwise stop and tell the engineer |

## Done

- Every acceptance test in scope is `green`, and none was changed after it was
  locked without the engineer's agreement.
- The full suite passes.
- `test-plan.md` statuses are up to date.
