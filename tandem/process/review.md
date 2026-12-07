# Review

AI reviewers raise findings for as long as they are asked. These rules make review end. They apply
to the correctness review (`tandem/process/roles/reviewer.md`) and the final review
(`tandem/process/roles/final-review.md`).

## Tags

Tag every finding.

**Important.** Only Important findings block a change. A finding is Important when it is one of:

- wrong or unsafe content or behavior, including security and permission errors;
- lost data;
- a broken rule: a Fixed or Binding statement, or the spec's Must not;
- a test that does not test what it claims, which includes an obligation without the evidence
  `tandem/process/spec-discipline.md` allows;
- work outside the spec: a changed file outside May edit, other than the record changes the
  spec's Records field lists, or behavior outside Change.

**Nit.** A matter of style, naming, taste or a possible improvement. A Nit never blocks. The
coordinator drops Nits. They are not sent to the builder.

**Pre-existing.** A problem that was there before the change. It does not block. The coordinator
records it as a follow-up in `tandem/project/plan.md`. The task does not fix it.

If unsure between Important and Nit, test it: if the owner would be harmed or misled when this
merges, it is Important. If it is a better way to do something that already works, it is a Nit.

## Where findings go

The coordinator routes each Important finding.

- **A finding that names a file and a line** goes to a fix round. The coordinator writes a fix
  round spec (`tandem/process/task-spec.md`) and sends it to the builder on the same branch.
- **A finding about design or intent** (the approach conflicts with a statement, the spec was
  misread, or no single line fixes it) goes back to the builder, with the original spec and the
  finding. If the builder cannot resolve it, the coordinator rewrites the spec.
- **A rulebook gap or contradiction** found in review is not a finding. It goes through
  `tandem/process/rulebook-protocol.md`.
- **A finding the coordinator disproves by running it** is closed with that evidence: the
  command and its output, showing the claimed behavior does not occur. It goes to no fix round.
  The review record lists it as closed, with the command and the output. The next round's spec
  lists it under Earlier findings as closed, with the same evidence. Only a claim about behavior
  that a command can show closes this way. A closed finding is not open.

## Fix the class, not the line

A fix round fixes the defect wherever it occurs in the files the builder may edit, not only at the
reported line. The builder reports instances outside May edit instead of editing them. This keeps
the next round from finding the same defect at the next line.

## Rounds and runs

Each task has two reviews. Each keeps its own count and its own cap of three.

| Review | What each pass reads | Cap |
|---|---|---|
| Correctness review | Round 1: the whole diff against the spec. Later rounds: only the diff since the last reviewed commit, and whether each earlier finding was fixed. | Three rounds |
| Final review | Every run: the whole diff from the base branch to the final commit, given the spec. | Three runs |

- The final review runs only when the correctness review has no Important finding open.
- A fix for a final review finding is a new commit. It takes a correctness round on the new
  commits, then a new final review run. Each counts against its own cap.
- **Never repeat a finding.** A finding already raised is not raised again. A finding still
  unfixed is named, not restated.

## Commits after review

- A clean update from the base branch, made with no conflict and no hand edit, keeps both
  verdicts. The gate runs again on the new head. The coordinator adds the new head to the review
  record in the pull request (`tandem/process/enforcement.md`). Known limit: two changes that each
  merge cleanly can still interact wrongly. The gate on the exact head catches that. Review does
  not.
- A conflict resolution or any other edit is a new commit that needs review, as a fix does.
- A coordinator commit that makes only the record changes the spec's Records field lists, made
  before the final review (`tandem/process/records.md`), needs no correctness round. The final
  review checks it against that field (`tandem/process/roles/final-review.md`).
- Which record-only commits keep both verdicts, and which send a task back for review and the
  gate, is in `tandem/process/records.md`, "Which records keep earlier results".

## The cap

A third correctness round or a third final review run that still finds an Important finding ends
the fix loop. So does a fix that would need a fourth of either. Then:

1. The coordinator stops the fix loop. No fourth round or run starts.
2. It calls a second opinion (`tandem/process/roles/second-opinion.md`) with the full history.
3. It brings the owner the second opinion's plan, not the failure, as a decision card
   (`tandem/process/decisions.md`).
4. The owner decides. What happens next is in `tandem/process/roles/second-opinion.md`.

A project that wants a different cap writes it in `tandem/project/overrides.md` with the owner's
reason.

## When review is done

A task passes review when the correctness review and the final review each report no Important
finding open on the commit that will merge, or on a commit whose verdicts carry to it under the
rules above. The coordinator then checks acceptance as `tandem/process/roles/coordinator.md` says.
The coordinator records each review in the pull request, or where `tandem/process/records.md`
puts it with no Git host, copied from the reviewer's return: commit, review, round or run, counts
by tag, verdict, and each finding closed by evidence. The merge needs that record
(`tandem/process/enforcement.md`).

## Independence

The reviewer comes from a different lab than the builder, so the two do not share training. Two
models from the same family miss the same things. With only one lab available, the fallback is
in `tandem/process/roles/reviewer.md`. A reviewer never sees the builder's conversation. The
builder never reviews its own work, and the coordinator never reviews in place of the reviewer.
