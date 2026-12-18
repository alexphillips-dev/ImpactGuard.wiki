# Troubleshooting

Check your **ImpactGuard version**, **Unraid version**, and the age of the displayed capture in **Diagnostics**. Under **Data coverage**, read the reason on the affected source. A fresh capture can still contain older observations from a collector that could only return partial results. Save the sanitized support file in the same browser page after reproducing the problem, while it still contains the relevant activity. [Diagnostics and support](https://github.com/alexphillips-dev/ImpactGuard/wiki/Diagnostics-and-Support)

## Page and refresh problems

| What you see | What to check |
| --- | --- |
| Capture succeeds but the map stays on **Snapshot unavailable** | Update to stable **2026.12.18.02** or later, hard-refresh the WebGUI and try **Refresh**. If the map still fails, open **Diagnostics** in the same page and share any worker code or the browser-only support file. Keep the raw snapshot private. [Worker failure guidance](https://github.com/alexphillips-dev/ImpactGuard/wiki/Diagnostics-and-Support#when-the-analysis-worker-fails) |
| ImpactGuard is missing from the navigation after an update | Confirm the installed version in **Plugins**, hard-refresh the WebGUI, and open **ImpactGuard** from the main navigation. Use the plugin's launch link if your theme places it elsewhere. |
| A request asks you to sign in | Sign in again through the Unraid WebGUI and reload ImpactGuard before retrying. |
| **Inventory refresh is busy or rate-limited** | Wait for the current operation or retry interval. The page can show the latest saved capture during that time. Try **Refresh** once after waiting if the capture stays old. |
| **Storage changed. ImpactGuard is waiting for new evidence.** | This indicates an active storage recheck. Let the watcher finish, then inspect **Data coverage** for the latest reason. The banner can clear while storage proof still awaits a valid capture. |
| **Mover is active. File placement needs rechecking.** | Wait until Mover finishes and a fresh capture confirms placement. Storage findings and placement proof may be withheld meanwhile. Check **Data coverage** if revalidation remains pending after the watcher settles. |
| The inventory refreshed but its history copy could not be saved | The Map can use the current capture. Verify that **History** lists readable captures and that a later refresh records an entry. If the warning repeats, download Diagnostics from that page. |

[Native activity and refresh behavior](https://github.com/alexphillips-dev/ImpactGuard/blob/main/docs/integrations/UNRAID_NATIVE_ACTIVITY.md)

## Coverage and unexpected relationships

- **Docker unavailable or partial.** Check whether Docker is enabled and reachable in Unraid. If Docker just started or stopped, give the watcher time to capture again. Read the **Docker** and **Docker engine storage** rows separately. Saved engine settings can be available while the active backing remains unverified.
- **VM Manager disabled, no VMs, or libvirt unavailable.** A disabled VM Manager is an expected coverage limit, and successful enumeration can return zero definitions. For a connection or permission failure when you expect VMs, check VM Manager through Unraid and retry the capture. A partial VM dependency source can reflect an unsupported backing type or a VM changing state during inspection.
- **Storage paths partial, unavailable, or unresolved.** Read the specific Diagnostics reason for missing or unusable mount evidence, an unverified disk or pool, or a path outside managed storage. In **Storage path findings**, inspect the exact entry and its workload references. Ordinary user-share paths can be share-level with several possible backing locations. A direct path needs matching current disk or pool and mount evidence. [Evidence and storage](https://github.com/alexphillips-dev/ImpactGuard/wiki/Evidence-and-Storage)
- **A path appears missing.** Use **Findings** to see current confirmed missing paths tied to running workloads. In Diagnostics, **Storage path findings** includes broader configuration references such as an installed stopped container or a saved template. Compare the source path in the recorded assignment with your intended Docker or VM configuration and check the storage mount first. [Findings](https://github.com/alexphillips-dev/ImpactGuard/wiki/Findings)
- **Saved Docker templates are partial.** Open **Saved Docker template findings** in Diagnostics and read the reason beside the relevant local template. A template can describe a workload that is offline or absent. Keep its filename and configuration in your local session when collecting support data.
- **Two networks or two lines look alike.** Open the map's Evidence inspector and compare the network roles or relationship records. Captured network identities can combine exact verified matches. A current endpoint, an installed container's configured assignment, and a saved template reference can each describe different states. Sharing a network establishes membership only. [Dependency Map](https://github.com/alexphillips-dev/ImpactGuard/wiki/Dependency-Map)

## Planner, History, and reports

- **A newer capture is available in Planner.** Choose **Use latest snapshot** when you want the plan evaluated on the new capture. Review the selected steps and any changed outcomes after accepting it. Read scoped storage evidence and blockers before using the preview to plan maintenance. [Maintenance Planner](https://github.com/alexphillips-dev/ImpactGuard/wiki/Maintenance-Planner)
- **History has fewer captures or a selected capture is unavailable.** History is restricted to this boot and subject to retention. Get a second saved capture and use **Reload captures** if the list needs updating. Read comparison warnings when a missing relationship or component could not be verified as removed. [History](https://github.com/alexphillips-dev/ImpactGuard/wiki/History)
- **A diagram PDF omits parts of the graph.** **Current view** is scoped to the visible diagram viewport. Adjust the viewport or use **Full filtered map**. Check active result exclusions and relationship filters before exporting. [Reports and exports](https://github.com/alexphillips-dev/ImpactGuard/wiki/Reports-and-Exports)

## Install, upgrade, or removal problems

For an update failure, confirm the current package version after the install attempt. Keep the failing step and error text, and use the verified manifest and package for recovery. If removal reports a watcher or package-record conflict, follow the repair procedure before retrying. [Installation and updates](https://github.com/alexphillips-dev/ImpactGuard/wiki/Installation-and-Updates)

If the issue persists, report the exact action, expected and actual result, source reason, and whether it repeats after a fresh capture. Attach the sanitized support file from the same page. [Report an issue](https://github.com/alexphillips-dev/ImpactGuard/issues/new/choose)
