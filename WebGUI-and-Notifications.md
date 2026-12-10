# WebGUI and notifications

Open **ImpactGuard** in Unraid's main navigation. The same workspace opens from the plugin's launch link. A saved `/Settings/ImpactGuard` bookmark provides a link to the new location.

## Themes, language, and controls

- The workspace follows Unraid's active **Black**, **White**, **Azure**, or **Gray** theme. The standalone demo uses the browser's color preference.
- The workspace follows the Unraid WebGUI language. The preview bundles 42 catalogs, including right-to-left presentation for Arabic, Hebrew, and Persian.
- The workspace tabs support arrow keys. The Dependency Map offers a keyboard-accessible diagram and a list view for reviewing the same relationships.
- When ImpactGuard detects active Aurora enhancements, it hides the redundant heading injected by that theme on the ImpactGuard page.

See the [locale registry](https://github.com/alexphillips-dev/ImpactGuard/blob/main/internal/server/static/locales/manifest.json) and [Dependency Map](https://github.com/alexphillips-dev/ImpactGuard/wiki/Dependency-Map).

## Dashboard tile

In the Unraid **Dashboard**, use the dashboard content manager to show the **ImpactGuard** tile. It displays the saved capture's freshness, component and dependency counts, and sources that need review. Its link opens the main workspace. If the tile is waiting for a snapshot, open ImpactGuard to initiate its automatic capture. [Native dashboard source](https://github.com/alexphillips-dev/ImpactGuard/blob/main/integrations/unraid7/web/ImpactGuardDashboard.page)

## Automatic refresh

Opening the workspace requests one automatic capture. The **Refresh** button requests another when needed. The native watcher can also request a capture after relevant workload, configuration, or storage changes. During ordinary navigation, the workspace can use a saved capture while an update is in progress.

Mover activity can temporarily require storage revalidation. The activity banner tracks ongoing work, and individual storage findings or Planner forecasts return as current evidence becomes available. See [Evidence and storage](https://github.com/alexphillips-dev/ImpactGuard/wiki/Evidence-and-Storage) and [Troubleshooting](https://github.com/alexphillips-dev/ImpactGuard/wiki/Troubleshooting).

## Optional native alerts

ImpactGuard's native alerts are opt-in. To enable them, create `/boot/config/plugins/impactguard/notifications.cfg` with this line.

~~~ini
enabled=yes
~~~

Unraid's notification settings control delivery. Alerts use fixed summaries for newly observed storage conditions such as a degraded pool, an array slot using parity emulation, a missing path, or a mount that needs verification. They link back to ImpactGuard for local details. Remove the `enabled=yes` setting to turn off ImpactGuard alerts. The configuration is preserved during plugin removal. [Native activity and alert behavior](https://github.com/alexphillips-dev/ImpactGuard/blob/main/docs/integrations/UNRAID_NATIVE_ACTIVITY.md)
