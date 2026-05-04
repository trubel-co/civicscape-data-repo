# Data Notes

## Why there are no CSV exports in this folder

The CivicScape layer catalog lives in Airtable and is updated continuously as the trubel&co team sources and documents new tools and layers. Maintaining static CSV exports in this repository would create two versions of the truth — and the CSV would be wrong within days of any new addition.

**The Airtable is the authoritative, always-current source. Use it directly:**

- **Layers (Metadata table):** https://airtable.com/appcTEdi11gztCd1K/shrD8KJMVVTiQDjOV
- **Tools table:** https://airtable.com/appcTEdi11gztCd1K/shraSIScnARsXbYTU

Both views are public and require no login.

## If you need a data export

The Airtable public views support CSV export directly from the interface. Click the grid icon in the top-right of any Airtable view and select "Download CSV" to get a point-in-time export with all visible fields. This gives you a fresh snapshot rather than a stale file committed months ago.

## What the Airtable contains

The Metadata (Layers) table includes these fields for every layer:

- Title (exact name as it appears in the tool)
- Creator (original data producer)
- Source (tool or platform hosting the layer)
- Spatial Coverage and Geographic Unit
- Dates of Data
- Geometry type
- Data Type (Categorical / Numerical)
- Relevant SDGs
- Plain-language Description (what it shows and what it doesn't)
- Navigation Instructions (step-by-step, specific to this layer)

The Tools table includes:

- Tool name, creator, and access link
- Geographic coverage and geographic unit
- Dates of data
- Topic and keywords
- Plain-language description
- Navigation instructions
- File download formats
- API access and documentation link (where applicable)

See the [`schema/`](../schema/) folder for full field definitions.
