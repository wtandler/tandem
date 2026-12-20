# Acceptance tests first

When a new task changes what users see, agree on the acceptance test before writing the code.
Otherwise the finished code can decide what passes. This rule covers fixes to reported faults
as well as new features.

## Before implementation

1. The planner gives the smallest example that distinguishes the approved outcome from a wrong
   one. The coordinator puts it in the spec with the test name, command, expected result and
   paths to protect. Include the fixtures and snapshots that set the expectation. Name an
   existing test on the base branch if it already proves the outcome.
2. The builder writes or selects that test and runs it before changing the product. For a fault,
   repeat the reported action on the old version. Show that it fails for the reported reason.
   A broken test setup proves nothing. If no automated test can judge the result, specify the
   manual check up front under `tandem/process/spec-discipline.md`. Record the steps and
   expected observations in the spec. Protect the files that define that result.
3. Commit the tests first. For an existing test or a manual check, use the first commit of
   the task, empty if needed. Push it and open a draft pull request. Send the coordinator
   its number, the full commit ID and the evidence. With no host, keep the commit local and
   give the task ID and branch instead. Wait for the coordinator's answer.
4. The coordinator reads the test and checks what it proves against the approved example. If it
   falls short, send it back before work starts. Otherwise record the baseline below and reply
   with the approved commit and paths. Only then may the builder implement.

## What stays fixed

The baseline belongs to one pull request (one local task without a host). The coordinator saves
the approval reply with the task spec outside the branch. Include the change ID, full commit
ID and every protected path. Supply the landing check with the same record. Compare the entire
record against the saved copy before landing. A builder who can edit the input could drop
a path.

Leave those paths unchanged, even in a fix round and even if May edit lists them. Add coverage
in other allowed files. If the expected result looks wrong, tell the coordinator and work only
on independent items. Changing the expectation takes a revised spec and a fresh baseline.
The owner decides any change in product meaning. Keep the earlier record with the revision.

Run the same test on the final commit. Return the command, observed result and any gap. For a
manual check return the observations. The coordinator checks the evidence against the example
again on the head to be merged, including after a clean update. A file comparison cannot show
whether the test ran, was skipped or still exercises the right behavior.

## Landing check

Run this check from the repository root immediately before merging. Use the project's trusted
gate, outside the change under test. Stop on any error or missing evidence.

1. Look up only the named change. Pass without a comparison only if the task has no lock.
   A missing record for a required lock, an unreadable record or a mismatch stops the merge.
   For a wholly manual check with no files, record that fact and verify the observations.
   Never treat a missing or empty path list as permission to skip a required lock.
2. A lock requires a full baseline commit ID and at least one literal path. If a file carries
   the record, read the whole file. Require a regular UTF-8 file with the commit on line one,
   one path per line after it and a final newline. Reject symbolic links, blank or padded
   entries, control characters, wildcards, leading dashes, absolute paths and empty, `.` or
   `..` path components.
3. Fetch the proposed head and enough history to verify ancestry, deepening a shallow copy
   if needed. With no host, use the local history. Verify both full IDs name commits. Require
   the baseline to be an ancestor of the proposed head.
4. Inspect each path in both committed trees. Require the exact entry and allow only regular
   files and directories, including all children. Reject symbolic links and submodules.
5. Compare all protected paths literally. Any difference, including a deletion, move, mode
   change or new file in a protected directory, stops the merge.

Use these Git commands with the verified IDs and each path as a separate argument. Run both
listings for each path. Read the names and modes in the NUL-separated output. An empty listing
fails even when Git exits successfully. The ancestry check and the diff must both exit zero.

```sh
git merge-base --is-ancestor "$baseline" "$head"
git --literal-pathspecs ls-tree -r -t -z "$baseline" -- "$protected_path"
git --literal-pathspecs ls-tree -r -t -z "$head" -- "$protected_path"
git --literal-pathspecs diff --exit-code --no-ext-diff --no-renames --no-textconv \
  --ignore-submodules=none "$baseline" "$head" -- "$@"
```

Here `"$@"` holds the complete checked path list. Merge only the exact head passed to the check.
If it moves, stop and check the new head. Apply this to direct merges, helpers, queues and
local merges. Do not send a locked change through auto-merge or a merge train. For a stack of
dependent changes, inspect every member's record, including the top one. If any has a lock,
land each separately from the bottom up. Merging through the top checks only its own record.
