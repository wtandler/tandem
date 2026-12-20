# Task specs for Orca

Use the templates in `tandem/process/task-spec.md`. That file owns the fields and what each one
means. `tandem/process/spec-discipline.md` says how to fill them. Three fields depend on the
orchestrator: Workspace, Return and the ask command at the end of Ask instead of guessing when.
This file gives their Orca text, and repeats May run in the review specs because their Workspace
text refers to it. Every other field is as the process template has it. The last
line of a builder spec stays the line that says an unverified obligation means failure.

Save each filled spec where `tandem/process/records.md` says. Pass it with `--spec-file` in
`orca orchestration task-create` or `worker-start` (`tandem/adapters/orca/coordinator.md`).

## What the worker already has

Orca puts a preamble before the spec. It gives the worker its task ID, its dispatch ID and the
`--from` value for its commands. Leave `<from>`, `<task id>` and `<dispatch id>` in the spec as
written. The worker reads their values in its preamble.

## Text for the Return field

Paste this after the name of the return form the template calls for:

```text
Return: <the builder return block | the review record | the plan>, in
  tandem/process/task-spec.md (or the role brief the template names). Write it to a file outside
  the repository, then send it. That file is the only write a read-only worker makes, and it is
  no change to the repository:
  orca orchestration send --from <from> --type worker_done --subject "<task id>: <Status>" \
    --body-file <file> --task-id <task id> --dispatch-id <dispatch id> --outcome succeeded
  Builders add: --files-modified <files changed, comma separated>
  Use --outcome succeeded whenever you finished, including Status: failed. Use --outcome failed
  only when you could not finish at all, for example when you have no access to the repository.
  Say why in the body. Send no progress messages: every send wakes the coordinator. To leave a
  progress note, run orca orchestration task-update --from <from> --note "<where you are>".
```

The body's first line is the Tandem status or verdict. Orca's outcome says whether the worker
finished. It does not say whether the task is accepted.

## Text for the end of Ask instead of guessing when

```text
To ask: orca orchestration ask --from <from> --question "<one question, with the IDs involved>"
  Then end your turn. Orca wakes you with the answer. Do not continue on a guess.
```

## Builder spec

Fields that change:

```text
Workspace: Orca has created this worktree from <main branch> and started you in it. Work only
  here. Do not create a worktree or switch branches. Base branch: <main branch>. Branch: the one
  checked out here. Put its name in your return.
Return: <as above, with the builder return block and --files-modified>
Ask instead of guessing when: <the process list>. <the ask text above>
```

For `tandem/process/acceptance-tests.md`, use `ask` for the baseline handoff and wait for
`reply` before building. The coordinator reads the branch name from the return's
`Branch and pull request` line.

## Fix round spec

The coordinator sends this to the builder's existing dispatch
(`tandem/adapters/orca/coordinator.md`, fix rounds). The builder is already in its worktree.

```text
Workspace: Your worktree and branch for task <id>, where you already work. Do not create
  another. Commit to the same branch. Push it only if the project has a Git host.
Return: <as above, with the builder return block, one line per finding, and --files-modified>
Ask instead of guessing when: <the process list>. <the ask text above>
```

Use `--subject "<task id>: fix round <n> <Status>"` in the return command.

## Correctness review spec

```text
Workspace: The review worktree for task <id>, checked out at <full commit ID>. Use it only to
  read, and to run the commands under May run. Before you read anything, confirm that HEAD is
  <full commit ID>. If it is not, ask instead of reviewing.
May run: <as the process template says, or None>
Return: <as above, with the "Important open" line and commit first, then counts and findings>
Ask instead of guessing when: <the process list>. <the ask text above>
```

## Final review spec

```text
Workspace: The final review worktree for task <id>, checked out at <full commit ID>. Use it only
  to read, and to run the commands under May run. Confirm that HEAD is <full commit ID> before
  you start. This is the first check in your brief.
May run: <as the process template says, or None>
Return: <as above, with the final review record>
Ask instead of guessing when: <the process list>. <the ask text above>
```

The coordinator copies the returned record into the pull request unchanged, or with no Git host
into the spec folder. The review counts only for the commit it names, or a commit its verdict
carries to (`tandem/process/roles/final-review.md`).

## Second opinion spec

```text
Workspace: Read-only. You run in the coordinator's worktree. Do not edit, stage or commit
  anything in the repository. Inspect <full commit ID> with read-only git commands.
Return: <as above, with the plan in the form in tandem/process/roles/second-opinion.md>
Ask instead of guessing when: <the process list>. <the ask text above>
```

## Planner

The planner has no template. Its spec opens with the Routing line and the Task line with its why
(`tandem/process/spec-discipline.md`), then names the goal, the files in its brief and the limits
the coordinator holds. It runs in the coordinator's worktree and writes nothing there. Its Return
field uses the text above, with the task list as the body. It uses the same ask text.
