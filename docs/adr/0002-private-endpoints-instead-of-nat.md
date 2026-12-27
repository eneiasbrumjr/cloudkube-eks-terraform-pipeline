# 0002. Private AWS endpoints instead of NAT for node egress

- **Status:** Accepted
- **Date:** 2026-10-23 (recorded 2026-12-27)

## Context

Worker nodes run in private subnets. To join the cluster and pull images they must reach the EC2, ECR and STS APIs and read image layers from S3. The common way to provide this is a NAT gateway, which gives nodes a route to the whole internet. A NAT gateway does not restrict destinations by itself, so what a node can reach is decided elsewhere or not at all.

## Decision

Make outbound destinations explicit and private by default.

- No NAT gateway is created by default (`enable_nat_gateway = false`).
- Four interface endpoints (`ec2`, `ecr.api`, `ecr.dkr`, `sts`) are created in every private subnet, plus an S3 gateway endpoint whose policy allows ECR layer reads and explicitly listed read buckets only.
- Node security-group egress allows the private Kubernetes API, those endpoints, the regional S3 prefix list and internal node and pod traffic.
- External HTTPS is an opt-in that needs both a NAT gateway and an explicit list in `eks_external_https_cidrs`.
- SSM access and additional interface services are separate opt-ins.

## Alternatives

- **NAT gateway as the default path.** Simpler, and it works with public registries and package repositories. Set aside because the route alone does not limit destinations, and because it has hourly and data-processing charges of its own.
- **NAT and endpoints together by default.** Covers every dependency, at the cost of paying for both paths.
- **Fewer endpoints, or endpoints in a single AZ.** Lowers the recurring cost and changes availability or traffic paths. Left as an explicit choice for the operator.

## Consequences

- Destinations that nodes can reach are listed in the configuration.
- The endpoints have a recurring cost whether or not they are used. As a conditional example, four services in two AZs at USD 0.01 per endpoint-AZ-hour come to USD 58.40 per month for the hourly component alone, before data processing and every other service. This design is not claimed to be the cheapest topology.
- Images must come from regional private ECR repositories. Public registries and the first pull through an ECR pull-through cache need additional reviewed connectivity.
- Enabling NAT adds its charges to the endpoints; no endpoint is removed automatically.
- Interface endpoint policies remain full access, and security groups cannot filter the VPC DNS resolver. This is not a data perimeter.
- Adopting this in an existing cluster replaces the node group and can disrupt other clients of the same route tables. The existing NAT path should stay until the replacement is verified.
- Node bootstrap and endpoint connectivity have not been verified in an AWS account.

## References

- [FinOps and security trade-offs](../FINOPS_SECURITY.md)
- [Network security](../NETWORK_SECURITY.md)
- [Changelog](../../CHANGELOG.md): "Effective node egress and private service paths"
