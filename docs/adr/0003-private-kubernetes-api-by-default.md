# 0003. Private Kubernetes API endpoint by default

- **Status:** Accepted
- **Date:** 2026-10-23 (recorded 2026-12-27)

## Context

An EKS cluster endpoint can be public, private or both. A public endpoint is convenient for administration from anywhere and exposes the API to the internet, protected by authentication and an optional CIDR allowlist. Earlier versions of this repository had advisory endpoint checks, which did not block a plan.

## Decision

The API is reachable only from inside the VPC unless the operator explicitly decides otherwise.

- Private access is enabled and public access is disabled by default. The control plane is attached to private subnets only.
- Public access requires explicit IPv4 CIDRs. Input validation rejects `0.0.0.0/0`, IPv6 ranges, malformed CIDRs and any configuration that leaves the cluster with no endpoint access.
- These checks are blocking input validations in the root module, so an invalid combination fails at plan time.
- Sources allowed to administer the private API are an explicit input.

## Alternatives

- **Public endpoint open to any address.** The least friction for a first deployment. Set aside because the baseline should not expose the API by default.
- **Public endpoint with a CIDR allowlist as the default.** Workable, but a default list would be either empty or an assumption about the operator's network. It remains available as an opt-in.
- **Keep advisory checks.** Set aside because a check that does not block is easy to miss.

## Consequences

- The API is not reachable from the internet in the default configuration.
- Administration needs a network path into the VPC, working DNS, authorized Kubernetes credentials and security-group rules that allow HTTPS from the administration host or network. This repository does not provision that path.
- A first deployment takes more preparation than with a public endpoint.
- Existing clusters with public access need a reviewed administration plan before adopting this default.

## References

- [Security posture](../SECURITY_POSTURE.md)
- [Deployment notes](../DEPLOYMENT.md)
- [Changelog](../../CHANGELOG.md): "EKS compatibility and network defaults"
