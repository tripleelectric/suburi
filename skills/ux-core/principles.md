# UX principles

Shared by `ux-build` and `ux-audit`. Each principle: the rule, then the check that catches its violation.

Counts (steps, decisions, fields) are evidence, never targets. A step is fine when it earns its place; a short flow that hides consequences is worse than a longer one that shows them.

## 1. Frequency decides cost

Friction is paid per use. Weight every cost by how often the task happens.

- Daily tasks: zero avoidable steps, reachable from where the user already is, keyboard path.
- Rare tasks may sit deeper. A rare task on the main surface is clutter.
- Check: for each task, frequency x interaction cost (clicks, scrolling, reading, remembering, switching views). Depth of placement should be inverse to frequency.

## 2. Legibility: the user can predict the system

The user builds a model from what they see. Every gap between that model and the real logic is a bug, even when the logic is correct.

- Every state transition is explainable from what is on screen.
- Conditions are shown before they trigger, with progress: "Publishes when 2 of 3 reviewers approve (1/3)".
- Disabled controls say what is missing. Prefer enabled controls that explain on use.
- Anything the system does on its own (time, background job, other user, rule) leaves a visible trace: what changed, why, undo where possible.
- No invisible modes. If a mode changes what an action does, the mode is visible at the point of action.
- Same action, same result. Context-dependent behavior is a last resort and must be shown.
- Check: the state model (see `state-model.md`) has a visibility entry for every transition and guard.

## 3. Explain at the point of consequence

- Text goes where a decision or surprise happens, not up front.
- A screen that needs explaining everywhere is a design problem, not a copy problem.
- Labels use the user's nouns and verbs, never the schema's. Buttons name the outcome ("Send invoice", not "Submit").
- Errors say what happened and how to fix it, next to the cause.

## 4. Continuity: never lose anything

- Typed input survives validation errors, refresh, back, and navigation away (draft or warn).
- The URL holds what the user would want to share or come back to: filters, tabs, selection, page.
- Back button does what the user expects. Scroll position and context survive round trips.
- Interrupted tasks are resumable.

## 5. Feedback timing

- Under 100ms: feels direct. Use optimistic updates for likely-to-succeed actions.
- Up to 1s: subtle progress, keep layout stable (skeletons or in-place indicators, no layout-replacing spinner).
- Over 10s: move to background, let the user continue, notify on completion.
- Every action gets a visible acknowledgement where the user is looking.

## 6. Forgiveness

- Undo over confirm. Confirm only the truly irreversible, and name exactly what is destroyed.
- Prevent errors with constraints and good defaults before validating them.
- Validate on blur or submit, not on every keystroke for incomplete input.

## 7. Fewer decisions

- Every question asked is a cost. Infer, prefill, remember the last choice, let the user override.
- Settings exist for real disagreement between users, not for the designer's indecision.
- Account walls, setup wizards and required profile data come after first value, not before.

## 8. Structure follows the user, not the data model

- Navigation is built from user jobs and their objects, not one CRUD page per table.
- Edit in place where the object is shown. Separate edit pages and edit modes need a reason.
- Information appears at the moment of the decision it supports (progressive disclosure).

## 9. Every state is designed

For each view: empty (teaches the first action), loading, partial, error, offline, no permission, overflow (long text, 10k rows), first run, power user. An undesigned state is a bug waiting to ship.

## 10. Experts and conventions

- Frequent users get keyboard shortcuts, bulk actions, a command palette or quick switcher where it fits.
- Follow platform and domain conventions. Novelty costs learning; spend it only where it buys a lot.
- Accessibility is baseline: semantic elements, visible focus, labels, focus moved and restored correctly on dialogs and route changes.
