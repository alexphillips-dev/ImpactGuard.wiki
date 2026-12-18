# Installation and updates

ImpactGuard supports x86-64 Unraid **7.2.9 and later in the 7.2 series** and stable point releases in the **7.3 and 7.4 series**. The stable release page lists the installer, package, and checksum. [Latest stable release](https://github.com/alexphillips-dev/ImpactGuard/releases/latest) · [Compatibility notes](https://github.com/alexphillips-dev/ImpactGuard/blob/main/docs/integrations/UNRAID_COMPATIBILITY.md) · [Package verification](https://github.com/alexphillips-dev/ImpactGuard/blob/main/docs/integrations/UNRAID_DEV_PACKAGE.md)

## Install from the Unraid WebGUI

Open **Plugins → Install Plugin**, paste the URL for your chosen channel, and install.

### Stable release · `main`

Recommended for regular use. [Stable installer](https://raw.githubusercontent.com/alexphillips-dev/ImpactGuard/main/impactguard.plg)

```text
https://raw.githubusercontent.com/alexphillips-dev/ImpactGuard/main/impactguard.plg
```

### Dev preview · `dev`

Use the preview to test changes before they reach stable. [Dev installer](https://raw.githubusercontent.com/alexphillips-dev/ImpactGuard/dev/impactguard.plg) · [Dev changelog](https://github.com/alexphillips-dev/ImpactGuard/blob/dev/CHANGELOG.md)

```text
https://raw.githubusercontent.com/alexphillips-dev/ImpactGuard/dev/impactguard.plg
```

### Open ImpactGuard

1. Open **ImpactGuard** from Unraid's main navigation. The first inventory capture starts automatically. If you use an older `/Settings/ImpactGuard` bookmark, follow its link to the current page at `/ImpactGuard`.
2. Open **Diagnostics** and check **System summary** and **Data coverage**. A disabled or unavailable source can limit the current inventory. Use the collector reason to decide what to check. [Diagnostics and support](https://github.com/alexphillips-dev/ImpactGuard/wiki/Diagnostics-and-Support)

The Dependency Map opens first. Select a component and inspect the source and age of its connections, then use **Planner** to preview a change. **History** becomes useful once two captures from the current boot are available. The optional Unraid Dashboard tile can be added from the Dashboard content manager and reads the existing capture summary. [Dependency Map](https://github.com/alexphillips-dev/ImpactGuard/wiki/Dependency-Map) · [Maintenance Planner](https://github.com/alexphillips-dev/ImpactGuard/wiki/Maintenance-Planner) · [History](https://github.com/alexphillips-dev/ImpactGuard/wiki/History)

## Update ImpactGuard

1. Open **Plugins → Check for Updates** and select the ImpactGuard update.
2. Confirm the installed version in **Plugins** or **ImpactGuard → Diagnostics → System summary**.
3. Hard-refresh the WebGUI and reopen ImpactGuard. Confirm that the tabs load and the capture and source coverage match what you expect.

The stable and dev manifests each pin a versioned archive by SHA-256. The package installer verifies staged bytes, preserves the runtime snapshot during a normal upgrade, and keeps the active archive plus one verified rollback archive when available. If activation fails and a verified predecessor exists, the installer attempts to restore that package and its watcher. A host with an enrolled release key requires a signed package through the separate verified install path. [Changelog](https://github.com/alexphillips-dev/ImpactGuard/blob/main/CHANGELOG.md) · [Package verification and signed installation](https://github.com/alexphillips-dev/ImpactGuard/blob/main/docs/integrations/UNRAID_DEV_PACKAGE.md)

Before the watcher starts, ImpactGuard checks the installation path and tests whether the analysis worker can start without root privileges. This check needs no saved inventory. If it fails, check the installed version and keep any failure code from the plugin log. Leave shared directory and snapshot permissions unchanged. [Analysis worker activation](https://github.com/alexphillips-dev/ImpactGuard/blob/main/docs/integrations/UNRAID_DEV_PACKAGE.md#analysis-worker-activation)

## Switch channels

**Check for Updates** follows the installed channel. Both channels use the same plugin name in Unraid.

To switch, compare the target version with the installed version. If the target is newer, paste that channel's URL into **Plugins → Install Plugin**. For an equal or older target, save any reports you want to keep, remove ImpactGuard, and then install from the target channel. Removing clears boot-local History. [Unraid 7.4.1 version check](https://github.com/unraid/webgui/blob/7.4.1/emhttp/plugins/dynamix.plugin.manager/scripts/plugin#L692-L731)

## Reinstall or remove

Use **Plugins** to remove ImpactGuard. Successful removal clears its owned runtime snapshot and boot-local History along with cached plugin archives. Release trust keys and the opt-in notification configuration stay in the plugin directory. Download any reports or support files you want to keep first.

When removal stops because the package record is missing or the watcher is active with a missing shutdown script, repair with the matching verified package. If the registered manifest disagrees with the installed package record, restore the manifest for the installed version first. For a same-version repair, use a separate verified copy of `impactguard.plg` in a private directory and run `plugin install "$PWD/impactguard.plg" forced` from that directory. Retry removal through the Plugins page after the repair finishes. [Reinstall and removal procedure](https://github.com/alexphillips-dev/ImpactGuard/blob/main/docs/integrations/UNRAID_DEV_PACKAGE.md#removal)

For an installation or update problem, keep the relevant plugin log locally and share only a sanitized excerpt with the exact versions. [Troubleshooting](https://github.com/alexphillips-dev/ImpactGuard/wiki/Troubleshooting) · [Diagnostics and support](https://github.com/alexphillips-dev/ImpactGuard/wiki/Diagnostics-and-Support)
