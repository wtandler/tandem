# The five questions

Step 2 of setup (`tandem/setup/START.md`). Ask these five questions before any agent changes
product code or starts work. Reading and drafting go ahead. Ask nothing else up front. Everything
else waits for its trigger in `tandem/setup/deferred.md`.

Never ask the owner to pick a model, an agent or a framework. The coordinator decides those from
evidence and from what is installed.

## How to ask

- Ask one question at a time, in the order below. Wait for the answer before asking the next.
- With each question, show your draft answer from step 1 if you have one, with its sources, and
  the default.
- Record each answer in `tandem/project/decisions.md` before writing it anywhere else, in the
  entry form in `tandem/process/decisions.md`.
- If the owner skips a question, record that it was skipped and the default that now applies.
- An answer applies only to its own question. Do not read it as consent to anything else.
- If an answer is unclear, ask one follow-up about that answer only.
- After all five questions are answered or defaulted, draft the rulebook area files for the goal
  in question 1 (`tandem/setup/read-and-draft.md`, The rulebook). If a roadmap gave a draft goal
  and the owner's answer differs, draft from the answer.
- Then write each answer into the files it fills, replacing their DRAFT markers. Mark each item
  `<!-- from: tandem/project/decisions.md -->`.

## 1. The goal

Ask: "What is the goal for the next phase of work, and how will you measure that it is met? Name
outcomes a test or a person can check."

Default if skipped: none. Setup cannot finish without a goal. Tell the owner setup waits for one,
and stop until they give it.

Fills: `tandem/project/goals.md` (current goal and measures) and `tandem/project/plan.md`
(current goal). Each measure becomes one of two things:

- A statement, when it describes behavior the product must keep after this goal. Write it in the
  area file as `Binding (proposed)` and cite its ID in `goals.md`, marked `(proposed)`.
- An acceptance check, when it only marks this goal as met. Write it in `goals.md`.

## 2. What is off-limits

Ask: "What is off-limits? Things no agent may touch, change or do; parts of the product out of
scope for now; constraints not open to discussion (language, platform, hosting, where data lives,
compliance, licences)."

Three never-do items go into `tandem/project/owner.md` whatever the answer. The owner's answer
adds to them. Drop one only when the owner removes it by name.

- No deleting user data.
- No rewriting published history.
- No publishing or sending anything outside the repository. Asking or reporting to the owner is
  allowed.

Default if skipped: the constraints drafted in step 1, plus the three items above.

Fills three files. Put each item of the answer in exactly one of them, never in two.

- `tandem/project/rulebook/01-fixed.md`: one Fixed statement per lasting product constraint, such
  as language, platform, hosting, where data lives, compliance or licence.
- `tandem/project/owner.md` (never-do list): each prohibition on what agents may touch or do.
- `tandem/project/goals.md` (out of scope): each part of the product left out for now, and each
  constraint the owner frames as temporary ("yet", "for now", "this goal"). A temporary
  constraint is never Fixed.

## 3. Spend limits

Ask: "What are your spend limits? Monthly ceiling for model use (subscriptions only, or API spend
too), for CI or cloud, and the most one paid run may spend before it stops itself."

Default if skipped: subscriptions only, no pay-per-token spend; no paid runs without asking.

An answer of "subscriptions only, no paid runs" settles the spend question. Write it on each
ceiling line in `budget.md` that it covers, as given. Numeric ceilings are then not needed: do
not ask for them, and do not list them as unknowns in the review summary.

Fills: `tandem/project/budget.md`. The coordinator derives builder concurrency from these limits,
default 2, and writes it there.

## 4. What needs your approval

Ask: "What needs your approval? Here is the default list and the standing permissions. Add,
remove or change items." Show both lists below in full.

Default approval list:

- Anything users will see or experience.
- Spend above the caps.
- Anything that cannot be undone.
- Anything outside-facing: publishing, sending, spending, speaking for the owner.
- Changes to Fixed or Binding statements.
- Sign-in, permissions, or data leaving the system.
- Screen changes before merge, with screenshots.
- The task list for every goal (the plan gate).

Default standing permissions:

- Merge a change when its required check is green on the exact commit and its review is
  recorded.
- Clean up finished workspaces: a landed task's worktrees, dependencies and build output, under
  the checks in `tandem/process/ops.md`.
- Batch releases on the agreed cadence, once one exists.

Default if skipped: both lists as shown.

Fills: `tandem/project/owner.md`.

## 5. Which dates matter

Ask: "Which dates matter? For each: hard or soft, and what gives if it is at risk (scope, cost or
the date)."

Default if skipped: no deadlines.

Fills: `tandem/project/goals.md` (deadlines).
