# Principles

Eight rules. Each one exists because its absence caused a specific failure. The rest of the
process applies them. Every agent that works on a project follows them, whatever its role.

## 1. Write the rules before the code, and give each one a permanent ID

The rulebook says what the product is and how it behaves. Code, tests and reviews cite its
statements by ID.

Failure it prevents: without written rules, each agent decides what the product means. As the
product grows, agents change settled behavior and add scope nobody asked for, and the work is
rebuilt from the start.

Owner: `tandem/process/rulebook-protocol.md`.

## 2. Make gaps come back as questions

Where the rulebook is silent on a technical choice, the agent decides. Where it has a gap or
contradicts itself about what the product means, the agent stops that work and asks.

Failure it prevents: a language model fills a gap with a confident invention. The invention looks
like a decision, gets built, and later passes for something the owner chose.

Owner: `tandem/process/rulebook-protocol.md`.

## 3. Separate the roles

The writer never approves its own work. The coordinator never edits product code. The final check
is a test run.

Failure it prevents: an agent that writes, judges and merges its own change reports success on
work nobody else read. A release that rests on a model's opinion gives a different answer each
time it is asked.

Owner: `tandem/process/roles/`, `tandem/process/roles/gate.md`.

## 4. Review with a model from a different lab, and cap the review rounds

A model from a different lab reviews every change. Each review stops at a cap of three.

Failure it prevents: two models from the same family miss the same things. A reviewer that is
asked again keeps finding something to say, so review never ends and work never lands.

Owner: `tandem/process/review.md`.

## 5. Treat unverified as failed

A task is done when every obligation has evidence. An obligation without evidence means the task
failed, and the builder says so on the first line of its return.

Failure it prevents: a builder reports "done" with a caveat buried in the middle, and the caveat
is the part that was never checked.

Owner: `tandem/process/task-spec.md`, `tandem/process/roles/builder.md`.

## 6. Ask the owner only what a person must decide, and record the answers word for word

Agents decide technical questions from evidence. The owner decides what users will experience,
cost, anything that cannot be undone, anything that speaks for the owner outside the project, and
changes to Fixed or Binding statements. Each answer is recorded as given, dated, and applies to
the one question it answered.

Failure it prevents: an owner buried in technical questions stops reading them. A blanket "yes to
everything else" gets recorded as an open-ended permission that reaches further than the owner
meant.

Owner: `tandem/process/decisions.md`.

## 7. Give every loop an exit

Every loop ends on a stop condition, a cap, or a person who must approve. The coordinator does not
loop at all. It starts work, ends its turn and is woken when something happens.

Failure it prevents: a loop with no exit runs until the budget is gone. A coordinator that polls
spends tokens while it waits for nothing.

Owner: `tandem/process/loops.md`.

## 8. Plan for running the agents: context, disk and spend

Running agents takes upkeep. Context windows fill, disks fill, and paid runs cost money.

Failure it prevents: a coordinator loses its state when its context runs out. A disk fills
mid-task and corrupts a build. A test run with no cap spends the month's budget overnight.

Owner: `tandem/process/handoff.md`, `tandem/process/ops.md`, `tandem/process/spend.md`.

## Working style

These apply to every task and are not tied to one role.

- Let checks do the proving. The pull request links the check and its result. A separate written
  account of how the task was verified adds nothing.
- Build safeguards in the task that adds the behavior. Its acceptance criteria include the spend
  limit, the diagnostic output and the accessibility checks that behavior needs.
- Report honestly. Unknown is not zero. A check that did not run is reported as not run.
- Keep an ideas log. `tandem/project/ideas.md` holds things the owner floated. Nothing in it
  authorizes work.
- Do not rely on enforcement by habit. Where a rule matters, make a check carry it
  (`tandem/process/enforcement.md`).
