# Chapter 032: Render API, CLI, Webhooks, and Integrations

## Goals

Use the Render API for repeatable infrastructure operations, use the CLI interactively or in automation, and validate incoming webhooks.

## 1. REST API

The Render REST API manages services, datastores, deploys, logs, metrics, domains, projects, and other resources. Requests require an API key. Create a key with the minimum access needed, store it in a secrets manager, rotate it when needed, and never commit it.

A basic request shape:

```sh
curl --request GET \
  --url "https://api.render.com/v1/services" \
  --header "Authorization: Bearer $RENDER_API_KEY"
```

Keep the key in a protected environment variable, not directly in a script. Read API responses and handle errors. API rate limits vary by endpoint and can change; obey response headers and retry 429 responses with backoff.

## 2. CLI

Render CLI provides interactive workspace/service selection and commands for deploys, logs, SSH, databases, Blueprints, and more. For automation, use non-interactive flags and environment-based API-key authentication. Pin or update the CLI version deliberately and verify current syntax via `render --help`.

## 3. Webhooks

Render webhooks send HTTPS POST notifications for selected workspace events. A receiver should:
1. Verify the webhook signature using the documented standard and the configured signing secret.
2. Reject invalid or replayed requests.
3. Process only supported event types.
4. Respond with 2xx promptly, then enqueue slower work.
5. Make event handling idempotent because deliveries can be retried.

Do not treat a request as trusted just because it came from a URL you recognize. Store signing secrets securely and rotate them if exposed. Webhook and API features can depend on workspace plan.

## 4. Idempotency and rate limits

A script might be interrupted after the API acted but before your script saw the response. On retry, it could create duplicate resources or trigger duplicate deploys. Use stable identifiers, check current state first, and make automation idempotent.

If you receive 429:
- read reset/retry headers,
- pause and retry with exponential backoff plus jitter,
- reduce unnecessary polling,
- avoid retrying a non-idempotent action blindly.

## Exercises (answers included)

1. Where should a Render API key live in CI? **Answer:** in the CI provider's encrypted secret store, exposed only to the job that needs it.
2. Should a webhook handler trust any POST to its URL? **Answer:** no; verify its signature and validate event type/replay handling.
3. What does HTTP 429 generally mean? **Answer:** the client exceeded a rate limit and should back off.
4. Why make an API automation idempotent? **Answer:** safe retries avoid duplicate resources or actions.

## Challenge: automate a safe deployment check

**Sample plan:** script reads API key from secret environment; fetches the target service/deploy state; refuses to act if service identity is unexpected; triggers only when the tested commit is ready; stores request/result ID; handles 429 with backoff; logs status but not credentials.

## Key takeaways

- API and CLI enable repeatable operations; protect their credentials.
- Webhooks need signature verification and fast acknowledgements.
- Rate limits and retries are part of production integrations.
- Idempotency prevents duplicate effects from ambiguous failures.

## Further reading

- [Render: API](https://render.com/docs/api)
- [Render: CLI](https://render.com/docs/cli)
- [Render: Webhooks](https://render.com/docs/webhooks)
- [Render API: Rate Limiting](https://api-docs.render.com/reference/rate-limiting)

**Next:** [Security, Networking, and Outbound IPs](033-security-networking-and-outbound-ips.md).

