# Chapter 025: Monorepos, Root Directories, and Build Filters

## Goals

Deploy multiple apps from one repository, set a service's root directory, and avoid rebuilding services when unrelated files change.

## 1. Monorepo structure

A monorepo stores several packages or apps in one Git repository:

```text
repo/
  frontend/
  backend/
  jobs/
  shared/
  package-lock.json
```

Render lets each service define its own root directory and build filters. Root directory changes where build/start commands and relative file paths operate. Files outside the root directory are unavailable to that service during build and runtime. This matters when packages import shared code outside the app folder.

## 2. Configure rootDir

Example Blueprint:

```yaml
services:
  - type: web
    name: backend
    runtime: node
    rootDir: backend
    buildCommand: npm ci
    startCommand: npm start
```

Commands, Dockerfile/context paths, pre-deploy command, and static publish path are interpreted relative to the service root directory. Update them when changing `rootDir`. If the app depends on a shared package outside the root, consider a repository-root build or restructure/package the dependency so the build can access it.

## 3. Build filters

A build filter chooses repository paths that trigger redeploys:

```yaml
buildFilter:
  paths:
    - backend/**
    - shared/**
    - package-lock.json
  ignoredPaths:
    - docs/**
```

Paths are relative to the repository root, even when `rootDir` is set. If at least one included path is specified, nonmatching paths are ignored unless the service's relevant logic says otherwise. Ignored paths take precedence when a path matches both included and ignored patterns. Confirm current supported glob syntax in Render's docs.

Filters prevent unnecessary builds, but incorrect filters can suppress a required deploy. Include shared libraries, lockfiles, build scripts, configuration, and any asset inputs that affect the service.

## 4. Test the filter design

For each service, make a small change under:
- that service's own source directory,
- a shared package,
- docs that should be ignored,
- another service's directory.

Check whether Render triggers the expected deploy. Do not assume a path is irrelevant just because it is outside the app folder: shared code or root-level lockfiles can change the output.

## Exercises (answers included)

1. What does `rootDir: backend` change? **Answer:** the service's working root for build/start and related paths; the service cannot access files outside it.
2. Where are build filter paths based? **Answer:** repository root, including when `rootDir` is set.
3. Should a shared package path be included if backend imports it? **Answer:** yes, so changes trigger the backend build.
4. What is risky about an overly narrow build filter? **Answer:** necessary code changes may not trigger a deployment.

## Challenge: frontend and API in one repository

The repo contains `apps/web`, `apps/api`, `packages/common`, and a root lockfile. **Sample plan:** assign root directories based on dependency/build needs; include `apps/web/**`, `packages/common/**`, and lockfile in frontend filter; include API/shared/lockfile paths in API filter; ignore docs only if they truly cannot affect builds. Test path changes before production.

## Key takeaways

- Root directories define what a service can see and where its commands run.
- Build filters use repository-relative paths and reduce unnecessary deployments.
- Shared dependencies and lockfiles are common missed inputs.
- Verify behavior with controlled commits.

## Further reading

- [Render: Monorepo Support](https://render.com/docs/monorepo-support)
- [Render: Blueprint Specification](https://render.com/docs/blueprint-spec)
- [Render: Preview Environments](https://render.com/docs/preview-environments)

**Next:** [Preview Environments and Pull Request Previews](026-preview-environments-and-pull-request-previews.md).

