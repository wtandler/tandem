# Running Tandem by hand

You can run the Tandem process with no orchestrator. You need a coding agent that reads files,
`git`, and the ability to open one session per role. Every rule lives in
`tandem/process/`. Specs, review rules, the gate, decision cards, spend, ops and records are the
same here as with an orchestrator. Only the way work is started and reported differs.

Without an orchestrator, a person carries messages between sessions. The rules hold only as far
as they are enforced (`tandem/process/enforcement.md`). A person who skips a step skips the rule.

## Sessions

Run one session per role. Each session is a fresh conversation with one agent.

| Role | Session |
|---|---|
| Coordinator | One long session in the main checkout, on the coordinator tier in `tandem/project/routing.md`. Start it with: "Read AGENTS.md, then `tandem/process/roles/coordinator.md`." |
| Planner | A fresh session on the strongest planning model. |
| Builder | One fresh session per task, in that task's own worktree. |
| Reviewer, final review | A fresh session of the reviewer agent `tandem/project/routing.md` names: a different lab's agent, or the single-lab fallback in `tandem/process/roles/reviewer.md`. |
| Second opinion | A fresh session on the strongest planning model. It sees only the spec and its attached history. |
| Translator | The coordinator's own session. The coordinator writes its owner reports with `tandem/process/roles/translator.md`. A separate translator session is optional. |

Take the agent, model and effort for each session from `tandem/project/routing.md`. Each agent
reads its role brief and its spec, as `tandem/process/README.md` lists.

If a tool lets the coordinator start sessions itself, the coordinator does the starting, and the
steps below describe what it does. If the tool also reports a session's result back to the
coordinator, that report is the wake-up.

## The steps

### 1. Plan

The owner gives the goal to the coordinator. The coordinator starts a planner session or asks
the person to start one, and gives it the goal and its brief. The planner returns its task list
as its last message. The person pastes it into the coordinator session. The plan gate then runs
as `tandem/process/loops.md` says.

### 2. Write the specs

The coordinator writes each filled spec from `tandem/process/task-spec.md` to a file, as
`tandem/process/records.md` says. The person gives the builder the file's path, or pastes its
text.

### 3. One worktree per builder

Each builder works in its own `git worktree`, made from the main branch before the builder
starts:

```sh
git worktree add -b <branch> <path> <main branch>
```

The spec's Workspace field names the path, the branch and the base branch. The person creates the
worktree, or tells the builder session to create it, and then starts the session inside it.
`git worktree list` shows the worktrees that exist. Put the path outside the repository's folder,
in the workspace folder `tandem/project/ops.md` names.

Start as many builders as are ready, up to the concurrency in `tandem/project/budget.md`. List
each running session in `tandem/project/plan.md` under In progress: task, branch, worktree path.
No orchestrator holds that list.

For a task under `tandem/process/acceptance-tests.md`, carry the builder's baseline request
and the coordinator's answer between sessions before implementation.

### 4. The return is the wake-up

The builder ends by printing its return block as its last message. The person pastes the block
into the coordinator session. That paste is what wakes the coordinator. Until a paste arrives,
the person does not prompt the coordinator, and the coordinator does not ask for status
(`tandem/process/loops.md`).

A builder that has a question prints the question as its last message and stops. The person
pastes it to the coordinator. The coordinator's answer goes back into the same builder session.

### 5. Review

For each finished task, the coordinator writes a review spec. The person starts a session of the
reviewer agent `tandem/project/routing.md` names and gives it the spec, the diff and the commit
ID. Use the agent's read-only mode if it has one. The reviewer prints its findings as its last
message. The person pastes them to the coordinator, which routes them as
`tandem/process/review.md` says.

A fix round goes to the builder: paste the fix round spec into the builder's session. If that
session is gone, start a new one in the same worktree and give it the original spec and the fix
round spec.

The check before final review and the final review run the same way, each on the exact final
commit, in a fresh session. The coordinator
records its result in the pull request, or in the record the project's branch protection reads
(`tandem/process/roles/final-review.md`).

### 6. The gate

A person runs the commands in `tandem/project/gate.md`, or the coordinator runs them if its tool
can run commands. The coordinator reads the output for the exact commit. A pass that nobody ran
is not a pass (`tandem/process/roles/gate.md`).

### 7. Merge and clean up

The coordinator tells the person when a change is ready to merge, or merges it itself if its tool
can and the owner's standing permissions allow. Landing rules are in
`tandem/process/release-gate.md`. Whoever merges runs the landing check in
`tandem/process/acceptance-tests.md` on the commit to merge. After a merge, clean up as
`tandem/process/ops.md` says.
`git worktree remove <path>` removes a worktree the cleanup rules allow you to remove.

### 8. Mechanical steps

The routine pass in `tandem/adapters/orca/routine-pass.md` assumes Orca. By hand, the person or
the coordinator does the same landing steps (`tandem/process/release-gate.md`).

## Handoff

The handoff file is the same as with an orchestrator (`tandem/process/handoff.md`). A fresh
coordinator session reads it, then `git log`, the open pull requests and `tandem/project/plan.md`.
The In progress list in `plan.md` takes the place of an orchestrator's worker records. The
person tells the new coordinator which builder and reviewer sessions are still open.

## What you give up

- No automatic wake-up. A person pastes every report.
- No record of running workers beyond `plan.md`. Keep it current.
- No enforcement beyond what the project sets up. Do the setup in
  `tandem/process/enforcement.md` before agents merge on their own.
