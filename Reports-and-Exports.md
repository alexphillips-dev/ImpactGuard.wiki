# Reports and exports

ImpactGuard can save visual reports and analysis results from the browser. Pick the export based on what you need to share.

| Goal | Where to go | Output |
| --- | --- | --- |
| Document a dependency view or simulated maintenance plan | **Dependency Map** or the map inside **Planner** | Searchable PDF with diagram or list, relationship evidence, and Planner summary when applicable |
| Save the results of one impact scenario for review | **Dependency Map → Potential impact → Download impact report** | JSON or Markdown with impact, coverage, preflight, and recovery information |
| Help diagnose a plugin problem | **Diagnostics → Support file → Download sanitized JSON** | Sanitized aggregate support file |

## Export a PDF

1. Open **Dependency Map**, or set up a scenario in **Planner** and wait for the preview.
2. In **PDF options**, choose the **Diagram scope**.
   - **Current view** uses the visible diagram viewport or the current list. Zooming, panning, and filters can change what appears in the diagram export.
   - **Full filtered map** lays out the entire filtered dependency neighborhood and uses detail pages on larger graphs. System overview exports its displayed results with its own filters.
3. Set **Report privacy** to **Detailed PDF** for local review or **Share-safe PDF** for sharing.
4. Choose **Download PDF** and check the generated file.

A diagram PDF keeps the diagram on its own page and includes relationship evidence with links when available. Planner reports can include the reviewed step, timeline, affected components, blockers, and a Plan A/Plan B comparison. Review the active filter and any stale or pending evidence indication before exporting. [Dependency Map](https://github.com/alexphillips-dev/ImpactGuard/wiki/Dependency-Map) · [Maintenance Planner](https://github.com/alexphillips-dev/ImpactGuard/wiki/Maintenance-Planner)

### PDF privacy

**Detailed PDF** is selected by default. It can contain actual resource names, storage paths, exact observation times, and evidence. **Share-safe PDF** replaces identities with aliases local to the report and uses fixed evidence categories and relative ages. The share-safe report still shows dependency structure, counts, and scenario or plan outcomes. Read the generated file before sharing it.

## Export an impact report

Run **Analyze impact** for the selected component and scenario. Under **Potential impact**, choose **Download JSON** or **Download Markdown**. The report uses the full analyzed result even when a display filter hides items. Downloads start anonymized. Use **Include component names, paths, and raw evidence** only for local or approved private review. A detailed impact report can include sensitive metadata.

For troubleshooting, use the sanitized aggregate support file. It records versions, collector health, capture and request outcomes, and browser workflow categories. [Diagnostics and support](https://github.com/alexphillips-dev/ImpactGuard/wiki/Diagnostics-and-Support) · [Security and privacy](https://github.com/alexphillips-dev/ImpactGuard/wiki/Security-and-Privacy)
