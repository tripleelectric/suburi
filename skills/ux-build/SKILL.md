---
name: ux-build
description: Design and build a user-facing feature or flow with deliberate UX - frequency of use, legible state, every state designed, verified by walking it as a user. Hands visual styling to a UI skill. Use only when the user runs /suburi:ux-build or explicitly asks for ux-build.
---

# /suburi:ux-build <request>

Build the request so it is efficient for frequent use and predictable from what the user sees. Visual style is not this skill's job: hand it to a UI skill (impeccable or similar) if installed, else follow the project's design system.

Shared core, in `../ux-core/` relative to this skill's directory. Read `principles.md` and `anti-patterns.md` before designing; the others when their step comes.

Repo conventions win over this file (`CLAUDE.md`, `AGENTS.md`, design system, existing components).

If a design doc covers this flow (from `/suburi:ux-design`), it is the design: steps 1 to 3 shrink to checking it covers the request. A deviation found while building updates the doc's decisions, after the user agrees.

## 0. Scope

- **Small**: a change inside an existing flow (a field, a button, a message, a tweak). Run steps 1, 3 (only for touched transitions), 6 and the anti-pattern check in 7. No gate.
- **Flow**: a new feature, screen or flow, or a change to how an existing flow works. Run everything; one gate after step 5.

State the scope in one line and go.

## 1. Users and frequency

Real evidence first: feedback, support tickets, analytics or recordings the user gives or the repo holds outrank anything inferred. If `docs/ux/personas.md` exists, use it. Otherwise infer from the request, domain and code, and list as assumptions (no confirmation needed):

- Who uses this.
- The 3 to 5 tasks that touch this feature, each tagged `daily`, `weekly` or `rare`.
- Where in their work the task starts (which screen, which trigger) and what they do right after.

## 2. Task model and alternatives (flow scope)

- Name the objects and actions in the user's words. These become the labels.
- Sketch 2 or 3 genuinely different flows for the most frequent task, a few lines each.
- Compare them: interaction cost weighted by frequency, legibility (can the user predict each step), fit with where the task starts. Counts are evidence, not targets.
- Pick one and say why in one or two sentences.
- For every step and decision in the chosen flow: what does the user gain, what breaks if it is removed or inferred? No good answer means cut it.

## 3. State model

Per `state-model.md`: every entity whose state the user sees change, every transition with trigger, guard and visibility. A blank visibility cell blocks the build until the design answers it.

## 4. State matrix (flow scope)

Per `state-model.md`: every view of the feature across empty, loading, partial, error, offline, no permission, overflow, first run.

## 5. Interaction spec (flow scope)

Short list, only what applies:

- Feedback timing: which actions are optimistic, what shows at 1s, what goes background at 10s.
- Undo vs confirm for each destructive or consequential action.
- What lives in the URL. What survives refresh, back and navigation away.
- Focus: where it goes on open, close, submit, error, route change. Keyboard path for daily tasks.
- Copy: action labels, error messages, empty-state text, every condition and system-change message from step 3.

**Gate (flow scope):** show steps 1 to 5 compactly (assumptions, chosen flow and why, rough text sketches of the key screens, state model, open questions) and wait for the user. Skip the gate only if the user said so in the request.

## 6. Build

Implement following steps 2 to 5 and repo conventions. Visual layer per the UI skill. Every message and visibility entry from step 3 ships; none is "later".

## 7. Verify

- Anti-pattern check: read the diff against `anti-patterns.md`, run its `grep:` hints on changed files. Fix or justify each hit.
- If the app can be run and browser automation is available, walk the frequent tasks yourself: refresh mid-task, back button, slow network, long input, keyboard only.
- Flow scope: spawn a critic subagent per `critic.md` with a fresh brief (no code, no rationale). Fix its findings or report why not.
- If the app cannot be run, say so and list what is unverified.

## Output

- Assumptions (users, tasks, frequency) so the user can correct them.
- Chosen flow and why (flow scope).
- What was verified and how; critic findings, fixed or open.
- Test with real users (flow scope): the 2 or 3 riskiest assumptions, each as a short task to give 5 real users.
