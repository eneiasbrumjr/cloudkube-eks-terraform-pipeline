# 0004. Separate, operator-run bootstrap for state and CI identity

- **Status:** Accepted
- **Date:** 2026-10-23 (recorded 2026-12-27)

## Context

The workload pipeline needs three things before it can run: a remote state bucket, an encryption key and AWS roles that GitHub Actions can assume. If the same Terraform root and the same roles managed those resources, the pipeline could change its own trust policy or the storage that holds its state. A mistake or a compromised workflow would then have a path to more privilege.

## Decision

Keep the backing resources in an independent Terraform root, `bootstrap/`, that an operator applies and the pipeline never does.

- `bootstrap/` has its own provider lockfile, tests and state. It defines the S3 state bucket, a customer-managed KMS key, the GitHub OIDC provider (created or explicitly reused) and the plan and apply roles.
- Workload and bootstrap state use different keys in the same bucket, and inputs reject a collision.
- Both CI roles are explicitly denied access to the bootstrap state and lock, and they receive no permission to administer the bucket, the key or their own identity configuration.
- The bucket and key use `force_destroy = false` and Terraform `prevent_destroy`.
- The workflow validates `bootstrap/` with mocked providers and has no job that applies it.

## Alternatives

- **Manage state and identity in the workload root.** One root is simpler to run. Set aside because the roles that change the workload could then change their own trust and storage.
- **Create the resources by hand.** Fast for one account, and leaves no reviewable or testable definition.
- **Apply the bootstrap from CI.** Removes a manual step and requires a CI identity powerful enough to create identities, which is the privilege this design avoids.

## Consequences

- CI roles cannot widen their own access through Terraform.
- The first deployment has a manual, privileged step that needs an operator and a runbook: initial local state, then an explicit migration to the remote backend.
- The backend blocks in `infra/` stay commented until an operator activates them, so cloud operations are blocked by default.
- `prevent_destroy` is a Terraform planning safeguard, not an AWS deletion protection. Removing the declaration removes the safeguard.
- No bootstrap apply or state migration has been performed.

## References

- [Bootstrap runbook](../../bootstrap/README.md)
- [Remote state](../REMOTE_STATE.md)
- [Changelog](../../CHANGELOG.md): "Remote-state and GitHub identity bootstrap"
