# V5 Isometric Terrain Mapping — Research and Specification

**Document status:** Research baseline; proposed rules are not production-approved until explicitly marked  
**Scope:** Shared mapping standard for every V5 terrain family and terrain-asset class  
**Applies to:** Base terrain, terrain transitions, edges, cliffs, slopes, shoreline/coast, water surfaces, overlays, and future terrain categories  
**Preservation rule:** Source/master assets remain immutable; mapping experiments produce separate derived outputs

## 1. Purpose and scope

This document is the shared research and decision record for V5 isometric terrain mapping. It is not a grass-specific document. Every terrain category under `asset/v5/` must use this document as the common mapping reference.

The standard separates:

- **Shared projection rules:** coordinate conventions, projection geometry, sampling, pixel alignment, output validation, and evidence.
- **Asset-class profiles:** the source geometry and screen footprint appropriate to a base tile, transition, cliff, shoreline, overlay, or other asset.
- **Per-asset decisions:** verified dimensions, orientation, edge semantics, masks, exceptions, and test results for an exact asset revision.

A shared standard does not mean every asset must be forced into an identical silhouette. A single-cell ground tile, a directional transition, and a multi-cell cliff may require different footprints and mapping profiles.

This document records research and proposed specifications. It does not, by itself, approve a method, authorize production, alter source assets, or authorize runtime integration.

## 2. Goals and non-goals

### Goals

1. Define one consistent coordinate and pixel-sampling vocabulary for all terrain categories.
2. Compare mapping methods using controlled, reproducible tests.
3. Preserve crisp pixel-art output and predictable cell boundaries.
4. Define how diamond masks and non-diamond terrain shapes are selected.
5. Validate base tiles and more complex terrain assets without assuming they share topology.
6. Record evidence and explicit decisions before a rule becomes mandatory.

### Non-goals

- Editing, cropping, resizing, recoloring, recompressing, or overwriting master PNGs.
- Treating a synthetic diagnostic pattern as proof that a real terrain asset passes.
- Choosing a projection method solely because one preview looks attractive.
- Changing the game renderer, MapCanvas, editor tools, brush/delete/undo/redo behavior, or runtime architecture.
- Adding Supabase or other runtime integration.
- Granting artistic approval, rights clearance, or a license.

## 3. Terminology and coordinate spaces

Use these terms consistently:

- **Source space:** pixel coordinates in the original master PNG.
- **Logical tile space:** the logical grid represented by the source asset, when that relationship is explicitly documented.
- **World-cell space:** terrain-cell coordinates in the world/map grid.
- **Projected screen space:** pixel coordinates after isometric/dimetric projection.
- **Master asset:** the authoritative source PNG; it is immutable during mapping research.
- **Derived output:** a generated preview, mapped render, mask, or diagnostic image that can be recreated from the source and recorded settings.
- **Footprint:** the intended screen-space area occupied by an asset.
- **Diamond mask:** a coverage mask for a diamond-shaped single-cell footprint. It is not automatically appropriate for transitions, cliffs, or multi-cell assets.

Coordinates are zero-based unless a test explicitly documents another convention. Pixel-center sampling must be used consistently and documented. Do not mix pixel-corner and pixel-center equations in one implementation.

## 4. Baseline dimensions and projection target

The current research baseline uses these values for a standard single-cell ground tile:

- Master PNG: **64×64 px**.
- Conceptual logical subdivision: **2×2 logical tiles**, each **32×32 px**.
- Proposed projected single-cell footprint: **64×32 screen px**.
- Proposed diamond center: **(32, 16)** in a 64×32 output.

These values are a baseline for the asset classes that explicitly declare this geometry. They are not a universal command to crop every 64×64 master into four images or to force every terrain asset into a 64×32 diamond.

For each asset, record its actual source dimensions, logical subdivision (if any), world-cell coverage, projected footprint, and orientation. If an asset spans multiple cells or represents a vertical face, edge, transition, or overlay, define its footprint separately.

The source master dimensions and pixels must never be changed to make them fit the projection. Projection is a derived mapping and sampling operation.

## 5. Asset-class profiles

Every V5 asset must be assigned an asset-class profile before mapping tests are interpreted.

| Asset class | Mapping considerations |
|---|---|
| Base ground tile | Usually a single-cell surface; evaluate the declared cell footprint and diamond coverage. |
| Terrain-to-terrain transition | Preserve both terrain identities, transition direction, boundary placement, and adjacency behavior. Do not assume a single-cell diamond mask is sufficient. |
| Cliff, wall, or vertical face | Separate top-surface projection from vertical/elevation geometry; document height and visible face boundaries. |
| Slope or elevation transition | Record slope direction, elevation change, top/side relationship, and neighboring-cell compatibility. |
| Shoreline or coast | Test water/land boundary continuity, directional variants, and corner combinations. |
| Water surface | Test surface tiling, flow/directional features if present, and edge compatibility independently of land masks. |
| Overlay or detail | Record whether it is cell-anchored, world-anchored, or screen-anchored and whether it clips to a terrain footprint. |
| Multi-cell or composite asset | Define its world-cell coverage and complete screen-space footprint; do not reduce it to a single-cell rule. |

