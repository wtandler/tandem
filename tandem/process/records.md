# Records

No state may depend on a context window. Context runs out, workers share no memory with the
coordinator, and a fresh coordinator starts from nothing. Write everything that matters in a
place that outlasts the session. The places already exist. Do not add a tracker, a board, a
spreadsheet or a notes file.

## Where state lives

| State | Where | Written by |
|---|---|---|
| The task spec | A file in the spec folder `tandem/project/ops.md` names, kept whole, as sent. Name it `<task id>-<kind>-<n>.md`, where kind is `build`, `fix`, `review`, `check`, `final` or `second-opinion` and n counts up from 1 for that kind. The pull request names the file. | Coordinator |
| Acceptance baseline | The coordinator's approval reply kept with the task spec, with the change ID, commit and paths from `tandem/process/acceptance-tests.md`. | Coordinator |
| The work | The task's branch and its commits. A commit message says what changed and cites the task and the rule IDs. | Builder |
| Obligations and evidence | The pull request body: the builder's return block. | Builder |
| Departures from Guidance | The pull request body (`tandem/process/rulebook-protocol.md`). | Builder |
| Review results | The pull request, in the record `tandem/process/review.md` defines. | Coordinator, copied from the reviewer's return |
| Gate results | The pull request or release record, with the exact commit. | Coordinator |
| Failure diagnoses | The pull request or release record (`tandem/process/failures.md`). | Whoever diagnosed |
| Approved task lists, what has landed, follow-ups, actual spend, release outcomes | `tandem/project/plan.md` | Coordinator |
| Owner answers | `tandem/project/decisions.md` (`tandem/process/decisions.md`) | Coordinator |
| Open rulebook questions | `tandem/project/rulebook/00-map.md` | Coordinator |
| Dated lessons | `tandem/project/learnings.md` (`tandem/process/learning.md`) | Coordinator |
| Things the owner floated | `tandem/project/ideas.md` | Coordinator |
| Departures from the process | `tandem/project/overrides.md` | Coordinator, with the owner's reason |
| Gate commands and the known-gaps baseline | `tandem/project/gate.md` | Coordinator, baseline entries only on the owner's decision |
| A snapshot for the next coordinator | A handoff file outside the repository (`tandem/process/handoff.md`) | Coordinator |
| Usage readings | `usage.md` in the handoff folder `tandem/project/ops.md` names: one line per reading, with its time, the figure or "unreadable", and the level in force (`tandem/process/spend.md`). Add lines; do not rewrite. | Coordinator |

## Rules

- **Write it when it happens.** Record a result, an answer or a decision as it occurs, not at the
  end of the session and not from memory. The coordinator records what happened and what the
  owner said.
- **One place per fact.** State a fact where the table puts it. Other files link to it. A fact
  copied into two places gets changed in one of them.
- **The orchestrator's records are not the only copy.** An orchestrator keeps task and message
  records. Anything the project needs after the run, such as an answer, a result or a spec, must
  also be in the places above.
- **A worker's record is its return.** A worker writes what it did into its return block and the
  pull request. The coordinator never accepts on a worker's summary alone
  (`tandem/process/roles/coordinator.md`).
- **Records land without a loop.** Each change under `tandem/project/` takes one of three paths.
  1. **Task records** ride in that task's pull request: the record changes its spec's Records
     field lists, such as its follow-ups or its lesson. The coordinator commits them to the task
     branch after the correctness review has no Important open and before the final review,
     which checks them against that field (`tandem/process/review.md`).
  2. **Record-only commits** hold records that belong to no task, and only these: new entries in
     `decisions.md` and the completion of their Written to line; approved task lists, status
     lines and Landed lines in `plan.md`; handoff pointers; new open questions in
     `rulebook/00-map.md`; changes to `routing.md`; and the writing of an owner's answer into its
     project file, where the card stated the exact value or text, or the owner's reply gave it
     (a card that says "floor 5 GB, workspaces in this folder" is approved with its answer). Such
     a write cites its decision entry, and a rulebook statement written this way updates the
     census in `rulebook/00-map.md` in the same commit. Nothing else may be in one.
  3. **Every other change** is one the owner has not seen in that exact form, such as rulebook
     statement text drafted after the answer, or a change to `budget.md`, `gate.md`, `owner.md`
     or `overrides.md` that the card did not state. The coordinator writes it and shows the owner
     the diff, once. It lands only on the owner's OK, recorded in `decisions.md`. A statement the
     owner has answered is transcribed by the coordinator, never by a builder task.
