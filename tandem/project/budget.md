# Budget

This project's spend limits. The rules for paid runs, estimates and hard stops are in
`tandem/process/spend.md`.

## Ceilings

- Model use per month: <!-- DRAFT: from must-ask question 3; say whether pay-per-token spend is allowed -->
- CI and cloud per month: <!-- DRAFT: from must-ask question 3 -->
- Most one paid run may spend before it stops itself: <!-- DRAFT: from must-ask question 3 -->
- Accounting period: the calendar month (`tandem/process/spend.md`).

## Builder concurrency

Builders running at once: 2. The coordinator derives this from the ceilings above, changes it
when they call for it, and records the reason here.
