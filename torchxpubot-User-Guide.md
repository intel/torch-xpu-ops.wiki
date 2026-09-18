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
- Cost of the AI commands (review / ut-check / fix / triage) is logged to
  [issue #4251](https://github.com/intel/torch-xpu-ops/issues/4251).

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

`fix` handles two shapes of issue: a **single bug** (one failing test, one patch — see the
[UT issue example](#worked-example-a-torch-xpu-ops-ut-issue-end-to-end-5079)) and a **batch / tracking issue**
(a parent listing several sub-items, fanned out one branch per sub-item — see the
[CI DISABLED example](#worked-example-a-ci-disabled-issue-end-to-end-5272)).

## Notes

- **Fork PRs**: `rebase` and `lint` require "Allow edits from maintainers" on the PR, otherwise the job fails fast.
- **`fix` never pushes**: the fix is committed to a local `agent/fix-issue-<N>` branch and exported as a
  **patch artifact** on the workflow run. You download it, review it, and open the PR yourself.
  A patch under `unverified/` means the fix never passed verification — treat it with extra care.
- **`fix` runs on one hardware + software stack only** — Linux, Arc Pro B60 (BMG), inside the
  pinned `intel/omix` container. See [Runner environment](#runner-environment-and-what-it-cannot-reproduce).
- **`fix` is observable**: a run leaves exactly one comment, updated in place at every stage
  (triage → root cause → diff → verification). It also writes status markers into the issue body and
  applies stage labels. A run is capped at 300 minutes.
- A malformed command gets an "invalid command" reply; insufficient permission gets a "permission denied" reply.

# torchxpubot fix Guide

Everything below is about `@torchxpubot fix` only: where it can run, when you may fire it, how to
read a run, how to get the patch, and how to review it.

## Runner environment, and what it cannot reproduce

Every `fix` run lands on the same stack. Read this before you trust a `NOT_REPRODUCED`, and before
you spend a run on an issue that names different hardware or a different driver.

| | |
|---|---|
| Runner pool | `xpu-agent`, self-hosted, Linux |
| GPU | **Arc Pro B60 (BMG)**, one card visible per container (a few PVC hosts exist in the pool) |
| Container | `intel/omix:0.3.0-devel-ubuntu26.04`, privileged, `--device=/dev/dri` |
| GPU software stack | whatever that **OMIX** image bundles — Level Zero / compute-runtime, OpenCL, the SYCL compiler, oneDNN, oneMKL. Pinned by the image tag; the job does not install a driver and cannot switch to another one |
| Reproduce env | latest **nightly** XPU wheel (`torch`/`torchvision`/`torchaudio`) |
| Verify env | the same nightly for a Python-only fix, or a PyTorch + torch-xpu-ops **source build** (1-3 h) for a C++/SYCL fix, `TORCH_XPU_ARCH_LIST=bmg,pvc` |
| Host | large CPU count (512 on the B60 host), and normally idle |

So the runner is one point in the (GPU × driver × oneAPI × OS × wheel) space, while the failure you
are chasing may live somewhere else. Cases that regularly do **not** reproduce here:

| The failure depends on | What you get, and what to do |
|---|---|
| **A different card** — PVC / LNL / ARL / PTL / MTL / DG2 only, or a device property baked into an assertion (`multi_processor_count`, sub-group size, LSC width) | `NOT_REPRODUCED`, or `NEEDS_HUMAN(hardware_specific)`. B60-specific bugs are the sweet spot; anything else needs a human on that machine. The inverse also bites: [#5079](https://github.com/intel/torch-xpu-ops/issues/5079) reproduces **only** on BMG and passes on PVC |
| **A different driver / compute-runtime / oneAPI (DLE) version** — a bug seen on a bare-metal PPA + Deep Learning Essentials install, an LTS driver, an older kernel, or an OMIX tag other than the pinned one | Not reproducible by construction: the image is pinned and the run has no way to downgrade the stack. A `NOT_REPRODUCED` here says nothing about the reporter's machine. Handle these by hand, and record the driver/DLE version in the issue |
| **Windows** | Out of scope; the pool is Linux-only |
| **Host speed or contention** — a wall-clock `timeout=N`, a perf threshold, an OOM tied to memory pressure | `CANNOT_VERIFY`. The B60 host is faster and idler than the XPU CI host, so timeouts pass here. Real case: [`pytorch/pytorch#196899`](https://github.com/pytorch/pytorch/issues/196899) fails 5/5 in CI at exactly 45 s and takes 20 s on the runner; the fix was accepted on a *control* (lower the bound, get the same signature back), not a before/after on the affected machine |
| **More than one GPU** — xccl / distributed / multi-card | One card per container, so most collectives cannot even start |
| **A race or a flake** | One shot per run. Passing once here is not evidence; the verdict may swing between runs |
| **A customer workload, a gated HF model, a big dataset, a specific numpy/triton pin** | Not available in the container; expect `CANNOT_VERIFY` |

Two rules follow:

1. **`NOT_REPRODUCED` means "not reproducible on B60 + this OMIX image + today's nightly"**, not
   "fixed". Before you close anything on it, check the Reproduce block's environment line (it always
   names the wheel version and the card) against the environment in the issue.
2. If the issue's whole point is another driver, another DLE version, another OS, or another card,
   **do not spend a `fix` run on it.** It will burn up to 300 min of a shared runner and end in
   `NOT_REPRODUCED` / `NEEDS_HUMAN`.

## Hard rule: before you run `@torchxpubot fix`

A `fix` run occupies a shared XPU runner for up to 300 minutes and costs real money.
Do not fire it speculatively. All of the following must hold:

1. **The issue has a concrete reproducer** — an exact command plus expected vs. actual output.
   If it does not, run `@torchxpubot triage` first (cheap, text-only) and fix the issue body.
2. **The failure is reachable on the runner** — one Linux + Arc Pro B60 + pinned OMIX image stack,
   see [Runner environment](#runner-environment-and-what-it-cannot-reproduce). A bug that needs other
   hardware, another OS, another driver / DLE version, or a customer workload is not `fix` material.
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
2. Read the patch line by line and confirm it fixes the root cause.
3. Read the **Verify** section and confirm its claims actually cover the fix. The run already
   verified the patch on real hardware — you do not need to re-run it locally.
4. Write the root cause and test plan in the PR description **in your own words**, and disclose that
   the fix was produced with an AI agent.
5. A patch under `unverified/` did **not** pass verification — do not open a PR from it by default.

If it goes wrong, it is on the person who opened the PR, not on the bot.

## How to post a review verdict

When the `fix` job ends, the workflow appends an `<!-- agent:review -->` template to the session
comment (constant text appended by the workflow, not written by the model):

````
## Review

Copy into a new comment, keep ONE verdict, add a note. Two verdicts in
one comment are dropped as ambiguous.

```
**strong-accepted** <!-- review: strong-accepted -->
**weak-accepted** <!-- review: weak-accepted -->
**weak-rejected** <!-- review: weak-rejected -->
**strong-rejected** <!-- review: strong-rejected -->
**issue-drop** <!-- review: issue-drop -->

notes:
```
````

**Copy the block into a new comment, keep exactly one verdict line (including that line's HTML
comment), and say why after `notes:`.** The bold text is for humans, the HTML comment is what gets
scraped for the dashboard — keep both.

What the verdicts mean:

| Verdict | Meaning |
|---|---|
| `strong-accepted` | Patch is usable as-is, root cause is correct, take it straight to a PR |
| `weak-accepted` | Right direction, but needs small human edits (drop dead code, add a test, reword) before a PR |
| `weak-rejected` | The patch is not usable, but the analysis / reproduction is worth keeping |
| `strong-rejected` | Wrong root cause, or it papers over the failure with a skip or a loosened assertion — do not use |
| `issue-drop` | Not about the patch: the issue should never have been filed (accepted XPU/CUDA difference, corner case nobody intends to fix). Leaves the repair rate entirely instead of scoring as a failed repair |

Notes must say **why** that verdict: for accepted, the follow-up PR link and anything you changed on
top of the patch; for rejected, what exactly is wrong. "LGTM" is not a review.

Example comment:

```markdown
<!-- review: weak-accepted -->
**weak-accepted**

notes: root cause is right (BMG num_sm=20 means the reductions are never split), and the diff
asserts the invariant the test was meant to guard. But the new assertion leans on `LARGE_NUMELS`
and needs a comment naming where that threshold comes from. Opening a PR after that edit.
```

### `item=` — which sub-item the verdict is about

A batch run fans out over several **sub-items** (the checklist entries / fan-out table rows of a
tracking issue) and judges them in one session, so a bare verdict does not say which one it means.
Today one queue needs this: the
[CI DISABLED tracking issue](#worked-example-a-ci-disabled-issue-end-to-end-5272), whose sub-items
*are* upstream pytorch issues. There, name the sub-item with `item=`:

- **`item=<number>` is the `pytorch/pytorch` issue number of the sub-item** — the upstream
  `DISABLED test_...` issue. It is exactly the number the trigger comment named and the triage /
  fan-out tables print next to that test. It is **not** the torch-xpu-ops issue number, **not** the
  `1.` / `4.` sequence number in the table, and **not** a PR number. Example: sub-item 4 of the
  2026-09-17 batch is `test_redispatch_scatter_xpu_float8_e4m3fn`, whose upstream issue is
  [`pytorch/pytorch#197334`](https://github.com/pytorch/pytorch/issues/197334) → `item=197334`.
- **Required there.** A verdict with no `item=` on a multi-sub-item run is dropped, and the work
  still shows as unreviewed.
- **Write it in the bold text *and* inside the HTML marker.** The marker is invisible in the rendered
  page, so the bold line is all a human reader sees; the marker is what the dashboard parses.
- **One comment per sub-item.** `COVERED` sub-items count too: if one patch fixed four tests, post
  four comments (same note is fine, one `item=` each), otherwise the other three stay unreviewed.
- **Keep the marker exactly as spelled.** Lost verdicts so far came from a stray space
  (`<!-- review :strong-accepted ... -->`), a missing hyphen (`strong accepted`), and
  `strongly-rejected`. The parser tolerates those three now; do not add a fourth.
- A single-bug issue has no sub-items, so its verdict carries no `item=` at all — the
  [#5079 example](#worked-example-a-torch-xpu-ops-ut-issue-end-to-end-5079) below.

```markdown
**strong-accepted item=197334** <!-- review: strong-accepted item=197334 -->

notes: same `TensorAssign` overload as upstream CUDA (`ScatterGatherKernel.cu:513-554`), fp8
dispatch list matches; source-build verify shows 4 fail → 4 pass with no scatter/gather
regressions. Taken as-is, PR intel/torch-xpu-ops#XXXX.
```

```markdown
**weak-rejected item=197335** <!-- review: weak-rejected item=197335 -->

notes: green only because the test is skipped, the kernel still lacks fp8.
```

## Worked example: a torch-xpu-ops UT issue, end to end (#5079)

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
   - **Verify** — verdict **PASSED**: 2 failed before the patch, 2 passed after.

3. **Human review** (not skippable). The reviewer reads the root cause, goes through the diff line by
   line, confirms it fixes the root cause, and posts the verdict using the template above:

   > `<!-- review: strong-accepted -->`
   > **strong-accepted**
   >
   > notes: taken as-is and landed upstream as
   > [pytorch#195564](https://github.com/pytorch/pytorch/pull/195564) (merged 2026-09-02).
   > Only edit on top of the bot's patch was dropping the now-unused
   > `torch._inductor.metrics.reset()`.

4. Download `fix-issue-5079-patch` from the
   [workflow run](https://github.com/intel/torch-xpu-ops/actions/runs/33482528538), apply it locally
   with `git am`, then open the PR. In this case the patch landed upstream as
   pytorch#195564 essentially unchanged, minus one now-redundant
   `torch._inductor.metrics.reset()`.

The same run also uploads `fix-issue-5079-transcript` (the full agent transcript) and
`fix-issue-5079-result` (metadata including `verdict: PASSED/FAILED`), both useful when reviewing.

## Worked example: a CI DISABLED issue, end to end (#5272)

This is the whole loop for a **CI tracking issue**: where the queue comes from, `@torchxpubot fix`,
what the bot writes, where the patch actually is, how to apply it, and how to review it. The run
walked through below is the real one from 2026-09-17.

### 0. Where the queue comes from

A test that keeps failing on XPU CI gets a `DISABLED test_...` issue in **pytorch/pytorch**. The bot
only watches issues in *this* repo, so an engineer queues one by hand: comment `@torchxpubot fix` on
**[[Tracking] CI DISABLED issues — intel/torch-xpu-ops#5272](https://github.com/intel/torch-xpu-ops/issues/5272)**
naming the upstream issue number(s). Nothing is copied in automatically — the comment you write *is*
the batch.

Two things are special about #5272, and worth knowing before you use it:

- **The bot reads only the triggering comment** (plus the `pytorch/pytorch` issues it names), never
  the issue body and never the other comments. That is what keeps old batches from being
  re-processed every time; it also means everything a run needs must be in the comment you post.
- **`allow_skip=true`** on this queue, because these are CI breaks. The agent fixes what it can and
  may fall back to a skip *with a tracking issue* when the real fix needs a dependency or is
  feature-sized. A skip that pretends to be a fix is exactly what a `strong-rejected` is for.

### 1. Trigger

One comment: the command on the first line, the upstream `DISABLED` issue numbers under it, one per
line. That is the whole format — this is the run walked through below:

```markdown
@torchxpubot fix
`pytorch/pytorch#197334`
`pytorch/pytorch#197335`
`pytorch/pytorch#197336`
`pytorch/pytorch#197337`
```

**Write the numbers in backticks — `` `pytorch/pytorch#197334` `` — never as a URL and never as a
markdown link.** A rendered reference back-links this tracking issue onto the upstream pytorch issue,
so every batch would spam the upstream issues with cross-references from a queue they do not care
about. Backticks keep the number readable and copy-pasteable without the back-link. The bot follows
the same rule in its own session comment.

The bot reacts 👍 and posts `Starting automated fix on this issue.` with a link to the
[workflow run](https://github.com/intel/torch-xpu-ops/actions/runs/35171979678). That one comment is
then edited in place for the rest of the run — a run never leaves a second comment.

### 2. What the run does

Everything lands in the one [session comment](https://github.com/intel/torch-xpu-ops/issues/5272#issuecomment-5707210207),
one collapsed block per stage. Read them in this order — this is also the order in which the run
can lose you: if triage got the sub-items wrong, nothing after it matters.

| Block | What it said in this run | What you check |
|---|---|---|
| **Triage** | `batch-bug (heterogeneous)`, scope `torch-xpu-ops`, sub-items **4-7** = `pytorch/pytorch#197334`-`#197337`, all four the same `test_overrides.py::test_redispatch` parametrization of `scatter` differing only in float8 dtype, so grouped: 4 takes the fix, 5-7 are re-checked against it | that the sub-item list is exactly the tests you asked about, and that the seq → upstream-issue mapping is right — this table is where `item=` comes from |
| **Reproduce** | nightly `2.15.0.dev20260916+xpu`, Arc Pro B60 (BMG); all four **REPRODUCED** with `NotImplementedError: "scatter_fill_base_kernel_func" not implemented for 'Float8_e4m3fn'`, matching the [CI shard-2 log](https://github.com/pytorch/pytorch/actions/runs/35124362966/job/104899780614) at OpInfo sample index 8 | that the observed signature is the CI signature, and the environment line (wheel + card). Note the honest detail here: the node ids collect 0 items on that wheel because the fp8 parametrization landed upstream after the nightly cut, so the reproduction drove the kernel directly and the node ids were used for the source-build verify |
| **Root cause** | `ScatterFillBaseKernel` had no `TensorAssign` overload, so `scatter.value` fell into the generic `func_t` overload whose `AT_DISPATCH_ALL_TYPES_AND_COMPLEX_AND3` has no float8 entries. Surfaced by upstream `bdc64e298bd3` adding `dtypesIfCUDA=all_types_complex_float8_and(...)` to `OpInfo('scatter')`, which XPU inherits | that it explains *why now* as well as *why broken*, and names the upstream precedent you can compare against |
| **Implement** | +51 lines in `src/ATen/native/xpu/sycl/ScatterGatherKernels.cpp`: a `const TensorAssign&` overload dispatching via `AT_DISPATCH_V2(..., AT_EXPAND(AT_FLOAT8_TYPES), ...)`, the same list upstream CUDA uses. Rejected alternative: widening the generic `func_t` dispatch (would drag fp8 into `ReduceAdd`) | the diff, line by line, and whether the rejected alternative was rejected for the right reason |
| **Verify** | source build of pytorch `origin/main@7280527` with `third_party/torch-xpu-ops` on the fix branch, `TORCH_XPU_ARCH_LIST=bmg,pvc`: 4 FAIL → 4 PASS, plus `test_scatter_gather_ops.py -k xpu` 85 passed / 1 skipped and `test_overrides.py -k "xpu and (scatter or gather)"` 143 passed | that the before/after was measured on the affected path, and what the regression net actually covered. Watch for verdicts resting on a *control* instead of a real before/after (see the timeout case in [Runner environment](#runner-environment-and-what-it-cannot-reproduce)) |
| **Batch fan-out** | 4 = `FIXED` on `agent/fix-issue-5272-4-test_redispatch_scatter`; 5, 6, 7 = `COVERED` by the same branch | one row per sub-item, and the branch name you will look for in the artifact |
| **Summary** | branch, base `1a18a33169ec32d1aa4d835833c9192e76cd793b`, changed files, "nothing was pushed" | — |

Other outcomes you may see in the fan-out table instead of `FIXED` / `COVERED`: `ALREADY_FIXED`
(no longer reproduces), `STALE_SKIP` (test passes now, its skip decorator should be removed — a
follow-up, the bot does not remove it), `INVALID_ENTRY` (does not collect), `UNVERIFIED` /
`NEEDS_HUMAN` (with a reason).

### 3. Where the patch is

**Nothing is pushed.** The fix lives on a local branch that dies with the runner, and is published as
a **patch artifact** on the run page: open the
[run](https://github.com/intel/torch-xpu-ops/actions/runs/35171979678) → *Artifacts* at the bottom,
or use `gh`:

```bash
RUN=35171979678
gh run download $RUN --repo intel/torch-xpu-ops -n fix-issue-5272-patch  -D /tmp/fix
gh run download $RUN --repo intel/torch-xpu-ops -n fix-issue-5272-result -D /tmp/meta
```

Three artifacts per run, named after the **tracking issue** number, not the sub-item:

| Artifact | Contents |
|---|---|
| `fix-issue-5272-patch` | one `git format-patch` series per fixed sub-item, in a directory named after its slug: `test_redispatch_scatter/0001-Support-float8-dtypes-in-scatter-scalar-fill-on-XPU.patch`. A series under **`unverified/`** never passed verification |
| `fix-issue-5272-result` | `fix_result-<slug>.json` (`verdict`, `target_repo`, `branch`, `base_sha`, `head_sha`, `changed_files`, `covers`, `verify`) and `batch_summary.json` (every sub-item and its outcome) |
| `fix-issue-5272-transcript` | the full agent transcript — thinking plus every tool call and result. This is where you look when the session comment's claim and the diff do not line up |

`fix_result` is what tells you **where** to apply the patch — `target_repo` is `torch-xpu-ops` or
`pytorch`, and a torch-xpu-ops patch does not apply to a pytorch tree:

```console
$ jq -r '.verdict, .target_repo, .branch, .base_sha, .changed_files[]' /tmp/meta/**/fix_result-*.json
PASSED
torch-xpu-ops
agent/fix-issue-5272-4-test_redispatch_scatter
1a18a33169ec32d1aa4d835833c9192e76cd793b
src/ATen/native/xpu/sycl/ScatterGatherKernels.cpp
```

Apply it on the base it was cut from, in that repo:

```bash
git -C torch-xpu-ops checkout -b fix-scatter-fp8 1a18a33169ec32d1aa4d835833c9192e76cd793b
git -C torch-xpu-ops am /tmp/fix/test_redispatch_scatter/*.patch
git -C torch-xpu-ops rebase main      # then read the diff again
```

### 4. Review, then the PR

Do the [hard rule](#hard-rule-understand-before-you-create-a-pr) first: root cause in your own words,
diff line by line, verify claims checked. Then post the verdict as a **new comment** on #5272 — one
per sub-item, each naming its upstream pytorch issue with `item=`
(see [`item=`](#item--which-sub-item-the-verdict-is-about)):

```markdown
**strong-accepted item=197334** <!-- review: strong-accepted item=197334 -->

notes: root cause confirmed — `ScatterFillBaseKernel` had no `TensorAssign` overload, so the
scalar-fill path used the `AT_DISPATCH_ALL_TYPES_AND_COMPLEX_AND3` list with no fp8 entries.
The overload and its dispatch list match upstream CUDA `ScatterGatherKernel.cu:513-554`, and the
source-build verify shows 4 fail → 4 pass with scatter/gather suites clean. Taken as-is,
PR intel/torch-xpu-ops#XXXX.
```

`197334` here is the **pytorch/pytorch issue number** of that sub-item — the same number the trigger
comment linked and the triage/fan-out tables printed. `197335`, `197336` and `197337` were `COVERED`
by the same patch but are still three separate sub-items: post a comment for each (same note is
fine), or the dashboard counts them as unreviewed work.

Finally open the PR from the applied patch, in the repo `target_repo` named, with the root cause and
test plan **in your own words** and a line disclosing the fix was produced with an AI agent.
Reference the upstream `pytorch/pytorch#197334`-`#197337` issues **there** — in a PR description the
back-link is the point: it tells upstream a fix exists so the DISABLED tests can be re-enabled once
it lands. Then add the PR link into your review note, which is how the next person finds the outcome.

