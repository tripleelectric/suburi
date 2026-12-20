---
name: land
description: Land one change end to end in own worktree - grill, plan, build, verify, PR, merge - with two optional human gates. Works in any repo, follows repo's own conventions. Use when user runs /suburi:land or asks to "land" an idea, fix or feature.
---

# /suburi:land [GG] <request>

One change, idea to merged. Repo conventions (agent docs, `CONTRIBUTING.md`, PR template, CI) win over this file: read first.

`GG` = gate 1 (plan), gate 2 (merge). `1` = ask user, `0` = decide yourself. Default `11`. Request names existing change, branch or PR: continue it.

Invoking authorizes whole chain, gated only by `GG`, overriding "stop and wait" of planning skills.

**High-risk forces `11`, say so:** destructive or rewriting migration, prod data deletion or backfill, auth/permissions/tenant isolation, money, mail to real recipients.

## Steps

1. **Worktree.** Fetch, create `<main checkout>/.claude/worktrees/<slug>` on `<type>/<slug>` off `origin/<default>`. Frozen install, codegen. Work only there.
2. **Plan.** `openspec/` exists: use `openspec-*` skills (propose, apply, archive). Else repo's plan convention, else PR body.
   - Gate `1`: run `suburi:grill-me`, write plan, then one `AskUserQuestion` with summary, key decisions, tasks: approve / revise / abort.
   - Gate `0`: take recommended options, log each with reason under `## Decisions (auto)` in plan.
3. **Build.** Implement all tasks, small commits. Changelog/docs only if repo convention and user-visible.
4. **Prove.** Typecheck, lint, tests of touched packages; run app or repro before/after for behavior changes. Could not run = **not run**, never green. Red: fix, or stop and report.
5. **PR.** Archive plan only when all tasks done. Push, open PR: what, why, verification, tests not run.
6. **Merge.** Gate `1`: one `AskUserQuestion` with PR link, diff summary, proof: merge / request changes (fix, ask again) / stop (PR stays open). Merge by repo's normal method.
   - Default moved: redo once. Conflict: stop, report.
   - Repo gate (hooks, e2e) unavailable or failing on infra: merge anyway, `--no-verify` if needed, warn loudly `merged WITHOUT <gate> (<reason>)`. Real test failure: stop.
   - Confirm PR state MERGED. Post-merge step fails: warn.
7. **Finish.** Remove worktree and local branch. Report short: change, PR link, merge commit, tests run / not run, auto decisions, warnings, post-deploy check if any.

Blocked or goal unclear: ask, whatever `GG`. Decide rest yourself.
