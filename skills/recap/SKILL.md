---
name: recap
description: Status of this conversation - what it was about, what shipped, open PRs, what still runs (apps, stripe listeners, tunnels, background tasks, crew), loose ends. Read-only. Use when user runs /suburi:recap or asks "what was this about", "anything running", "any PRs open", "what shipped", "where are we", "can I close this".
---

# /suburi:recap

Report on this session. Change nothing: no kill, commit, push, merge, cleanup.

User asks one part only ("anything running?"): check and answer that part only.

## Gather

Conversation says what to look for, live checks say what is true now. Never report state from memory. Check in parallel:

- **PRs**: every PR this session created or pushed to, any repo: `gh pr view <n> -R <owner/repo> --json number,title,state,isDraft,mergedAt,mergeable,reviewDecision,statusCheckRollup,url`. Also `gh pr list --head <branch> --state all` for branches worked on.
- **Git**: per repo and worktree touched: `git status -sb`, `git stash list`, unpushed commits, leftover worktrees.
- **Running, local**: children inherit session id, even when detached:
  ```sh
  ps -axwwE -o pid=,command= | awk -v k="CLAUDE_CODE_SESSION_ID=$CLAUDE_CODE_SESSION_ID" 'index($0,k){print $1}' |
    while read -r p; do ps -o pid=,ppid=,etime=,command= -p "$p"; done
  ```
  Never print raw `ps -E` output: env holds secrets. Linux: match `/proc/<pid>/environ` instead. Ignore this check's own shell, MCP servers, `caffeinate`. Ports: `lsof -nP -a -iTCP -sTCP:LISTEN -p <pids>`.
- **Running, missed by above**: macOS hides env of system binaries (`ssh`, `sleep`), daemons start outside session. Check what conversation mentions: `ssh` tunnels, `docker ps`, `tailscale serve status`, `hc ls` (own children only).
- **Running, harness**: background tasks, subagents, monitors, crons, scheduled wakeups.
- **Running, remote**: things created on outside services this session: stripe webhook endpoints, deploys, preview environments, cloud sessions. Verify with service's CLI or API, read-only.

## Report

Omit empty sections, except **Running**: say "nothing" when nothing found. Check failed or not possible: say "unverified" and why, never "nothing".

```
**About**: <1-2 sentences: goal, where it ended>
**Shipped**: <merged, deployed or published; PR link each>
**Open PRs**: <link> - <CI, review, what blocks merge>
**Running**: <what> - <port or URL>, pid <pid>, <uptime>, stop: `<command>`
**Loose ends**: <uncommitted, unpushed, stashes, worktrees, unanswered questions, promised but not done>
**Next**: <one action, or "safe to close">
```

Shipped = merged, deployed or published. Committed or pushed only = loose end. Process not provably from this session: list as "not from this session, maybe related", no stop command.
