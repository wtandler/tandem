# Final review

The final review is one review on the exact final commit of a task, given the task spec. It
confirms that what will merge is what was reviewed and that nothing slipped in after the last
round. The coordinator records its result where the merge can see it.

## When it runs

After the correctness review has no Important finding open and the builder's last commit is in.
Which later commits make the result stale, and how many runs a task gets, are in
`tandem/process/review.md`.

## Who runs it

Any review the project's agent can run on a fixed commit with the spec as input. This process
names no tool. It runs in a fresh context that has not seen the builder's conversation or the
earlier review rounds. Use a model from a different lab than the builder, or the single-lab
fallback in `tandem/process/roles/reviewer.md` (`tandem/project/routing.md`).

## Reads

- `tandem/process/reviewer-rulebook.md` for the shared checks and finding format.
- The task spec.
- The exact final commit, named by its full ID, and the diff from the base branch.
- The record of the correctness review, to confirm each earlier Important finding is closed.
- Every builder return for the task, from the build and each fix round, with the checks the
  builder ran and their output. The coordinator attaches them to the spec. They are evidence to
  check against the diff, not a conclusion.
- Output of the fast check run on that commit.

## Checks

1. The commit under review is the branch head. Confirm the ID.
2. Every obligation in the spec has the evidence `tandem/process/spec-discipline.md` allows: a
   test that passed on this commit, or the manual check the spec names, with what was seen.
3. Each earlier Important finding is one of three kinds in the correctness review record. One
   marked fixed is fixed in the code, not only marked so. One closed by evidence comes with a
   command and its output: check that evidence against this commit, and reopen the finding only
   if the evidence is wrong. One set aside near a deadline is a follow-up in the spec's Records
   field and meets the limits for setting aside (`tandem/process/review.md`).
4. No file outside May edit changed, except the record changes the spec's Records field lists.
   Check each of those against its source and accept exactly those. Any other file outside May
   edit is a finding. No behavior outside Change was added.
5. Must not holds.
6. Fixed and Binding statements the spec cites are met.

The tags and the meaning of Important are in `tandem/process/review.md`. A finding is given once.

## Result

Return the result in this form. The coordinator copies it into the pull request, or the
equivalent record the project's branch protection reads (`tandem/process/enforcement.md`).

```
Verdict: no Important open   |   Important open (list)
Commit: <full ID>
Final review
Run: <n>
Reviewer: <tier and lab>
Counts: Important <n>, Nit <n>, Pre-existing <n>
Findings: <use tandem/process/reviewer-rulebook.md, including its clean result when none>
```

A verdict of "no Important open" counts only for the commit it names, or a commit its verdict
carries to (`tandem/process/review.md`). If the result is Important open, the coordinator starts a
fix round, counted as `tandem/process/review.md` says.

## Rules

- Read-only, because a reviewer that edits becomes a builder whose work nobody reviews. It
  changes nothing in the repository: no edits, pushes or merges. It runs only the
  checks its spec's May run field names. It delivers its return the way the spec's Return field
  says.
- It does not re-argue findings the correctness review already closed, unless the code shows they
  are not fixed.
- It does not pass a task on the builder's say-so or on a summary. A summary is a claim, and the
  review exists to check claims against the commit.
- It does not replace the gate. A green gate on the exact commit is a separate requirement
  (`tandem/process/roles/gate.md`).
