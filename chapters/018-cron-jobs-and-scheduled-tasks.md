# Chapter 018: Cron Jobs and Scheduled Tasks

## Goals

Schedule a recurring command, read cron expressions, use UTC correctly, and make scheduled tasks safe to repeat.

## 1. What is a cron job?

A cron job starts a command on a schedule, runs until the command exits, then stops. Use it for daily reports, data cleanup, synchronization, and periodic reminders. Use a Background Worker for continuously running queue consumers; use Workflows for distributed, long-running tasks when its features fit.

Render cron schedules use five fields:

```text
minute hour day-of-month month day-of-week
```

Examples from Render's current docs:

| Expression | Meaning |
|---|---|
| `*/10 * * * *` | Every ten minutes |
| `0 12 * * *` | Daily at noon UTC |
| `*/60 * * * MON-FRI` | Hourly, Monday through Friday (UTC) |

The schedule uses UTC. Convert the intended local time carefully, including daylight-saving changes.

## 2. Configure the job

Create **New → Cron Job**, connect a repository or Docker image, and set the build details, command, schedule, region, and environment variables. The command must exit when done. A job that never exits is not a scheduled batch task; choose a worker or workflow instead.

Example command:

```sh
python scripts/send_daily_summary.py
```

Keep secrets in the Render environment settings. A cron job's environment variable edits apply after its next successful deploy, so don't assume the next run immediately has an unsaved or undeployed value.

## 3. Design for repeat and failure

Scheduled runs may be delayed, manually triggered, or repeated after you investigate an incident. Make the operation idempotent. For a daily summary, store the date/key already processed and use a unique database constraint to avoid sending duplicates.

Render guarantees at most one active run per cron job. If a scheduled time arrives while the previous run is active, the next run waits. A manual trigger while another run is active cancels the active run. Current docs state that a run is stopped after 12 hours; longer or continuous work belongs in a workflow or worker.

Cron jobs cannot provision or access a persistent disk. Use a database or suitable object storage for durable output.

## 4. Observe and debug

The Runs page shows run history and logs. Record start time, duration, processed count, and outcome. Avoid logging sensitive rows or secret values. For failures, distinguish:
- command never started (build/configuration issue),
- command started but exited with error,
- command is slow or stuck,
- job ran but duplicated or skipped business work.

## Exercises (answers included)

1. When does `0 12 * * *` run in Render's cron timezone? **Answer:** noon UTC daily.
2. Should a scheduled cleanup command stay alive forever? **Answer:** no, it should exit when its work finishes.
3. What happens if the next schedule arrives while a run is active? **Answer:** Render delays the next run until the active run finishes.
4. Can a Render Cron Job use a persistent disk? **Answer:** no, according to the current Cron Jobs docs.

## Challenge: schedule a weekly cleanup

Create a weekly task that deletes only expired temporary records, and must not delete user data. **Sample solution:** schedule the command in UTC; query rows with an explicit expiration cutoff and a narrow temporary-record type; use a transaction/batch limit; make repeated runs safe; log count and duration; test with a dry-run mode before enabling deletion.

## Key takeaways

- Cron jobs run a command on a UTC schedule and then exit.
- Avoid overlapping work through idempotency and understand Render's single-run behavior.
- Store durable state outside ephemeral filesystems.
- Check the Runs page and logs when work fails or is late.

## Further reading

- [Render: Cron Jobs](https://render.com/docs/cronjobs)
- [Render: Workflows](https://render.com/docs/workflows)
- [Render: Background Workers](https://render.com/docs/background-workers)

**Next:** [Render Workflows and Distributed Tasks](019-render-workflows-and-distributed-tasks.md).

