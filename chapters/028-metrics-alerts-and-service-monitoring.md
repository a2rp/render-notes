# Chapter 028: Metrics, Alerts, and Service Monitoring

## Goals

Use Render metrics to spot performance problems, configure event notifications, and build a useful monitoring routine.

## 1. Logs answer “what”; metrics answer “how much/how often”

Logs show individual events and errors. Metrics show patterns over time. Render's Metrics page can show CPU and memory for compute services, disk usage for persistent storage, HTTP requests for web services, and datastore metrics such as connections and database activity. Available graphs depend on service type and workspace plan.

Look at multiple signals together:
- CPU near the limit plus rising latency may suggest expensive code or insufficient compute.
- Memory climbing continuously may indicate a leak.
- High 5xx rate plus a recent deploy suggests a release regression.
- Database connections near their limit can indicate oversized pools or a traffic surge.
- Disk use approaching capacity requires cleanup or planned expansion.

A graph is a clue, not a diagnosis. Correlate its time range with logs, deploys, and user reports.

## 2. Notifications and alerts

Render can send email and/or Slack notifications for supported events such as failed builds/deploys, failed cron runs, and services becoming unhealthy. Configure workspace defaults and service-specific settings. These are event notifications; do not assume they replace application-level SLO alerts.

For custom thresholds (for example, p95 latency above a limit for several minutes), stream supported metrics to an OpenTelemetry-compatible provider when your workspace plan supports it, or use another monitoring system. Keep alert thresholds actionable to avoid alert fatigue.

## 3. Useful service-level indicators

Define simple indicators for your application:
- Availability: successful requests / total requests.
- Error rate: 5xx requests / total requests.
- Latency: p95 or p99 for a key endpoint.
- Queue delay: age of the oldest unprocessed job.
- Database health: active connections, query latency, and storage.

Set a target and a response owner. A monitor with no clear action is noise.

## 4. Monitoring routine

**After each deploy:** inspect deploy status, health checks, error rate, latency, and logs.
**Weekly:** review CPU/memory, storage, queue backlog, and database connections.
**Before a traffic event:** verify capacity, backups, and incident contacts.
**During an incident:** record start time, scope, recent deploys, user impact, and recovery action.

Static sites do not have runtime CPU metrics like a server process. For them, monitor build status, uptime from an external check, CDN/network behavior, and frontend errors.

## Exercises (answers included)

1. What is the difference between logs and metrics? **Answer:** logs record events; metrics aggregate measurements over time.
2. A deploy succeeds but 500 responses rise sharply. What should you correlate? **Answer:** the 5xx graph with request/runtime logs and the deploy timeline.
3. Is a CPU graph alone enough to prove a service is healthy? **Answer:** no; check latency, errors, dependencies, and user-visible behavior.
4. Why is an alert on every single transient spike often harmful? **Answer:** it creates noise and alert fatigue; use sustained thresholds and actionable responses.

## Challenge: write a simple API monitoring plan

**Sample answer:** measure request count, 5xx rate, and p95 latency; alert when sustained error/latency thresholds exceed the agreed SLO; monitor memory/CPU and DB connections as supporting signals; notify a named on-call channel; document a runbook to inspect recent deploys and rollback if needed.

## Key takeaways

- Combine metrics, logs, deploy history, and user symptoms.
- Monitor leading indicators such as latency, memory, queue delay, and datastore capacity.
- Event notifications and threshold-based alerts serve different roles.
- Every alert should have a clear owner and response.

## Further reading

- [Render: Service Metrics](https://render.com/docs/service-metrics)
- [Render: Notifications](https://render.com/docs/notifications)
- [Render: Metrics Streams](https://render.com/docs/metrics-streams)
- [Render: Metrics Reference](https://render.com/docs/metrics-streams-reference)

**Next:** [Scaling, Instance Types, and Cost Management](029-scaling-instance-types-and-cost-management.md).

