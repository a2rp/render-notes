# Chapter 017: Background Workers and Job Queues

## Goals

Move slow work out of web requests, understand queue and worker roles, and design jobs that are safe to retry.

## 1. Why use a worker?

A web request should usually return quickly. Sending an email, resizing a large image, generating a report, or calling a slow third-party API may take longer than a user should wait. A background worker performs this work separately.

Common architecture:

1. Web service validates a request.
2. It writes a job to a durable queue.
3. Worker reads the job and performs the task.
4. The app records success or failure so users can see status.

Render Background Workers run continuously but do not receive incoming network traffic. They commonly poll a queue backed by Render Key Value or another suitable system. A private service is different: it listens for internal network requests.

## 2. Use a queue library

Use a maintained queue framework rather than inventing locking, retries, and concurrency control. Examples include BullMQ for Node.js and Celery for Python. Queue data and worker settings must match across producers and consumers.

Conceptual Node.js enqueue example (library setup omitted):

```js
await queue.add("resize-image", {
  imageId: "img_123",
  requestedBy: "user_42"
});
```

Worker handler:

```js
worker.process("resize-image", async (job) => {
  const image = await loadImage(job.data.imageId);
  await createThumbnail(image);
});
```

Do not put passwords or huge binary files in job payloads. Store a safe identifier and retrieve protected data from the right storage.

## 3. Retry-safe jobs

A retry may run after a timeout where the first attempt actually completed. Make jobs **idempotent**: repeating them should not duplicate charges, emails, or records. Use unique job IDs, database constraints, and idempotency keys where appropriate.

Set retries with backoff, cap attempts, and send repeatedly failing jobs to a review/dead-letter process. Log job IDs and outcomes, but redact credentials and personal data.

## 4. Deploy a Render worker

Create a Background Worker using your repository or Docker image. Set build and start commands, environment values for queue connection, and appropriate compute. The worker should run continuously and exit safely on termination. It can connect to Render services over the private network, but cannot receive inbound traffic.

A simple architecture might be:
- `api`: public web service
- `jobs`: background worker
- `queue`: Render Key Value
- `db`: Render Postgres

Keep the API's response path short: enqueue, return a job ID, and expose a status endpoint if needed.

## 5. Common mistakes

- **Worker deployed as web service:** it may be exposed publicly or expected to listen for HTTP. Choose the worker service type.
- **Job disappears:** use durable queue configuration and understand persistence/eviction guarantees.
- **Duplicate side effects:** make handlers idempotent.
- **Worker cannot connect:** check internal connection URL, same region, queue credentials, and port/URL format.
- **Queue grows forever:** monitor throughput, failure rate, and backlog; scale consumers or reduce incoming work.

## Exercises (answers included)

1. Where should a five-minute report generation task run? **Answer:** in a background worker/queue rather than blocking a normal web request.
2. Can a background worker accept inbound HTTP traffic? **Answer:** no. Use a web or private service if it must receive traffic.
3. Why should jobs be idempotent? **Answer:** they may be retried after uncertain failures, and repetition should not duplicate side effects.
4. What belongs in a queue message? **Answer:** a small, safe payload such as an entity ID and operation parameters.

## Challenge: design a thumbnail pipeline

A user uploads an image. **Sample answer:** API validates upload and stores it in object storage; enqueue image ID; worker fetches it, creates thumbnails, stores outputs, and updates a database status. Use a stable job ID, retry transient failures with backoff, avoid logging signed URLs or secrets, and let the UI poll a status endpoint.

## Key takeaways

- Workers remove long-running work from user-facing request paths.
- A queue coordinates producers and consumers.
- Retries demand idempotent task design.
- Render Background Workers initiate work but do not accept inbound network traffic.

## Further reading

- [Render: Background Workers](https://render.com/docs/background-workers)
- [Render: Private Services](https://render.com/docs/private-services)
- [Render: Key Value](https://render.com/docs/key-value)

**Next:** [Cron Jobs and Scheduled Tasks](018-cron-jobs-and-scheduled-tasks.md).

