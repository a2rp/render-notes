# Chapter 002: Render Platform Services and Architecture

Render resources are building blocks. A well-designed deployment gives each resource a clear job: serve requests, host static files, process background tasks, or store data. Understanding these boundaries makes it easier to select a service type and diagnose network or persistence problems.

## Learning goals

- describe a service, instance, deploy, and datastore;
- compare the Render service types;
- understand public versus private network paths;
- sketch a small, sensible application architecture;
- recognize why local disk and service instances are not automatically durable storage.

## 1. Services and instances

A **service** is a managed Render resource with configuration such as source, branch, runtime, build command, start command, environment variables, and compute plan. Depending on type, it may serve HTTP, serve static files, process work, or run on a schedule.

An **instance** is a running copy of a service. Some service types can run multiple instances. More instances can increase capacity, but they also change cost and require the app to behave correctly when requests reach different copies. A process-local variable is not shared state between instances.

A **deploy** is a particular build/image revision applied to a service. A service's deploy history helps you identify what version is running and when a change took effect.

## 2. Match the service to its network role

| Type | Receives public internet requests? | Receives private service requests? | Typical role |
|---|---:|---:|---|
| Web service | Yes | Yes, where configured | API, dynamic website, full-stack app |
| Static site | Yes, through a CDN | Not a server endpoint | Built frontend, docs, portfolio |
| Private service | No | Yes | Internal API or search service |
| Background worker | No incoming requests | Not as a private listener | Queue consumer, report generation |
| Cron job | No | No incoming listener | Scheduled finite command |
| Workflow | No public service endpoint | Tasks can make outbound calls | Coordinated distributed tasks |

The important distinction between a private service and a worker is whether it listens for requests from other services. A private service listens on a port accessible through the private network. A worker runs work without accepting incoming traffic.

## 3. Public and private traffic

A public web service is reachable through its Render hostname and can have a custom domain. Services that need to communicate internally should use Render's private networking options rather than exposing every endpoint publicly.

```text
Browser --HTTPS/public--> Web service --private network--> Internal API
                                  |
                                  +--private connection--> Postgres
```

The network boundary is not a replacement for authentication. An internal API should still verify that requests are allowed, and a database should use credentials and least-privilege access.

## 4. Datastores are separate resources

Render Postgres and Render Key Value are managed data services that an application service connects to. The app should read connection settings from environment variables. Avoid hard-coding credentials in source code.

Choose storage based on access patterns:

- relational records and transactions: Postgres;
- Redis-compatible ephemeral values/queues: Key Value, after checking persistence and plan semantics for the use case;
- uploaded files that must persist: object storage or a supported persistent disk arrangement;
- temporary request data: memory may work if losing it is acceptable.

Do not treat an app's local filesystem as a database. Instances can be replaced during deploys or restarts. A persistent disk changes the storage behavior but also has service/plan constraints and scaling tradeoffs.

## 5. Example architecture: an online shop

```text
Static storefront (CDN)
         |
         +--> Public API web service
                    |
                    +--> Postgres (orders, products)
                    +--> Key Value (short-lived queue/cache, if appropriate)
                                  |
                                  +--> Background worker (email, receipts)
```

The storefront serves the interface. The API handles validated requests and uses the database. A worker processes slow work outside the request path. The API and worker can share configuration via environment groups, but secrets should be limited to services that need them.

For a small shop, you may not need all of these resources on day one. Begin with the fewest resources that satisfy the app's requirements.

## 6. Request path and deploy path are different

The **request path** is how a user's request reaches the app and its data. The **deploy path** is how a code change becomes a running version.

```text
Request path: Browser -> domain/CDN -> service -> datastore
Deploy path: Git commit -> build -> new instance -> health check -> live deploy
```

Keeping these paths separate makes troubleshooting easier. A DNS problem may prevent traffic reaching a healthy service. A build failure may block the new version while the old version remains live.

## 7. Design for replaceable instances

Assume a running instance can restart or be replaced. Good application patterns include:

- persist important state in a database or durable storage service;
- keep sessions in a signed cookie or shared session store rather than process memory when multiple instances are possible;
- make background jobs safe to retry where possible;
- do not rely on a particular process remaining alive;
- use graceful shutdown and health checks for long-running services.

An in-memory counter is fine for learning. It is not a reliable global visit count when the process restarts or the service scales to multiple instances.

## 8. Architecture decision exercise

For each task, identify a likely resource:

1. Serve a generated documentation site: static site.
2. Accept public JSON requests: web service.
3. Run a private search server queried by the API: private service.
4. Resize files from a queue: background worker.
5. Delete expired data at midnight: cron job or workflow, depending on complexity.
6. Store customers and orders transactionally: Postgres.

Then ask whether the service needs incoming traffic, durable disk, secrets, and a health endpoint.

## Exercises

### Exercise 1: Worker or private service?

A process polls a queue and sends email when a message arrives. Does it need to accept incoming HTTP traffic?

**Answer:** Usually no. A background worker is the likely fit. The queue/store must be reachable to it, and the worker should handle retries safely.

### Exercise 2: Why isn't memory shared?

You run two instances of an API. A login session is stored in a JavaScript object in each process. Why can users see inconsistent sessions?

**Answer:** Each instance has its own memory. A request may reach another instance or the process may restart. Use an appropriate shared session store or another stateless session design.

### Exercise 3: Public endpoint choice

An internal reporting API is used only by your web backend. Should it automatically have a public URL?

**Answer:** No. A private service may reduce public exposure, while the API still enforces authorization and network policy.

## Challenges

### Challenge A: Draw a deployment graph

Draw arrows from browser to frontend, frontend to API, API to database, and API to worker/queue. Mark public and private edges.

**Sample answer:** Browser → public static site; browser → public web API; API → private Postgres; API → queue; worker → queue and mail provider. Only the frontend and API need public HTTP access. Database credentials remain server-side.

### Challenge B: Identify a scaling bug

An app stores a shopping cart in a module-level array. What fails when the app scales to multiple instances?

**Answer:** The cart is isolated per process and disappears on restart. Requests routed to different instances may see different carts. Store carts in a shared persistent datastore or a deliberately designed client session.

## Key takeaways

- A Render service has a specific runtime or delivery role; an app can use multiple services.
- A private service listens for private traffic; a worker consumes work without an incoming listener.
- Datastores and durable files are separate concerns from service instances.
- Instances should be treated as replaceable, especially when scaling or deploying.
- Separate request-flow problems from build/deploy problems when debugging.

## Further reading

- [Render: Services and Service Types](https://render.com/docs/service-types)
- [Render: Private Services](https://render.com/docs/private-services)
- [Render: Background Workers](https://render.com/docs/background-workers)
- [Render: Deploys](https://render.com/docs/deploys)

**Next:** Chapter 003 covers accounts, workspaces, projects, member roles, and resource access.
