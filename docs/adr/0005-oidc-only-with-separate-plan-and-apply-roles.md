# 0005. OIDC only, with separate plan and apply roles

- **Status:** Accepted
- **Date:** 2026-10-23 (recorded 2026-12-27)

## Context

The workflow needs AWS credentials for manual plan and apply runs. It used to prefer OpenID Connect and fall back to long-lived access keys stored as secrets. Stored keys do not expire by themselves and are valid from anywhere. A single role for both operations would also give a read-only plan the same permissions as a change.

## Decision

Authenticate with OIDC only, and split the identity by operation.

- The access-key fallback is removed. The workflow reads GitHub Actions variables (`AWS_ACCOUNT_ID`, `AWS_REGION`, `AWS_PLAN_ROLE_ARN`, `AWS_APPLY_ROLE_ARN`) and no access-key secrets.
- Plan and apply use different role ARNs. The workflow checks the account, the region and that the two ARNs are distinct before it requests credentials.
- Trust conditions require the exact audience, subject, repository ID, owner ID and the `main` ref. The apply role also requires the `production` environment. No wildcard subjects.
- The subject format (`legacy` or `immutable`) has no default and must be confirmed by the operator.
- The credentials action is pinned to a reviewed commit.

## Alternatives

- **Long-lived access keys in secrets.** Works without any identity setup. Set aside because of rotation, storage and exposure.
- **OIDC with a key fallback.** The previous state. A fallback keeps the keys and their risk in place.
- **One role for plan and apply.** Fewer resources, and no separation between reading and changing.
- **Broad trust, such as any branch of the repository.** Easier to configure and lets any branch or workflow assume the role.

## Consequences

- No long-lived AWS credential is stored in GitHub for these jobs.
- The roles must exist before the first cloud run, which depends on the bootstrap in [0004](0004-operator-run-bootstrap.md).
- The default role permissions cover the state backend only. Permissions for the workload itself need operator-reviewed policies.
- Naming the `production` environment in the workflow does not create its protections. Required reviewers and branch restrictions must be configured in GitHub.
- The environment approval comes before the plan generated inside the apply job. It is not an approval of that exact saved plan.
- A repository rename or transfer can change the subject. The observed subject must be confirmed before trust is configured.

## References

- [OIDC](../OIDC.md)
- [Pipeline](../PIPELINE.md)
- [Changelog](../../CHANGELOG.md): "State and OIDC maintenance"
