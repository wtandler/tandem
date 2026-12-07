# Learning

The learning loop (`tandem/process/loops.md`) turns a failure into a written rule so the same
failure does not happen twice.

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
