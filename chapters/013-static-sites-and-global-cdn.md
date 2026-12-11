# Chapter 013: Static Sites and the Global CDN

## Goals

Choose a static site when appropriate, configure its build and publish directory, and understand its CDN-based deployment model.

## 1. What is a static site?

A static site consists of files such as HTML, CSS, JavaScript, images, and fonts. A build tool may generate these files from source code. Render runs the build, publishes the output to a global CDN, and serves it to visitors. No always-running application process or listening port is needed.

Use a static site for a portfolio, documentation, marketing page, or frontend that calls a separate API. Choose a web service when the site needs a server process at request time, such as SSR, API routes, or a backend.

## 2. Build command and publish directory

For a typical Vite app:

- Build command: `npm ci && npm run build`
- Publish directory: `dist`

The publish directory is the folder created by the build. Common outputs vary: Create React App often uses `build`; static Next export uses `out`; Hugo uses `public`. Check your actual build output instead of guessing.

A Blueprint static site example:

```yaml
services:
  - type: web
    runtime: static
    name: frontend
    buildCommand: npm ci && npm run build
    staticPublishPath: dist
```

The static site Blueprint schema uses `type: web` with `runtime: static`; do not copy a stale example that uses an unsupported type.

## 3. CDN and deploy behavior

The CDN serves cached assets from locations closer to visitors. When a build succeeds, Render publishes the new output and invalidates relevant CDN cache so visitors can receive the latest version. Static sites get an `onrender.com` URL, support custom domains, and can use HTTPS, previews, redirects, rewrites, and response headers.

Static sites count toward workspace usage such as outbound bandwidth and pipeline minutes. Watch actual usage as traffic grows.

## 4. Frontend configuration caution

A static site has no private runtime server after build. Values embedded in browser JavaScript are visible to every visitor. Never place database passwords, private API keys, or signing secrets in frontend environment variables. Public configuration such as an API base URL is fine.

Build-time environment variables can be substituted into generated assets by some frameworks. Changing one may require a new build and deploy.

## 5. Common problems

- **404 after deploy:** publish directory may be wrong or build output may be empty.
- **Old content remains:** verify the newest deploy succeeded and check CDN/browser cache.
- **Build works locally but not on Render:** check Node version, lockfile, install command, and case-sensitive paths.
- **Frontend cannot call API:** configure correct API URL, CORS, and HTTPS; do not use internal-only service hostnames from the browser.
- **Server-side code expected:** a static site cannot execute it; deploy a web service or redesign as static output plus API.

## Exercises (answers included)

1. Does a static site need a long-running process listening on a port? **Answer:** no, Render serves the published files through its CDN.
2. A Vite build writes to `dist`. What publish directory should you configure? **Answer:** `dist`.
3. Can you put a private payment secret into browser JavaScript? **Answer:** no; users can inspect downloaded assets.
4. Which service type fits a page that runs SSR on every request? **Answer:** a web service.

## Challenge: deploy a static frontend

A React/Vite project has `npm run build` producing `dist/index.html`. Write the Render settings. **Sample answer:** create a Static Site, connect the repository and branch, set build command to `npm ci && npm run build`, set publish directory to `dist`, deploy, then test the public URL and any API calls.

## Key takeaways

- Static sites publish generated files; web services run application processes.
- The publish directory must match the build output exactly.
- Anything bundled into frontend assets is public.
- Monitor bandwidth and build usage as audience grows.

## Further reading

- [Render: Static Sites](https://render.com/docs/static-sites)
- [Render: First Deploy](https://render.com/docs/your-first-deploy)
- [Render: Deploy Next.js](https://render.com/docs/deploy-nextjs-app)

**Next:** [SPA Rewrites, Redirects, and Response Headers](014-spa-rewrites-redirects-and-response-headers.md).

