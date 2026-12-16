# Tandem Lite

Tandem Lite is a short set of working rules for people who use an AI assistant's project feature
to produce documents, analysis and presentations rather than software. It keeps the parts of
Tandem that do not need code: the owner approves the plan, a person makes the decisions a person
has to make, nobody approves their own work, and nothing counts as done without evidence.

The first target is projects in the GitHub Copilot app. The rules are plain text, so another
assistant can use them if its projects keep files, run separate sessions and let you choose the
model.

## What is in the folder

- `tandem-lite/instructions.md`: the rules, about 480 words. Paste them into a project's first
  message and keep them in the project as a file. Each rule carries its reason.
- `tandem-lite/memory/`: four short files the assistant keeps current. The brief says what the
  project is for. The plan holds the approved tasks and their status. The decisions file holds the
  owner's answers word for word; entries are only ever added. The lessons file holds rules learned
  from mistakes.
- `tandem-lite/translator.md`: an optional second session that turns the assistant's reports
  into plain language.
- `tandem-lite/setup.md`: setup, with the three questions the assistant asks at the start.

## What evidence means here

Every claim cites its source. A model from a different AI company then checks every fact and
figure against those sources, in a separate session. If only one company's models are available,
a different model from the same company does the check, and the result is labelled weaker.
Models from one company tend to share mistakes, so they miss them in each other's work.

## What it leaves out

Tandem Lite has no test gate, workspaces, branch protection, spend or disk upkeep, second-opinion
role, rule tiers or orchestrator adapter. Those exist to build and ship software. If you are
building software, use Tandem itself (the `tandem/` folder and the repository README).

## What it cannot do

Nothing enforces these rules. Tandem backs its rules with a test run and branch protection in the
Git host. Tandem Lite has neither, so an assistant can skip a rule and nothing stops it.
The rules make skipping visible, because each finished task has to show its evidence. Read that
evidence yourself before anything leaves the project.

## Keep the rules short

The instruction block is short on purpose, about 480 words. It is pasted into every project, and a
long block drifts into rules that contradict each other. Put a project's own rules in its brief,
and lessons in its lessons file, not in the block.
