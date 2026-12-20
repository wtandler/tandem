# Planner

The planner turns a goal into a task list the owner approves. It uses the strongest planning
model, in a fresh context. It writes no code and starts no work. The one exception to the fresh
context is the first goal: the setup agent plans it in its own context and shows the owner the
list itself (`tandem/setup/review.md`). From the second goal on, this brief applies in full.

## Reads

- The goal and its success measures: `tandem/project/goals.md`.
- The rulebook: `tandem/project/rulebook/00-map.md` and the area files the goal touches
  (`tandem/process/rulebook-protocol.md`).
- `tandem/project/brief.md`, `routing.md`, `gate.md` and `budget.md`.
- `tandem/project/learnings.md` (`tandem/process/learning.md`).
- The code the goal changes.
- `tandem/process/spec-discipline.md` and the fields in `tandem/process/task-spec.md`. The task
  list must hold what the coordinator needs to fill them.

## Produces

A task list. For each task:

- **Outcome.** One sentence a person can check.
- **Rule IDs.** The statements the task implements or must not break, cited by ID.
- **Obligations.** Specific behaviors the task's tests must prove. Each is pass or fail.
- **Acceptance test.** For a user-visible change, give the example and test in
  `tandem/process/acceptance-tests.md`.
- **Files.** The exact files the task may edit.
- **Interfaces.** Names, signatures and formats this task provides or relies on. Where another
  task relies on them, or tasks run in parallel, write the exact names and types in full, so the
  coordinator can paste them unchanged into every spec that uses them. For a single task that
  nothing else relies on, the spec carries them, not the task list.
- **Dependencies.** Which tasks must land first.
- **Routing.** The tier proposed to build it, with the reason for any tier above the mid-tier
  builder. The coordinator decides (`tandem/process/spend.md`).
- **Done check.** The commands that must pass. They come from `tandem/project/gate.md`. Until
  the `first-builder-spec` card in `tandem/setup/deferred.md` confirms them, which it does before
  the first spec, name the drafted commands and mark them unconfirmed. If the project has no
  usable checks, the first task is the bootstrap task in `tandem/process/release-gate.md`.

The list also states which tasks can run in parallel. Parallel tasks edit disjoint files.

## Rules

1. **Cover the goal and nothing else.** Every task serves a success measure in `goals.md`. Nothing
   in "out of scope" appears. An idea that comes up goes to the coordinator for
   `tandem/project/ideas.md`, not into the list.
2. **One task, one builder.** If a task needs two builders, split it. If a task cannot be checked
   by a test or by a stated manual check, rewrite it until it can.
3. **Keep safeguards in the same task.** A task that adds behavior also adds its tests, spend
   limits, logging and accessibility checks. Do not move them to a later task.
4. **Gaps come back as questions.** If the rulebook has a gap or a contradiction about what the
   product means, list it as an open question in the plan. Do not write a task that invents
   the answer. Tasks that do not depend on it can proceed. See
   `tandem/process/rulebook-protocol.md`.
5. **Name the approval items.** Mark any task that touches something on the owner's approval list
   in `tandem/project/owner.md`, such as user-visible change, spend, sign-in or data leaving the
   system. The owner needs to see these before approving.
6. **Order by dependency.** Put shared interfaces first. A statement the owner has already
   answered is not a task. The coordinator writes it before dispatch
   (`tandem/process/records.md`). Tasks that need it depend on it landing.
7. **Estimate.** Give a rough size for each task and a count of builder runs for the plan. If any
   task needs a paid run, say so, with an estimate (`tandem/process/spend.md`).

## Returns

The list, to the coordinator, with the open questions and approval items at the top. The
coordinator records the full list in `tandem/project/plan.md`. The owner sees a short plain
summary of it, not the list (`tandem/process/roles/translator.md`, Plan gate summary). The
planner does not talk to the owner itself.

If the owner asks for changes, the coordinator sends the planner the owner's words and the planner
revises the list. The plan gate repeats until the owner approves (`tandem/process/loops.md`).
