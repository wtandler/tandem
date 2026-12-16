# Ops

Every task gets its own workspace, and workspaces fill the disk.

## Settings

`tandem/project/ops.md` holds the workspace folder, the free-disk floor and the folders for specs
and handoffs. Until the owner changes them, its defaults apply. Read it before creating a
workspace or starting a heavy job.

## Free-disk check

Check free disk space before creating a workspace and before every heavy job. If free space is
below the floor in `tandem/project/ops.md`:

1. Do not start the job.
2. Run the cleanup below to free space.
3. Check again. If it is still below the floor, report it to the owner through the translator
   and wait. Do not delete anything outside the cleanup rules to make room.

## Heavy jobs

A heavy job uses much of the machine's processor, memory, disk or network: the release gate, a
full dependency install, a full build, an evaluation run. The fast check is heavy if
`tandem/project/gate.md` says so on this machine.

Run one heavy job at a time. Before starting one, confirm none is running. Queue the others in
the order they were ready. Builders in separate workspaces may work in parallel up to the
concurrency in `tandem/project/budget.md`, but their heavy jobs take turns.

## Cleanup after merge

After a change merges, remove what its workspaces no longer need: reinstallable dependencies,
reproducible build output, and the task's whole workspaces once all its commits are on the main
branch. The owner's standing permission to clean up finished workspaces, in
`tandem/project/owner.md`, covers all of these under the checks below. No card is needed for
them. Without that permission, ask by decision card before the first cleanup.

### Safety checks for dependencies and build output

Check all five for the files you plan to remove. If any one fails or cannot be checked, keep the
files.

1. **The working copy is clean.** No uncommitted changes and no untracked files that Git does
   not ignore.
2. **The work is preserved.** Its commits are on the base branch or on a pushed branch.
3. **The files are ignored and untracked.** Git ignores them and has never tracked them.
4. **They can be rebuilt.** A lockfile and a known command restore them, or a known command
   reproduces them.
5. **Nothing running or linked uses them.** No process has them open or runs from inside them, no
   other workspace links to them, and no job is waiting to use them.

### Never remove

- Source files, except the copies in a whole workspace removed under the checks below.
- Branches.
- Uncommitted work.
- Evidence: review records, gate and check output, specs, handoffs, decision records, and the
  output of paid runs.

### Removing a whole workspace

This covers a task's builder workspace and its review workspaces, after the task has landed. The
five checks above do not apply to a whole workspace. Check these instead, and keep the workspace
if any fails or cannot be checked:

1. **Tracked files are clean.** No uncommitted change to any tracked file.
2. **Every commit is on the main branch.** Each commit on the branch it has checked out, or at
   its detached head, is on the main branch.
3. **Nothing unique is untracked.** Every untracked file is a dependency or build output that
   passes checks 3 and 4 above. No evidence is in the folder.
4. **No live users.** Check 5 above holds for the whole folder.

Removing the working copy leaves its branch in place.

### How to remove

Name the exact paths. Do not use a pattern that can reach outside the workspace. List what you will
remove and its size first. Note what was removed and how much space it freed in the task's record
(`tandem/process/records.md`).

## Workspace sweep

Cleanup after merge never reaches a workspace whose task stopped, failed or was replaced. At the
start of each goal and at the coordinator's first wake each week, list every workspace in the
workspace folder and put each in one of three groups:

1. **Finished and saved.** Its task has landed, and it passes every check in "Removing a whole
   workspace" above. Remove it as that section says.
2. **Live.** A worker, a review, an open pull request or a waiting job still uses it. Keep it.
3. **Neither.** Keep it, and list it for the owner through the translator: its path, its branch,
   and what in it is not on the main branch. The owner decides.

Reason: workspaces from stopped tasks fill the disk, and one that is not saved may hold the only
copy of some work.
