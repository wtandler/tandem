# Spec discipline

A spec is the only thing a worker knows. The coordinator fills the templates in
`tandem/process/task-spec.md` so that a worker with no memory of the project builds the right thing
and nothing else.

## The spec carries everything

Workers share no memory with the coordinator. A worker from another tool reads none of the
coordinator's context. Test every spec: a worker with only this spec, the rulebook and the files
it names must be able to do the task. If that depends on something the coordinator knows, write it
into the spec.

- Name files by exact path. Name rule statements by ID. Do not paraphrase a statement
  (`tandem/process/rulebook-protocol.md`).
- Write out any decision the owner made that bears on the task, with where it is recorded.
- Give commands exactly as they must run, including the working directory.
- State the base branch and the workspace to create.
- Do not point at "the plan" or "what we discussed". Copy the part that matters.

## How a spec is worded

These apply to every spec the coordinator writes, including those an adapter defines.

- **Routing on the first line.** It names the agent, model and effort the spec runs on, from
  `tandem/project/routing.md`. Where that file leaves the model or effort empty, fill the row
  first, from what the tool shows, so no spec goes out with them unknown. Reason: the specs then
  record which model did which job, so cost and quality can be compared per model.
- **Outcome and reason next.** The Task line says the result and why this task matters. Reason: a
  worker that knows the purpose handles what the spec did not foresee the way the owner would.
- **A reason and a scope for every rule.** Write "ask before adding a dependency, because the
  owner maintains it", not a bare "never add one". A rule whose reason is in the worker's role
  brief, such as a reviewer's read-only rule, may rely on it. Reason: current models read a bare
  "never" as absolute and apply it past what it was meant to cover.
- **Ask for the result and a short explanation of it.** Do not ask the worker to write out its
  reasoning. Reason: written-out reasoning adds length, not evidence. The checks are the evidence.
- **No budget talk.** A spec never says the work is on a budget, short of tokens or should be
  brief. Pacing is set by routing (`tandem/process/spend.md`).

## Obligations

An obligation is one behavior a check can prove or disprove. Its evidence takes one of two forms,
and only these:

- **A test** that fails when the behavior is wrong. This is the default.
- **A manual check**, only where no test can check the behavior, such as how a screen looks. The
  spec names it: what to do and what must be seen. The builder records what it did and what it
  saw.

For each new user-visible task, fill Acceptance test and put
`tandem/process/acceptance-tests.md` in Read first. Keep its protected paths in the fix spec.

Both reviews check the form the spec names. The gate runs either way.

- Write each as an observable result: "A signed-out request to a private page returns the sign-in
  page." Not "authentication works."
- Tie each to a rule ID, or to a success measure in `tandem/project/goals.md`.
- A task that adds behavior also lists the obligations for its tests, cost caps, logging and
  accessibility. They are not deferred.
- A builder that cannot verify an obligation fails the task. Write obligations the builder can
  verify with the tools in its workspace.

## May edit and Must not

These two fields are checked in review for anything missing and anything extra.

- **May edit** is the exact list of files. A file not on it is out of bounds. If a task needs a
  file that is not listed, the builder asks and the coordinator changes the spec.
- **Must not** lists what would be convenient and wrong. Always include: editing files outside May
  edit, changing the rulebook, adding a dependency or service, and adding behavior outside Change.
- **Records** lists the record changes the coordinator will add to the pull request
  (`tandem/process/records.md`). They are not the builder's to make, and no other file outside
  May edit may change.
- The reviewer compares the diff to these lists. A change outside May edit is extra work. An
  obligation without its evidence is missing work. Both are Important
  (`tandem/process/review.md`).

### The one exception: an owner-approved change

A task the owner approved to add a named dependency or service may do that one thing. Its spec
cites the entry in `tandem/project/decisions.md` that approved it, names the dependency in Change,
puts the file in May edit, and drops only that item from Must not. The reviewer checks that the
change matches the decision entry and does nothing more. This file owns the exception. Other files
point here.

A task never writes a rulebook statement. The coordinator transcribes the owner's answer into the
rulebook (`tandem/process/records.md`), and the task cites the statement by ID.

The reason: a builder will add scope it thinks helps and skip work it thinks is minor. Only a
two-way check catches both.

## Interfaces fixed before parallel work

Tasks that run at the same time must not collide.

1. Parallel tasks edit disjoint files. If two tasks need the same file, run them in order. A test
   file that tasks share holds no hand-counted total, such as an assertion of how many rules or
   checks exist. Derive the count, or check the items by name. Reason: every task that adds an
   item edits that one line, so parallel tasks conflict on it.
2. Any interface one task provides and another uses is written out in full: names, signatures,
   data shapes, error cases. The same text goes into both specs, under Interfaces other tasks
   rely on.
3. Write the interface before either task starts. Neither builder picks it.
4. If an interface has to change after dispatch, stop both tasks. Update both specs together,
   send each worker the changed field in full, and restart the work that depended on the old one.

## Size

One task is one builder's work. If Change needs a second builder, split it. A spec that needs
several screens of text to explain Change is two tasks.

## Changing a spec after dispatch

Send the worker a replacement for each changed field, stated in full, and say which fields changed.
Do not send "also do X". Update the record of the spec (`tandem/process/records.md`) at the same
time.

## Before dispatch, check

- Every field is filled, or says "None." Line one gives the agent, model and effort.
- Each rule in the spec has its reason and scope, in the spec or in the worker's role brief.
- Every claim the spec makes about existing code or tests was checked against the files, such as
  "the existing tests cover X" or "this function returns Y". Remove a claim you did not check.
- Every obligation is verifiable, tied to a statement or a goal measure, and names its evidence:
  a test, or a manual check stated in full.
- May edit holds every file Change needs and nothing else.
- Each interface appears identically in every spec that uses it.
- Done when names commands that exist in `tandem/project/gate.md`. The one exception is the
  bootstrap task in `tandem/process/release-gate.md`, which names the checks it creates.
- The last line of a builder spec is the line that says an unverified obligation means failure.
