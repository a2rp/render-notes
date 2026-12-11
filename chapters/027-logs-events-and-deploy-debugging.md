# Chapter 027: Logs, Events, and Deploy Debugging

## Goals

Find the right Render logs, distinguish build errors from runtime errors, and debug a failed deployment using evidence.

## 1. Log types

Render provides separate views for:
- **Build/deploy logs:** dependency installation, compilation, pre-deploy, and startup output for a particular deploy.
- **Runtime logs:** application output from services, workers, and cron jobs.
- **HTTP request logs:** request details for web services when available for your workspace.
- **Events:** lifecycle changes such as deploys, restarts, and scaling.

Static sites do not emit application runtime logs in the same way as server processes; inspect deploy output and browser/network behavior.

## 2. Debug in order

When a deploy fails:
1. Open the failed deploy's logs and locate the first meaningful error, not only the final “command failed.”
2. Check build command, runtime version, dependencies, and repository paths.
3. Check pre-deploy output if migrations or setup tasks run.
4. Check the start command and whether the process binds to `0.0.0.0` and Render's `PORT`.
5. After startup, inspect runtime logs and health-check results.
6. Compare environment variables by key and presence without exposing values.

A successful build does not prove the application starts. A successful start message does not prove the HTTP route works.

## 3. Search and filter

Render's Logs page supports text search, time range/live tail, and filters such as level and instance. Request-log filters can include method, status code, host, and path, depending on access and service type. Retention depends on workspace plan; export or stream logs if you need longer retention.

Use structured logs in your app:

```json
{"level":"error","requestId":"req_123","route":"/orders","message":"database query failed"}
```

Avoid logging passwords, access tokens, full session cookies, or unnecessary personal data. Include a request ID so related events can be followed.

## 4. CLI and incident snapshot

Render CLI can retrieve logs, for example:

```sh
render logs --help
```

Use the CLI's current syntax and service selection options, then capture a time window and correlate it with the deploy event. During an incident, note the time, recent commit, affected routes, status codes, and whether all instances or only one are affected.

## Exercises (answers included)

1. Dependencies fail to install. Which logs should you inspect first? **Answer:** build/deploy logs.
2. Build passes but service exits immediately. What next? **Answer:** inspect startup/runtime logs, start command, required environment variables, and port binding.
3. Why filter by instance ID? **Answer:** to see whether errors affect one instance or the whole scaled service.
4. Is it safe to log the full `DATABASE_URL` for debugging? **Answer:** no; redact secrets.

## Challenge: diagnose a 502 after deploy

Create a short checklist. **Sample answer:** confirm deploy status; inspect startup logs; verify the app binds to `0.0.0.0` and `PORT`; verify health route and status; inspect recent errors; confirm DB connection using internal URL; compare failing instance IDs; rollback if the release is harmful while investigating.

## Key takeaways

- Build, deploy, runtime, request, and event logs answer different questions.
- Find the first causal error in the correct time window.
- Use request IDs and structured logs; redact secrets.
- Correlate logs with metrics and deploy history.

## Further reading

- [Render: Logs in the Dashboard](https://render.com/docs/logging)
- [Render: Troubleshooting Deploys](https://render.com/docs/troubleshooting-deploys)
- [Render: CLI Reference](https://render.com/docs/cli-reference)

**Next:** [Metrics, Alerts, and Service Monitoring](028-metrics-alerts-and-service-monitoring.md).

