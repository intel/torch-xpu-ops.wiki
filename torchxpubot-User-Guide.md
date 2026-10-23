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
| `@torchxpubot fix [--on pvc] [--with omix 0.x.0]` | Reproduce the issue on an XPU runner, attempt a fix, export a patch artifact. `--on` picks the card (default B60), `--with` picks the OMIX image (default latest) | Owner/Member |
| `@torchxpubot triage` | Shallow text-only triage: classify, detect reproducer, apply agent labels | Collaborator+ |
| `@torchxpubot help` | Print the help message | Anyone |

### Where `fix` is triggered

`fix` targets two kinds of issue, and they are triggered in different places:

| Issue lives in | Where to trigger | Who triggers | Example |
|---|---|---|---|
| **intel/torch-xpu-ops** | `@torchxpubot fix` on **that issue itself** — one issue, one bug, one patch | Engineer (Owner/Member) | [#5079](#worked-example-a-torch-xpu-ops-issue-end-to-end-5079) |
| **pytorch/pytorch** — CI `DISABLED` issues from Chuanqi's [CI DISABLED tracking issue #5490](https://github.com/intel/torch-xpu-ops/issues/5490) | [#5272](https://github.com/intel/torch-xpu-ops/issues/5272) | **Automatic** — queued onto #5272 by automation, no comment needed | [#5272](#worked-example-a-pytorch-issue-via-5272-end-to-end) |
| **pytorch/pytorch** — any other issue | [#5272](https://github.com/intel/torch-xpu-ops/issues/5272), naming the upstream issue number(s) | Engineer (Owner/Member) | [#5272](#worked-example-a-pytorch-issue-via-5272-end-to-end) |

- **pytorch issues are only ever fixed through #5272.** The bot only listens to issues in this repo;
  do not open a torch-xpu-ops issue per pytorch issue just to trigger `fix` on it.
- **Do not hand-trigger CI DISABLED issues** that are already on Chuanqi's tracking issue [#5490](https://github.com/intel/torch-xpu-ops/issues/5490) — they are
  queued automatically, and a manual trigger just runs the same item twice. Check #5272 first.
- A #5272 trigger is a **batch**: one comment can name several pytorch issues that share one root
  cause, fanned out one branch per sub-item.

## Notes

- **Fork PRs**: `rebase` and `lint` require "Allow edits from maintainers" on the PR, otherwise the job fails fast.
- **`fix` never pushes**: the fix is committed to a local `agent/fix-issue-<N>` branch and exported as a
  **patch artifact** on the workflow run. You download it, review it, and open the PR yourself.
  A patch under `unverified/` means the fix never passed verification — treat it with extra care.
- **`fix` runs on Linux only** — by default Arc Pro B60 (BMG) inside the latest `intel/omix`
  container; `--on pvc` and `--with omix 0.x.0` switch card and image. See [Runner environment](#runner-environment-and-what-it-cannot-reproduce).
- **`fix` is observable**: a run leaves exactly one comment, updated in place at every stage
  (triage → root cause → diff → verification). It also writes status markers into the issue body and
  applies stage labels. A run is capped at 300 minutes.
- A malformed command gets an "invalid command" reply; insufficient permission gets a "permission denied" reply.

# torchxpubot fix Guide

Everything below is about `@torchxpubot fix` only: where it can run, when you may fire it, how to
read a run, how to get the patch, and how to review it.

## Runner environment, and what it cannot reproduce

By default a `fix` run lands on **Arc Pro B60 (BMG)**, Linux, inside the
**latest `intel/omix`** container — one card per container, and the GPU software
stack (Level Zero / compute-runtime, OpenCL, SYCL compiler, oneDNN, oneMKL) is whatever that image
tag bundles. The job cannot install or downgrade a driver itself, but two options change the stack:

| Option | If omitted | Effect |
|---|---|---|
| `--on pvc` | Arc Pro B60 (BMG) | Run on a PVC (Data Center GPU Max) runner |
| `--with omix 0.x.0` | latest `intel/omix` | Run inside `intel/omix` 0.x.0 — use it when the bug is tied to a specific driver / oneAPI bundle |

They combine and go after the command (on #5272, on the first line):

```
@torchxpubot fix --on pvc --with omix 0.2.0
```

Pick them from the issue's environment; leave them off when the issue does not say.

So the runner is one point in the (GPU × driver × OS) space, while the failure you are chasing may
live somewhere else. Cases that regularly do **not** reproduce here:

| The failure depends on | What you get, and what to do |
|---|---|
| **A card other than BMG / PVC** — LNL / ARL / PTL / MTL / DG2 only, or a device property baked into an assertion (`multi_processor_count`, sub-group size, LSC width) | `NOT_REPRODUCED`, or `NEEDS_HUMAN(hardware_specific)`. For PVC-only bugs use `--on pvc`; any other card needs a human on that machine. The default matters: [#5079](https://github.com/intel/torch-xpu-ops/issues/5079) reproduces **only** on BMG and passes on PVC |
| **A different driver / compute-runtime / oneAPI (DLE) version** — a bug seen on a bare-metal PPA + Deep Learning Essentials install, an LTS driver, or an older kernel | If an OMIX tag bundles that stack, use `--with omix 0.x.0`. Otherwise not reproducible: a `NOT_REPRODUCED` says nothing about the reporter's machine. Handle by hand, and record the driver/DLE version in the issue |
| **Windows** | Out of scope; the pool is Linux-only |
| **Host speed or contention** — a wall-clock `timeout=N`, a perf threshold, an OOM tied to memory pressure | `CANNOT_VERIFY`. The agent host is faster and idler than the XPU CI host, so timeouts pass here. Real case: [`pytorch/pytorch#196899`](https://github.com/pytorch/pytorch/issues/196899) fails 5/5 in CI at exactly 45 s and takes 20 s on the runner; the fix was accepted on a *control* (lower the bound, get the same signature back), not a before/after on the affected machine |
| **More than one GPU** — xccl / distributed / multi-card | One card per container, so most collectives cannot even start |
| **A race or a flake** | One shot per run. Passing once here is not evidence; the verdict may swing between runs |
| **A customer workload, a gated HF model, a big dataset, a specific numpy/triton pin** | Not available in the container; expect `CANNOT_VERIFY` |

Two rules follow:

1. **`NOT_REPRODUCED` means "not reproducible on the card the run used"** — B60 by default, PVC
   with `--on pvc` — together with the OMIX image the run used. It does not mean "fixed". Before
   you close anything on it, compare the environment line in the Reproduce block with the
   environment in the issue. A bug that does not reproduce on B60 may still reproduce on PVC, and
   the other way round.
2. If the issue's whole point is a stack `--on` / `--with` cannot reach (another OS, another card,
   a driver no OMIX tag ships), **do not spend a `fix` run on it.** It will burn up to 300 min of a shared runner and end in
   `NOT_REPRODUCED` / `NEEDS_HUMAN`.

## Hard rule: before you run `@torchxpubot fix`

A `fix` run occupies a shared XPU runner for up to 300 minutes and costs real money.
Do not fire it speculatively.

This rule is for **manual triggers**: torch-xpu-ops issues, and pytorch issues you queue on #5272 by
hand. CI DISABLED issues from Chuanqi's tracking issue [#5490](https://github.com/intel/torch-xpu-ops/issues/5490) are triggered automatically — do not trigger
them yourself (see [Where `fix` is triggered](#where-fix-is-triggered)). Those runs are reviewed by
the team that owns DISABLED-issue fixes.

For a manual trigger, all of the following must hold:

1. **The issue has a concrete reproducer** — an exact command plus expected vs. actual output.
   If it does not, run `@torchxpubot triage` first (cheap, text-only) and fix the issue body.
2. **The failure is reachable on the runner** — Linux, BMG or PVC (`--on pvc`), default or chosen
   OMIX image (`--with omix 0.x.0`), see [Runner environment](#runner-environment-and-what-it-cannot-reproduce).
   A bug that needs other hardware, another OS, or a customer workload is not `fix` material.
3. **It is one bug, not an epic** — a single failing test or a single defect. File a feature request
   or a vague "X is slow" report elsewhere; `fix` will just burn the runner.
4. **No run is already in flight on that issue** — runs are serialized per issue and queue up rather
   than cancel. Check the existing session comment before commenting again.
5. **You own the follow-up** — whoever triggers the run reviews the result and posts a verdict with
   the review template. A run that nobody reviews is wasted budget.

`fix` only works on an **open issue** and only for `OWNER` / `MEMBER`; anything else is rejected
outright.

## Hard rule: understand the root cause and the fix, then create the PR yourself

> **The bot never opens a PR. You open it — and only after you understand both the root cause and
> the fix.**

The bot's patch is a candidate fix, not something to forward as-is. Before opening a PR:

1. Read the **Root-cause Analysis** in the session comment and be able to explain *why it broke*
   in your own words. If you cannot, do not open the PR.
2. Read the code diff line by line and confirm it fixes that root cause — not a skip, not a loosened
   assertion dressed up as a fix.
3. Read the **Verify** section and confirm its claims actually cover the fix. The run already
   verified the patch on real hardware — you do not need to re-run it locally.
4. Write the root cause and test plan in the PR description **in your own words**, and disclose that
   the fix was produced with an AI agent.
5. A patch under `unverified/` did **not** pass verification — do not open a PR from it by default.

If it goes wrong, it is on the person who opened the PR, not on the bot.

**Best practice: hand the result comment to your local agent.** Copy the link to the bot's fix result
comment (the session comment on the issue) and give it to your local coding agent, asking it to
create the PR from the patch's code diff, e.g.:

```
Here is a torchxpubot fix result: <link to the session comment>.
Download the patch from the fix job run linked under its summary, apply the code diff in
<target_repo> on <base_sha>, rebase onto main, and open a PR. Do not change the fix itself.
```

The agent does the mechanical part (download, apply, rebase, PR boilerplate). Understanding the root
cause and checking the diff (steps 1-3) are still yours.

## Where the patch is

**Nothing is pushed.** The fix lives on a local branch that dies with the runner. Everything the run
produced is stored as **artifacts on the fix job workflow run** — the `fix job` link right under the
summary, at the end of the session comment
(`_Generated by [fix job](https://github.com/intel/torch-xpu-ops/actions/runs/<run-id>)._`).
Open it → *Artifacts* at the bottom:

<img width="340" height="152" alt="image" src="https://github.com/user-attachments/assets/d3d937ee-3a6e-4c33-9d34-9dd55f0864dd" />

Three artifacts per run, named after the issue the bot was triggered on (for #5272, the tracking
issue number, not the sub-item):

| Artifact | Contents |
|---|---|
| `fix-issue-<N>-patch` | **the code**: one `git format-patch` series per fix, in a directory named after its slug, e.g. `test_redispatch_scatter/0001-Support-float8-dtypes-in-scatter-scalar-fill-on-XPU.patch`. A series under **`unverified/`** never passed verification |
| `fix-issue-<N>-result` | metadata: `fix_result-<slug>.json` (`verdict`, `target_repo`, `branch`, `base_sha`, `head_sha`, `changed_files`, `covers`, `verify`); for #5272 also `batch_summary.json` (every sub-item and its outcome) |
| `fix-issue-<N>-transcript` | **the agent session**: the full transcript — thinking plus every tool call and result. Look here when the session comment's claim and the diff do not line up |

Or with `gh`:

```bash
RUN=<run-id>; N=<issue>
gh run download $RUN --repo intel/torch-xpu-ops -n fix-issue-$N-patch      -D /tmp/fix
gh run download $RUN --repo intel/torch-xpu-ops -n fix-issue-$N-result     -D /tmp/meta
gh run download $RUN --repo intel/torch-xpu-ops -n fix-issue-$N-transcript -D /tmp/transcript
```

`fix_result` tells you **where** to apply the patch — `target_repo` is `torch-xpu-ops` or `pytorch`,
and a torch-xpu-ops patch does not apply to a pytorch tree. Apply it on `base_sha` in that repo, then
rebase onto `main` and read the diff again.

## How to post a review verdict

**This is data collection.** The verdicts are scraped into the agent dashboard, and a run nobody
reviews counts as unreviewed work — so the format is rigid: copy the template the job appends into a
**new** comment, keep exactly one verdict line (bold text *and* its HTML marker, spelled exactly),
say why after `notes:`.

The template, appended to the session comment when the job ends:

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

| Verdict | Meaning |
|---|---|
| `strong-accepted` | Usable as-is, root cause correct, take it straight to a PR |
| `weak-accepted` | Right direction, needs small human edits before a PR |
| `weak-rejected` | Not usable, but the analysis / reproduction is worth keeping |
| `strong-rejected` | Wrong root cause, or it papers over the failure with a skip or a loosened assertion |
| `issue-drop` | The issue should never have been filed (accepted XPU/CUDA difference, corner case nobody intends to fix) |

`notes:` must say why — the PR link and what you changed on top of the patch, or exactly what is
wrong. "LGTM" is not a review.

### On #5272 (pytorch issues): add `item=<upstream pytorch issue>`

A #5272 run judges several sub-items at once, so a bare verdict is dropped. `item=` is the
**`pytorch/pytorch` issue number** of the sub-item — the number you put in the trigger comment and
the triage list printed back. Not the torch-xpu-ops number, not the `4.` sequence number, not a PR.
One comment per sub-item, `COVERED` ones included.

```markdown
**strong-accepted item=197334** <!-- review: strong-accepted item=197334 -->

notes: same `TensorAssign` overload as upstream CUDA (`ScatterGatherKernel.cu:513-554`), fp8
dispatch list matches; source-build verify shows 4 fail -> 4 pass, scatter/gather suites clean.
Taken as-is, PR intel/torch-xpu-ops#XXXX.
```

A torch-xpu-ops issue has no sub-items, so no `item=`:

```markdown
**weak-accepted** <!-- review: weak-accepted -->

notes: root cause is right (BMG num_sm=20 means the reductions are never split), but the new
assertion leans on `LARGE_NUMELS` and needs a comment naming where that threshold comes from.
Opening a PR after that edit.
```

### `run=<id>`: only for an earlier run of a re-queued item

**Leave `run=` out.** A verdict carrying only `item=` attaches to the newest fix run that had already
finished when you commented **and** that actually judged that sub-item — which is the run you mean in
every normal case, this one included.

Write it in exactly one situation: the same sub-item was queued more than once — upstream reopened the
`DISABLED` issue, so it came round again — **and** you are reviewing one of the earlier runs. Without
`run=` that verdict lands on the latest run instead.

Recency alone is not what resolves a verdict, which is why the default holds on a thread like #5272
where every item's batches are interleaved: `item=196552`'s verdict arrived three batches after the run
it judged and still landed correctly, because `item=` picks the run.

The id is the number at the end of the run URL, which is the last line of every session comment —
`_Generated by [fix job](https://github.com/intel/torch-xpu-ops/actions/runs/35171979678)._` gives
`run=35171979678`.

Like `item=`, it goes in **both** the bold text and the marker:

```markdown
**weak-rejected run=35171979678 item=197335** <!-- review: weak-rejected run=35171979678 item=197335 -->

notes: green only because the test is still skipped — the kernel has no fp8 path. Superseded by the
re-queue after upstream reopened the issue, recorded so that run is not left unreviewed.
```

## Worked example: a torch-xpu-ops issue, end to end (#5079)

<details>
<summary>Show the #5079 walkthrough</summary>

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

</details>

## Worked example: a pytorch issue via #5272, end to end

<details>
<summary>Show the #5272 walkthrough</summary>

This is the whole loop for a **pytorch/pytorch issue**: where the queue comes from, `@torchxpubot fix`,
what the bot writes, where the patch actually is, how to apply it, and how to review it. The run
walked through below is the real one from 2026-09-17 (a CI DISABLED batch, triggered by hand before
auto-trigger existed).

### 0. Where the queue comes from

The bot only watches issues in *this* repo, so every pytorch issue is queued on
**[intel/torch-xpu-ops#5272](https://github.com/intel/torch-xpu-ops/issues/5272)** as a
`@torchxpubot fix` comment naming the upstream issue number(s). That comment comes from one of two
sources:

- **CI DISABLED issues — automatic.** A test that keeps failing on XPU CI gets a `DISABLED test_...`
  issue in pytorch/pytorch and lands on Chuanqi's [CI DISABLED tracking issue #5490](https://github.com/intel/torch-xpu-ops/issues/5490). From there it is
  queued onto #5272 automatically; nobody needs to comment. The DISABLED-issue fix team reviews these runs, starting at
  [review](#4-review-then-the-pr).
- **Any other pytorch issue — by hand.** An engineer (Owner/Member) posts the trigger comment on #5272
  themselves, following [Trigger](#1-trigger) below.

Either way the trigger comment *is* the batch. Two things are special about #5272, and worth knowing
before you use it:

- **The bot reads only the triggering comment** (plus the `pytorch/pytorch` issues it names), never
  the issue body and never the other comments. That is what keeps old batches from being
  re-processed every time; it also means everything a run needs must be in the comment you post.
- **`allow_skip=true`** on this queue, because most of it is CI breaks. The agent fixes what it can and
  may fall back to a skip *with a tracking issue* when the real fix needs a dependency or is
  feature-sized. A skip that pretends to be a fix is exactly what a `strong-rejected` is for.

### 1. Trigger

One comment: the command on the first line, the upstream pytorch issue numbers under it, one per
line.

**One run covers the issues that look like one problem** — same test, same class, same error
signature, e.g. one test parametrized over four dtypes. If there is only one such issue, put one
number and nothing else. Unrelated failures go in separate comments: a batch is fanned out
sequentially inside a single 300 min job, so bundling strangers together just means the later ones
run out of runner.

The run walked through below had four dtype variants of one test:

```markdown
@torchxpubot fix
`pytorch/pytorch#197334`
`pytorch/pytorch#197335`
`pytorch/pytorch#197336`
`pytorch/pytorch#197337`
```

and a single-issue one is exactly the same shape:

```markdown
@torchxpubot fix
`pytorch/pytorch#196748`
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

`triage → reproduce → root-cause → implement → verify → fan-out report`, one collapsed block per
stage in the [session comment](https://github.com/intel/torch-xpu-ops/issues/5272#issuecomment-5707210207),
appended as each stage lands. In this run:

- **triage** — 4 sub-items, `pytorch/pytorch#197334`-`#197337`, all the same `scatter` fp8
  parametrization, so grouped: 4 takes the fix, 5-7 are re-checked against it. *This numbered list is
  where `item=` comes from.*
- **reproduce** — nightly `2.15.0.dev20260916+xpu` on Arc Pro B60: all four REPRODUCED with the CI's
  `NotImplementedError: "scatter_fill_base_kernel_func" not implemented for 'Float8_e4m3fn'`.
- **root cause** — `ScatterFillBaseKernel` had no `TensorAssign` overload, so `scatter.value` fell
  into a dispatch macro with no float8 entries; surfaced by upstream adding fp8 dtypes to
  `OpInfo('scatter')`.
- **implement** — one file, `src/ATen/native/xpu/sycl/ScatterGatherKernels.cpp`, +51.
- **verify** — source build, 4 FAIL → 4 PASS, scatter/gather suites clean. Verdict PASSED.
- **fan-out** — 1 `FIXED` + 3 `COVERED` on `agent/fix-issue-5272-4-test_redispatch_scatter`.

Read the blocks in that order: if triage got the sub-items wrong, nothing after it matters. Other
outcomes a row may carry instead of `FIXED` / `COVERED`: `ALREADY_FIXED`, `STALE_SKIP` (test passes
now, its skip decorator should be removed — a follow-up, the bot does not remove it),
`INVALID_ENTRY`, `UNVERIFIED` / `NEEDS_HUMAN`.

### 3. Where the patch is

As in [Where the patch is](#where-the-patch-is), from the
[fix job](https://github.com/intel/torch-xpu-ops/actions/runs/35171979678) run:

```console
$ gh run download 35171979678 --repo intel/torch-xpu-ops -n fix-issue-5272-patch  -D /tmp/fix
$ gh run download 35171979678 --repo intel/torch-xpu-ops -n fix-issue-5272-result -D /tmp/meta
$ jq -r '.verdict, .target_repo, .branch, .base_sha, .changed_files[]' /tmp/meta/**/fix_result-*.json
PASSED
torch-xpu-ops
agent/fix-issue-5272-4-test_redispatch_scatter
1a18a33169ec32d1aa4d835833c9192e76cd793b
src/ATen/native/xpu/sycl/ScatterGatherKernels.cpp
```

```bash
git -C torch-xpu-ops checkout -b fix-scatter-fp8 1a18a33169ec32d1aa4d835833c9192e76cd793b
git -C torch-xpu-ops am /tmp/fix/test_redispatch_scatter/*.patch
git -C torch-xpu-ops rebase main      # then read the diff again
```

### 4. Review, then the PR

Do the [hard rule](#hard-rule-understand-the-root-cause-and-the-fix-then-create-the-pr-yourself) first: root cause in your own words,
diff line by line, verify claims checked. Then post the verdict as a **new comment** on #5272 — one
per sub-item, each naming its upstream pytorch issue with `item=`
(see [`item=`](#on-5272-pytorch-issues-add-itemupstream-pytorch-issue)). No `run=` unless the item was
re-queued after the run you are judging — upstream reopened it — and you are reviewing the earlier one
(see [`run=`](#runid-only-for-an-earlier-run-of-a-re-queued-item)):

```markdown
**strong-accepted item=197334** <!-- review: strong-accepted item=197334 -->

notes: root cause confirmed — `ScatterFillBaseKernel` had no `TensorAssign` overload, so the
scalar-fill path used the `AT_DISPATCH_ALL_TYPES_AND_COMPLEX_AND3` list with no fp8 entries.
The overload and its dispatch list match upstream CUDA `ScatterGatherKernel.cu:513-554`, and the
source-build verify shows 4 fail → 4 pass with scatter/gather suites clean. Taken as-is,
PR intel/torch-xpu-ops#XXXX.
```

`197335`, `197336` and `197337` were `COVERED` by the same patch but are still three separate
sub-items — post a comment for each (same note is fine) or they count as unreviewed.

Finally open the PR from the applied patch, in the repo `target_repo` named, with the root cause and
test plan **in your own words** and a line disclosing the fix was produced with an AI agent.
Reference the upstream `pytorch/pytorch#197334`-`#197337` issues **there** — in a PR description the
back-link is the point: it tells upstream a fix exists so the DISABLED tests can be re-enabled once
it lands. Then add the PR link into your review note, which is how the next person finds the outcome.

</details>
