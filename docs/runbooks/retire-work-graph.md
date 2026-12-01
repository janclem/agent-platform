# Retire Work Graph

Owner requested removal of all billable Work Graph resources, including backups.
This is irreversible: no database or encrypted archive retention is required.
Terraform now declares no resources in `infra/work-graph`; retain its HCP state
and provider configuration until teardown and a no-change plan are verified.

## Reviewed plan

The production plan on 2026-11-30 reports 0 additions, 0 changes, 11 deletions:

- Workers `work-graph-api` and `work-graph-observer`.
- Their two custom domains.
- Queues `work-graph-github-deliveries` and `work-graph-github-deliveries-dlq`.
- R2 bucket `work-graph-database-backups`.
- Work Graph Access application and policy.
- Two `terraform_data` bookkeeping records. Removing these does **not** delete
  the external resources their creation helpers provisioned.

## Execution order

1. Merge this change. The CD and backup workflows are removed, preventing
   automatic or manual runs from the default branch. Check for and cancel any
   earlier deployment or backup run still in progress before deleting resources.
2. Record the external resource IDs before applying, from the existing state:
   Neon project `icy-flower-06813956`, Hyperdrive configuration
   `554437914f45432986de36524d130a05`, and Access service token
   `83ad032f-ea90-45b5-8ce1-cc11777444e5`. Verify their live names are respectively
   `work-graph`, `work-graph-db`, and `work-graph-agents` before deletion.
3. Empty only `work-graph-database-backups`, including checksum sidecars and
   incomplete multipart uploads. Inspect the live bucket lock policy first.
   The repository policy locks objects for eight days; if deletion is refused,
   resolve that policy or wait until retention expires. Do not report the bucket
   removed while objects remain. This step is outside Terraform: provider v4
   does not empty nonempty R2 buckets.
4. From merged `main`, run `mise run work-graph-infra:plan`. Verify every deletion
   above and no unrelated resources. The owner runs
   `mise run work-graph-infra:apply`; agents must not run Terraform apply.
5. After Workers are gone, delete the verified Hyperdrive configuration, then
   the dedicated Neon project (all branches and data), and revoke the verified
   Access service token using their service consoles or APIs. These objects
   have no Terraform destroy provisioner and must be verified absent separately.
6. Disable the GitHub evidence app's Work Graph webhook delivery, and any
   external coordinator schedule that calls Work Graph. Retain unrelated app
   functionality, repositories, domains, and infrastructure.
7. Check Cloudflare Billing > Subscriptions and the Neon organization's billing.
   Cancel or downgrade paid plans dedicated to this project. Resource deletion
   alone is not evidence of subscription cancellation; check for unrelated
   consumers before changing an account-wide plan. Cloudflare cancellation takes
   effect at the end of the billing period, so already incurred charges remain.
8. Verify the Workers, domains, queues, bucket, database, Hyperdrive and service
   token are absent. Run a fresh Terraform plan: it must report no changes.
   Record subscription cancellation/downgrade confirmations and remaining charges.

Source: [Cloudflare subscription cancellation](https://developers.cloudflare.com/billing/manage/cancel-subscription/).

The saved local `.planfile` is not committed and may be stale after a merge or
cleanup. Regenerate it before apply. Do not run foundation destroy: that root
manages shared GitHub and platform infrastructure.
