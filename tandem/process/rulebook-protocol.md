# Rulebook protocol

The rulebook is the set of statements in `tandem/project/rulebook/` that say what the product is
and how it behaves. Every role follows this protocol when it reads, cites or changes a statement.

## Statements and ranks

A statement is one rule with one ID. Each statement has one of three ranks.

| Rank | Meaning | Who may change it |
|---|---|---|
| Fixed | Never changes during the life of the project. | Nobody. To end a Fixed statement, withdraw it (below). Only the owner can decide that. |
| Binding | Must hold. | The owner, by explicit sign-off recorded in `tandem/project/decisions.md`. |
| Guidance | Holds unless an approach that still meets every Fixed and Binding statement sets it aside. | The builder may set it aside and records the departure in the pull request. |

Write a statement as one line: ID, rank, text.

```
EX-AUTH-03 | Binding | A signed-out user who opens a private page sees the sign-in page.
```

A rank marked `(proposed)`, such as `Binding (proposed)` or `Fixed (proposed)`, waits for the
owner. Until the owner confirms it, the statement counts as Guidance, whatever rank it proposes.

## Results a check can observe

A Fixed or Binding statement describes a result that a check can observe from outside the
implementation: what a user sees, what an interface returns, what a file contains, what a log
records, where data is stored. Write the result first. How to build it is a separate choice.

A named mechanism belongs in Guidance. "Keep sessions in a database table" names a mechanism.
"A user stays signed in after the server restarts" names a result.

When a draft statement names a mechanism, ask what result the mechanism is for. Write that result
as the Binding statement and move the mechanism to a Guidance statement. If the owner requires
the mechanism itself, such as a language or a hosting platform, record it in
`tandem/project/rulebook/01-fixed.md` as the owner's constraint and word it that way.

## IDs

- An ID is a prefix and a number. An area's prefix is a short project code and an area code:
  `EX-AUTH-03`. Each area has one prefix, listed in `tandem/project/rulebook/00-map.md`.
- Statements in `tandem/project/rulebook/01-fixed.md` take the prefix `<PROJECT>-FIXED-`, with
  the same project code: `EX-FIXED-01`.
- An ID is permanent. Never renumber. Never reuse an ID, even after a statement is withdrawn.
- Cite a statement by its ID. Do not paraphrase it in a spec, a test title or a review. A
  paraphrase drifts from the statement, and then two versions of the rule exist.
- A Binding statement's text changes only with the owner's sign-off. If the change reverses what
  the statement required, withdraw it and add a new statement with a new ID. Tests that cite the
  old ID then stop testing a rule that no longer exists.

## Withdrawn statements keep their ID

A statement that no longer applies is marked `Withdrawn` in place, with the reason and the ID of
the statement that replaces it, if any. Its text stays. Old tests, reviews and decisions that cite
it still resolve.

## One owning place

Each rule is stated in one file. Every other file cites its ID. A rule that appears in two places
will be changed in one of them.

The same holds for the process. A process file and a rulebook statement conflict when both apply
to the same situation and require different results. The rulebook statement owns product
behavior, and the process file owns how work is done.

## Precedence

1. Fixed beats Binding. Binding beats Guidance.
2. A statement beats a task spec. A spec that conflicts with a statement is a defect in the spec.
   The builder stops and asks.
3. Two statements of the same rank that conflict are a contradiction. No tiebreaker exists. Raise it.
4. `tandem/project/overrides.md` changes how work is done. It never outranks a Fixed or Binding
   statement.

## Silence is discretion

Where the rulebook says nothing about a technical choice, the builder decides: a framework, a
table layout, a name, a file structure. The builder follows the conventions already in the code.
The choice needs no question and no entry in the rulebook.

## Gaps come back as questions

A gap is a case about what the product means where reasonable readings of the statements and the
owner's recorded answers give different results users would notice. A contradiction is two
statements that cannot both hold. Any role that finds one:

1. Stops the work that depends on it. Other work continues.
2. Does not invent a meaning, and does not pick the more convenient reading.
3. Reports it to the coordinator with: where it was found, the statement IDs involved (or none),
   what each reading would build, and which reading the finder would choose and why.

The coordinator adds the item to the open questions in `tandem/project/rulebook/00-map.md`, then
sends the owner a decision card (`tandem/process/decisions.md`). Each option gives the exact
statement text it would add, where it can. The owner's answer is recorded word for word. The
coordinator then writes the new or changed statement from that answer. It lands as a record-only
commit when the card stated that text, and otherwise as a diff the owner sees once
(`tandem/process/records.md`). Transcribing an answer is not a builder task. Until the statement
lands, the dependent work waits.

A gap found in review is not a finding against the builder. It goes through this path.

A gap found while drafting during setup skips the card. The setup agent adds it to the open
questions and shows it in the review summary, where the owner answers it
(`tandem/setup/review.md`). Until answered, the work that needs it waits.

## Plain extension is not a gap

A case an owner answer already settles by plain extension is not a gap. If the owner said bad
numbers print the usage line, a number too large to hold is a bad number. The agent applies the
answer and records which answer it extended, by decision entry or statement ID: a builder or
reviewer in its return, the planner in its task list, the coordinator in `tandem/project/plan.md`.
The coordinator names each extension in the next owner report. If any reasonable reading gives a
different result users would notice, it is a gap after all.
