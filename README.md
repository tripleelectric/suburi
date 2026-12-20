# suburi

Personal agentic work framework, shipped as a Claude Code plugin.

You talk to one session per project, the **firstmate**. It routes work to **crewmates**: full `claude`
sessions in persistent [herdr-core](https://herdr.dev) (`hc`) terminals, each running a work skill.
Crewmates report gates back to the firstmate, which asks you. You can open any crewmate in Herdr and
take it over by typing; say "back to firstmate" to hand it back.

## Skills

| Skill | Invoked by | Does |
|---|---|---|
| `/suburi:firstmate` | you (`fmate`) | thin liaison: route, relay gates, board. Never codes or orchestrates |
| `suburi:crewmate` | agents only | contract for firstmate's children: `hc send` reporting, autonomy, human takeover |
| `/suburi:orchestrator` | you or firstmate | drives a patch: several worker subagents in worktrees, merge queue |
| `/suburi:land` | you or firstmate | one change idea to merged PR, with optional gates |
| `/suburi:recap` | you | what this session was about, shipped, left open or still running; changes nothing |
| `/suburi:grill-me` | you or orchestrator | interview until a plan has no open decisions |
| `/suburi:ux-design` | you | design a flow end to end before building; persists final design and main decisions |
| `/suburi:ux-build` | you | design and build a feature with deliberate UX, verified by walking it as a user |
| `/suburi:ux-audit` | you | ranked UX findings for an app, area or diff; changes nothing |

`skills/ux-core/` holds the principles, anti-patterns, state-model template and critic protocol the UX skills read.

## How the pieces talk

```
you ── fmate ─► firstmate (hc terminal)
                 │ hc run --bg --outlive-parent  claude "/suburi:orchestrator <req> ... load suburi:crewmate"
                 ▼
              crewmate (hc terminal, parent = firstmate) ── subagents in worktrees
                 │ hc send <parent> 'orch-x GATE plan: ... | options | rec'
                 ▼
              firstmate asks you, then: hc send orch-x "<answer>"
```

hc records `parent` on each terminal, holds messages while someone is typing, and Herdr shows children
under their parent.

## Install

Requires Claude Code, herdr-core (`hc`), `gh`.

```sh
claude plugin marketplace add tripleelectric/suburi
claude plugin install suburi@suburi
ln -sfn ~/.claude/plugins/marketplaces/suburi/bin/fmate ~/.local/bin/fmate
```

Then turn on auto-update once: `/plugin` > Marketplaces > suburi > enable auto-update. New commits
on `main` are fetched after each session start and load in the next session (or `/reload-plugins`).
`plugin.json` has no `version` on purpose: every commit counts as a new version.

For development, add the marketplace from a local clone instead (`claude plugin marketplace add
~/Projects/suburi`); it loads the working tree in place at every session start.

Suggested permission allow rules (user `settings.json`): `Bash(hc ls:*)`, `Bash(hc get:*)`,
`Bash(hc read:*)`, `Bash(hc send:*)`, `Bash(hc wait:*)`, `Bash(hc run --bg:*)`.

## Use

```sh
cd ~/code/some-repo
fmate                    # start or reattach this project's firstmate
```
