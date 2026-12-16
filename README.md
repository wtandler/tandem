# Tandem

Tandem is a written process for building software with coding agents. It is a folder of markdown
files that any coding agent can follow. Copy it into a repository and tell your agent to start. The
agent reads what the repository holds and drafts the project's files from it.

The owner sets the goals, constraints, budgets, deadlines and rules. A coordinator agent plans the
work and lands it inside those limits. It brings the owner only the decisions a person has to make.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/pipeline-dark.svg">
  <img alt="Flowchart from the owner's goal to a release. The owner approves the plan, each task is built by an AI and reviewed by an AI from another company in at most 3 rounds, changes merge one at a time once all tests pass, merged changes go out together, and each real lesson from a stop becomes a dated rule the next plan reads." src="docs/diagrams/pipeline-light.svg">
</picture>

## What the process covers

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/roles-dark.svg">
  <img alt="The roles: the owner and translator at the top, the coordinator below them, and the planner, builders, reviewer, final review and second opinion it starts. The gate, a test run, sits beside the coordinator." src="docs/diagrams/roles-light.svg">
</picture>

- **Roles.** A planner writes the task list. Each builder takes one task in its own workspace. The
  coordinator hands out work and merges it, and never edits product code. A reviewer from a
  different AI lab than the builder checks each task. A final review runs on the exact last
  commit. A second opinion proposes a different design when an approach keeps failing. A
  translator turns reports into plain English for the owner.
- **A rulebook.** Statements with permanent IDs, ranked Fixed, Binding or Guidance. Where the
  rulebook is silent on a technical choice, agents decide. Where it has a gap, they ask.
- **Review.** Findings are tagged Important, Nit or Pre-existing. Only Important blocks. Each
  review stops after three rounds.
- **The gate.** A test run decides what merges and what ships. It runs on the exact commit in
  question.
- **Decision cards.** Questions reach the owner as short cards with options and a recommendation.
  Each answer is recorded word for word and applies only to the question asked.
- **Running the agents.** Handoffs when context runs long, spend caps with hard stops, and
  workspace and disk cleanup.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/owner-decisions-dark.svg">
  <img alt="How a question reaches the owner. Questions off the approval list are decided by agents from evidence. The rest, unless an earlier answer already settles them, go to the owner as decision cards, and each answer is recorded word for word, dated, and applies to that one question." src="docs/diagrams/owner-decisions-light.svg">
</picture>

## Who it suits

- You own a product that agents build, and it has grown past planning one feature at a time.
- You want written rules, review by a model from a second lab, and a test run that decides what
  ships.
- You can run coding agents from two AI labs. With one lab, review uses a fallback that Tandem
  labels weaker.
- You will turn on branch protection and a required check in your Git host.

It does not suit:

- One-off scripts and prototypes you plan to throw away. The process costs more than they are
  worth.
- Anyone looking for a library, a framework or a hosted service. Tandem has no code.
- Projects with no tests and no plan to add them. The gate needs a test run.
- Owners who want agents to choose what to build next. Here the owner approves every task list.

## Start in three steps

1. Copy the `tandem/` folder and `AGENTS.md` into the root of your repository. If you already have
   an `AGENTS.md`, rename yours to `AGENTS.old.md` first; setup keeps its instructions. Copy
   `CLAUDE.md` too, unless you already have one. If you do, add the line `@AGENTS.md` at its top.
2. Tell your coding agent: "Read tandem/setup/START.md and do it."
3. Answer its five questions: the goal and how to measure it, what is off-limits, spend limits,
   what needs your approval, and which dates matter. Then read and edit the files it drafted.
   When you say the review is done, the agent commits the setup on a `tandem-setup` branch and
   merges it, through a pull request if your repository has a Git host.

The agent then plans your first goal and asks you to approve the task list. Everything else, such
as the gate commands, deploys, rollback and disk limits, reaches you as a decision card when it is
first needed. Until then a safe default applies: no deploys, no task merge without you, no paid
runs.

## Enforce the rules in your Git host

Markdown cannot stop an agent, and a rule kept as a habit gets skipped. Turn on branch protection,
a required check on the exact commit and a recorded review before merge in your Git host.
`tandem/process/enforcement.md` says what to set and how. The coordinator asks you to do this
before the first task merge. Until you do, no task's change merges without you. Records, such as
your recorded answers, land on the main branch without a merge step.

## What is in the folder

- `tandem/process/`: the process. It is the same in every project. Agents never edit it.
- `tandem/setup/`: setup, the deferred decision cards, and the update procedure.
- `tandem/project/`: skeletons that setup drafts into your project's files. You own them after
  setup.
- `tandem/adapters/`: running the process with the Orca orchestrator, or by hand.

To take a new version, follow `tandem/setup/update.md`. It replaces the process, setup and adapter
files and leaves your project files alone. `CHANGELOG.md` says what changed and whether projects
must act.

## Tandem Lite, for work that is not software

`tandem-lite/` is a short version for people who use an AI assistant's project feature to produce
documents, analysis and presentations. Its rules are about 480 words, because they are pasted into
every project. It keeps plan approval, decision cards, evidence and review by a model from another
company, and leaves out everything that needs code. Nothing enforces it. Start with
`tandem-lite/README.md`.

## Where it comes from

Tandem comes from the system in [Agent Build System](https://winslowtandler.com/projects/ai-agent-build-system), a write-up by Winslow Tandler.

## License

MIT. See `LICENSE`.
