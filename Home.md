# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](https://github.com/reeper316099/ResistanceScope/blob/main/CHANGELOG.md)
- [DATA-SOURCES.md](https://github.com/reeper316099/ResistanceScope/blob/main/DATA-SOURCES.md)
- [INTERVIEW.md](https://github.com/reeper316099/ResistanceScope/blob/main/INTERVIEW.md)
- [README.md](https://github.com/reeper316099/ResistanceScope/blob/main/README.md)
- [docs/go-port/README.md](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/README.md)
- [docs/go-port/phase-6.md](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/phase-6.md)
- [docs/licenses/unicode-license-v3.txt](https://github.com/reeper316099/ResistanceScope/blob/main/docs/licenses/unicode-license-v3.txt)
- [go/README.md](https://github.com/reeper316099/ResistanceScope/blob/main/go/README.md)
- [go/cmd/bench/main.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/cmd/bench/main.go)
- [go/shell/api.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/api.go)

</details>



ResistanceScope is an offline desktop application designed for exploring antibiotic-resistance genes in public bacterial genomes across Windows, macOS, and Linux [README.md:1-8](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L1-L8). By packaging pre-aggregated, validated JSON datasets directly within the application binary, the software operates fully offline without requiring network connectivity or live API requests [README.md:5-8](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L5-L8).

Sources: [README.md:1-8](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L1-L8)

## High-Level Architecture

The system architecture features a modular separation of concerns between the data ingestion pipeline, the compiled Go core engine, the Wails application shell, and a lightweight, bundler-free JavaScript frontend [README.md:40-47](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L40-L47). The Python pipeline processes raw NCBI and AMRFinderPlus databases into compact JSON shards [README.md:6-7](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L6-L7), [README.md:62-68](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L62-L68). These files are embedded into the Go binary at compile time via [go/embeddata](https://github.com/reeper316099/ResistanceScope/blob/main/go/embeddata), where the `core` package handles validation, statistical computations, queries, and view-model generation [README.md:42-43](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L42-L43), [go/README.md:8-12](https://github.com/reeper316099/ResistanceScope/blob/main/go/README.md#L8-L12). The `shell` package exposes these capabilities through a strictly validated RPC bridge to the frontend via Wails [go/README.md:8-12](https://github.com/reeper316099/ResistanceScope/blob/main/go/README.md#L8-L12), [go/shell/api.go:83-114](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/api.go#L83-L114).

```mermaid
graph TD
    PythonPipeline["pipeline/"] -->|"JSON Artifacts"| EmbeddedData["go/embeddata/"]
    EmbeddedData -->|"core.Store"| GoCore["go/core/"]
    GoCore -->|"shell.Api"| WailsShell["go/shell/"]
    WailsShell -->|"Wails RPC"| Frontend["go/frontend/"]
```
Sources: [README.md:40-47](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L40-L47), [go/README.md:8-16](https://github.com/reeper316099/ResistanceScope/blob/main/go/README.md#L8-L16), [go/shell/api.go:83-114](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/api.go#L83-L114)

```mermaid
graph TD
    NCBI["NCBI & AMRFinderPlus"] -->|"download.py"| RawData["pipeline/"]
    RawData -->|"aggregate.py"| JsonData["data/*.json"]
    JsonData -->|"sync-data.sh"| EmbedStore["go/embeddata/"]
    EmbedStore -->|"NewApi"| ApiBridge["go/shell/api.go"]
    ApiBridge -->|"Methods Allowlist"| WebUI["go/frontend/"]
```
Sources: [README.md:62-68](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L62-L68), [go/README.md:23-29](https://github.com/reeper316099/ResistanceScope/blob/main/go/README.md#L23-L29), [go/shell/api.go:95-114](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/api.go#L95-L114)

## Repository Layout

The project repository is organized into top-level directories that isolate the core Go backend, data generation scripts, aggregated datasets, and port documentation [README.md:48-53](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L48-L53):

- `go/`: Contains the core logic package, API bridge, frontend assets, embedded data shards, end-to-end tests, and build scripts [go/README.md:8-15](https://github.com/reeper316099/ResistanceScope/blob/main/go/README.md#L8-L15).
- `pipeline/`: Houses Python scripts responsible for downloading, parsing, cleaning, aggregating, and validating public NCBI data sources [README.md:6-7](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L6-L7), [README.md:50](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L50).
- `data/`: Stores the shipped aggregated JSON datasets, index files, and validation manifests complete with cryptographic checksums [README.md:51](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L51).
- `docs/`: Holds project documentation, licence files, and transition reports documenting the migration from Electron to Wails/Go [README.md:52](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L52), [docs/go-port/README.md:1-29](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/README.md#L1-L29).

Sources: [README.md:48-53](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L48-L53), [go/README.md:8-16](https://github.com/reeper316099/ResistanceScope/blob/main/go/README.md#L8-L16), [docs/go-port/README.md:1-29](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/README.md#L1-L29)

## Links to Child Pages

For detailed information on specific subsystems, data structures, and operational workflows, consult the child documentation pages:

- **Getting Started and Development Workflow:** Setting up Go, Wails, and the Python virtual environment, running data synchronization scripts, development servers, builds, and unit tests [Getting Started and Development Workflow](1.1-Getting-Started-and-Development-Workflow).
- **Domain Concepts and Data Caveats:** Explanations of isolate prevalence versus sample counts, core versus intrinsic genes, Wilson confidence intervals, data display thresholds, and sampling bias considerations [Domain Concepts and Data Caveats](1.2-Domain-Concepts-and-Data-Caveats).
- **The Electron-to-Go Port:** Historical motivation behind migrating from Electron to Wails/Go, phase completion documents, and benchmark comparisons detailing startup times, memory usage, and binary footprints [The Electron-to-Go Port](1.3-The-Electron-to-Go-Port).

Sources: [docs/go-port/README.md:1-29](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/README.md#L1-L29), [README.md:26-32](https://github.com/reeper316099/ResistanceScope/blob/main/README.md#L26-L32)

---
