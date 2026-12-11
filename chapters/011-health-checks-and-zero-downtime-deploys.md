# Chapter 011: Health Checks and Zero-Downtime Deploys

## Goals

Learn what a health check proves, create a useful HTTP readiness endpoint, and understand how Render uses checks while replacing a running version.

## 1. Liveness and readiness

A process can exist without being ready to serve requests. A health endpoint gives the platform a quick signal about readiness. A useful endpoint should be fast, predictable, and avoid exposing internal details.

Render performs default TCP checks for web and private services. Web services can also configure an HTTP GET path. A healthy HTTP response is any 2xx or 3xx status; 4xx/5xx or a timeout is unhealthy. The documented response time limit is five seconds.

## 2. Build a small endpoint

Express example:

```js
app.get("/health", async (_req, res) => {
  try {
    await database.query("SELECT 1");
    res.status(200).json({ status: "ok" });
  } catch {
    res.status(503).json({ status: "unavailable" });
  }
});
```

Only check dependencies that are critical to serving normal requests. If a slow external analytics API is optional, making it part of the health check can cause needless restarts. Do not return stack traces, connection strings, or secrets.

Configure `/health` in the Web Service's Settings, or in a Blueprint:

```yaml
services:
  - type: web
    name: sample-api
    runtime: node
    healthCheckPath: /health
```

## 3. What happens during deploy

Render builds the new version while the current version continues serving. It starts new instances and probes them. When all new instances pass checks, traffic moves to them and the old instances are shut down. If readiness does not succeed within the documented deployment window, Render cancels the new deploy and keeps the old version serving.

This is why a health check protects availability: a server that starts but cannot reach its required database should not receive production traffic.

## 4. Running-service failures

For a live instance, repeated failures cause Render to stop routing traffic to that instance temporarily, then restart it if failures continue. Other healthy instances can continue serving. Check the exact current platform behavior in Render's documentation because operational thresholds can change.

For graceful shutdown, handle termination signals in your app, stop accepting new work, finish in-flight requests within a reasonable deadline, then close database pools. Clients should be prepared to reconnect; a deploy can end existing long-lived connections.

## 5. Common mistakes

- **Health route returns 200 unconditionally:** this may label a broken app ready. Check essential readiness.
- **Health route checks too much:** remote dependencies can make it slow or flaky. Keep it focused.
- **Route returns 404:** verify the path, app routing, and any authentication middleware.
- **Startup takes longer than expected:** inspect logs and reduce unnecessary startup work; do not falsely claim readiness.
- **Deploy fails although the app works locally:** confirm it binds to Render's assigned port and that the health path returns 2xx/3xx in production.

## Exercises (answers included)

1. Does a health endpoint returning 503 pass an HTTP health check? **Answer:** no; 2xx or 3xx is considered healthy.
2. Should a nonessential email provider be required for the API's health response? **Answer:** usually not; a temporary email-provider outage should not make the whole API unready.
3. Why is a health check useful during a deploy? **Answer:** it prevents traffic switching to a new instance until that instance is responding correctly.
4. What should the endpoint reveal to anonymous callers? **Answer:** minimal status information; never credentials, stack traces, or sensitive dependency details.

## Challenge: add readiness to a small API

Implement `GET /health` that checks a required database and returns 503 without leaking details on failure. **One possible answer:**

```js
app.get("/health", async (_req, res) => {
  try {
    await db.query("SELECT 1");
    return res.status(200).json({ status: "ready" });
  } catch (error) {
    console.error("Readiness check failed"); // do not log the secret URL
    return res.status(503).json({ status: "not_ready" });
  }
});
```

## Key takeaways

- Health checks verify actual readiness, not merely that a process was launched.
- Keep checks fast and limited to operation-critical dependencies.
- Render uses health checks to decide when new instances can receive traffic.
- Plan for graceful shutdown and client reconnection.

## Further reading

- [Render: Health Checks](https://render.com/docs/health-checks)
- [Render: Deploying on Render](https://render.com/docs/deploys)
- [Render: Uptime Best Practices](https://render.com/docs/uptime-best-practices)

**Next:** [Custom Domains, DNS, and TLS](012-custom-domains-dns-and-tls.md).

