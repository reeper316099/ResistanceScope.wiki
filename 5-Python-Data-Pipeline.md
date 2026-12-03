# Python Data Pipeline

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [pipeline/README.md](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/README.md)
- [pipeline/aggregate.py](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/aggregate.py)

</details>



The Python data pipeline is responsible for transforming raw public data from NCBI Pathogen Detection and AMRFinderPlus into the optimized, embedded JSON dataset shipped with ResistanceScope [pipeline/README.md:1-3](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/README.md#L1-L3). Written in Python 3.11+, it handles large-scale data streaming, normalization, aggregation, and validation to ensure the application core receives clean, deterministic inputs [pipeline/README.md:3-3](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/README.md#L3), [pipeline/README.md:53-53](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/README.md#L53).

For details on each stage of the pipeline, refer to the child pages:
- [Download, Parse and Aggregate](5.1-Download-Parse-and-Aggregate)
- [Validation, Spot Checks and Quality Reports](5.2-Validation-Spot-Checks-and-Quality-Reports)
- [Dataset Layout and Licensing](5.3-Dataset-Layout-and-Licensing)

---

## 5.1 Download, Parse and Aggregate

The pipeline begins by downloading raw TSV and catalog files from NCBI servers [pipeline/README.md:6-7](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/README.md#L6-L7). Modules like `download.py` manage raw file storage under `pipeline/raw/` with SHA-256 logging [pipeline/README.md:7-7](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/README.md#L7). Streaming parsers (`parse_pathogen.py`, `parse_catalog.py`) together with normalization rules (`normalizers.py`, `countries.py`, `organisms.py`, `config.py`) clean and map raw strings into structured records without holding the entire dataset in memory [pipeline/README.md:9-9](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/README.md#L9), [pipeline/aggregate.py:62-63](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/aggregate.py#L62-L63).

The `aggregate.py` script orchestrates the accumulation of isolates into organism shards and global index entries [pipeline/aggregate.py:1-12](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/aggregate.py#L1-L12). It filters out partial gene calls, resolves gene IDs against the AMRFinderPlus catalog, and computes counts broken down by year, country, and source [pipeline/aggregate.py:73-125](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/aggregate.py#L73-L125).

Title: Pipeline Data Transformation Flow
```mermaid
graph TD
    RawNCBI["RawNCBI"] --> downloadPy["download.py"]
    downloadPy --> RawDir["pipeline/raw/"]
    RawDir --> parsePathogen["parse_pathogen.py"]
    RawDir --> parseCatalog["parse_catalog.py"]
    parsePathogen --> aggregatePy["aggregate.py"]
    parseCatalog --> aggregatePy
    aggregatePy --> DataJson["data/*.json"]
    aggregatePy --> QualityReport["quality_report.json"]

    style RawNCBI fill:none,stroke:#000,stroke-width:1px
    style downloadPy fill:none,stroke:#000,stroke-width:1px
    style RawDir fill:none,stroke:#000,stroke-width:1px
    style parsePathogen fill:none,stroke:#000,stroke-width:1px
    style parseCatalog fill:none,stroke:#000,stroke-width:1px
    style aggregatePy fill:none,stroke:#000,stroke-width:1px
    style DataJson fill:none,stroke:#000,stroke-width:1px
    style QualityReport fill:none,stroke:#000,stroke-width:1px
```

Sources: [pipeline/README.md:1-16](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/README.md#L1-L16), [pipeline/aggregate.py:1-124](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/aggregate.py#L1-L124)

For full implementation details, see [Download, Parse and Aggregate](5.1-Download-Parse-and-Aggregate).

---

## 5.2 Validation, Spot Checks and Quality Reports

To guarantee data integrity, the pipeline runs strict validation checks [pipeline/README.md:15-15](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/README.md#L15). The `validate.py` module enforces data constraints, checking for structural correctness, expected keys, and valid ranges, failing the build on any rule violation [pipeline/README.md:15-15](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/README.md#L15). Additionally, scripts like `spot_check.py` and `summarize_changes.py` generate diffs and quality reports ([pipeline/reports/quality_report.json](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/reports/quality_report.json)) to track changes across data refreshes [pipeline/README.md:12-12](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/README.md#L12). A comprehensive `pytest` suite covers parsers, normalizers, and aggregation math without requiring network access [pipeline/README.md:37-41](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/README.md#L37-L41).

Title: Quality Assurance and Validation Architecture
```mermaid
graph TD
    AggregatedJSON["data/*.json"] --> validatePy["validate.py"]
    validatePy --> QualityReportJson["quality_report.json"]
    validatePy --> PytestSuite["pytest"]
    PytestSuite --> TestPassFail["TestPassFail"]

    style AggregatedJSON fill:none,stroke:#000,stroke-width:1px
    style validatePy fill:none,stroke:#000,stroke-width:1px
    style QualityReportJson fill:none,stroke:#000,stroke-width:1px
    style PytestSuite fill:none,stroke:#000,stroke-width:1px
    style TestPassFail fill:none,stroke:#000,stroke-width:1px
```

Sources: [pipeline/README.md:12-16](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/README.md#L12-L16), [pipeline/README.md:37-42](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/README.md#L37-L42)

For full validation rules and test suite documentation, see [Validation, Spot Checks and Quality Reports](5.2-Validation-Spot-Checks-and-Quality-Reports).

---

## 5.3 Dataset Layout and Licensing

The final output of the pipeline consists of compact JSON artifacts located in `data/`, including `manifest.json`, `index.json`, and per-organism shards [pipeline/README.md:3-3](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/README.md#L3), [pipeline/README.md:55-63](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/README.md#L55-L63). The `sync-data.sh` script assists in synchronizing or packaging these artifacts. Data licensing adheres strictly to NCBI terms, explicitly excluding proprietary databases such as CARD to maintain a clean, open distribution model [pipeline/README.md:64-64](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/README.md#L64).

Sources: [pipeline/README.md:3-3](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/README.md#L3), [pipeline/README.md:55-64](https://github.com/reeper316099/ResistanceScope/blob/main/pipeline/README.md#L55-L64)

For layout specifications and licensing details, see [Dataset Layout and Licensing](5.3-Dataset-Layout-and-Licensing).

---
