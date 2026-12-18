# Diagnostics and support

Open **Diagnostics** to see the currently available capture, source coverage, and a sanitized support file. **System summary** shows the plugin and Unraid versions when available, component and dependency counts, history totals, and storage path coverage. **Data coverage** reports each collector's state and reason.

## Inspect locally

- Use **Reload diagnostics** to reread the summary. Use the workspace's **Refresh** button when you need a new inventory capture.
- Open **Storage path findings** under **Data coverage** to inspect path status, backing evidence, and workload references. **Needs review** includes missing and unresolved entries as well as cases with multiple possible backing locations. A confirmed missing path and a path whose backing is unknown need different follow-up. [Evidence and storage](https://github.com/alexphillips-dev/ImpactGuard/wiki/Evidence-and-Storage)
- Open **Saved Docker template findings** when available to see local filenames and the reasons for limited coverage. This is useful when you want to distinguish an installed container from an offline configuration.
- Open the separate **Findings** tab for current confirmed missing paths associated with running workloads and missing configured Docker networks. [Findings](https://github.com/alexphillips-dev/ImpactGuard/wiki/Findings)

## When the analysis worker fails

If the server summary is unavailable, check for a code such as `worker_permission_denied` or `worker_timeout`. The browser-only support file includes this code under `checks` when the Diagnostics request reports it. Choose **Reload diagnostics** to try again. A successful retry clears the code. [Worker codes and meanings](https://github.com/alexphillips-dev/ImpactGuard/blob/main/docs/testing/DIAGNOSTICS.md#analysis-worker-failures)

## Create a support file

1. Reproduce the issue in ImpactGuard. Stay in the same page so the download can include the relevant browser activity.
2. Open **Diagnostics**. If it was already open, choose **Reload diagnostics** when you need the latest summary.
3. Under **Support file**, open **Preview support file** to review what will be shared.
4. Choose **Download sanitized JSON** to save `impactguard-diagnostics.json`. The download happens locally. If server diagnostics are unavailable, you can still save a browser-only file with the request outcomes it recorded.

The preview and the download use a bounded summary. For example, the file shows a pending or expired file-location check as needing revalidation. [Diagnostics implementation and schema](https://github.com/alexphillips-dev/ImpactGuard/blob/main/docs/testing/DIAGNOSTICS.md)

## What the support file includes

| Section | What it helps diagnose |
| --- | --- |
| Checks, environment, and snapshot | Version and platform, capture freshness, limits on coverage, and whether evidence is pending or unavailable |
| Coverage and inventory | Fixed collector outcomes and reasons, counts of workloads and dependencies, and aggregate path, pool, disk, and file-placement observations |
| Boot-local attempts and runtime | Recent capture timing bands, source refresh or reuse categories, watcher and Mover state, and history availability |
| Browser activity | Tab visits, page-local actions, request categories and outcomes, and aggregate Map, Planner, snapshot comparison, and scenario context |

The sanitized file uses categories, counts, and relative age bands. Host and component names, raw graph records, private paths, IP and MAC addresses, credentials, full browser user agents, exact timestamps, raw logs, and configuration contents are excluded. Local operator panels and detailed reports can show identifying information. Review screenshots and any other files before attaching them. [Security and privacy](https://github.com/alexphillips-dev/ImpactGuard/wiki/Security-and-Privacy) · [Reports and exports](https://github.com/alexphillips-dev/ImpactGuard/wiki/Reports-and-Exports)

## Report an issue

Include the ImpactGuard and Unraid versions, the tab and action, what you expected, what happened, and whether it happens again after a fresh capture. For coverage or storage problems, include the collector status and reason and whether Docker, VM Manager, or Mover was active. Attach the sanitized JSON. If an image explains the problem, crop it to the relevant controls and remove identifying details. Report suspected vulnerabilities privately to the repository owner. [GitHub Issues](https://github.com/alexphillips-dev/ImpactGuard/issues/new/choose) · [Security policy](https://github.com/alexphillips-dev/ImpactGuard/blob/main/SECURITY.md)
