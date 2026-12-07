# Spend

Money is a limit the owner sets. Agents work inside it.

## Limits

`tandem/project/budget.md` holds the limits: the monthly ceilings, the most one paid run may spend
before it stops itself, and the builder concurrency. Read it before any spend decision. A limit
is raised only by the owner, through a decision card (`tandem/process/decisions.md`), and the new
figure is written into `budget.md`.

## What a paid run is

A paid run is any run that costs money per use beyond a flat subscription: an evaluation, a load
test, a batch job, calls to a paid API, cloud capacity started for a test. If you cannot tell
whether a run costs money, treat it as paid until you know.

## Every paid run needs three things

1. **An estimate.** The expected cost before the run, with its working: units, rate and
   assumptions. An estimate of "small" is not an estimate.
2. **A hard stop.** A limit that ends the run when spend reaches it, set in the system that bills
   for it: a spending cap, a budget limit, or a maximum number of calls the run cannot exceed.
   An agent's promise to watch the cost is not a hard stop.
3. **The owner's approval.** A paid run is a deferred item (`tandem/setup/deferred.md`). Before
   each run, send one decision card with the estimate and the hard stop. Without an approval the
   run does not start.

## Rules

- **Approval covers one run.** A second run, including a rerun after a fix at the same cap,
  needs a new card. The card says what changed.
- **The per-run cap is a ceiling.** A run whose estimate is above the per-run figure in
  `budget.md` does not start, even with approval, until the owner raises that figure.
- **The monthly ceiling is checked first.** The period is the calendar month unless `budget.md`
  says otherwise. Before starting a paid run, add up: its own hard stop, counted once; the hard
  stops of the other runs approved or running in the period; and the actual spend of runs that
  ended in the period. When a run ends, its actual spend replaces its hard stop in the total. If
  the total passes the monthly ceiling, ask the owner.
- **A run that reaches its hard stop stays stopped.** Keep the partial output, report it, and
  do not extend the cap on the spot. Diagnose from the output the run already produced. Reading it
  costs nothing (`tandem/process/failures.md`).
- **Unknown is not zero.** If actual spend cannot be read, report it as unknown and count the
  full hard stop against the ceiling until it can be read.
- **Record it.** The approved card, with its estimate and hard stop, is in
  `tandem/project/decisions.md`. After the run, write the actual spend next to the task in
  `tandem/project/plan.md` (`tandem/process/records.md`).
- **Add the cap in the same task.** A task that adds a call to a paid service also adds that
  call's cost cap (`tandem/process/spec-discipline.md`).

## Plans that include a paid run

The planner states each paid run in the task list with its estimate (`tandem/process/roles/planner.md`).
Approving the plan does not approve the run. The card comes before the run.

## Tiers and routing

Routing is the coordinator's call within the budget. `tandem/project/routing.md` maps jobs to
tiers. Start from the cheapest tier that does the job.

- Mechanical work, such as moving files, formatting and narrow edits, goes to the cheap
  mechanical model.
- Building from a clear spec goes to the mid-tier builder.
- Planning and second opinions go to the strongest planning model.
- **The one escalation rule.** The coordinator may route a task to a stronger tier, up to the
  strongest, for its risk, such as a delicate change to sign-in or stored data, or because a
  cheaper model failed it and the failure was read and diagnosed (`tandem/process/failures.md`).
  It writes the reason in the spec's Routing field.

Usage limits on a subscription are a cost too. Concurrency never exceeds the figure in
`budget.md`.

## Waiting costs nothing

The coordinator does not poll while it waits (`tandem/process/loops.md`). Do not add a loop that
checks on work that has not reported.
