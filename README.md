# Distribuição Territorial LVT — Distribuição por Elemento

**Live Demo / Demonstração:** [jtvarandas.github.io/distribuicao-territorial-lvt](https://jtvarandas.github.io/distribuicao-territorial-lvt/)

![Distribuição Territorial LVT — Mapa interativo SVG](preview.png)

> **EN** — Interactive geospatial web application for planning and balancing the allocation of **264 Portuguese public school clusters and non-clustered schools** across the 5 NUTS III sub-regions of *Lisboa e Vale do Tejo* (Grande Lisboa, Península de Setúbal, Oeste, Lezíria do Tejo, and Médio Tejo) among 4 regional team members (target: 66 units each). Built as a single zero-dependency HTML/JS/SVG file featuring a custom vector map, reversible event-sourced change history, native `.xlsx` export written from scratch in pure JavaScript, and automatic offline demo mode (`goLocal`).
>
> **PT** — Aplicação web geoespacial interativa para planear e equilibrar a distribuição de **264 agrupamentos de escolas e escolas não agrupadas** nas 5 sub-regiões NUTS III de Lisboa e Vale do Tejo por 4 elementos (alvo de 66 unidades por elemento). Construída num único ficheiro HTML/JS/SVG sem dependências externas, com mapa vetorial interativo, histórico reversível de alterações, exportação nativa para Excel (`.xlsx`) gerada de raiz em JavaScript puro e modo local autónomo (`goLocal`).

## Key Features / Funcionalidades Principais

- **Custom Interactive SVG Map** — Vector boundaries for all LVT municipalities, pinch-to-zoom, pan, smooth `flyTo` navigation, origin markers, and visual highlighting of modified units.
- **Flexible Allocation Workflows** — Single-unit reassignment, direct two-unit swap, bulk municipality reassignment, revert individual events, or reset to the baseline proposal.
- **Event-Sourced Audit Log** — Full chronological log of moves, swaps, and bulk edits with one-click undo (`revertEvent`).
- **Zero-Dependency Native `.xlsx` Export** — Generates real OpenXML Excel workbooks directly in the browser without external libraries.
- **Offline Local Mode + Optional Collaborative Sync** — Runs immediately in any browser (`index.html`) using `localStorage`; when deployed behind Google Apps Script (`google.script.run`), supports multi-user collaborative sync with access-code gating.

## Run Locally / Executar Localmente

Open `index.html` directly in any modern browser (or serve it with `python3 -m http.server 8000`). No build step required.

## Privacy & Security Note / Nota de Privacidade

This public repository contains only the standalone client interface with public school/municipality geography and anonymized roles (`Elemento 1`–`Elemento 4`). Live collaborative endpoints, team identities, and access codes are intentionally excluded.

## License / Licença

MIT © 2026 João Varandas
