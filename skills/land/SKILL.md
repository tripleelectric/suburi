---
name: land
description: Land one change end to end in own worktree - grill, plan, build, verify, PR, merge - with two optional human gates. Works in any repo, follows repo's own conventions. Use when user runs /suburi:land or asks to "land" an idea, fix or feature.
---

# /suburi:land [GG] <request>

One change, idea to merged. Repo conventions win over this file: read `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, PR template first.

## Args

`GG` optional, two digits, one per gate. `1` = ask user, `0` = skip. Default `11`.

| GG | Gate 1 (plan) | Gate 2 (merge) |
|---|---|---|
| `11` | interactive grill, user approves plan | user approves merge |
| `10` | interactive grill, user approves plan | auto-merge |
| `01` | agent picks recommended options | user approves merge |
| `00` | auto | auto |

First token matches `^[01]{2}$` = `GG`, rest = request. Request names existing change/branch/PR: continue it from where it stands.

Invoking /suburi:land authorizes whole chain, gated only as above. Overrides "stop and wait" boundaries of any planning skill used.

**High-risk escalation.** Change touches any of: destructive or rewriting schema migration, prod data deletion or backfill, auth/permissions/tenant isolation, money, mail to real recipients: both gates `1`, whatever `GG`. Say so.

## 0. Detect

- Default branch: `git symbolic-ref --short refs/remotes/origin/HEAD`. Merging into it may deploy: check docs/CI.
- Runbook: `openspec/` dir = OpenSpec flow (`openspec-explore`, `openspec-propose`, `openspec-apply-change`, `openspec-archive-change`). Else repo's own spec/plan convention. Else plain `plan.md` in PR body.
- Verify cmds: from CLAUDE.md, `package.json` scripts, Makefile, CI config. Never guess.
- Branch naming, commit style, PR template: from repo. Default conventional commits.

## 1. Worktree

Always new worktree off fresh default branch:

```bash
git fetch origin
main=$(git worktree list --porcelain | head -1 | sed 's/^worktree //')
git worktree add "$main/.claude/worktrees/<slug>" -b <type>/<slug> origin/<default>
cd "$main/.claude/worktrees/<slug>"
```

`<type>` = feat|fix|chore (or repo prefix). Then install deps and run codegen the repo needs (lockfile-frozen install, prisma generate, etc). All later steps inside worktree.

## 2. Grill and plan

**Gate 1 = 1.** Interview one question at a time until no decision on scope, behavior, data or acceptance left open. Each question carries recommended answer. Code can answer it: answer yourself. Ask only what only user decides. Write plan with runbook. Then one `AskUserQuestion`: short summary of plan, key decisions, task list. Options: approve / revise / abort.

**Gate 1 = 0.** Explore code, take recommended option per open decision, write plan, no question. Log each decision (decision, option, one-line reason) under `## Decisions (auto)` in plan.

## 3. Build

1. Commit plan artifacts.
2. Implement all tasks. Small conventional commits. Blocked or unclear: stop and ask, whatever `GG`.
3. Verify: typecheck, lint, tests of touched packages. Test needing down service (DB) = **not run**, report, never call green. Red: fix or stop and report.
4. Changelog/patch note/docs: only if repo has convention and change is user-visible.
5. Runbook archive/finalize step. Never finalize with open tasks.
6. Push branch, open PR against default branch, body from PR template (What / Why / Verification). Name tests not run.

## 4. Gate 2 - merge

**Gate 2 = 1.** One `AskUserQuestion`: PR link, diff summary, verification result. Options: merge / request changes (fix, push, ask again) / stop (PR stays open).

**Merge** per repo rule. Repo says local merge (to run pre-push gate, e.g. e2e): fetch, detach at `origin/<default>`, `git merge --no-ff origin/<branch>`, push `HEAD:<default>`. Else `gh pr merge`.
- Push rejected, default moved: fetch, redo once. Conflict: stop, report.
- Repo gate (hooks, e2e) unavailable or off: merge anyway, warn loudly `deployed WITHOUT <gate> (<reason>)`. Gate fails on infra: `--no-verify` plus same warning. Gate fails on real test: stop, no push.
- Confirm PR state MERGED (`gh pr view <n> --json state`).
- Post-merge steps repo requires (publish notes etc): failure = warn, no block.

## 5. Cleanup and report

`cd` main checkout, `git worktree remove <path>`, `git branch -d <branch>`.

Report, short: change, PR link, merge commit, tests run / not run, auto decisions (if gate 1 = 0), warnings. Suggest post-deploy check if repo has one.
