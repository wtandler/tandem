# Routine pass

An optional brief for a cheap mechanical model. A routine pass walks the merge queue, does at most
one mechanical step, nudges builders whose wait is over, and reports. It decides nothing. Every
judgment goes back to the coordinator.

The merge queue and its rules are in `tandem/process/loops.md` and
`tandem/process/release-gate.md`. This brief repeats none of them.

## How the coordinator starts a pass

Start a pass at an event the coordinator already handles, such as a worker report or a merge, or
when the owner asks for one. The coordinator never waits on a pass in a loop. It starts the pass,
then ends its turn.

Add a "Routine pass" row to `tandem/project/routing.md` at the cheap mechanical tier. Write the
pass spec to a file and start the worker in the coordinator's worktree:

```sh
orca orchestration worker-start --environment local --spec-file <pass spec file> \
  --task-title "Routine pass" --agent <agent> --model <model> --effort <effort> \
  --worktree current
```

## The pass spec

The coordinator writes it fresh for each pass. It holds everything the pass needs, and the pass
reads nothing else.

```text
Routing: <agent, model and effort from the routine pass row in tandem/project/routing.md>
Task: routine pass - <what this pass must settle>. Why: <what waits on it, one sentence>
Base branch: <main branch>
Required check: <the check name, from tandem/project/gate.md>
Merge method: <merge | squash | rebase>
Landing check: <exact command per change and coordinator-approved baseline or explicit None
  for the baseline, under tandem/process/acceptance-tests.md>
Queue, in merge order:
  1. <pull request number>, branch <name>, approved head <full commit ID or none>
  2. <...>
Waits:
  - dispatch <dispatch id>: waiting for <an observable end>. Message when it ends: "<text>"
Return: the format in this brief
```

"Approved head" is the exact commit the coordinator approved for merge. A head that differs from
it is not approved.

## One pass

Read each pull request in queue order. On GitHub, `gh pr view <number> --json
headRefOid,statusCheckRollup` and `gh pr checks <number>` show the head commit and each check.
`gh api repos/{owner}/{repo}/compare/<base>...<head> --jq .behind_by` gives the number of base
commits the head lacks. On another host, use its equivalent. For each pull request, take the first
case that fits:

1. **The required check failed on the head.** Add it to the report with the failing log excerpt.
   On GitHub, `gh run view <run id> --log-failed` prints the log. Copy the lines that show the
   first failure, at most 40. Do not rerun the check. Go to the next pull request.
2. **The head is not the approved head, or the approved head is "none".** Hand it back. Go to the
   next pull request.
3. **The branch is behind the base.** Update it from the base branch. On GitHub,
   `gh pr update-branch <number>`. This is the step for this pass. If the update reports a
   conflict, hand it back and go to the next pull request. A successful update moves the head, so
   the old approval no longer holds. The coordinator approves the new head and adds it to the
   review record (`tandem/process/review.md`).
4. **The required check is green on the head, the review record in the pull request names the
   same full commit ID with no Important open, and the head is the approved head.** Run the
   landing check on that ID. Hand back any refusal or missing input. Only on success merge it.
   On GitHub, `gh pr merge <number> --match-head-commit <approved head>` with the merge method
   from the spec. This is the step for this pass.
5. **The required check has not finished.** Stop walking. Later pull requests wait for this one,
   so merge order holds.
6. **Anything else**, including a missing review record or a check that is not green. Hand it
   back. Go to the next pull request.

After any step in case 3 or 4, stop taking steps. Keep reading the rest of the queue to report
failures and hand-backs. A pass takes at most one step that changes the repository.

Then work through the waits. For each wait whose end you can see, run:

```sh
orca orchestration send --from <from> --to dispatch:<dispatch id> \
  --subject "Wait over" --body "<the message from the spec, word for word>"
```

Send each message once. Add no words of your own. A nudge changes nothing in the repository and
does not count as the step.

## Never

- Merge a pull request with a commit the coordinator has not approved. If the host rejects
  `--match-head-commit`, hand the pull request back.
- Merge without the required check green on the exact head, or without a review record naming
  that head.
- Label, close, cancel a run, rerun a check, force-push, delete a branch, comment on a pull
  request, change settings, resolve a conflict or edit any file in the repository. The reply
  file outside the repository is the one file you write.
- Decide whether a failure is flaky, whether a review is enough, whether to change the queue
  order, or what a failure means. State what you saw.
- Start a worker, answer a question or send any message other than the nudges in the spec.

## Reply

Send one `worker_done` and end the turn:

```sh
orca orchestration send --from <from> --type worker_done --subject "<Quiet or Report>" \
  --body-file <file> --task-id <task id> --dispatch-id <dispatch id> --outcome succeeded
```

Take `<from>`, `<task id>` and `<dispatch id>` from your preamble.

If nothing happened, the body is the single word `Quiet`. Nothing happened means no step, no
nudge, no failure and no hand-back. A pull request that is still waiting on its check is not an
event.

Otherwise the body has one line for each of these, in this order, and no other text:

```text
Did: <update or merge> <pull request number>, head <full commit ID after the step>
Nudged: <dispatch id>
Failed: <pull request number>, <check name>
<the log excerpt, indented>
Hand back: <pull request number>, <what you saw, one line>
```

Leave out a line that does not apply. Use `--outcome failed` only if you could not read the
queue at all, and say why in the body.
