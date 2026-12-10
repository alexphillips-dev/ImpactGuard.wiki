# Operator dependencies

Use a local dependency catalog to capture application relationships you have reviewed. Each declaration produces an **inferred** edge with **Operator declaration** evidence. This is useful when a container uses another application's API or a proxy sends traffic to an upstream. Containers can share a network while providing independent services.

## Declare a relationship

1. Open a private root editor on Unraid and create `/boot/config/plugins/impactguard/dependencies.json`.
2. Use the exact case-sensitive names from Unraid's **Docker** tab. The `from` container depends on the `to` container.
3. In ImpactGuard, select **Refresh**. Choose the prerequisite in **Dependency Map**, then select the relationship to inspect its evidence.

This example uses synthetic container names.

~~~json
{
  "version": 1,
  "dependencies": [
    {"from": "example-gallery", "to": "example-database", "relation": "requires"},
    {"from": "example-proxy", "to": "example-gallery", "relation": "routes_to"}
  ]
}
~~~

Use `requires` for an application prerequisite and `routes_to` when a proxy depends on its upstream. Each entry needs two different, uniquely named installed containers. The version 1 catalog accepts up to 256 distinct entries and 64 KiB. Keep the directory and input files root-owned, with write permissions reserved for the owner. The collector opens regular files in the fixed plugin directory. When changing a file, validate the proposed JSON and replace it using a same-directory rename. [Catalog format and matching rules](https://github.com/alexphillips-dev/ImpactGuard/blob/main/docs/integrations/OPERATOR_DEPENDENCIES.md)

## Add reviewed Caddy routes

Put a reviewed JSON excerpt in a separate regular file in the same boot-config directory, for example `caddy-routes.json`. Set the Caddy container's exact name and the JSON basename in the catalog. Manual entries and Caddy imports can be used together.

~~~json
{
  "version": 1,
  "dependencies": [],
  "caddy": {"container": "example-proxy", "file": "caddy-routes.json"}
}
~~~

Example `caddy-routes.json` content.

~~~json
{
  "apps": {
    "http": {
      "servers": {
        "example": {
          "routes": [
            {
              "handle": [
                {"handler": "reverse_proxy", "upstreams": [{"dial": "example-gallery:8080"}]}
              ]
            }
          ]
        }
      }
    }
  }
}
~~~

Caddy matching uses a static internal container name and numeric port. The proxy needs one active user-defined Docker network, and the upstream needs an observed active attachment to that same network. Caddy names match case-insensitively and allow a trailing DNS dot. Dynamic upstreams, external targets, IP addresses, ambiguous names, and unverified network scope can leave coverage partial. A matched route remains inferred and carries **Caddy route configuration** evidence. Keep a reviewed copy containing only the necessary route information. [Caddy matching implementation](https://github.com/alexphillips-dev/ImpactGuard/blob/main/internal/collector/operator_caddy.go)

## Review and maintain the catalog

Check **Diagnostics → Data coverage → Operator dependencies** when a declaration is missing. Current complete Docker inventory is required to match names. Review the catalog after renaming containers or changing reviewed Caddy routes. An invalid catalog contributes unavailable coverage, and unmatched entries can leave coverage partial while other matched relationships remain visible.

Keep URLs, credentials, and private notes out of both files. To clear manual entries, set `dependencies` to an empty array and refresh. To stop the Caddy import, remove the optional `caddy` member and refresh. [Dependency Map](https://github.com/alexphillips-dev/ImpactGuard/wiki/Dependency-Map) · [Evidence and storage](https://github.com/alexphillips-dev/ImpactGuard/wiki/Evidence-and-Storage)
