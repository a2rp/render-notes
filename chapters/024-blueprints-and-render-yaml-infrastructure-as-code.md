# Chapter 024: Blueprints and Render YAML Infrastructure as Code

## Goals

Describe services in `render.yaml`, reference environment variables safely, validate configuration, and understand Blueprint sync.

## 1. What is a Blueprint?

A Render Blueprint is a YAML file, usually `render.yaml` in the repository root, that describes related Render resources: web/private services, workers, cron jobs, Postgres, Key Value, and environment groups. It makes infrastructure changes reviewable alongside application code.

Blueprint sync can create resources and apply configuration changes to existing resources with matching names. Read the proposed changes before applying them, especially when a change could replace or remove production resources.

## 2. A small example

```yaml
services:
  - type: web
    name: notes-api
    runtime: node
    buildCommand: npm ci
    startCommand: npm start
    healthCheckPath: /health
    envVars:
      - key: NODE_ENV
        value: production
      - key: APP_SECRET
        generateValue: true
      - key: PAYMENT_API_KEY
        sync: false

databases:
  - name: notes-db
    plan: basic-256mb
    postgresMajorVersion: "16"
```

This is a teaching example. Valid plans, fields, versions, and service types depend on the current Blueprint schema. Validate before syncing. Use `sync: false` for a secret supplied through the Dashboard instead of committing it. Render also supports references such as `fromDatabase` and `fromService`.

## 3. Validation and sync

Render CLI can validate a file:

```sh
render blueprints validate render.yaml
```

Validation checks schema and some referenced configuration, but it cannot prove your application will boot or that credentials are correct. After validation, sync from the Dashboard/CLI as appropriate, inspect the plan, apply, then check deployment health.

An omitted property does not necessarily delete an existing environment variable. Read the Blueprint reference for how each field is reconciled. Keep resource names stable if you intend to update existing resources.

## 4. Secrets and environments

Never hard-code API keys or database passwords in YAML. Use generated values for random app secrets, secret placeholders for manually entered credentials, or service/database references. Environment groups can share values across services, but avoid duplicate keys in multiple groups.

For preview environments, use safe test values. Do not copy production credentials or production customer databases into previews without an explicit security and data-handling policy.

## 5. Common errors

- **YAML indentation invalid:** use spaces, not tabs; validate with CLI or IDE schema.
- **Service field unsupported:** check runtime and service-type-specific fields.
- **Secret placeholder not prompted on update:** some placeholder values are only requested on initial setup; enter new secrets in the Dashboard.
- **Blueprint points at wrong branch/path:** verify linked repo, branch, and Blueprint file path.
- **Unexpected resource plan:** inspect the sync changes before approval; names may match existing resources.

## Exercises (answers included)

1. Where does a Blueprint usually live? **Answer:** in the Git repository, commonly at root as `render.yaml`.
2. Is YAML schema validation the same as a successful deploy? **Answer:** no; it does not execute your app or verify runtime dependencies.
3. Should a real `PAYMENT_API_KEY` be committed to YAML? **Answer:** no.
4. What should you inspect before applying a sync? **Answer:** the exact planned resource/configuration changes and any destructive actions.

## Challenge: define an API and database

Write a minimal Blueprint with one Node web service and Postgres reference. **Sample fragment:**

```yaml
services:
  - type: web
    name: api
    runtime: node
    buildCommand: npm ci
    startCommand: npm start
    envVars:
      - key: DATABASE_URL
        fromDatabase:
          name: app-db
          property: connectionString

databases:
  - name: app-db
    plan: basic-256mb
```

Validate it and consult the current schema for required plan/version details before syncing.

## Key takeaways

- Blueprints make infrastructure configuration reviewable and repeatable.
- Validate, review the sync plan, then deploy and verify runtime health.
- Keep secrets out of version control.
- YAML fields and behaviors are service-specific; use the current schema.

## Further reading

- [Render: Blueprint Specification](https://render.com/docs/blueprint-spec)
- [Render: Infrastructure as Code](https://render.com/docs/infrastructure-as-code)
- [Render CLI: Blueprint validation](https://render.com/docs/cli-reference)

**Next:** [Monorepos, Root Directories, and Build Filters](025-monorepos-root-directories-and-build-filters.md).

