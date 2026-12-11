# Chapter 036: Capstone — Deploy a Full-Stack Application

## Project brief

Deploy a small notes application with:
- a React/Vite static frontend,
- a Node/Express JSON API,
- Render Postgres,
- optional Key Value cache,
- health checks, secrets, and a safe deploy process.

Use a test account and non-sensitive sample data. This project is a learning exercise, not a production security review.

## 1. Suggested repository structure

```text
notes-app/
  frontend/
  backend/
  render.yaml
  README.md
```

The backend should expose:
- `GET /health`: readiness signal,
- `GET /api/notes`: list notes,
- `POST /api/notes`: validate and create one note.

The frontend calls the API using a public configuration value such as `VITE_API_BASE_URL`. Do not include database credentials in the frontend.

## 2. Build the backend locally first

Create a Node app with a production start command, a bounded Postgres pool, parameterized SQL, and input validation. Use migrations to create the `notes` table:

```sql
CREATE TABLE notes (
  id BIGSERIAL PRIMARY KEY,
  title TEXT NOT NULL CHECK (length(title) BETWEEN 1 AND 120),
  body TEXT NOT NULL DEFAULT '',
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

Use parameterized queries such as `INSERT INTO notes (title, body) VALUES ($1, $2)`; never concatenate user input into SQL.

## 3. Deploy the database and API

1. Create Render Postgres in the chosen region.
2. Create the API web service in that same region.
3. Set `DATABASE_URL` from the internal Postgres URL as a secret environment value or Blueprint reference.
4. Configure build/start commands and a health check path.
5. Run a migration through an appropriate pre-deploy command if supported by the plan, or follow your framework's tested migration workflow.
6. Confirm API logs, readiness, and database connection without printing credentials.

A simplified Blueprint sketch:

```yaml
services:
  - type: web
    name: notes-api
    runtime: node
    rootDir: backend
    buildCommand: npm ci
    startCommand: npm start
    healthCheckPath: /health
    envVars:
      - key: DATABASE_URL
        fromDatabase:
          name: notes-db
          property: connectionString

databases:
  - name: notes-db
    plan: basic-256mb
```

Check current schema fields and valid plans before using a Blueprint.

## 4. Deploy the frontend

Create a Render Static Site for `frontend`; build it with its lockfile and set the publish directory to the actual output (often `dist` for Vite). Set the public API base URL at build time. Configure CORS on the API for the expected frontend origin, and use HTTPS for both.

Add a SPA rewrite only if client-side routes need it. Test a direct refresh on a nested route.

## 5. Test end-to-end

- Load the frontend and create a note.
- Refresh and confirm the note remains (Postgres is source of truth).
- Try invalid/oversized input and confirm safe error responses.
- Check `/health` and database outage behavior.
- Inspect mobile layout, browser console, network requests, and server logs.
- Ensure no secret appears in JavaScript bundles, commits, or logs.

## 6. Exercises (answers included)

1. Where does `DATABASE_URL` belong? **Answer:** in API service environment settings, not in frontend code.
2. Where should notes be stored? **Answer:** Postgres, because notes are relational application data that must persist.
3. How should user text be inserted into SQL? **Answer:** with parameterized query values.
4. Why configure CORS? **Answer:** the browser needs the API to allow requests from the intended frontend origin.
5. Why test a deep link refresh? **Answer:** to verify static-site rewrite/routing behavior.

## Challenge: add a safe delete endpoint

Implement `DELETE /api/notes/:id`. **One possible outline:** validate that ID is a positive integer; use parameterized SQL; scope the deletion to an authorized owner if accounts exist; return 404 when absent; add an integration test; never accept an arbitrary SQL fragment from the URL.

## Acceptance checklist

- [ ] Frontend and API deploy independently.
- [ ] Database URL uses a same-region internal connection.
- [ ] Migrations are repeatable and compatible with deployment overlap.
- [ ] Health check is fast and meaningful.
- [ ] API validates input and uses parameterized SQL.
- [ ] Frontend contains no private secrets.
- [ ] Logs are useful and redact sensitive values.
- [ ] README documents local setup and Render configuration.
- [ ] Main user journey works over HTTPS.

## Key takeaways

- Keep browser assets separate from server-side credentials.
- Use Postgres as the source of truth and parameterized queries for user input.
- Put frontend and API in the correct Render service types and connect them over HTTPS.
- Validate the full user journey after deployment, not only the health endpoint.

## Further reading

- [Render: First Deploy](https://render.com/docs/your-first-deploy)
- [Render: Postgres Connection](https://render.com/docs/postgresql-creating-connecting)
- [Render: Static Sites](https://render.com/docs/static-sites)
- [Render: Health Checks](https://render.com/docs/health-checks)

**Next:** [Capstone: Operations, Monitoring, and Costs](037-capstone-operations-monitoring-and-costs.md).
