# Recovery readiness

ImpactGuard generates a manual recovery checklist from recorded dependencies. The checklist highlights external prerequisites, an evidence-based restore order, and components whose order needs manual review. Review it in the Potential impact panel. Evaluate an operator-maintained backup catalog with the local CLI.

## Read the readiness result

| Result | Meaning |
| --- | --- |
| `unknown` | Current evidence is missing, stale, incomplete for the selected scope, or fails to match a usable backup record. |
| `backup_present_unverified` | An operator record identifies a recent, readable backup in an independent failure domain. A matching successful restore drill is still needed. |
| `verified_restore` | An operator record identifies a recent, readable, independent backup and a completed successful restore drill for the same artifact digest and scope. |

The WebGUI displays the checklist with unknown readiness. Catalog evaluation runs only for the CLI invocation that reads it. Bring the plan to the actual maintenance window with current inventory, a verified rollback procedure, and the operator who will execute and validate the change. [Maintenance Planner](https://github.com/alexphillips-dev/ImpactGuard/wiki/Maintenance-Planner) · [Recovery implementation](https://github.com/alexphillips-dev/ImpactGuard/blob/main/internal/recovery/recovery.go)

## Try the CLI with synthetic data

From the repository checkout, run the recovery command against the bundled fixture.

~~~sh
go run ./cmd/impactguard recovery \
  -fixture fixtures/homelab.json \
  -node pool:cache_apps \
  -scenario failure
~~~

The fixture demonstrates the checklist and returns `unknown` readiness. The response includes the selected component, `scope_id`, `restore_order` and `unresolved_order` lists, `external_prerequisites`, evidence coverage, and the basis for the result. Treat inferred dependencies and cycles as items for operator review. [Development and API](https://github.com/alexphillips-dev/ImpactGuard/wiki/Development-and-API)

## Evaluate a local catalog

1. Capture current inventory and run `recovery` for the selected component to obtain its scope ID. The packaged executable is `/usr/local/libexec/impactguard/impactguard`. An authorized administrator can supply `/run/impactguard/snapshot.json` as `-fixture` on Unraid.
2. Record evidence in a private JSON file. Use the exact `scope_id`, the SHA-256 digest of the backup artifact, and RFC 3339 times for the backup and its readability check. Record whether the backup's location has an independent failure domain.
3. When a test restore has actually passed, include the drill's exact scope ID, artifact digest, completion time, and a description of what you validated.
4. Run the same `recovery` command with `-catalog /path/to/private-backup-evidence.json` to evaluate those records.

This sample shows the format with illustrative values. Omit `restore_drill` until you have a real result to record.

~~~json
{
  "schema_version": "1.0",
  "records": [
    {
      "scope_id": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
      "artifact_sha256": "abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789",
      "backup_at": "2026-12-08T17:00:00Z",
      "readable_at": "2026-12-08T17:20:00Z",
      "independent_failure_domain": true,
      "restore_drill": {
        "scope_id": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
        "artifact_sha256": "abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789",
        "completed_at": "2026-12-08T18:00:00Z",
        "result": "passed",
        "validation": "The restored fixture service opened its database and returned the expected sample records."
      }
    }
  ]
}
~~~

ImpactGuard evaluates operator records against the selected snapshot. The capture and relevant source observations must be current, the affected scope must be complete, and backups older than 30 days leave readiness unknown. The scope incorporates observed workload and storage relationships and can change when Docker mount or network settings change. For a VM whose live and next-start mappings differ, the expected drill scope includes the relevant saved disk or network definition. Reassess the scope and run a new drill when the recorded configuration changes. [Recovery catalog design](https://github.com/alexphillips-dev/ImpactGuard/blob/main/docs/phases/PHASE_4_RECOVERY.md)

## Use the checklist during maintenance

- **Before** the change, match the intended component to its current dependencies and verify the backup location and rollback checkpoint.
- **During** the change, follow the Unraid procedure for the actual storage layout and hardware. Treat unresolved prerequisites as items to settle before proceeding.
- **After** the change, validate workload configuration, storage access, and service behavior. Compare two captures in History to review recorded configuration changes.

A successful drill establishes evidence for its tested artifact and scope. Maintain separate verification for the actual production restoration. [Worked examples](https://github.com/alexphillips-dev/ImpactGuard/wiki/Worked-Examples) · [History](https://github.com/alexphillips-dev/ImpactGuard/wiki/History)
