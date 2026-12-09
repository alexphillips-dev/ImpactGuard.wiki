# History

Use **History** to see how configuration and dependencies changed between saved captures. After an unexpected change, it can show which mount, network assignment, pool member, or other tracked configuration changed during the comparison window.

## Compare captures

1. Open **History** in the Unraid WebGUI. With two or more saved captures, the first visit automatically compares the latest pair.
2. In **Saved captures**, choose the newer capture you want to review. The next older capture becomes its baseline. To compare across a wider interval, choose a different earlier **Baseline capture**. The oldest entry is **Baseline only**.
3. Select an **Added**, **Removed**, or **Changed** row. Results are grouped by component. Expand a row to view its **Before** and **After** details.
4. Choose **Open in Dependency Map** or **Preview in Planner** when a supported current component is available. The links use the current workspace inventory. The change row continues to describe the two chosen captures.

If only one capture is saved, wait for the next successful capture or request **Refresh** in ImpactGuard. **Reload captures** refreshes the list of saved snapshots. Review each capture's time and coverage before reading the differences.

## Read a change in context

| Example change | What to inspect |
| --- | --- |
| A container mount changes from writable to read-only | Expand the relationship and compare the Docker mount access labels and observation times. |
| A share changes its primary pool assignment | Expand the component change and compare the available before-and-after settings. |
| A Docker network relationship is removed | Review the relationship confidence and the sources that establish the removal. |
| Some removals could not be confirmed | Collection was incomplete or the captures offered different evidence scopes. Review the warnings and get a fresh capture if needed. |

History compares recorded configuration and relationships in two captures. Use the two timestamps to bracket the change and correlate the interval with your maintenance notes or system events. Use **Diagnostics** for current collector state and **Findings** for currently confirmed missing dependencies.

When coverage changes, an absent item may be withheld from the **Removed** count. This can happen when a VM's current and saved definition views are incompatible. A large comparison can also show a limited set of rows while keeping the full detected totals. [Evidence and storage](https://github.com/alexphillips-dev/ImpactGuard/wiki/Evidence-and-Storage)

## Retention and missing captures

The WebGUI keeps a bounded set of captures from the current boot under `/run/impactguard/history`. It retains up to 24 captures within a 32 MiB budget. Reboot starts a new history, and saving new captures can evict older ones. A refresh can succeed even if saving the history copy fails. If the selected capture is gone, use **Reload captures** and pick a pair that is available.

History displays local component names and sometimes paths. Review what is visible before sharing a screenshot. Use the sanitized support export for history issues. [Diagnostics and support](https://github.com/alexphillips-dev/ImpactGuard/wiki/Diagnostics-and-Support)

For the optional CLI history store, see [Development and API](https://github.com/alexphillips-dev/ImpactGuard/wiki/Development-and-API).
