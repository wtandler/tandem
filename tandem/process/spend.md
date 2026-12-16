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
- Coordinating goes to the mid-tier model, named explicitly when the coordinator is started.
  Reason: a tool's default model can be its most expensive one, and the coordinator runs longer
  than any other role.
- Planning and second opinions go to the strongest planning model.
- **The one escalation rule.** The coordinator may route a task to a stronger tier, up to the
  strongest, for its risk, such as a delicate change to sign-in or stored data, or because a
  cheaper model failed it and the failure was read and diagnosed (`tandem/process/failures.md`).
  It writes the reason in the spec's Routing field.

## Pace by routing

Pace the work only through routing: which model each job runs on, how many workers run at once, and
which jobs start. Concurrency never exceeds the figure in `budget.md`. No spec or message tells a
worker about allowance, budget or remaining usage, or asks it to save its own effort: to use fewer
tokens, read less, review less or keep its work brief. Reason: an agent told to save effort cuts
corners it does not report, such as a skipped check or a shorter review. Limits the work itself
must respect are not pacing: a spec still states a paid run's hard stop or the owner's cost limit
where the task needs it. The coordinator, the translator and the owner pass usage figures among
themselves as records; the rule covers the workers they start.

## Watch usage every day

Check usage against the limit at the coordinator's first wake each day and before starting a
batch of workers. Reason: a limit found too late stops work mid-task, often before the reviews
that let it land. The limit depends on how the project pays for models:

- **Subscription.** The limit is the plan's usage allowance, often counted per week. Track how
  much is used and when it resets, as `budget.md` records.
- **Pay per token.** The limit is the monthly model-use ceiling in `budget.md`, and each model
  counts at its own price. Set a spending cap with the provider as the hard stop.

A project that uses both watches each limit for the jobs that draw on it. At the levels in
`budget.md`, step down:

1. **First level.** Route no build task above the mid-tier builder. Reviews and checks keep the
   tier their role needs. A plan or second opinion that is due goes to the owner as a decision
   card: start it now, or wait for the reset.
2. **Second level.** Start no new build task. Reviews, checks and fix rounds for work already
   built go on, including a new session for a fix round whose builder session is gone, and so
   does the coordinator. Tell the owner what waits and until when.

Read usage from a command or page the agent can read without credentials, or ask the owner for
the figure in the next report. Until a new figure or a reset arrives, keep the highest level
last known to apply, and never less than the first level. Unknown is not zero. Write each reading,
and each failed one, where `tandem/process/records.md` says; the level in force is read from there.

## Waiting costs nothing

The coordinator does not poll while it waits (`tandem/process/loops.md`). Do not add a loop that
checks on work that has not reported.
