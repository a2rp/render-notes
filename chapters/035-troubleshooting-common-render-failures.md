# Chapter 035: Troubleshooting Common Render Failures

## Goals

Use a repeatable method to diagnose failed builds, startup crashes, health-check failures, database issues, and static-site 404s.

## 1. Start with evidence

Record the service, deploy ID/commit, time, error message, affected route, and whether production is currently serving. Open the specific deploy's logs and locate the earliest causal error. Compare with the last successful deploy. Avoid changing multiple settings at once; one controlled change makes cause and effect clear.

## 2. Build failure

Check:
- build command matches the project,
- correct root directory and publish path,
- lockfile and runtime version,
- dependency names and case-sensitive paths,
- required build-time variables,
- network access to package registries.

Reproduce with the same commands locally using a clean install and production build.

## 3. Startup failure or 502

Check the start command, required environment values, and runtime logs. A web server must bind to `0.0.0.0` and Render's `PORT` (default commonly 10000, but use the assigned variable). Confirm the process stays alive and does not launch a development server in production.

If the app starts but responds 502, inspect health checks, port binding, request timeout, and downstream dependencies. Don't log full connection strings to diagnose a database failure.

## 4. Health-check failure

Test the configured path and status from the deployed app. A custom HTTP health endpoint must respond within the documented timeout with 2xx or 3xx. Check for auth middleware, redirects to login, slow database calls, wrong route prefix, and TLS/host assumptions.

If a new deploy fails health checks, Render keeps the current successful version. Fix readiness before retrying.

## 5. Database/cache connection problem

Verify:
- correct internal versus external URL,
- same workspace/account and region for private connections,
- allowlist and TLS mode,
- credentials are current,
- app connection pool is bounded,
- Postgres/Key Value resource is available.

Connection errors may result from network changes or a full connection/memory limit. Add retries for transient failures, but do not retry authentication errors endlessly.

## 6. Static site problems

- 404 at root: check that publish directory contains `index.html`.
- 404 on deep SPA route: configure and test a rewrite to the SPA entry point.
- Missing CSS/JS: check asset base paths, case, and build output.
- Old files: confirm successful latest deploy and inspect CDN/browser cache.
- API calls fail: check API URL, browser CORS, and HTTPS compatibility.

## 7. Decide whether to roll back

If users are harmed, first stop the impact. Roll back only if the old application remains compatible with the current schema and external side effects. If not, maintenance mode or a fix-forward may be safer. A code rollback does not restore data.

## Exercises (answers included)

1. The build passes, but no URL responds. Which setting do you inspect? **Answer:** start command, runtime logs, port and host binding, then health checks.
2. A private database URL fails from a laptop. What is likely wrong? **Answer:** internal URLs resolve only within the correct Render private network; use the external URL with TLS and proper access.
3. SPA refresh gives a 404 while in-app navigation works. What should you investigate? **Answer:** a static-site rewrite to the SPA entry HTML.
4. When might rollback be unsafe? **Answer:** when a destructive migration or incompatible data/schema change has occurred.
5. What should you redact from logs? **Answer:** credentials, tokens, private keys, personal data, and sensitive payloads.

## Challenge: triage “works locally, fails on Render”

**Sample flow:** compare runtime versions; inspect first build error; verify root directory and commands; verify env keys are present without displaying values; confirm the process binds to `PORT`; test health route; inspect network/database URL type; compare latest commit with known good; rollback if safe and customer impact is ongoing.

## Key takeaways

- Start with deploy/runtime logs and a precise time window.
- Verify commands, paths, environment, port, health endpoint, and networking.
- Distinguish code rollback from data recovery.
- Change one cause at a time and record what resolved the failure.

## Further reading

- [Render: Troubleshooting Deploys](https://render.com/docs/troubleshooting-deploys)
- [Render: Health Checks](https://render.com/docs/health-checks)
- [Render: Logs](https://render.com/docs/logging)
- [Render: Rollbacks](https://render.com/docs/rollbacks)

**Next:** [Capstone: Deploy a Full-Stack Application](036-capstone-deploy-a-full-stack-application.md).

