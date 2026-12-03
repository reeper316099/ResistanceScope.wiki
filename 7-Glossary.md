# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](https://github.com/reeper316099/ResistanceScope/blob/main/CHANGELOG.md)
- [DATA-SOURCES.md](https://github.com/reeper316099/ResistanceScope/blob/main/DATA-SOURCES.md)
- [INTERVIEW.md](https://github.com/reeper316099/ResistanceScope/blob/main/INTERVIEW.md)
- [README.md](https://github.com/reeper316099/ResistanceScope/blob/main/README.md)
- [docs/go-port/README.md](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/README.md)
- [docs/go-port/phase-6.md](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/phase-6.md)
- [docs/go-port/screenshots/drugclass-light.png](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/screenshots/drugclass-light.png)
- [docs/go-port/screenshots/gene-light.png](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/screenshots/gene-light.png)
- [docs/licenses/unicode-license-v3.txt](https://github.com/reeper316099/ResistanceScope/blob/main/docs/licenses/unicode-license-v3.txt)
- [go/cmd/bench/main.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/cmd/bench/main.go)
- [go/core/geneview.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/geneview.go)
- [go/core/geneview_test.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/geneview_test.go)
- [go/core/organismview.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/organismview.go)
- [go/core/organismview_test.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/organismview_test.go)
- [go/frontend/web/charts/sparkline.js](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web/charts/sparkline.js)
- [go/frontend/web/views/organism.js](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web/views/organism.js)
- [go/shell/api.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/api.go)

</details>



## Purpose and Scope

This wiki page provides formal definitions for domain-specific concepts, statistical metrics, architectural patterns, and internal codebase symbols used throughout ResistanceScope. It links natural language descriptions to their corresponding code entities in the Go core engine [go/core](https://github.com/reeper316099/ResistanceScope/blob/main/go/core), the Wails shell API [go/shell/api.go:85-92](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/api.go#L85-L92), the Python data pipeline [pipeline](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline), and the vanilla JavaScript web frontend [go/frontend/web](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web).

---

## 1. Domain and Statistical Concepts

This section covers core bacteriological concepts, data structures, and statistical calculation markers implemented in the Go backend.

| Term / Concept | Definition & Domain Context | Codebase Entity & Pointer |
| :--- | :--- | :--- |
| **Isolate** | A sequenced bacterial genome specimen derived from a sample in public databases. Percentages represent shares of sequenced isolates rather than true population prevalence [README.md:9-11](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L9-L11). | `IsolateCount` in [go/core/types.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/types.go) |
| **Taxon ID** | Numeric identifier assigned by NCBI Taxonomy to classify bacterial species (e.g., Taxon ID `1280` for *Escherichia coli*) [go/frontend/web/views/organism.js:46-52](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web/views/organism.js#L46-L52). | `TaxonID` int in [go/core/types.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/types.go) |
| **Scope Core / All** | A filtering mode controlling whether intrinsic housekeeping genes are included. `ScopeCore` restricts analysis to acquired resistance genes, while `ScopeAll` includes intrinsic resistance genes like efflux pumps [go/shell/api.go:124-130](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/api.go#L124-L130). | `GeneScope`, `ScopeCore`, `ScopeAll` in [go/core/types.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/types.go) |
| **Intrinsic Gene** | A gene naturally present in most members of a species (assigned the `plus` scope category), which provides baseline physiology rather than acquired resistance [go/core/geneview.go:98-100](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/geneview.go#L98-L100). | `Scope == "plus"` in [go/core/types.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/types.go) |
| **Shard** | An individual compressed JSON data file corresponding to a specific bacterial taxon, containing isolate metadata, counts, and geographic distributions [README.md:50-51](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L50-L51). | `Shard` struct in [go/core/store.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/store.go) |
| **Estimate** | A computed statistical object wrapping an absolute count ($K$), sample size ($N$), percentage share, and a confidence flag [go/core/stats.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/stats.go). | `Estimate` struct in [go/core/stats.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/stats.go) |
| **Wilson CI** | The 95% Wilson score confidence interval used for proportions, providing robust interval estimation even with small sample sizes [README.md:28-31](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L28-L31). | `WilsonCI()` function in [go/core/stats.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/stats.go) |
| **FlagLow / FlagHidden** | Confidence thresholds determining visual representation. `FlagLow` marks sample sizes $N < 30$ with hatched/hollow styling; `FlagHidden` suppresses percentages entirely when $N < 5$ [CHANGELOG.md:37-39](https://github.com/reeper316099/ResistanceScope/blob/main/CHANGELOG.md#L37-L39). | `ConfidenceFlag`, `FlagLow`, `FlagHidden` in [go/core/stats.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/stats.go) |
| **DataVersion** | A semantic version string indicating the release date/version of the embedded underlying dataset (e.g., `2026.11.05`) [README.md:24-25](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L24-L25). | `DataVersion` in [go/shell/api.go:137-137](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/api.go#L137) |

### Natural Language to Code: Statistical Pipeline

```mermaid
graph TD
    sub5["NaturalLanguageSpace: RawIsolates"] -->|ParsePipeline| sub6["CodeSpace: core.Shard"]
    sub6 -->|AggregateQuery| sub7["CodeSpace: core.Estimate"]
    sub7 -->|WilsonCalculation| sub8["CodeSpace: core.WilsonCI"]
    sub8 -->|ThresholdCheck| sub9["CodeSpace: core.ConfidenceFlag"]
    sub9 -->|FlagLow / FlagHidden| sub10["CodeSpace: ui.RenderEstimate"]
```
*Sources: [go/core/stats.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/stats.go), [go/core/store.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/store.go), [README.md:28-31](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L28-L31)*

---

## 2. Architecture and Codebase Symbols

This section defines architectural components, IPC bridges, and frontend state containers.

| Term / Symbol | Definition & Implementation Context | Codebase Entity & Pointer |
| :--- | :--- | :--- |
| **Wails** | The Go framework used to build the desktop application, binding native window management (`WKWebView`, `WebView2`, `WebKitGTK`) directly to Go backend methods without running Node.js at runtime [docs/go-port/README.md:6-7](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/README.md#L6-L7). | Wails v2 integration in [go/main.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/main.go) |
| **Api** | The single entry point exposed to the web frontend via IPC. Methods are strictly restricted by an allowlist and re-validate all incoming arguments [go/shell/api.go:83-92](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/api.go#L83-L92). | `Api` struct in [go/shell/api.go:85-92](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/api.go#L85-L92) |
| **SelectionStore** | A reactive frontend state management helper that tracks active selections (such as the currently selected gene or organism) across UI components [go/frontend/web/views/organism.js:13-19](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web/views/organism.js#L13-L19). | `SelectionStore` class in [go/frontend/web/selection.js](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web/selection.js) |
| **Sparkline** | A compact inline SVG trend visualization rendered inside table rows, omitting low-confidence markers or rendering gaps for missing years [go/frontend/web/charts/sparkline.js:9-33](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web/charts/sparkline.js#L9-L33). | `createSparkline()` in [go/frontend/web/charts/sparkline.js](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web/charts/sparkline.js) |
| **Performance Marks** | High-resolution performance timestamps recorded using `performance.mark()` to benchmark application startup and view switching (`rs-shell-ready`, `rs-overview-ready`, `rs-organism-ready`) [docs/go-port/README.md:12-13](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/README.md#L12-L13). | `bench/main.go` metrics in [go/cmd/bench/main.go:1-8](https://github.com/reeper316099/ResistanceScope/blob/main/go/cmd/bench/main.go#L1-L8) |
| **Manifest / Index** | Central administrative JSON documents (`manifest.json` and `index.json`) that govern global dataset metadata, organism availability, checksums, and global thresholds [README.md:50-51](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L50-L51). | `Manifest` and `Index` structs in [go/core/types.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/types.go) |
| **AMRFinderPlus** | The NCBI bioinformatics tool and reference gene catalog used by the data pipeline to identify resistance genes in genomic sequences [README.md:75-77](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L75-L77). | Python pipeline steps in [pipeline/parse_catalog.py](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/parse_catalog.py) |
| **NCBI Pathogen Detection** | The public genomic repository and database tracking foodborne and clinical bacterial pathogen sequences [README.md:6-7](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L6-L7). | Pipeline download logic in [pipeline/download.py](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/download.py) |

### Natural Language to Code: Application Shell and IPC Bridge

```mermaid
graph TD
    nlp1["NaturalLanguageSpace: UserClicksOrganism"] -->|DOMEvent| code1["CodeSpace: createOrganismView"]
    code1 -->|RPCInvoke| code2["CodeSpace: shell.Api.OrganismView"]
    code2 -->|QueryStore| code3["CodeSpace: core.Store"]
    code3 -->|ReturnModel| code4["CodeSpace: core.OrganismView"]
    code4 -->|DOMRender| nlp2["NaturalLanguageSpace: OrganismPanelUpdated"]
```
*Sources: [go/shell/api.go:113-114](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/api.go#L113-L114), [go/frontend/web/views/organism.js:17-30](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web/views/organism.js#L17-L30)*

---

## 3. Data Pipeline and Shard Terminology

The pipeline translates massive raw NCBI files into structured JSON assets [README.md:6-7](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L6-L7). Below are the key structural components:

| Pipeline Term | Description | Source Pointer |
| :--- | :--- | :--- |
| **sync-data.sh** | Shell script responsible for copying validated JSON output from `data/` into the Go embedding directory before compilation [README.md:57-57](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L57). | [go/scripts/sync-data.sh](https://github.com/reeper316099/ResistanceScope/blob/main/go/scripts/sync-data.sh) |
| **refresh-data.yml** | Monthly automated GitHub Actions workflow that executes the Python data pipeline, rebuilds JSON datasets, and submits a pull request [README.md:70-71](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L70-L71). | [.github/workflows/refresh-data.yml](https://github.com/reeper316099/ResistanceScope/blob/main/.github/workflows/refresh-data.yml) |
| **CsvMeta** | Shared metadata header attached to CSV exports, containing dataset build timestamps and version numbers [go/shell/api.go:132-138](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/api.go#L132-L138). | `CsvMeta` struct in [go/core/types.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/types.go) |

---
*Sources: [README.md](https://github.com/reeper316099/ResistanceScope/blob/main/README.md), [docs/go-port/README.md](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/README.md), [go/core/stats.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/stats.go), [go/core/types.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/types.go), [go/shell/api.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/api.go)*
