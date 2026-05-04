# Metadata Table Schema (Layers)

The Metadata table has one record per individual map layer or dataset in the CivicScape Data Repository. Each layer is linked to the tool or platform it comes from (see [Tools table schema](tools-schema.md)).

A single tool may have many layers — for example, the EIA Electricity Data Browser has 19 documented layers, and the ArcGIS Living Atlas has more than 20.

---

## Fields

### Title
**Type:** Single line text  
**Description:** The layer's name exactly as it appears in the tool's interface — the label a user sees when they select it. Not paraphrased or abbreviated.  
**Example:** `National Pollutant Discharge Elimination System Sites (NPDES)`

---

### Creator (Original Data Source)
**Type:** Single line text  
**Description:** The organization that originally produced this data. May differ from the tool creator. For example, AirNow visualizes data that the EPA produces; in that case, EPA is the Creator here.  
**Example:** `U.S. Environmental Protection Agency`

---

### Source (Access Source)
**Type:** Single line text  
**Description:** The tool or platform that hosts this specific layer — where you actually go to access it.  
**Example:** `ArcGIS Living Atlas`

---

### Identifier (Source URL)
**Type:** URL  
**Description:** The most direct URL to this layer or dataset. If the tool generates a unique URL when a layer is selected, that URL is used. Otherwise, the tool's main map URL is used.

---

### Dates of Data
**Type:** Single line text  
**Description:** The time range this specific layer covers. More precise than the tool-level date range when a tool contains layers from different periods.  
**Example:** `2000–2023` or `Updated daily`

---

### Date Issued/Updated
**Type:** Single line text  
**Description:** When this specific layer's data was most recently updated, as reported by the source.

---

### Spatial Coverage
**Type:** Multiple select  
**Description:** The geography this layer covers. May differ from the tool's overall coverage if a tool contains layers at different geographic scopes.  
**Example values:** `U.S.`, `Mississippi`, `California`, `Global`, `U.S. Territories`, `Puerto Rico`

---

### Geometry
**Type:** Single line text  
**Description:** The geometry type used to represent this layer on the map.  
**Values:** `Polygon`, `Point`, `Line`, `Raster`, `Choropleth`, `Heat Map`, `N/A`

---

### Geographic Unit
**Type:** Multiple select  
**Description:** The spatial unit at which data is presented for this specific layer. May differ from the tool-level geographic unit.  
**Example values:** `Census Tract`, `County`, `State`, `Points`, `ZIP Code`, `Hex Grid`, `Block Group`

---

### Original Format
**Type:** Single line text  
**Description:** The format the underlying data is in — what it would be if you downloaded it directly from the source.  
**Example values:** `CSV`, `Shapefile`, `GeoJSON`, `Raster (GeoTIFF)`, `API endpoint`, `Geodatabase`

---

### Data Type
**Type:** Multiple select  
**Description:** Whether the data is Categorical (groups or classifications) or Numerical (measured quantities). For numerical data, units are noted in the Description.  
**Values:** `Categorical`, `Numerical`

---

### Relevant SDGs
**Type:** Multiple select  
**Description:** The UN Sustainable Development Goals this layer directly connects to. Only SDGs with a specific, articulable relationship to what the layer measures are selected — not broad thematic overlap. See [`sdg-reference.md`](sdg-reference.md) for definitions.  
**Example:** `SDG 6 – Clean Water and Sanitation`, `SDG 3 – Good Health and Well-Being`

---

### Description
**Type:** Long text  
**Description:** A 2–4 sentence plain-language description covering: (1) exactly what this layer measures and displays, (2) the data source and methodology if known, (3) geographic scope and time range, (4) why it is specifically useful for justice-focused civic learning with students. Written by the trubel&co intake team — not copied from source documentation. Includes what the data shows and, where relevant, what it does not show (its limitations).

**Example:**
> This layer displays permitted wastewater and industrial discharge sites across Mississippi that hold active National Pollutant Discharge Elimination System (NPDES) permits under the Clean Water Act. Each point represents a facility authorized to discharge pollutants into surface waters, with popup data showing the facility name, permit type, and permit status. Data is sourced from the EPA's Integrated Compliance Information System and reflects the most recent permit cycle. Particularly useful for lessons connecting industrial permitting geography to communities with limited political power to contest pollution siting decisions.

---

### Navigation Instructions
**Type:** Long text  
**Description:** Step-by-step instructions for finding and using this specific layer within its tool. Builds on the tool-level navigation instructions but is layer-specific — it tells a user exactly what to click to reach this layer, what the map looks like when active, and what popup data is available.

---

### Item ID
**Type:** Single line text  
**Description:** The ArcGIS Online Item ID for this layer, if it has been uploaded to the Civic Atlas ArcGIS platform. Formatted as a 32-character alphanumeric string.  
**Note:** Only populated for layers hosted directly in Civic Atlas.

---

### Item URL
**Type:** URL  
**Description:** The ArcGIS Online URL for this layer's item page.  
**Note:** Only populated for layers hosted directly in Civic Atlas.

---

### Map URL
**Type:** URL  
**Description:** A direct link to this layer displayed in the CivicScape ArcGIS Hub map.  
**Note:** Only populated for layers hosted directly in Civic Atlas.

---

## Fields Not Shown in the Public View

The following fields are used internally and are not included in the public Airtable view:

- **Added By** — the team member who submitted this record
- **Human Verified** — whether a second team member has confirmed the layer exists as described in the live tool
- **Popups Done?** — whether the popup display has been configured in Civic Atlas (relevant only for Civic Atlas-hosted layers)
- **Tools (link field)** — internal linked record connecting this layer to its parent tool record
- **Last Updated**, **Created**, **Created By**, **Last Modified By** — Airtable system fields

---

## A Note on "What It Shows / What It Doesn't"

Every Description field in this table is written to include both what the data shows and, where relevant, its limitations. This is intentional — a layer that shows "permitted discharges" does not show actual pollution levels. A layer that shows "broadband availability as reported by ISPs" does not show actual speeds delivered to customers. We flag these distinctions explicitly so teachers can model good data literacy with students.

If you find a description that overstates what a layer shows, please report it to civicscape-support@trubel.co.
