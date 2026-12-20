# Enforcement

A rule written in markdown holds only as far as something checks it. A review that nothing
checks gets skipped. The rules below must be mechanical, and each comes with the Git host setting
that enforces it. This file has no scripts. The owner or an administrator makes the settings,
because agents cannot be trusted to enforce rules on themselves.

## What must be mechanical

| Rule | Mechanical form |
|---|---|
| A review is recorded before merge | The merge is blocked unless a review record exists for the exact head commit, or for a commit below it whose results carry to it (`tandem/process/records.md`, `tandem/process/roles/final-review.md`). |
| The required check is green on the exact head | The merge is blocked unless the release gate check passed on the head commit (`tandem/process/release-gate.md`). |
| Locked tests stay unchanged | Require the landing check in `tandem/process/acceptance-tests.md` as part of the gate on the proposed head. |
| The branch is current | The merge is blocked unless the branch contains the latest base branch. |
| Work goes through a pull request | Direct pushes to the main branch are rejected for everyone, including administrators. |

When to set it up: before the first task merge. `tandem/setup/deferred.md` raises it as a decision
card. Until the settings exist, the coordinator merges no task on its own. The owner is the merge
step, as "Without enforcement" below says. Record-only commits never wait for the owner; they land
as `tandem/process/records.md` says.

## GitHub

Use a branch protection rule, or a ruleset. Both reach the same result. A ruleset is newer and
can cover several branches. Use one, not both, on the same branch.

### Branch protection rule

Open the repository's Settings, then Branches, then add a rule for the main branch.

1. Select **Require a pull request before merging**.
2. If reviews are recorded as approvals, select **Require approvals** and set the number of
   required approvals to at least 1. Also select **Dismiss stale pull request approvals when new
   commits are pushed**, so a new commit voids the old review.
3. Select **Require status checks to pass before merging**.
4. Select **Require branches to be up to date before merging**.
5. In the search field, add the release gate check by name. Add the review check too, if you
   record reviews as a status (below).
6. Select **Do not allow bypassing the above settings**, so administrators are covered.
7. Leave **Allow force pushes** and **Allow deletions** off.

### Ruleset

Open Settings, then Rules, then Rulesets, then New branch ruleset. Set enforcement to Active and
target the default branch. Turn on: restrict deletions, block force pushes, require a pull request
before merging, and require status checks to pass with the up-to-date option. Add the same checks.
If reviews are recorded as approvals, set the required approvals under the pull request rule to
at least 1 and turn on dismissal of stale approvals on push. Leave the bypass list empty.

### The review record as a check

Branch protection can require a status on the head commit. After the final review returns "no
Important open" for a commit, the coordinator posts a commit status on that exact commit with the
context `review` and the state success, through the host's commit status interface. Require
`review` in the step above. A status posted on an earlier commit does not count for a later one.
After a clean update from the base branch, the verdicts carry (`tandem/process/review.md`), so the
coordinator posts the status again on the new head. For a record-only commit
(`tandem/process/records.md`), the coordinator first confirms every change is on the record-only
list. On a record-only pull request it posts `review` with state success and the description
`record-only: no review`, then merges it once the required check passes. On a record-only commit
above a reviewed head whose results carry to it (`tandem/process/records.md`), the description is
`record-only above <commit>`, naming the most recent commit with valid results, only when every
commit between it and the new head is a record-only commit that cannot affect product behavior
or acceptance, as `tandem/process/records.md` requires. It never posts a description that claims
a review for such a commit.

If you prefer an approval, have the review recorded as an approving pull request review from an
account the builders do not use, with required approvals and stale-approval dismissal on as
above. Record the approval again on the new head after a clean update. A record-only commit gets
an approval only with a comment that says `record-only: no review`.

### Things that go wrong

- A required check can be chosen only after it has run once on the repository recently. Run the
  gate on a pull request first.
- A job skipped by a condition reports success, and success satisfies a required check. A skipped
  job must not pass. Make the gate job run every time, and make it fail itself when a step was
  skipped, as `tandem/process/release-gate.md` requires.
- A workflow skipped by a path filter leaves its check pending and blocks the merge. Do not put
  the gate behind a path filter.
- Some plans do not offer protection on private repositories. Check your plan. If it does not,
  see "Without enforcement" below.

## Other Git hosts

Look for these five controls under other names. Together they cover the rules in the table
above. The protected branch and the required pull or merge request cover "work goes through a
pull request". The required check covers the exact head and locked tests. The up-to-date rule covers
"the branch is current". The approval rules cover "a review is recorded before merge", where
reviews are recorded as approvals.

- **Protected branch.** The main branch accepts no direct pushes and no force pushes, and the
  protection applies to administrators.
- **Required pull or merge request.** Changes reach the main branch only through one.
- **Required check or pipeline.** A named check must succeed on the head commit before merging.
  Confirm it is tied to the commit, not to the branch.
- **Up-to-date rule.** The branch must contain the latest base branch before merging. Some hosts
  call it fast-forward only, or a merge train.
- **Approval rules.** If you record reviews as approvals, confirm that a new commit resets them.

If the host lacks one of these controls, say so in `tandem/project/gate.md` and treat that rule as
a habit.

## Who sets it up and how to check

Changing repository settings is an owner action. The coordinator writes the steps for this host
and the owner or an administrator applies them. Give the coordinator and the builders a token
without admin rights and without bypass rights, so no agent can lift the protection.

After the setup, read the rule back. Then confirm the merge is blocked for each of these: a pull
request with a failing or missing check, and a pull request with a green check and no review
record or approval. Do not test the push block by pushing to the main branch. Read the setting
instead. On a disposable branch, confirm the landing check accepts an unchanged test and
blocks an edited test, a removed fixture, an unrelated baseline and a missing required record.
Record the command and results in `tandem/project/gate.md`.

## Without enforcement

If the host cannot enforce a control, or the project has no Git host, the rule becomes a habit.
Say so to the owner, and make the owner the merge step: the coordinator does not merge on its
own. The owner merges, or tells the coordinator to merge that one change, after checking that the
review record names the head commit and that the required check passed on it. Without a host,
merges are local. Whoever merges must run the landing check. Record-only commits need no owner
step in either case (`tandem/process/records.md`).

## What stays a habit

No host setting enforces these. They hold as far as the coordinator and the owner check them:

- The reviewer is from a different lab, or follows the single-lab fallback in
  `tandem/process/roles/reviewer.md`, and has not seen the builder's conversation.
- The reviewer checks for missing and extra work against May edit and Must not.
- The review caps (`tandem/process/review.md`).
- The plan gate and the approval list.
- Decision cards, answers recorded word for word, and scope to one question.
- Cleanup safety checks and one heavy job at a time.
- Handoffs and records.
- Spend caps, except for the hard stop set in the billing system, which does enforce itself.

The owner can sample these. Read a recent pull request and check that its record shows the
cross-lab review, the round count and the spec. A habit that was skipped goes to
`tandem/process/learning.md` as a lesson. Add a check that carries it where one can.
