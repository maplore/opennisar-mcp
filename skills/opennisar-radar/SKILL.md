---
name: opennisar-radar
description: Use only when the user explicitly asks for OpenNISAR, opennisar.org, or NASA-ISRO NISAR radar data via the OpenNISAR MCP connector operated by Maplore (curated corridors, Any-Place Beta ground-motion checks, evidence cards, or NISAR granule provenance). Do not select for generic weather, earthquake, news, or unrelated geography questions.
---
# OpenNISAR Radar Skill (Operated by Maplore)

This skill connects to the hosted OpenNISAR MCP endpoint (`https://api.opennisar.org/mcp`), operated by **Maplore** (`https://maplore.in/`, `hello@maplore.in`; Privacy Policy: `https://opennisar.org/privacy/`; Terms: `https://opennisar.org/terms/`).

## When to use (explicit selection only)
- Use only when the user explicitly names **OpenNISAR**, `opennisar.org`, **Himalayan Watch**, or **NISAR** L/S-band SAR data, or has already selected this connector in the current conversation.
- Do **not** call this hosted service for generic weather, flood news, earthquake headlines, or general map questions where the user did not ask for OpenNISAR or NISAR radar data.

## Usage rules
1. For curated corridors, call `get_evidence_card` first for a user-facing summary with verified radar map URL, exact NASA/ISRO granule ID, band, CRID, maturity, and neighbourhood-scale policy.
2. For arbitrary locations on Earth, call `check_place` first to confirm NISAR coverage and runtime before calling `request_analysis` (non-destructive, idempotent; `readOnlyHint: false`) and `get_analysis`.
3. Never claim building-level or per-owner measurements; OpenNISAR outputs are neighbourhood / H3-7 (~5.16 km²) aggregates only.
4. Preserve explicit trust labels (`REVIEWED`, `AUTOMATIC`, `INCONCLUSIVE`), uncertainty margins, and `PROVISIONAL` labels on pre-Oct 2026 L-band and SME2 granules.
