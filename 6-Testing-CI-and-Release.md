# Testing, CI and Release

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/go-ci.yml](https://github.com/reeper316099/ResistanceScope/blob/main/.github/workflows/go-ci.yml)
- [go/e2e/e2e_test.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/e2e/e2e_test.go)

</details>



The ResistanceScope testing, CI, and release pipeline establishes quality gates that span unit tests, data contract checks, headless-Chrome UI automation, continuous integration matrices across major operating systems, and packaged installer generation. 

For deep technical details on individual quality assurance layers, refer to the child pages:
- [End-to-End Tests](6.1-End-to-End-Tests)
- [CI Workflows](6.2-CI-Workflows)
- [Packaging and Release](6.3-Packaging-and-Release)
- [Benchmarking](6.4-Benchmarking)

```mermaid
graph TD
    subgraph "Quality Gates & Code Space"
        A["Unit Tests & Race Detector"/.github/workflows/go-ci.yml:38/] --> B["Data Contract & Core Tests"/go/core/]
        B --> C["Headless E2E Tests"/go/e2e/e2e_test.go:]
        C --> D["Notice Verification"/go/cmd/notices/]
        D --> E["OS Matrix Build"/go-ci.yml:46/]
        E --> F["Smoke Tests"/scripts/smoke.sh:]
    end

    style A fill:none,stroke:#333,stroke-width:2px
    style C fill:none,stroke:#333,stroke-width:2px
    style E fill:none,stroke:#333,stroke-width:2px
```
*Sources: [.github/workflows/go-ci.yml:1-80](https://github.com/reeper316099/ResistanceScope/blob/main/.github/workflows/go-ci.yml#L1-L80), [go/e2e/e2e_test.go:1-122](https://github.com/reeper316099/ResistanceScope/blob/main/go/e2e/e2e_test.go#L1-L122)*

---

## 6.1 End-to-End Tests

Headless-Chrome end-to-End (E2E) testing is implemented in [go/e2e](https://github.com/reeper316099/ResistanceScope/blob/main/go/e2e) using `chromedp` [go/e2e/e2e_test.go:21](https://github.com/reeper316099/ResistanceScope/blob/main/go/e2e/e2e_test.go#L21). The test suite drives the real frontend interface against the exact same Go API engine used by the packaged application over a loopback HTTP test server.

The test suite validates complex view flows, search interactions, filters, data export operations, and error-recovery behaviors without requiring an actual desktop window or risking focus-stealing on continuous integration runners. It utilizes a `fakeDialogs` harness [go/e2e/e2e_test.go:30](https://github.com/reeper316099/ResistanceScope/blob/main/go/e2e/e2e_test.go#L30) to intercept save operations and external URL routing.

For complete coverage of test harness setup, view navigation flows, and console error monitors, see [End-to-End Tests](6.1-End-to-End-Tests).

*Sources: [go/e2e/e2e_test.go:1-122](https://github.com/reeper316099/ResistanceScope/blob/main/go/e2e/e2e_test.go#L1-L122)*

---

## 6.2 CI Workflows

Continuous Integration (CI) is orchestrated via GitHub Actions workflows located in [.github/workflows](https://github.com/reeper316099/ResistanceScope/blob/main/.github/workflows). The primary pipeline for the Go-based application architecture is defined in `go-ci.yml` [.github/workflows/go-ci.yml:1-81](https://github.com/reeper316099/ResistanceScope/blob/main/.github/workflows/go-ci.yml#L1-L81), running alongside legacy pipelines until full retirement of older Electron components.

The `go-ci.yml` file splits execution into two primary jobs:
1. **`test`**: Runs on `ubuntu-latest` and executes formatting checks via `gofmt`, code inspection via `go venv`, unit tests with the Go race detector enabled (`go test -race ./core ./shell`) [.github/workflows/go-ci.yml:38](https://github.com/reeper316099/ResistanceScope/blob/main/.github/workflows/go-ci.yml#L38), headless Chrome UI tests (`go test ./e2e`) [.github/workflows/go-ci.yml:42](https://github.com/reeper316099/ResistanceScope/blob/main/.github/workflows/go-ci.yml#L42), and third-party notices verification (`go run ./cmd/notices`) [.github/workflows/go-ci.yml:44](https://github.com/reeper316099/ResistanceScope/blob/main/.github/workflows/go-ci.yml#L44).
2. **`build`**: Runs across a matrix of operating systems (`ubuntu-latest`, `windows-latest`, `macos-latest`) [.github/workflows/go-ci.yml:53](https://github.com/reeper316099/ResistanceScope/blob/main/.github/workflows/go-ci.yml#L53), installs Wails dependencies, executes `wails build`, and validates artifacts using `scripts/smoke.sh` [.github/workflows/go-ci.yml:72](https://github.com/reeper316099/ResistanceScope/blob/main/.github/workflows/go-ci.yml#L72).

For details on matrix configurations, legacy pipelines, and monthly data refresh automation, see [CI Workflows](6.2-CI-Workflows).

```mermaid
graph TD
    subgraph "CI Pipeline / Code Space"
        G["Push / PR Trigger"/.github/workflows/go-ci.yml:4/] --> H["Job: test"/.github/workflows/go-ci.yml:23/]
        G --> I["Job: build Matrix"/.github/workflows/go-ci.yml:46/]
        H --> J["gofmt & go vet"/.github/workflows/go-ci.yml:34/]
        H --> K["go test -race ./core ./shell"/.github/workflows/go-ci.yml:38/]
        H --> L["go test ./e2e"/.github/workflows/go-ci.yml:42/]
        I --> M["wails build"/.github/workflows/go-ci.yml:68/]
        M --> N["scripts/smoke.sh"/.github/workflows/go-ci.yml:74/]
    end

    style G fill:none,stroke:#333,stroke-width:2px
    style H fill:none,stroke:#333,stroke-width:2px
    style I fill:none,stroke:#333,stroke-width:2px
```
*Sources: [.github/workflows/go-ci.yml:1-80](https://github.com/reeper316099/ResistanceScope/blob/main/.github/workflows/go-ci.yml#L1-L80)*

---

## 6.3 Packaging and Release

Packaging and distribution turn the compiled Go binary and embedded static assets into production-ready installers and desktop bundles. Handled primarily through `go-release.yml` and supporting build scripts, the release process generates platform-specific artifacts including macOS app bundles with custom `Info.plist` configurations, Linux packaging scripts, and Windows NSIS installers.

Key components of the release process include version injection via `set-version.sh`, smoke testing binaries on virtual displays or hidden environments via `scripts/smoke.sh`, asset bundling, and automated generation of `THIRD-PARTY-NOTICES.md`.

For details on installer configuration, plist settings, and release automation scripts, see [Packaging and Release](6.3-Packaging-and-Release).

*Sources: [.github/workflows/go-ci.yml:68-80](https://github.com/reeper316099/ResistanceScope/blob/main/.github/workflows/go-ci.yml#L68-L80)*

---

## 6.4 Benchmarking

Performance tracking ensures that application footprint, memory usage, and startup speeds remain lightweight throughout development. Benchmarking relies on [go/cmd/bench](https://github.com/reeper316099/ResistanceScope/blob/main/go/cmd/bench) to measure core startup time, resident set size (RSS), and database deserialization performance under controlled workloads.

Results are emitted as JSON artifacts and evaluated against historical baselines, including comparisons against the legacy Electron implementation (`electron-bench.mjs`).

For further information on performance metrics, benchmark commands, and artifact analysis, see [Benchmarking](6.4-Benchmarking).

*Sources: [.github/workflows/go-ci.yml:1-80](https://github.com/reeper316099/ResistanceScope/blob/main/.github/workflows/go-ci.yml#L1-L80), [go/e2e/e2e_test.go:1-122](https://github.com/reeper316099/ResistanceScope/blob/main/go/e2e/e2e_test.go#L1-L122)*

---
