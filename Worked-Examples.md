# Worked examples

Use these examples to learn the workflow with a synthetic inventory or a saved capture from your server. Each scenario is a read-only preview.

## See what depends on a cache pool

1. In **Dependency Map**, set **Resource type** to Pool and select the pool.
2. Run **Unexpected failure / outage** and switch to **List** if the map has many relationships.
3. Follow the path from an affected workload through its host mount to the pool. Open Evidence for each relevant link.
4. In **Planner**, simulate taking the pool offline. Compare that with **Simulate disk failure** on an individual member to see where the known filesystem layout changes the result.

A direct, verified application data path on the pool is different from an inferred link through a user share. For a user-share path, inspect the reported locations and use **Recheck file placement** when it is offered. Look for file counts and coverage limits before acting on a result. [Evidence and storage](https://github.com/alexphillips-dev/ImpactGuard/wiki/Evidence-and-Storage)

## Check a Docker restart in order

Imagine two containers that both request the same exact published host port.

1. In **Planner**, add a stop step for the container you plan to maintain, then preview its start step.
2. Review the step blockers. An active peer with a confirmed overlapping published port can block the simulated start.
3. Create an alternate plan that stops the port holder earlier. Compare the two plans at the restart step.
4. Inspect the evidence behind remaining blockers, including missing paths, missing configured networks, or an unavailable container that provides a shared network namespace.

An unverified default bind address can leave a port overlap conditional. An earlier simulated stop or start changes port occupancy for later steps. Use the comparison to review the sequence before performing maintenance in Unraid. [Maintenance Planner](https://github.com/alexphillips-dev/ImpactGuard/wiki/Maintenance-Planner)

## Investigate a workload after an update

1. Open **History** and compare a capture from before the update with a newer capture.
2. Expand a changed mount or network row. Check the before-and-after values and the observation times. A partial source can leave a suspected removal unverified.
3. Open the current component in **Dependency Map** to see its present paths and connections.
4. Open **Findings** to see whether a required path or a configured network is currently reported missing.

The two captures bracket when a configuration difference became visible. Use the evidence from Docker or the relevant source to confirm what changed. [History](https://github.com/alexphillips-dev/ImpactGuard/wiki/History) · [Findings](https://github.com/alexphillips-dev/ImpactGuard/wiki/Findings)

## Check the effect of changing a Docker network

Select a Docker network in **Dependency Map** and run **Network configuration change**. Use the diagram legend and the relationship evidence to distinguish active endpoints, installed configuration, and saved templates. Review workloads that use an explicit shared namespace and follow any separately declared application dependencies. Shared membership alone gives no application call path between containers. [Dependency Map](https://github.com/alexphillips-dev/ImpactGuard/wiki/Dependency-Map) · [Operator dependencies](https://github.com/alexphillips-dev/ImpactGuard/wiki/Operator-Dependencies)

## Review a VM storage move

1. Locate the VM and its drives in **Dependency Map**. A running persistent VM can have separate current and next-start mappings.
2. Review the live disk and follow its path to the verified backing when available. Inspect the saved definition before planning a restart.
3. Run **Storage or VM migration** on the VM, pool, or path as appropriate. Review preflight and confirm that any restore evidence actually covers the VM's saved paths and start prerequisites.

For a path such as `/mnt/user/domains/guest.img`, treat verified placement and share policy as separate observations. [Evidence and storage](https://github.com/alexphillips-dev/ImpactGuard/wiki/Evidence-and-Storage) · [Recovery readiness](https://github.com/alexphillips-dev/ImpactGuard/wiki/Recovery-Readiness)

## Explore with bundled synthetic fixtures

From the root of a development checkout, start the loopback demo or run one of the matching fixture analyses.

~~~sh
go run ./cmd/impactguard serve -fixture fixtures/homelab.json
~~~

Open `http://127.0.0.1:8787` on the same machine. Run the following in another terminal for command-line output.

~~~sh
go run ./cmd/impactguard analyze -fixture fixtures/homelab.json -node pool:cache_apps -scenario failure
go run ./cmd/impactguard analyze -fixture fixtures/homelab.json -node network:bridge -scenario network_change
go run ./cmd/impactguard analyze -fixture fixtures/cases/ambiguous-share.json -node pool:cache_apps -scenario failure
~~~

The ambiguous-share fixture illustrates how an observed mount can coexist with unresolved physical placement. Check the confidence and coverage fields when comparing these examples. [Development and API](https://github.com/alexphillips-dev/ImpactGuard/wiki/Development-and-API)
