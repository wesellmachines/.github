# WeSellMachines.com — Open Data, Tools & AI Protocols for Used Industrial Machinery

Open-source developer tools, structured datasets, engineering checklists, and quarterly price benchmarks for the European and global used industrial machinery market — maintained by **[WeSellMachines.com](https://www.wesellmachines.com/)** (operated by **Spartacus Machinery Sp. z o.o.**, Poland).

We connect industrial buyers, machinery dealers, appraisers, and AI procurement agents to **1,150+ live verified industrial machinery listings** across Europe in 33 languages.

---

## Open-Source Ecosystem (Phase 1 Complete)

| Repository | Description | Format / Stack | License |
|---|---|---|---|
| [`wesellmachines-mcp`](https://github.com/wesellmachines/wesellmachines-mcp) | Installable **Model Context Protocol (MCP)** server & CLI for searching live WeSellMachines.com stock, active buyer demand (`sourcing-now`), and submitting human-reviewed RFQs | Python · MCP · CLI · OpenAPI 3.1 | MIT |
| [`used-machinery-taxonomy`](https://github.com/wesellmachines/used-machinery-taxonomy) | Open 33-language taxonomy of **318 industrial machinery categories** (26 sectors + 292 equipment types) mapped to **HS 2022**, **EU CN 2026** & **UNSPSC v26** | JSON · CSV · SQL · JSON Schema | CC-BY-4.0 |
| [`industrial-machinery-manufacturers`](https://github.com/wesellmachines/industrial-machinery-manufacturers) | Open directory of **362 global OEMs** across 16 sectors (country, founding year, status, parent group, flagship series, verified WSM links) | JSON · CSV · JSON Schema | CC-BY-4.0 |
| [`used-machinery-inspection-checklists`](https://github.com/wesellmachines/used-machinery-inspection-checklists) | Field-ready engineering pre-purchase inspection protocols (6 classes, 102 checkpoints) + **[Interactive Mobile & PDF App](https://wesellmachines.github.io/used-machinery-inspection-checklists/)** | JSON · Markdown · GitHub Pages | CC-BY-4.0 / MIT |
| [`european-used-machinery-price-index`](https://github.com/wesellmachines/european-used-machinery-price-index) | Quarterly k-anonymized European used machinery price benchmarks (EUR NET), IQR ranges, age-depreciation curves, liquidity & SVG charts | JSON · CSV · SVG · Markdown | CC-BY-4.0 |
| [`Spartacus-Machinery/a2machine-agent`](https://github.com/Spartacus-Machinery/a2machine-agent) | Multi-protocol industrial machinery agent manifests & examples (**A2A v1.0**, **MCP Streamable HTTP**, **OpenAPI 3.1**, **Poppy 1.0**) | JSON-RPC · REST · MCP | MIT |

### Optional Phase 2 Roadmap
- `machinery-rigging-shipping-calculator` — Static container/flatbed & Incoterms planning calculator (GitHub Pages)
- `schema-used-industrial-machinery` — JSON-LD templates & validator for industrial machinery listings
- `awesome-industrial-machinery` — Curated community index of open standards, datasets, and tooling

---

## Live Marketplace & Core Categories

Browse live inventory on **[WeSellMachines.com](https://www.wesellmachines.com/)**:

- [Woodworking Machinery](https://www.wesellmachines.com/woodworking-machinery/) (CNC routers, edgebanders, panel saws, moulders)
- [Metal Processing Machinery](https://www.wesellmachines.com/metal-processing-machinery/) (CNC lathes, machining centers, presses, lasers, saws)
- [Printing Machinery](https://www.wesellmachines.com/printing-machinery/) (flexo, offset, die-cutting, converting)
- [Plastic Processing Machinery](https://www.wesellmachines.com/plastic-processing-machinery/) (injection molding, extrusion, granulators)
- [Construction Machinery](https://www.wesellmachines.com/construction-machinery/)
- [Machinery Brands Directory](https://www.wesellmachines.com/brands/) · [Independent Machine Appraisal](https://www.wesellmachines.com/machine-appraisal/)

---

## For AI Agents & Developers

Zero-auth read-only access to verified stock snapshots (never fabricated listings) plus human-in-the-loop RFQ intake:

- **MCP (Streamable HTTP):** `https://agent.a2machine.com/mcp`
- **OpenAPI 3.1 Schema:** `https://agent.a2machine.com/openapi.json`
- **A2A v1.0 Agent Card:** `https://agent.a2machine.com/.well-known/agent-card.json`
- **Developer Docs:** [a2machine.com/agents](https://a2machine.com/agents)

---

## Maintainer & Contact

- **Lead Engineer & Founder:** [inż. Marcin Białczyk](https://www.wesellmachines.com/marcin-bialczyk/)
- **Website:** [https://www.wesellmachines.com/](https://www.wesellmachines.com/)
- **Contact:** [wesellmachines.com/contact/](https://www.wesellmachines.com/contact/) · `info@wesellmachines.com`
