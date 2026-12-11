# Chapter 033: Security, Networking, and Outbound IPs

## Goals

Reduce exposed access, understand inbound allowlists and outbound IP ranges, and secure service-to-service communication.

## 1. Start with least privilege

Use separate credentials for separate services and environments. Give each credential only the required permissions. Rotate credentials after exposure or team changes. Store secrets in Render environment settings or a secret manager, not in Git, browser bundles, or logs.

Keep dependencies updated, validate user input, use TLS for external connections, and avoid exposing internal admin endpoints publicly.

## 2. Inbound IP rules

An inbound allowlist controls which source IP ranges can reach a resource from the public internet. Render supports rules for managed Postgres/Key Value across workspaces; rules for some services/environments/workspaces require higher-tier plans. Rules use IPv4 CIDR notation. The default may allow all, depending on resource. If you delete all rules, traffic can be blocked.

Inbound rules do not restrict private-network service-to-service communication. Plan and test rules carefully to avoid locking out app instances, operators, or backup jobs.

## 3. Outbound IP addresses

Outbound IPs are addresses your Render service may use when connecting to an external vendor that requires IP allowlisting. The service's Connect menu shows region-specific ranges. These are shared ranges unless using a supported dedicated outbound IP feature. Static sites do not initiate outbound traffic.

Default IP routing can change, interrupting long-lived connections. Implement retries and reconnection logic. Do not configure an external allowlist from an old copied list; get current values from the service.

## 4. Private network security

Internal network traffic is not the same as authentication. Services in a shared workspace/region may be reachable by default. Add application-layer authorization for internal APIs, use TLS where appropriate, and isolate environments where the platform supports it.

For databases, prefer internal URLs from same-region services and restrict external access if not needed. Verify that necessary administration and backup flows still work before tightening access.

## 5. Security checklist

- [ ] Secrets absent from repository, frontend bundles, logs, and screenshots.
- [ ] API/webhook credentials scoped, stored securely, rotated.
- [ ] Public endpoints require authentication and authorization where needed.
- [ ] Data services have deliberate IP allowlists.
- [ ] Services use private networking for same-region internal traffic.
- [ ] Dependency and runtime updates are reviewed and tested.
- [ ] Backups and recovery access are documented.
- [ ] Outbound connections use timeout and retry behavior.

## Exercises (answers included)

1. Does a private network automatically authorize every caller safely? **Answer:** no; implement app-level authentication and authorization.
2. A third-party vendor asks for your service's outbound IP. Where do you find it? **Answer:** in the Render service's Connect menu, Outbound tab.
3. Do inbound IP rules control private-network traffic? **Answer:** no; they apply to connections from the public internet.
4. Should an API key be printed to verify it exists? **Answer:** no; log presence or a safe status instead.

## Challenge: integrate a vendor with IP allowlisting

**Sample answer:** inspect the Render service's current outbound ranges or dedicated IP setting; share only required ranges with the vendor; store API credentials as secrets; use TLS, timeouts, retries, and vendor error monitoring; periodically review the allowlist.

## Key takeaways

- Least privilege and secret hygiene protect services and data.
- Inbound allowlists and outbound source IPs solve different problems.
- Private network access still needs application-level controls.
- Build resilient external connections because routes can change.

## Further reading

- [Render: Inbound IP Rules](https://render.com/docs/inbound-ip-rules)
- [Render: Outbound IP Addresses](https://render.com/docs/outbound-ip-addresses)
- [Render: Private Network](https://render.com/docs/private-network)
- [Render: Handling Outbound Network Changes](https://render.com/docs/outbound-connection-resets)

**Next:** [Production Readiness, Reliability, and Backups](034-production-readiness-reliability-and-backups.md).

