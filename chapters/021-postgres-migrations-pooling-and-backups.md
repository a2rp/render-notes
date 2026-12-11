# Chapter 021: Postgres Migrations, Pooling, and Backups

## Goals

Apply schema changes safely, understand connection pooling, and plan recovery using Render Postgres backup options.

## 1. Migrations describe schema changes

A migration is a versioned, repeatable description of a database change: create a table, add a column, or add an index. Keep migrations in source control with the app. Test them against a representative database before production.

Use the framework's migration tool rather than manually editing production tables. A typical rollout:
1. Make a backward-compatible schema change (for example, add a nullable column).
2. Deploy code that writes both old and new fields if necessary.
3. Backfill data in controlled batches.
4. Deploy code that reads the new shape.
5. Remove obsolete schema only after old app versions no longer need it.

Avoid a migration that drops or renames a column while the currently running version still uses it.

## 2. Run migrations during deploy

Render's pre-deploy command runs after build and before the new version starts. It is useful for migrations, and is available for paid web services, private services, and background workers. A failing pre-deploy command fails the deploy; the currently live version remains running. Pre-deploy runs separately and cannot access the service's persistent disk.

Example concept for a Node project:

```text
Build command: npm ci && npm run build
Pre-deploy command: npm run migrate
Start command: npm start
```

Make migrations safe if retried, log the migration name, and ensure only one deployment process runs incompatible schema changes concurrently. On plans without pre-deploy support, follow a carefully tested framework-specific alternative; don't blindly add migrations to every web instance's startup command.

## 3. Connection pooling

A database has a finite connection limit. Each application process or worker can create many connections. Use a bounded client pool and reuse it instead of opening a new database connection for every HTTP request.

Render offers integrated PgBouncer pooling for supported paid Postgres plans. It uses transaction-level pooling and a separate connection URL/port. This can help with many short-lived or bursty clients. Some features that require session state—such as temporary tables, session variables, advisory locks, or LISTEN/NOTIFY—need a direct connection. Pooling changes can restart the database, so schedule carefully and update clients to the pool URL.

## 4. Backups and recovery

Render's current docs describe point-in-time recovery (PITR) for paid databases, with the recovery window depending on workspace plan. PITR creates a new recovery database; validate it, then update clients to use it. Do not assume recovery overwrites the original.

Logical exports can be created from the Dashboard and downloaded. Render documents seven-day retention for exports. You can also use `pg_dump` for portable backups and store them in a separate durable location. A backup is useful only if you periodically test restoring it.

Before restoring, understand whether the target contains important data. Some restore commands can drop matching database objects.

## Exercises (answers included)

1. Why should a migration add a column before code requires it? **Answer:** old and new instances can overlap during deployment; a backward-compatible schema supports both versions.
2. Is it efficient to open a new database connection on every request? **Answer:** no, reuse a bounded pool.
3. Does PgBouncer transaction pooling preserve all session state? **Answer:** no; session-dependent features may require direct connections.
4. What does Render PITR create? **Answer:** a separate recovery instance that you validate before switching services.
5. Why test restoring a backup? **Answer:** it proves the backup is readable and the recovery procedure is known.

## Challenge: safe column rename

Your app uses `display_name`; you want `name`. **Sample plan:** add `name` as nullable; deploy code that writes both; backfill existing rows; deploy code that reads `name` with fallback; verify; remove `display_name` in a later deploy. Back up first and test the steps on staging.

## Key takeaways

- Migrations are versioned schema changes that need compatibility planning.
- Use pre-deploy for a single controlled migration step when your plan supports it.
- Bound application connections and understand PgBouncer's transaction mode.
- Backups and PITR are different; test your recovery path before an incident.

## Further reading

- [Render: Deploying on Render (pre-deploy)](https://render.com/docs/deploys)
- [Render: Postgres Connection Pooling](https://render.com/docs/postgresql-connection-pooling)
- [Render: Postgres Backups and Recovery](https://render.com/docs/postgresql-backups)

**Next:** [Render Key Value and Redis-Compatible Storage](022-render-key-value-redis-compatible-storage.md).

