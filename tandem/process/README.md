# Process index

These files are the fixed process. They are the same in every project and update from upstream.
Do not edit them in a project. Where a project must differ, the owner records the difference and
the reason in `tandem/project/overrides.md`. Read that file after any process file. A departure
named there applies to this project.

Every file is short enough to load on its own. Each rule lives in one file, and other files point
to it. This index restates no rule.

The rules hold only as far as they are enforced. A review that nothing checks gets skipped.
`tandem/process/enforcement.md` lists which rules must be mechanical and how to set them up.

## Read order by role

| Role | Reads, in order |
|---|---|
| Coordinator | This index, `tandem/process/principles.md`, `tandem/process/roles/coordinator.md`, then the files below as each comes up. Always loaded: `tandem/project/owner.md`, `goals.md`, `budget.md`, `routing.md`, `plan.md`. |
| Planner | `tandem/process/roles/planner.md`, `tandem/process/rulebook-protocol.md`, `tandem/process/spec-discipline.md`, the plan gate in `tandem/process/loops.md`, `tandem/project/goals.md`, `tandem/project/routing.md`, `tandem/project/rulebook/00-map.md`, `tandem/project/learnings.md`. |
| Builder | `tandem/process/roles/builder.md`, its task spec, and the files the spec lists under Read first. Nothing else. Lessons that bear on the task are in the spec (`tandem/process/learning.md`). |
| Reviewer | `tandem/process/roles/reviewer.md`, `tandem/process/review.md`, `tandem/process/reviewer-rulebook.md`, the builder's task spec, the diff. |
| Final review | `tandem/process/roles/final-review.md`, `tandem/process/review.md`, `tandem/process/reviewer-rulebook.md`, the builder's task spec, the exact final commit. |
| Second opinion | `tandem/process/roles/second-opinion.md`, its spec, and the history the spec attaches. |
| Translator | `tandem/process/roles/translator.md`, `tandem/process/decisions.md`, `tandem/process/handoff.md`, `tandem/project/owner.md`. |
| The gate | `tandem/process/roles/gate.md`, `tandem/process/release-gate.md`, `tandem/project/gate.md`. |

A worker loads its own brief, its spec and the files the spec names. The coordinator puts into the
spec everything else the worker needs (`tandem/process/spec-discipline.md`).

## When the coordinator reads each file

| File | Read when |
|---|---|
| `tandem/process/rulebook-protocol.md` | Before planning, and whenever a gap or contradiction comes up. |
| `tandem/process/task-spec.md` | Before writing any spec. |
| `tandem/process/spec-discipline.md` | Before writing any spec. |
| `tandem/process/acceptance-tests.md` | When planning a user-visible change, approving its test and landing it. |
| `tandem/process/reviewer-rulebook.md` | When writing a review spec, including the check before final review. |
| `tandem/process/review.md` | When a builder reports and when a review returns. |
| `tandem/process/loops.md` | At the start of a goal, and when unsure where a piece of work stands. |
| `tandem/process/release-gate.md` | Before the first builder spec (the done check names its commands), and before every merge and release. |
| `tandem/process/failures.md` | When a command, check or release fails. |
| `tandem/process/decisions.md` | Before anything goes to the owner. |
| `tandem/process/handoff.md` | When the translator or the coordinator sees context running long. |
| `tandem/process/spend.md` | Before any paid run, before starting a batch of workers, and at the first wake each day. |
| `tandem/process/ops.md` | Before a heavy job, after a merge, at the start of each goal, and at the first wake each week. |
| `tandem/process/records.md` | When deciding where a piece of state is written. |
| `tandem/process/learning.md` | At the start of each goal and after a stop, failure or owner correction. |
| `tandem/process/enforcement.md` | At setup review, and before the first merge. |

## Terms

| Term | Defined in |
|---|---|
| Statement, Fixed, Binding, Guidance, rule ID | `tandem/process/rulebook-protocol.md` |
| Task spec, obligation, workspace | `tandem/process/task-spec.md` |
| Important, Nit, Pre-existing | `tandem/process/review.md` |
| Plan gate | `tandem/process/loops.md` |
| The gate, fast check, release gate, known-gaps baseline | `tandem/process/release-gate.md` |
| Decision card | `tandem/process/decisions.md` |
| Handoff | `tandem/process/handoff.md` |

## All files

- Principles: `tandem/process/principles.md`
- Rulebook: `tandem/process/rulebook-protocol.md`
- Roles: `tandem/process/roles/coordinator.md`, `planner.md`, `builder.md`, `reviewer.md`,
  `final-review.md`, `second-opinion.md`, `translator.md`, `gate.md`
- Specs: `tandem/process/task-spec.md`, `tandem/process/spec-discipline.md`
- Acceptance tests: `tandem/process/acceptance-tests.md`
- Reviewer rulebook: `tandem/process/reviewer-rulebook.md`
- Review and loops: `tandem/process/review.md`, `tandem/process/loops.md`
- Release and failures: `tandem/process/release-gate.md`, `tandem/process/failures.md`
- Owner and records: `tandem/process/decisions.md`, `tandem/process/handoff.md`,
  `tandem/process/records.md`, `tandem/process/learning.md`
- Running the agents: `tandem/process/spend.md`, `tandem/process/ops.md`,
  `tandem/process/enforcement.md`
