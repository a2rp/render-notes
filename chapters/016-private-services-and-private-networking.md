# Chapter 016: Private Services and Private Networking

## Goals

Understand which Render service types can communicate privately, connect services in the same region, and protect internal endpoints with application-level authorization.

## 1. Private network basics

Services in the same Render workspace and region can communicate over Render's private network. Use the internal address shown in the service's **Connect** menu instead of sending internal calls over a public hostname. Internal hostnames are platform-managed; do not hard-code instance IPs because they can change.

A private service is not reachable from the public internet and has no public `onrender.com` URL. It can receive private traffic from eligible services. Choose it for an internal HTTP API or datastore-like process that must listen on a port.

## 2. Service capabilities

A web service can receive public traffic and communicate privately. A private service can receive private network traffic. A background worker and cron job can initiate private requests but cannot receive them. A static site is not on the private network. Free web services may send private requests but cannot receive them, according to current docs.

All communicating services need to be in the same workspace and region. Cross-region calls require a properly secured public route.

## 3. Connect through environment variables

Find the exact internal address and port in the destination service's Connect panel. Keep it configurable:

```js
const workerAddress = process.env.WORKER_ADDRESS;
const response = await fetch(`http://${workerAddress}/tasks`, {
  headers: { Authorization: `Bearer ${process.env.INTERNAL_API_TOKEN}` }
});
```

A Blueprint can reference another service rather than repeating its hostname:

```yaml
envVars:
  - key: WORKER_ADDRESS
    fromService:
      type: pserv
      name: task-worker
      property: hostport
```

Match the protocol, hostname, and port to the listener. Use the service's Connect page and current Blueprint spec as the source of truth.

## 4. Private is not the same as authenticated

Private networking reduces public exposure, but services on a shared private network may be able to contact each other. Add application-level authorization for sensitive operations. Use scoped credentials, validate callers, and avoid trusting every internal request by default.

For a database, use the internal connection URL from a same-region Render service. Restrict external access when appropriate, but first ensure backups, migrations, and legitimate operator access still work.

## Exercises (answers included)

1. Can a static site call another Render service using a private hostname from the visitor's browser? **Answer:** no; the browser is outside Render's private network.
2. Can a cron job receive incoming internal HTTP requests? **Answer:** no; it can initiate requests but does not receive them.
3. What is a private service useful for? **Answer:** a process that listens for internal traffic but should not be publicly reachable.
4. Why should an internal API still check authorization? **Answer:** private-network membership alone is not a complete identity or zero-trust policy.

## Challenge: connect an API to an internal service

An API calls an internal image processor. **Sample design:** deploy the processor as a private service in the same region/workspace; use its Dashboard-provided internal host and port via an environment variable or Blueprint reference; require a scoped service token; test access from the API and confirm the processor has no public route.

## Key takeaways

- Private networking works within the same workspace and region.
- Use Render's internal hostnames, not hard-coded instance IPs.
- Service types differ in whether they can receive private traffic.
- Add authorization even to internal service calls.

## Further reading

- [Render: Private Network](https://render.com/docs/private-network)
- [Render: Private Services](https://render.com/docs/private-services)
- [Render: Multi-Service Architecture](https://render.com/docs/multi-service-architecture)

**Next:** [Background Workers and Job Queues](017-background-workers-and-job-queues.md).

