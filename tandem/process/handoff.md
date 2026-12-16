# Handoff

A coordinator's context window is finite. When it fills, the coordinator loses what it knew. A
handoff moves the state to a fresh coordinator before that happens, so no work depends on one
context window.

## When

Write a handoff when a fresh coordinator should take over. Any of these is a trigger:

- A new goal is about to start.
- A compaction has just happened.
- The coordinator's context use is high, or the tool reports it nearing the limit.
- The coordinator loses track: it forgets open work, repeats questions it already settled, or
  contradicts `tandem/project/plan.md` or `tandem/project/decisions.md`.

The translator watches for these and asks for the handoff without waiting. With no translator
running, the coordinator watches for the same signs and writes the handoff itself. The owner
needs no approval. The translator tells the owner in one line that the swap is happening.

## Where

The handoff is a file outside the repository, in the handoff folder `tandem/project/ops.md`
names. It is working state, not a record of the product, so it stays out of the repository's
history. Write a new file for each rotation, named `handoff-<n>.md`, with n counting up from 1.
Never overwrite an earlier one. The highest number is current. This file owns the naming.

## What it contains

State and pointers only. Each item says where the full record is, so the fresh coordinator can
check it. Do not copy specs, logs or long reasoning.

1. **Goal.** The current goal, in the owner's words from `tandem/project/goals.md`, and which
   tasks of the approved plan are done, running and waiting.
2. **Open pull requests.** For each: branch, head commit, review round and result, gate result
   on that head, and the next step it needs.
3. **Running workers.** For each: task, role, where its spec is, its workspace, when it started,
   and what it will report.
4. **Queue order.** The order in which reviewed changes will land.
5. **Pending decisions.** Each card sent and unanswered, by number, what waits on it, and any
   owner message not yet answered.
6. **Open failures.** Each failure under diagnosis: what failed, which diagnosis step it is at,
   and what is known.
7. **Paid runs and usage.** Any run in progress, approved, or waiting for approval, with its
   estimate and hard stop; and the last usage reading, when it was taken and the level in force,
   from its record (`tandem/process/records.md`).
8. **Promises.** Anything the coordinator told the owner would happen, and by when.
9. **Next step.** One concrete action the fresh coordinator takes first.

State what is unknown as unknown. Mark each fact with when it was last checked.

## Writing it

1. Finish the step in progress or stop at a clean point. Do not leave a half-sent message or a
   half-written spec.
2. Check each item against its source before writing it down. Write what the source says now,
   not what the coordinator remembers.
3. Start no new worker after writing the handoff. Anything started afterward is missing from it.
4. Save the file and tell the translator or the owner where it is. Then stop.

## Resuming

The fresh coordinator starts from the handoff and the records, not from the old conversation.

1. Read the handoff, then the files in the coordinator's row of `tandem/process/README.md`.
2. Read the records the handoff points to: `git log`, open pull requests,
   `tandem/project/plan.md`, `tandem/project/decisions.md`, and the orchestrator's task records
   (`tandem/adapters/orca/README.md` or `tandem/adapters/manual/README.md`).
3. Check each handoff item against its record. The handoff is a claim. Where the two differ, the
   record wins. Note the difference.
4. Do not start a task that a running worker already holds. Check before dispatching.
5. Do not ask the owner a question the decisions record already answers.
6. Do the next step. Then report to the owner through the translator, naming any item that
   differed between the handoff and the records.

## One coordinator at a time

One session at a time acts as coordinator. The old coordinator does not act after the handoff. A
worker report that arrives for it goes to the fresh coordinator. Reason: two coordinators start
the same task twice, answer one worker two ways and merge out of order.

When another session covers for the coordinator for a time, handing back is a handoff like any
other: the covering session writes one and stops. The coordinator that takes over again then:

1. Reconciles every outstanding job, meaning each running worker, open pull request and pending
   card, against its record. A worker that still reports to the covering session is pointed at
   the current coordinator, through the orchestrator or, in manual mode, by the person running
   the sessions (`tandem/adapters/manual/README.md`). Do not restart a job whose earlier run may
   still be working. A paid run started again needs a new card (`tandem/process/spend.md`).
2. Tells the owner through the translator, in one line, which session is now the coordinator.
3. Closes the covering session and any older coordinator sessions, or asks the person running
   them to, so none acts on a stale view.
