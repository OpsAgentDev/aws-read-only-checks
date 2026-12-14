# OpsAgent read-only AWS checks

Eleven deterministic checks that run against an AWS account through a read-only role, what each
one looks for, and the CloudFormation template that grants exactly the reads they need.

This repository documents the checks and the policy. It is not a tool you install: OpsAgent
runs them as a hosted agent and sends a morning briefing and a weekly report. Everything here
is what you would verify before pointing an agent at a production account.

- Read-only: the role allows an allowlist of reads and carries an explicit data-plane deny.
  Nothing in this repository or in OpsAgent writes to your account.
- No model in the loop: each check is deterministic. The finding names the resource, the
  evidence and the check that produced it.
- Not a CSPM tool: no posture score, no CIS/PCI/NIST mapping, no runtime detection.

## What runs when

| Cadence | Checks |
| --- | --- |
| Every 15 minutes | Public snapshots (RDS instance, Aurora cluster, disk), databases reachable from the internet, admin and database ports open to the world, audit-trail status |
| Nightly | Everything else |

## The eleven checks

| Check | What it looks at | AWS documentation |
| --- | --- | --- |
| Idle resources and cost anomalies | Unattached volumes, unused addresses, machines averaging under 5% CPU over 7 days, load balancers a week old with no requests in 7 days, and days when spend jumps above its 7- and 30-day baselines | [Cost Management](https://docs.aws.amazon.com/cost-management/latest/userguide) |
| IAM hygiene | Access keys older than 90 days, console users without MFA, AdministratorAccess attached directly to a user, root use in the last 30 days, root without MFA | [IAM credential report](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_getting-report.html) |
| IAM role trust policies | Roles anyone in any AWS account can assume, and roles trusting another account with no real ExternalId condition | [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide) |
| Public exposure | Public RDS instance snapshots, Aurora cluster snapshots and EBS snapshots; databases anyone can reach; public buckets; storage without public-access blocking; admin or database ports open to the internet | [S3 access control](https://docs.aws.amazon.com/AmazonS3/latest/userguide), [VPC security groups](https://docs.aws.amazon.com/vpc/latest/userguide) |
| Backup coverage | Resources no backup plan covers, plans with no backup in 35 days, failed jobs, one-day retention, and whether restore permissions are actually in place | [AWS Backup](https://docs.aws.amazon.com/aws-backup/latest/devguide) |
| Certificate expiry | Certificates close to expiring, managed renewals that failed, certificates attached to nothing | [ACM](https://docs.aws.amazon.com/acm/latest/userguide) |
| Logging and detection gaps | Audit logging off or not writing, threat detection switched off in a region, log groups with no retention limit | [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html), [GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug) |
| Idle GPUs and stuck training jobs | GPU machines under 5% use for a day; training jobs running far longer than usual or past 24 hours | [CloudWatch metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/) |
| Encryption at rest | Unencrypted database storage, unencrypted disks (more urgent when attached), unencrypted snapshots | [EBS encryption](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-encryption.html) |
| Instance hardening | Servers still accepting IMDSv1, which makes credential theft easier | [Instance metadata options](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-options.html) |
| Credential depth | Access keys created and never used, users holding two active keys, console passwords unused for a long time | [IAM credential report](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_getting-report.html) |

No single AWS page covers the GPU check: it combines CloudWatch utilisation metrics with the training service's job status.

Each finding cites the resource and the evidence it was read from. When a read is not
permitted, the check stays silent rather than guess.

## The policy

`policy/opsagent-read-role-v5.yaml` is the CloudFormation template OpsAgent asks you to create.
It adds one read to version 4, `backup:ListRestoreJobs`, which lets the weekly report the last
successful restore test. `policy/opsagent-read-role-v4.yaml` is the previous version, kept for
reference: connections created with it keep working, and updating the stack to version 5 adds
that read. The template is parameterised: an ExternalId issued per connection, the OpsAgent
principal that may assume the role, and a short organisation id used in the role name.

Read it before you run it. That is the point of publishing it: the allowlist is the product's
security claim, so it should be reviewable without a sales call.

## Sources

Behaviour above is documented on [opsagent.dev/features/checks](https://opsagent.dev/features/checks),
with a sample output at [opsagent.dev/sample-report](https://opsagent.dev/sample-report). AWS
behaviour referenced by the checks comes from the AWS documentation linked per check above.

A redacted example of the morning briefing is in [briefing.md](briefing.md): the structure,
evidence lines and wording OpsAgent actually sends.

## Licence

MIT. See [LICENSE](LICENSE).

Maintained by [OpsAgent](https://opsagent.dev). Issues and corrections are welcome; the checks
described here are what the hosted product runs, and this repository follows it.

