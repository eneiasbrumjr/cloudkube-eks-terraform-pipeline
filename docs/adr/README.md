# Architecture Decision Records

Each record states one decision that shapes this repository: the context, what was decided, the alternatives and the consequences, including the costs. Longer reference material stays in [`docs/`](../); a record links to it instead of repeating it.

| No. | Decision | Status |
| --- | --- | --- |
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | Accepted |
| [0002](0002-private-endpoints-instead-of-nat.md) | Private AWS endpoints instead of NAT for node egress | Accepted |
| [0003](0003-private-kubernetes-api-by-default.md) | Private Kubernetes API endpoint by default | Accepted |
| [0004](0004-operator-run-bootstrap.md) | Separate, operator-run bootstrap for state and CI identity | Accepted |
| [0005](0005-oidc-only-with-separate-plan-and-apply-roles.md) | OIDC only, with separate plan and apply roles | Accepted |
| [0006](0006-validate-without-cloud-credentials.md) | Validate in CI without cloud credentials | Accepted |

Records 0002 to 0006 describe decisions that were implemented on 2026-10-23 and written down on 2026-12-27 from the changelog and the reference documents. They describe configuration. None of them has been exercised against an AWS account; see the status table in the [README](../../README.md#status).

## Adding a record

1. Copy [`template.md`](template.md) to `NNNN-short-title.md`, using the next number.
2. Keep it to about one page. Link to the reference documents for detail.
3. Add it to the table above in the same pull request as the change it explains.
4. Do not rewrite an accepted record when the decision changes. Write a new record and mark the old one as superseded, with a link.
