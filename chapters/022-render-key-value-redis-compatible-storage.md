# Chapter 022: Render Key Value and Redis-Compatible Storage

## Goals

Use Render Key Value for caches and queues, connect through the internal URL, and choose persistence and eviction behavior intentionally.

## 1. What Key Value is

Render Key Value is an in-memory data store compatible with many Redis clients. Newly created instances use Valkey; older instances may use a legacy Redis version. It is useful for caches, sessions, counters, and job queues. It is not a replacement for a relational database when you need SQL queries, relational integrity, or durable source-of-truth records.

## 2. Connect safely

Each instance has an internal URL for Render services in the same workspace and region, and an external URL for outside clients (external access must be enabled). Prefer the internal URL in your Render application. Store it as a secret environment variable such as `REDIS_URL`.

Node example with `redis`:

```js
import { createClient } from "redis";

const client = createClient({ url: process.env.REDIS_URL });
client.on("error", (err) => console.error("Key Value connection error", err.message));
await client.connect();

await client.set("greeting", "hello", { EX: 60 });
const greeting = await client.get("greeting");
```

Use expiration (`EX`) for short-lived cache entries. Do not log the URL or credentials.

## 3. Persistence and eviction

Free Key Value instances do not support persistence. Paid instances offer persistence modes such as journal plus snapshot, snapshot only, or off. The exact choices and effects are documented on the current Key Value page; changing persistence can trigger a restart and, when changing to or from Off, data loss.

The maxmemory policy decides what happens when memory fills:
- `allkeys-lru`: evict least-recently-used keys; often useful for caches.
- `noeviction`: reject writes instead of evicting keys; often useful for queues where silent loss is unacceptable.
- Other policies vary by expiration and access frequency.

These choices depend on data. A cache may be rebuilt; queued jobs may not be disposable. Verify a queue library's durability requirements and monitoring before production.

## 4. Cache patterns

Use cache-aside:
1. Read key from Key Value.
2. On miss, load the source record from Postgres.
3. Store a serialized value with an expiration.
4. Return it.

```js
const key = `user:${userId}`;
let json = await client.get(key);
if (!json) {
  const user = await loadUserFromPostgres(userId);
  json = JSON.stringify(user);
  await client.set(key, json, { EX: 300 });
}
return JSON.parse(json);
```

Cache invalidation is hard: when source data changes, update/delete the cache entry or use a short TTL. Never treat a cache as the only copy of important data unless its durability and recovery model are explicitly suitable.

## 5. Troubleshooting

- **Connection refused:** check URL, same region, credentials, and external-access settings.
- **Key unexpectedly disappears:** inspect TTL and maxmemory policy.
- **Queue write fails under load:** check memory, connection limits, and `noeviction` write errors.
- **Works from app but not laptop:** internal URL is private; enable external access and use TLS-protected connection details when needed.

## Exercises (answers included)

1. Is Key Value relational storage? **Answer:** no; it is a Redis-compatible key-value datastore.
2. Which URL should a same-region service usually use? **Answer:** the internal URL.
3. What can `allkeys-lru` do at the memory limit? **Answer:** evict least recently used keys, including keys without expiration.
4. Is `noeviction` always best? **Answer:** no; it preserves keys but can make writes fail when memory is full.
5. Why set TTL on a cache entry? **Answer:** it limits stale data and prevents unbounded growth.

## Challenge: add a five-minute cache

Cache a product record by ID with a five-minute TTL. **Sample answer:** look for `product:<id>`; if present parse and return it; otherwise query Postgres, serialize the result, store with `EX 300`, return it. On product update, invalidate the cache. Store Postgres as the source of truth.

## Key takeaways

- Use Key Value for fast key-based data such as caches and queues.
- Prefer internal URLs for same-region Render services.
- Choose persistence and eviction based on whether data can be recreated.
- Monitor memory, connections, evictions, and write errors.

## Further reading

- [Render: Key Value](https://render.com/docs/key-value)
- [Render: Background Workers](https://render.com/docs/background-workers)
- [Render: Private Network](https://render.com/docs/private-network)

**Next:** [Persistent Disks and Filesystem Limits](023-persistent-disks-filesystem-and-storage-limits.md).

