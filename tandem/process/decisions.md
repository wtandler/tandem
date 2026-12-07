# Decisions

Agents decide technical questions from evidence. The owner decides the matters listed below.

## What reaches the owner

Send the owner a decision card when the question is any of these:

- What users will see or experience.
- Cost: spend above the caps in `tandem/project/budget.md`, a new paid service, a paid run
  (`tandem/process/spend.md`).
- Anything that cannot be undone.
- Anything that speaks for the owner outside the project: publishing, sending, announcing.
- A change to a Fixed or Binding statement, or a rulebook gap or contradiction about what the
  product means (`tandem/process/rulebook-protocol.md`).
- A second opinion's plan (`tandem/process/roles/second-opinion.md`).
- A deferred setup item whose trigger fired (`tandem/setup/deferred.md`).
- Anything else on the approval list in `tandem/project/owner.md`.
- Anything on the ask before list below.

## What agents decide from evidence

Technical choices that the rulebook leaves open: frameworks, libraries within the project's
constraints, names, file layout, test design, how to fix a defect, the order of tasks inside an
approved plan. Look at the code, the documentation and the rulebook, decide, and put the reason
in the pull request. Do not ask the owner a question that evidence can answer. The translator
returns such questions to the coordinator (`tandem/process/roles/translator.md`).

## Ask before

Ask the owner before any of these, even though they look technical:

- Expanding scope beyond the task's outcome or its May edit list.
- Adding a dependency or a service.
- Changing a public interface or a storage format.
- Deleting user data or history.
- Keeping two implementations of one behavior.

## The decision card

One card carries one decision. Never fold two decisions into one card. Cards raised together,
such as several rulebook gaps found in one task, go to the owner in one message: each card
complete, each numbered, each answered on its own. When more than one card is open, each card's
Question line starts with its number, and How to answer asks for the number and the word, in the
form `4: B`. Write each card for a person who does not read code. Use the words of the product,
not file or branch names.

| Field | Content |
|---|---|
| Number | A card number, counting up from 1 in the project. |
| Question | One line. A person can tell what is being decided from this line alone. |
| Why it needs a person | One or two sentences: which kind of decision from the list above, and why evidence cannot settle it. |
| Options | Two to four. For each: what users will notice and what it costs (money, time, tasks). Include "do nothing" when it is a real option. |
| Recommendation | One option, with the reason in a sentence. Say so if the recommendation is to do nothing. |
| How to answer | The one word that picks each option. Say what waits until the owner answers. |

Rules for cards:

- State each option's consequences as they are. Do not tilt the wording toward the recommendation.
- Do not change what an option means after the card is sent. Send a new card.
- If the answer depends on facts you lack, find them first. Do not ask the owner to research.
- Where an option will be written into a project file, state in it the exact value or text to
  be written, when that is known before the answer. The answer then approves the write too
  (`tandem/process/records.md`).

### Example

```text
Card 3
Question: Should signed-out visitors see recipe ratings?
Why it needs a person: This changes what visitors see on the public pages, and it cannot be
reversed once search engines have indexed the ratings.
Options:
  A. Show ratings to everyone. Visitors see the stars before signing up. Cost: one task,
     already inside the plan.
  B. Show ratings after sign-in only. Visitors see a prompt to sign up. Cost: one task, plus
     a slower route to the first rating.
  C. Do nothing now. Ratings stay hidden until you decide. Cost: none.
Recommendation: B. It keeps the data private until you choose to make it public, and it can be
opened up later without loss.
Answer with one word: A, B or C. Until you answer, the rating pages wait; other work continues.
```

## Recording answers

Record every answer in `tandem/project/decisions.md` when it arrives, before anything else uses
it. This is the one entry form. Setup answers use it too (`tandem/setup/must-ask.md`); they have
no card number. Number entries in order, add them at the end, and never edit or delete one. The
one exception: Written to may say `pending` until the file is written. The coordinator then
completes that line and changes nothing else.

```text
### <entry n>. <the question in one line>
- Date: <YYYY-MM-DD, the day the owner answered>
- Asked by: <setup, coordinator or translator>; card <n>, if a card was sent
- Question and options as asked: <the full text, each option with what it means>
- Owner's words: "<the reply, exactly>"
- Picked: <the option the reply picked, or none>
- Applies to: <the one question this answers>
- Written to: <each file changed because of this answer, or pending>
```

The card above, answered:

```text
### 12. Should signed-out visitors see recipe ratings?
- Date: YYYY-MM-DD
- Asked by: coordinator; card 3
- Question and options as asked: Should signed-out visitors see recipe ratings? A. Show ratings
  to everyone. B. Show ratings after sign-in only. C. Do nothing now; ratings stay hidden.
- Owner's words: "B"
- Picked: B
- Applies to: the rating pages only
- Written to: the ratings area file under tandem/project/rulebook/, by the coordinator, on the
  owner's OK of the diff
```

- **Word for word.** Copy the owner's reply exactly. Do not tidy, summarize or interpret it. A
  one-word reply is recorded as the word, with the card number and the option it picked.
- **One entry per question.** A reply that answers several questions becomes one entry for each.
  Each entry quotes, exactly, the part of the reply that answers it, and names the other entries
  the same reply filled. A reply that does not name its card while several are open is not
  matched by order. Ask which card it answers.
- **Dated.** Record the date the owner answered.
- **Scoped to one question.** An answer applies to the card it answers and nothing else. The
  entry says what it applies to. A later question that looks similar gets its own card, unless
  the owner wrote a standing permission in `tandem/project/owner.md`, or the answer settles the
  case by plain extension (`tandem/process/rulebook-protocol.md`).
- **No blanket yes.** A reply such as "yes to the rest", "whatever you think" or "go ahead with
  everything" is not an answer to any card. Ask which cards it covers, list them by number, and
  record the answer per card. Record the blanket reply itself, and say that it was not applied.
- **A sign-off changes a rule only as given.** A Binding statement changes with the owner's
  explicit sign-off, recorded here (`tandem/process/rulebook-protocol.md`). The entry names the
  statement ID and the change.
- **A correction is a new entry.** If the owner changes an answer, add an entry that cites the
  old card. Do not edit the old entry.

After recording, write the answer to the file the card concerns, note the card number there, and
complete the entry's Written to line. How that change lands is in `tandem/process/records.md`.
