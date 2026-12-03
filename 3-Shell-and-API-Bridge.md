# Shell and API Bridge

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/go-port/README.md](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/README.md)
- [docs/go-port/phase-6.md](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/phase-6.md)
- [go/cmd/bench/main.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/cmd/bench/main.go)
- [go/shell/api.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/api.go)
- [go/shell/shell_test.go](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/shell_test.go)

</details>



## Purpose and Scope

The [go/shell](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell) package provides the desktop integration layer for ResistanceScope using Wails v2 [docs/go-port/README.md:6](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/README.md#L6). It eliminates the Node.js and Electron runtime overhead by binding Go methods directly to the native system web view (`WKWebView` on macOS, `WebView2` on Windows, and `WebKitGTK` on Linux) [docs/go-port/README.md:6-7](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/README.md#L6-L7). This package is responsible for application wiring, asset serving, the JSON-RPC API bridge, input validation, and system security boundaries.

Sources: [docs/go-port/README.md:1-10](https://github.com/reeper316099/ResistanceScope/blob/main/docs/go-port/README.md#L1-L10)

---

## Architecture and Component Overview

The shell acts as the boundary between the untrusted web frontend and the Go core engine. The application initializes through `NewApi`, binding the `Api` receiver methods to the Wails runtime while routing static UI assets through a secure HTTP asset handler (`AssetHandler`) [go/shell/api.go:95-109](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/api.go#L95-L109), [go/shell/shell_test.go:49-54](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/shell_test.go#L49-L54).

```mermaid
graph TD
    subgraph "Frontend Space"
        A["JSFrontendClient"] -->|"JSON-RPC via Wails"| B["AssetHandler"]
    end
    subgraph "go/shell Package"
        B --> C["Asset Serving HTTP"]
        A --> D["Api Struct Methods"]
        D --> E["Methods Allowlist"]
        D --> F["Dialogs Interface"]
    end
    subgraph "go/core Package"
        D --> G["core.Store"]
    end

    classDef default stroke:#000,fill:none;
```
*Figure 1: Component architecture mapping frontend RPC calls and asset requests into the [go/shell](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell) and [go/core](https://github.com/reeper316099/ResistanceScope/blob/main/go/core) packages.*

Sources: [go/shell/api.go:83-114](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/api.go#L83-L114), [go/shell/shell_test.go:49-93](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/shell_test.go#L49-L93)

---

## API Methods, Dispatch, and Input Validation

The `Api` struct defines the entire public interface exposed to the JavaScript web interface [go/shell/api.go:83-92](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/api.go#L83-L92). Every incoming RPC call is filtered through an explicit allowlist (`Methods`) to prevent unauthorized access to internal functions [go/shell/api.go:111-114](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/api.go#L111-L114). Input parameters such as gene scopes, file names, and external URLs undergo strict validation before reaching the file system or operating system dispatcher.

For full implementation details on request routing, input sanitization, and OS dialog integrations, see [Api Methods and Dispatch](3.1-Api-Methods-and-Dispatch).

Sources: [go/shell/api.go:83-114](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/api.go#L83-L114)

---

## Security Boundaries: Allowlists, CSP, and Asset Serving

ResistanceScope enforces strict security policies at the shell layer. The application asset server (`AssetHandler`) injects rigorous security headers—including a strict Content Security Policy (`CSP`) and `X-Content-Type-Options: nosniff`—into every HTTP response, including error pages [go/shell/shell_test.go:62-68](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/shell_test.go#L62-L68). External links are validated via `CheckExternalURL` to restrict browser navigation to trusted domains over HTTPS [go/shell/shell_test.go:21-40](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/shell_test.go#L21-L40).

```mermaid
graph LR
    subgraph "Natural Language Space"
        Req["ExternalURLRequest"] --> Val["CheckExternalURL"]
        AssetReq["AssetRequest"] --> Handler["AssetHandler"]
    end
    subgraph "Code Entity Space"
        Val -->|"Validate"| Allowed["AllowlistHosts"]
        Handler -->|"Inject Headers"| CSP["CSP Headers"]
    end

    classDef default stroke:#000,fill:none;
```
*Figure 2: Security flow linking natural language security constraints to `CheckExternalURL` and `AssetHandler` code entities.*

For full details on security rules, URL allowlists, and CSP directives, see [Security: Allowlists, CSP and Asset Handler](3.2-Security-Allowlists-CSP-and-Asset-Handler).

Sources: [go/shell/shell_test.go:21-93](https://github.com/reeper316099/ResistanceScope/blob/main/go/shell/shell_test.go#L21-L93)

---
