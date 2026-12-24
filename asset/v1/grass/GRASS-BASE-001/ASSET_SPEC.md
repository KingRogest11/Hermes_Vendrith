# Asset Specification — GRASS-BASE-001

- Asset ID: `GRASS-BASE-001`
- Name: Temperate Grass Base
- Type/category: V1 base terrain texture / grass
- Revision: `V1.0` specification baseline; master not yet produced
- Variants: `BASE` (one master variant)
- Intended use: Foundational top-down temperate grass terrain tile for Vendrith; runtime use is not authorized by this package.
- Package date: 2026-12-24
- Owner: Project owner

## Deliverable inventory

| Variant | Exact filename | Dimensions | Format | Color mode/bit depth | Alpha | SHA-256 |
|---|---|---:|---|---|---|---|
| BASE | `grass-base-001-v1.png` (planned) | 64×64 | PNG | RGBA, 8-bit/channel | Every pixel alpha=255 | NOT CREATED |

## Approved V1 acceptance criteria

| ID | Criterion (exact wording / owner decision) | Source of requirement | Verification method |
|---|---|---|---|
| AC-001 | Master canvas is 64×64 pixels. | Owner-approved V1 direction, 2026-12-24 | Image metadata inspection |
| AC-002 | PNG, RGBA, 8 bits per channel; every pixel alpha is exactly 255. | Approved V1 technical baseline | Automated pixel inspection |
| AC-003 | Temperate green grass, top-down view. | Owner-approved V1 direction, 2026-12-24 | Independent visual review |
| AC-004 | Simple, natural base forms; do not apply V2 lighting or volume treatment. | Owner-approved V1 direction, 2026-12-24 | Independent visual review |
| AC-005 | Use exactly this six-color palette: shadow `#356A34`; base `#4F8C3D`; mid `#65A34A`; light `#83B85A`; highlight `#9BCB6C`; sparse dry accent `#B1B85F`. | Owner-approved V1 direction, 2026-12-24 | Exact unique-color/palette scan |
| AC-006 | Seamless tiling is required on both horizontal and vertical axes. | Owner-approved V1 direction, 2026-12-24 | Opposite-edge equality tests and tiled visual inspection |
| AC-007 | Crisp pixel edges; no anti-aliasing, blur, gradients, interpolation, or semi-transparent pixels. | Approved V1 technical baseline | Automated pixel/palette checks and visual review |
| AC-008 | V1 master is created and independently QA-tested before any V2 enhancement work begins. | Owner-approved workflow decision, 2026-12-24 | Workflow/evidence audit |
| AC-009 | V1 remains an independent master; later V2 is stored separately and must not overwrite or replace V1. | Owner-approved revision policy, 2026-12-24 | File/revision audit |

## Palette roles

| Role | Hex |
|---|---|
| Shadow | `#356A34` |
| Base | `#4F8C3D` |
| Mid | `#65A34A` |
| Light | `#83B85A` |
| Highlight | `#9BCB6C` |
| Sparse dry accent | `#B1B85F` |

## Exclusions and open points

- Explicit exclusions: V2 lighting/volume, flowers, rocks, paths, props, borders, labels, transition features, runtime integration, Supabase integration.
- Unspecified constraints: exact spatial distribution and cluster geometry are intentionally left to the approved V1 visual direction; no additional numerical cluster-density or per-color quota is established.
- Open questions: none blocking specification initialization. Production tool/source details and rights remain open and must be documented when known.

## Revision history

| Revision | Date | Change | Approved by | Related hashes |
|---|---|---|---|---|
| V1.0-spec | 2026-12-24 | Initial V1 specification and package initialization; no master created. | Project owner (creative direction) | N/A |
