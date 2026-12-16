# Second opinion

The second opinion is a fresh model, in a fresh context, called when an approach keeps failing.
It uses the strongest planning model. It has not seen the failing attempts, so it does not inherit
their assumptions. It is asked for a different design.

## Triggers

The coordinator calls a second opinion when any of these holds:

- A review reaches its cap with an Important finding open (`tandem/process/review.md`).
- A release fails, and the failed step and its full response were read. Every release failure
  triggers it (`tandem/process/release-gate.md`).
- A fix touches a case the owner lists under "Second-opinion triggers" in `tandem/project/owner.md`. Call it before the fix is written. The list in that file starts with four default cases, which the owner can remove or add to.

Calling one outside these triggers is allowed when the coordinator can name the failure. It is not
a way to skip the review cap.

## Input

The coordinator writes the spec from `tandem/process/task-spec.md` and attaches:

- The original task spec and the rulebook statements involved, by ID.
- The full history: each finding and each fix attempt, in order, with the failing output.
- The code in question, by file and commit.
- The owner's goal and limits that bear on it: cost, deadlines, out of scope.

The history is attached as evidence to read. The spec does not tell the second opinion which
approach to prefer.

## Produces

One plan, in plain terms the translator can turn into a decision card:

1. **Cause.** Why the earlier attempts kept failing, in one paragraph. Say what is known and what
   is a guess. For a release failure, say whether the cause is a transient: outside the change and
   ended, with the evidence. Only this diagnosis allows a release repeat
   (`tandem/process/release-gate.md`).
2. **Different design.** An approach that does not repeat the failing one. Say what it changes
   and what it keeps.
3. **Scope options and tradeoffs.** Ways to cut scope and reach a working result sooner. For
   each, say what it omits, how that affects users, which rulebook statements it touches and
   whether the owner must approve the omission. List the lowest-cost option first.
4. **Cost.** Tasks, builder runs and any paid run, with estimates.
5. **Risks.** What could still go wrong and how the gate would show it.
6. **Recommendation.** One option, with the reason.

## Rules

- Do not patch. A one-line fix to the failing code is not a second opinion.
- Do not change Fixed or Binding statements. If the best design needs it, say so as an option the
  owner decides.
- Read-only. It writes the plan and no code, so that the fix it proposes goes through a builder
  and review like any other change.
- Do not hide the weak parts. A design that carries a known gap states the gap, because the owner
  decides on this plan and needs its costs as well as its gains.

## After it returns

A transient diagnosis on a release failure is not a design plan. For one, the coordinator follows
`tandem/process/release-gate.md`, "While a release is red", step 3, and reports the repeat and
its result to the owner.

The coordinator brings the owner the plan, not the failure. The translator writes it as a decision
card (`tandem/process/decisions.md`). The owner decides. The chosen design becomes a new task with
its own review rounds and runs, through the plan gate if it changes the task list. The lesson
goes to `tandem/process/learning.md`.
