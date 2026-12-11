# Chapter 005: Web Services — Runtime, Build, and Start

A Render web service runs an application that accepts HTTP requests. For the deployment to work, Render needs to know which source/runtime to use, how to prepare the app, and how to keep the server running. This chapter separates those responsibilities and shows how to troubleshoot each one.

## Learning goals

- distinguish runtime, build command, start command, and pre-deploy command;
- bind a web server to a reachable host and port;
- configure a root directory for a monorepo;
- add environment variables and a health-check endpoint;
- diagnose the build/start/port lifecycle.

## 1. Runtime

The runtime is the environment used to build and run the service. Render supports native runtimes for several languages and a Docker runtime for custom container environments. A native runtime is often simpler when your app uses a supported language and needs ordinary build/start commands. Docker gives more control over OS packages and process setup but adds responsibility for a correct Dockerfile and image.

Choose based on the application's actual requirements. A Python app does not require Docker merely because it uses Python; a native Python runtime may be enough. A custom system dependency or reproducible container setup can be a reason to use Docker.

## 2. Build command

The build command prepares a version of the application. It may install dependencies, compile source files, generate static assets, or run other deterministic preparation.

Examples (use only the one that matches the project):

```bash
# Node.js
npm ci && npm run build

# Python with requirements.txt
pip install -r requirements.txt

# Ruby
bundle install
```

The command runs from the configured root directory. If the repository uses a different package manager or a lockfile, configure the matching install command. A successful local build is a useful baseline.

## 3. Start command

The start command launches the long-running server process after build. It must not run a one-time build and exit. For Node, it is often a `package.json` script such as `npm start`; for a Python ASGI app it may launch Uvicorn. Use production server commands, not development-only watchers, when appropriate.

Example `package.json`:

```json
{
  "scripts": {
    "build": "tsc -p .",
    "start": "node dist/server.js"
  }
}
```

Then a service might use `npm ci && npm run build` as its build command and `npm start` as its start command. The paths must match the output produced by the build script.

## 4. Bind to the right host and port

A web service must listen on a network interface reachable by the platform. Bind to `0.0.0.0`, not only `127.0.0.1`/`localhost`. Use the port provided through the environment or the port configured for the service.

```js
const port = Number(process.env.PORT || 10000);
server.listen(port, "0.0.0.0", () => {
  console.log(`Server listening on ${port}`);
});
```

This example shows the pattern; the actual server framework may expose a different API. Do not print secrets or sensitive environment values in logs.

If the app ignores `PORT` and listens on a random local development port, Render may report that no port was detected. A private service also needs to bind to a port to receive private network traffic.

## 5. Root directory and monorepos

If the service's application is in a subfolder, configure the root directory. Build and start commands then run relative to that folder. Example:

```text
repo/
  frontend/
  services/
    catalog-api/
      package.json
      src/server.js
```

For the API service, set root directory to `services/catalog-api`; commands such as `npm ci` and `npm start` can then use that folder's files. In a monorepo, make sure shared packages are still available to the build and that change filters include every dependency needed by the service.

## 6. Environment variables

Set environment-specific configuration in the Render service instead of committing a `.env` file with secrets. Common examples include `DATABASE_URL`, `APP_SECRET`, and external API credentials. Local development can use a local env file that is excluded from Git.

Variables may be needed during build, at runtime, or both. Some frontend build tools embed selected values into browser assets; anything shipped to a browser must be treated as public. Never place private server keys in a public client variable.

After changing a variable, choose the appropriate save/deploy option. The service cannot read a new value until it is applied to a running or newly built deployment.

## 7. Health checks

A health check tells Render whether a service can accept traffic. For web services, configure a simple endpoint such as `/health` that responds with a successful status when the app is ready.

```js
app.get("/health", (_req, res) => {
  res.status(200).json({ status: "ok" });
});
```

Do not make the health endpoint perform expensive work or reveal secrets. If readiness depends on a required datastore, design the check deliberately so a temporary dependency issue is not confused with a permanently broken service.

## 8. Deployment lifecycle

Render builds a new revision and starts it. Health checks help determine readiness. If the new deploy fails, inspect its logs and events; the previous working deploy may continue serving traffic according to service behavior. Persistent disks can change zero-downtime deploy behavior, so read the current documentation for disk-backed services.

## Troubleshooting table

| Symptom | First checks |
|---|---|
| Build fails immediately | Root directory, language/runtime, command spelling |
| Dependency cannot be found | Lockfile/package manager and committed dependency manifest |
| Process exits after startup | Start command should launch a server and keep running |
| Port not detected | Bind to `0.0.0.0` and platform port |
| 500 errors after deploy | Environment variables, startup logs, database connectivity |
| Health check fails | Endpoint path/status, startup duration, endpoint dependencies |

## Exercises

### Exercise 1: Build or start?

Where should `npm run build` go, and where should `npm start` go?

**Answer:** The build command prepares the deployable app. The start command launches the long-running server process.

### Exercise 2: Localhost binding

Why can a server bound only to `127.0.0.1` be invisible to the platform?

**Answer:** It listens only on the local loopback interface. Bind to the platform-reachable interface, typically `0.0.0.0`, and the correct port.

### Exercise 3: Root path

Your Node app is at `apps/api/package.json` in a monorepo. What configuration should you inspect if Render says `package.json` is missing?

**Answer:** The service root directory and build commands. Point the root at the app directory or use commands that correctly address it.

## Challenges

### Challenge A: Prepare a server checklist

Document the runtime, build command, start command, root directory, port behavior, variables, and health endpoint for an app.

**Sample answer:** “Node runtime; root `apps/api`; build `npm ci && npm run build`; start `npm start`; server binds `0.0.0.0` using `process.env.PORT`; `DATABASE_URL` and `SESSION_SECRET` stored in service settings; `/health` returns 200 after initialization.”

### Challenge B: Explain a port failure

The process logs “server started at localhost:3000,” then deploy fails with no open port. Give two likely fixes.

**Answer:** Bind to `0.0.0.0`; read/use Render's `PORT` variable rather than hard-coding the local port. Also verify the app starts from the configured command.

## Key takeaways

- Runtime selects the environment; build prepares the app; start launches the web server.
- Commands execute relative to the configured root directory.
- A public web service must listen on the externally reachable interface and configured port.
- Use service environment variables for configuration and keep browser-shipped values public.
- Health checks should be fast, intentional, and safe.

## Further reading

- [Render: Web Services](https://render.com/docs/web-services)
- [Render: Deploys](https://render.com/docs/deploys)
- [Render: Health Checks](https://render.com/docs/health-checks)
- [Render: Environment Variables and Secrets](https://render.com/docs/configure-environment-variables)

**Next:** Chapter 006 deploys a Node.js web service with a small Express example.