An asset may need more than one profile (for example, a transition with a top surface and a vertical face). Document that explicitly rather than silently applying the base-tile profile.

## 6. Candidate mapping methods

The following methods remain candidates until controlled testing and an explicit decision are recorded.

### Method A — Direct horizontal stretch and diamond mask

For a declared 32×32 logical source tile and a 64×32 projected output:

1. Stretch the source horizontally by 2× using nearest-neighbor sampling.
2. Apply a diamond coverage mask.
3. Keep the derived output separate from the master.

For a 64×32 output, the proposed diamond is centered at (32, 16). With pixel centers represented by `px = x + 0.5` and `py = y + 0.5`, the inclusion test is:

`abs(px - 32) / 32 + abs(py - 16) / 16 <= 1`

The simple integer-index relationship under investigation is:

- `source_x = floor(output_x / 2)`
- `source_y = output_y`

The implementation must verify edge inclusion and bounds. Do not copy these equations into production without a tested pixel-center convention.

**Questions to test:** horizontal feature distortion, loss of source detail at clipped corners, cluster continuity, and consistency across neighboring cells.

### Method B — Diamond-aware UV mapping

Map normalized source coordinates directly over the diamond footprint. For normalized source coordinates `u` and `v` in [0, 1], the candidate forward transform is:

- `screen_x = 32 + 32 * (u - v)`
- `screen_y = 16 * (u + v)`

For each output pixel center (px, py), define:

- `dx = px - 32`
- `dy = py - 16`
- `u = ((dx / 32) + (dy / 16)) / 2`
- `v = ((dy / 16) - (dx / 32)) / 2`

Sample only when `0 <= u < 1` and `0 <= v < 1`. Candidate nearest-neighbor indices:

- `source_x = floor(u * 32)`
- `source_y = floor(v * 32)`

These equations are a candidate rasterization, not a verified final implementation. Test orientation, edge inclusion, source-index bounds, holes, duplicate samples, and sampling-density variation.

### Method comparison policy

Compare A and B using the same diagnostic source, palette, source dimensions, output dimensions, and pixel-center convention. Keep all other variables fixed. If a third method is proposed, document its equations and include it in the same controlled test rather than replacing the existing candidates without evidence.

## 7. Shared visual and technical requirements

The following are proposed V5 quality requirements. Their final mandatory status must be recorded in the decision log.

- Preserve hard pixel edges; no anti-aliasing, blur, smoothing, or unintended interpolation.
- Use nearest-neighbor sampling for pixel-art mapping unless a documented experiment explicitly evaluates another filter.
- Do not introduce colors absent from the source unless the asset profile explicitly authorizes a derived effect and records it.
- Avoid unintended holes, duplicate sampling, off-by-one edges, gaps, overlaps, and inconsistent cell alignment.
- Preserve intended orientation and directional semantics.
- Maintain adjacency compatibility across all applicable cardinal and diagonal neighbors.
- Test repeated patterns at multiple scales; a single isolated cell is not proof of seamless tiling.
- Keep transparency and alpha behavior consistent with the declared asset profile.
- Record exact input hashes, tool/script version, parameters, output dimensions, and test results.
- Do not infer that a method passes all terrain classes from a pass on one base tile.

## 8. Required test matrix

Run tests by asset class, not merely by folder name. At minimum, evaluate the following where applicable:

1. **Geometry:** footprint, dimensions, diamond or other declared silhouette, and world-cell coverage.
2. **Pixel integrity:** crisp edges, palette behavior, alpha, and absence of unintended interpolation.
3. **Sampling:** source coverage, repeated/skipped pixels, index bounds, holes, and pixel-center consistency.
4. **Orientation:** north/east/south/west semantics; no unintended mirror or rotation.
5. **Adjacency:** all relevant neighbor combinations, including corners where applicable.
6. **Tiling:** repeated-cell previews and larger multi-cell arrangements.
7. **Transitions:** both directions of each transition and compatibility with both parent terrain types.
8. **Elevation:** top surface, vertical face, height, and overlap order where applicable.
9. **Water/shoreline:** land-water boundaries, corner cases, and repeated water surfaces where applicable.
10. **Reproducibility:** identical inputs and settings produce identical derived outputs.
11. **Practicality:** implementation complexity, predictable results, and suitability for a reusable asset pipeline.

