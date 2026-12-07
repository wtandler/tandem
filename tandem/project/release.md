# Release

This project's deploy and release settings. The rules for releases are in
`tandem/process/release-gate.md`.

## Deploy

Found in the repository: <!-- DRAFT: deploy config and scripts, and the target they point at, from those files; "None found." if none. Recording them approves no deploy. -->

Target, method, and who may start a deploy: no deploys. <!-- ASK WHEN: first-deploy-task -->

## Cadence and live checks

Releases are batched. None goes out without the owner. <!-- ASK WHEN: first-release -->

## Rollback

None. Recorded as a gap; the coordinator proposes a task to build it.
<!-- ASK WHEN: first-user-facing-deploy -->
