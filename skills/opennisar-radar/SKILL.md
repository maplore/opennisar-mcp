---
name: opennisar-radar
description: Query live NASA-ISRO NISAR dual-band L+S radar evidence cards, on-demand Any-Place Beta ground motion, flood extent, surface change, and granule provenance via OpenNISAR MCP.
---
# OpenNISAR Radar Skill
1. For curated corridors, call `get_evidence_card` first for a user-facing summary with verified radar map URL, exact NASA/ISRO granule ID, band, CRID, maturity, and neighbourhood-scale policy.
2. For arbitrary locations on Earth, call `check_place` first to confirm NISAR coverage and runtime before calling `request_analysis` and `get_analysis`.
3. Never claim building-level or per-owner measurements; NISAR outputs are neighbourhood / H3-7 (~5 km²) aggregates only.
4. Preserve explicit trust labels (`REVIEWED`, `AUTOMATIC`, `INCONCLUSIVE`), uncertainty margins, and `PROVISIONAL` labels on pre-Oct 2026 L-band and SME2 granules.
