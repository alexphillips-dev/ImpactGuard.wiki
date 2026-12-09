# Maintenance Planner

Use **Planner** to preview a container, pool, or disk change against a captured inventory. Each action runs a simulation. Perform maintenance separately through the relevant Unraid controls.

## Preview one change

1. Open **Planner**, review the capture time, and choose a **Resource type** and **Component**.
2. Select a simulation action. The diagram and list show the preview, with affected components, uncertain impact, and preflight checks where available.
3. Select a component or connection to open **Evidence**. Review the reason for the outcome, the dependency path, and the sources used.

| Component | Actions available in Planner |
| --- | --- |
| Docker container | Stop or remove the container. Add a stop first to make the matching start action available. |
| Pool | Take the pool offline. Add an offline step first to make the matching pool return available. |
| Disk | Preview failure, logical removal, or replacement. Add a replacement first to make **Simulate completed rebuild** available. Confirm that the captured topology supports the selected operation. |

## Build and compare plans

1. Choose an action and use **Add step** to commit the draft to the **Plan timeline**. Add up to eight steps.
2. Select a numbered step to view the cumulative outcome through that step. Use **Move up**, **Move down**, or **Remove step** to adjust the order. **Undo** reverses a recent edit. **Reset plan** clears the active plan and its undo history.
3. To compare orders, use **Duplicate as Plan B** and edit the duplicate. Choose **Compare plans**, then use **Compare through** to review a step or the final state. Both plans use the same capture.

For example, add a stop for `media-indexer`, take `fast_pool` offline, bring it online, and try starting the container. Review the stop and restart at their own steps. If the configured network is missing or another container still holds a required host port at the restart step, the plan can show a blocker. Compare an alternate order when timing could release the prerequisite first.

| Step label | Meaning |
| --- | --- |
| **Previewed** | The simulator applied the action to its modeled state. |
| **Blocked** | A dependency or plan-order conflict prevents that step in the simulation. Check whether the blocker comes from the plan sequence or current captured evidence. |
| **Conditional** | The outcome depends on evidence or another prerequisite that the simulation cannot establish. Review the reason before acting. |

## Verify storage before acting

An abrupt disk failure and planned disk removal model different changes. A pool member failure can produce a qualified availability forecast when the layout and health are known. Logical removal of a pool member models a change to the filesystem's membership. Array disk removal models the slot as unavailable after removal. Verify feasibility and available capacity in Unraid. A simulated finish assumes successful rebuild, and the actual rebuild requires its own checks.

**Verified file impact** refers to checked files with verified backing on storage taken offline in the plan. **Verified access retained** refers to checked files with confirmed backing elsewhere. A share can contain unverified entries or files on several devices. Use those results for the checked files, then review the application's other prerequisites. [Evidence and storage](https://github.com/alexphillips-dev/ImpactGuard/wiki/Evidence-and-Storage)

If a supported user-share path in **Evidence** offers **Recheck file placement**, use it to prioritize a bounded placement check. A successful check can create a newer capture. Use **Use latest snapshot** to re-evaluate the plan against it. Remove steps that refer to components absent from the new capture.

Mover activity and storage revalidation can temporarily withhold placement proof. Recheck current coverage after the activity finishes. When the banner announces a new snapshot, the plan stays tied to its original capture until you accept the update.

Use [Reports and exports](https://github.com/alexphillips-dev/ImpactGuard/wiki/Reports-and-Exports) to save the reviewed step and, when available, the A/B comparison. Use [Recovery readiness](https://github.com/alexphillips-dev/ImpactGuard/wiki/Recovery-Readiness) for backup scope and restore validation.
