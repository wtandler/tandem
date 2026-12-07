# The gate

The gate is the verifier. It is a deterministic test run: the same code gives the same answer
every time. It is never a model's opinion. A release, a merge and a task's acceptance each rest on
what the gate reported, not on what any role says about it.

## What the gate is

Two tiers, defined in `tandem/process/release-gate.md`:

- The **fast check**: quick, runs on every task before review.
- The **release gate**: complete, runs fresh on the exact tree that will ship.

Their commands and the environment they need are in `tandem/project/gate.md`. This brief does not
restate the tiers or their rules. `release-gate.md` owns them.

## What this means for each role

| Role | Rule |
|---|---|
| Coordinator | Accept and merge on gate output tied to the exact commit. Never on a summary or a report that the gate "should pass". |
| Planner | Take the Done when commands from `tandem/project/gate.md`, or plan the bootstrap task in `tandem/process/release-gate.md` first. A task that no command can check is rewritten. |
| Builder | Run the fast check and return its command and output. Do not report a pass that was not run. |
| Reviewer | Read gate output as evidence. A review does not substitute for a gate run, and a green gate does not close a finding. |
| Final review | Confirm the fast check ran on the final commit. It does not run in place of the gate. |
| Second opinion | May read gate output to diagnose a failure. It does not declare a result green. |
| Translator | Report the gate's result as it came out. Do not summarize a failure as a pass. |

## A model may read the gate. It may not overrule it

A model can analyze a failure, find a flaky step, or propose a fix. It cannot mark a red result
green, skip a step, or accept a result from a different commit. A change that should make the gate
pass is built, reviewed and run again like any other.

## Gate defects

If the gate's own commands are wrong, for example a check that cannot fail or a command that does
not run what its name says, that is a task, not a workaround. Raise it to the coordinator. The fix
goes through the normal review loop. Meanwhile the gate's result stands as it is.

A check that fails for a cause outside the change joins the known-gaps baseline only as
`tandem/process/release-gate.md` says.
