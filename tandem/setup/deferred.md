# Deferred items

Setup asks five questions (`tandem/setup/must-ask.md`). Every other item waits here until it is
first needed.

## How a deferred item works

- In the project files, a deferred item shows its default followed by a marker:
  `<!-- ASK WHEN: <trigger-id> -->`. Each trigger-id has one heading below.
- Until the trigger fires, the default applies. Each default is the safe choice: no deploy, no
  task merge without the owner, no paid run.
- The coordinator checks for triggers at events it already handles: dispatching a worker,
  writing a builder spec, merging, releasing, deploying, reporting, and starting a heavy job.
- When a trigger fires, the coordinator sends one decision card (`tandem/process/decisions.md`),
  built from the question and options below with this project's details filled in. Each option
  states the exact value or text it would write. The work that needs the answer waits. Other
  work goes on.
- The coordinator records the answer word for word, dated, in `tandem/project/decisions.md`. Then
  it writes the answer into the file named, replaces the default, removes the marker and adds
  `<!-- from: tandem/project/decisions.md -->`. A write the card or the reply stated exactly is a
  record-only commit; anything else is shown to the owner once (`tandem/process/records.md`).
- Where an entry says evidence can settle the item, the coordinator records what it found the
  same way and sends no card. `first-report` sends no card either; its entry says why.
- A trigger that can fire more than once (`paid-run`, `rulebook-gap`) raises a new card each
  time. Its marker stays.

## Triggers

### first-dispatch-routing
- Trigger: before the first worker is dispatched. The coordinator decides the routing from the
  installed CLIs in `tandem/project/routing.md` and the limits in `tandem/project/budget.md`,
  fills the job table and sends no card. It never reads credentials or account settings. With
  one lab, it uses the fallback in `tandem/process/roles/reviewer.md`; `routing.md` already labels
  it, and the owner saw that label at the setup review. A card goes out only when two readings of
  those files conflict, for example when the only second-lab agent needs spend `budget.md` does
  not clearly allow.
- Default until then: use what is installed. The coordinator routes each job by tier.
- Card: "Routing can follow `<reading A>` or `<reading B>`, and the project files do not say
  which. Which holds?" Options: each reading, with the job table it gives and what it costs.
- Fills: `tandem/project/routing.md`.

### first-dispatch-orchestrator
- Trigger: before the first worker is dispatched, only if `tandem/project/routing.md` records no
  orchestrator that has an adapter in `tandem/adapters/`. Setup records the one it found.
- Default until then: the orchestrator setup found, through its adapter; if none, run workers by
  hand (`tandem/adapters/manual/README.md`).
- Card: "No supported orchestrator is installed. Run workers by hand, or set up Orca?" Options:
  by hand; set up Orca (`tandem/adapters/orca/README.md`).
- Fills: `tandem/project/routing.md`.

### first-builder-spec
- Trigger: before the first builder spec is written, because its done check names the gate
  commands. The coordinator first runs the fast check and the release gate once on a clean tree
  and records each result and how long it took.
- Default until then: the commands drafted from the repository.
- Card: "The fast check is `<command>` (<result>, <time>). The release gate is `<command>`
  (<result>, <time>). Use these?" Options: use them; change them (name the change); no usable
  gate yet, so a bootstrap task builds one first (`tandem/process/release-gate.md`). If the
  repository has no check to run, the card says so and offers only the bootstrap task.
- Fills: `tandem/project/gate.md`.

### first-merge
- Trigger: before the first task merge. The setup merge and record-only commits are not task
  merges and never fire it (`tandem/process/records.md`).
- Default until then: no task merge without the owner.
- Card: "Merges need a required check and branch protection before agents can merge on their
  own. Set them up now?" Options: set up now, using the owner actions written from
  `tandem/process/enforcement.md`; not yet, and every task merge waits for the owner.
