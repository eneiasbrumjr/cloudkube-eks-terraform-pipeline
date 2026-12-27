# Live Validation Runbook

Prepared: 2026-12-27. **Not executed.** This is a plan for the first validation in an AWS account. Nothing in it has been run, and the commands create resources that incur charges.

The repository has only been validated statically: formatting, `terraform validate`, plan tests with mocked providers and a configuration scan. This runbook describes how to check the two rows that the [README status table](../README.md#status) marks as "Not validated", what evidence to keep, and what to update afterwards.

## Choose the scope

| Level | What it exercises | What it leaves out |
| --- | --- | --- |
| **1. Workload only** | `infra/` applied by an operator with local state: VPC, endpoints, EKS, node group, add-ons | Bootstrap, remote state, GitHub OIDC roles, the manual pipeline jobs |
| **2. Full path** | Level 1 plus `bootstrap/`, state migration, OIDC trust and a manual `plan` from GitHub Actions | Application workloads, upgrades, failure scenarios |

Start with Level 1. It answers the main open question, whether nodes join and add-ons run with no NAT gateway, in one short session that can be destroyed completely. Level 2 creates resources that are deliberately hard to remove (`prevent_destroy`, a KMS deletion window) and is better done once Level 1 has passed.

## Before you start

- Use an account or sandbox where a new VPC and EKS cluster cannot affect anything else. This runbook targets a new cluster only.
- Create a budget alert for the account before applying.
- Use operator credentials on your own machine. Do not use the CI roles, and do not store credentials in the repository.
- Use Terraform 1.12.2 and the committed provider lockfile.
- Confirm that Kubernetes 1.36 is still in standard support on EKS. [COMPATIBILITY.md](COMPATIBILITY.md) records 2027-08-02 as the end of standard support; after that date the control-plane rate is higher.
- Decide how you will reach the Kubernetes API (step 2 below).

## Cost of a Level 1 session

A conditional estimate for `us-east-1` with the example inputs. Verify every rate for your region and date in the [AWS Pricing Calculator](https://calculator.aws/) before relying on it.

| Item | Basis | Per hour |
| --- | --- | ---: |
| EKS control plane, standard support | USD 0.10 per cluster-hour ([EKS pricing](https://aws.amazon.com/eks/pricing/)) | 0.10 |
| Interface endpoints | 4 services × 2 AZs × USD 0.01 per endpoint-AZ-hour ([PrivateLink pricing](https://aws.amazon.com/privatelink/pricing/)) | 0.08 |
| Worker nodes | 2 × `t3.medium` On-Demand; check the current rate in [EC2 pricing](https://aws.amazon.com/ec2/pricing/on-demand/) | about 0.08 |
| Root volumes, logs, KMS requests, endpoint data processing | Small for a short session; not estimated | not estimated |

That is roughly USD 0.26 per hour for the itemized rows, so a two-hour session should cost on the order of one US dollar plus the rows that are not estimated. The estimate assumes the stack is destroyed in the same session. A stack left running costs the same amount every hour.

The customer-managed KMS key for secrets encryption has a monthly charge while it exists. After `terraform destroy` it is scheduled for deletion with a 30-day window; check the [KMS pricing](https://aws.amazon.com/kms/pricing/) page for how keys pending deletion are billed.

## Level 1 procedure

### 1. Confirm the account

```bash
aws sts get-caller-identity
aws configure get region
```

Stop if the account or region is not the one you intend to use.

### 2. Prepare inputs and choose an access path

```bash
cd infra
cp terraform.tfvars.example terraform.tfvars
```

The default API endpoint is private, and this repository does not provision a path into the VPC. Pick one:

- **A. AWS APIs only.** Keep the defaults. You can still confirm that the cluster, node group and add-ons become active, which shows that nodes joined. You cannot run `kubectl`.
- **B. Temporary restricted public access.** Set `cluster_endpoint_public_access = true` and `cluster_endpoint_public_access_cidrs = ["<your public IPv4>/32"]`, keeping private access enabled. This allows the `kubectl` checks below. Record in the results that this deviates from the default.

Option B gives better evidence. Option A validates the default configuration exactly as shipped. Running A first and then B as a change to the same stack covers both.

### 3. Plan, review and apply

```bash
terraform init -input=false -lockfile=readonly
terraform plan -out=validation.tfplan
terraform show validation.tfplan
terraform apply validation.tfplan
```

Check the plan for the expected shape before applying: no NAT gateway, four interface endpoints in each private subnet, one S3 gateway endpoint, one node group. Note the start and end time of the apply. Saved plans and state can contain sensitive values; keep them out of Git and out of logs.

### 4. Collect evidence

Save the output of each command. Redact the account ID before publishing anything.

```bash
CLUSTER=$(terraform output -raw cluster_name)
VPC=$(terraform output -raw vpc_id)

# Cluster is active, with the endpoint settings you chose
aws eks describe-cluster --name "$CLUSTER" \
  --query 'cluster.{status:status,version:version,vpc:resourcesVpcConfig}'

# Node group is ACTIVE with no health issues: nodes joined without NAT
NODEGROUP=$(aws eks list-nodegroups --cluster-name "$CLUSTER" --query 'nodegroups[0]' --output text)
aws eks describe-nodegroup --cluster-name "$CLUSTER" --nodegroup-name "$NODEGROUP" \
  --query 'nodegroup.{status:status,health:health,amiType:amiType,subnets:subnets}'

# Add-ons are ACTIVE
for a in vpc-cni kube-proxy coredns aws-ebs-csi-driver; do
  aws eks describe-addon --cluster-name "$CLUSTER" --addon-name "$a" \
    --query 'addon.{name:addonName,status:status,version:addonVersion}'
done

# Endpoints exist and no NAT gateway does
aws ec2 describe-vpc-endpoints --filters "Name=vpc-id,Values=$VPC" \
  --query 'VpcEndpoints[].{service:ServiceName,type:VpcEndpointType,state:State}'
aws ec2 describe-nat-gateways --filter "Name=vpc-id,Values=$VPC" \
  --query 'NatGateways[].State'
```

With access option B:

```bash
aws eks update-kubeconfig --region us-east-1 --name "$CLUSTER"
kubectl get nodes -o wide
kubectl get pods -A -o wide
```

Nodes in `Ready` and the system pods in `Running` show that images were pulled through the private ECR and S3 paths, and that the CNI, DNS and the EBS CSI controller started.

### 5. Optional deeper checks

These need a container image that the nodes can pull, which means an image in a private ECR repository in the same region. Public registries are not reachable by design.

- **Denied external destination.** Run a pod from a mirrored image that includes `curl`, and confirm that a request to an external HTTPS site times out.
- **IRSA and regional STS.** From a pod with a service account bound to a role, confirm that `aws sts get-caller-identity` returns that role.
- **EBS provisioning.** Create a `PersistentVolumeClaim` with a StorageClass that uses `ebs.csi.aws.com`, attach it to a pod and confirm that the volume binds. Delete the claim before destroying the stack.

Treat these as a second session if time is short. Record any that were skipped.

### 6. Destroy and confirm

Delete every Kubernetes object you created first, so that no load balancer or volume is left behind. Then:

```bash
terraform destroy
aws eks list-clusters
aws ec2 describe-vpc-endpoints --filters "Name=vpc-id,Values=$VPC" --query 'VpcEndpoints[].State'
aws ec2 describe-volumes --filters "Name=status,Values=available" --query 'Volumes[].VolumeId'
aws logs describe-log-groups --log-group-name-prefix "/aws/eks/$CLUSTER" --query 'logGroups[].logGroupName'
```

Check the billing console the next day for anything still accruing.

## Level 2 outline

Follow the [bootstrap runbook](../bootstrap/README.md) and [REMOTE_STATE.md](REMOTE_STATE.md); this section only lists what to prove.

- The bootstrap applies from a reviewed saved plan, and its state migrates to the bucket deliberately.
- The observed GitHub OIDC subject matches the configured format. The repository was renamed after GitHub's immutable-subject rollout, so confirm `legacy` or `immutable` from a real token claim; see [OIDC.md](OIDC.md).
- The plan role can run a manual `plan` from GitHub Actions on `main`, and cannot read the bootstrap state.
- The apply role is reachable only through the `production` environment with its protections configured.

The state bucket and its KMS key use `prevent_destroy`, and the key has a 30-day deletion window. Removing them is a manual, deliberate operation, and the key has a monthly charge until it is deleted. Decide beforehand whether this environment is meant to stay.

## After a successful run

Update, in one pull request:

1. **README status table:** change "Live AWS deployment" and, as far as the checks went, "Runtime behavior", with the date and region.
2. **[TEST_RESULTS.md](TEST_RESULTS.md):** add a dated entry with the commands, the outcomes, the access option used, the checks that were skipped and the limits.
3. **[PROJECT_STATUS.md](PROJECT_STATUS.md):** move the validated items out of the backlog.
4. **[Decision records](adr/README.md):** the note that nothing has been exercised in an AWS account, and the matching consequence lines in the records that were validated.
5. **CHANGELOG.md:** a new entry.

If a check fails, record the failure the same way. A documented failure with its cause is useful evidence and usually points to a decision record that needs revisiting.

## What a passing run does not show

One short session in one region does not establish workload compatibility, behavior under load, upgrade paths, recovery from an AZ failure, or the cost of a long-running environment. It shows that the default configuration creates a working cluster on that date.
