# Learning

The learning loop (`tandem/process/loops.md`) turns a failure into a written rule so the same
failure does not happen twice.

## Review repeat mistakes

At the start of each goal, the coordinator looks back over work merged since the last pass.
For the first pass use the completed work available. Record the range in
`tandem/project/plan.md` so the next pass knows where to start. A task can pass its review
while the same defect keeps turning up on other tasks.

1. Read the findings from all rounds, including fixes before merge, alongside the diffs, test
   output and decisions. Keep a link to each example. Mark missing evidence and exclude
   disproved claims. A clean final verdict alone hides the mistakes the fixes removed.
2. Group by what went wrong and what check would have caught it. Count distinct tasks affected,
   once per group, even when several reviewers saw it. Rank repeats by reach and harm. Compare
   with the previous pass to see which returned despite a check.
3. For each repeat, try the smallest wrong behavior against the existing checks. Find out
   whether a test is missing, passes for the wrong reason or never runs. Where a test cannot
   decide, write a question a reviewer can answer from evidence.
4. Use the lesson form below. Put any reviewer question in the next relevant review spec. Propose
   missing or stronger tests as test-only work through the plan gate. Show that each catches
   the old fault and passes on the fix. If the fault is still present, report it separately.
5. Close the pass with the range, groups, evidence, checks and outstanding work in the plan,
   even if no mistake repeated. Next time, check whether those changes caught the same fault.

## Audit the instructions

On the same pass, check the instructions agents actually receive. Copies of a rule can drift
apart. A shorter version can quietly change who must do what.

1. Trace each role's reading order from the entry file through the briefs, templates and
   linked rules. Include instructions inserted by the tool. Note what each role sees twice
   and what it never sees.
2. For each proposed cut, put the original beside the shorter wording and cite the decision,
   incident or rule it serves. Cut empty introductions, stale counts and repeated explanations.
   Replace a duplicate with a pointer only if that reader can follow it when the rule applies.
3. Compare who acts, what triggers the action, what must be read and when, the order of steps,
   limits, exceptions, evidence and who may approve. Try a case inside the rule and one just
   outside it against both texts. Check links and anything a tool reads by name. Keep exact
   quotes, decision references and the reason a rule exists.
4. Keep the original wherever the answer changes or is unclear. Send any proposed change of
   meaning separately to the owner. Show the cuts by file with their reasons and the checks
   made. Route project edits under `tandem/process/records.md`. Leave fixed Tandem files
   alone and use the upstream process below for lessons about them.

## What is a lesson candidate

A stop or a correction in any loop: a review that reached the cap, a failed release, a failed
paid run, an owner correction, a rulebook gap, a worker that added or skipped work. When a task
ends in one of these, the coordinator decides before closing the task whether it holds a lesson.

A lesson exists when a specific, checkable rule would have prevented the failure. These are not
lessons: a one-off typo, a transient that did not recur and has a named cause, a failure the
existing rules already cover and the agents did not follow. For the last one, check why the rule
was missed. A rule that agents skip needs a check that enforces it
(`tandem/process/enforcement.md`), not a second copy of the rule.

If a candidate is not worth a rule, write one line in `tandem/project/plan.md` under the task:
"Lesson considered, no rule", with the reason.

## Writing the rule

Add an entry to `tandem/project/learnings.md`. Entries are dated and never edited after they are
written.

```text
YYYY-MM-DD
What happened: <one sentence, no blame>
Cause: <what the evidence shows>
Rule: <one imperative sentence a reviewer can check>
Applies to: <role or step>
Held by: <the check, spec field or template line that carries it, or "habit">
Source: <pull request, card number or release record>
```

- The rule is one sentence in the imperative. A rule that needs a paragraph is two rules or an
  unclear lesson.
- Prefer a rule a check carries. Put it in a spec template line, a gate check or a review check
  list before relying on agents to remember it. Mark "habit" only when nothing can carry it.
- Do not repeat a process rule or a rulebook statement. Cite its file or ID.
- To retire or replace a rule, add a new entry that names the old one and says why. Do not delete
  the old entry.

## Getting the rule to the workers

Workers do not read `learnings.md` unless told. The coordinator copies each rule that bears on a
task into that task's spec, under Read first or Must not
(`tandem/process/spec-discipline.md`). The planner reads the file before writing a task list.

## Precedence

A project lesson cannot override a process file or a Fixed or Binding statement. If a lesson
needs the process to differ, the coordinator sends the owner a decision card. If the owner
agrees, the departure goes in `tandem/project/overrides.md` with the owner's reason.

## Lessons about the process

A product lesson stays in `learnings.md`. A lesson about the process, such as how roles hand work
over, how review ends, what the gate checks, how specs are written or how decisions are asked, is
a candidate for upstream. Tag its entry `upstream candidate`.

To send one upstream:

1. Write it as the upstream repository's `CONTRIBUTING.md` asks: what failed, what the rule
   prevents, and the change proposed.
2. State it without product detail. Remove product and company names, data, file paths, people
   and anything a reader could trace to this project.
3. Show the owner the text. Sending it is publishing, so the owner approves it first.

The agent does not send it on its own. The project keeps using its own rule while upstream decides.
