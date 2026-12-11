# Chapter 026: Preview Environments and Pull Request Previews

## Goals

Preview a proposed change before merging, understand the difference between a single-service preview and a multi-service preview environment, and avoid using production secrets or data.

## 1. Pull request previews

A service preview creates a deploy for a pull request and provides a unique URL. It is useful for checking a UI change, sharing a review link, or testing a branch. Render updates the preview when new commits are pushed and removes it when the pull request closes or merges.

Static sites and supported services can provide PR previews. Configure the behavior from the service settings and confirm the linked branch/provider.

## 2. Preview environments from Blueprints

A Blueprint can create a disposable copy of a production environment for each pull request. Render's docs state that this feature requires a Pro workspace or higher. It can include services, datastores, and environment groups, but preview datastore/disk copies do not include base production data. Workflows are currently not copied into preview environments.

Blueprint configuration example:

```yaml
previews:
  generation: automatic

services:
  - type: web
    name: api
    runtime: node
```

Manual generation can require a marker in the PR title; automatic mode can create previews for each qualifying PR. Read the current docs before relying on a particular marker or preview feature.

## 3. Protect data and secrets

Previews should use test credentials, test payment endpoints, and synthetic or anonymized data. A preview should never accidentally send real emails, charge real cards, or expose production customer records.

Blueprint values can support `previewValue` for some service/environment-variable configurations. Secret placeholders marked `sync: false` are not automatically copied to previews; use a deliberately managed environment group or enter safe preview values as documented.

Set smaller preview compute plans and an expiry period where supported to manage cost. Review what resources the preview creates and how teardown works.

## 4. Build filters and monorepos

When a Blueprint service uses `rootDir` or build filters, Render only creates a preview environment if a pull request changes paths relevant to at least one service. An incorrect filter can prevent expected preview creation. Check the PR files and filter configuration when a preview is missing.

## Exercises (answers included)

1. When is a single-service preview useful? **Answer:** to inspect one service's change in an isolated URL before merging.
2. Do preview copies of datastores contain production data? **Answer:** Render says copied preview data stores do not include the base resource's data.
3. Should a preview use a live payment secret? **Answer:** no; use test-mode credentials.
4. What can prevent a preview environment from being created in a monorepo? **Answer:** the changed files may not match any service's root directory or build filters.

## Challenge: preview a checkout change safely

A pull request updates checkout and order processing. **Sample plan:** enable a preview that includes frontend and API; provide test payment keys and safe email configuration; seed synthetic products/orders; set lower preview compute and expiration; test success/failure paths; verify merge/close cleans up resources.

## Key takeaways

- PR previews enable review before production deploy.
- Multi-service preview environments are configured with Blueprints and may require a paid workspace tier.
- Use safe credentials and synthetic data.
- Preview resources incur cost; use smaller plans and expiration.

## Further reading

- [Render: Preview Environments](https://render.com/docs/preview-environments)
- [Render: Git Provider Integration and Previews](https://render.com/docs/git-provider)
- [Render: Monorepo Support](https://render.com/docs/monorepo-support)

**Next:** [Logs, Events, and Deploy Debugging](027-logs-events-and-deploy-debugging.md).

