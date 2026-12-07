# Start here

The owner starts setup with one instruction to their agent:

> Read tandem/setup/START.md and do it.

Setup turns the skeletons in `tandem/project/` and the root `AGENTS.md` into this project's own
files. It has four steps. Do them in order, finishing each before starting the next.

Setup ends in one commit on a `tandem-setup` branch. When the owner says the review is done, that
approves the setup: the agent merges the branch into the main branch locally, or with a Git host
opens a pull request and merges it once its checks pass. The setup merge runs the setup checks
only (`tandem/setup/review.md`). Then it plans the first goal.

## Before step 1

1. Read `tandem/project/decisions.md`. If it already records a finished setup review, setup is
   done. Finish any part of `tandem/setup/review.md` sections 4 and 5 still undone: the merge,
   then the first plan if `tandem/project/plan.md` records no approved task list.
   Otherwise tell the owner and stop. To take a new Tandem version, follow `tandem/setup/update.md`.
2. Run `git status`. Uncommitted changes in `AGENTS.md`, `AGENTS.old.md`, `CLAUDE.md` and
   `tandem/` are the copied Tandem files and setup's own drafts. They are expected. If any other
   path has uncommitted changes, stop and tell the owner. Do not stash, commit or discard them.
3. Look for a local branch named `tandem-setup`. If one exists, an earlier setup was interrupted.
   Switch to it; the uncommitted setup files come with it. Resume at the first step whose work is
   not done. Do not ask again a question `tandem/project/decisions.md` already answers. If no such
   branch exists, create it. Do all setup work on it.

## Step 1. Read and draft

Follow `tandem/setup/read-and-draft.md`. Read what the repository already holds and draft every
file in `tandem/project/` and the root `AGENTS.md` from it. The rulebook area files wait for the
goal in step 2. Ask the owner nothing in this step. A product gap found while drafting goes to
the open questions in `tandem/project/rulebook/00-map.md`, not to a card.

## Step 2. Five questions

Follow `tandem/setup/must-ask.md`. Ask its five questions one at a time, record the answers, then
draft the rulebook area files for the goal. Until all five are answered or defaulted, no agent
changes product code or starts work. Reading and drafting go ahead.

## Step 3. The owner reviews the drafts

Follow `tandem/setup/review.md`. Show the summary, let the owner edit the files, run the checks,
commit, merge, and plan the first goal.

## Step 4. Everything else, when first needed

Setup does not ask about the items in `tandem/setup/deferred.md`. Each keeps its default until its
trigger fires. From then on the coordinator watches the triggers and handles each item as that
file says.

## Rules for all of setup

- Ask the owner only what `tandem/setup/must-ask.md` and `tandem/setup/review.md` call for. A
  product gap found during setup is not a question to ask then: it goes to the open questions in
  `tandem/project/rulebook/00-map.md` and into the review summary, and the owner answers it
  there.
- In step 1, run only commands that read: file reads, `git log`, `git branch`, `git remote -v`,
  `git status`, `command -v` and version flags. Writing the drafts is the work of the step and is
  allowed. Do not install packages, run the test suite, start services or run builds at any point
  in setup.
- Reach the network only to read issues and pull requests, as `tandem/setup/read-and-draft.md`
  allows, and at the end to push the `tandem-setup` branch, open its pull request and merge it.
  Spend no money.
- Change only these: the files `AGENTS.md`, `CLAUDE.md` and `tandem/project/`; the
  `tandem-setup` branch, its one commit, its pull request if any, and its merge
  (`tandem/setup/review.md`).
- Never edit `tandem/process/`, `tandem/setup/` or `tandem/adapters/`. Where this project must
  differ from the process, the owner records it in `tandem/project/overrides.md`.
- Never read or record secrets: keys, tokens, passwords, or the values of environment variables.
  Record a variable's name when a file needs it.
- Publish nothing and use no outside service beyond the reads and the pull request above. Asking the
  owner through the orchestrator or the chat is allowed.

## When setup ends

Setup ends when the owner has finished the review in step 3, the checks there pass and the setup
commit is on the main branch. The agent may plan the first goal while its pull request is open,
but no first-plan record lands and no builder starts before then (`tandem/setup/review.md`).
After the owner approves that task list, work follows `tandem/process/README.md` like any other
goal.
