# Chapter 029: Scaling, Instance Types, and Cost Management

## Goals

Distinguish vertical and horizontal scaling, understand Render manual/autoscaling, and estimate the cost of running multiple instances.

## 1. Vertical and horizontal scaling

- **Vertical scaling:** choose a compute plan with more CPU/RAM for each instance.
- **Horizontal scaling:** run more instances of the same service.

Vertical scaling helps a single request that needs more memory or CPU. Horizontal scaling helps handle more concurrent requests when work can be distributed across instances. They are not interchangeable: a memory leak may require debugging, not merely adding instances.

Render supports manual scaling across workspaces. Autoscaling availability depends on workspace plan; current docs specify Pro or higher. Instance limits vary by compute plan, so check the scaling docs for current limits.

## 2. Manual scaling

Set a fixed instance count in the service's Compute page. Incoming traffic is load-balanced across running instances for services that receive requests. Every instance uses the service's compute plan and adds compute cost, prorated according to current billing terms.

Before increasing instances, ensure:
- the application is stateless or shares state through a datastore,
- database connection pools do not multiply beyond the database limit,
- scheduled work is not accidentally run once per web instance,
- uploaded files are not stored only on a local instance filesystem.

Persistent disks prevent scaling to multiple instances.

## 3. Autoscaling

For supported plans, configure minimum/maximum instances and CPU and/or memory targets. Autoscaling can add instances under load and later reduce them. Always set a safe maximum; scaling can increase spend. Monitor what it actually does and load-test before production.

A service that is mostly waiting on a database may not benefit from more CPU instances. First identify the bottleneck.

## 4. Cost management

Estimate monthly spend by listing:
- service compute plans × instance count × time,
- databases and storage,
- Key Value,
- outbound bandwidth and build/pipeline use,
- preview environments and temporary resources.

Use billing dashboards rather than assumptions. Add an expiry to previews, delete unused resources, watch database/disk growth, and set service limits. Don't reduce production capacity without testing user impact.

## Exercises (answers included)

1. One request exhausts memory on a single instance. Which scale direction may help? **Answer:** vertical scaling (more memory), after confirming the code/data size is expected.
2. Traffic volume rises, but the app is stateless and fast. Which scaling method can help? **Answer:** horizontal scaling.
3. Why might doubling API instances overload Postgres? **Answer:** each process may create its own connection pool, multiplying total database connections.
4. Can a disk-backed service scale to many instances? **Answer:** not with a Render persistent disk attached.
5. What is the risk of setting an unlimited autoscale maximum? **Answer:** unexpected compute cost and resource use.

## Challenge: plan for a traffic spike

Your API peaks at 80% CPU, DB connections are already near the limit, and files are written locally. **Sample answer:** don't simply scale out. Move files to shared object storage, tune bounded DB pools or evaluate pooling, load-test, then raise instance capacity/max only after checking connection budget and cost.

## Key takeaways

- Scale vertically for per-instance resource constraints; horizontally for parallel capacity.
- Statelessness and shared storage matter before adding instances.
- Autoscaling needs explicit bounds and monitoring.
- More instances can multiply cost and database connections.

## Further reading

- [Render: Scaling Services](https://render.com/docs/scaling)
- [Render: Service Metrics](https://render.com/docs/service-metrics)
- [Render: Pricing](https://render.com/pricing)

**Next:** [Deploy Hooks, Rollbacks, and Maintenance Mode](030-deploy-hooks-rollbacks-and-maintenance-mode.md).

