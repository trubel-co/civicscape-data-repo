# Tools Table Schema

The Tools table in the CivicScape Data Repository has one record per external data tool, platform, or dashboard that we pull layers from. A single tool may have many associated layers documented in the [Metadata table](metadata-schema.md).

---

## Fields

### Name
**Type:** Single line text  
**Description:** The tool's official name as it appears on its website or in its documentation. Not abbreviated unless the tool uses that abbreviation itself.  
**Example:** `EPA Freshwater Explorer 2.0`

---

### Creator
**Type:** Single line text  
**Description:** The organization or agency that built and maintains the tool. If the tool creator differs from the original data producer (e.g., Esri built ArcGIS Living Atlas but the underlying data comes from EPA, NOAA, etc.), the tool creator is listed here. Data producers are captured at the layer level in the Metadata table.  
**Example:** `U.S. Environmental Protection Agency (EPA), Office of Water`

---

### Access Link
**Type:** URL  
**Description:** The direct URL that opens the tool's map or data interface. This may differ from the tool's homepage — it points to the exact view a first-time user should open.  
**Example:** `https://experience.arcgis.com/experience/d026a24c90724406915e9e3d43b650ed`

---

### Geographic Coverage
**Type:** Multiple select  
**Description:** The geographies this tool covers overall. May be broad (e.g., `U.S.`, `Global`) or specific (e.g., `California`, `Mississippi`).  
**Example values:** `U.S.`, `Global`, `California`, `Mississippi`, `North America`, `U.S. Territories`

---

### Geographic Unit
**Type:** Multiple select  
**Description:** The spatial units at which data is presented in this tool. A tool may offer data at multiple levels.  
**Example values:** `Census Tract`, `County`, `State`, `Points`, `Raster`, `ZIP Code`, `Congressional District`, `Tribal Area`

---

### Dates of Data
**Type:** Single line text  
**Description:** The time range covered by this tool's data. Written as a plain-language range or description (not a date field).  
**Example:** `2000–2023` or `1979–present (updated daily)`

---

### Topic
**Type:** Single line text  
**Description:** A short phrase describing the tool's subject matter.  
**Example:** `Freshwater quality monitoring and pollution assessment`

---

### Keywords
**Type:** Single line text (comma-separated)  
**Description:** 8–12 terms a teacher or curriculum designer might search to find this tool. Includes both technical terms and plain-language equivalents.  
**Example:** `freshwater, water quality, pH, phosphorus, chloride, conductivity, EPA, water quality portal, pollution, nutrients, watershed`

---

### Description
**Type:** Long text  
**Description:** A 3–5 sentence plain-language description covering: (1) what the tool shows and measures, (2) who made it and why, (3) what geography and time period it covers, (4) why it is useful for justice-focused civic learning. Written by the trubel&co intake team — not copied from the tool's website.

---

### Navigation Instructions
**Type:** Long text  
**Description:** Step-by-step instructions for how to open and use the tool, written for a first-time user. Specific enough that a teacher who has never used the tool can follow them without additional guidance. Captured through a live walkthrough of the tool by the intake team.

---

### File Download Formats
**Type:** Multiple select  
**Description:** The data formats the tool makes available for download, if any.  
**Example values:** `CSV`, `Shapefile (SHP)`, `GeoJSON`, `GeoPackage (GPKG)`, `Excel`, `Raster (TIF)`, `Geodatabase (GDB)`, `PNG`, `PDF`

---

### API Access?
**Type:** Checkbox  
**Description:** Whether this tool has a documented, publicly accessible API. Checked only when confirmed from official API documentation, a developer portal, or a published endpoint reference. The existence of data downloads or embeddable maps does not qualify.

---

### API Documentation URL
**Type:** URL  
**Description:** The URL of the tool's developer documentation or API reference. Only populated when `API Access?` is checked.  
**Example:** `https://www.eia.gov/opendata/documentation.php`

---

### Tool One-Pager
**Type:** URL  
**Description:** A Google Drive link to the branded teacher-facing one-pager generated for this tool by the trubel&co intake team. One-pagers provide plain-language overviews, navigation instructions, and key layer summaries formatted for classroom use.

---

## Fields Not Shown in the Public View

The following fields are used internally by the trubel&co team and are not included in the public Airtable view:

- **Added By** — the team member who submitted this record
- **Human Verified** — whether a second team member has reviewed the record against the live tool
- **Data Source Tier** — an internal classification used by the team (Tier 1 = hosted in Civic Atlas; Tier 2 = verified external with API; Tier 3 = verified external without API)
- **Current Source** — internal tracking of where the data currently lives
- **Notes** — internal team notes
- **Last Updated**, **Created**, **Created By**, **Last Modified By** — Airtable system fields
- **Included Metadata / Metadata** — internal linked record fields connecting tools to their layers
