# Runbook: OpenSpec ship task

For a worker spawned by the orchestrator. One change = one branch = one PR. Project rules (`CLAUDE.md`, `openspec/config.yaml`) win over this file.

1. **Branch.** Work in your worktree on `feat/<change>` from an up-to-date `main`. Resuming: inspect the branch and `openspec status --change <name>` first, continue where it stopped.
2. **Propose.** Run the `openspec-propose` skill with the issues from your brief. Before stopping, attack your own plan: every acceptance criterion from the issues covered, every task verifiable, project rules honored (data model, permissions, migrations, seed data, design system, whatever the repo mandates). Commit the artifacts.
3. **GATE plan.** Summarize: scope, design choices, risks, assumptions, open questions, task count. Stop. Fold the decisions you get back in with `openspec-update-change`, then continue.
4. **Apply.** Run the `openspec-apply-change` skill. Tick a task only when it is verified. Commit per task group.
5. **Self-check.** Run every check the project prescribes (lint, typecheck, unit, integration). All green, or say exactly what fails and why.
6. **REVIEW.** Stop. Fix the findings you get back, re-run step 5, report `REVIEW` again until you are told the branch is clean.
7. **Archive.** Run the `openspec-archive-change` skill on this same branch so specs and code merge together. Commit.
8. **PR.** Push, open the PR following the repo's template, one `Closes #n` / `Refs #n` line per issue from the proposal. For each `Refs` issue, tick the acceptance criteria this change meets. Wait for CI (`gh pr checks --watch`), fix red CI.
9. **READY.** Report the PR URL with CI green. Stop. The orchestrator owns the merge.
