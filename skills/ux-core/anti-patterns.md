# UX anti-patterns

Each entry: the pattern, then the better default. `grep:` marks entries a text search can surface (hits are candidates, not verdicts).

## Legibility

- Hidden guard: a state changes only when conditions the UI never shows are met. Show the conditions and progress.
- Silent automation: background jobs, timers or rules change data with no trace. Show what changed, why, offer undo.
- Unexplained disabled control. Say what is missing, or keep it enabled and explain on use. `grep: disabled=`
- Invisible mode: the same action behaves differently depending on unseen state. Show the mode at the point of action.
- Auto-redirect or auto-advance the user did not ask for. Let the user move on.
- Toast for an error that needs action. Put it inline, where the fix happens, and keep it until resolved.

## Friction

- Confirm dialog for a reversible action. Do it, offer undo. `grep: confirm(`
- Modal for content that is not a short, blocking decision. Inline, panel, or page.
- Settings page for what should be a good default.
- Asking for data the app could derive or already has.
- Account or setup wall before any value.
- Separate edit page or edit mode for simple fields. Edit in place.
- Pagination where filtering or search is what the user needs.
- Frequent task behind a menu, tab, hover or scroll.
- Tooltip tour as onboarding. Teach through empty states and the first real task.
- Dashboard of vanity metrics instead of what needs attention now.

## Continuity

- Form clears on error or on navigation away.
- Filters, tabs or selection not in the URL; lost on refresh or share.
- Back button leaves the app or skips the expected step.
- Spinner that replaces the layout, causing jumps.

## Language and copy

- Generic action labels. Name the outcome. `grep: >Submit<|>OK<|>Confirm<`
- Placeholder used as the label. `grep: placeholder=` (check for a matching label)
- Schema words in the UI (status codes, enum names, table names).
- Error that blames or states only the problem ("Invalid input").
- Empty state that says "No data". Say what goes here and offer the first action.

## Structure

- One CRUD page per database entity as the navigation.
- Everything visible at once instead of disclosed at the moment of need.
- Same thing named differently in two places, or two things named the same.
