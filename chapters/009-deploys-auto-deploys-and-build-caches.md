# Chapter 009: Deploys, Auto-Deploys, and Build Caches

A deploy turns a source revision or image into a running version of a Render service. Understanding deploy triggers and history helps you answer three practical questions: what is live, what changed, and what should happen next?

## Learning goals

- understand Git-triggered auto-deploys;
- distinguish build, pre-deploy, start, and live status;
- select a specific commit or manual deployment safely;
- recognize when clearing a build cache may help;
- use deploy history to investigate failures.

## 1. Auto-deploys

When you connect a Git-backed service to a branch, Render can automatically create a deploy when you push changes to that branch. This is convenient for continuous deployment: merge to `main`, then Render builds and deploys the new commit.

Before relying on it, confirm:

- the correct repository and branch are linked;
- auto-deploy is enabled and its trigger policy matches your workflow;
- build and test checks happen before production deploy if required;
- the repository's secrets are configured in Render, not committed;
- changes to a monorepo service's dependencies are included in its build filters.

Some deployments use public repositories or prebuilt images and have different trigger behavior. Image-backed services do not necessarily redeploy just because an image tag moves; trigger a deployment using the documented method.

## 2. Deploy steps

A source-based service can run a sequence like:

1. Fetch the selected source revision.
2. Run the build command.
3. Run an optional pre-deploy command (for example, a database migration).
4. Start a new instance.
5. Check whether the service becomes healthy.
6. Shift traffic to the new version and shut down the old instance, as supported by the service type.

If a required command fails or times out, the deploy does not become successful. The previous successful version can remain available. Check Render's current deploy documentation for command order/time limits and how each service type handles deployment.

## 3. Deploy history

The Deploys page records what revisions were attempted and which one is live. The most recent attempt is not always the live version: a new deploy may still be building or may have failed. Use the live indicator, commit identifier, deployment status, and failure details together.

When reporting a problem, record the service, deploy ID, commit SHA, time, and first meaningful error. Avoid sharing secret values from logs.

## 4. Manual deploy choices

Manual deployment controls can include:

- deploying the latest commit on the linked branch;
- deploying a specific commit;
- restarting the current deploy;
- clearing the build cache and deploying.

Be careful with deploying an older commit while auto-deploy remains enabled: a later push may deploy the newest branch commit again. Render's dashboard/API/CLI can differ in whether choosing a specific commit changes auto-deploy settings; check the current behavior and verify the resulting setting.

## 5. What is a build cache?

A build cache reuses selected artifacts from prior builds to reduce time. A cache is an optimization, not a source of truth. A stale or incompatible cache can occasionally cause surprising build failures, especially after changing runtime, package manager, build command, or dependency setup.

Do not clear cache as the first response to every error. First identify the failing command and inspect whether dependencies or generated artifacts are wrong. If evidence suggests stale cache, use the clear-cache deploy option and compare logs.

## 6. Zero-downtime and process shutdown

For supported service types, Render can start a new instance before sending traffic away from the current instance. A health check helps prevent traffic shifting to a broken version. Your process should handle termination signals and finish in-flight requests safely. Services with attached persistent disks have different deploy behavior and may not support the same zero-downtime process.

## 7. Safe release workflow

1. Run tests and a production build in CI.
2. Deploy to staging or a preview environment.
3. Check logs, metrics, migrations, and core flows.
4. Merge or deploy a reviewed commit to production.
5. Confirm the expected SHA is live.
6. Monitor errors and have a rollback path.

## Exercises

### Exercise 1: What is live?

The newest deploy failed, but the dashboard shows an older deploy marked Live. Which version serves traffic?

**Answer:** The deploy marked Live is the version currently serving traffic. A failed newer attempt does not automatically mean it replaced the working version.

### Exercise 2: Should you clear cache?

The build log shows a missing required environment variable. Is clearing the build cache the likely fix?

**Answer:** No. Configure the missing variable and redeploy. Cache clearing does not create an environment variable.

### Exercise 3: Specific commit

Why verify auto-deploy settings after manually deploying an older commit?

**Answer:** A later push to the linked branch may deploy its newest commit and replace the older manual release. The exact auto-deploy behavior depends on the method used.

## Challenges

### Challenge A: Create a deploy incident note

Write a short incident record for a failed deploy.

**Sample answer:** “Service: orders-api, deploy `dep-…`, commit `abc123`, failed at build step `npm run build`; first error: unresolved import from `src/routes.ts`. Current live SHA: `def456`. No traffic impact observed. Next action: fix import, run CI, deploy again.”

### Challenge B: Design a release pipeline

Design a workflow that tests changes before production deployment.

**Sample answer:** Pull request runs lint/typecheck/tests/build and optionally preview deployment. Merge to the protected release branch triggers staging deployment and smoke tests. A reviewed approval or validated condition triggers production deployment. Keep rollback and migration plans ready.

## Key takeaways

- Auto-deploys are based on the service's configured source and trigger settings.
- A deploy has distinct build, optional pre-deploy, start, and readiness phases.
- The latest attempted deploy may not be the live deploy.
- Use build cache clearing when evidence points to stale cached artifacts.
- Verify the live commit and auto-deploy behavior when deploying a specific revision.

## Further reading

- [Render: Deploying](https://render.com/docs/deploys)
- [Render: Rollbacks](https://render.com/docs/rollbacks)
- [Render: Build Cache and Deploy Timeouts](https://render.com/articles/what-is-render-s-build-timeout)
- [Render: Deploy Hooks](https://render.com/docs/deploy-hooks)

**Next:** Chapter 010 covers environment variables, secret files, and configuration across environments.
