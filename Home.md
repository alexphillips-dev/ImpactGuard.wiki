![ImpactGuard banner](https://raw.githubusercontent.com/alexphillips-dev/ImpactGuard/main/docs/assets/banner.png)

# ImpactGuard documentation

ImpactGuard is a read-only Unraid plugin for tracing dependencies and planning maintenance. It connects Docker containers, virtual machines, networks, shares, pools, disks, and storage paths to the observations that explain those relationships.

This wiki covers the stable release for x86-64 Unraid 7.2.9 and later in the 7.2, 7.3, and 7.4 series. The installation guide covers both channels and explains how to switch between them. [Latest stable release](https://github.com/alexphillips-dev/ImpactGuard/releases/latest) · [Installation and updates](https://github.com/alexphillips-dev/ImpactGuard/wiki/Installation-and-Updates)

## Start here

1. In Unraid, open **Plugins → Install Plugin** and paste your channel's URL. Stable is recommended for regular use. [Stable installer](https://raw.githubusercontent.com/alexphillips-dev/ImpactGuard/main/impactguard.plg) · [Dev preview installer](https://raw.githubusercontent.com/alexphillips-dev/ImpactGuard/dev/impactguard.plg)
2. Open **ImpactGuard** in the top navigation. The workspace opens the saved inventory when available and requests one capture on page load.
3. Select a familiar container, VM, share, or pool in **Dependency Map**. Click a component or connector to see its evidence.
4. Use **Findings** to review current issues, or **Planner** to preview an outage or maintenance sequence.

## Choose a guide

| If you want to… | Start here |
| --- | --- |
| See what a component depends on or what depends on it | [Dependency Map](https://github.com/alexphillips-dev/ImpactGuard/wiki/Dependency-Map) |
| Preview a restart, pool outage, disk failure, or replacement | [Maintenance Planner](https://github.com/alexphillips-dev/ImpactGuard/wiki/Maintenance-Planner) |
| See what changed between two saved captures | [History](https://github.com/alexphillips-dev/ImpactGuard/wiki/History) |
| Find confirmed missing workload paths or Docker network assignments | [Findings](https://github.com/alexphillips-dev/ImpactGuard/wiki/Findings) |
| Understand a path, confidence label, or coverage warning | [Evidence and storage](https://github.com/alexphillips-dev/ImpactGuard/wiki/Evidence-and-Storage) |
| Try a realistic maintenance or troubleshooting scenario | [Worked examples](https://github.com/alexphillips-dev/ImpactGuard/wiki/Worked-Examples) |
| Export a map, plan, or support file | [Reports and exports](https://github.com/alexphillips-dev/ImpactGuard/wiki/Reports-and-Exports) |
| Investigate incomplete coverage or report a bug | [Troubleshooting](https://github.com/alexphillips-dev/ImpactGuard/wiki/Troubleshooting) · [Diagnostics and support](https://github.com/alexphillips-dev/ImpactGuard/wiki/Diagnostics-and-Support) |

## Beyond the workspace

- Add the dashboard tile or opt in to storage alerts. [WebGUI and notifications](https://github.com/alexphillips-dev/ImpactGuard/wiki/WebGUI-and-Notifications)
- Document known application dependencies and review backup or restore evidence. [Operator dependencies](https://github.com/alexphillips-dev/ImpactGuard/wiki/Operator-Dependencies) · [Recovery readiness](https://github.com/alexphillips-dev/ImpactGuard/wiki/Recovery-Readiness)
- Review how the collectors, local API, and permissions fit together. [Architecture and integrations](https://github.com/alexphillips-dev/ImpactGuard/wiki/Architecture-and-Integrations) · [Security and privacy](https://github.com/alexphillips-dev/ImpactGuard/wiki/Security-and-Privacy) · [Development and API](https://github.com/alexphillips-dev/ImpactGuard/wiki/Development-and-API)
