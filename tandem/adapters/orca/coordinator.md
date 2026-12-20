# Coordinator brief for Orca

Read `tandem/process/roles/coordinator.md` first. It owns every rule. Each step below names the
Orca command that carries it out. If a command's help differs from this file, Orca's help wins
(`tandem/adapters/orca/README.md`).

## Conventions

- Put `--environment local` on every `orca orchestration` command, to keep it on this machine.
- Write any spec, reply or report to a file with your file tool. Pass it with `--spec-file` or
  `--body-file`. Do not use here-documents.
- If `worker-start`, `send` or `reply` fails, do what the CLI prints. Do not rerun it with new
  text or a new ID (`tandem/process/failures.md`). If a start returns no receipt, run
  `orca orchestration worker-list` before anything else.
- Orca never starts a worker on its own. A `ready` task waits until you run `worker-start`.
- Run `inbox` only with `--run <run_id>`. Without it, it lists every other run's mail too.

## 1. One run per goal

When the owner gives a goal, before the planner starts, run
`orca orchestration run-create --environment local --objective "<the goal, one line>"`. The run
binds to your session, and `run-current` shows it. The planner and every later worker join it.
Write the run ID in `tandem/project/plan.md` under the goal, so a handoff carries it.

**A coordinator that runs as a worker session.** Orca refuses `run-create`, `task-create` and
`task-list` there with `run_required`. Skip them and section 2. Start every worker, the planner
first, with `worker-start --spec-file <file> --task-title "<id>: <outcome>"`. The first start
creates the run and binds it. Write the run ID from its receipt in `plan.md`. Dependencies then
live only in `plan.md`: start a task once each of them has landed. Use `worker-list` for worker
state, and pass `--run <run_id>` where a command takes it.

## 2. One task per planned task

Write each filled spec to a file (`tandem/adapters/orca/task-spec.md`). Create tasks in
dependency order. `--deps` names each dependency by its task ID, as a JSON array, taken from the
planner's Dependencies field:

```sh
orca orchestration task-create --environment local --task-title "<id>: <outcome>" \
  --spec-file <spec file> --deps '["<task_id>", "<task_id>"]'
```

Orca counts a dependency as met when its worker reports. Tandem counts it as met when the change
has landed. Start a task only when each dependency has landed (`tandem/project/plan.md`), even if
`task-list --ready --brief` already shows it.

Review rounds, fix rounds, final reviews and second opinions need no task made ahead. Start them
with `worker-start --spec-file <file> --task-title "<title>"`, which creates the task.

## 3. Start a worker

Find the job's row in `tandem/project/routing.md`. Take agent, model and effort from it.

```sh
orca orchestration worker-start --environment local --task <task_id> \
  --agent <agent> --model <model> --effort <effort> <worktree flags from the table>
```

`--effort` needs `--model`. A row left empty is filled first (`tandem/process/spec-discipline.md`).

