# Contributing

Tandem's rules each come from something that failed. A change to the process needs the lesson
behind it.

## Process changes

A pull request that changes `tandem/process/`, `tandem/setup/` or `tandem/adapters/` states:

- What failed. Describe what happened in a project run with Tandem or a process like it. Leave
  out anything that identifies a product, a client or a person.
- What the rule prevents, stated so a reader can tell when it applies.
- The one file that owns the rule. Each rule is said once, in that file, and other files point to
  it.
- Whether projects must act after updating, for the CHANGELOG entry.

Open an issue first for anything larger than one rule.

## Not accepted

- Style churn: rewording, reformatting or reordering that changes nothing an agent does.
- A rule with no failure behind it.
- Steps for one tool in `tandem/process/`. Those belong in an adapter under `tandem/adapters/`.
- Model names anywhere except a project's own `tandem/project/routing.md`. The process names
  tiers: strongest planning model, mid-tier builder, cheap mechanical model, a model from a
  different lab.
- New questions at setup. Setup asks five things up front. Anything else becomes a deferred item
  in `tandem/setup/deferred.md`, with a trigger, a safe default and a decision card.
- Scripts or code. Tandem is markdown.

## Writing

- Plain, direct sentences. Imperative mood for instructions. Call the person "the owner".
- No hedging and no marketing.
- Use the terms listed in `tandem/process/README.md`, with the meanings given there.
- Refer to other files by their path from the repository root.
- Keep a role brief under 120 lines and any other file under 160.

## Versions

Each merged process change adds a line under the next version in `CHANGELOG.md`. The maintainer
sets the number in `tandem/VERSION` when tagging a release.

## Responses

The maintainer reads issues and pull requests as time allows and does not promise a reply or a
merge.
