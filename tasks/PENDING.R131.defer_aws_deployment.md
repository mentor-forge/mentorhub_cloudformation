# R131 – Freeze unfunded deployment execution and separate current scope

**Status**: Pending

**Type**: Feature

**Depends On**: none

**Description**: Capture AWS configuration, plan decommissioning, and preserve future provisioning — freeze unfunded deployment execution and separate current scope.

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
- `tasks/PENDING.R031.shared_services_cloudtrail_budget.md`
- `tasks/PENDING.R040.dev_governance_network.md`
- `tasks/PENDING.R050.dev_data_secrets.md`
- `tasks/PENDING.R060.dev_compute_platform.md`
- `tasks/PENDING.R070.dev_edge_services.md`
- `tasks/PENDING.R080.pilot_coordinator.md`
- `tasks/PENDING.R090.remaining_dev_services.md`
- `tasks/PENDING.R100.cicd_ecs_deploy.md`
- `tasks/PENDING.R110.documentation_hygiene.md`
- `tasks/PENDING.R120.staging.md`
- `tasks/PENDING.R130.production.md`
- `tasks/RUNNING.R020.codeartifact_import.md`
- `tasks/RUNNING.R030.ecr_ghcr_connection.md`
- `tasks/RUNNING.R108.codeartifact_phase5_stage0_spa.md`

Source issue is authoritative for this migration. The agreed migration supersedes old CodeArtifact-auth prerequisites only in the paths explicitly migrated by these tasks; do not rewrite unrelated framework rules.

## Goals

- Document I-S01 as inventory/configuration capture, validation-only CI, teardown preparation and future restoration, not authorization to deploy or delete resources.
- Review existing RUNNING/PENDING AWS deployment/import tasks and mark them deferred/blocked in the task index and individual files, preserving requirements/history; rename their status prefixes to BLOCKED so filename and in-file status agree during future execution. In particular R100 ECR/ECS rollout must not execute under this exit effort.
- Define task ordering override: run this I-S01 chain before any older unfunded deployment tasks. Preserve evidence of already completed work; no stack import/apply/deploy/teardown commands run.

### Craftsmanship Expectations

Keep package, auth and deployment ownership in the existing shared modules. Preserve APIs and runtime contracts unless the recorded migration decision explicitly requires a change; remove obsolete AWS auth knowledge rather than duplicate it. Keep every dependency reference reproducible.

## Testing Expectations

These checks are for future execution; none were run while creating this plan.

- Review every existing pending/running deployment task and index status for an explicit stop gate. Documentation-only validation; AWS validate-template/deploy/import checks are intentionally not applicable to this task.

## Outputs

- `README.md`
- `ARCHITECTURE.md`
- `tasks/README.md`
- `docs/aws-exit-scope.md`
- `tasks/PENDING.R031.shared_services_cloudtrail_budget.md`
- `tasks/PENDING.R040.dev_governance_network.md`
- `tasks/PENDING.R050.dev_data_secrets.md`
- `tasks/PENDING.R060.dev_compute_platform.md`
- `tasks/PENDING.R070.dev_edge_services.md`
- `tasks/PENDING.R080.pilot_coordinator.md`
- `tasks/PENDING.R090.remaining_dev_services.md`
- `tasks/PENDING.R100.cicd_ecs_deploy.md`
- `tasks/PENDING.R110.documentation_hygiene.md`
- `tasks/PENDING.R120.staging.md`
- `tasks/PENDING.R130.production.md`
- `tasks/RUNNING.R020.codeartifact_import.md`
- `tasks/RUNNING.R030.ecr_ghcr_connection.md`
- `tasks/RUNNING.R108.codeartifact_phase5_stage0_spa.md`

- `tasks/BLOCKED.R031.shared_services_cloudtrail_budget.md` — destination of deferred legacy task rename
- `tasks/BLOCKED.R040.dev_governance_network.md` — destination of deferred legacy task rename
- `tasks/BLOCKED.R050.dev_data_secrets.md` — destination of deferred legacy task rename
- `tasks/BLOCKED.R060.dev_compute_platform.md` — destination of deferred legacy task rename
- `tasks/BLOCKED.R070.dev_edge_services.md` — destination of deferred legacy task rename
- `tasks/BLOCKED.R080.pilot_coordinator.md` — destination of deferred legacy task rename
- `tasks/BLOCKED.R090.remaining_dev_services.md` — destination of deferred legacy task rename
- `tasks/BLOCKED.R100.cicd_ecs_deploy.md` — destination of deferred legacy task rename
- `tasks/BLOCKED.R110.documentation_hygiene.md` — destination of deferred legacy task rename
- `tasks/BLOCKED.R120.staging.md` — destination of deferred legacy task rename
- `tasks/BLOCKED.R130.production.md` — destination of deferred legacy task rename
- `tasks/BLOCKED.R020.codeartifact_import.md` — destination of deferred legacy task rename
- `tasks/BLOCKED.R030.ecr_ghcr_connection.md` — destination of deferred legacy task rename
- `tasks/BLOCKED.R108.codeartifact_phase5_stage0_spa.md` — destination of deferred legacy task rename

Only these implementation files may change. The orchestrator may also update/rename this task record under the established lifecycle.

## Execution boundary

This is a reviewable plan, not an execution record. Execute only this task's listed outputs when orchestration is separately authorized. Do not touch excluded MongoDB/Runbook utility repos, publish packages/tags, mutate issue/project state, or delete/provision AWS resources as a side effect. Future workflow publication happens only through the reviewed maintainer release path.

Where a task requires an unpublished release, unavailable live schema or operator evidence, stop execution at that prerequisite and report it; do not guess values or substitute the unrelated PyPI api-utils package. Pending status describes the plan's review state, not proof that external execution gates are satisfied.

## Dependencies / Ordering

Run before the existing unfunded deployment tasks; explicitly defer them rather than following their old filename order.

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
