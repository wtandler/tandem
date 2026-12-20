# Reviewer rulebook

Use this for correctness rounds, the check before final review and every final review.
The role brief and `tandem/process/review.md` set the scope of each pass, including what to
recheck. Apply the questions below within that scope alongside the spec's obligations.
Report problems even when no question covers them.

## What to return

Lead with the verdict and full ID of the commit you read. Count findings by tag. Report every
finding, including defects you notice in unchanged code. The coordinator decides which need action.
A reviewer who filters out small problems can discard a real defect by mistake.

Use the tags in `tandem/process/review.md`. Give each finding once.

```text
Tag: Important | Nit | Pre-existing
Where: <repository path and line, or design>
Scenario: <the action or input that exposes the problem>
Observation: <what a person or check sees, and what was expected>
Evidence: <the code, assertion or output that shows it>
Why it blocks: <kind of Important, or None>
```

For an omission, cite where the behavior belongs. For `Where: design`, give the path and line
that show the problem in Evidence. If there are no findings, say what you checked and what you
could not verify. Name any earlier finding still open without reporting it again.

## Questions to ask where they apply

1. What small change would make the implementation wrong? Which assertion would then fail?
2. What observation proves the action reached the branch the test claims to exercise?
3. When a saved or derived value is used again, are its sources and the user's permissions
   still valid? Check what happens after work resumes.
4. Can two different sequences of events produce the same message? Does the message claim
   a cause that only one sequence proves?
5. Compare changed promises, examples and preconditions with the behavior, including exceptions.
   Check instructions, comments and documentation too.
6. Which existing tests cover the changed code? Did they run with the changes together on
   this commit?
7. If the change accounts for costs, what independent record confirms the starting balance?
8. Does the runner that actually selects the work allow enough time for the slowest case seen?
9. If a secondary step fails, can the user still rely on the main result? Would a retry pay
   for the same work twice?
10. A query returns only a few results. What bounds the work it does to find them?
11. For a changed instruction, which decision or failure supports it? Does it apply to the
    people or agents who will read it?
12. Do the title, reported failures and remaining work in the pull request match the final
    diff and test output?
13. For a locked test, compare the protected paths with the approved baseline and check the
    named test's result on this commit (`tandem/process/acceptance-tests.md`). Does the test
    still prove the approved example?
