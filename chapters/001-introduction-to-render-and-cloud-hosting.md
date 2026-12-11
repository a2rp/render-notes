# Chapter 001: Introduction to Render and Cloud Hosting

Render is a cloud platform for running web applications and related services. You connect application code or a container image, choose what kind of service it is, configure how it is built and started, and Render provisions an environment and deploys it. A successful web service or static site receives a public `onrender.com` address; you can configure a custom domain later.

This chapter explains the basic idea before we deploy anything. The goal is to understand what Render does, what you still own, and how to choose a sensible first step.

## Learning goals

By the end of this chapter, you can:

- explain hosting and deployment in everyday terms;
- describe the basic path from a Git commit to a live app;
- distinguish an app, a service, an instance, and a deployment;
- recognize the main Render service types;
- identify what Render manages and what remains your responsibility.

## 1. What does “hosting” mean?

An application is a collection of code and assets. A visitor can use it only when a computer reachable over the internet runs that code or serves those assets. **Hosting** means providing the compute, network access, and supporting systems that make the application available.

You can host an app on your own computer, but your computer would need to stay online, accept internet traffic, be secured, and recover from failures. A cloud platform provides managed infrastructure so you can focus more on the application and its configuration.

Cloud hosting does not make the application automatically correct or secure. You still choose what code runs, protect credentials, check access controls, design the database, and monitor the service.

## 2. What is a deployment?

A **deployment** is a version of your application made available in an environment. A typical Render deployment from Git looks like this:

1. You push a commit to the branch connected to a Render service.
2. Render obtains the source code (or the configured image).
3. Render runs the configured build steps.
4. Render starts the new version using the configured start command.
5. Health checks and deployment status help determine whether it is ready.
6. The service becomes available at its URL, if the deployment succeeds.

You can review a service's deployment history and logs in Render. For many Git-connected services, a new push can trigger an automatic deployment. Exact behavior depends on service settings and service type.

### Example: change a landing page

Suppose your app displays `Welcome`. You change the heading to `Welcome to my portfolio`, commit the change, and push it to the linked branch. Render builds that revision and deploys it. After the deployment succeeds, visitors receive the new heading. If the build fails, the new revision does not become the healthy live version; inspect the build output to find the cause.

## 3. Core vocabulary

| Term | Meaning |
|---|---|
| **Application** | The software you are building, such as an API, portfolio, or store. |
| **Service** | A Render-managed resource that builds, runs, or serves one part of your application. |
| **Instance** | A running copy of a service's code with allocated compute resources. |
| **Build** | The preparation step that installs dependencies, compiles code, or creates deployable assets. |
| **Start command** | The command that launches a long-running service after its build. |
| **Deploy** | The process of making a particular source revision or image active for a service. |
| **Datastore** | A managed data service, such as Render Postgres or Render Key Value. |
| **Environment variable** | A named runtime or build-time configuration value, often used for URLs and secrets. |
| **Workspace** | An account/team boundary for Render resources, members, and billing. |
| **Blueprint** | A YAML definition for describing a group of Render resources as configuration. |

These concepts are related but not interchangeable. For example, one application can have a public web service, a background worker, and a database, each represented by its own Render resource.

## 4. Choose a service type based on the job

Render provides several service types. Choose based on what the code needs to do:

- **Web service:** runs a dynamic app or API that accepts public HTTP requests.
- **Static site:** serves prebuilt HTML, CSS, JavaScript, images, and similar files through a CDN.
- **Private service:** runs a server that accepts traffic from other services in the Render private network, not directly from the public internet.
- **Background worker:** runs continuously to process work, commonly by reading from a queue. It does not receive incoming web traffic.
- **Cron job:** starts on a schedule, performs a finite task, and exits.
- **Workflow:** coordinates collections of tasks, useful for distributed or on-demand work.
- **Render Postgres / Key Value:** managed data stores that other services can connect to.

### Quick decision examples

| What your code does | Likely starting point |
|---|---|
| Serves an Express or FastAPI API | Web service |
| Produces only static portfolio files | Static site |
| Receives private API requests from your own app | Private service |
| Processes image-resize jobs from a queue | Background worker |
| Sends a daily report and then exits | Cron job |
| Stores relational app data | Render Postgres |
| Stores temporary queue/cache data | Render Key Value, if its behavior fits the need |

These are starting recommendations, not universal rules. A static frontend can call a web service API, and a full application may use several services together.

## 5. Render-managed infrastructure and your application

Render handles platform tasks such as obtaining the configured source, building or starting a service, assigning service networking, and exposing deployment status. The exact feature set depends on service type and plan.

Your application still needs to:

