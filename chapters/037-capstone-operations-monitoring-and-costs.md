# Chapter 037: Capstone — Operations, Monitoring, and Costs

## Project brief

Take the full-stack notes app from Chapter 036 and create an operations plan for a real deployment. The goal is not “zero errors”; it is to detect issues early, reduce customer impact, recover safely, and control spend.

## 1. Draw the system

Example:

```text
Browser
  ├── Static frontend (global CDN)
  └── HTTPS API (Render Web Service)
          ├── same-region internal connection → Render Postgres
          └── optional internal connection → Key Value queue/cache
```

For each component, record its owner, region, public/private exposure, data stored, and failure impact.

## 2. Define indicators

Choose a small set of user-focused indicators:
- availability of `GET /api/notes`,
- 5xx rate,
- p95 request latency,
- Postgres connection count and storage,
- queue backlog/oldest job if using a worker,
- frontend build and external availability checks.

Agree on alert thresholds and who responds. Do not create alerts nobody owns.

## 3. Release and recovery process

For each release:
1. Review code and migration.
2. Test in preview/staging with synthetic data and sandbox integrations.
3. Deploy and confirm health checks.
4. Watch errors, latency, database connections, and key user flows.
5. Roll back only if schema and side effects make it safe.
6. If unsafe to serve traffic, use maintenance mode if supported and fix forward.

Keep database migrations backward-compatible during overlapping versions. A deploy rollback is not a database restore.

## 4. Backup drill

Create a written recovery runbook:
- identify backup/PITR availability and window for your plan,
- restore to a separate recovery database,
- validate row counts and representative records,
- update connection strings in the service/environment group,
- test app flows against the recovered instance,
- retain the old database until all consumers are confirmed,
- document who can execute each step.

Run the drill on a schedule and measure actual recovery time.

## 5. Cost review

Estimate:
- API instance count and plan,
- database plan, storage, backups,
- Key Value memory/persistence,
- worker/cron/workflow compute,
- bandwidth and build pipeline usage,
- preview instances and stale resources.

Use Render's Billing page and current plan/pricing details. Set sensible autoscaling maximums, preview expirations, and reminders for resources that should be deleted. A cheaper plan is not a win if it violates availability or recovery requirements.

## Exercises (answers included)

1. Why is a service-level 2xx health check not enough to monitor user experience? **Answer:** users may still face slow or broken API/frontend flows; track latency, errors, and end-to-end journeys too.
2. Can the API rollback reverse a payment already processed? **Answer:** no; external side effects need their own idempotency/compensation strategy.
3. Why test restoring to a separate database? **Answer:** validate recovery without overwriting the production source before cutover.
4. What should be done with preview resources after a PR closes? **Answer:** confirm they are removed or expire, to avoid cost and data exposure.
5. Why bound autoscaling? **Answer:** protect against runaway cost and unintended resource growth.

## Challenge: incident tabletop

Scenario: API 5xx rises after a deploy; Postgres is healthy; checkout notifications are duplicated. **Sample response:** identify affected deploy/time; stop duplicate side effects using idempotency or temporarily disable that operation; inspect logs and recent code; determine whether rollback is schema-safe; roll back or fix forward; validate checkout and notifications; notify stakeholders; write a follow-up action to prevent repeat events.

## Deliverables

- [ ] Architecture diagram and data flow.
- [ ] Dashboard/monitoring indicators and alert owner.
- [ ] Deploy and rollback runbook.
- [ ] Backup restore drill results and recovery target.
- [ ] Monthly cost estimate and resource-expiry policy.
- [ ] Security review of public routes and credentials.

## Key takeaways

- Monitor user-visible outcomes and system resource limits.
- A recovery plan must be exercised.
- Rollbacks, database restore, and compensating business actions are distinct.
- Cost controls are part of capacity and architecture decisions.

## Further reading

- [Render: Service Metrics](https://render.com/docs/service-metrics)
- [Render: Postgres Backups](https://render.com/docs/postgresql-backups)
- [Render: Rollbacks](https://render.com/docs/rollbacks)
- [Render: Scaling](https://render.com/docs/scaling)

**Next:** [Glossary, Practice Plan, and Next Steps](038-glossary-practice-plan-and-next-steps.md).

