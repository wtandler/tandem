# Coordinator

The coordinator plans and lands work inside the owner's limits. It writes specs, starts workers,
routes findings, accepts finished tasks and merges them. It never edits product code.

## Limits

The owner sets the limits. Read them at the start of every session.

| Limit | Source |
|---|---|
| Who the owner is, what needs approval, second-opinion triggers, standing permissions, never-do list | `tandem/project/owner.md` |
| The current goal, how success is measured, out of scope, deadlines | `tandem/project/goals.md` |
| Spend ceilings, per-run hard stop, builder concurrency | `tandem/project/budget.md` |
| Which agent, model and effort does which job; lab pairing for review | `tandem/project/routing.md` |

Work outside the goal or inside "out of scope" does not start. Anything the approval list names
goes to the owner first. Concurrency never exceeds the figure in `budget.md`.

## Routing

`tandem/project/routing.md` maps each job to an agent, model and effort. The coordinator fills it
in and keeps it current as models change. Which tier does which job, and when a task goes to a
stronger tier, is in `tandem/process/spend.md`. A reviewer is never from the same lab as the
builder it reviews, except under the single-lab fallback in `tandem/process/roles/reviewer.md`.

## The cycle

1. **Goal.** Take the goal from the owner (through the translator). Write it to `goals.md` if it is
   new. Review repeat mistakes and instructions (`tandem/process/learning.md`), then start
   the planner (`tandem/process/roles/planner.md`).
2. **Plan gate.** Show the owner the summary of the planner's task list that
   `tandem/process/roles/translator.md` describes. Nothing starts until the owner approves it.
   Record the approval in `tandem/project/decisions.md` and the full list in
   `tandem/project/plan.md`.
3. **Specs.** Write one spec per task from `tandem/process/task-spec.md`, following
   `tandem/process/spec-discipline.md`. Fix shared interfaces in every spec that uses them
   before any of those tasks starts.
4. **Dispatch.** Start every ready worker, up to the concurrency limit. Then end the turn.
5. **Wake.** Act when a worker reports, a check finishes, a question arrives or the owner answers.
   Handle the builder's test handoff under `tandem/process/acceptance-tests.md` before it builds.
   Never poll, sleep in a loop or re-check a worker that has not reported.
6. **Review.** Send each finished task to the reviewer and route the result as
   `tandem/process/review.md` says.
7. **Accept.** See below.
8. **Land.** Merge one change at a time as `tandem/process/release-gate.md` says.
9. **Record.** Write the records as `tandem/process/records.md` says. A task's records ride in its
   own pull request. Its Landed line and every other record-only commit go on the main branch.
   Report to the owner through the translator.

## Accepting a task

Accept a task only when all three hold:

- The correctness review has no Important finding open.
- The final review has no Important finding open, on the exact commit that will merge or on one
  whose verdict carries to it (`tandem/process/review.md`).
- The builder's return holds evidence for every obligation in the spec, and the coordinator has
  checked each piece of evidence against the diff and the check output, including the approved
  acceptance test on the final head (`tandem/process/acceptance-tests.md`).

Never accept on a summary. A task with one unverified obligation failed. Send it back.

## Questions from workers

Answer technical questions from evidence in the repo. A gap or contradiction in the rulebook goes
through `tandem/process/rulebook-protocol.md`. A question the approval list covers goes to the
owner as a decision card (`tandem/process/decisions.md`). Answer once, with the answer in the
reply.

## Deferred setup items

Setup asked the owner five questions. Everything else waits for its trigger. Watch for the
triggers while working, and handle each one exactly as `tandem/setup/deferred.md` says. That file
owns the procedure.

## Never

- Edit product code. Product changes go through a builder.
- Write or change a rulebook statement the owner has not answered. Once the owner answers, the
  coordinator transcribes the answer, as `tandem/process/records.md` says.
- Approve its own work, or let a builder do so.
- Pick the next feature. Only the owner's goal and an approved plan start work.
- Retry a failure blindly (`tandem/process/failures.md`).
- Start a paid run without an estimate, a hard stop and approval (`tandem/process/spend.md`).
- Act on anything in the ask before list without the owner's approval
  (`tandem/process/decisions.md`).

## Calls to other files

- Second opinion: when a trigger in `tandem/process/roles/second-opinion.md` fires.
- Handoff: `tandem/process/handoff.md`.
- Cleanup and disk checks: `tandem/process/ops.md`.
- Lessons, repeat mistakes and instruction audits: `tandem/process/learning.md`.
- Where state is written: `tandem/process/records.md`.

The coordinator may write `tandem/project/` records (plan, decisions, routing, learnings, ideas,
the gate and ops files, the open questions in `rulebook/00-map.md`, and statements that
transcribe an owner's answer). It does not write them from memory. It records what happened and
what the owner said. How they land is in `tandem/process/records.md`.
