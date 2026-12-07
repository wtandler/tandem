# Review

Step 3 of setup (`tandem/setup/START.md`). The owner reads and edits the drafts. The agent
checks the result, commits it, merges it, and plans the first goal.

## 1. Show the summary

Write one line per drafted file: its path, what was drafted in it, and what in it needs the
owner: items left as `Unknown: no source found.`, statement IDs marked `(proposed)`, open
questions in `tandem/project/rulebook/00-map.md`, and conflicts with `AGENTS.old.md` if that file
exists. Show each open question in full: the case, what each reading would build and the one
you would pick. The owner answers it here, and the answer is recorded as any other
(`tandem/process/decisions.md`). Sources stay in the files, item by item. Do not repeat them in
the summary.

Then ask the owner to read the files and edit them directly. Say that setup ends when they tell
you the review is done. List each statement marked `(proposed)` by ID and say: "Saying the
review is done confirms each proposed rank listed here that you have not changed."

## 2. While the owner edits

- Do not argue with an edit.
- Where an edit conflicts with another file, say so once. Name both places and ask which wins.
  Record the answer in `tandem/project/decisions.md` and apply it to both files.
- Change nothing the owner did not ask for.
- A proposed statement the owner confirms loses the word `(proposed)`, in its area file and where
  `tandem/project/goals.md` cites it. A confirmed measure is then labelled by its statement ID
  alone. Saying the review is done confirms each one listed in the summary that the owner left
  unchanged. One still marked after that counts as `tandem/process/rulebook-protocol.md` says.

## 3. Checks before setup ends

When the owner says the review is done, run these checks.

1. No DRAFT marker remains. This prints nothing:

   ```
   grep -rn "<!-- DRAFT:" AGENTS.md tandem/project
   ```

2. Every ASK WHEN marker matches a heading in `tandem/setup/deferred.md`. Compare the two lists.
   Each trigger-id in the first must appear in the second:

   ```
   grep -rhoE "ASK WHEN: [a-z0-9-]+" AGENTS.md tandem/project | sed 's/ASK WHEN: //' | sort -u
   grep -E "^### " tandem/setup/deferred.md | sed 's/^### //' | sort -u
   ```

   A trigger-id in the second list with no marker in the project means a deferred item lost its
   default. Put the default and the marker back in the file the heading names.

   This check runs at setup only. After setup, an item whose trigger fired and was answered
   loses its marker by design (`tandem/setup/deferred.md`). `tandem/setup/update.md` accounts for
   that.

3. Every drafted item has a `<!-- from: ... -->` comment or was written by the owner. An item is
   the text that replaced one DRAFT marker. Read the files to check this. No command can prove
   where an item came from.

4. `CLAUDE.md` starts with `@AGENTS.md`.

5. No area file keeps the placeholder examples. This prints nothing:

   ```
   grep -n "EX-" tandem/project/rulebook/1*.md
   ```

6. `tandem/process/enforcement.md` has been read. If branch protection and a required check are
   not set up, `tandem/project/gate.md` still says no task merge happens without the owner.

If a check fails, repair it yourself only when the repair changes no content: the spelling of a
marker, the form of a comment, the first line of `CLAUDE.md`. Tell the owner what you changed.
Any other repair, such as restoring a default, filling a DRAFT item or changing reviewed text, goes
to the owner first: show the change and wait until they say the review is done again. Then run
the checks again.

## 4. Record, commit and merge

The owner's word that the review is done approves the setup.

1. Append an entry to `tandem/project/decisions.md`: the date, "Setup review done", the owner's
   words that said so, the files reviewed, and "Reviewed state: the commit that adds this entry."
2. Commit the reviewed files, the copied Tandem files (all of `tandem/`, `AGENTS.md` and
   `CLAUDE.md`) and that entry together, in one commit on the `tandem-setup` branch.
3. If `git remote -v` shows no Git host, merge `tandem-setup` into the main branch locally, as a
   fast-forward or a plain merge. If it shows one, push the branch, open a pull request into the
   main branch, and merge it yourself once its checks pass. If branch protection requires an
   approval you cannot give, ask the owner to merge it. Tell the owner which you did.
4. The setup merge is not a task merge. It needs the setup checks in section 3 and nothing else:
   no gate, no tests or builds, no review rounds, and not the no-ff rule for task merges in
   `tandem/process/records.md`. It does not fire the `first-merge` trigger in
   `tandem/setup/deferred.md`.

## 5. The first plan

The setup agent plans the first goal itself, in its own context, following
`tandem/process/roles/planner.md`. It shows the owner the plan gate summary
(`tandem/process/roles/translator.md`) and keeps the full list for `tandem/project/plan.md`. The
list goes through the plan gate (`tandem/process/loops.md`) like any other. Planning may go ahead
while the setup pull request is open. No first-plan record lands and no builder starts until the reviewed
setup commit is on the main branch. No builder starts before the owner approves the list. The
approval and the approved list land as record-only commits (`tandem/process/records.md`).
