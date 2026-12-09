# Dependency Map

Use **Dependency Map** to trace a resource's prerequisites and see which workloads might depend on it. The map uses the current inventory capture. When the workspace first opens, wait for the automatic capture or use **Refresh** to request another.

## Find and inspect a component

1. Use **Find component** to narrow the list by name or type. Use **Resource type** to limit the list to containers, pools, disks, shares, or another captured resource type.
2. Choose the **Component**. The graph centers on that component's relationships.
3. Select a card, arrow, or relationship row to open its **Evidence**. Use **Focus component** to make a related component the center of the map.

An arrow points from a dependent to its prerequisite. For example, if a container mounts a storage path, the arrow points from the container to the path. Follow the arrows toward the storage path, share, or pool the container relies on. To see who relies on the selected component, look at its dependents.

| View | Use it to |
| --- | --- |
| **Diagram** | Follow connections, read the legend, and inspect individual cards and arrows. |
| **List** | Read prerequisites and dependents in direct and indirect groups. Select a row to open its evidence. |
| **System overview** | Browse captured inventory by type and search across it. Each row shows direct prerequisite and dependent counts. Select a row to open that component in the map. |

In **Diagram**, scroll over the canvas to zoom, drag empty space to pan, and drag a card to reposition it. **Fit** frames the displayed map. With keyboard focus on the canvas, use arrow keys to pan. With focus on a card, arrow keys move that card. Choose a legend item to highlight the matching connections and choose it again to clear the highlight.

## Read the evidence

Start with the selected component's details, relationship direction, source, and observation time. **Observed** identifies a relationship backed by collected evidence. **Inferred** identifies a possible relationship supported by an indirect observation. Stale observations describe a previous state. Follow the source coverage notes when deciding how much weight to give a result.

A Docker network can group multiple kinds of connection on one link. The evidence identifies a live attachment, a configured assignment, a saved template association, or an unconfirmed reference. Containers attached to the same network each depend on that network.

**Confidence** and **Relationship** narrow the displayed connections. **Hide results** trims Diagram, List, and affected-component rows by resource type and confidence. Full impact totals and impact report downloads still account for hidden rows. For graph PDFs, **Full filtered map** follows the map's filters. [Reports and exports](https://github.com/alexphillips-dev/ImpactGuard/wiki/Reports-and-Exports)

## Analyze a potential impact

1. Select the component that would change and choose a **Scenario**. The available scenarios depend on the resource type.
2. Click **Analyze impact**. Read the scenario's coverage and assumptions beside the affected counts.
3. In **Affected components**, choose **Trace on map** to highlight a dependency path. Review the preflight checks, recovery checklist, and coverage warnings shown in the report.

For example, select a pool and run **Unexpected failure / outage**. A container linked through an observed physical path gives you a specific dependency to review. An inferred path through a user share may still have multiple backing locations. Check the selected path and its evidence before treating the pool as the only backing location.

The risk indicator summarizes the scenario evidence and blockers. Its score is a heuristic. A report with zero affected components can still have partial or unknown coverage. For an ordered change, open [Maintenance Planner](https://github.com/alexphillips-dev/ImpactGuard/wiki/Maintenance-Planner). For current confirmed missing dependencies, open [Findings](https://github.com/alexphillips-dev/ImpactGuard/wiki/Findings).

See [Evidence and storage](https://github.com/alexphillips-dev/ImpactGuard/wiki/Evidence-and-Storage) for physical path resolution, share backing, and collector status.
