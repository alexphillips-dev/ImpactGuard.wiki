# Evidence and storage

Start with the relationship you are trying to verify. A container can have a recorded bind mount, the host path can belong to a user share, and the share entry can have evidence about one or more storage locations. Each observation answers a different question.

~~~mermaid
flowchart LR
  workload["Container with a configured bind mount"] -->|Mount observed| path["Host path under /mnt/user"]
  path -->|Share membership observed| share["Unraid user share"]
  path -.->|Possible backing where reported| pool["Candidate pool or disk"]
~~~

## Read a relationship

| What you see | How to interpret it |
| --- | --- |
| **Observed** | A collector recorded the configuration or attachment described on the edge. Open Evidence to see which source recorded it and when. |
| **Inferred** | The link describes a documented possibility or operator-supplied dependency. Use its source and assumptions to decide what to check. |
| **Configured** or saved Docker or VM assignment | The connection describes stored intent, including what a stopped workload or a persistent VM may use at its next start. |
| **Live** attachment | A running workload had the attachment at capture. Its application availability still depends on its own configuration, data, and services. |
| **Stale evidence** | The workspace has an earlier observation. It may still explain the configuration, while decisions that need current proof remain conditional. |

Follow the edge direction from the component that depends on something to its prerequisite. Two containers on the same bridge each depend on the network. A direct dependency between those containers needs separate evidence. [Dependency Map](https://github.com/alexphillips-dev/ImpactGuard/wiki/Dependency-Map) · [Operator dependencies](https://github.com/alexphillips-dev/ImpactGuard/wiki/Operator-Dependencies)

## Identify the storage behind a path

| Path evidence | What ImpactGuard can establish |
| --- | --- |
| **Physically verified** | A supported direct path or verified exclusive-share target matches current Unraid storage and kernel mount evidence. For example, a verified path under `/mnt/cache_apps` can be tied to that pool. |
| **Share-level · possible backing** | Unraid reports one or more locations for the entry and ImpactGuard matched some or all of them. A directory's descendants can span locations. |
| **Share-level** | The path belongs to a user share. Use the displayed reason to see what backing evidence was available. |
| **Path missing** | A supported existence check established that the path or requested share entry was missing at capture. Open its workload references to see why it is in inventory. |
| **Physical backing unknown** | The collector could not confirm physical ownership for this path. This can include unsupported backing, ambiguous or changing mounts, or paths outside Unraid-managed storage. |

A share's **primary storage**, **secondary storage**, and **Mover direction** describe the configured policy. The current files may still reside on the other location or be spread across several devices. Use the policy alongside the observed path and placement evidence.

Expected examples include a media share spread across several array disks, the aggregate `/mnt/user` view, and a container mounting `/dev`. A saved template can also refer to a path that was removed with an old container. **Diagnostics → Data coverage → Storage path findings** provides the local reason and workload references. **Findings** prioritizes confirmed missing paths used by running workloads. [Findings](https://github.com/alexphillips-dev/ImpactGuard/wiki/Findings) · [Diagnostics and support](https://github.com/alexphillips-dev/ImpactGuard/wiki/Diagnostics-and-Support)

## Check file placement when it matters

1. In **Planner**, inspect the relevant captured user-share path.
2. If its Evidence panel offers **Recheck file placement**, run that check when storage is settled. ImpactGuard prioritizes a bounded metadata check for the selected path.
3. Choose **Use latest snapshot** in Planner after the new capture is available. Inspect the verified entries and the limitations in the selected scenario.

Results can show checked files found only on a simulated unavailable pool, checked files with verified backing elsewhere, entries reported at multiple locations, and entries with unverified backing. These are counts of inspected entries. Two reported locations leave content equivalence unknown. A verified file loss can establish a partial impact for a workload while its overall availability remains uncertain. [Planner and storage verification contract](https://github.com/alexphillips-dev/ImpactGuard/blob/main/docs/architecture/API_CONTRACT.md#planner-simulation)

## Review collector coverage

- **Complete** means the source collected the evidence in its supported scope for that observation.
- **Partial** means some observations were unavailable or unverified. Confirmed observations can still be used within their scope.
- **Unavailable** means a usable observation could not be established.
- **Disabled** can be expected, such as when VM Manager is off.

Open **Diagnostics → Data coverage** for the failing source, its reason, and its last observation. A fresh capture can contain retained records from an older source read. Current live evidence normally ages out after **15 minutes**, and independent source observations can expire before the enclosing capture. Storage proof can require revalidation sooner during Mover, a remount, or a watcher transition. [Troubleshooting](https://github.com/alexphillips-dev/ImpactGuard/wiki/Troubleshooting) · [Native activity details](https://github.com/alexphillips-dev/ImpactGuard/blob/main/docs/integrations/UNRAID_NATIVE_ACTIVITY.md)

## Interpret a disk simulation

Select a **pool** to preview losing the pool as a whole. Select a **disk** to ask what the captured topology supports about a member failure. For supported current layouts, Planner can assess whether a pool is expected to stay available, enter a degraded state, or lose access. It can also report an observed emulated array slot. An unknown layout, ambiguous member state, or stale topology leaves the broader outcome uncertain. Logical disk removal changes membership and allocation assumptions, so it has different evidence requirements from an abrupt failure. [Maintenance Planner](https://github.com/alexphillips-dev/ImpactGuard/wiki/Maintenance-Planner) · [Worked examples](https://github.com/alexphillips-dev/ImpactGuard/wiki/Worked-Examples)
