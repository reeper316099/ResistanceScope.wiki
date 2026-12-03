# Frontend Web UI

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/frontend/web/app.js](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web/app.js)
- [go/frontend/web/bridge.js](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web/bridge.js)
- [go/frontend/web/index.html](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web/index.html)
- [go/frontend/web/main.js](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web/main.js)
- [go/scripts/sync-data.sh](https://github.com/reeper316099/ResistanceScope/blob/main/go/scripts/sync-data.sh)

</details>



## Purpose and Scope

The frontend web UI is a plain-JavaScript, bundler-free single-page application hosted inside the Wails web view runtime. It provides the entire user-facing interface for ResistanceScope, rendering interactive views, data visualizations, and navigation controls directly from data fetched via the Go core API client (`api.js`). 

This page serves as a high-level overview of the frontend architecture. For specific implementation details, refer to the following child pages:
- [App Shell, Routing and State](4.1-App-Shell-Routing-and-State) — Bootstrapping (`main.js`, `index.html`), application shell assembly (`startApp`), routing, `NavigationHistory`, storage preferences, themes, bridge menu actions, and the `api.js` RPC client.
- [Views](4.2-Views) — The five primary views (overview, organism, gene, drug class, about), their panels, filters, and export hooks.
- [Charts and Shared Components](4.3-Charts-and-Shared-Components) — Reusable visual components (heatmaps, trend charts, world maps, prevalence bars, sparklines) and UI primitives (tables, tooltips, toasts, search boxes).
- [Styling and Design Tokens](4.4-Styling-and-Design-Tokens) — Layout tokens (`tokens.css`), base styles (`base.css`), component styles (`components.css`), and theming conventions.

---

## 4.1 App Shell, Routing and State

The application initializes through `index.html` [go/frontend/web/index.html:1-15](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web/index.html#L1-L15), which loads `main.js` [go/frontend/web/main.js:1-12](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web/main.js#L1-L12) to install native menu bridges and link guards [go/frontend/web/bridge.js:9-27](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web/bridge.js#L9-L27). It then invokes `startApp` within `app.js` [go/frontend/web/app.js:35-52](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web/app.js#L35-L52) to load the application manifest and app info. 

```mermaid
graph TD
    sub5["index.html"] -->|"loads module"| sub6["main.js"]
    sub6 -->|"installMenuBridge & installLinkGuard"| sub7["bridge.js"]
    sub6 -->|"startApp(root)"| sub8["app.js"]
    sub8 -->|"api.manifest() & api.appInfo()"| sub9["GoCoreAPI"]
    sub8 -->|"NavigationHistory"| sub10["HistoryState"]
    sub8 -->|"typedEntry"| sub11["localStorage"]

    style sub5 fill:none,stroke:#000,stroke-width:1px
    style sub6 fill:none,stroke:#000,stroke-width:1px
    style sub7 fill:none,stroke:#000,stroke-width:1px
    style sub8 fill:none,stroke:#000,stroke-width:1px
    style sub9 fill:none,stroke:#000,stroke-width:1px
    style sub10 fill:none,stroke:#000,stroke-width:1px
    style sub11 fill:none,stroke:#000,stroke-width:1px
```
*Figure 4.1: Frontend bootstrap and initialization pipeline.*

Sources: [go/frontend/web/index.html:1-15](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web/index.html#L1-L15), [go/frontend/web/main.js:1-12](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web/main.js#L1-L12), [go/frontend/web/bridge.js:9-27](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web/bridge.js#L9-L27), [go/frontend/web/app.js:35-52](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web/app.js#L35-L52)

For details, see [App Shell, Routing and State](4.1-App-Shell-Routing-and-State).

---

## 4.2 Views

The view host container renders one of five dedicated views depending on the active route:
1. **Overview**: Organism-by-drug-class summary heatmap.
2. **Organism**: Detailed organism breakdown, isolation sources, and prevalence metrics.
3. **Gene**: Gene-specific prevalence, sequence attributes, and associated drug classes.
4. **Drug Class**: Drug class trends across organisms and isolation sources.
5. **About**: Documentation, data citations, methodology, and limitations.

```mermaid
graph TD
    sub12["ViewHost"] -->|"overview"| sub13["createOverviewView"]
    sub12 -->|"organism"| sub14["createOrganismView"]
    sub12 -->|"gene"| sub15["createGeneView"]
    sub12 -->|"drug-class"| sub16["createDrugClassView"]
    sub12 -->|"about"| sub17["createAboutView"]

    style sub12 fill:none,stroke:#000,stroke-width:1px
    style sub13 fill:none,stroke:#000,stroke-width:1px
    style sub14 fill:none,stroke:#000,stroke-width:1px
    style sub15 fill:none,stroke:#000,stroke-width:1px
    style sub16 fill:none,stroke:#000,stroke-width:1px
    style sub17 fill:none,stroke:#000,stroke-width:1px
```
*Figure 4.2: View routing hierarchy managed by `app.js`.*

Sources: [go/frontend/web/app.js:12-16](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web/app.js#L12-L16), [go/frontend/web/app.js:86](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web/app.js#L86)

For details, see [Views](4.2-Views).

---

## 4.3 Charts and Shared Components

To maintain consistent data visualization and interface ergonomics across all views, the frontend relies on a shared library of components and charting helpers. These include SVG-based heatmaps, trend charts, geographic world map projections, prevalence bars, source bars, sparklines, and comparison graphics, along with interactive UI elements like search boxes, toasts, and tooltips.

For details, see [Charts and Shared Components](4.3-Charts-and-Shared-Components).

---

## 4.4 Styling and Design Tokens

The styling architecture is modular and dependency-free, separated into explicit layers imported via `index.html` [go/frontend/web/index.html:7-9](https://github.com/reeper316099/ResistanceScope/blob/main/go/frontend/web/index.html#L7-L9):
- `tokens.css`: Design variables, color palettes, spacing, and typography scales.
- `base.css`: CSS resets, body defaults, and global element styling.
- `components.css`: Modular styles for buttons, inputs, tables, panels, dialogs, and navigation elements.

For details, see [Styling and Design Tokens](4.4-Styling-and-Design-Tokens).

---