Mark tests **NOT APPLICABLE** only with a brief reason. A test that has not been run is **NOT TESTED**, not PASS.

## 9. Test fixtures and real-asset validation

Synthetic diagnostic patterns may be used to validate equations, pixel-center conventions, and rasterizer behavior. Label them clearly as synthetic.

A synthetic test does not establish that a real TER master, transition, or terrain family passes. Real-asset validation requires:

1. Identify the exact source asset and revision.
2. Verify and record its SHA-256 before testing.
3. Use a read-only copy or read-only input path.
4. Record the mapping method, parameters, script/tool version, and output hash.
5. Inspect both isolated outputs and relevant neighboring-cell arrangements.
6. Verify the source SHA-256 remains unchanged after testing.

If the required source file or evidence is unavailable, record **BLOCKED** or **NOT TESTED**. Never infer a pass from a synthetic preview or a different asset revision.

## 10. Decision status vocabulary

Use only these decision states and apply them consistently:

- **PROPOSED:** suggested rule or method; not yet tested.
- **TESTED:** test executed; results and evidence recorded, but no approval implied.
- **APPROVED:** explicitly accepted by the project owner for the stated scope.
- **REJECTED:** explicitly declined, with reason recorded.
- **BLOCKED:** cannot be evaluated because a required input, dependency, or evidence is missing.
- **NOT TESTED:** no valid test has been run.
- **NOT APPLICABLE:** the test or rule does not apply to the documented asset class, with justification.

A method can be TESTED without being APPROVED. An artistic approval is not technical mapping approval. Technical mapping approval is not license clearance or runtime integration approval.

## 11. Decision record template

Create one record for every proposed or approved mapping decision.

- **Decision ID:**
- **Date:**
- **Scope:** shared V5 rule / asset class / exact asset and revision
- **Status:** PROPOSED / TESTED / APPROVED / REJECTED / BLOCKED / NOT TESTED / NOT APPLICABLE
- **Problem being solved:**
- **Candidate method(s):**
- **Chosen method (if approved):**
- **Geometry and coordinate convention:**
- **Sampling and mask rules:**
- **Source asset identifiers and SHA-256:**
- **Test fixtures and test cases:**
- **Results and measurable observations:**
- **Known limitations:**
- **Reason for decision:**
- **Owner approval evidence:**
- **Follow-up work:**

Do not change a status to APPROVED without explicit owner approval for the exact scope. Preserve rejected alternatives and their reasons; do not erase the experiment history.

## 12. Evidence, provenance, and licensing boundaries

Mapping research must preserve a traceable relationship between each derived output and its source. Keep source files, prompts or instructions where available, generation/processing records, scripts, parameters, QA results, previews, and checksums according to the project's asset evidence standard.

Record unavailable model/version/build information as unavailable. Do not invent model identifiers, authorship, source code provenance, or third-party rights.

This document does not establish ownership or grant a license. Provenance review, third-party input rights, human/AI contribution records, artistic approval, technical mapping approval, and license authorization remain separate checks. Do not label an asset CC BY 4.0 or otherwise license-cleared solely because it passed mapping tests.

## 13. Preservation and project boundaries

- Never edit, crop, resize, recompress, recolor, or overwrite master PNGs during mapping research.
- Keep scripts, masks, diagnostic patterns, mapped previews, and comparison sheets separate from source assets.
- Do not rewrite historical QA records or approval evidence as part of a mapping experiment.
- Do not modify renderer, MapCanvas, editor interaction, or runtime code under this research task.
- Do not add Supabase or other runtime integration under this research task.
- Keep candidate status, artistic approval, technical mapping approval, rights clearance, and integration status distinct.
- Apply this document across all terrain categories in `asset/v5/`; document justified asset-class exceptions rather than creating unrelated category-specific projection rules.

## 14. Current research position and next steps

**Current position:** Method A and Method B are candidates for a controlled comparison. Neither is selected as the production method. The 64×32 diamond is a proposed baseline for standard single-cell ground tiles, not a universal footprint for every terrain asset.

**Next steps:**

1. Verify the candidate equations and pixel-center rasterization with synthetic diagnostic fixtures.
2. Compare Method A and Method B under identical conditions.
3. Define and test asset-class profiles for transitions, cliffs/elevation, shorelines, water, overlays, and multi-cell assets.
4. Validate against exact, hash-verified real assets when authorized source masters are available.
5. Record measured results and limitations in decision records.
6. Request explicit owner approval before promoting any proposed rule to an approved V5 production specification.

Until those steps are complete, treat this document as the shared research baseline and proposed specification, not as a blanket production approval.
