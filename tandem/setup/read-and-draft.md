# Read and draft

Step 1 of setup (`tandem/setup/START.md`). Read what exists, then draft every project file from
it. The owner reviews every draft in step 3. A wrong draft is cheap to fix there. An invented one
is expensive, because later agents treat it as the owner's word.

## What to read

Read each of these that exists. Read files in full.

- The README and every other document at the top of the repository.
- Briefs, plans, roadmaps, specs, requirements, design notes and decision records, wherever they
  live in the repository.
- Issues and pull request descriptions, only through a tool that is already signed in and can
  list them read-only. This is the only network access setup makes. Skip them if that would need
  a sign-in.
- The code: its layout, entry points, languages and the frameworks in use.
- Package manifests and lock files.
- Test and build scripts, and any task runner config.
- CI config.
- Deploy config: container files, infrastructure files, deploy scripts.
- Agent instruction files: `AGENTS.old.md`, `CLAUDE.md`, and any other agent instruction file.
- `git log`, `git branch` and `git remote -v`, for the default branch, recent history, how
  changes land and whether the project has a Git host.
- Which coding-agent CLIs and which orchestrator are installed. Check each with `command -v` or
  its version flag. Read the output only.

## Rules for drafting

1. Replace each `<!-- DRAFT: ... -->` marker with the item it describes, followed by a source
   comment: `<!-- from: <file or command> -->`. Name the file path, or the command whose output
   you read.
2. An item with no source is not drafted. Replace its marker with `Unknown: no source found.`
   and `<!-- from: none -->`. The summary in step 3 lists these for the owner.
3. Items that come from the five questions are written in step 2. Leave their DRAFT markers in
   place until then. Where a marker names both sources read in step 1 and a question, draft the
   step 1 part now and keep the marker, cut down to the part a question fills.
4. Add no product meaning the sources do not state. When the sources leave a question about what
   the product does open, or contradict each other, write it as an open question in
   `tandem/project/rulebook/00-map.md`. Do not turn it into a statement. Send no decision card
   for it during setup. The review summary shows it (`tandem/setup/review.md`).
5. Quote commands exactly as the repository defines them. Where a script runner names a command,
   such as a package script, quote the runner's form, not the script's body. Write no command the
   repository does not contain.
6. Keep every `<!-- ASK WHEN: ... -->` marker and the default next to it. Those items are settled
   later (`tandem/setup/deferred.md`).
7. Leave `tandem/project/learnings.md`, `ideas.md` and `overrides.md` as shipped. Add no
   entries. Keep their headings, their text and "None yet".

## The rulebook

Statement format, ranks, IDs and the rule for observable results are in `tandem/process/rulebook-protocol.md`.

In step 1, draft only what does not depend on the goal: `tandem/project/rulebook/01-fixed.md` and
the open questions in `tandem/project/rulebook/00-map.md`. Note which sources hold specs and
requirements. Draft the area files in step 2, after all five questions are answered or
defaulted, for the areas the goal touches and no others (`tandem/setup/must-ask.md`).

- Give each area its own file. For the first area, rename
  `tandem/project/rulebook/10-example-area.md` to `10-<area>.md`. For each further area, copy it
  first, numbering on: `11-<area>.md`, `12-<area>.md`. Each renamed or copied file loses the
  example block with the `EX-` placeholder prefix.
- Import existing specs and requirements as Guidance, one statement per rule, each with its
  source.
- Where a source clearly describes required, observable behavior, propose it as Binding: write
  the rank as `Binding (proposed)`. The owner confirms or changes it in step 3. How an
  unconfirmed proposed statement counts is in `tandem/process/rulebook-protocol.md`.
- Constraints the repository fixes, such as the licence, a declared platform or a required
  language version, go in `tandem/project/rulebook/01-fixed.md`, marked `Fixed (proposed)`.
- Fill `tandem/project/rulebook/00-map.md`: one row per file, the prefix for each area, the
  census, and the open questions.

## File by file

| File | Draft from |
|---|---|
| `AGENTS.md` | Project name from the README title or package manifest; one paragraph from `brief.md`. |
| `tandem/project/brief.md` | README, docs, code layout, manifests, `git remote -v`. |
| `tandem/project/owner.md` | "The owner", unless the README or another document names the owner. Never take a name from git author data. The rest comes from questions 2 and 4. The second-opinion cases are defaults and need no draft. |
| `tandem/project/goals.md` | Questions 1, 2 and 5. A goal found in a plan or roadmap is shown as the draft answer to question 1. |
| `tandem/project/budget.md` | Question 3. |
| `tandem/project/routing.md` | Installed CLIs and orchestrator, and their versions. Record the orchestrator found. Never read credentials. |
| `tandem/project/gate.md` | Test and build scripts, task runner config, CI config. |
| `tandem/project/release.md` | Deploy config, recorded as found. It approves no deploy. |
| `tandem/project/ops.md` | Nothing. Defaults stay. |
| `tandem/project/rulebook/` | Specs, requirements and docs; area files only after all five answers, with the goal's measures. |
| `tandem/project/decisions.md` | The five answers, in step 2. |
| `tandem/project/plan.md` | The goal, after all five answers. |

## Must not break

List in `tandem/project/brief.md` the existing behavior to propose for the owner to keep: what the
current tests cover, public interfaces, stored data formats, documented user flows. Each item
has its source. It becomes a rule only if the owner makes it one. An item already drafted as a
statement is cited here by its ID. Do not restate it.

## An existing AGENTS.md or CLAUDE.md

- If `AGENTS.old.md` exists, the owner renamed their earlier `AGENTS.md` to make room. Copy its
  instructions word for word into the last section of the new `AGENTS.md`. Delete nothing from
  them. Where one conflicts with a Tandem file, list the conflict for the owner in step 3. Leave
  `AGENTS.old.md` in place. The owner deletes it after the review.
- If `CLAUDE.md` holds more than `@AGENTS.md`, keep its content and make `@AGENTS.md` its first
  line.
