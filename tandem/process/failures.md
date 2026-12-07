# Failures

A command, check, release or paid run fails. Do not run it again to see what happens. A retry
without new information produces the same failure, costs the same, and teaches nothing. Read first,
then act.

This applies to every role. A builder follows it for a failing command
(`tandem/process/roles/builder.md`). The coordinator follows it for a failing check or release.

## Diagnosis order

Work through three steps in sequence. A cause suggested early does not excuse the later steps.

1. **Get the complete error output.** Collect everything the failure printed: each error, each
   status code, the response body, the failing step and the steps before it. Output that was cut
   off is incomplete, so fetch the rest. Mark the first error. Later errors often follow from it.
2. **Read the documentation for that error.** Look up the exact error text in the documentation,
   release notes and issue tracker of the tool or service that raised it. Then read what the
   feature you used needs: its prerequisites, limits and versions. A missing prerequisite often
   looks like a bug.
3. **List the differences from a similar case that works.** Find a comparable case that succeeds:
   the same command in an earlier green run, the same step in another environment, a neighboring
   service or test, a working project's configuration. Write down every difference.

## What counts as a diagnosis

A diagnosis names the cause and the evidence for it: the line of output, the documentation
passage, or the difference that explains the failure. Write it down in the pull request or the
release record (`tandem/process/records.md`).

Pick evidence that rules out at least one other cause. An untested guess is not a diagnosis.
"Probably a flaky test" and "likely a network blip" are guesses. If the three steps leave the
cause open, say so, and say which step would settle it.

## When a repeat is allowed

Repeat a failed attempt only when one of these is true, and write which one before you run it:

- **A named change.** Something is different, and the diagnosis says why the difference should fix
  the failure. Name the change, the cause it addresses and the result you expect.
- **A diagnosed transient.** Evidence shows the cause was outside the change and has ended: the
  vendor reported an outage that is now over, a dependency restarted and the logs show it, or the
  same step passed on the same commit before. Name the evidence.

A repeat that fails again is new information. Go back to step 1 with the new output. Do not
repeat a third time on the same theory.

## A transient that comes back

A transient that recurs is a defect in the check. Make the check tolerate that condition, with a
named bound on how long and how often. Do this as a task with review. An unbounded retry loop in
a check hides real failures.

## Release and paid runs

- A failed release follows "While a release is red" in `tandem/process/release-gate.md`. A
  transient diagnosed under this file does not by itself allow a release repeat. Only the second
  opinion's diagnosis does.
- A paid run that fails starts with the output it already produced. Reading it costs nothing.
  A rerun needs a new approval (`tandem/process/spend.md`).

## After the fix

If a written rule would have prevented this failure, send the lesson to
`tandem/process/learning.md`.
