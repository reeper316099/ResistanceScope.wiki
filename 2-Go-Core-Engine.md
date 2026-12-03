# Go Core Engine

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/go-port/bench/phase1-js-core-bench.log](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/bench/phase1-js-core-bench.log)
- [docs/go-port/phase-1.md](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/phase-1.md)
- [docs/go-port/screenshots/drugclass-light.png](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/screenshots/drugclass-light.png)
- [docs/go-port/screenshots/gene-light.png](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/screenshots/gene-light.png)
- [go/core/contract_test.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/contract_test.go)
- [go/core/export.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/export.go)
- [go/core/export_test.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/export_test.go)
- [go/core/geneview.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/geneview.go)
- [go/core/geneview_test.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/geneview_test.go)
- [go/core/history.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/history.go)
- [go/core/history_test.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/history_test.go)
- [go/core/narrative.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/narrative.go)

</details>



The [go/core](https://github.com/reeper316099/ResistanceScope/blob/main/go/core) package serves as the pure-Go business logic, data persistence, statistics, and view-model computation engine for ResistanceScope [docs/go-port/phase-1.md:1-4](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/phase-1.md#L1-L4). It operates entirely independently of the Wails shell window or UI frameworks, making it fully testable via standard unit tests and contract validations [docs/go-port/phase-1.md:4](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/phase-1.md#L4). 

The package is structured around several modular files handling data loading ([go/core/store.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/store.go)), types and schema validation ([go/core/validate.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/validate.go)), statistical estimation ([go/core/stats.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/stats.go)), data querying ([go/core/queries.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/queries.go)), narrative sentence generation ([go/core/narrative.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/narrative.go)), and view model generation ([go/core/geneview.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/geneview.go)).

```mermaid
graph TD
    DataSpace["EmbeddedJSONData"] -->|"fs.FS Read"| StoreEntity["core.NewStore"]
    StoreEntity -->|"Manifest & Index"| IndexEntity["core.Index"]
    StoreEntity -->|"Shards"| ShardEntity["core.Shard"]
    
    IndexEntity --> QueryEntity["core.GeneAcross / core.TopGenes"]
    ShardEntity --> QueryEntity
    
    QueryEntity --> StatEntity["core.NewEstimate (Wilson CI)"]
    StatEntity --> NarrEntity["core.DescribeGeneShare"]
    
    NarrEntity --> ViewEntity["core.BuildGeneView"]
    ViewEntity --> ExportEntity["core.ToCsv"]
```
*Sources: [go/core/geneview.go:87-154](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/geneview.go#L87-L154), [go/core/stats.go:1-50](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/stats.go#L1-L50), [go/core/store.go:1-40](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/store.go#L1-L40)*

---

## 2.1. Data Store, Schema and Validation

The data layer is responsible for lazy-loading and caching JSON shards embedded via Go's `embed` package (`manifest.json`, `index.json`, and per-organism shards under `organisms/`). 

Validation rules mirror the Python generation pipeline's schema constraints using hand-written Go validation logic (`[go/core/validate.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/validate.go).`) to enforce structural integrity, checksum validation, and isolate count budgets without relying on external schema libraries like Zod [docs/go-port/phase-1.md:8](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/phase-1.md#L8). Contract tests verify that the real `data/` directory passes validation and adheres to strict payload size limits [go/core/contract_test.go:15-62](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/contract_test.go#L15-L62).

For deep technical details on schema structures, embedding strategies, and filesystem abstractions, see [Data Store, Schema and Validation](2.1-Data-Store-Schema-and-Validation).

*Sources: [go/core/contract_test.go:15-62](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/contract_test.go#L15-L62), [docs/go-port/phase-1.md:4-16](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/phase-1.md#L4-L16)*

---

## 2.2. Statistics, Queries and Narrative Text

Statistical calculations in [go/core/stats.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/stats.go) implement Wilson score interval estimations for proportions, handling sample size thresholds, low-confidence flags (`FlagLow`), and hidden thresholds (`FlagHidden`) to prevent misleading displays of noisy data [docs/go-port/phase-1.md:9](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/phase-1.md#L9). 

Aggregation queries in [go/core/queries.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/queries.go) perform high-speed filtering over organisms, genes, and drug classes. Narrative sentence generators in [go/core/narrative.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/narrative.go) translate raw numerical estimates into descriptive prose strings (`DescribeGeneShare`, `DescribeTrend`, `DescribeGeography`) intended directly for display in the frontend view headers [go/core/narrative.go:17-164](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/narrative.go#L17-L164).

For detailed breakdowns of Wilson interval formulas, threshold configurations, query patterns, and narrative rules, see [Statistics, Queries and Narrative Text](2.2-Statistics-Queries-and-Narrative-Text).

*Sources: [go/core/stats.go:1-100](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/stats.go#L1-L100), [go/core/queries.go:1-80](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/queries.go#L1-L80), [go/core/narrative.go:1-164](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/narrative.go#L1-L164)*

---

## 2.3. View Model Builders

View model builders compute structured payloads tailored specifically for each frontend page view. The backend handles all sorting, aggregation limits, and metric calculations so that the UI layer only performs rendering.

```mermaid
graph TD
    SubIndex["core.Index"] --> SubModel["View Model Computation"]
    SubShard["core.Shard[]"] --> SubModel
    
    SubModel -->|"overview.go"| OverviewModel["Overview Heatmap Model"]
    SubModel -->|"organism.go"| OrganismModel["BuildOrganismView Model"]
    SubModel -->|"geneview.go"| GeneModel["BuildGeneView & BuildGeneMap"]
    SubModel -->|"geneview.go"| ClassModel["BuildDrugClassView & BuildClassTrend"]
```
*Sources: [go/core/geneview.go:87-194](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/geneview.go#L87-L194), [go/core/geneview_test.go:105-158](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/geneview_test.go#L105-L158)*

For comprehensive documentation on view model construction, see [View Model Builders](2.3-View-Model-Builders), which includes:
- [Overview and Compare Models](2.3.1-Overview-and-Compare-Models) (`overview.go`)
- [Organism Model](2.3.2-Organism-Model) (`organism.go`)
- [Gene and Drug Class Models](2.3.3-Gene-and-Drug-Class-Models) (`geneview.go`)

*Sources: [go/core/geneview.go:1-351](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/geneview.go#L1-L351), [go/core/geneview_test.go:1-159](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/geneview_test.go#L1-L159)*

---

## 2.4. World Map, Countries and Search

Geographic mapping and search indexing are implemented via dedicated modules. [go/core/worldmap.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/worldmap.go) processes ISO-3166 country naming ([go/core/countries.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/countries.go)) and spatial topology scaling for world map projections. [go/core/search.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/search.go) maintains an in-memory search index across organisms, gene symbols, aliases, and drug classes with typo tolerance. Additionally, CSV export utilities ([go/core/export.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/export.go)) handle RFC 4180 escaping and formula-injection defusion (`EscapeCsvCell`), while navigation history tracking is handled by [go/core/history.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/history.go) [go/core/export.go:10-53](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/export.go#L10-L53), [go/core/history.go:1-57](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/history.go#L1-L57).

For implementation details on geographic coordinate mapping, search indexing algorithms, and export safety sanitization, see [World Map, Countries and Search](2.4-World-Map-Countries-and-Search).

*Sources: [go/core/export.go:1-94](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/export.go#L1-L94), [go/core/history.go:1-57](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/history.go#L1-L57), [go/core/geneview.go:165-194](https://github.com/reeper316099/ResistanceScope/blob/main/go/core/geneview.go#L165-L194)*

---
