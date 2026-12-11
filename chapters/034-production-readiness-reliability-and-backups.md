# Chapter 034: Production Readiness, Reliability, and Backups

## Goals

Prepare a Render application for real users with capacity planning, health checks, recovery procedures, and operational ownership.

## 1. Reliability is a system property

A reliable app depends on code, database, network, deployment design, and response procedures. A green deployment badge alone does not prove a good user experience. Define what “available” means for your critical flows, then observe it.

## 2. Availability checklist

- Use HTTP health checks that verify critical readiness without being slow.
- Run multiple instances when uptime needs justify the added cost and your app supports it.
- Keep request handlers bounded; move long tasks to queues or Workflows.
- Use timeouts and retries with backoff for external dependencies.
- Make retries idempotent.
- Handle termination signals and reconnect long-lived clients.
- Monitor error rate, latency, CPU, memory, database connections, disk use, and queue backlog.

Render documents zero-downtime deploys for supported services, but attached persistent disks are an exception. Your app still must start, pass health checks, and drain work safely.

## 3. Data durability and backups

Choose storage based on data:
- Postgres for relational records.
- Key Value for cache/queues with an intentional persistence policy.
- Object storage for user files.
- Persistent disks only with their single-instance/deploy trade-offs.

For Render Postgres, understand which backups are available on your plan, how PITR creates a recovery instance, and how logical exports are retained. Keep additional portable backups where business requirements demand them. Test a restore to a separate target and record the time needed.

A backup plan is incomplete unless you know:
- who can initiate recovery,
- which services need a new connection string,
- how to verify restored data,
- when the original resource can be retired,
- expected recovery point/time objectives.

## 4. Deploy and incident readiness

Before production:
- test a deploy and rollback in staging,
- use backward-compatible database migrations,
- keep a runbook for a bad deploy, database outage, credential rotation, and provider failure,
- set notification recipients and escalation responsibility,
- record current owners and key service IDs,
- know how to enable maintenance mode if supported.

## Exercises (answers included)

1. What should a recovery drill verify? **Answer:** that the backup can be restored, data is correct, connections can be switched, and a responsible operator can complete it within the target.
2. Why not make health checks query every third-party integration? **Answer:** a noncritical provider outage can falsely mark the entire app unhealthy.
3. What does a persistent disk do to deployment availability? **Answer:** it disables zero-downtime deploys for that service.
4. Why use backward-compatible migrations? **Answer:** old and new instances can overlap, and rollback may run code against the current schema.

## Challenge: draft a production-readiness review

**Sample answer:** document app/service topology, environment secrets, health endpoint, capacity and limits, DB backups/PITR and restore rehearsal, storage locations, deploy/rollback test, alert owner, external dependency timeouts, incident runbooks, and cost boundaries. Identify every unchecked item before public launch.

## Key takeaways

- Reliability requires design, observability, and practiced recovery.
- Backups must be tested, and recovery objectives must be clear.
- Safe deploys depend on health checks, graceful shutdown, and compatible schema changes.
- Assign owners to alerts and runbooks.

## Further reading

- [Render: Uptime Best Practices](https://render.com/docs/uptime-best-practices)
- [Render: Health Checks](https://render.com/docs/health-checks)
- [Render: Postgres Backups](https://render.com/docs/postgresql-backups)
- [Render: Deploying on Render](https://render.com/docs/deploys)

**Next:** [Troubleshooting Common Render Failures](035-troubleshooting-common-render-failures.md).

