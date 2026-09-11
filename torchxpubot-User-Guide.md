# torchxpubot User Guide

`@torchxpubot` is the GitHub comment bot for torch-xpu-ops, driven by
[`.github/workflows/bot.yml`](https://github.com/intel/torch-xpu-ops/blob/main/.github/workflows/bot.yml).
Trigger it by posting a comment on an issue or a PR.

## Ground rules

- The command must be at the **start** of the comment: `@torchxpubot <command> [args]`. One command per comment.
- The bot adds a 👍 reaction to your comment to acknowledge it.
- Permissions: `OWNER` / `MEMBER` / `COLLABORATOR` by default;
  `merge -f` and `fix` are `OWNER` / `MEMBER` only; `help` is open to anyone.
- Context: `fix` / `triage` only work on **open issues**; every other command is **PR-only**; `help` works on both.
- The old `/merge` is deprecated — use `@torchxpubot merge`.
- Cost of the AI commands (review / ut-check / fix / triage) is logged to issue #4251.

## Commands

### On pull requests

| Command | What it does | Permission |
|---|---|---|
| `@torchxpubot merge` | Merge the PR: needs ≥2 approvals, green CI, no conflicts | Collaborator+ |
| `@torchxpubot merge -f` | Force merge, skips the CI check (still needs 2 approvals) | Owner/Member |
| `@torchxpubot revert -m "reason"` | Open a revert PR; the reason is required | Collaborator+ |
| `@torchxpubot rebase` | Rebase the PR branch onto latest `main` and force push | Collaborator+ |
| `@torchxpubot lint` | Run `lintrunner -a` (RUFF/PYFMT/NEWLINE) and push the fixes to the PR branch | Collaborator+ |
| `@torchxpubot rerun` | Cancel the in-flight run and re-trigger full CI | Collaborator+ |
| `@torchxpubot rerun failed` | Re-run only the failed jobs | Collaborator+ |
| `@torchxpubot rerun -b <branch_or_commit>` | Trigger CI against a specific pytorch ref | Collaborator+ |
| `@torchxpubot review` (alias `pr-review`) | AI code review, posted back as a comment | Collaborator+ |
| `@torchxpubot ut-check` (alias `check-ut`, `ut`) | Analyze UT results: new failures, relevance, coverage | Collaborator+ |
| `@torchxpubot cherry-pick --onto release/x.xx -c <class> [--fixes #N]` | Cherry-pick this merged PR onto a release branch | Collaborator+ |
| `@torchxpubot help` | Print the help message | Anyone |

For `cherry-pick`, `-c` accepts `regression` / `critical` / `fixnewfeature` / `docs` / `release`,
and `--onto` must be a branch named `release/x.xx`.

### On issues

| Command | What it does | Permission |
|---|---|---|
| `@torchxpubot fix` | Reproduce the issue on an XPU runner, attempt a fix, export a patch artifact | Owner/Member |
| `@torchxpubot triage` | Shallow text-only triage: classify, detect reproducer, apply agent labels | Collaborator+ |
| `@torchxpubot help` | Print the help message | Anyone |

## Notes

- **Fork PRs**: `rebase` and `lint` require "Allow edits from maintainers" on the PR, otherwise the job fails fast.
- **`fix` never pushes**: the fix is committed to a local `agent/fix-issue-<N>` branch and exported as a
  **patch artifact** on the workflow run. You download it, review it, and open the PR yourself.
  A patch under `unverified/` means the fix never passed verification — treat it with extra care.
- **`fix` is observable**: a run leaves exactly one comment, updated in place at every stage
  (triage → root cause → diff → verification). It also writes status markers into the issue body and
  applies stage labels. A run is capped at 300 minutes.
- A malformed command gets an "invalid command" reply; insufficient permission gets a "permission denied" reply.

## Hard rule: before you run `@torchxpubot fix`

A `fix` run occupies a shared XPU runner for up to 300 minutes and costs real money.
Do not fire it speculatively. All of the following must hold:

1. **The issue has a concrete reproducer** — an exact command plus expected vs. actual output.
   If it does not, run `@torchxpubot triage` first (cheap, text-only) and fix the issue body.
2. **The failure is reachable on the runner** — `xpu-agent` machines are BMG/PVC. A bug that needs
   other hardware, a specific driver stack, or a customer workload is not `fix` material.
3. **It is one bug, not an epic** — a single failing test or a single defect. File a feature request
   or a vague "X is slow" report elsewhere; `fix` will just burn the runner.
4. **No run is already in flight on that issue** — runs are serialized per issue and queue up rather
   than cancel. Check the existing session comment before commenting again.
5. **You own the follow-up** — whoever triggers the run reviews the result and posts a verdict with
   the review template. A run that nobody reviews is wasted budget.

`fix` only works on an **open issue** and only for `OWNER` / `MEMBER`; anything else is rejected
outright.

## Hard rule: understand before you create a PR

> **You may only open a PR from the artifact patch after you have reviewed the patch yourself
> and understood the root cause.**

The bot's patch is a candidate fix, not something to forward as-is. Before opening a PR:

1. Read the **Root-cause Analysis** in the session comment and be able to explain *why it broke*
   in your own words. If you cannot, do not open the PR.
2. Read the patch line by line. Confirm it fixes the root cause instead of loosening an assertion,
   adding a skip/xfail, or bumping a tolerance.
3. Read the **Verify** section and re-run the key claims in your own environment: it must pass with
   the patch and fail without it (or with the bug reintroduced). A test that cannot tell the two
   apart is worthless.
4. Write the root cause and test plan in the PR description **in your own words**, and disclose that
   the fix was produced with an AI agent.
5. A patch under `unverified/` did **not** pass verification — do not open a PR from it by default.

If it goes wrong, it is on the person who opened the PR, not on the bot.

## How to post a review verdict

When the `fix` job ends, the workflow appends an `<!-- agent:review -->` template to the session
comment (constant text appended by the workflow, not written by the model):

````
## Review

Copy into a new comment, keep one line, say why.

```
**strong-accepted** <!-- review: strong-accepted -->
**weak-accepted** <!-- review: weak-accepted -->
**weak-rejected** <!-- review: weak-rejected -->
**strong-rejected** <!-- review: strong-rejected -->

notes:
```
````

**Copy the block into a new comment, keep exactly one verdict line (including that line's HTML
comment), and say why after `notes:`.** The bold text is for humans, the HTML comment is what gets
scraped for the dashboard — keep both.

What the four verdicts mean:

| Verdict | Meaning |
|---|---|
| `strong-accepted` | Patch is usable as-is, root cause is correct, take it straight to a PR |
| `weak-accepted` | Right direction, but needs small human edits (drop dead code, add a test, reword) before a PR |
| `weak-rejected` | The patch is not usable, but the analysis / reproduction is worth keeping |
| `strong-rejected` | Wrong root cause, or it papers over the failure with a skip or a loosened assertion — do not use |

Notes must say **why** that verdict: for accepted, what you verified in your own environment and the
follow-up PR link; for rejected, what exactly is wrong. "LGTM" is not a review.

Example comment:

```markdown
<!-- review: weak-accepted -->
**weak-accepted**

notes: root cause is right (BMG num_sm=20 means the reductions are never split), and the diff
asserts the invariant rather than loosening the check. But the new assertion leans on
`LARGE_NUMELS` and needs a comment naming where that threshold comes from. Re-ran on local BMG:
2 passed with the patch, 2 failed with the regression put back — matches the bot's matrix.
Opening a PR after that edit.
```

## Worked example: `@torchxpubot fix` on issue #5079

Issue [#5079](https://github.com/intel/torch-xpu-ops/issues/5079)
*"[BMG] `test_combo_kernel_split_large_reductions` fails on BMG (pass on PVC) in torch-2.14"*

1. Comment on the issue:

   ```
   @torchxpubot fix
   ```

2. The bot reacts 👍, posts `Starting automated fix on this issue.`, then works through the stages on
   a BMG `xpu-agent` machine, updating that same comment in place:

   - **Triage** — single-bug / scope: pytorch / agent-fixable (explicit reproducer, and this runner
     is the BMG hardware the issue names).
   - **Reproduce** — both node ids fail with
     `AssertionError: Scalars are not equal! Expected 5 but got 4`, still failing under
     `TORCHINDUCTOR_FORCE_DISABLE_CACHES=1`, so it is not stale-cache pollution. Verdict **REPRODUCED**.
   - **Root cause** — the test asserts an absolute total kernel count (`generated_kernel_count == 5`),
     and that 5 encodes the split-reduction behaviour of a high-SM GPU. On BMG
     `multi_processor_count` is 20, so `reduction_split_factor` declines to split
     (`numel_hint >= 2 * num_sm`) and the total is 4; patching `multi_processor_count` to 64
     (PVC-sim) brings it back to 5. Worse, 4 is *also* BMG's correct value, so the old assertion
     could not distinguish correct codegen from the regression it was written to catch.
   - **Fix** — assert the invariant the test's own comment states — each very large reduction gets
     its own kernel — reusing the partitioner's `xnumel * rnumel > LARGE_NUMELS` gate.
     One file, `test/inductor/test_combo_kernels.py`, +15/-4.
   - **Verify** — verdict **PASSED**, with the full matrix:

     | Configuration | Result |
     |---|---|
     | Fixed test (BMG) | 2 passed (was 2 failed) |
     | Regression reintroduced (BMG) | 2 failed |
     | PVC-sim, correct codegen | 2 passed |
     | PVC-sim, regression | 2 failed |

     i.e. the new assertion is device-independent *and* keeps its regression power.

3. **Human review** (not skippable). The reviewer reads the root cause, goes through the diff line by
   line, confirms it is not a loosened assertion, and posts the verdict using the template above:

   > `<!-- review: strong-accepted -->`
   > **strong-accepted**
   >
   > notes: taken as-is and landed upstream as
   > [pytorch#195564](https://github.com/pytorch/pytorch/pull/195564) (merged 2026-09-02).
   > Only edit on top of the bot's patch was dropping the now-unused
   > `torch._inductor.metrics.reset()`.

4. Download `fix-issue-5079-patch` from the
   [workflow run](https://github.com/intel/torch-xpu-ops/actions/runs/33482528538), apply it locally
   with `git am`, re-run the tests, then open the PR. In this case the patch landed upstream as
   pytorch#195564 essentially unchanged, minus one now-redundant
   `torch._inductor.metrics.reset()`.

The same run also uploads `fix-issue-5079-transcript` (the full agent transcript) and
`fix-issue-5079-result` (metadata including `verdict: PASSED/FAILED`), both useful when reviewing.
