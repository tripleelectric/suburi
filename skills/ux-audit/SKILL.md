---
name: ux-audit
description: Audit an existing app, route, feature or diff for UX quality - frequency-weighted friction, hidden rules and silent state changes, undesigned states, anti-patterns. Ranked report, changes nothing. Use only when the user runs /suburi:ux-audit or explicitly asks for a UX audit.
---

# /suburi:ux-audit [scope]

Find where the existing UX costs users time or surprises them, ranked by how much it hurts in daily use. Report only; change nothing.

Shared core, in `../ux-core/` relative to this skill's directory: `principles.md`, `anti-patterns.md`, `state-model.md`, `critic.md`.

## Scope

- No argument: the whole app.
- A route, feature name or path: that area plus the flows that enter and leave it.
- `diff` or a branch / PR: changed files against the base branch, plus the flows they touch.

## 1. Users and frequency

Real evidence first: feedback, support tickets, analytics or recordings the user gives or the repo holds outrank anything inferred. If `docs/ux/personas.md` exists, use it. Otherwise infer from the domain, routes, data model and copy, and list as assumptions (no confirmation needed): who uses this and their main tasks, each tagged `daily`, `weekly` or `rare`.

## 2. Static layer (always)

- **Map**: views and routes in scope, and how the frequent tasks move through them. Note depth: how many steps from the landing view to each task.
- **State model from code**: find what changes state and when: status fields and enums, guards and validation rules, `disabled` conditions, effects, background jobs, cron, webhooks, polling, auto-save, auto-redirect, permission checks. Build the table from `state-model.md` and fill the visibility columns from the UI code. Every transition or guard the UI does not show is a hidden-rule finding. Code states the rules explicitly; this is where audits catch what users can only guess.
- **State matrix**: for each view, which states are designed. Missing empty, error, loading or overflow handling is a finding.
- **Anti-patterns**: run the `grep:` hints from `anti-patterns.md`, then read the views in scope against the full list.

## 3. Dynamic layer (when the app runs)

If the app can be started and browser automation is available:

- Walk each daily and weekly task yourself and record interaction cost per step.
- Run the critic per `critic.md` with a fresh brief (tasks in user words, no code). Use the prediction test; mismatches and unexplainable changes are findings.
- Try refresh mid-task, back, slow network, long input, keyboard only.

If not, say so, and mark findings that only a live run could confirm (timing, feedback, focus).

## Report

Rank by frequency x cost: a small friction in a daily task can outrank a large one in a rare task. Hidden rules and data loss rank high regardless.

```
Assumptions: <users, tasks with frequency>
Coverage: static | static + dynamic; unverified: <...>

1. [daily: <task>] <location: file:line or route> - <finding>. User impact: <in user terms>. Evidence: <the feedback it explains, or inferred>. Direction: <fix direction, not code>.
2. ...
```

End with the per-task interaction cost summary (steps, decisions, depth) as evidence, then **Test with real users**: the 2 or 3 findings or assumptions the critic cannot settle, each as a short task to give 5 real users. Do not edit code. If the user wants fixes, they run `/suburi:ux-build` on the findings.
