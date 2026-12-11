# Chapter 010: Environment Variables and Secret Files

## Goals

After this chapter, you can keep configuration out of source code, add it to a Render service, read it from Node.js or Python, and choose between an environment variable and a secret file.

## 1. Configuration belongs outside your code

An application often needs values that differ between your laptop, preview, staging, and production: a database URL, log level, or third-party API key. Hard-coding these values makes code difficult to reuse. Committing credentials can expose accounts and customer data.

An **environment variable** is a named text value supplied to a running process. Render's service Environment page lets you add, edit, import, and remove these values. A change can be saved only, applied to the existing build, or applied with a rebuild and deploy. A saved-only change is not visible to the process until a later deploy.

```text
PORT=10000
NODE_ENV=production
DATABASE_URL=<provided privately in the Render dashboard>
```

These are examples of names, not real credentials. Never put actual secrets in a lesson, source file, screenshot, commit, or public issue.

## 2. Read values in your application

Environment values are strings. Convert numbers and booleans deliberately, and validate required settings during startup so a configuration mistake is easy to diagnose.

### Node.js

```js
const port = Number(process.env.PORT || 10000);
const logLevel = process.env.LOG_LEVEL || "info";
const databaseUrl = process.env.DATABASE_URL;

if (!databaseUrl) {
  throw new Error("DATABASE_URL is required");
}
```

### Python

```python
import os

port = int(os.environ.get("PORT", "10000"))
debug = os.environ.get("DEBUG", "false").lower() == "true"
database_url = os.environ.get("DATABASE_URL")

if not database_url:
    raise RuntimeError("DATABASE_URL is required")
```

Do not print secret values in logs. Log whether a setting is present, or log a safe error that names the missing key.

## 3. Add settings in Render

1. Open the service in the Render Dashboard and select **Environment**.
2. Under **Environment Variables**, add a key and value, or import a local `.env` file.
3. Choose the save action that fits the change. Render documents options to save only, save and deploy, or rebuild and deploy.
4. Confirm the latest deployment is healthy, then test the feature that uses the setting.

For local development, a `.env` file can hold local-only values. Add `.env` to `.gitignore`; do not commit it. `.env.example` may safely document variable names with placeholder values:

```dotenv
DATABASE_URL=replace-with-a-local-database-url
LOG_LEVEL=debug
```

## 4. Secret files

Some integrations expect a file, such as a private key or certificate. Add it under **Secret Files** on the service's Environment page. Render makes uploaded files available at `/etc/secrets/<filename>` at runtime. For non-Docker services, the file is also available from the service root. Docker services have runtime-specific access details in Render's docs. The combined secret-file size for a service or environment group is limited to 1 MB.

```js
const fs = require("node:fs");
const privateKey = fs.readFileSync("/etc/secrets/service-key.pem", "utf8");
```

Store only the necessary secret. Restrict access to the service and workspace members who need it, rotate credentials if they may have leaked, and never echo secret contents to logs.

## 5. Environment groups and Blueprints

Environment groups let multiple services share common variables and secret files. Use them for truly shared configuration such as a common analytics key. Avoid defining the same key in multiple linked groups: Render says precedence between colliding linked groups is not guaranteed. A service-level variable takes precedence over a linked group value.

With a Blueprint, declare the key but keep the credential out of YAML. For example:

```yaml
envVars:
  - key: APP_SECRET
    generateValue: true
  - key: PAYMENT_API_KEY
    sync: false
```

`generateValue` asks Render to create a value. `sync: false` means provide the secret through the Dashboard rather than committing its value. Never paste a real key into `render.yaml`.

## 6. Common mistakes

- **Variable is missing at runtime:** save the setting and deploy so the running process receives it.
- **`"false"` behaves as true:** strings are truthy in JavaScript; parse the value explicitly.
- **Wrong environment group value:** remove duplicate keys across linked groups or define the deliberate override at the service level.
- **Secret committed to Git:** revoke or rotate it first, then remove it from the repository history as appropriate. Deleting the latest line alone does not make an exposed credential safe.
- **File not found in Docker:** follow Render's Docker-specific secret-file instructions and use the documented runtime path.

## Exercises (answers included)

1. Should `LOG_LEVEL` be stored in source code or an environment variable? **Answer:** usually an environment variable, because environments may use different logging levels.
2. Is `process.env.PORT` a number? **Answer:** no, environment values are strings; convert it with `Number(...)` and validate the result.
3. You need to share one database URL between two services. What Render feature can help? **Answer:** an environment group, while ensuring the services are intentionally allowed to share that credential.
4. Can a secret be safely placed in a public `render.yaml` if the repository is private today? **Answer:** no. Keep the value out of source control and supply it securely through the Dashboard or a supported generated/reference mechanism.

## Challenge: fail fast without leaking secrets

Write a startup check for required `DATABASE_URL` and optional `LOG_LEVEL`. **One possible Node.js answer:**

```js
const required = ["DATABASE_URL"];
for (const key of required) {
  if (!process.env[key]) throw new Error(`Missing required setting: ${key}`);
}
const level = process.env.LOG_LEVEL || "info";
console.info(`Configuration loaded; log level is ${level}`);
```

The log reports a non-secret setting and never prints the database URL.

## Key takeaways

- Configuration changes by environment; credentials do not belong in Git.
- Environment values are strings and should be validated and converted.
- Use a secret file when software requires a file; use groups for deliberate sharing.
- A saved setting may require a deploy before the process sees it.

## Further reading

- [Render: Environment Variables and Secrets](https://render.com/docs/configure-environment-variables)
- [Render: Default Environment Variables](https://render.com/docs/environment-variables)
- [Render: Blueprint Specification](https://render.com/docs/blueprint-spec)

**Next:** [Health Checks and Zero-Downtime Deploys](011-health-checks-and-zero-downtime-deploys.md).
