# What a briefing looks like

Redacted example. Account names, resource names and figures are invented; the structure, the
evidence lines and the wording are what OpsAgent actually sends.

```
OpsAgent · morning briefing · acme-prod (1234-5678-9012)
Generated 2026-12-03 07:00 UTC · read-only · 11 checks ran, 0 skipped

CRITICAL (1)
  Public RDS snapshot
    arn:aws:rds:us-east-1:...:snapshot:orders-nightly-2026-12-02
    Evidence: snapshot attribute restore = all; encrypted = false; 41 GB
    Check: public-exposure/rds-snapshot · last changed 2h ago
    Exposure since: first seen 2026-12-03 03:41 UTC, checked every 15 minutes
    Do this: modify-db-snapshot-attribute --values-to-remove all
    AWS docs: RDS snapshot sharing

HIGH (2)
  Access key older than 90 days
    User: ci-deployer · key AKIA...7Q2 · created 2026-06-11 (175 days)
    Check: iam-hygiene/old-access-keys · no use in the CloudTrail window
    Do this: rotate, then deactivate the old key
    AWS docs: IAM credential report

  Database reachable from the internet
    Resource: db-orders-prod · port 5432 · security group sg-0a1b... opened to 0.0.0.0/0
    Check: public-exposure/open-admin-ports · seen in 3 of 3 sweeps
    Do this: restrict the group to the application subnet
    AWS docs: VPC security groups

MEDIUM (1)
  Dataset with no backup plan
    Resource: dynamodb/orders-events · no backup plan covers it
    Check: backup-coverage/uncovered-resource
    Do this: attach the plan that covers the other tables
    AWS docs: AWS Backup

COST
  Spend 2026-12-02 was $412, 2.1x its 30-day baseline ($196)
  Largest change: us-east-1 NAT gateway data processed, +$188
  Check: cost/anomaly-day

CHANGED SINCE YESTERDAY
  Resolved: 2 findings (open security group sg-0c9d..., unencrypted volume vol-03fa...)
  New: 1 finding (public snapshot above)
  Still open: 9 findings

WHAT OPSAGENT DID NOT CHECK
  Nothing skipped on this account.
  Not covered by any check: application errors, latency, business metrics.
```

## What the example is showing

- Every finding names the resource, the evidence it was read from, and the check that produced it.
- Urgent exposures say how recently they were checked, so "public since this morning" is not confused with "public for a week".
- Resolved findings are reported, not silently dropped.
- The last section says what the checks cannot see. A briefing that pretends to cover everything
  is the reason people stop reading them.
