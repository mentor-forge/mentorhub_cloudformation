# R136 – Complete infrastructure capture and future reactivation handoff

**Status**: Pending

**Type**: Feature

**Depends On**: R135

**Description**: Capture AWS configuration, plan decommissioning, and preserve future provisioning — complete infrastructure capture and future reactivation handoff.

**Issue**: [I-S01](https://github.com/mentor-forge/mentorhub_cloudformation/issues/12)
**Task Type**: Infrastructure / CI / Docs

**Run Mode**: Sequential

## Path anchoring

All output paths are relative to this repository root. Sibling references are read-only context permitted by the repo planning guide.

## Context

- `README.md`
- `tasks/README.md`
- `ARCHITECTURE.md`
- `config/aws-platform.yaml`

Source issue is authoritative for this migration. The agreed migration supersedes old CodeArtifact-auth prerequisites only in the paths explicitly migrated by these tasks; do not rewrite unrelated framework rules.

## Goals

- Reconcile inventory, credential-free validation CI, secure backup/restore evidence, decommission runbook and future AWS/CodeArtifact automation against I-S01 acceptance.
- Document exact remaining decisions/approvals and the future deliberate reactivation procedure (workflow triggers/environments/roles/secrets, package bootstrap, costs, template/live checks). Preserve old deployment issue requirements (#7/#10) as deferred references without changing GitHub state.
- Do not confuse plan completion, documentation completion or resource inventory with approval to delete infrastructure. Actual teardown remains a separately approved operation.

### Craftsmanship Expectations

Keep package, auth and deployment ownership in the existing shared modules. Preserve APIs and runtime contracts unless the recorded migration decision explicitly requires a change; remove obsolete AWS auth knowledge rather than duplicate it. Keep every dependency reference reproducible.

## Testing Expectations

These checks are for future execution; none were run while creating this plan.

- Review all I-S01 acceptance items and read-only evidence; run credential-free validation checks, check every active workflow trigger and document deferred live checks. Stop final acceptance if backup/restore evidence is missing.

## Outputs

- `docs/aws-exit-scope.md`
- `docs/decommission-runbook.md`
- `docs/future-aws-provisioning.md`
- `tasks/README.md`

Only these implementation files may change. The orchestrator may also update/rename this task record under the established lifecycle.

## Execution boundary

This is a reviewable plan, not an execution record. Execute only this task's listed outputs when orchestration is separately authorized. Do not touch excluded MongoDB/Runbook utility repos, publish packages/tags, mutate issue/project state, or delete/provision AWS resources as a side effect. Future workflow publication happens only through the reviewed maintainer release path.

Where a task requires an unpublished release, unavailable live schema or operator evidence, stop execution at that prerequisite and report it; do not guess values or substitute the unrelated PyPI api-utils package. Pending status describes the plan's review state, not proof that external execution gates are satisfied.

## Dependencies / Ordering

Run after R135; this I-S01 chain overrides the legacy deployment sequence.

## Change control checklist

- [ ] Reviewed context and execution gates.
- [ ] Updated only listed outputs.
- [ ] Completed applicable offline validation; recorded deferred live-AWS checks with rationale.
- [ ] Recorded operator evidence or blockers without secrets.
- [ ] No unapproved AWS provisioning/deletion or credential revocation.

## Implementation notes

Reserved for the execution agent.

## Validation results

Not executed during planning.

## External prerequisites

Actual AWS-consumer retirement and local deployment evidence are coordinated in https://github.com/mentor-forge/mentorhub/issues/80. No decommissioning may occur until approved cutover and backup/restore gates are met. Current capture requires operator access; future provisioning remains unfunded/deferred.

## Cloud-agnostic deployment boundary

The deliverable is a cloud-agnostic **local** deployment plus the agreed GitHub dependency/build migration. Existing identity/hosting implementations are largely placeholders: audit actual executable dependencies before proposing changes. Selecting, implementing or migrating to a production IdP/hosting provider is not a prerequisite for library releases, journey package/build/CI changes or local acceptance.

Keep application-facing backing-service contracts and environment settings provider neutral. Concentrate necessary integration changes in Admin API and DeveloperEdition/docker-compose.yaml where inspection proves coupling; preserve the existing shared JWT/redirect contracts and local persona/mocked-service behavior. Do not create per-journey provider adapters, new identity schemas or a general multi-cloud framework speculatively.

Cloud-specific provisioning, backing-service configuration, identity-provider wiring, roles/secrets and deployment overlays belong to the relevant infrastructure repo: mentorhub_cloudformation owns AWS, including future CodeArtifact provisioning. Future separate repos may implement Google, Microsoft/Azure, IBM or Red Hat platforms against the same contracts; do not create or implement them in this effort. Core compose must not require AWS accounts, credentials or endpoints. A locally optional emulator is not a live AWS dependency; retain it only if useful without making it a required cloud-specific integration.

AWS inventory, secure backup/restore evidence and separately approved decommissioning remain I-S01 responsibilities. Production provider selection or a live production cutover is future infrastructure/integration work, not an acceptance gate for the cloud-agnostic local stack.

## Execution Notes

Reserved for the execution agent. No implementation, tests, service changes or publication have been performed.
