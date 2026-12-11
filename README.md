# Render Notes

Beginner-friendly, chapter-based notes for learning Render: deploy web apps and static sites, connect databases and background services, manage configuration, and operate production deployments.

This repository is organized as a completed 38-chapter learning path. Each chapter includes beginner-friendly explanations, practical examples, exercises with answers, challenges, and further reading.

## Who this course is for

These notes are for developers who can build a basic application and want to understand how to deploy and operate it on Render. Familiarity with Git, a command line, environment variables, and one web framework is helpful. You can follow the early platform chapters before choosing Node.js, Python, Docker, or another runtime.

## How to use these notes

1. Read the chapters in order, starting with Render's platform concepts and a first deployment.
2. Choose the service type that matches the job: public web app, static site, internal service, worker, scheduled job, or workflow.
3. Build examples in a test repository and avoid committing secrets or production data.
4. Complete each exercise before checking its answer when chapter content is added.
5. Verify current plans, limits, service settings, and pricing in Render's official documentation because the platform changes over time.

## Course outline

### Foundations and deployments

- [001 — Introduction to Render and cloud hosting](chapters/001-introduction-to-render-and-cloud-hosting.md)
- [002 — Render platform services and architecture](chapters/002-render-platform-services-and-architecture.md)
- [003 — Accounts, workspaces, projects, and access](chapters/003-accounts-workspaces-projects-and-access.md)
- [004 — First deployment from GitHub](chapters/004-first-deployment-from-github.md)
- [005 — Web services: runtime, build, and start](chapters/005-web-services-runtime-build-and-start.md)
- [006 — Node.js web service deployment](chapters/006-nodejs-web-service-deployment.md)
- [007 — Python web service deployment](chapters/007-python-web-service-deployment.md)
- [008 — Docker services and container deployments](chapters/008-docker-services-and-container-deployments.md)
- [009 — Deploys, auto-deploys, and build caches](chapters/009-deploys-auto-deploys-and-build-caches.md)
- [010 — Environment variables and secret files](chapters/010-environment-variables-and-secret-files.md)
- [011 — Health checks and zero-downtime deploys](chapters/011-health-checks-and-zero-downtime-deploys.md)
- [012 — Custom domains, DNS, and TLS](chapters/012-custom-domains-dns-and-tls.md)

### Frontends, services, and data

- [013 — Static sites and global CDN](chapters/013-static-sites-and-global-cdn.md)
- [014 — SPA rewrites, redirects, and response headers](chapters/014-spa-rewrites-redirects-and-response-headers.md)
- [015 — Full-stack frameworks, SSR, and static rendering](chapters/015-full-stack-frameworks-ssr-and-static-rendering.md)
- [016 — Private services and private networking](chapters/016-private-services-and-private-networking.md)
- [017 — Background workers and job queues](chapters/017-background-workers-and-job-queues.md)
- [018 — Cron jobs and scheduled tasks](chapters/018-cron-jobs-and-scheduled-tasks.md)
- [019 — Render Workflows and distributed tasks](chapters/019-render-workflows-and-distributed-tasks.md)
- [020 — Render Postgres: create and connect](chapters/020-render-postgres-create-and-connect.md)
- [021 — Postgres migrations, pooling, and backups](chapters/021-postgres-migrations-pooling-and-backups.md)
- [022 — Render Key Value and Redis-compatible storage](chapters/022-render-key-value-redis-compatible-storage.md)
- [023 — Persistent disks, filesystem, and storage limits](chapters/023-persistent-disks-filesystem-and-storage-limits.md)

### Configuration and operations

- [024 — Blueprints and `render.yaml` infrastructure as code](chapters/024-blueprints-and-render-yaml-infrastructure-as-code.md)
- [025 — Monorepos, root directories, and build filters](chapters/025-monorepos-root-directories-and-build-filters.md)
- [026 — Preview environments and pull request previews](chapters/026-preview-environments-and-pull-request-previews.md)
- [027 — Logs, events, and deploy debugging](chapters/027-logs-events-and-deploy-debugging.md)
- [028 — Metrics, alerts, and service monitoring](chapters/028-metrics-alerts-and-service-monitoring.md)
- [029 — Scaling, instance types, and cost management](chapters/029-scaling-instance-types-and-cost-management.md)
- [030 — Deploy hooks, rollbacks, and maintenance mode](chapters/030-deploy-hooks-rollbacks-and-maintenance-mode.md)
- [031 — Shell, SSH, and one-off jobs](chapters/031-shell-ssh-and-one-off-jobs.md)
- [032 — Render API, CLI, webhooks, and integrations](chapters/032-render-api-cli-webhooks-and-integrations.md)
- [033 — Security, networking, and outbound IPs](chapters/033-security-networking-and-outbound-ips.md)
- [034 — Production readiness, reliability, and backups](chapters/034-production-readiness-reliability-and-backups.md)
- [035 — Troubleshooting common Render failures](chapters/035-troubleshooting-common-render-failures.md)

### Projects and review

- [036 — Capstone: deploy a full-stack application](chapters/036-capstone-deploy-a-full-stack-application.md)
- [037 — Capstone: operations, monitoring, and costs](chapters/037-capstone-operations-monitoring-and-costs.md)
- [038 — Glossary, practice plan, and next steps](chapters/038-glossary-practice-plan-and-next-steps.md)

## Official documentation

- [Render Docs](https://render.com/docs)
- [Service types](https://render.com/docs/service-types)
- [Web services](https://render.com/docs/web-services)
- [Environment variables and secrets](https://render.com/docs/configure-environment-variables)
- [Deploys](https://render.com/docs/deploys)
- [Blueprint YAML reference](https://render.com/docs/blueprint-spec)

Render features, plan availability, resource limits, and pricing can change. Confirm current details in the official documentation before making production or cost decisions.
