# Development and API

The Go engine can run against a synthetic fixture on a development machine. The installed Unraid package uses the native authenticated WebGUI bridge. The two modes share the graph and analysis contracts.

## Run the demo locally

From the project checkout, run these commands. The fixture contains synthetic components and paths.

~~~sh
go run ./cmd/impactguard validate -fixture fixtures/homelab.json
go run ./cmd/impactguard serve -fixture fixtures/homelab.json
~~~

Open `http://127.0.0.1:8787` on the development machine. The loopback listener uses a single loaded graph for the lifetime of the process. Native capture, activity, and the boot-local History tab belong to the Unraid adapter.

You can also get a JSON impact report without running the browser.

~~~sh
go run ./cmd/impactguard analyze -fixture fixtures/homelab.json -node pool:cache_apps -scenario failure
~~~

Use synthetic fixtures for contributions. A local capture, analysis, or history diff can contain private inventory. The development build also provides `collect-docker` for an explicit local Docker metadata experiment. See [contributing](https://github.com/alexphillips-dev/ImpactGuard/blob/dev/CONTRIBUTING.md) and [security and privacy](https://github.com/alexphillips-dev/ImpactGuard/wiki/Security-and-Privacy).

## Standalone API

| GET route | Purpose |
| --- | --- |
| `/api/v1/health` | Runtime mode and read-only status. |
| `/api/v1/status` | Capture ID, freshness, counts, and collector coverage. |
| `/api/v1/graph` | The full normalized graph for the loaded capture. |
| `/api/v1/components` | Paged components with an optional exact kind filter. |
| `/api/v1/impact` | Scenario evidence, affected components, preflight findings, and a manual checklist. |
| `/api/v1/planner` | A quick action or an ordered simulation on the selected capture. |
| `/api/v1/diagnostics` | An allowlisted diagnostic summary. |

Use the capture ID from `status` as Planner's `snapshot` parameter. A mismatched ID returns HTTP 409. An ordered plan accepts a JSON array of up to eight steps and the zero-based step to display. Route and parameter contracts, response fields, and planned endpoints are listed separately in the [API contract](https://github.com/alexphillips-dev/ImpactGuard/blob/dev/docs/architecture/API_CONTRACT.md).

~~~sh
curl -fsS http://127.0.0.1:8787/api/v1/status
curl -fsS --get 'http://127.0.0.1:8787/api/v1/impact' \
  --data-urlencode 'node=pool:cache_apps' \
  --data-urlencode 'scenario=failure'
~~~

Graph schema version `1.0` uses typed nodes and directed edges. Each edge points from a dependent to its prerequisite. IDs are case-sensitive and the graph API returns canonical JSON. The snapshot ID is the SHA-256 digest of those bytes. Both graph import and the normalized graph have a 10 MiB limit. [OpenAPI](https://github.com/alexphillips-dev/ImpactGuard/blob/dev/schemas/openapi.yaml) · [Graph schema](https://github.com/alexphillips-dev/ImpactGuard/blob/dev/schemas/graph.schema.json) · [Data model](https://github.com/alexphillips-dev/ImpactGuard/blob/dev/docs/architecture/DATA_MODEL.md)

## Native WebGUI API

The path is `/plugins/impactguard/api.php?route=...` on the Unraid WebGUI origin. Authenticated reads include the core routes plus native activity, history, comparison, and cached container artwork. **Findings** derives its results from the loaded graph. Refresh and Planner file-placement rechecks use separate CSRF-protected POST routes. The bridge admits bounded concurrent reads and directs both capture operations through the supervised native worker. [Native API behavior](https://github.com/alexphillips-dev/ImpactGuard/blob/dev/docs/architecture/API_CONTRACT.md)

## Local CLI history

The packaged CLI is located at `/usr/local/libexec/impactguard/impactguard` on Unraid. Its `history list` and `history diff -before <id> -after <id>` subcommands default to the boot-local history directory. For a development experiment with a separate private directory, use an explicit, trusted absolute path for every command.

~~~sh
workspace=$(mktemp -d)
go run ./cmd/impactguard history init -dir "$workspace/history"
go run ./cmd/impactguard history save -dir "$workspace/history" -fixture fixtures/homelab.json
go run ./cmd/impactguard history list -dir "$workspace/history"
~~~

Use two IDs from the listing for a comparison. The private store has bounded retention and checks the snapshot digest on load. [History guide](https://github.com/alexphillips-dev/ImpactGuard/wiki/History) · [Recovery CLI](https://github.com/alexphillips-dev/ImpactGuard/wiki/Recovery-Readiness)

## Verify a change

The Go module declares Go 1.23.0. Use Node 24 for the browser and localization checks. CI validates Go, race tests, schemas, Chromium workflows, and native PHP and installer fixtures. The current Unraid package builder pins Go 1.26.12.

~~~sh
bash scripts/check.sh
go test -race ./...
bash scripts/smoke.sh
node scripts/localize.mjs --check
node --test tests/browser/explorer.test.mjs tests/browser/findings.test.mjs
~~~

Native browser and packaging tests require the tools described by the repository CI and package guide. Use a disposable environment for lifecycle tests. Keep real host data out of fixtures and test output. Preview release versions, embedded notes, checksums, and publication verification are covered by the development package guide. [CI workflow](https://github.com/alexphillips-dev/ImpactGuard/blob/dev/.github/workflows/ci.yml) · [Package workflow](https://github.com/alexphillips-dev/ImpactGuard/blob/dev/docs/integrations/UNRAID_DEV_PACKAGE.md) · [Test plan](https://github.com/alexphillips-dev/ImpactGuard/blob/dev/docs/testing/TEST_PLAN.md)
