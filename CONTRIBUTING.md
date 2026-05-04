# Contributing to CivicScape

CivicScape is maintained by the trubel&co team. This file describes how the data catalog is maintained and updated.

---

## Who Maintains This

The Airtable catalog is maintained by the trubel&co data team. The GitHub repository is a documentation mirror of the Airtable — it describes the system, its structure, and its contents, but the Airtable is the live source of truth.

If you find an error in a layer description, a broken link, or a layer that doesn't match what's actually visible in the tool, please report it:

**civicscape-support@trubel.co**

---

## How New Layers Are Added

Every new layer goes through a structured intake workflow before it is added to the Airtable and published to the ArcGIS Hub:

1. **Source identification** — a team member identifies a tool with relevant layers for classroom use
2. **Asset collection** — the team member gathers the tool URL, documentation links, and screenshots of the map interface (especially the layer panel and popup data)
3. **Duplicate check** — we verify the tool is not already in the catalog
4. **Tool-level documentation** — we populate the Tools table record: name, creator, geography, time range, topic, keywords, plain-language description, and navigation instructions
5. **Layer confirmation** — we confirm each proposed layer is actually visible and interactive in the map interface (not just mentioned in documentation)
6. **Layer documentation** — we populate a Metadata record for each confirmed layer: title exactly as it appears in the tool, creator, coverage, geometry type, data type, SDG tags, plain-language description, and navigation instructions
7. **Human verification** — a second team member reviews the record against the live tool before marking it verified

Layers are not added to the catalog based on documentation alone. If a layer listed in a tool's help documentation cannot be found in the live map interface, it is not documented.

---

## Writing Standards

All descriptions in the catalog are written by the trubel&co team. We follow these standards:

- **Second person where appropriate** — teacher-facing one-pagers use "you"; catalog descriptions are more neutral
- **No verbatim copying** from source websites or documentation — all text is rewritten
- **Specificity over generality** — we name the actual variables, units, and geographies, not just the category
- **"What it shows / what it doesn't"** — descriptions include limitations where relevant (e.g., "this shows permitted discharges, not measured pollution levels")
- **No jargon without definition** — technical terms are explained in plain language
- **No promotional language** — we do not describe tools as "powerful," "innovative," or "transformative"

---

## Keeping the GitHub Repo in Sync

The CSV files in `data/` are manually updated when significant new tools or layers are added to the Airtable. They are not automatically synced. The public Airtable views are always more current than the CSV files in this repo.

For the most current layer list, use the [public Airtable](https://airtable.com) *(link to be updated)*.

---

## License

Documentation in this repository is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Individual layer data is subject to the license of its originating source — see source attribution in the Airtable.
