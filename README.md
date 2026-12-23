# OpenNISAR MCP Plugin

Official Agent Plugins v1 connector package for **[OpenNISAR](https://opennisar.org)** — the live NASA–ISRO NISAR dual-band L+S radar observatory and Himalayan Watch index.

- **MCP Endpoint (Streamable HTTP, keyless, read-only):** `https://api.opennisar.org/mcp`
- **Server Card:** `https://api.opennisar.org/mcp/server-card`
- **Documentation & Onboarding:** `https://opennisar.org/mcp/`
- **Privacy Policy:** `https://opennisar.org/privacy/`
- **Terms of Service:** `https://opennisar.org/terms/`
- **Contact:** `hello@maplore.in`

## Tools (6 Strictly Read-Only)
1. `list_aois` — List all monitored Himalayan Watch and global/India archive corridors.
2. `get_catalog_summary` — Return latest NISAR pass date, cycle coverage, and STAC 1.0.0 metadata for an AOI.
3. `get_zonal_stats` — Query zonal L-band HH/HV backscatter, ground-shift metrics, and coherence summaries.
4. `get_granule_provenance` — Retrieve exact NASA ASF granule IDs, orbit tracks, frames, and pass timestamps.
5. `get_rapid_events` — Fetch active rapid-response radar anomalies and threshold alerts.
6. `get_evidence_card` — Generate a citation-ready verification card with STAC/GeoTIFF links and provenance.

## Disclosure
This repository contains configuration and skill manifests only (zero local executable code). Tool calls are sent to the hosted read-only endpoint `https://api.opennisar.org/mcp`, which requires no authentication and stores zero personal data.

## License
Apache-2.0