- **Record-only commits land on the main branch directly.** They never wait for a merge approval.
  Before each one, the coordinator confirms every change is on the list in path 2. It never
  reports a record-only commit as reviewed. With no Git host, it commits on the main branch.
  Where branch protection blocks direct pushes, each goes through its own pull request, which the
  coordinator merges itself once the required check passes, marked record-only
  (`tandem/process/enforcement.md`). The owner can read every one in the history.
- **Which records keep earlier results.** This file owns the line. Landing without a second
  approval and keeping review and gate results are separate questions.
  - **Records that change acceptance**: a record-only commit that changes a rulebook statement,
    a command in `gate.md`, or anything else a task's spec cites for acceptance. It carries no
    result forward. Each open task whose spec cites the changed statement or runs the changed
    command gets its spec updated (`tandem/process/spec-discipline.md`), the affected review
    again (a correctness round and a final review run) and the gate again. A release after it
    runs the gate as changed.
  - **Every other record-only commit**, such as entries in `decisions.md`, lines in `plan.md`,
    handoff pointers, open questions and `routing.md`, cannot affect product behavior or
    acceptance. It keeps the review verdicts and gate result of the most recent commit that has
    valid results, only when every commit between that commit and the new head is a record-only
    commit of this kind, one that cannot affect product behavior or acceptance. Otherwise, the
    rules for records that change acceptance, or "Commits after review" in
    `tandem/process/review.md` for any other commit, apply.
  A commit that is not record-only follows "Commits after review" in `tandem/process/review.md`.
- **Landed lines come after the merge.** The coordinator writes a task's Landed line in `plan.md`
  in a record-only commit after the merge, naming the merge commit. Never on the task's branch.
- **Evidence stays.** Review records, gate output, specs and paid-run output are not cleaned up
  (`tandem/process/ops.md`).
- **The handoff is a snapshot.** It points to the records. It does not replace them.

## A project with no Git host

Where `git remote -v` shows no host (`tandem/project/brief.md`), there is no pull request.
Builders work on local branches and commit there. Where this file or another names the pull
request, use these instead:

- Each worker's return and each review record is saved in the spec folder as it arrives, next to
  its spec, named after the spec with `-return` added. Gate output for a commit goes in the same
  folder as `<task id>-gate-<n>.md`, with the full commit ID. These files are the pull request.
- Before merge, the coordinator shows the owner those files and the gate result when it asks for
  the merge.
- A merge is local, into the main branch, with `git merge --no-ff <checked commit ID>`, after
  the release gate, recorded review and landing check (`tandem/process/acceptance-tests.md`).
  The merge commit message holds what the pull request body would: the spec file name, the
  return block, departures from Guidance, the review records and the gate result.
- The owner is the merge step for task branches. The coordinator merges only when the owner says
  so for that change, or the owner merges, as the `first-merge` card in
  `tandem/setup/deferred.md` sets.
- Record-only commits go straight onto the main branch, with no branch and no approval (above).

## Choosing a place

When a piece of state does not fit a row, pick the existing place closest to it and say so in
the pull request. If it is state about the work, use the pull request. If it is state about the
project's direction, use `plan.md`. If it is a rule, it is a lesson
(`tandem/process/learning.md`) or a rulebook statement (`tandem/process/rulebook-protocol.md`).
Do not start a new file. Spec files, with the return and gate files a project with no Git host
keeps beside them, handoff files and the usage file are the only files the process adds, in the
folders `tandem/project/ops.md` names.
