# Chapter 030: Deploy Hooks, Rollbacks, and Maintenance Mode

## Goals

Trigger a deployment intentionally, roll back a harmful release, and temporarily block public traffic during maintenance.

## 1. Deploy hooks

A deploy hook is a secret URL that triggers a deploy with an HTTP GET or POST. It can help connect an external CMS, CI system, or image publication process to Render. Treat the URL like a password: store it in a secret manager, restrict who can use it, and regenerate it if exposed.

A hook is not a general-purpose authenticated API. Do not place it in browser code or a public repository.

## 2. Rollbacks

From the service's Deploys page, choose a recent successful deploy and request a rollback. Render can reuse a retained build artifact, making rollback faster than a fresh build. Rollbacks are limited by artifact retention and do not revert every setting or external system.

Important:
- A rollback does not restore a database to an earlier state.
- It does not reverse an irreversible migration or undo payments/emails.
- Disks retain their data; static-site headers, redirects, domains, and some current settings may remain as configured.
- Rollback behavior differs between Dashboard, CLI, API, and deploy hooks regarding automatic deploys. Check current docs to avoid a new commit immediately replacing the rollback.

Use backward-compatible migrations and test the rollback path before relying on it.

## 3. Maintenance mode

Render supports maintenance mode for paid web services. The service remains running and reachable over private network/SSH, but public requests receive 503. You can show a custom maintenance page hosted elsewhere. Do not point the custom page at the service being placed in maintenance mode.

Use maintenance mode for a planned outage, a data-integrity incident, or a risky fix-forward operation when serving requests would cause harm. Communicate the expected impact and turn it off after confirming recovery.

## 4. Incident sequence

1. Assess customer impact and stop harmful side effects.
2. Check recent deploy, logs, metrics, and health.
3. Decide whether rollback is safe given schema/data changes.
4. If rollback is unsafe and traffic risks data, enable maintenance mode if available.
5. Restore service or fix forward; verify key user journeys.
6. Re-enable auto deploys if appropriate and document the incident.

## Exercises (answers included)

1. Can you commit a deploy hook URL publicly? **Answer:** no; it is a secret trigger credential.
2. Does a code rollback undo a database migration automatically? **Answer:** no.
3. What status does maintenance mode return to public callers? **Answer:** 503 Service Unavailable.
4. Why might you keep maintenance mode on during a destructive-schema incident? **Answer:** to stop requests from corrupting data while the team recovers or fixes forward.

## Challenge: respond to a bad release

A new version causes checkout errors and a database migration added a nullable column. **Sample answer:** inspect errors and affected requests; determine whether old code is compatible with the expanded schema; roll back the service if safe; monitor checkout and DB; preserve data; fix forward with a tested migration if rollback is unsafe; document and re-enable autodeploy intentionally.

## Key takeaways

- Deploy hooks are secret URLs and should be protected.
- Rollbacks restore a service deploy artifact, not all infrastructure or data.
- Maintenance mode blocks public traffic with a 503 while the service remains available internally.
- Schema compatibility determines whether rollback is safe.

## Further reading

- [Render: Deploy Hooks](https://render.com/docs/deploy-hooks)
- [Render: Rollbacks](https://render.com/docs/rollbacks)
- [Render: Maintenance Mode](https://render.com/docs/maintenance-mode)
- [Render: Deploying on Render](https://render.com/docs/deploys)

**Next:** [Shell, SSH, and One-Off Jobs](031-shell-ssh-and-one-off-jobs.md).

