# Architecture and integrations

ImpactGuard collects local inventory into a versioned dependency graph. Each relationship records its source and confidence. The WebGUI uses one captured graph at a time to show evidence, compare changes, and preview maintenance.

~~~mermaid
flowchart LR
    Signal["Initial open, Refresh, or host event"] --> Capture["Supervised local capture"]
    Capture --> Providers["Docker, storage, VM, and optional providers"]
    Providers --> Graph["Validated snapshot and bounded history"]
    Graph --> Query["Unprivileged analysis worker"]
    Query --> Web["Authenticated Unraid WebGUI"]
    Graph --> Bundle["Sanitized diagnostics projection"]
~~~

## What each source contributes

| Source | Observations |
| --- | --- |
| Docker runtime | Installed containers, state, mounts, published ports, network configuration, and observed attachments. |
| Saved Docker templates | Saved assignments and template validation. These remain distinct from the installed workload and its current configuration. |
| Docker engine storage | Configured image or directory settings, plus the active engine mount when verified. |
| VM definitions | Read-only libvirt disk and network assignments. Current and next-start configuration can differ. |
| Shares, pools, disks, and kernel mounts | Unraid inventory, share settings, direct mounts, supported pool topology, and bounded path or file-placement metadata. |
| Operator dependencies | Reviewed local declarations and optional Caddy routes that yield inferred relationships. |
| Unraid API | Optional array, disk, Docker, and VM status matched to resources already discovered by local collectors. |

Review each source in **Diagnostics → Data coverage**. ImpactGuard can retain usable observations from the last good capture and identify them as stale. A change signal schedules a collection check. The resulting collector observation establishes any new or changed relationship. [Evidence and storage](https://github.com/alexphillips-dev/ImpactGuard/wiki/Evidence-and-Storage) · [Operator dependencies](https://github.com/alexphillips-dev/ImpactGuard/wiki/Operator-Dependencies)

## Capture and refresh

Opening ImpactGuard shows the saved inventory while it requests an initial capture. **Refresh** requests another capture. The watcher coalesces Unraid mount, unmount, and Docker start hooks with Docker and libvirt events, configuration watches, and selected Linux device, network, and log signals. Depending on the source, it can inspect specific workloads or refresh a complete source. Manual and automatic captures share a private lock and a supervised worker with a 30-second limit.

During Mover activity or a remount, physical storage evidence can need rechecking. ImpactGuard ties verified storage to the capture's mount generation and a current watcher heartbeat. It can continue to show information backed by other current sources. After storage settles, the watcher can recheck paths and publish verified evidence. A pinned Planner comparison remains tied to the chosen capture until you choose **Use latest snapshot**. [Native activity design](https://github.com/alexphillips-dev/ImpactGuard/blob/dev/docs/integrations/UNRAID_NATIVE_ACTIVITY.md)

The WebGUI can receive a compact readiness hint over Unraid's local Nchan integration and then fetch authenticated status. An activity endpoint provides a polling fallback. The optional Dashboard tile uses the authenticated status endpoint, and opt-in alerts use Unraid's notification transport. [WebGUI and notifications](https://github.com/alexphillips-dev/ImpactGuard/wiki/WebGUI-and-Notifications)

## Optional Unraid API enrichment

The GraphQL queries and local socket interface were checked against bundled API sources for Unraid **7.2.9**, **7.3.6**, and **7.4.1**. Other eligible versions can still use the core local collectors.

1. In Unraid, create a dedicated API key with the read permissions for the resources you want to enrich. The available scopes are `ARRAY:READ_ANY`, `DOCKER:READ_ANY`, and `VMS:READ_ANY`.
2. After the first capture, use a private root editor to put the key alone in `/run/impactguard/unraid-api.key`. Use a root-owned regular file with mode `0600` or `0400`.
3. Refresh ImpactGuard and check **Diagnostics → Data coverage → Unraid API**.

The key is boot-local. Re-enter it after reboot if you want enrichment again. Remove the key file and revoke the key in Unraid to turn off the integration. ImpactGuard uses fixed queries over the stock local Unix socket, so the Developer Sandbox can stay disabled. [GraphQL query and compatibility details](https://github.com/alexphillips-dev/ImpactGuard/blob/dev/docs/integrations/UNRAID_GRAPHQL.md) · [Unraid API key documentation](https://docs.unraid.net/API/programmatic-api-key-management/)

## Verification and design scope

The current dev preview has source checks, synthetic fixtures, Chromium tests, and isolated package and authentication tests using Unraid 7.4.1 components. Those checks cover controlled inputs. Live behavior depends on the host, enabled services, and current storage evidence. Durable cross-boot WebGUI history, automatic incident attribution, and an Unraid 8 adapter remain design work. [Installation and updates](https://github.com/alexphillips-dev/ImpactGuard/wiki/Installation-and-Updates) · [Test coverage and traceability](https://github.com/alexphillips-dev/ImpactGuard/blob/dev/docs/testing/TRACEABILITY.md)
