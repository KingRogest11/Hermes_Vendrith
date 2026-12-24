# Creative Brief — GRASS-BASE-001 V1

- Asset ID/revision: `GRASS-BASE-001 / V1.0`
- Brief author: Project owner (direction); documentation compiled by workflow agent
- Brief date: 2026-12-24
- Approval reference: Explicit owner decisions in project conversation, 2026-12-24

## Objective

Create the foundational V1 top-down temperate grass base tile. Establish material identity and a calm, simple, natural grass surface at native 64×64 scale. V1 is the independent base master, not a V2 enhancement.

## Direction and constraints

- Visual identity: temperate green grass, top-down.
- Form language: simple, natural base forms; restrained and readable pixel clusters.
- Do not add V2 lighting, dimensionality, thickness, or volume treatment.
- Canvas/output: 64×64 PNG, RGBA, 8 bits per channel, alpha exactly 255 for every pixel.
- Palette: exactly six colors — shadow `#356A34`, base `#4F8C3D`, mid `#65A34A`, light `#83B85A`, highlight `#9BCB6C`, sparse dry accent `#B1B85F`.
- Pixel integrity: crisp hard pixel edges; no anti-aliasing, blur, gradients, interpolation, or semi-transparent pixels.
- Tiling: seamless on both horizontal and vertical axes; opposite edges must match exactly.
- V1 must be completed and independently QA-tested before a separate V2 enhancement is produced. V2 is a derived, separate asset/revision and must not replace or overwrite V1.

## References

| Reference | Source/creator | URL or evidence path | Permission/license status | Intended use |
|---|---|---|---|---|
| Six-color palette values | Project V2 brief, authored within project; V1 palette separately approved by owner | `docs/production-briefs/grass-base-001-v2.md` | Internal project document; source/rights review remains OPEN | Palette-value cross-reference only; not V1 visual authority |
| V1 technical requirements | Project owner / approved standard | `docs/standards/VENDRITH_TERRAIN_TECHNICAL_BASELINE_V1.md` | Internal project standard | Mandatory technical baseline |

## Iteration decisions

| Date | Variant/iteration | Decision | Human decision-maker | Evidence path |
|---|---|---|---|---|
| 2026-12-24 | V1 direction | APPROVED — temperate green, top-down, simple/natural base forms, no V2 lighting/volume; six-color palette and both-axis seamless tiling. | Project owner | Current project conversation; contemporaneous export not yet stored |

## Scope boundary

- Included: one 64×64 V1 grass base master, exact six-color palette, opaque RGBA, crisp pixel art, seamless horizontal and vertical tiling.
- Excluded: V2 enhancement treatment, transitions, props, extra terrain features, renderer/MapCanvas integration, Supabase integration, public licensing, and release.
- Changes requiring owner approval: palette, dimensions, alpha, tiling axes, material identity, major visual direction, revision replacement, licensing, release, or runtime integration.
