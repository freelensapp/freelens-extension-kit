# Pre-review report

The report the [pre-review pass](../docs/review.md#the-pre-review-pass)
writes next to its screenshots, and hands to the maintainer before the review
of a milestone. The pass writes it: nobody fills it in by hand.

## Rules

- A check is a sentence that names the view and the rule, so that a failure
  can be read without opening the code.
- A failed check keeps its detail: what was expected and what was found.
- A check that did not run stays in the table, with its reason, and a report
  that holds one never says that every check passed.
- "For human judgment" lists what the pass looked at and cannot decide. It is
  written with the checks, not after a run: what a run measured goes under
  "Measured".
- The decisions under a
  [delegation](../docs/process.md#delegation-for-a-milestone) are read from
  the specs, so that no second list can drift.
- The report and the screenshots hold synthetic data only.

## Report

```markdown
# Pre-review pass

- Date: <when the pass ran>
- Extension: <version, or commit>
- Freelens: <version>
- Cluster: <the demo cluster, with the project and its version>
- Walked: <the themes, and the sizes of the window>
- Verdict: <every automated check passed, the number of checks that failed, the
  environment failed, or incomplete>

## Checks

| Check                              | Outcome                  |
| ---------------------------------- | ------------------------ |
| <The view and the rule it follows> | passed                   |
| <The view and the rule it follows> | FAILED: <what was found> |
| <The view and the rule it follows> | not run: <why>           |

## Not opened

- <A state that the pass does not reach, and what proves it instead.>

## Screenshots

- `<theme>/<view>-<state>.png`

## For human judgment

- <What the pass cannot decide: wording, balance, whether a view is the best
  one for its task.>

## Measured

- <What the run measured and the pass does not judge.>

## Decisions under the delegation

- <A spec approved under it, and each decision that it marks, with the link.>
```
