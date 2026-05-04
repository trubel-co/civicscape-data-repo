# CivicScape Data Repository

**A public, annotated catalog of Earth and civic data layers for classroom use — curated by [trubel&co](https://trubel.co).**

CivicScape is an open educational data infrastructure project. We aggregate, document, and annotate geospatial data from public agencies, research institutions, and civic organizations, then publish it through an ArcGIS Hub and a public Airtable so teachers, curriculum designers, and students can find, understand, and use it.

This repository documents how the system works: how layers are sourced, what fields we track, how the Airtable and ArcGIS Hub relate to each other, and what each layer shows — and doesn't show.

> **This is a living catalog.** Tools and layers are added continuously as the trubel&co team sources and documents new data. The Airtable linked below is always the most current and complete list. The documentation in this repository describes the system — it is not a snapshot of its contents.

---

## Table of Contents

1. [What CivicScape Is](#what-civicscape-is)
2. [How to Browse the Data](#how-to-browse-the-data)
3. [System Architecture](#system-architecture)
4. [The Airtable: Tools vs. Layers](#the-airtable-tools-vs-layers)
5. [Metadata Schema](#metadata-schema)
6. [What's in the Catalog](#whats-in-the-catalog)
7. [Mississippi Pilot Layers](#mississippi-pilot-layers)
8. [How We Evaluate Layers](#how-we-evaluate-layers)
9. [License and Attribution](#license-and-attribution)
10. [Contact](#contact)

---

## What CivicScape Is

CivicScape is a curated geospatial data platform designed for justice-focused civic education. It brings together national-scope environmental, demographic, and economic data layers with Mississippi-specific depth to support localized instruction during the pilot phase of this grant.

The platform has three components:

| Component | What it is | Who it's for |
|-----------|-----------|--------------|
| **ArcGIS Hub** | Interactive map that hosts and visualizes layers | Teachers and students exploring data visually |
| **Public Airtable** | Structured catalog documenting every layer's source, coverage, license, and plain-language description | Teachers, curriculum designers, researchers verifying data provenance |
| **This GitHub repo** | Technical documentation of how everything works | Partners, grant reviewers, developers, open-data practitioners |

If a layer is documented in the Airtable, it has been sourced and is available in the ArcGIS Hub. The Airtable is the single source of truth for what's in the system — always more current than anything in this repository.

---

## How to Browse the Data

**To explore layers visually:**
→ [CivicScape ArcGIS Hub](https://data.trubel.co)

**To browse the full, always-current layer catalog:**
→ [CivicScape Layers (Metadata table)](https://airtable.com/appcTEdi11gztCd1K/shrD8KJMVVTiQDjOV)

**To browse the tools and dashboards we pull from:**
→ [CivicScape Tools](https://airtable.com/appcTEdi11gztCd1K/shraSIScnARsXbYTU)

Both Airtable views are read-only and require no login. They update automatically as the trubel&co team adds new tools and layers. **For the current count of tools and layers, check the Airtable directly** — the numbers here reflect a point in time and will not stay current as the catalog grows.

---

## System Architecture

```
External Tools & Data Sources
  (EPA, NOAA, Census, FEMA, etc.)
          │
          │  trubel&co team documents each source
          │  using the intake workflow
          ▼
  Airtable — CivicScape Data Repository  ← single source of truth
  ┌─────────────────┐    ┌─────────────────────────────┐
  │   Tools Table   │◄──►│      Metadata Table          │
  │                 │    │  (one record per layer)      │
  │  One record per │    │  grows continuously as       │
  │  source tool    │    │  new layers are documented   │
  └─────────────────┘    └─────────────────────────────┘
          │
          │  Layers are copied into ArcGIS Online
          │  and styled for classroom use
          ▼
  ArcGIS Hub — CivicScape
  (public-facing map interface for teachers and students)
```

**Key relationship:** Every layer in the ArcGIS Hub corresponds to a Metadata record in Airtable. The Airtable is updated first during intake; the Hub reflects whatever is in the Airtable. If a layer is in the Airtable, it is in the Hub. This repository documents the structure and logic of the system — it does not duplicate the catalog itself.

---

## The Airtable: Tools vs. Layers

The Airtable has two linked tables.

### Tools Table
One record per external data tool, platform, or dashboard that we pull layers from. Examples: EPA Freshwater Explorer, FCC National Broadband Map, CDC Heat & Health Tracker.

Each tool record captures where the data lives, who made it, what geography it covers, and how to navigate it. See [`schema/tools-schema.md`](schema/tools-schema.md) for the full field list.

→ **Browse tools:** [CivicScape Tools (live)](https://airtable.com/appcTEdi11gztCd1K/shraSIScnARsXbYTU)

### Metadata Table (Layers)
One record per individual map layer or dataset. A single tool may have many layers — for example, the EIA Electricity Data Browser has 19 documented layers covering net generation, plant-level infrastructure, retail electricity prices, fuel consumption, and more.

Each layer record captures what the data measures, its source and time range, the SDGs it connects to, and a plain-language description of what it shows and what it doesn't.

→ **Browse layers:** [CivicScape Layers (live)](https://airtable.com/appcTEdi11gztCd1K/shrD8KJMVVTiQDjOV)

---

## Metadata Schema

Full schemas live in the [`schema/`](schema/) folder:

- [`schema/tools-schema.md`](schema/tools-schema.md) — all fields in the Tools table
- [`schema/metadata-schema.md`](schema/metadata-schema.md) — all fields in the Metadata (Layers) table
- [`schema/sdg-reference.md`](schema/sdg-reference.md) — the 17 SDGs we use to tag layers, with definitions

---

## What's in the Catalog

The CivicScape catalog spans environmental, economic, health, and civic domains. **For the live, current count of tools and layers, see the Airtable directly.**

The catalog includes tools and layers across these categories — this table reflects the domains present at launch and will expand as new sources are added:

| Category | Example Tools |
|----------|--------------|
| **Air Quality** | EPA AirNow (via ArcGIS Living Atlas), OpenAQ Explorer, CDC Heat & Health Tracker |
| **Water Quality** | EPA Freshwater Explorer 2.0, Clean Watershed Needs Survey, National Wetlands Inventory |
| **Climate & Hazards** | FEMA National Risk Index, NOAA ERMA, CDC Heat & Health Tracker, Climate Trace |
| **Energy** | EIA Electricity Data Browser, Low-Income Energy Affordability Data (LEAD) |
| **Demographics & Equity** | American Community Survey (U.S. Census), Opportunity Atlas, CalEnviroScreen |
| **Broadband & Infrastructure** | FCC National Broadband Map |
| **Land & Environment** | CropScape, Biodiversity Mapping, Oil & Gas Wells Data Portal, Petrochemical Data Portal |
| **Economic Justice** | Opportunity Atlas, Food Access Research Atlas, Housing & Transportation Affordability Index |
| **Health** | PopHIVE, U.S. Health (IHME), CDC Heat & Health Tracker |
| **Civil Rights & History** | Whose Heritage? (SPLC Confederate Memorials Map) |
| **Platform / Aggregator** | ArcGIS Living Atlas (Esri), Civic Atlas (trubel&co) |

This table is illustrative, not exhaustive. New tools and categories are added continuously. Always check the Airtable for the current full list.

---

## Mississippi Pilot Layers

CivicScape includes Mississippi-specific depth to support localized instruction during the pilot window. Mississippi layers currently documented include permit discharge sites, public school locations, data center infrastructure, surface mines, school district boundaries, and historical farm ownership by race — with more being added as the pilot progresses.

For the current list of Mississippi-specific layers, filter the [Layers Airtable](https://airtable.com/appcTEdi11gztCd1K/shrD8KJMVVTiQDjOV) by `Spatial Coverage = Mississippi`.

---

## How We Evaluate Layers

Every layer in CivicScape goes through a structured intake process before it is published. The intake workflow:

1. **Source verification** — we confirm the layer is accessible at a stable URL from a recognized public, academic, or civic institution
2. **Field documentation** — we record title, creator, geographic coverage, temporal coverage, geometry type, data type, and download formats
3. **Navigation instructions** — a team member navigates the tool live and documents step-by-step instructions for finding and using the layer
4. **Plain-language description** — we write a fresh 2–4 sentence description of what the layer measures and why it matters for justice-focused civic learning. We do not copy descriptions from source documentation verbatim.
5. **SDG tagging** — we tag each layer with the UN Sustainable Development Goals it directly connects to (see [`schema/sdg-reference.md`](schema/sdg-reference.md))
6. **Human verification** — a second team member reviews the record against the live tool before it is marked verified

Layers marked `Human Verified` in the Airtable have passed this full review. Unverified layers have completed intake but are awaiting the second-person review step.

**One important constraint:** we only document layers that are visibly interactive in the map interface. A dataset mentioned in a tool's help documentation that cannot be found and selected in the live map is not added to the catalog.

---

## License and Attribution

**CivicScape documentation** (this repository, the Airtable catalog, and layer descriptions written by trubel&co) is released under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You are free to share and adapt this material with attribution.

**Individual layer data** is subject to the license of its originating source. The Airtable catalog includes source attribution for every layer. Most federal agency data (EPA, NOAA, FEMA, Census Bureau, EIA, USGS, USDA) is in the public domain under U.S. law. Third-party layers (e.g., SPLC Whose Heritage, CalEnviroScreen, Opportunity Atlas) carry their own terms — check the source attribution in the Airtable before redistribution.

---

## Contact

CivicScape is a project of [trubel&co](https://trubel.co).

For questions about layers, data sourcing, or classroom use:
**civicscape-support@trubel.co**

To report a data error, a broken link, or a layer that doesn't match what's described:
**civicscape-support@trubel.co**
