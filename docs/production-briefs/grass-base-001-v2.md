# GRASS-BASE-001 v2 — Pixel Artist test brief

## Task
Create a new **v2 candidate** of the top-down temperate meadow base tile. Treat v1 as read-only reference. Do not overwrite, edit, rename, or delete any v1 file.

## Visual direction — Natural Stylized Meadow
Improve the v1 surface so it feels like a natural, varied meadow rather than a repeated decorative pattern:
- Keep a calm, dominant base-green ground plane.
- Build denser, irregular grass-blade clusters with varied cluster size, spacing, orientation, and local density.
- Vary cluster silhouettes; avoid evenly spaced motifs, obvious rows, grids, mirrored patches, and repeated diagonal bands.
- Use mid/light greens for restrained structure and highlights; use shadow green to anchor selected clusters. Keep overall contrast moderate and cohesive.
- Dry accent pixels must remain sparse and subordinate.
- Texture should feel organic at native 64×64 scale, with readable pixel clusters rather than noise or isolated speckles.

## Hard technical constraints
- Master: 64×64 PNG, RGBA, every alpha value exactly 255.
- Preserve exactly these six palette colors; no extra colors:
  - S `#356A34` (shadow)
  - B `#4F8C3D` (base)
  - M `#65A34A` (mid)
  - L `#83B85A` (light)
  - H `#9BCB6C` (highlight)
  - D `#B1B85F` (sparse dry accent)
- Crisp pixel edges only: no anti-aliasing, blur, gradients, interpolation, or semi-transparent pixels.
- Tile seamlessly on both horizontal and vertical axes. Opposite edges must match exactly.
- Do not add flowers, rocks, paths, props, borders, labels, or transition features.

## Deliverables for this first pass
Create a fresh folder: `assets/terrain/grass-base-001/v2/`
Save:
1. `grass-base-001.png` — the 64×64 master.
2. `preview-3x3.png` — exact 3×3 repetition at native tile scale.
3. `preview-3x3-4x.png` — same preview enlarged 4× using nearest-neighbor only.
4. `DESIGN.md` — concise palette roles, cluster/texture choices, and seam approach.
5. `source.json` — editable source if the chosen production method supports it.

Do not run packaging, provenance, licensing, checksum, or independent QA work in this pass. Do not claim artistic approval, license clearance, or runtime integration. Report created paths and any unmet deliverable.

## Reference
Inspect v1's `DESIGN.md`, `source.json`, master PNG, and 3×3 preview for continuity. Preserve its palette and technical standard, but do not copy its repeated cluster layout.