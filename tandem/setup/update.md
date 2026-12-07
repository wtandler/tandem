# Update

How a project takes a new Tandem version. The owner starts it, for example with "Update Tandem
from `<path to the new release>`, following tandem/setup/update.md."

## What changes and what does not

- Replaced: `tandem/process/`, `tandem/setup/`, `tandem/adapters/` and `tandem/VERSION`.
- Never written by the update: `tandem/project/`, `AGENTS.md` and `CLAUDE.md`. The project owns
  them. A change the new version needs in them goes to the owner as a proposed edit to review.

## Steps

1. Run `git status`. If the working tree has uncommitted changes, stop and tell the owner.
2. Create a branch named `tandem-update-<new version>`.
3. Read `tandem/VERSION` for the current version. Read the new release's `CHANGELOG.md` for every
   version after it. Note each entry that says projects must act.
4. Replace the four paths listed above with the new release's copies. Remove files the new
   release no longer has in those folders.
5. Check `tandem/project/overrides.md`. For each entry, read the process file it departs from in
   both versions. Mark the entry as one of: unaffected; the rule it departs from changed; or the
   new version already does what the override asks.
6. Check the deferred items. Compare the trigger-ids in `tandem/setup/deferred.md` with the
   `ASK WHEN` markers in `tandem/project/`, using the commands in `tandem/setup/review.md`:
   - A trigger-id with no marker that `tandem/project/decisions.md` does not show as settled:
     propose an edit that adds its default and marker to the file its heading names.
   - A marker whose trigger-id no longer exists: report it.
   Write none of these edits. The report lists each one: the file, the text to add or change, and
   why. The owner reviews them and makes them, or approves them as a separate change after the
   update merges.
7. For each entry that says projects must act, write a decision card
   (`tandem/process/decisions.md`) or a proposed task, as the entry asks.
8. Commit on the branch.

## Report to the owner

One report, the owner's action first:

- The version before and after.
- What changed, from the CHANGELOG.
- Each action the project must take, with its decision card or proposed task.
- Each override marked in step 5, and what it means for this project.
- Each proposed edit from step 6.

The update changes the process every agent follows, so it merges only with the owner's approval.
Until it merges, agents keep working under the old version.
