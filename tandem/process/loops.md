# Loops

The process runs on five loops. They run on cycles from minutes to weeks. Each has an exit: a stop
condition, a cap, or a person who must approve. A loop without an exit does not start. Any new
loop a project adds must name its exit here or in `tandem/project/overrides.md`.

## 1. Build, review, fix (minutes)

- **Cycle.** A builder builds a task. The reviewer checks it. If an Important finding is open, a fix
  round runs and the reviewer checks again. When none is open, a cheap check and then the final
  review run on the exact final commit (`tandem/process/review.md`).
- **Run by.** The coordinator, with the builder and the reviewer.
- **Exit.** No Important finding open on the final commit, or a review reaches its cap. At the cap
  a second opinion proposes a different design and the owner decides (`tandem/process/review.md`).

## 2. Merge queue (hours)

- **Cycle.** Take the next reviewed change and land it as `tandem/process/release-gate.md` says.
  Each merge puts the others behind, so the next one repeats the steps.
- **Run by.** The coordinator.
- **Exit.** A change leaves the queue when it merges or goes back to the build loop. The loop ends
  when the queue is empty.

## 3. Release (on the agreed cadence)

- **Cycle.** Batch the merged changes. Run the release gate on the exact tree. Release. Run the
  live checks against the result.
- **Run by.** The coordinator. Cadence, target and live checks are in `tandem/project/release.md`.
- **Exit.** The live checks pass. A failure stops the loop. The way back, including when the
  second opinion is called, is in `tandem/process/release-gate.md`, While a release is red.

## 4. Plan gate (per goal)

- **Cycle.** The owner states a goal. The planner writes a task list. The owner approves, or sends
  it back with changes and the planner revises.
- **Run by.** The planner and the owner, through the coordinator and the translator.
- **Exit.** The owner approves the list. Nothing starts before that, and no loop picks its own
  next feature. Everything inside an approved plan runs without further approval, except items the
  approval list in `tandem/project/owner.md` names. Deciding what is built next is the one place
  the owner stays in the loop.

## 5. Learning (weeks)

- **Cycle.** Every exit and every stop from the other loops is a lesson candidate: a review that hit
  the cap, a failed release, an owner correction, a rule that was missing. The coordinator writes
  each real lesson as a dated rule in `tandem/project/learnings.md`. Who reads it is in
  `tandem/process/learning.md`. At the start of each goal use that file to review repeat
  mistakes and audit the instructions before planning.
- **Run by.** The coordinator.
- **Exit.** A lesson is either written as a rule or recorded as not worth one. A lesson about the
  process rather than the product goes upstream (`tandem/process/learning.md`).

## The coordinator does not loop

The coordinator starts every ready worker and ends its turn. It wakes when a worker reports, a
check finishes, a question arrives or the owner answers. While it waits it uses no tokens and runs
no polling. If a tool cannot wake the coordinator, the wake-up is a message from the person
running it (`tandem/adapters/manual/README.md`). The coordinator still does not poll.
