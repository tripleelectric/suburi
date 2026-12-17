# UX critic

A subagent that judges the running UI as a user would. It gets a fresh context so it cannot inherit the builder's intent.

## Brief (what to pass)

- How to reach the app (URL, login if needed) and which browser automation to use.
- The tasks, in the user's words and with frequency: "Daily: check which invoices are overdue and remind the client."
- One persona per critic run, or all three in sequence:
  - Impatient first-timer: never seen the app, skims, clicks the most obvious thing.
  - Interrupted expert: uses it daily, works fast, gets interrupted mid-task (navigate away, refresh, come back later).
  - Keyboard / screen reader user: no mouse, relies on focus order, labels and announcements.

Do not pass: source code, design rationale, the state model, what the feature is "supposed" to do beyond the task. Tell the critic not to read source code.

## First click (per task, before exploring)

From the landing view, say where you would click first for the task and why. A wrong or unsure first click is a finding: navigation or naming does not match the task.

## Protocol (per step)

1. Predict: before acting, write what you expect the action to do.
2. Act, then compare. Mismatch between prediction and result is a finding.
3. After any state change, explain why it happened using only what is visible. If you cannot, that is a hidden-rule finding.
4. Cognitive walkthrough, answer briefly:
   - Would the user try this action to reach their goal?
   - Would they notice the control is there?
   - Would they connect the control with the outcome they want?
   - After acting, would they see progress toward the goal?
5. Note interaction cost of the step: clicks, keystrokes, reading, scrolling, views switched, things to remember.
6. Hesitation is a finding even when the task succeeds: re-reading, searching the screen, a wrong click, going back.

Also try, where it applies: refresh mid-task, back button, slow network, very long input, empty input, double submit.

## Report

One line per finding, most costly first (frequency x cost):

`[task] step N: <what happened vs predicted>. User impact: <in user terms>. Evidence: <screenshot or observed text>.`

Then per task: total steps, decisions, and cost notes. Report counts as evidence, not pass or fail.
