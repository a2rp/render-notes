# Chapter 020: Create and Connect Render Postgres

## Goals

Provision a managed PostgreSQL database, select a region, choose the right connection URL, and connect an app without exposing credentials.

## 1. Create a database

In Render, create a **Postgres** resource. Choose a clear name, region, PostgreSQL version, plan, storage, and access settings. Place the database in the same region as the services that use it so they can connect over Render's private network with lower latency.

Render currently supports multiple PostgreSQL major versions; the default and available versions can change. Confirm the selection in the current creation flow. Consider storage carefully because you can increase capacity later, but not necessarily decrease it.

## 2. Internal and external URLs

Each database has two connection routes:

- **Internal URL:** for a Render service in the same workspace/account and region. Prefer it for production app traffic.
- **External URL:** for a laptop, CI system, or tool outside Render. External connections use TLS and can be restricted by the database IP allow list.

Find both in the database's Connect menu. Treat the URL as a credential: it contains a username/password. Put it into the consuming service's `DATABASE_URL` environment variable; never commit it.

```text
DATABASE_URL=<copy the internal URL from Render securely>
```

## 3. Connect from application code

Many libraries accept a single connection string. Example with Node's `pg` package:

```js
import pg from "pg";

const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL
});

const result = await pool.query("SELECT now()");
console.log("Database connected:", result.rows.length === 1);
```

Do not print the URL. Use the internal URL on Render. Use the external URL from your development machine only when needed and with TLS.

## 4. Create and connect through CLI

Render CLI supports Postgres commands. An interactive `render pg create` wizard is available; explicit flags can specify details. CLI commands that return sensitive connection info require deliberate handling. Do not paste secrets into shared terminals, issue logs, or chat transcripts.

Blueprints can also create databases and connect services by reference:

```yaml
databases:
  - name: app-db
    plan: basic-256mb
    postgresMajorVersion: "16"

services:
  - type: web
    name: api
    runtime: node
    envVars:
      - key: DATABASE_URL
        fromDatabase:
          name: app-db
          property: connectionString
```

Check the current Blueprint reference for required database fields and valid plans.

## 5. Connection troubleshooting

- **Hostname cannot resolve:** an internal URL only works inside the correct Render network/region.
- **Authentication failed:** verify the right database and current password/URL; don't paste credentials into logs.
- **Connection refused:** check database status, allow list, region, and whether app initialization opens too many connections.
- **TLS error externally:** use the complete external connection URL and a modern PostgreSQL client with TLS support.
- **Too many connections:** reuse a bounded pool; consider integrated PgBouncer only if your workload benefits.

## Exercises (answers included)

1. Which URL should a same-region Render API use? **Answer:** the internal URL.
2. Which URL should a local database client use? **Answer:** the external URL with TLS and any required allow-list access.
3. Is `DATABASE_URL` safe to commit? **Answer:** no, it includes credentials.
4. Why put the database in the same region as its app? **Answer:** to use the private network and reduce latency.

## Challenge: connect an API securely

Deploy an API and a Render Postgres database. **Sample steps:** create both in the same region; copy the internal connection URL into the API's Render environment as `DATABASE_URL`; deploy; run a simple query; confirm logs contain only success/failure status and not the URL.

## Key takeaways

- Render Postgres is a managed relational database.
- Internal URLs are for same-network Render services; external URLs are for outside access.
- Keep database URLs secret and use a connection pool in the app.
- Region, TLS, and access rules are common causes of connection failures.

## Further reading

- [Render: Create and Connect to Postgres](https://render.com/docs/postgresql-creating-connecting)
- [Render: Postgres Connection Pooling](https://render.com/docs/postgresql-connection-pooling)
- [Render: Postgres Backups and Recovery](https://render.com/docs/postgresql-backups)

**Next:** [Migrations, Pooling, and Backups](021-postgres-migrations-pooling-and-backups.md).

