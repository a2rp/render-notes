# Chapter 003: Accounts, Workspaces, Projects, and Access

Render organizes resources so people can find them and control who can change them. The account you use to sign in is not the same thing as a workspace, project, environment, or service. This chapter explains the hierarchy and a few safe access habits.

## Learning goals

- distinguish an account, organization/workspace, project, environment, and service;
- organize development, staging, and production resources;
- understand the purpose of member roles and protected environments;
- apply least-privilege access to secrets and production changes.

## 1. The resource hierarchy

- **Account:** your identity used to sign in.
- **Organization:** an optional top-level way for larger teams to manage members and workspaces.
- **Workspace:** owns Render resources and has plan/billing settings and members.
- **Project:** groups resources that belong to an application or product.
- **Environment:** a project-specific grouping such as `staging` or `production`.
- **Service/datastore:** an individual web service, static site, worker, database, or other resource.

Example:

```text
Organization: Acme
  Workspace: Acme production
    Project: Storefront
      Environment: Production
        Web API
        Static storefront
        Postgres
      Environment: Staging
        Web API (staging)
        Static storefront (preview)
        Postgres (test data)
```

The exact features available at each level can depend on the workspace plan and current Render product settings.

## 2. Workspaces and projects

Resources belong to a workspace. Projects help group the services and datastores for an app. Environments let a project contain separate sets of resources and configuration. This organization makes it easier to find a service, compare environments, and avoid confusing a staging database with production.

Use meaningful names. `shop-api-prod` is easier to identify than `service-3`. Be consistent across related resources, but do not place passwords or private customer information in names.

## 3. Separate staging and production

Staging should resemble production enough to test deployments, while using separate secrets and non-production data. Environment-specific variables help prevent staging services from accidentally connecting to production resources.

```text
staging API  -> staging database + staging API key
production API -> production database + production API key
```

Do not copy production customer data into staging without a reviewed, privacy-safe process. Test databases should use synthetic or appropriately anonymized data.

## 4. Member roles and least privilege

Render's workspace roles and their availability can change by plan. Current documentation describes roles such as Admin and Developer, with reduced-access roles available on higher-tier offerings. Check the current role table rather than assuming a role name grants the same permission forever.

General practice:

- give workspace administration and billing access only to people who need it;
- use a developer-level role for routine service work where suitable;
- restrict access to production secrets and destructive settings;
- remove access promptly when a person leaves a project or team;
- use protected environments when your plan and workflow support them.

## 5. Protect production changes

A protected production environment can reduce the chance of accidental destructive changes by limiting who can modify it. Even without a protected environment feature, you can use a review process:

1. Deploy to staging.
2. Verify logs, health, and core user journeys.
3. Review the production diff/configuration.
4. Deploy during a suitable window.
5. Watch health and error signals.
6. Roll back if the change is unhealthy.

Use separate service configuration and database resources for staging and production. A single variable typo can route a staging app to a production database.

## 6. Dashboard navigation

The Render Dashboard provides views for workspaces, projects, services, deploys, logs, settings, billing, and other resources. Use the resource breadcrumbs and workspace switcher to confirm which resource you are editing before changing settings. The Render CLI and API can also manage resources, but they require appropriate credentials and permissions.

Before an important edit, read the page title and environment name twice. This small habit helps prevent modifying the wrong service.

## Exercises

### Exercise 1: Find the workspace boundary

Where do services and datastores belong?

**Answer:** They belong to a workspace; they can also be organized into projects and environments within that workspace.

### Exercise 2: Separate credentials

Should staging and production use the same database password?

**Answer:** No. Use separate resources and credentials so a test deployment cannot accidentally alter production data.

### Exercise 3: Least privilege

A teammate only needs to inspect logs and deploy a service. Should you grant them workspace admin by default?

**Answer:** No. Choose the least-privileged role that supports the required actions. Check current Render role permissions for the workspace plan.

## Challenges

### Challenge A: Design a workspace layout

Plan where an API, static frontend, database, and worker should live for staging and production.

**Sample answer:** One `Store` project with `Staging` and `Production` environments. Each environment contains a frontend, API, database, and worker with environment-specific settings. Production gets restricted access and production secrets; staging uses synthetic data and separate credentials.

### Challenge B: Access review

Make a checklist for reviewing workspace membership every quarter.

**Sample answer:** Confirm each member still needs access; verify role is minimal; remove former collaborators; rotate credentials if access was over-broad; check protected environment settings; confirm billing/admin owners are current; record the review date.

## Key takeaways

- Account, workspace, project, environment, and service represent different scopes.
- Projects group related resources; environments separate configurations and resources such as staging and production.
- Use separate secrets and data per environment.
- Grant the least access needed and verify current role behavior in Render's docs.
- Double-check the workspace and environment before changing production settings.

## Further reading

- [Render: Workspaces, Members, and Roles](https://render.com/docs/team-members)
- [Render: Projects and Environments](https://render.com/docs/projects)
- [Render: Dashboard](https://render.com/docs/render-dashboard)

**Next:** Chapter 004 walks through connecting a Git provider and deploying your first small application.
