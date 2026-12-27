# 0006. Validate in CI without cloud credentials

- **Status:** Accepted
- **Date:** 2026-10-23 (recorded 2026-12-27)

## Context

Every pull request should be checked automatically. A check that plans against a real account needs AWS credentials in runs triggered by pull requests, and it ties the result to the state of one account. This repository is a reference baseline with no deployed environment, so there is no account to plan against.

## Decision

Automatic runs validate the configuration locally. Cloud operations are manual.

- Pull requests and pushes to `main` run format, init, validate, tests, the cloud-configuration guard tests, an advisory Trivy scan and documentation generation, with no AWS authentication.
- Terraform tests use `command = plan` with mocked AWS and TLS providers. Assertions inspect the generated configuration, such as policy JSON, security-group rules and routes.
- A cloud plan or apply starts only from a manual run on `main`. Apply goes through the `production` environment.
- The Trivy scan is advisory: findings at medium severity or above are reported and do not fail the job. Scanner errors and an invalid report do.
- The workflow does not commit generated documentation or publish saved plans.

## Alternatives

- **Plan against a real account on every pull request.** Catches provider and account errors early. Set aside because it needs credentials in pull-request runs and an account that does not exist for this baseline.
- **Apply automatically on merge.** Removes a manual step and removes the review of the plan.
- **Make the security scan blocking.** Stronger gate. Kept advisory because the scan covers one static scenario with example inputs.

## Consequences

- Pull requests get fast feedback, and no credential is available to code in a pull request.
- Mocked providers validate local configuration and synthesize the responses a real provider would return. Passing tests do not show that EKS or its add-ons are available in a region, that nodes bootstrap, that security groups attach as intended or that private endpoints connect.
- A passing security job does not mean there are no findings.
- Validation in an AWS account remains outstanding and is tracked in the status table of the README.

## References

- [Pipeline](../PIPELINE.md)
- [Test results](../TEST_RESULTS.md)
- [Changelog](../../CHANGELOG.md): "Workflow repair" and "EKS compatibility and network defaults"