- With no Git host (`tandem/project/brief.md`), nothing can block a merge, so the card makes the
  owner the merge step instead: "This project has no Git host, so no setting can stop a merge
  that skipped its review or gate. You approve each task merge." Options: the coordinator merges
  each task locally when you say so, after showing you its review record and gate result; or you
  merge each task yourself. How work lands without a host is in `tandem/process/records.md`.
- Fills: `tandem/project/gate.md`, with the steps from `tandem/process/enforcement.md` listed as
  owner actions, or the merge step the owner picked.

### first-unrelated-gate-failure
- Trigger: the first time the release gate fails on something the change did not cause.
- Default until then: the known-gaps baseline is empty.
- Card: "The release gate fails on `<checks>`, which this change did not cause. Set the
  known-gaps baseline to these checks?" Options: set it, and propose a task to fix each one and a
  task that makes the gate command read the baseline; fix them first and hold every release until
  then. The rules for the baseline are in `tandem/process/release-gate.md`.
- Fills: `tandem/project/gate.md`.

### first-deploy-task
- Trigger: when a plan first includes a release or deploy task.
- Default until then: no deploys.
- Card: "This plan includes a deploy. Where does it deploy, how, and who may start it?" Options:
  the target and method found in the repository, started only by the owner; the same, started by
  the coordinator on the agreed cadence; a different target (name it).
- Fills: `tandem/project/release.md`.

### first-release
- Trigger: before the first release.
- Default until then: releases are batched, and none goes out without the owner.
- Card: "How often should releases go out, and which live checks must pass after each one?"
  Options: batched on a schedule (name it) with the drafted live checks; every release waits for
  the owner.
- Fills: `tandem/project/release.md`.

### first-user-facing-deploy
- Trigger: before the first deploy anywhere a user can reach.
- Default until then: no rollback exists. It is recorded as a gap and proposed as a task.
- Card: "There is no rollback for `<target>`. Build one before this deploy?" Options: build it
  first; deploy without it and keep the gap recorded.
- Fills: `tandem/project/release.md`.

### second-workspace-or-heavy-job
- Trigger: before a second workspace exists at the same time, or before the first heavy job.
- Default until then: workspaces go in a folder next to the repository. The free-disk floor is
  20 GB or 10% of the disk, whichever is smaller.
- Card: "Workspaces, specs and handoffs will go in `<folder>`, and heavy jobs stop below `<floor>`
  free. Keep this?" Options: keep; change the folder (name it); change the floor (name it).
- Fills: `tandem/project/ops.md`.

### first-report
- Trigger: the owner asks to change how or where reports reach them. The first report after
  setup ends with one line: "You can change how and where these reports reach you." It needs no
  answer. The setup review summary and the first task list are not reports.
- Default until then: short, the owner's action first, sent after each task lands and when a
  decision is waiting.
- Card: none. The owner's request is the answer. Record it and write it as above.
- Fills: `tandem/project/owner.md`.

### rulebook-gap
- Trigger: a planner, builder or reviewer finds a gap or a contradiction in the rulebook
  (`tandem/process/rulebook-protocol.md`).
- Default until then: nothing is invented. The work that needs the answer waits.
- Card: "The rulebook does not say `<case>`, and task `<task>` needs it. Which rule holds?"
  Options: each reading, with what it would build and the exact statement it would add; leave
  it open and the task waits.
- Fills: the open questions in `tandem/project/rulebook/00-map.md`, then the statement. The
  coordinator writes the statement from the owner's answer (`tandem/process/rulebook-protocol.md`).
  It is not a builder task. A case an earlier answer settles by plain extension fires no card.

### paid-run
- Trigger: before each paid run: an evaluation, a load test, a batch job, or anything else billed
  per use (`tandem/process/spend.md`).
- Default until then: not run.
- Card: "Run `<what>`, estimated `<cost>`, with a hard stop at `<cap>`?" Options: run it; do not
  run it; run it with a different cap.
- Fills: `tandem/project/decisions.md`.
