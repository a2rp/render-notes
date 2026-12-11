# Chapter 019: Render Workflows and Distributed Tasks

## Goals

Understand tasks, flows, retries, and on-demand compute in Render Workflows, and decide when a workflow is a better fit than a queue-backed worker.

## 1. What Workflows solve

A distributed job system usually needs a producer, queue, worker fleet, retry rules, and run tracking. Render Workflows is an orchestration and execution system for longer-running distributed computation. You define task and flow functions with Render's SDK, register them in a workflow service, and trigger runs from an app, API, or CLI.

Render provisions an instance for a run and deprovisions it when work finishes. This is different from a continuously running background worker that polls a queue.

## 2. Task and flow

A **task** is a unit of work that executes in its own instance and can start additional task runs. A **flow** is an ordered sequence of steps on one instance. Flow step results can be reused when interrupted and replayed, according to Render's current workflow behavior.

Simplified conceptual TypeScript (SDK setup omitted):

```ts
async function resizeImage(input: { imageId: string }) {
  const image = await loadImage(input.imageId);
  return await saveThumbnail(image);
}

async function notifyOwner(input: { imageId: string }) {
  await sendNotification(input.imageId);
}
```

Use the actual Render SDK and registration syntax from the current tutorial; the functions above only illustrate how to separate units of work.

## 3. Retries and durable design

Automatic retries are useful for transient errors, but they can repeat side effects. Use idempotency keys, unique records, and safe external API operations. Validate and bound input size. Store large payloads in durable storage and pass identifiers rather than blobs.

Give each task a clear timeout, structured logs, and sensible error handling. Inspect run history in the Dashboard or supported CLI/API before retrying manually.

## 4. Workflows versus queues

Choose a traditional worker plus a queue (such as BullMQ/Celery with Key Value) when you need a continuously available consumer and queue-specific semantics. Choose Workflows when managed orchestration, per-run provisioning, retry, and run-level observability fit your process.

Render's current docs list evolving feature limits. For example, scheduling workflow runs may require a Cron Job that triggers them, and language, chaining, preview, and networking capabilities may vary. Verify the current docs before designing around a feature.

## 5. Operational considerations

- Triggering more runs than available compute allows may queue excess runs.
- Compute and retained run arguments/results can be billable; review current pricing and limits.
- Do not treat an internal workflow function as a public API.
- Protect trigger endpoints and credentials.
- Avoid passing personal or secret data in arguments unless retention and access controls are appropriate.

## Exercises (answers included)

1. Is a task the same as an always-running worker? **Answer:** no; tasks run for executions and are provisioned on demand.
2. Why make a task idempotent if Workflows retries it? **Answer:** retries can replay work after transient failures and should not duplicate side effects.
3. Which is a better fit for an app that continuously consumes jobs from a Redis-like queue? **Answer:** a queue-backed Background Worker, unless the workload better fits Workflows' managed model.
4. Where do you confirm current language and scheduling limitations? **Answer:** Render's current Workflows docs and limits/pricing pages.

## Challenge: split a document pipeline

A user uploads a document; it must be scanned, converted, indexed, and then notify the owner. **Sample design:** store the document in durable object storage; start a flow that validates metadata and coordinates steps; use distinct retry-safe tasks for scanning, conversion, indexing, and notification; pass object IDs, not file contents; make notification idempotent; monitor run state and failures.

## Key takeaways

- Workflows combine managed orchestration and on-demand execution.
- Tasks and flows have different execution models.
- Automatic retries require idempotent operations.
- Render Workflows evolves; verify current capabilities before relying on them.

## Further reading

- [Render: Introduction to Workflows](https://render.com/docs/workflows)
- [Render: Workflow tutorials and definitions](https://render.com/docs/workflows)
- [Render: Cron Jobs](https://render.com/docs/cronjobs)

**Next:** [Create and Connect Render Postgres](020-render-postgres-create-and-connect.md).

