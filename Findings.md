# Findings

Use **Findings** to review missing dependencies confirmed by the current inventory. The view groups each missing path or Docker network by resource and lists the workloads that reference it. It uses the workspace capture and observation times.

## Review a finding

1. Open **Findings**. Use **Finding type** to display **All findings**, **Storage paths**, or **Docker networks**.
2. Read the resource name, finding, captured evidence time, and list of affected workloads. Open the resource with **Open in Dependency Map**, or select a workload to inspect its links.
3. Verify the matching setting in Unraid before changing it. For example, when a running container has a missing mount at `/mnt/user/media/incoming`, confirm its host path and the state of the share or underlying storage. For a missing network, confirm the container's network assignment before its next start.
4. Capture again after a correction and review the group with current evidence. **History** can show the resulting configuration change once both captures are saved. [History](https://github.com/alexphillips-dev/ImpactGuard/wiki/History)

| Finding | Evidence required |
| --- | --- |
| **Missing storage path** | A current storage path check establishes that the path or user-share entry is missing. A current observed mount or disk assignment links it to a running container or active VM in the captured definition. |
| **Configured Docker network missing** | A current Docker observation ties an installed container to a network ID whose absence was confirmed. An installed stopped container can still have a confirmed assignment that affects its next start. |

## Interpret coverage

- **Coverage is partial.** Findings displays the issues supported by current evidence. Other paths or workloads may still be unknown.
- **This check could not verify the required evidence.** Review the relevant source in **Diagnostics** and capture again once it is available. Docker inventory and network inspection provide distinct pieces of network evidence.
- **This check needs a fresh observation before it can confirm findings.** Get a current capture and check the source observation time.
- **Storage evidence needs rechecking.** Mover or storage activity can temporarily withdraw storage findings. Current Docker network findings can still appear. Review again after storage revalidation.

A zero count describes confirmed findings for these two checks. Other dependencies, saved templates, VM configuration, and storage placement can still deserve review. A user share spanning multiple devices can have uncertain physical backing while its path exists. Use [Dependency Map](https://github.com/alexphillips-dev/ImpactGuard/wiki/Dependency-Map) to trace a component and [Evidence and storage](https://github.com/alexphillips-dev/ImpactGuard/wiki/Evidence-and-Storage) to interpret its backing.

For support, use the sanitized export and describe the group, coverage state, and observation time. Keep local paths and workload names out of anything you post publicly. [Diagnostics and support](https://github.com/alexphillips-dev/ImpactGuard/wiki/Diagnostics-and-Support)
