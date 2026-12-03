# Testing

Every feature ships with its tests, at every layer that applies. A feature
without its non-regression tests is not done ([Process](process.md)).

The harness itself is upstream: the unit test setup and the integration tests
in Freelens are those of the template, described in its `AGENTS.md`. This
document says what an extension adds to them and how it uses them. The SDK,
here and elsewhere, is `@freelensapp/extensions`, the package an extension
takes the API of Freelens from.

## Layers

| Layer                   | Runs on                                                                        | Proves                                                                                                                            |
| ----------------------- | ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------- |
| Unit                    | Vitest, with the stub of the SDK the template provides                         | Models built from realistic objects, status and health as pure functions, parsers, composed commands, components with logic       |
| Integration in Freelens | The harness of the template: Freelens, the extension installed, a kind cluster | That the extension installs and activates with no error in either process, and every view against the objects of the test cluster |
| With the real project   | A kind cluster that runs the project at the reviewed release                   | What only a controller can answer: that what the extension writes is accepted and acted on, and what real objects look like       |
| Pre-review pass         | The same machinery on the demo cluster, before a milestone review              | Every view in a dark and in a light theme against the rules a machine can check, with a report ([Review](review.md))              |
| Manual                  | The maintainer, in a real Freelens                                             | What cannot be automated, and judgment ([Process](process.md#manual-testing-escalation))                                          |

## The test environment has two tiers

**Definitions only.** A kind cluster with the definitions of the project at
the reviewed release and nothing that reconciles them. Each session places
objects of its own, with the status written by hand, which no controller
reads. The integration tests and the suites of the views run here, except the
few that need what only the real project produces. They test the views, not
the project, so they cannot depend on what a controller would do, and a run
waits for none.

**The real project.** A kind cluster with the project installed at the
reviewed release, from its official artifacts at pinned versions. It serves
what needs a controller to answer, the demo cluster of a review, and the few
jobs of CI that need it.

The first tier makes the many tests of the views fast and deterministic, and
it can show any state, also the failures the project does not produce on
demand. The second keeps them honest. Three rules tie them together:

- A static object carries only what the controller would write in that state
  ([Reconnaissance](reconnaissance.md)), and each one is there to cover a
  state its views tell apart.
- A write is tested on the first tier by reading back from the cluster the
  request the extension sent. What the controller then does with it is
  proven on the second.
- A schema is never weakened to let a synthetic case pass. Values the schema
  rejects, such as an unknown phase or an impossible time, are tested at the
  unit layer.

The objects of the first tier are best captured from the second: the real
project brings its clusters into each state, and a script reads the objects
back and writes them as files. Two things make a capture worth trusting:

- **It waits until the state has settled.** A state is captured when every
  controller that reports on it has reported, a health check that counts the
  new machines included, and not when the main conditions first turn.
- **It cleans what the capture machine leaves.** Besides what the API server
  adds, a controller can copy facts of the machine it runs on into a status,
  such as the capacity of the host. The cleaning replaces them with fixed
  values, and a test scans every captured set for them.

## What runs when

| Suite                               | On a pull request                                                                                                       | On `main` | Every night |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | --------- | ----------- |
| Type check, lint, unit tests        | Always                                                                                                                  | Always    |             |
| Integration tests: the installation | Always                                                                                                                  | Always    |             |
| Views                               | The suites that the changed files reach                                                                                 | All       | All         |
| With the real project               | Only when it changes what they run: the scripts of the environment, the main process, the shared modules, the toolchain | All       | All         |

The pre-review pass is run in full, with its report and its screenshots,
before the review of a milestone. In CI it is one more suite of the views,
taken by the same rule.

A session in Freelens written on a machine that cannot run it runs in CI at
once, on its branch, before the diff is reviewed: its first run finds what no
reading of it does. When no machine at hand runs the application, the
screenshots of a view in each theme ([Design](design.md#theme)) can come from
CI too: a run dispatched on a branch made for them, with one job for each
theme, which is set in the profile before the application starts. The
screenshots are uploaded as artifacts of the run, and the branch is deleted
once they are read. Each screenshot is looked at before it is posted: a defect
that only a screenshot shows gets a check of a session that fails on it, and
then its fix.

## Commands

The harness of the template has `pnpm test:unit` and `pnpm test:integration`.
An extension adds the environment, under the same names in every extension:

| Command                           | What it does                                                                          |
| --------------------------------- | ------------------------------------------------------------------------------------- |
| `pnpm e2e:cluster:up`             | Creates the test cluster with the real project and verifies it. Run again, it resumes |
| `pnpm e2e:cluster:up:definitions` | Creates the test cluster with the definitions alone                                   |
| `pnpm e2e:cluster:down`           | Deletes the cluster the scripts created, and nothing else                             |
| `pnpm demo:up`, `pnpm demo:down`  | The environment with its objects left in place, to look at in Freelens                |
| `pnpm pre-review`                 | The pass before the review of a milestone                                             |

The versions of the project, of kind and of Kubernetes are pinned in one
file of the scripts of the environment, and Renovate follows the pins. The
spec of the test environment chooses them. The scripts own what they create
and touch nothing else: the rules are in [Safety](safety.md).

## Checks worth trusting

- **A check must be seen failing.** A new test, guard or script is run once
  against the broken case before it is trusted, and the line that was broken
  on purpose is printed: a mutation that did not apply proves nothing. The
  checks at the end of a session report every failure at once, so that a
  broken case, such as a write planted on purpose, shows every check it fails,
  not only the first. A planted run is written down as seen failing only once
  it has run and failed where it should; until then the notes say that it is
  still to be seen.
- **A mutation counts only over a baseline that passes.** The case is run
  unmutated first, and a mutation is counted as killed only when that run
  passes: a case that fails by itself "kills" every mutation, and proves
  nothing about any of them.
- **A planted job is judged by its checker.** A job that runs a session with
  a defect planted is green only when the session failed where it had to and
  nowhere else, and a checker that reads the result of the session says so.
  The verdict of the job is the exit status of that checker. A step that
  pipes the checker through `tee` takes the status of `tee`, and the job
  stays green whatever the checker says, unless the step sets `pipefail`:
  with `set -o pipefail`, or with `shell: bash`, which runs with it. The
  checker reads the text of a failure with its color codes removed, as they
  can sit inside the words it looks for. Before its green runs are believed,
  the job is seen red once, in a run where its checker says no.
- **A session of two extensions together is written from a probe.** Before a
  session runs a view next to another extension, both run together in the
  application: what the other one shows on its pages, and what the host does
  when one of them is disabled with its page open, come from that probe and
  go into the spec. Neither source says it.
- **A fixture that injects the hypothesis proves nothing about the cause.**
  Reproduce a defect from what really produces it.
- **An action is verified on the cluster.** Read the cluster before and after
  it. An interface that shows no error proves nothing. When a session checks
  that the application wrote nothing, by the versions of the objects before
  and after, it records each write of its own by the version in the answer of
  the server, and checks that this version changed: with `--output`,
  `kubectl label` prints the version the object had before the write, and
  `kubectl patch --type merge` the one the server answered with.
- **The interface follows the cluster with a delay.** Wait for the expected
  content, not for a fixed time, before deciding that a view is empty or
  wrong. It follows an input with a delay too: a hover or a click waits until
  the host has applied the input that changed the list. The search of the host
  filters after a short delay, and until it has, a row can move under the
  pointer.
- **A reader reads after the view has drawn.** A reader of the page that
  counts what it read, and fails when it read nothing, waits for the view to
  draw what it counts, and not only for the parts that the session already
  waits for: a list can draw its rows after its page, and a reader that came
  first read none of them on one run and all of them on the next. A reader
  whose rule applies only where the view draws something may meet an empty
  first read: it reads again until it finds something, within a bound, before
  it takes the read as empty.
- **The same pattern lives in sibling paths.** When a defect is fixed, search
  the code for the same pattern before closing the fix.
- **What was tested is what is in the commit.** Check the commit, not the
  working tree.
- **A test that was not run is unverified, not passed.** A fallback is partial
  evidence. A working tier is not discarded because another prerequisite
  failed, and it is never replaced by a write to a real cluster.
- **An expected error is left out narrowly.** A session that has to accept
  an error it cannot avoid, such as one the host logs for a view of its own,
  leaves out that one message, decided when it arrives from the frame and
  the page that logged it, and never a pattern for the whole session.

## Domain correctness

The users of an extension know the project well. So the suite compares what
the extension shows with what the project's own tool reports on the same
cluster: the same state, the same numbers, the same units. These comparisons
are test cases, not manual steps.

## Non-regression policy

- Each spec lists its regression tests by name: the file and the case.
- A red layer blocks the merge.
- When a defect is found, by CI, by a manual test or by a user, the fix adds
  a test that fails without it. No silent fixes.
- A test weakened to tolerate a difference nobody explained, of a platform, a
  timing or a runner, keeps that tolerance only until the difference is
  explained. Then the tolerance goes, or the weakened assert silently becomes
  the contract.
- Nothing is verified only once. Every check that can be codified, from the
  pre-review pass or from an exploratory session, graduates into the suite.
