# Routing

Which agent, model and effort does each job. The coordinator fills this file and keeps it current
as models change. No other project file names a model. The roles are in `tandem/process/roles/`.

## Installed at setup

<!-- DRAFT: each coding-agent CLI found, its version and the lab behind it, from command -v and version output; never read credentials -->

## Orchestrator

<!-- DRAFT: the orchestrator found and its version, from command -v and version output; if none, "None found." -->

How workers run: through the orchestrator above, with its adapter in `tandem/adapters/`. If none
was found, or it has no adapter, by hand (`tandem/adapters/manual/README.md`).
<!-- ASK WHEN: first-dispatch-orchestrator -->

## Jobs

| Job | Tier | Agent | Model | Effort |
|---|---|---|---|---|
| Coordinator | mid-tier, named explicitly at start (`tandem/process/spend.md`) | | | |
| Planner | strongest planning model | | | |
| Builder | mid-tier builder; cheap mechanical model for mechanical tasks; a stronger tier by task risk (`tandem/process/spend.md`) | | | |
| Reviewer | a model from a different lab than the builder, or the single-lab fallback in `tandem/process/roles/reviewer.md` | | | |
| Final review | as `tandem/process/roles/final-review.md` sets | | | |
| Check before final review | cheap mechanical model, from a different lab than the builder; with one lab, as `tandem/process/review.md` says, labelled weaker | | | |
| Second opinion | a fresh model with no part in the failing approach | | | |
| Translator | mid-tier | | | |

The coordinator runs on whatever model the owner starts it with. Nothing in the process selects
or checks it. Start it with the model named explicitly, not the tool's default, which can be its
most expensive model, and record the model in its row.

Default until filled: the coordinator routes each job by tier from what is installed.
<!-- ASK WHEN: first-dispatch-routing -->

## Review pairing

<!-- DRAFT: builder lab and reviewer lab, from the CLIs found above; if only one lab is found, say so and write "Single-lab fallback, weaker than cross-lab review" with the reviewer the fallback in tandem/process/roles/reviewer.md picks -->
