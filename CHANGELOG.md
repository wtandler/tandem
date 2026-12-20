# Changelog

One entry per tagged version. Each says what changed in `tandem/process/`, `tandem/setup/` and
`tandem/adapters/`, and whether projects must act. A project reads the entries after its own
version when it updates (`tandem/setup/update.md`).

## 0.3.0

All reviewers use one rulebook. New user-visible tasks start with an acceptance test that
stays fixed through merge. The learning loop now looks for repeat mistakes and checks which
instructions can be shortened without changing a rule.

Projects must act. Propose a task to add the landing check in `tandem/process/acceptance-tests.md`
to every merge route and record it in `tandem/project/gate.md`. Follow
`tandem/process/enforcement.md` for the owner settings and the checks to try.

## 0.2.0

Lessons from running the process on a real build, and a light version for work that is not
software.

- Process: specs open with the agent, model and effort, then the outcome and why it matters; each
  rule in a spec carries its reason and scope; specs ask for a result and a short explanation, not
  written-out reasoning (`tandem/process/spec-discipline.md`, `tandem/process/task-spec.md`).
  Shared test files hold no hand-counted totals.
- Process: pacing is set by routing only, and no agent is told it is on a budget; the coordinator
  runs on the mid-tier model, named explicitly at start; usage is checked every day with step-down
  levels, for subscription allowances and for pay-per-token ceilings (`tandem/process/spend.md`).
- Process: reviewers report every finding and the coordinator filters; a cheap check from a
  different lab runs before each final review run; near a deadline where the owner said scope
  gives, rare-case findings may be set aside as follow-ups (`tandem/process/review.md`).
- Process: one coordinator at a time, with a hand-back after temporary cover, and handoffs carry
  the last usage reading (`tandem/process/handoff.md`); a workspace sweep in three groups
  (`tandem/process/ops.md`); a release run by hand once a fix for a red release lands
  (`tandem/process/release-gate.md`).
- Adapters: the Orca coordinator starts on the mid-tier model; both adapters place the new check.
- New: `tandem-lite/`, a block of rules of about 480 words, four memory files, an optional
  translator and a setup guide, for documents and analysis made in an assistant's project
  feature. It enforces nothing.

Projects must act: yes. Update does not write project files, so `tandem/setup/update.md` turns
these into proposed edits for the owner. In `tandem/project/routing.md`: set the coordinator row
to the mid-tier model, named explicitly, and add the row "Check before final review". In
`tandem/project/budget.md`: add the "Usage levels" section, filling how the project pays and any
allowance from the owner's spend answer in `tandem/project/decisions.md`, with the default levels.

## 0.1.0

First version.

- Process: roles, the rulebook protocol, task specs and spec discipline, review, the five loops,
  the release gate, failures, decisions, handoff, spend, ops, records, learning, and a guide to
  enforcement.
- Setup: read and draft, five questions, the owner's review, deferred decision cards, and the
  update procedure.
- Adapters: Orca, and running the process by hand.

Projects must act: no. New projects set up from `tandem/setup/START.md`.
