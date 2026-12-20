# Release gate

The gate is the verifier (`tandem/process/roles/gate.md`). This file owns its two tiers and the
rules for landing and releasing work. The commands, the environment they need, where CI runs and
the known-gaps baseline are in `tandem/project/gate.md`.

## The two tiers

| Tier | Runs | What it covers |
|---|---|---|
| Fast check | On every task, before review | The checks that finish quickly and catch most defects. The builder runs it in its workspace. |
| Release gate | On the exact tree that will merge or ship | Every check the project has. Nothing is left out for speed. |

The coordinator runs both once on a clean tree before the first builder spec is written and records
the result and the duration in `tandem/project/gate.md`. A builder spec's Done when names these
commands.

**No usable checks yet.** A project with none gets a bootstrap task first, through the plan
gate. Its spec names the checks it creates as its Done when, and it lands when those checks
pass on its exact head. The gate is in force from the next task.

## Rules of the release gate

1. **Fresh on the exact tree.** Run it on the tree that will merge or ship. A result is reused only
   for identical content: the same commit, a commit with the same tree, or a commit whose only
   additions are records that keep earlier results (`tandem/process/records.md`). A result from
   an earlier commit, a nearby branch or "the same change before the rebase" is not a result.
2. **A skipped check is a failed check.** A check that did not run, ran against different code,
   timed out or reported nothing fails. If the gate runs in parts, a missing part fails the whole
   run. Report skipped checks as failed, never as passed.
3. **CI runs the same commands as a working copy.** There is no CI-only path and no local-only
   path. Whatever CI needs that a working copy lacks goes into the environment section of
   `tandem/project/gate.md`, so anyone can reproduce a CI result by running the same commands.
4. **The known-gaps baseline only shrinks.** The baseline lists checks that fail for causes the
   owner accepted. The owner sets it once, at the first gate run that fails on things the change
   did not cause (`tandem/setup/deferred.md`). After that it only shrinks: a change that fixes a
   listed check removes its entry in the same change. A later entry is an exception the owner
   grants by decision card (`tandem/process/decisions.md`), recorded in
   `tandem/project/decisions.md`. It is never routine. No agent adds an entry, and no failure the
   change caused is offered as one. Each entry names the check, the cause, the user impact and
   what would remove it. The release gate command, or a wrapper around it, reports pass when every
   check passes except the listed entries, and fails on any new failure or any missing check.
5. **Nobody overrules a red result.** A model may read a failure and propose a fix. It does not
   mark the result green (`tandem/process/roles/gate.md`).

## Landing one change at a time

A merge changes the base branch, so every other waiting change is now behind it. Land changes one
at a time.

1. Take the next change whose final review is recorded (`tandem/process/roles/final-review.md`).
2. Update its branch from the base branch. A clean update keeps both review verdicts; a conflict
   resolution or any edit needs review (`tandem/process/review.md`).
3. Run the release gate on the updated head. The update is a new commit, so the earlier gate
   result no longer matches it.
4. Confirm the required check is green on that exact head and the review record names
   that same head, or a commit below it whose results carry to it (`tandem/process/records.md`).
5. Run the landing check in `tandem/process/acceptance-tests.md`, even when earlier verdicts
   or gate results carry forward. Merge that exact head only if it passes.
6. Update the next change and repeat.

If a change fails after its update, it leaves the queue and goes back to the build loop
(`tandem/process/loops.md`). The change behind it moves up.

## Queue preflight

Before pushing, look at what CI already has queued and which pending changes touch the same
files. Then:

- Keep locked changes separate as `tandem/process/acceptance-tests.md` requires.
  Batch other compatible work into one final candidate. Keep intermediate branches as drafts so they
  do not each start a full run.
- Cancel only redundant runs of your own work, such as a run for a commit you have since
  replaced.
- Never cancel the only verification of a commit.
- Do not push an empty commit to start another run. That is a retry
  (`tandem/process/failures.md`).

## Releasing

- **Batch.** Do not release on every merge. Release on the cadence in `tandem/project/release.md`.
  Until a cadence is agreed, no release happens without the owner.
- **Run the release gate** on the exact tree to be released, then release that tree. If anything
  merges in between other than records that keep earlier results, run the gate again.
- **Run the live checks** from `tandem/project/release.md` against the result. The release is done
  when they pass.
- **Rollback.** A failure that reached users follows the rollback in `release.md` first. Read the
  failure after the users are safe.

## While a release is red

A red release stops the release loop (`tandem/process/loops.md`).

1. Read the failed step and its full response (`tandem/process/failures.md`). Do not retry
   first.
2. Call a second opinion. Every release failure goes to it once step 1 is done
   (`tandem/process/roles/second-opinion.md`).
3. If the second opinion diagnoses a transient (evidence that the cause was outside the change and
   has ended), that diagnosis allows one repeat of the release on the same tree with no code
   change. The repeat runs the release gate again on that tree and counts only if the gate passes.
   A repeat that fails goes back to step 1, and no second repeat follows.
   Otherwise the owner decides from the second opinion's plan.
4. Fix forward. The fix is a new change with its own review, landed on the usual rules. Do not
   revert and rerun in the hope that the result changes.
5. While the release is red, land only changes that fix the failure. Other reviewed changes wait
   in the queue.
6. Run the release again only after the fix has merged and the gate is green on the tree to ship.
   Do it at once, without waiting for the next scheduled run: by hand, to the same target, where
   `tandem/project/release.md` allows a release outside the schedule; otherwise by asking the
   owner for it by decision card. Reason: step 5 holds every other merge while the release is
   red, so waiting for the next scheduled run, such as the next night's, holds the queue until
   then.

## Guidance: rehearse go-live on a practice copy

Guidance. Before the first release that users can reach, write the go-live steps down and run them
end to end on a practice copy of the target. Keep the steps that need a person short and one-time.
Record what the rehearsal found. Repeat the rehearsal when the target or the method changes. A
project may set this aside where its deploy has no steps beyond the release itself.

## When the gate itself is wrong

A check that cannot fail, or a command that does not run what its name says, is a defect in the
gate. Fix it as a task. Until the fix merges, the result stands as reported
(`tandem/process/roles/gate.md`).
