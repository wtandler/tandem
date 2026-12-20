# Task spec templates

The coordinator fills one template per worker. A template names every field. Write "None" in a
field that has nothing. Do not delete a field. Replace each `<...>` with real content.

The worker has no access to the coordinator's memory, so the filled spec is everything it knows.
The rules for filling it are in `tandem/process/spec-discipline.md`. A filled spec is kept as a
record (`tandem/process/records.md`).

An orchestrator or manual setup adds delivery fields around these. These fields stay the same.

## Builder spec

```text
Routing: <agent, model and effort from tandem/project/routing.md; tier, and why if above mid-tier>
Task: <id> - <one-sentence outcome a person can check>. Why: <what it is for, in one sentence>
Workspace: <path of the isolated workspace to create, the branch name, and the base branch>
Read first: <files to read in full, and the rule IDs to read in the rulebook>
Change: <the behavior to build, described by what it does, not by code to write>
Obligations:
  O1: <specific behavior a test must prove> (rule <ID>)
  O2: <behavior> (rule <ID>). Manual check: <what to do and what must be seen>, only where no
    test can check it
  O3: <...>
Acceptance test: <example or reported fault, test name, command, expected result, protected
  paths and any existing test. Wait for approval under tandem/process/acceptance-tests.md>
Interfaces other tasks rely on: <names, signatures and formats this task provides or uses,
  written out in full and identical in the other task's spec; or None>
May edit: <exact list of files>
Records: <the record changes the coordinator will add to this task's pull request, each with its
  source, such as a follow-up in tandem/project/plan.md; or None. Never the Landed line, which is
  written after the merge. The builder does not make them (tandem/process/records.md)>
Must not: <edit any file not in May edit; change the rulebook; add a dependency; add behavior
  outside Change; plus anything task-specific, with its reason. An owner-approved change drops
  only its own item and cites its decision entry (tandem/process/spec-discipline.md)>
Done when: <the fast check command passes; each obligation has its evidence; a draft pull
  request is open for the branch, or with no Git host the work is committed on the local branch
  (tandem/process/records.md)>
Return: <the return block below, filled in>
Ask instead of guessing when: <a gap or contradiction in the rulebook; a conflict between this
  spec and a statement; a needed file outside May edit; an interface that differs from this spec;
  a command that fails for a reason this spec does not explain>

Any obligation you did not verify means this task failed.
```

### Return block (builder)

```text
Status: done | failed
Task: <id>
Commit: <full ID>
Branch and pull request: <name and link; with no Git host, the branch name only>
Fast check: <command>, <pass or fail>, <the relevant output>
Obligations:
  O1: verified | unverified. Evidence: <test name, command and result; or, for a manual check,
    what was done and what was seen>
  O2: <...>
Acceptance test: <baseline ID and results before the change and on this commit, with gaps>
Files changed: <list>. Outside May edit: none | <list and why>
Pre-existing problems seen: <none | list, not fixed>
Questions: <none | list>
```

Status is `done` only if every obligation reads `verified`.

## Fix round spec

```text
Routing: <agent, model and effort from tandem/project/routing.md>
Task: <id> - fix round <n> for the findings below. Why: <what this task is for, one sentence>
Workspace: <the existing branch and workspace of the task>
Read first: the original task spec for <id>; the findings below; the files they name, in full
Change: <fix each finding. For each, also find and fix the same defect elsewhere in May edit
  (fix the class, not the line). Report the same defect outside May edit.>
Findings:
  F1: Important. <file>:<line>. <what is wrong>. <evidence>
  F2: <...>
Obligations:
  O1: F1 is fixed, shown by <a test or check that fails before the fix and passes after>
  O2: <...>
  O3: every obligation of the original spec still holds
Interfaces other tasks rely on: <as in the original spec, unchanged; or None>
May edit: <original list except locked paths. Give baseline ID and protected paths here>
Must not: <as in the original spec; make any change unrelated to the defect class of a finding
  below; reopen a finding marked Nit or Pre-existing>
Done when: <the fast check passes; each finding has its evidence; the branch is pushed, or
  committed with no Git host>
Return: <the builder return block, with one line per finding>
Ask instead of guessing when: <as in the original spec; also a finding that cannot be fixed
  without a file outside May edit, or one that looks like a design problem>

Any obligation you did not verify means this task failed.
```

## Correctness review spec

```text
Routing: <agent, model and effort from tandem/project/routing.md>
Task: <id> - correctness review, round <n>. Why: <what this task is for, one sentence>
Workspace: read-only access to <repository> at <full commit ID>
Read first: tandem/process/reviewer-rulebook.md, full builder spec and cited statements,
  full builder return to verify, <approved baseline ID, paths and result or None>
Review: <round 1: the whole diff from <base> to <commit>.
  Round 2 or later: only the commits from <last reviewed commit> to <commit>.>
Earlier findings: <none | each earlier finding with its tag and its status: open, fixed, set
  aside near a deadline, or closed by evidence with the command and output. Do not repeat them.>
May run: <none | the read-only checks the reviewer may run, as exact commands, such as the fast
  check. A read-only check changes no tracked file.>
Checks: each obligation has the evidence the spec names; nothing missing; nothing extra; Must
  not holds; cited statements are met; interfaces match; nothing wrong or unsafe; the builder's
  return matches the diff
Must not: change anything in the repository; push; comment on the pull request; repeat an
  earlier finding; raise a Nit as a blocker
Return: the verdict, commit, counts and findings in tandem/process/roles/reviewer.md
Ask instead of guessing when: the spec is unclear about what was required; a rulebook gap or
  contradiction appears
```

## Final review spec

```text
Routing: <agent, model and effort from tandem/project/routing.md>
Task: <id> - final review, run <n>. Why: <what this task is for, one sentence>
Workspace: read-only access to <repository> at <full commit ID>
Read first: tandem/process/reviewer-rulebook.md, full builder spec and correctness records,
  all build and fix returns in full with commands and output, <approved baseline ID, paths
  and result on this commit or None>
Review: the whole diff from <base> to <full commit ID>, and the fast check output for that commit
  (every run, tandem/process/review.md)
May run: <none | as in the correctness review spec>
Checks: the commit is the branch head; every obligation has the evidence the spec names: a test
  that passed on this commit, or the manual check the spec names, with what was seen; earlier
  Important findings marked fixed are fixed in code, and those closed by evidence have evidence
  that holds on this commit; each file outside May edit is a change the spec's Records
  field lists and matches its source, and no other file outside May edit changed; Must not holds;
  cited statements are met
Must not: change anything in the repository; push; merge; pass a task on a summary
Return: the record in tandem/process/roles/final-review.md, with the full commit ID
Ask instead of guessing when: the commit under review is not the branch head; the spec is unclear
```

## Second opinion spec

```text
Routing: <agent, model and effort from tandem/project/routing.md>
Task: <id> - second opinion on <the failing approach, in one sentence>. Why: <what it is for>
Workspace: read-only access to <repository> at <commit ID>
Read first: the original spec; the rulebook statements <IDs>; the history attached below; the code
  at <files>
History: <every finding and every fix attempt in order, and the full failing output>
Limits: <the owner's goal, cost limit, deadlines and out-of-scope items that bear on this>
Produce: a plan with: the cause (what is known, what is a guess); a different design; the scope
  options and tradeoffs (what each omits, the effect on users, which need owner approval); the
  cost; the risks; one recommendation
Must not: change anything in the repository; patch the failing approach; change Fixed or
  Binding statements; hide a gap
Return: the plan in the form in tandem/process/roles/second-opinion.md
Ask instead of guessing when: the history leaves the cause unclear and a question would settle it
```
