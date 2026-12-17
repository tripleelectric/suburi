---
name: ux-design
description: Design a user flow end to end before anything is built - roles, flow, states and what each role sees, edge paths, product decisions - and persist the final design concisely in the repo. Use only when the user runs /suburi:ux-design or explicitly asks for a UX or flow design.
---

# /suburi:ux-design <request>

Turn the request into one coherent flow that implementation can build on. Design only: no code, no tickets.

Shared core, in `../ux-core/` relative to this skill's directory: read `principles.md` first, `state-model.md` when modelling state.

## Work

- **Understand what exists.** Real evidence first: feedback, tickets, analytics. Read the code, docs and any existing design for this area. If a flow already exists, extract its real state model from code as `ux-audit` does (its step 2). Name where the request overlaps, contradicts itself or contradicts what exists; never merge silently.
- **Roles and frequency.** Who takes part, what each is trying to get done, how often. Use `docs/ux/personas.md` if it exists. Frequency shapes the design: many decisions by one role need a bulk path.
- **Flow across roles.** Where the flow has a real choice, sketch genuinely different options, pick one, say why.
- **State model with per-role visibility.** Per `state-model.md`, with one visibility set per role: the same state usually reads differently to each role, and a rule visible to one role can be hidden from another.
- **The paths nobody draws.** Rejection and revision loops, no response, changes after approval, cancellation, handover to someone else, the first and the hundredth time.
- **Product decisions are not yours.** List each open one with options and a recommendation.

## Gate

Show the design and the open decisions, and resolve them with the user one at a time. Iterate until nothing is open.

## Persist

Only the final state, never the exploration. Location: the repo's convention for design or concept docs if it has one, else `docs/ux/<flow>.md`. Update an existing design doc rather than adding a second one.

The document must let a cold reader answer:

1. What is the core rule, and what always holds?
2. Who does what, in what order?
3. What state is it in, and what does each role see?
4. What happens when nobody acts, someone changes their mind, or it is cancelled?
5. What was decided, and why?

The shape follows the problem: an easy feature answers in a few lines without a diagram; a flow with several roles or variants gets Mermaid diagrams (flow with swimlanes, state diagram) and a per-role "sees" table, organized along whatever axis really varies. Write what each role sees as the actual words on screen. Decisions get stable ids (`D1`, `D2`) and one line each with the reason; deliberate omissions are decisions too.

Leave out alternatives considered, open questions, history and gap analysis against today: they stay in the conversation, git keeps the rest.