- listen on the correct host and port for a web service;
- use persistent storage for data that must survive deploys and restarts;
- read configuration from environment variables rather than hard-coded credentials;
- handle invalid input, errors, and authentication safely;
- use appropriate health checks and graceful shutdown behavior;
- be tested, monitored, and backed up according to your needs.

For example, a web app that writes uploads to its local filesystem may lose those files during a new deploy unless it uses a persistent disk or external object storage. A successful deployment does not mean every data and reliability choice is production-ready.

## 6. A small example architecture

Imagine a recipe application:

```text
Visitor's browser
        |
        v
Static frontend or web service  --->  Web API
                                          |
                                          v
                                    Render Postgres
                                          |
                   Background worker <--- job queue/cache
```

The browser requests a page. The frontend calls the API. The API reads and writes recipes in Postgres. When a user uploads an image, the API might enqueue a job, and a background worker processes it. The database, API, frontend, and worker have different jobs and may be deployed as separate Render resources.

Do not build this full architecture for a tiny project unless you need it. Start with the simplest service type that fits, then split responsibilities when there is a concrete benefit.

## 7. First deployment checklist

Before creating a service, know:

1. Where the source code lives and which branch contains the app.
2. Whether it needs a server process or only static files.
3. How dependencies are installed and the app is built.
4. The command that starts a server, or the directory containing built assets.
5. Which configuration values are required.
6. Whether data must persist outside the deploy filesystem.
7. Which URL or endpoint can confirm the app is healthy.

Write these answers down. Many failed first deploys are caused by selecting the wrong service type, using the wrong build/start command, or missing a required environment variable.

## 8. Cost and plan awareness

Cloud services may incur charges based on compute, storage, network use, or other resources. Free availability, included usage, plan names, and limitations can change. Before creating production resources, check the current Render pricing and free-instance documentation. Pay special attention to what happens when an instance is idle, how long free data stores are retained, and whether a feature requires a paid workspace plan.

Practice in a test service and clean up resources you no longer need. Never treat a free plan as a durable backup or as a guarantee of production availability.

## Exercises

### Exercise 1: Explain a deploy

In your own words, what happens after you push a change to the branch connected to a Render web service?

**Answer:** Render gets the configured source revision, runs its build command, starts the new version, checks deployment status/health, and serves it if the deploy succeeds. Exact triggers and steps depend on service configuration.

### Exercise 2: Pick a service type

You have a folder containing only finished HTML, CSS, JavaScript, and images. Which service type should you investigate first?

**Answer:** A static site, because the app consists of static assets and does not require a server process for each visitor request.

### Exercise 3: Find the persistent data

Your Node API writes customer uploads to a local `uploads/` directory. What question should you ask before deploying?

**Answer:** Will those files survive rebuilds, deploys, and restarts? The default service filesystem may not be durable; decide whether to use a persistent disk or an external object-storage service.

### Exercise 4: Identify the missing responsibility

Render reports that your service is live. Does that prove your API validates user input and protects account data?

**Answer:** No. Render can run and expose the application, but application validation and authorization remain the developer's responsibility.

## Challenges

### Challenge A: Draw your architecture

Choose a project you know and draw its browser, frontend, API, database, and asynchronous jobs. Label each part as a possible Render service type.

**Sample answer:** For a blog, a static site serves the generated pages, a web service handles authenticated comments, and Postgres stores comment data. A worker might send email notifications. A small public blog with no dynamic features may need only the static site.

### Challenge B: Make a deployment plan

For a simple FastAPI app, write down the repository, branch, service type, install/build command, start command, required environment variables, and health-check URL.

**Sample answer:** “Repository: my Git repository; branch: `main`; service: Web Service; install/build: install `requirements.txt`; start: run Uvicorn bound to `0.0.0.0` using Render's provided port; variables: database URL and API secrets set in the service environment; health check: `/health` returns a 2xx response.” Exact commands depend on the app and Render's current runtime instructions.

## Key takeaways

- Render takes configured source or an image and builds/runs it as a service.
- A single application can use several services with different roles.
- Select service type based on whether code serves HTTP, static assets, private traffic, queued work, or scheduled work.
- Render manages platform infrastructure, while you remain responsible for application correctness, security, persistence, and operations.
- Confirm current limits and pricing before deploying resources.

## Further reading

- [Render: Your First Render Deploy](https://render.com/docs/your-first-deploy)
- [Render: Services and Service Types](https://render.com/docs/service-types)
- [Render: Dashboard](https://render.com/docs/render-dashboard)
- [Render: Free Instances](https://render.com/docs/free)

**Next:** Chapter 002 looks more closely at Render's platform building blocks and how services, instances, deploys, and datastores fit together.
