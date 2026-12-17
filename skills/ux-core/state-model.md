# State model and state matrix

## State model

One table per entity the user can see change (an order, a draft, a review, a sync, a session).

| From | To | Trigger | Guard (conditions) | Visible before | Visible during | Visible after |
|---|---|---|---|---|---|---|
| draft | in review | user: "Request review" | at least 1 reviewer, all required fields set | button + checklist of missing items | button busy | status badge + who was asked |
| in review | published | system: approvals | 2 of 3 approvals | "1/3 approvals, publishes at 2" | - | banner: "Published after 2 approvals", undo for 10 min |

Trigger is one of: `user`, `system`, `time`, `external` (other user, webhook, sync).

Rules:

- Every non-`user` trigger needs a "visible after" entry: what changed and why.
- Every guard needs a "visible before" entry: the user can see the conditions and how far they are from meeting them.
- A blank visibility cell is a finding (audit) or a blocker (build).
- Several roles: one set of visibility columns per role. Each role reads the same state in its own terms ("submitted" for the sender is "awaiting your approval" for the receiver).

## State matrix

Rows: views. Columns: empty, loading, partial, error, offline, no permission, overflow, first run. Each cell: what the user sees and what they can do next, or `n/a` with a reason. A blank cell is a finding or a blocker.
