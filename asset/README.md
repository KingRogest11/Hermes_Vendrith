# Vendrith Terrain Asset Versions

Terrain assets are organized by major version first, then by primary terrain family.

```text
asset/
  v1/
    grass/
    dirt/
    stone/
    snow/
    mud/
    forest-floor/
    dry-grass/
    swamp-ground/
    volcanic-ground/
    cracked-earth/
    ice-ground/
    sea/
  v2/ (same primary terrain families)
  v3/ (same primary terrain families)
  v4/ (same primary terrain families)
  v5/ (same primary terrain families)
```

Each version contains only top-level, primary terrain categories. Subtypes and variants belong inside their corresponding terrain folder and will be added when their structure is designed. For example, future sea subfolders may distinguish coastal/shallow water from deep water; those subfolders are intentionally not created yet.

Version scope status:
- **v1 — Base terrain:** defined; follow the [V1 production workflow](../docs/workflows/V1-BASE-TERRAIN-PRODUCTION-WORKFLOW.md) and approved V1 baseline.
- **v2 — Terrain enhancement / pixel high tier:** defined; follow the [V2 production workflow](../docs/workflows/V2-TERRAIN-ENHANCEMENT-WORKFLOW.md) and VTS-V2-001.
- **v3 — Full colour:** planned concept only; production specification and workflow have not been created or approved.
- **v4 — 2.5D:** planned concept only; production specification and workflow have not been created or approved.
- **v5 — Isometric mapping:** research/specification work only; no mapping method has been selected or approved for production.

The v3 and v4 directories are structural placeholders, not implemented production stages. Directory existence does not mean that a version is designed, approved, or ready for asset creation.

Do not mix master assets, source files, QA evidence, or release records across major versions. Preserve revision-level traceability and never overwrite prior revision masters or QA evidence.

## Revision naming

Use `vN.R`, where `N` is the major version and `R` is the revision number (for example, `v1.1` or `v3.2`). Keep every revision's evidence and outputs traceable to its exact revision; never overwrite a prior revision's masters or QA evidence.
