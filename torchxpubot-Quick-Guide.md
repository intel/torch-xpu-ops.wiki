# torchxpubot Quick Guide

See [torchxpubot Design](https://github.com/intel/torch-xpu-ops/wiki/torchxpubot-Design) for the bot workflows.

`@torchxpubot` is the comment bot for torch-xpu-ops. Comment on an issue or PR to merge, rebase, rerun CI, get an AI review, or have it **reproduce and attempt a fix for a bug on a real XPU machine**.

> Full reference: [torchxpubot User Guide](https://github.com/intel/torch-xpu-ops/wiki/torchxpubot-User-Guide)

## How to use

- Put the command at the **start** of the comment: `@torchxpubot <command>`. Use one command per comment.
- The bot reacts 👍 when it picks up the command. If you're unsure what's available, comment `@torchxpubot help`.
- Permissions: most commands need Collaborator+. `fix` and `merge -f` need Owner/Member.

## Common commands

| You want to… | Comment |
|---|---|
| Merge a PR (2 approvals + green CI) | `@torchxpubot merge` |
| Re-run CI | `@torchxpubot rerun` / `rerun failed` |
| Auto-fix lint | `@torchxpubot lint` |
| Rebase onto main | `@torchxpubot rebase` |
| AI code review | `@torchxpubot review` |
| Analyze UT failures | `@torchxpubot ut-check` |
| Classify an issue | `@torchxpubot triage` |
| Let the bot try to fix an issue | `@torchxpubot fix [--on pvc] [--with omix 0.x.0]` |

→ [All commands and options](https://github.com/intel/torch-xpu-ops/wiki/torchxpubot-User-Guide#commands)

## Using `fix`: the 3 rules

1. **Only fire it when the issue is fix-ready.** Each run holds a shared XPU runner for up to 300 min. The issue needs a concrete reproducer, must be one bug, and must be reproducible on the runner (see below). No reproducer yet? Run `triage` first.
2. **The bot never opens a PR — you do.** Open one only after you understand the root cause and have read the diff. Disclose in the PR that the fix was AI-generated.
3. **Whoever triggers the run reviews it.** Post a verdict on the same issue (see [Feedback](#feedback)).

Where to trigger:
- **torch-xpu-ops issue**: comment on that issue.
- **pytorch/pytorch issue**: comment on [#5272](https://github.com/intel/torch-xpu-ops/issues/5272), listing the issue numbers in backticks (`` `pytorch/pytorch#NNN` ``). CI DISABLED issues are queued there automatically, so don't trigger those by hand.

The patch is in the **Artifacts** section of the `fix job` run, which is linked at the bottom of the bot's comment.

→ [fix Guide](https://github.com/intel/torch-xpu-ops/wiki/torchxpubot-User-Guide#torchxpubot-fix-guide) · [Getting the patch](https://github.com/intel/torch-xpu-ops/wiki/torchxpubot-User-Guide#where-the-patch-is) · [Worked example](https://github.com/intel/torch-xpu-ops/wiki/torchxpubot-User-Guide#worked-example-a-torch-xpu-ops-issue-end-to-end-5079)

## Supported platforms

| Platform | Status |
|---|---|
| Linux + Arc Pro B60 (BMG) | ✅ default |
| Linux + PVC | ✅ `--on pvc` |
| Older driver / oneAPI stack | ✅ `--with omix 0.4.0` or `0.3.0` |
| Windows, LNL / ARL / PTL / MTL, multi-GPU | ❌ no runner yet |

`NOT_REPRODUCED` means the bug didn't reproduce on **this runner**. It does not mean the bug is fixed. → [Details](https://github.com/intel/torch-xpu-ops/wiki/torchxpubot-User-Guide#runner-environment-and-what-it-cannot-reproduce)

## Feedback

### 1. Review verdict (every fix run)

Post a new comment on the same issue with exactly one verdict plus a note:

```
**weak-accepted** <!-- review: weak-accepted -->

notes: <why; PR link if any>
```

Verdicts: `strong-accepted` · `weak-accepted` · `weak-rejected` · `strong-rejected` · `issue-drop`. On #5272, add `item=<pytorch issue #>`.
→ [Verdict guide](https://github.com/intel/torch-xpu-ops/wiki/torchxpubot-User-Guide#how-to-post-a-review-verdict)

### 2. SKILL update (when the bot failed to fix an issue)

A verdict records **that** the bot failed. A SKILL update makes sure the **next** similar issue gets fixed. Do this for any `*-rejected`, `NEEDS_HUMAN`, or wrong `NOT_REPRODUCED` result where you know what the bot should have done.

**Step 1 — Find the stage that went wrong.** Read the session comment from the top down; the first wrong block is the one to fix. Use the `fix-issue-<N>-transcript` artifact to see why the agent made that choice.

| Stage in session comment | SKILL to update |
|---|---|
| Triage (wrong scope / classification) | `.claude/skills/issue-triage/` |
| Reproduce (wrong command, env, not reproduced) | `.claude/skills/fix-reproduce/` |
| Root cause (wrong or shallow analysis) | `.claude/skills/fix-root-cause/` |
| Implement (skip/loosened assert, wrong layer) | `.claude/skills/fix-implement/` |
| Verify (insufficient or wrong check) | `.claude/skills/fix-verify/` |
| Build / toolchain problems | `.claude/skills/xpu-build-pytorch/` |

**Step 2 — Write the lesson as a general rule.** Don't paste the fix for this one issue. Add the reusable knowledge the agent was missing, for example:
- ✅ "Tests that assert an absolute kernel count depend on `multi_processor_count`; on BMG check `reduction_split_factor` before treating it as a codegen bug."
- ❌ "For issue #5079, change line 123 of `test_combo_kernels.py`."

Keep edits short and placed where the agent will read them. Use the `skill-writer` skill (`.claude/skills/skill-writer/`) to draft or check the change.

**Step 3 — Open a PR for the SKILL update.**
- Title: `[skill] <skill-name>: <lesson>`
- In the description, include: the issue link, the failing fix run link, the stage that failed, and what the new rule changes.
- Link the PR in the `notes:` of your verdict comment.

**Step 4 — Follow it to land, then re-check.** Get the PR reviewed and merged; it is not done until it is merged. Once it's in `main`, re-trigger `@torchxpubot fix` on the same issue (still open) or a similar one. Note the result in the SKILL PR:
- Fixed → the update worked.
- Still failing → iterate in a follow-up PR.
