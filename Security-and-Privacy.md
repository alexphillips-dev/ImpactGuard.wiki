# Security and privacy

ImpactGuard reads host configuration and metadata to explain dependencies. Planner actions and recovery checklists are previews for an operator. Installing or updating ImpactGuard changes its own package and files. A capture writes its snapshot, history, and diagnostics to the plugin's private runtime directory.

## What is private

| Surface | What to expect |
| --- | --- |
| Authenticated WebGUI | The map, relationship evidence, Findings, and History can display local names, paths, network settings, evidence timestamps, and status. |
| Native snapshot and history | Capture data lives under `/run/impactguard` for the current boot. The native runtime uses root-owned private directories and files. Treat a copied snapshot as sensitive inventory. |
| Diagnostics support JSON | A sanitized, allowlisted summary of versions, collector results, counts, evidence age bands, and recent workflow categories. It omits local component names, paths, stable IDs, exact observation timestamps, credentials, raw logs, and command output. |
| Reports | **Detailed PDF** can contain private topology. **Share-safe PDF** replaces identities with report-local aliases and retains relationship structure. Potential impact JSON and Markdown open with redaction enabled and offer an explicit local-detail option. |
| CLI and screenshots | Local developer and admin output can contain the graph or exact system settings. Review and redact these before sharing. |

Start a support report with the sanitized JSON. Review any screenshots, PDFs, or excerpts before posting. Use a private channel to report a security concern to the repository owner. [Diagnostics and support](https://github.com/alexphillips-dev/ImpactGuard/wiki/Diagnostics-and-Support) · [Reports and exports](https://github.com/alexphillips-dev/ImpactGuard/wiki/Reports-and-Exports) · [Security policy](https://github.com/alexphillips-dev/ImpactGuard/blob/dev/SECURITY.md)

## Host and WebGUI trust boundaries

- The native gateway checks the existing Unraid WebGUI session. A native **Refresh** or Planner path recheck also requires Unraid's form CSRF verification.
- Requests invoke fixed local operations. Unprivileged analysis workers receive bounded snapshot inputs. The native collector has a separate, privileged supervision path.
- Native reader brokers use private PID and mount namespaces, a read-only filesystem view, and restricted device and syscall access. Unavailable isolation yields unavailable source evidence.
- Docker metadata and event queries use a local Unix socket. The Docker socket itself grants broad authority, so the native collection path and its trusted tools matter to host security. Libvirt inventory uses a read-only connection.
- The native workspace uses packaged assets and same-origin endpoints. The standalone developer viewer binds to loopback and should be used with synthetic or private data on a trusted machine.

Graph metadata can reveal private topology even though collection is limited to allowed fields. ImpactGuard's primary collectors exclude Docker environment values, registry authentication, guest data, and file contents. Keep optional GraphQL keys, operator configuration, and backup evidence on the host or a private operator workstation. [Threat model](https://github.com/alexphillips-dev/ImpactGuard/blob/dev/docs/security/THREAT_MODEL.md) · [Architecture and integrations](https://github.com/alexphillips-dev/ImpactGuard/wiki/Architecture-and-Integrations)

## Package integrity

Use the project's official manifest and archive. The stock dev preview validates SHA-256 package bytes during installation. The independent signed-package workflow can additionally verify the manifest and archive signatures against a trust key provisioned separately by an operator. Signed-package enrollments, key rotation, and rollback handling are documented for maintainers. [Installation and updates](https://github.com/alexphillips-dev/ImpactGuard/wiki/Installation-and-Updates) · [Package verification and signing](https://github.com/alexphillips-dev/ImpactGuard/blob/dev/docs/integrations/UNRAID_DEV_PACKAGE.md)
