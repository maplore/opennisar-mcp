# OpenNISAR MCP Plugin

Official Agent Plugins v1 connector package for **[OpenNISAR](https://opennisar.org)** — the live NASA–ISRO NISAR dual-band L+S radar observatory, Any-Place Beta analysis engine, and Himalayan Watch index, operated by **[Maplore](https://maplore.in)**.

- **MCP Endpoint (Streamable HTTP, keyless):** `https://api.opennisar.org/mcp`
- **Server Card:** `https://api.opennisar.org/mcp/server-card`
- **Documentation & Onboarding:** `https://opennisar.org/mcp/`
- **Privacy Policy:** `https://opennisar.org/privacy/`
- **Terms of Service:** `https://opennisar.org/terms/`
- **Contact:** `hello@maplore.in`

## Tools (11 Non-Destructive: 10 Read-Only + 1 Idempotent Job Submission)

### Any-Place Beta (Any Land on Earth)
1. `list_layers` *(read-only)* — Describe available radar layers (`displacement`, `offsets`, `coherence`, `backscatter`, `burnt_field`), units, and geographic limits.
2. `check_place` *(read-only)* — Zero-processing feasibility check by place name, `lat`/`lon`, or `bbox` returning NISAR tracks, Sentinel-1 archive availability, and runtime estimate.
3. `request_analysis` *(non-destructive, idempotent; `readOnlyHint: false`, `destructiveHint: false`)* — Retrieve a cached result or start an on-demand neighbourhood H3-7 radar analysis returning trust labels (`REVIEWED`, `AUTOMATIC`, `INCONCLUSIVE`) and a permalink.
4. `get_analysis` *(read-only)* — Poll status or fetch structured results, dual-track Asc/Desc agreement, uncertainty, and COG/GeoJSON/STAC/PNG artifact URLs.
5. `discover_nearby` *(read-only)* — Query nearby monitored corridors and recent surface change around a place or coordinate.

### Curated Monitored Corridors (103+ Pre-Indexed Sites)
6. `list_aois` *(read-only)* — List monitored Himalayan Watch and global/India archive corridors.
7. `get_catalog_summary` *(read-only)* — Return latest NISAR pass date, cycle coverage, and STAC 1.0.0 metadata.
8. `get_zonal_stats` *(read-only)* — Query zonal L-band HH/HV backscatter, ground-shift metrics, and coherence summaries.
9. `get_granule_provenance` *(read-only)* — Retrieve exact NASA ASF granule IDs, orbit tracks, frames, CRIDs, and pass timestamps.
10. `get_rapid_events` *(read-only)* — Fetch active rapid-response radar anomalies and watch triggers.
11. `get_evidence_card` *(read-only)* — Generate a citation-ready verification card with STAC/GeoTIFF links and provenance.

## Disclosure
This repository contains configuration and skill manifests only (zero local executable code). Tool calls are sent over HTTPS to the hosted endpoint `https://api.opennisar.org/mcp` operated by Maplore (no authentication or API key required). Per Maplore's published [Privacy Policy](https://opennisar.org/privacy/) and [Terms of Service](https://opennisar.org/terms/), no user account credentials are collected; standard HTTPS/CDN transport logs and submitted geographic query parameters (coordinates, bounding boxes, and layer choices cached to serve shared permalinks) are handled as described in that policy. Ten tools declare `readOnlyHint: true` and `request_analysis` declares `readOnlyHint: false, destructiveHint: false, idempotentHint: true`; the remote tool set is served at runtime by `api.opennisar.org/mcp`, and the Hermes manifest marks the server `untrusted`.

## License
Apache-2.0
