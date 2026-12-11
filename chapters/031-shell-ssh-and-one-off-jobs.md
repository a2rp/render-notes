# Chapter 031: Shell, SSH, and One-Off Jobs

## Goals

Choose between shell access and a one-off job, connect to supported Render services safely, and understand what each tool can access.

## 1. Dashboard shell and SSH

Shell access helps inspect a running instance: check processes, confirm files, run a short diagnostic, or inspect environment configuration without printing secrets. SSH can connect from your terminal after adding a public SSH key to your Render account. Protect the private key; only upload the public key.

Support depends on service type and plan. Current docs list Dashboard shell/SSH for paid web services, private services, and background workers; free web services and static sites/datastores are not supported. Cron job shell access creates a temporary instance; it does not attach to the actual scheduled run.

Shell sessions share the instance's memory. Avoid running heavy commands that could starve the app.

## 2. One-off jobs

A one-off job runs a command using an existing service's latest successful build and configuration, then stops. Use it for a bounded task such as a data import, report, or migration investigation. It cannot access the base service's persistent disk, because the job runs on separate compute.

The command should be intentional and safe. Preview destructive operations with a dry run and require explicit confirmation. One-off compute is billed while it runs; monitor completion and logs.

## 3. CLI basics

Install the Render CLI from its official instructions. Interactive commands help explore services; non-interactive options are better for scripts. Never put API keys in source or terminal history. Render documents API-key authentication for automated CLI use through `RENDER_API_KEY`, which should be stored as a CI secret.

Commands change over time; use:

```sh
render --help
render ssh --help
```

and the current CLI reference rather than copying an old command.

## 4. Safe operational habits

- Start with read-only inspection.
- Select the correct service and instance before executing commands.
- Avoid editing files on an ephemeral instance as a permanent fix.
- Avoid printing environment variables wholesale.
- Keep a record of commands used during production incidents.
- Prefer migrations and reviewed code changes over manual database edits.

## Exercises (answers included)

1. Need a long-running export script. Is SSH ideal? **Answer:** no; use a one-off job or dedicated worker, with bounded runtime and logs.
2. Can a one-off job access the service's persistent disk? **Answer:** no.
3. Is uploading your SSH private key to Render correct? **Answer:** no; add the public key and keep the private key private.
4. Why shouldn't you run a CPU-heavy diagnostic on a live instance? **Answer:** it shares the instance's resources and may affect users.

## Challenge: safely check a production service

You suspect a config issue. **Sample process:** inspect recent deploy/runtime logs first; use shell only if needed; verify key presence without echoing its value; run a harmless command; capture findings; implement fixes through code/config and redeploy rather than editing ephemeral files.

## Key takeaways

- Shell/SSH is for investigation; one-off jobs are for bounded commands.
- Service-type and plan support vary.
- One-off jobs cannot access persistent disks.
- Treat API keys and private SSH keys as credentials.

## Further reading

- [Render: SSH and Shell Access](https://render.com/docs/ssh)
- [Render: One-Off Jobs](https://render.com/docs/one-off-jobs)
- [Render: CLI](https://render.com/docs/cli)

**Next:** [Render API, CLI, Webhooks, and Integrations](032-render-api-cli-webhooks-and-integrations.md).

