# Orca adapter

This adapter runs the Tandem process with Orca. Orca is an orchestrator: it starts coding agents
as workers, gives each one its own worktree, carries messages between workers and the
coordinator, and wakes the coordinator when something happens.

The process does not depend on Orca. Every rule lives in `tandem/process/`. This adapter adds the
commands that carry those rules out. Where the adapter and a process file disagree, the process
file wins and the adapter has a defect.

## What it adds

| File | Adds |
|---|---|
| `tandem/adapters/orca/coordinator.md` | The coordinator's Orca commands: runs, tasks with dependencies, starting workers, answering questions, waking, resuming after a handoff. |
| `tandem/adapters/orca/task-spec.md` | The templates from `tandem/process/task-spec.md` with the Orca fields filled in: where the worker runs and how it returns its result. |
| `tandem/adapters/orca/routine-pass.md` | An optional brief for a cheap-model agent that does the mechanical steps of the merge queue. |

The adapter changes no process rule and no project file.

## Version

Checked against Orca 1.4.287 (`orca --version`).

Orca changes. Every Orca command and flag in this adapter appeared in that version's help output.
On a different version, run `orca orchestration --help` and the `--help` of each command the adapter
names. Orca's help wins over this adapter. `orca skills get orchestration` prints Orca's own
guide for the installed version.

## Install

1. Install Orca so the `orca` command runs in the project's terminal. Run `orca status`. It
   reports whether the app is ready.
2. Open the project's main worktree in Orca. This is the worktree on the main branch.
3. Start a coding agent in that worktree, on the coordinator tier in `tandem/project/routing.md`
   (the mid-tier model). It is the coordinator. Orca does not pick its model; the model you start
   it with is the one it runs on, so name it explicitly. Give it this instruction:

   > Read AGENTS.md. Then read tandem/process/roles/coordinator.md and
   > tandem/adapters/orca/coordinator.md.

4. Setup finds Orca installed and records it in the Orchestrator section of
   `tandem/project/routing.md`, with its version from `orca --version`. No card asks the owner.
   The `first-dispatch-orchestrator` card in `tandem/setup/deferred.md` goes out only when setup
   found no supported orchestrator; if the owner then picks Orca, the coordinator records it the
   same way.
5. Orca places new worktrees by its own setting. Install records nothing about it. When the
   `second-workspace-or-heavy-job` item in `tandem/setup/deferred.md` fires, the coordinator
   records that folder as the workspace folder in `tandem/project/ops.md`, so disk checks and
   cleanup look in the right place (`tandem/process/ops.md`).

## Which files each agent reads

| Agent | Reads from this adapter |
|---|---|
| Coordinator | `tandem/adapters/orca/coordinator.md`, and `tandem/adapters/orca/task-spec.md` before writing any spec. |
| Planner, reviewer, final review, second opinion, builder | Nothing. Each reads its role brief and its spec. The spec holds the Orca fields. |
| Routine pass | `tandem/adapters/orca/routine-pass.md`, and the pass spec the coordinator writes. |

Orca adds a short preamble to every worker's prompt with its task ID, dispatch ID and the
`--from` value for its commands. The spec follows the preamble.

## Routing

The coordinator reads agent, model and effort for each job from `tandem/project/routing.md`
and passes them to `worker-start`. No model name is written in this adapter. If the optional
routine pass is used, the coordinator adds a row for it to `routing.md`, at the cheap mechanical
tier.

## Limits of the adapter

- Orca tracks tasks and workers. It does not track acceptance, review rounds or merges. Those
  live where `tandem/process/records.md` puts them.
- Orca marks a task completed when its worker reports. That is not acceptance
  (`tandem/process/roles/coordinator.md`).
- The adapter names no scheduler for the routine pass. Whoever runs the coordinator starts a
  pass when one is wanted.
