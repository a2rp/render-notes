# Chapter 004: First Deployment from GitHub

This chapter walks through the first deployment flow. We will deploy a small app from a Git repository, read the build output, and verify the live URL. Render's dashboard labels can change, so use the official first-deploy guide if a screen looks different.

## Before you start

You need:

- a Render account and a workspace;
- a GitHub repository that contains the application;
- permission for Render to read that repository;
- a clear idea of whether the app is a server or static files;
- a build/start command (web service) or a publish directory (static site).

Never add passwords, private keys, or API tokens to the repository. Add them as environment variables or secret files in the service settings.

## 1. Check the repository locally

Before connecting the repo, verify the app works locally:

```bash
git status
npm install
npm run build
```

These are illustrative commands for a Node project. A Python or other runtime project will use its own install/build steps. Confirm that the lockfile is committed and generated build artifacts are either intentionally tracked or intentionally ignored.

For a Node HTTP server, ensure the application listens on the host and port expected by the platform. Do not assume your local development port is the production port.

## 2. Connect the Git provider

Render needs permission to access the source repository. In the Render account settings, connect GitHub (or another supported Git provider) and grant access to the specific repositories needed. Use the narrowest repository access that works. If the repository does not appear in the service creation flow, recheck provider authorization and workspace access.

Connecting Git lets Render obtain commits and, depending on service settings, automatically deploy later changes pushed to the linked branch.

## 3. Choose the service type

- Choose **Web Service** if a running server handles HTTP requests.
- Choose **Static Site** if the output is static files and no server process is needed to respond to visitors.

Do not choose a static site just because the source contains React or Vue; a framework may require a server, or it may be configured for static output. Decide from the app's actual rendering strategy.

## 4. Configure a web service

The form commonly asks for:

| Setting | Example / purpose |
|---|---|
| Name | A readable service name |
| Repository | The repo containing your app |
| Branch | Usually `main` or a deployment branch |
| Root directory | App subfolder for a monorepo; blank for repo root |
| Runtime | Native language runtime or Docker |
| Build command | Install dependencies and build assets |
| Start command | Launch the long-running server |
| Environment | Variables required by the application |
| Region/plan | Choose based on latency, capacity, and current budget |

Example values for a minimal Express app might be `npm install` for build and `npm start` for start, if `package.json` defines those scripts. Do not copy these values unless they match the repo. The server should bind to `0.0.0.0` and the port Render provides/configures.

## 5. Configure a static site

A static site generally needs:

- a connected repository and branch;
- a build command that creates deployable files;
- a publish directory containing the generated `index.html` and assets.

For example, a Vite app may use `npm ci && npm run build` and publish `dist`, but verify the actual output directory. A wrong publish directory can produce a successful-looking build with a blank or missing page.

## 6. Start the first deploy

Review the settings before selecting Deploy. Render clones/pulls the configured source, runs the build, and then either uploads the static output or starts the service. Watch the deploy log from top to bottom.

Typical successful web-service log flow:

```text
install/build steps complete
starting service
service bound to a port
deploy marked live
```

If it fails, identify the first meaningful error. A later “process exited” line may only be a consequence of a missing dependency or invalid command earlier in the log.

## 7. Verify the deployed app

When the dashboard marks the deploy live:

1. Open the service's generated URL.
2. Check the homepage and one important route/API endpoint.
3. Refresh a nested route directly.
4. Check the Deploys and Logs pages for errors.
5. Confirm any required environment variables were applied by a successful deploy.
6. Test from a clean browser session if login/session behavior matters.

A green deploy status only confirms the deploy process passed its checks; it does not prove every user flow works.

## 8. Common first-deploy failures

- **Build command not found:** use a command defined by the repo's scripts/package manager.
- **Dependency installation fails:** commit the right lockfile and match the package manager.
- **App starts then exits:** use a long-running server command for a web service, not a one-time build command.
- **No bound port detected:** listen on the provided port and `0.0.0.0`.
- **Blank static page:** verify the publish directory and asset base path.
- **Missing environment variable:** set it in the service environment and deploy again.
- **Repo unavailable:** check Git provider permissions and selected branch.
- **Works locally only:** compare runtime versions, environment configuration, filesystem assumptions, and logs.

## Exercises

### Exercise 1: Server or static?

A portfolio consists of built HTML, CSS, JavaScript, and images, with no API or server-side rendering. Which service type should you start with?

**Answer:** Static Site. It serves the generated files without a per-request application server.

### Exercise 2: Wrong output folder

The build succeeds but the deployed site says the page cannot be found. What should you inspect?

**Answer:** Check the static site's publish directory and confirm it contains the generated `index.html` and assets. Also check base paths/rewrites if the main page loads but routes fail.

### Exercise 3: Port error

Your app logs `listening on localhost:3000`, but Render cannot find an open port. What should you check?

**Answer:** Ensure it binds to `0.0.0.0` and uses the platform-provided/configured port rather than assuming a local-only port.

## Challenges

### Challenge A: Deployment worksheet

For one of your own projects, write repository, branch, service type, root directory, build command, start command/publish directory, required variables, and verification URL.

**Sample answer:** “`recipe-api`, branch `main`, Web Service, root `/`, Python runtime, build `pip install -r requirements.txt`, start `uvicorn main:app --host 0.0.0.0 --port $PORT`, `DATABASE_URL` set in service settings, verify `/health` and `/recipes`.” Adapt commands to your actual project.

### Challenge B: First failed deploy report

Write a bug report that includes the failing step and evidence.

**Sample answer:** “Build fails during dependency installation on deploy `abc123`. First error says package version cannot be resolved. Same commit builds locally. Repository uses `pnpm-lock.yaml`, while service build command runs `npm install`. Suspected mismatch: configured package manager does not match the committed lockfile.”

## Key takeaways

- A successful first deploy begins with a repository that already builds locally.
- Pick Web Service or Static Site based on how the app runs, not its framework name.
- Configure commands and output folders from the repository's real scripts.
- Web apps must bind to the platform's reachable host/port.
- Read deploy logs, then verify user journeys on the live URL.

## Further reading

- [Render: Your First Render Deploy](https://render.com/docs/your-first-deploy)
- [Render: Connect your Git Provider](https://render.com/docs/git-provider)
- [Render: Web Services](https://render.com/docs/web-services)
- [Render: Static Sites](https://render.com/docs/static-sites)

**Next:** Chapter 005 explains web-service runtime, build, and start settings in more detail.