| Job | Worktree flags |
|---|---|
| Builder | `--worktree new-child --name <task id> --base-branch <main branch>`. One new child worktree per builder. |
| Correctness review, check before final review, final review | One read-only worktree per reviewer role per task, reused by every round or run. The check uses the final review's. The first: `--worktree new-child --name <task id>-review` (or `-final`) `--base-branch <the builder's branch>`. Later ones: `--worktree path:<its path>`, no creation flags, after `git -C <its path> checkout --detach <full commit ID>`. The spec names that commit. |
| Planner, second opinion, routine pass | `--worktree current`. They write no code. |

The builder's branch name is in its return (`tandem/adapters/orca/task-spec.md`). The reviewer's
agent comes from the lab pairing in `routing.md` (`tandem/process/roles/reviewer.md`).

## 4. Start every ready worker, then end the turn

Run `orca orchestration task-list --environment local --ready --brief`. Pick the tasks whose
dependencies have landed. Start them up to the concurrency in `tandem/project/budget.md`.

`worker-start` waits until the agent is ready, so start a group from one shell command: each
start in the background with its own receipt file, then `wait` for each and print every receipt:

```sh
d=$(mktemp -d)
orca orchestration worker-start --environment local --task <t1> ... >"$d/1.out" 2>&1 & p1=$!
orca orchestration worker-start --environment local --task <t2> ... >"$d/2.out" 2>&1 & p2=$!
wait "$p1"; wait "$p2"; cat "$d"/*
```

Read every receipt. Follow any `next` it carries. Then end the turn. Do not poll: no `check
--wait`, loop, timer or watch script; a script's plain `check` takes your mail and hides it.
Orca wakes you on a worker report, a question or an answer (`tandem/process/loops.md`).

## 5. When Orca wakes you

A `check` returns the whole batch of unread messages, oldest first, and marks it handled. If the
wake names a `check` command, run it. Handle every message in the batch before the next `check`.

- **`worker_done`.** The body is the return block or the review record. Its first line is the
  Tandem status. Orca's outcome is `succeeded` for any worker that finished, so a task Orca
  shows as completed is not accepted. Accept as `tandem/process/roles/coordinator.md` says. To
  read a worker's recent output, run `orca orchestration worker-read --dispatch <dispatch_id>`.
- **A question.** A worker sent it with `ask`. Answer once, with the answer in the reply:
  `orca orchestration reply --id <message_id> --body-file <file>`. Route it as the coordinator
  brief says: evidence, `tandem/process/rulebook-protocol.md`, or a decision card.
- **An escalation.** A worker stopped without reporting. Run `worker-show --dispatch
  <dispatch_id>` first. Start no second worker for the task until it shows the first stopped.
  To retry: `worker-start --task <task_id> --retry-of <dispatch_id>`, placement flags repeated.
  To cancel, only when the owner or the process says so: `worker-stop --dispatch <dispatch_id>`,
  then `task-update --id <task_id> --status failed --result cancelled`.

## 6. Fix rounds and design findings

The builder's worktree and branch persist after it reports. Send the fix round spec, or the
design finding with the original spec, to the same dispatch: `orca orchestration send
--environment local --to dispatch:<dispatch_id> --subject "<task id> fix round <n>" --body-file
<fix round spec file>`.

A finished builder receives it as a follow-up task and reports with `worker_done` again.
`tandem/process/review.md` says which findings take a fix round. Reviewers return their records
in `worker_done` and post nothing. Copy each record into the pull request unchanged, or with no
Git host into the spec folder (section 10).

## 7. Questions for the owner

Send the card as `tandem/process/decisions.md` says. When a card blocks a task, record the block:
`gate-create --task <task_id> --question "<the card's question>" --options '["<option>", ...]'`.
When the owner answers, record the answer in `tandem/project/decisions.md` first, then close the
gate with the same words: `gate-resolve --id <gate_id> --resolution "<the owner's words>"`.

## 8. Resume after a handoff

A fresh coordinator starts from the handoff file and the files `tandem/process/handoff.md` lists:
open pull requests, `git log` and `tandem/project/plan.md`. Then it rebuilds worker state from
Orca, running each command as `orca orchestration <command> --environment local ...`:

1. `run-use --id <run_id>`. The ID is in `plan.md` and the handoff. `run-list` lists runs if it
   is missing. `run-show --id <run_id>` shows the run.
2. `task-list --brief` lists every task and its status.
3. `worker-list` lists the workers and which still hold a terminal. `worker-show --dispatch <id>`
   and `worker-read --dispatch <id>` show one worker's state and recent output.
4. `inbox --run <run_id> --limit 50` shows the run's mail, including what the previous
   coordinator already read.
5. `gate-list` shows open decision gates.

Where the handoff and Orca disagree about a worker, Orca's record wins
(`tandem/process/handoff.md`); correct `plan.md` to match. A task Orca shows completed that
`plan.md` shows unaccepted is still in review. Then start the ready workers and end the turn.

## 9. After a merge

Cleanup follows `tandem/process/ops.md`. `worker-list` shows workers that stay open; close each
with `worker-release --dispatch <dispatch_id>`. Remove the task's worktrees, the builder's and
its review worktrees, as `ops.md` allows: `orca worktree rm --worktree path:<path>`. Do not pass
`--force` or `--delete-branch`. The optional routine pass (`tandem/adapters/orca/routine-pass.md`)
can do the mechanical merge-queue steps; the coordinator keeps every judgment.

## 10. No Git host

Where `tandem/project/brief.md` records no Git host, work lands as `tandem/process/records.md`
says. Builders and fix rounds commit on their worktree branch and push nothing. Save each return
and review record from `worker_done` in the spec folder as it arrives. Write record-only commits
in your own worktree, on the main branch, never on a task branch. When the owner approves a
task's merge, apply `tandem/process/acceptance-tests.md` there, then merge the checked commit
as `tandem/process/records.md` says and write the Landed line.
