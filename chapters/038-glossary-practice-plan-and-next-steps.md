# Chapter 038: Glossary, Practice Plan, and Next Steps

## Render glossary

- **Autodeploy:** automatically build/deploy changes pushed to a linked Git branch.
- **Blueprint:** YAML file describing Render resources and their configuration.
- **Build command:** command that installs dependencies and prepares a deploy artifact.
- **Build filter:** repository paths that determine which changes trigger a service deploy.
- **CDN:** distributed network that serves cached static content near visitors.
- **Cron Job:** service that runs a command on a schedule and exits.
- **Environment variable:** named text value supplied to a running process.
- **Environment group:** shared collection of variables and secret files for services.
- **Health check:** probe that determines whether a service instance is ready/responsive.
- **Internal URL:** private-network address for connecting services in the same workspace/region.
- **Key Value:** Render's Redis-compatible in-memory datastore service.
- **One-off job:** bounded command run using an existing service's build/configuration.
- **Persistent disk:** attached filesystem storage retained under a configured mount path.
- **Pre-deploy command:** command run after build but before a new deployment starts, for supported services/plans.
- **Private service:** service reachable by other services on the private network, not the public internet.
- **Root directory:** directory where a monorepo service's commands and paths are based.
- **Runtime:** platform language environment used to build/run an app.
- **Static site:** generated files hosted through Render's global CDN.
- **Webhook:** signed event notification sent from Render to an HTTPS endpoint.
- **Web service:** public HTTP app process reachable through an `onrender.com` hostname.
- **Worker:** continuously running process that consumes asynchronous work without accepting inbound requests.
- **Workflow:** Render's managed orchestration and execution system for distributed tasks.

## Choose the right service

| Need | Typical Render option |
|---|---|
| Public API or SSR app | Web service |
| Frontend files, docs, portfolio | Static site |
| Internal service that listens for requests | Private service |
| Continuously consume queue jobs | Background worker |
| Run a periodic command | Cron Job |
| Managed relational data | Postgres |
| Cache or Redis-compatible queue | Key Value |
| Preserve app files in an attached filesystem | Persistent disk, with its constraints |
| Distributed long-running tasks with managed orchestration | Workflows, if current features fit |

Always verify current product docs, supported plan, and price before choosing.

## Four-week practice plan

### Week 1: Deploy basics
- Complete chapters 001–009.
- Deploy a tiny web service from Git.
- Trigger a change and inspect the deploy logs.
- Practice reading build, startup, and runtime errors.

### Week 2: Configuration and frontend
- Complete chapters 010–015.
- Add environment settings without committing credentials.
- Deploy a static frontend and test a nested route.
- Add a health endpoint and, if applicable, a custom domain.

### Week 3: Data and architecture
- Complete chapters 016–026.
- Connect an API to Postgres using the internal URL.
- Add a worker or scheduled job only when the use case needs it.
- Validate a Blueprint and preview environment with test values.

### Week 4: Operations
- Complete chapters 027–038.
- Review metrics and costs.
- Rehearse a rollback decision and a database restore in a safe environment.
- Finish both capstones and publish your own runbook.

## Exercises: final self-check (answers included)

1. Where do runtime secrets belong? **Answer:** securely in service/environment settings or a supported secrets manager, not in Git or frontend assets.
2. Which URL should a same-region Render API use for Postgres? **Answer:** the internal URL.
3. What handles SSR? **Answer:** a running web service, not static file hosting.
4. What is the key disk trade-off? **Answer:** only mounted-path data persists; attached disks are single-instance and disable zero-downtime deploys.
5. What should a failed deploy investigation start with? **Answer:** the specific deploy logs, first causal error, and affected time window.
6. What is the safest way to learn a destructive operation? **Answer:** rehearse on disposable/test data, verify a backup, and document recovery first.

## Key takeaways

- Match each workload to the right Render service and storage type.
- Keep secrets out of source control and browser-delivered assets.
- Use health checks, logs, metrics, and deploy history together to operate services.
- Verify current Render documentation for changing limits, plans, and features.
- Practice deployments, rollbacks, and restores before relying on them in production.

## Final challenge: deploy and teach

Deploy an app with a frontend, API, and database; write a short README explaining architecture, build/start commands, environment keys (names only), deploy steps, health check, backup plan, and cost controls. Ask a friend to reproduce the deployment using your guide.

## Keep learning

Render evolves. For plan requirements, compute prices, runtime versions, CLI syntax, and service limits, use the current official docs as the source of truth. Revisit the relevant chapter whenever the platform changes.

- [Render Docs](https://render.com/docs)
- [Render Changelog](https://render.com/changelog)
- [Render Status](https://status.render.com/)

## Completion

You have finished the Render notes learning path when you can deploy a service, explain its configuration, inspect a failure, and recover without guessing. Keep experimenting in small projects and update these notes as you learn.
