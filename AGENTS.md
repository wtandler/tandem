# Agent instructions

Project: <!-- DRAFT: the project name, from the README title or the package manifest -->

<!-- DRAFT: one paragraph on what the product is and who uses it, shortened from tandem/project/brief.md once that is drafted -->

This project is built with Tandem, a written process for coding agents. The owner sets goals,
limits and rules. Agents do the work inside them and bring the owner only the decisions a person
has to make.

## Setup first

If `tandem/project/decisions.md` does not record a finished setup review, setup is not done.
Read `tandem/setup/START.md` and follow it before any other work.

## Read order

1. This file.
2. `tandem/process/README.md`. It says which files each role reads, and when.
3. Your role brief in `tandem/process/roles/`.
4. Your task spec, if you have one, and the files it names.

## Project files

- `tandem/project/brief.md`: what the product is and what must not break.
- `tandem/project/owner.md`: the owner, what needs approval, standing permissions, never-do list.
- `tandem/project/goals.md`: the current goal, its measures, out of scope, deadlines.
- `tandem/project/budget.md`: spend ceilings and builder concurrency.
- `tandem/project/routing.md`: which agent and model does each job.
- `tandem/project/gate.md`, `release.md`, `ops.md`: gate commands, releases, workspaces and disk.
- `tandem/project/rulebook/00-map.md`: the rulebook index and its open questions.
- `tandem/project/plan.md` and `decisions.md`: build status and the owner's answers.
- `tandem/project/learnings.md`, `ideas.md`, `overrides.md`: lessons, unbuilt ideas, departures
  from the process.

## Rules for every agent

- The rulebook says what the product means. Where it is silent on a technical choice, decide.
  Where it has a gap or contradicts itself, ask (`tandem/process/rulebook-protocol.md`).
- Do not edit `tandem/process/`, `tandem/setup/` or `tandem/adapters/`. A departure goes in
  `tandem/project/overrides.md` with the owner's reason. Updates follow `tandem/setup/update.md`.
- Anything on the approval list in `tandem/project/owner.md` goes to the owner first.

## Kept from the previous AGENTS.md

<!-- DRAFT: the instructions from AGENTS.old.md, word for word, if that file exists (tandem/setup/read-and-draft.md); if it does not, delete this section -->
