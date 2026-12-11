# Chapter 023: Persistent Disks, Filesystem, and Storage Limits

## Goals

Know which files survive a Render restart, configure a persistent disk mount, and understand the operational trade-offs.

## 1. Ephemeral filesystem by default

A service's filesystem is ephemeral by default. Files created at runtime can disappear on restart or redeploy. This includes user uploads written to an ordinary application directory. Treat the checked-out code and temporary files as disposable.

For long-term data, prefer:
- Postgres for relational records.
- Key Value for key-based data and queues.
- Object storage for arbitrary files and media.
- A persistent disk when the application genuinely needs an attached filesystem.

## 2. Persistent disk mount

Render supports persistent disks for paid web services, private services, and background workers. Set a mount path such as `/var/data`, and configure the application to write durable data there:

```js
const uploadRoot = process.env.UPLOAD_DIR || "/var/data/uploads";
```

Only changes under the mount path persist. The rest remains ephemeral. Disks are attached at runtime; build and pre-deploy commands cannot access them. Disk size can be increased, but not decreased, so start with a measured estimate.

## 3. Important trade-offs

A persistent disk is accessible to only one service instance and only at runtime. A disk-backed service cannot scale to multiple instances, and adding a disk disables zero-downtime deploys: the old instance must stop before the new one starts so they do not concurrently write to the same disk.

This makes disks suitable for a stateful single-instance process, but often a poor choice for horizontally scaled web uploads. For shared multi-instance files, use object storage. For structured records, use a database.

Render automatically snapshots persistent disks daily; current docs say snapshots are retained for seven days. A restore discards changes made after the selected snapshot. This is not a replacement for app-specific database backup procedures.

## 4. Docker mount paths

For Docker, choose a mount path compatible with the Docker image's working directory, commonly an app data subdirectory such as `/app/storage`. Do not mount over required app files. Confirm the path with the current disk docs and ensure the application has permission to write there.

## 5. Common mistakes

- **Uploads disappear:** app wrote outside the mount path or used ephemeral storage.
- **Deploy interruption:** persistent disk disables zero-downtime deployment behavior.
- **Scale action unavailable:** one disk is accessible to one service instance.
- **Migration cannot see files:** pre-deploy runs separately and cannot access the disk.
- **Disk unexpectedly fills:** monitor usage, clean temporary files, and plan safe capacity increases.
- **Disk used as database backup:** do not assume a disk snapshot is a database-consistent backup; use proper database backup tools.

## Exercises (answers included)

1. Does `/tmp/report.csv` persist by default? **Answer:** no.
2. What must be true for a file to persist on a disk-backed service? **Answer:** it must be written under the disk's configured mount path.
3. Can multiple scaled service instances share one Render persistent disk? **Answer:** no; the disk is accessible to one service instance.
4. What deployment trade-off comes with a disk? **Answer:** deploys stop the old instance before starting the new one, so zero-downtime deploys are disabled.
5. What is usually better for shared uploads across many web instances? **Answer:** object storage.

## Challenge: choose storage for an app

A photo app stores user accounts, thumbnails, and temporary image-processing work files. **Sample answer:** use Postgres for accounts and image metadata; object storage for original photos and thumbnails; ephemeral scratch space for disposable processing; use a persistent disk only if a required single-instance component needs it.

## Key takeaways

- Render filesystems are ephemeral unless data is stored in a persistent disk mount.
- A disk has single-instance and deployment availability trade-offs.
- Shared files and relational data usually belong in specialized storage services.
- Backups and restores need a tested plan, not assumptions.

## Further reading

- [Render: Persistent Disks](https://render.com/docs/disks)
- [Render: FAQ on Filesystem Persistence](https://render.com/docs/faq)
- [Render: Postgres Backups and Recovery](https://render.com/docs/postgresql-backups)

**Next:** [Blueprints and Render YAML Infrastructure as Code](024-blueprints-and-render-yaml-infrastructure-as-code.md).

