# Chapter 015: Full-Stack Frameworks, SSR, and Static Rendering

## Goals

Choose a Render service type for a modern framework, distinguish server-side rendering from static export, and deploy a Next.js app safely.

## 1. Rendering modes

- **Static rendering:** HTML is generated during the build and served as files. It is fast and needs no Node server at request time.
- **Server-side rendering (SSR):** a server renders a page when requested. The app needs a running server.
- **API routes or middleware:** server-side functionality also requires a running process.
- **Hybrid rendering:** a framework may combine pre-rendered pages and server-rendered routes.

Pick a service type based on the features your app actually uses, not just its framework name.

## 2. Next.js on Render

Render's Next.js guide distinguishes a full Next.js app from a static export:

- For SSR/server functionality, create a Node web service; a common setup builds with `npm install && npm run build` and runs `npm start` (using the app's production start script).
- For a static export, enable static export in Next configuration, build, and publish the generated `out` directory as a static site.

Example full app `package.json` scripts:

```json
{
  "scripts": {
    "build": "next build",
    "start": "next start"
  }
}
```

Example static configuration fragment:

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: "export"
};

module.exports = nextConfig;
```

Framework features and supported deployment behavior can evolve. Confirm your Next.js version's requirements in the Render guide before choosing static export. Static output cannot run SSR, server-only API routes, or server middleware after deployment.

## 3. Environment configuration

Server-only secrets belong in the web service's environment settings. Variables intentionally exposed to browser code (such as a public API origin) must be treated as public. A prefix like `NEXT_PUBLIC_` is a convention for browser-exposed configuration, not a way to protect a secret.

Use a static site for a fully static export. Use a web service if any route needs a persistent Node process. A hybrid app may use both a web service and separately hosted static assets, but keep the architecture simple until there is a real need.

## 4. Common deployment errors

- **Build succeeds but app exits:** start script is missing or incorrect.
- **SSR route is blank on Static Site:** static hosting cannot execute server code.
- **Static export fails:** the app may use an unsupported dynamic feature or missing export configuration.
- **Wrong output path:** confirm the directory created by the build.
- **Works in development only:** use production build and production start commands.
- **Secret appears in page source:** it was bundled into client-side code; rotate it if real and move it to server-only settings.

## Exercises (answers included)

1. Which service type fits a Next.js route that performs SSR on each request? **Answer:** a Node web service.
2. Which service type fits an app configured for static export with an `out` folder? **Answer:** a static site with publish directory `out`.
3. Can static hosting run a Next API route? **Answer:** not as a server process; use a web service or separate API.
4. Does `NEXT_PUBLIC_PAYMENT_SECRET` become safe because it is an environment variable? **Answer:** no; a public-prefixed value bundled into client assets is visible.

## Challenge: choose deployment for a mixed app

A site has static marketing pages and an account page rendered on the server. What should you do? **Sample answer:** deploy the full app as a web service if the framework's server handles both; only split the static portion into a CDN-hosted site if the additional architecture is justified. Keep server secrets only on the web service.

## Key takeaways

- Framework does not decide hosting mode; required runtime features do.
- Static export produces files; SSR needs a running process.
- Production commands and output paths must match the chosen mode.
- Browser-visible configuration is public, even if initially supplied as an environment variable.

## Further reading

- [Render: Deploy a Next.js App](https://render.com/docs/deploy-nextjs-app)
- [Render: Static Sites](https://render.com/docs/static-sites)
- [Render: Web Services](https://render.com/docs/web-services)

**Next:** [Private Services and Private Networking](016-private-services-and-private-networking.md).

